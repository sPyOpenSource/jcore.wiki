# Chapter 5: Scheduler (SchedDesc)

In [Chapter 4: DomainZero (Kernel Root)](04_domainzero__kernel_root__.md), we saw how the core system manager resides in the privileged DomainZero. We also know that we have many active workers, the [Threads (ThreadDesc)](02_thread__threaddesc__.md), spread across many isolated [Domains (DomainDesc)](01_domain__domaindesc__.md).

If you have ten applications running, all trying to use the CPU at the same time, who decides which one runs next? What happens if one application gets stuck in an infinite loop?

The essential task of coordinating, pausing, and resuming all active workers is handled by the **Scheduler**.

---

## The Shift Manager: What is the Scheduler?

The Scheduler is the operating system's traffic controller. Its primary job is to ensure that every active Thread gets a fair share of the CPU time, that the system remains responsive, and that high-priority work (like handling a network packet) interrupts lower-priority work (like a background calculation).

In `jcore`, the scheduling policy and associated data structures are referred to abstractly as the **SchedDesc** (Scheduler Descriptor).

### The Scheduling Challenge

Imagine a central factory machine (the CPU) that needs to process work from three different companies (Domain 1, Domain 2, Domain 3).

The Scheduler must answer two critical questions constantly:

1.  **Which Company Next?** (Global Scheduling): Which Domain should be allowed to run its code right now?
2.  **Which Worker Next?** (Local Scheduling): Once Domain 2 is chosen, which of its internal Threads (Thread A, B, or C) should execute?

`jcore` addresses this using a highly flexible **Two-Level Scheduling System**.

| Level | Abstraction Managed | Responsibility | Implementation Policy |
| :--- | :--- | :--- | :--- |
| **Global** | Domains (`DomainDesc`) | Decides which Domain gets CPU time globally. | Often traditional Round Robin (RR) in C code. |
| **Local** | Threads (`ThreadDesc`) | Decides which Thread runs *within* the selected Domain. | Pluggable; can be C-based or sophisticated Java code. |

The `SchedDesc` structure within each [Domain (DomainDesc)](01_domain__domaindesc__.md) holds the information needed for this local management.

---

## Use Case: Handling a Time Slice Expiration

The most common job for the Scheduler is preemption—stopping a currently running Thread because its allocated time has run out, and passing control to someone else.

In `jcore`, every Thread is given a small burst of CPU time, called a **time slice**. When this slice expires, an interrupt fires (usually from a timer device) that forces the kernel to pause the current execution.

**Scenario:** Thread A (in Domain 1) is running, and its time slice ends.

### 1. The Trigger: The Timer Interrupt

A timer device sends an interrupt to the CPU. The CPU is immediately taken away from Thread A, and the kernel’s interrupt handler takes control. The handler’s job is to call the scheduler entry point: `Sched_preempted`.

```c
// src/sched.h (Global Scheduler Interface)

/* running thread's timeslice is over */
void Sched_preempted(); 
```

### 2. The Internal Walkthrough: Preemption

The `Sched_preempted` function (often implemented in kernel code like `sched_global_rr.c` for Round Robin) performs the following crucial steps:

```mermaid
sequenceDiagram
    participant Clock
    participant Kernel as JCore Kernel (Global RR)
    participant D1_Sched as Domain 1 Scheduler
    participant D2_Sched as Domain 2 Scheduler
    
    Clock->>Kernel: Timer Interrupt (Time Slice Expired)
    Note over Kernel: Current Thread A state is saved.
    Kernel->>D1_Sched: preempted(Thread A)
    D1_Sched->>D1_Sched: Re-queue Thread A locally.
    Kernel->>Kernel: Append Domain 1 to Global Run Queue
    Kernel->>Kernel: Select Next Domain (Domain 2)
    Kernel->>D2_Sched: activated()
    D2_Sched->>D2_Sched: Choose Thread B (local policy)
    Kernel->>Kernel: Load Thread B state and Resume
```

The key steps in the C implementation of the global scheduler focus on saving the CPU state (which we will cover in [Chapter 6: Context Switching](06_context_switching_.md)), and updating the run queues.

#### Step A: Save State and Notify Local Scheduler

First, the current Thread's CPU registers are saved back into its [ThreadDesc](02_thread__threaddesc__.md) structure using `save_state()`. Then, the global scheduler notifies the local scheduler of the preemption:

```c
// src/sched_global_rr.c (Simplified Sched_preempted)

void Sched_preempted()
{
    DomainDesc *domain = curdom();
    
    // 1. Tell the local scheduler that the thread was paused
    SCHED_RR_MEM(domain).local.preempted(domain, curthr());
    
    // 2. Put the current Domain back in line globally
    queue_append(domain); 
    
    // 3. Find the next runnable Domain and switch to it
    activateNext(NULL); 
}
```

