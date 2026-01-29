# Chapter 2: Thread (ThreadDesc)

In [Chapter 1: Domain (DomainDesc)](01_domain__domaindesc__.md), we established that the **Domain** is the secure container—the isolated apartment building—that holds all the resources (memory, code) for an application.

But an empty apartment, no matter how secure, doesn't do anything. To execute code and perform work, we need active entities inside that container.

In `jcore`, the active entity that executes code is the **Thread**.

---

## The Active Worker: What is a Thread?

If the Domain is the high-level application boundary (the secure sandbox), the Thread is the low-level unit of execution that the CPU directly interacts with.

Think of a Domain as a company. It owns the building and resources. The Threads are the individual employees who perform tasks, read instructions, and use the company's resources.

Every action your application takes—handling a network request, performing a calculation, or waiting for a disk operation—is done by one or more Threads running inside your [Domain (DomainDesc)](01_domain__domaindesc__.md).

### The Thread Descriptor (`ThreadDesc`)

Internally, every Thread is represented by a structure called `ThreadDesc` (Thread Descriptor). This structure holds the complete, instantaneous state of the worker.

When a Thread is running, the CPU is executing its instructions. When the microkernel needs to pause Thread A and start Thread B (a process called [Context Switching](06_context_switching_.md)), it must save everything about Thread A so it can resume exactly where it left off.

The `ThreadDesc` is where this crucial "save state" data is stored.

| Component | Analogy | Description in `jcore` |
| :--- | :--- | :--- |
| **Context** | The Worker's Brain | A structure (`ContextDesc`) holding the CPU registers (like EAX, EIP, EFLAGS) when the thread was paused. Essential for resuming execution. |
| **Stack** | The Scratchpad/Notes | The memory area where function calls and local variables are stored. Defines the path of execution. |
| **State** | Status | Whether the worker is `RUNNABLE`, `SLEEPING`, or `WAITING`. This status is used by the [Scheduler (SchedDesc)](05_scheduler__scheddesc__.md). |
| **Domain Link** | Workplace ID | A pointer back to the specific [Domain (DomainDesc)](01_domain__domaindesc__.md) that owns this Thread. |

The most vital component here is the **Context** (stored in the `ContextDesc` array), because it contains the **Instruction Pointer (EIP)**, which tells the CPU exactly what line of code to execute next.

```c
// src/Headers/thread.h (Simplified ThreadDesc structure)

typedef struct ThreadDesc_s {
    ContextDesc *contextPtr;    // Pointer to the CPU context snapshot
    u4_t *stack;                // Low address of the stack
    u4_t *stackTop;             // High address of the stack
    u4_t state;                 // Running, Sleeping, Waiting (STATE_RUNNABLE, etc.)
    DomainDesc *domain;         // Which Domain owns this worker
    ContextDesc context;        // The CPU registers state storage
    // ... scheduling and portal communication fields ...
    u4_t id;                    // Unique Thread ID within the Domain
} ThreadDesc;
```

---

## Use Case: Making a Domain Run Code

When a Domain is first created (as discussed in Chapter 1), it needs at least one initial Thread to start executing the application's main function.

The function responsible for starting a new worker is `createThread`.

```c
// Simplified Call to start a new Thread

// Get our current Domain (the container)
DomainDesc *myDomain = curdom(); 

// Create a new worker in our Domain
ThreadDesc *worker = createThread(
    myDomain,                   // The Domain the worker belongs to
    &start_initial_thread,      // The starting function address
    NULL,                       // Starting parameter
    STATE_RUNNABLE,             // Initial state: Ready to run!
    0                           // Scheduling parameters
);

// The 'worker' Thread is now ready to be scheduled by the kernel.
```

### Internal Walkthrough: Thread Creation

When `createThread` is called, the system must set up the `ThreadDesc` and prepare the stack so that when the CPU eventually starts running this Thread, it jumps directly to the specified starting function (`start_initial_thread` in the example above).

The process requires several steps managed by the kernel helper functions:

