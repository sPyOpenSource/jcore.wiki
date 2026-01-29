# Chapter 1: Domain (DomainDesc)

Imagine you are running multiple applications on a specialized, secure operating system like `jcore`. You wouldn't want Application A to accidentally (or maliciously) mess with Application B's data or code. How does `jcore` keep them completely separate?

The answer is the **Domain**.

Think of the `jcore` microkernel as a large, secure apartment building. Each independent application (like a web server, a file manager, or a game) gets its own dedicated living space, which we call a **Domain**.

The Domain is the fundamental unit of isolation in `jcore`. It acts as a robust virtual container—a sandbox—that strictly separates one application environment from another.

This strict separation is critical for security: if one application crashes or is compromised, it cannot affect any other Domain running in the system.

## What is a Domain?

The official structure used to represent this container internally is `DomainDesc` (Domain Descriptor). It holds everything an application needs to run.

A Domain isn't just an empty box; it contains all the resources an application needs to live securely:

| Resource Type | Analogy | Description in `jcore` |
| :--- | :--- | :--- |
| **Memory (Heap)** | The storage space | Where the application stores its data objects. Managed by the internal Garbage Collector (`gc` field in `DomainDesc`). |
| **Code (Libraries)** | The blueprints and instructions | The executable binaries (`.class` files, libraries) that the application runs. Stored in fields like `libs` and the `code` arrays. |
| **Workers (Threads)** | The residents/employees | The active processes executing the application's code. These are covered in detail in the next chapter: [Thread (ThreadDesc)](02_thread__threaddesc__.md). |
| **Services** | Utilities/connections | Ways to interact with the outside world, provided via Portals. |

The `DomainDesc` structure holds all these pointers and status variables together, ensuring that Domain A has its own distinct resources completely separate from Domain B.

```c
// src/Headers/domain.h (Simplified DomainDesc structure)

typedef struct DomainDesc_s {
    jint numberOfLibs;
    LibDesc **libs;         // List of application code libraries
    char *domainName;       // Name of the sandbox (e.g., "WebSeverApp")

    GCDesc gc;              // Memory management specific to this Domain
    SchedDesc sched;        // Scheduling data
    struct ThreadDesc_s *threads; // List of active workers

    int state;              // Is the Domain ACTIVE, TERMINATING, FREE?
    u4_t id;                // Unique Domain identifier (ID)
    // ... many other fields ensuring isolation ...
} DomainDesc;
```

### The Special Case: DomainZero

While most Domains run user applications, there is one special, privileged Domain: **DomainZero**.

Using our apartment building analogy, if application Domains are the apartments, DomainZero is the building manager or landlord.

DomainZero is critical because it hosts all the core system services—the low-level utilities that every application might need (like CPU control, system-wide memory management, and Domain creation). Application Domains must communicate with DomainZero politely when they need system resources.

## Use Case: Creating an Application Sandbox

The critical action we take with Domains is creation—starting a new, isolated application. The main function responsible for this is `createDomain`.

When we call `createDomain`, we tell the microkernel the necessary initial parameters for the new isolated application, such as how much memory and code space it can use.

```c
// src/domain.c (Simplified call to create a new Domain)

DomainDesc *appDomain = createDomain(
    "GuestOS",          // Domain Name
    2097152,            // Heap Size (2MB)
    -1, -1, NULL, -1,   // GC configuration details (ignored for now)
    4096,               // Code memory limit (4KB)
    GC_IMPL_DEFAULT,    // Garbage Collector implementation
    NULL                // Scheduler information
);

// If appDomain is not NULL, the isolated sandbox is successfully created!
```

## Internal Walkthrough: The Creation Process

When an application needs a new Domain, the request always goes to DomainZero, which contains the necessary system manager services.

Here is a simplified view of how a new Domain (ClientApp) is prepared by the kernel:

```mermaid
sequenceDiagram
    participant Caller as Caller Domain
    participant D0_Manager as DomainZero Manager
    participant Kernel as JCore Kernel

    Caller->>D0_Manager: Request createDomain("ClientApp")
    Note over Caller,D0_Manager: Request crosses the isolation boundary.
    D0_Manager->>Kernel: Request specialAllocDomainDesc()
    Kernel->>Kernel: Finds free descriptor slot and assigns ID
    Kernel->>Kernel: Allocates dedicated, isolated memory areas (Heap/Code)
    Kernel-->>D0_Manager: Return new DomainDesc pointer
    D0_Manager->>D0_Manager: Initialize GC and Scheduler structures
    D0_Manager->>Caller: Return Domain handle (Proxy)
```

The process requires the kernel to perform two critical isolation steps:

### Step 1: Allocating the Descriptor

The kernel first finds an unused structure slot for the new Domain, assigning it a unique ID.

```c
// src/domain.c: specialAllocDomainDesc (Core logic)
DomainDesc *specialAllocDomainDesc()
{
    // Prevent interference while managing critical structures
    LOCK_DOMAINS; 
    
    // Check global limit
    if (numberOfDomains == MAX_NUMBER_DOMAINS)
        return NULL;

    // Find free memory slot for the descriptor structure
    // ... (Looping logic to find free slot) ...
    
    DomainDesc *d = /* Pointer to free slot */;
    
    memset(d, 0, sizeof(DomainDesc));
    d->state = DOMAIN_STATE_CREATING;
    d->id = currentDomainID++;
    numberOfDomains++;

    UNLOCK_DOMAINS;
    return d;
}
```

### Step 2: Resource Allocation and Initialization

Once the descriptor exists, the main `createDomain` function allocates the physical resources and sets up the resource management components within the Domain (like memory management).

```c
// src/domain.c: createDomain (Key isolation steps)
DomainDesc *createDomain(char *domainName, ...)
{
    DomainDesc *domain = specialAllocDomainDesc();
    
    // 1. Name and Metadata setup
    // ... (copies domainName and sets library limits) ...

    // 2. Allocating Isolated Memory
    domain->scratchMem = jxmalloc(DOMAIN_SCRATCHMEM_SIZE);
    // Code memory is also allocated and restricted here

    // 3. Setting up Local Managers
    gc_init(domain, ...);        // Sets up domain->gc structure
    sched_local_init(domain, 0); // Sets up domain->sched structure

    // 4. Ready for action
    domain->state = DOMAIN_STATE_ACTIVE;

    return domain;
}
```
Notice how `gc_init` and `sched_local_init` are called for *this specific Domain*. This means the memory manager (`GCDesc`) and the scheduling mechanism (`SchedDesc`) are configured to only operate within the boundaries of this new Domain, enforcing the isolation boundary.

## Conclusion and Next Steps

We have established that the Domain (`DomainDesc`) is the primary, isolated container for running applications in `jcore`, securely grouping memory, code, and control structures. The privileged DomainZero manages the creation and isolation of all other Domains.

However, a Domain is just a container—an apartment building with furniture and blueprints. It doesn't actually *do* anything until there are active workers moving around inside it.

In the next chapter, we will look inside the Domain and explore the active entity responsible for executing code: the Thread.

[Next Chapter: Thread (ThreadDesc)](02_thread__threaddesc__.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/domain.h), [[2]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Interface/zero.h), [[3]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Interface/zero_DomainManager.c), [[4]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/domain.c)</sup></sub>