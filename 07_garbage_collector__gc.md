# Chapter 7: Garbage Collector (GC)

In the previous chapter, [Context Switching](06_context_switching_.md), we learned how the CPU rapidly switches between thousands of active [Threads (ThreadDesc)](02_thread__threaddesc__.md), achieving the illusion of simultaneous work.

But those threads are constantly creating temporary data objects (e.g., processing a message, building a string, loading a file). If every thread only used memory and never cleaned up, the system's memory would quickly fill up, leading to an inevitable system crash (memory exhaustion).

In `jcore`, the application code generally doesn't clean up memory manually. This critical task is handled automatically and continuously by the **Garbage Collector (GC)**.

---

## The Cleaning Crew: What is the Garbage Collector?

The Garbage Collector is an essential subsystem responsible for managing the **object heap** (the main memory storage) allocated to an isolated [Domain (DomainDesc)](01_domain__domaindesc__.md).

Think of the Domain as a shared workspace floor. Threads are the workers who create many documents and tools (objects). Over time, the floor gets messy. The GC is the cleaning crew that comes in periodically, identifies which items are no longer being used, and clears them away.

The primary goals of the GC are:

1.  **Automatic Reclamation:** Automatically finding and freeing memory occupied by objects that are no longer accessible.
2.  **Preventing Exhaustion:** Ensuring that memory doesn't run out by continually recycling unused space.
3.  **Preventing Fragmentation:** Keeping the available memory organized so that large objects can still be allocated.

Crucially, in `jcore`, the GC is *local* to its Domain. Domain A's Garbage Collector only cleans Domain A's memory, ensuring that the strict isolation enforced by the [Domain](01_domain__domaindesc__.md) boundary is maintained.

## The Core Concept: Reachability

How does the GC know if an object is "garbage" or "live"?

It uses the concept of **Reachability**. An object is considered *live* (and cannot be collected) if there is a path to it starting from a known, active part of the system.

If no active path exists to an object, it is considered **unreachable** (garbage) and can be safely reclaimed.

### The Root Set

The starting points for finding all live objects are called the **Root Set**. If an object is pointed to directly by a root, or indirectly by following a chain of pointers from a root, it is live.

In `jcore`, the most important components of the Root Set are:

| Root Type | Description |
| :--- | :--- |
| **Thread Stacks** | Local variables, function parameters, and temporary references held by active [Threads (ThreadDesc)](02_thread__threaddesc__.md). |
| **Static References** | Global variables defined in the application's code base. |
| **Registered Handles** | Special pointers to objects held by the kernel or system services (like active [Portals / Services (Proxy/DEPDesc)](03_portal___service__proxy_depdesc__.md) or the `registeredObjects` array). |

The GC process involves starting at these roots and tracing every link until no more objects are found.

---

## Use Case: Allocating Memory and Triggering GC

When an application is running, memory allocation is typically handled by calling a function like `gc_allocDataInDomain`.

**Scenario:** A [Thread](02_thread__threaddesc__.md) in Domain 5 tries to create a new, large data object.

The GC subsystem checks if there is enough space left in Domain 5's heap.

If the heap is too full, the GC process is automatically triggered *within* Domain 5, interrupting the current application thread.

The trigger logic is simple:

```c
// Simplified check inside memory allocation function

ObjectHandle gc_allocDataInDomain(DomainDesc * domain, int objSize, u4_t flags)
{
    // ... (Check for immediate space)
    
    // Check if we are over the threshold limit defined in DomainDesc
    if (GCM_CHUNKED(domain).usedSizeWords >= GCM_CHUNKED(domain).collectAtSizeWords) {
          do_collect:
              // Initiate the garbage collection process
              start_gc_thread(domain);
    }
    
    // ... (Allocate object data)
}
```

The key to preventing memory exhaustion is the **`collectAtSizeWords`** limit, which acts as the warning sign telling the GC: "Start cleaning now before we run out of space!"

### Internal Walkthrough: The Collection Cycle

When the `start_gc_thread` function is invoked (usually by the thread that requested the failing allocation), the GC cycle begins:

#### 1. Stop the World

Before the GC can safely analyze memory, all other active [Threads (ThreadDesc)](02_thread__threaddesc__.md) within that Domain must be paused to ensure references don't change mid-collection. This is called a "Stop-the-World" event, facilitated by the [Scheduler (SchedDesc)](05_scheduler__scheddesc__.md).

#### 2. Tracing and Moving (Collection)

The GC begins its trace from the Root Set. Since `jcore` uses multiple GC implementations, let's focus on a common one, the **Copying GC** (like `gc_new` or `gc_chunked`).

*   The heap is divided into two halves (or semi-spaces): **From-Space** (where objects currently live) and **To-Space** (the clean destination).
*   The GC traces all live objects from the roots and *copies* them, one by one, into the clean To-Space, updating all pointers as it moves them.

#### 3. Heap Swap and Resume

Once the tracing is complete:

*   The original From-Space (now full of old, unreferenced garbage) is discarded and marked as the new empty heap space.
*   The To-Space (which holds only live objects) becomes the new active heap.
*   The [Scheduler](05_scheduler__scheddesc__.md) unblocks the application threads, which resume operation.

This copying method is extremely effective at preventing memory fragmentation because live objects are moved together into a contiguous block of memory.