The `activateNext(NULL)` function then looks at the global run queue, removes the next Domain (say, D2), and initiates the transition, which results in loading Thread B's state and running D2's code.

---

## The Pluggable Scheduler: Java Flexibility

The most powerful feature of the `jcore` scheduling model is its extensibility. While the Global Domain scheduling might be a simple Round Robin implemented in trusted C code for speed, the **Local Thread Scheduling** can be implemented by the application developer themselves, using safe Java code.

This pluggable scheduler mechanism is enabled by special descriptor structures like `HLSchedDesc` (High-Level Scheduler Descriptor) which live inside the [Domain (DomainDesc)](01_domain__domaindesc__.md).

### The HLSchedDesc Structure

The `HLSchedDesc` doesn't contain the scheduling *logic* itself, but rather a set of pointers (method IDs) that the low-level C kernel can use to invoke the Java scheduling logic running inside that Domain.

It acts as a secure bridge, allowing the kernel to tell the Java scheduler, "A Thread was blocked," or, "A new Thread was created."

```c
// src/Headers/javascheduler.h (Simplified HLSchedDesc)

typedef struct HLSchedDesc_s {
	ObjectDesc *SchedObj;   // Pointer to the actual Java scheduler object
	ThreadDesc *SchedThread;

	// Pointers to Java methods the kernel can call:
	java_method1_t preempted_code;
	java_method1_t interrupted_code;
	java_method1_t yielded_code;
	java_method1_t unblocked_code;
	java_method1_t created_code;
	// ... other status handlers ...
} HLSchedDesc;
```

When the C kernel calls `SCHED_RR_MEM(domain).local.preempted(domain, thread)`, and that domain is using a Java scheduler, the kernel actually uses the `preempted_code` pointer in the `HLSchedDesc` to securely execute the Java method that handles the preemption!

This means the actual decision of which Thread to run next *inside* Domain 1 (Priority Queue? Real-Time policy?) is determined by application-level Java code, granting immense flexibility without compromising the stability of the core kernel.

### Handling State Transitions

The SchedDesc manages the lifecycle of a Thread by monitoring and reacting to state changes. When a Thread moves from one state to another (e.g., from `STATE_RUNNABLE` to `STATE_SLEEPING`), the kernel informs the Scheduler, which then updates its internal queues.

| Kernel Action | Thread State Change | SchedDesc Function Called | Resulting Action |
| :--- | :--- | :--- | :--- |
| **Timer Interrupt** | `RUNNABLE` -> `RUNNABLE` (paused) | `Sched_preempted` | Re-queues the Domain/Thread for later. |
| **API Call (e.g., wait())**| `RUNNABLE` -> `BLOCKED` | `Sched_block` | Removes the Domain/Thread from the active queue. |
| **API Call (e.g., notify())**| `BLOCKED` -> `RUNNABLE` | `Sched_unblock` | Puts the Domain/Thread back on the active queue. |

The crucial `Sched_block` function, for example, sets the Thread's state to blocked and immediately triggers the context switch to find a new Thread to run, preventing the current Thread from consuming any more CPU time until it is explicitly unblocked.

```c
// src/sched_global_rr.c (Simplified Sched_block)

void Sched_block(u4_t state)
{
    // 1. Set the current Thread state (e.g., STATE_WAITING)
    curthr()->state = state; 
    
    // 2. Notify the local scheduler
    SCHED_RR_MEM(domain).local.blocked(domain, curthr());
    
    // 3. Save current CPU state
    save_state(); 
    
    // 4. Activate the next runnable domain/thread
    activateNext(domain);
}
```

---

## Conclusion and Next Steps

The Scheduler (`SchedDesc`) is the coordinating intelligence of `jcore`, responsible for managing CPU time allocation across isolated [Domains (DomainDesc)](01_domain__domaindesc__.md) and their internal [Threads (ThreadDesc)](02_thread__threaddesc__.md). Its two-level structure (Global C-based domain management and pluggable Local Java-based thread management) provides necessary performance and immense flexibility.

Every time the Scheduler switches from Thread A to Thread B, a complex low-level operation called **Context Switching** must occur to save and restore the complete execution state. This vital, instantaneous operation is the subject of our next chapter.

[Next Chapter: Context Switching](06_context_switching_.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/javascheduler.h), [[2]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/sched.h), [[3]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/thread.h), [[4]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/sched_global_rr.c)</sup></sub>