```mermaid
sequenceDiagram
    participant Caller as Caller Domain (App)
    participant Kernel as JCore Kernel
    participant D as Domain (Target Container)
    participant T as New ThreadDesc

    Caller->>Kernel: Request createThread(start_function)
    Note over Kernel: Allocates ThreadDesc & Stack inside D's memory limit.
    Kernel->>T: Initialize Context (The Brain)
    Kernel->>T: Prepare Stack (Set up 'thread_exit' and 'start_function')
    T->>T: Set State = STATE_RUNNABLE
    Kernel->>D: Link T into Domain's thread list
    Kernel-->>Caller: New Thread handle returned
```

### Deep Dive: Setting up the Execution Context

The most complex part of creating a Thread is preparing its `ContextDesc`—the snapshot of the CPU registers. The system must set the Instruction Pointer (EIP) to the function the thread should start at, and set the Stack Pointer (ESP) to the top of its newly allocated stack space.

#### 1. Initializing CPU Registers (`pcb_init`)

The `pcb_init` function clears many registers and sets essential security/access controls (Segment Registers, like `KERNEL_DS`). Crucially, it sets the initial EFLAGS register:

```c
// src/thread.c: pcb_init (Setting up CPU snapshot)

void pcb_init(ThreadDesc * thread)
{
    // Initialize required segment registers
    thread->context[PCB_GS] = KERNEL_DS;
    thread->context[PCB_FS] = KERNEL_DS;
    
    // Clear general purpose registers (EAX, EBX, etc.)
    // ... (setting other registers to 0) ...
    
    // Set EFLAGS: The '0x200' bit is the Interrupt Flag,
    // ensuring the thread can be pre-empted/paused by the kernel.
    thread->context[PCB_EFLAGS] = 0x00000212; 
}
```
If we didn't set the Interrupt Flag (bit 0x200), the [Scheduler (SchedDesc)](05_scheduler__schedc.md) couldn't pause the thread, and it would hog the CPU!

#### 2. Preparing the Stack and Entry Point

The `createThreadInMem` function uses the `pcb_init` results and sets the two variables that define *where* the thread starts executing:

1.  **PCB_EIP:** The function address to jump to.
2.  **PCB_ESP:** The pointer to the top of the new stack.

The stack is set up with two specific entries: first, the `thread_exit` function (what happens when the thread is finished), and second, the actual starting parameters and the return address.

```c
// src/thread.c: createThreadInMem (Key steps)

ThreadDesc *createThreadInMem(DomainDesc * domain, thread_start_t thread_start, ...)
{
    // ... (Allocation of ThreadDesc and Stack) ...

    u4_t *sp1 = thread->stackTop; // Start at the top of the stack
    
    // 1. Stack setup: Push 'thread_exit' function
    *--sp1 = (u4_t) thread_exit;
    // 2. Stack setup: Push parameter for the start function
    *--sp1 = (u4_t) param; 
    
    // Initialize the CPU register state
    pcb_init(thread); 
    
    // CRITICAL: Tell the CPU where to start:
    thread->context[PCB_EIP] = (u4_t) thread_start; // Set entry function
    thread->context[PCB_ESP] = (u4_t) sp1;         // Set initial stack pointer

    thread->state = STATE_RUNNABLE; 
    // ... (Linking logic) ...
    
    return thread;
}
```

Once this structure is initialized and the state is set to `STATE_RUNNABLE`, the thread is placed on the run queue, waiting for the [Scheduler (SchedDesc)](05_scheduler__scheddesc__.md) to give it CPU time.

---

## Conclusion and Next Steps

The Thread (`ThreadDesc`) is the active worker within an isolated [Domain (DomainDesc)](01_domain__domaindesc__.md). It carries the stack and the complete CPU execution state (`ContextDesc`), allowing the kernel to stop, save, and later resume its work seamlessly. Threads spend their lifecycle moving between different states (running, blocked, sleeping), all managed by the [Scheduler (SchedDesc)](05_scheduler__scheddesc__.md).

Now that we have isolated workers executing code inside their separate domains, a new challenge arises: **How do these isolated workers communicate safely with workers in other Domains?**

This secure communication mechanism is provided by **Portals**, which we will cover in the next chapter.

[Next Chapter: Portal / Service (Proxy/DEPDesc)](03_portal___service__proxy_depdesc__.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/context.h), [[2]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/lowlevel.h), [[3]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/thread.h), [[4]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/thread.c)</sup></sub>