```mermaid
sequenceDiagram
    participant AppThread as Application Thread
    participant GC as GC Subsystem (Domain)
    participant Scheduler as Scheduler

    AppThread->>GC: Request allocDataInDomain(4MB)
    GC->>GC: Check: Is Heap Full? (Yes)
    GC->>Scheduler: freezeThreads(Domain)
    Note over GC: Stop-The-World Pause
    GC->>GC: Start at Root Set (Stacks, Handles)
    GC->>GC: Trace all reachable objects
    GC->>GC: Copy Live Objects to New Heap Space
    GC->>GC: Discard Old Heap Space
    GC->>Scheduler: unfreezeThreads(Domain)
    Note over AppThread: Thread resumes
    GC-->>AppThread: Return newly allocated object handle
```

## Deep Dive: Pluggable Implementations

One of the most powerful features of the `jcore` architecture is that the GC is **pluggable**. This means the kernel doesn't enforce a single GC strategy; instead, it provides an interface, and the Domain can select the best memory management policy for its specific workload.

When a [Domain](01_domain__domaindesc__.md) is initialized (in [Chapter 1](01_domain__domaindesc__.md), we saw the call to `gc_init`), it specifies which implementation it wants to use:

```c
// src/Memory/gc.h (Available GC Implementations)

#define GC_IMPLEMENTATION_NEW        0 // Simple Copying GC
#define GC_IMPLEMENTATION_COMPACTING 1 // Compacts memory
#define GC_IMPLEMENTATION_BITMAP     2 // Uses a bitmap to track used pages
#define GC_IMPLEMENTATION_CHUNKED    3 // Uses fixed-size memory chunks
// ...

#define GC_IMPLEMENTATION_DEFAULT    GC_IMPLEMENTATION_NEW 
```

### Initializing the GC (Connecting the Functions)

The `gc_init` function doesn't contain the garbage collection logic itself. Instead, it populates a descriptor (`GCDesc`) with pointers to the specific functions of the chosen implementation (e.g., `gc_chunked_gc`, `gc_chunked_allocDataInDomain`, etc.).

This allows the allocation routine to call a generic function (`domain->gc.allocDataInDomain`), and the system automatically routes the call to the correct implementation (e.g., the `gc_chunked` version).

```c
// src/Memory/gc.c (Simplified gc_init)

void gc_init(DomainDesc * domain, ..., int gcImpl)
{
    // ... setup shared data structures ...

    switch (gcImpl) {
        case GC_IMPLEMENTATION_CHUNKED:
            gc_chunked_init(domain, ...);
            break;
        case GC_IMPLEMENTATION_NEW:
            gc_new_init(domain, ...);
            break;
        default:
            // Handle unknown implementation
            break;
    }
}
```

The specific initialization function, like `gc_chunked_init`, then fills the function pointers in the `DomainDesc`:

```c
// src/Memory/gc_chunked.c (Simplified gc_chunked_init)

void gc_chunked_init(DomainDesc * domain, ...)
{
    // 1. Allocate initial memory chunks 
    // ...

    // 2. Map the specialized GC functions into the DomainDesc
    domain->gc.allocDataInDomain = gc_chunked_allocDataInDomain;
    domain->gc.gc = gc_chunked_gc;
    domain->gc.done = gc_chunked_done;
    // ... other pointers for reporting and finalizing memory ...
}
```

### The Root Tracing Mechanism (`walkRootSet`)

Regardless of the GC implementation chosen, the kernel always uses the same mechanism to find the roots: `walkRootSet`. This low-level function iterates through all active [Threads (ThreadDesc)](02_thread__threaddesc__.md) and registered handles in the Domain.

Inside the main GC function (`gc_chunked_gc`), after the "Stop the World" phase, the tracing begins by finding objects pointed to by the roots:

```c
// src/Memory/gc_chunked.c (Simplified gc_chunked_gc)

void gc_chunked_gc(DomainDesc * domain)
{
    // 1. Freeze Threads (Step 1 of Stop the World)
    freezeThreads(domain); 

    // 2. Start Tracing from the roots!
    // 'gc_common_move_reference' is the function that copies the object 
    // and recursively calls itself to trace deeper references.
    walkRootSet(domain, 
        gc_common_move_reference, // Handle Thread Stack Roots
        gc_common_move_reference, // Handle Static Roots
        // ... (other root types) ...
        gc_common_move_reference
    );
    
    // 3. Scan the newly copied heap (To-Space) to find more live objects
    gc_common_move_scan_heap2(domain);

    // 4. Finalize and clean up (Freeing the old heap space)
    // ...
}
```
The `walkRootSet` ensures that everything currently pointed to by any active worker or kernel resource is preserved and moved safely, while everything else is automatically discarded.

---

## Conclusion and Next Steps

The Garbage Collector (GC) is the memory management system responsible for automatic memory reclamation within an isolated [Domain (DomainDesc)](01_domain__domaindesc__.md). By tracing reachable objects from the Root Set (primarily [Thread](02_thread__threaddesc__.md) stacks and system handles) and recycling unreachable memory, the GC prevents memory exhaustion and fragmentation. Its pluggable nature allows applications to choose an optimal GC strategy (like copying or chunked) for their workload.

We have now covered how memory is managed, how threads run, and how they switch contexts. To run a Java application, however, we need to understand the structural foundation of the code itself: how classes and methods are represented in the `jcore` environment.

In the next chapter, we will explore the descriptors used to define the blueprints of all software entities: **Class and Method Descriptors**.

[Next Chapter: Class / Method Descriptors (ClassDesc/MethodDesc)](08_class___method_descriptors__classdesc_methoddesc__.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Memory/gc.c), [[2]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Memory/gc.h), [[3]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Memory/gc_chunked.c), [[4]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Memory/gc_new.c)</sup></sub>