# Chapter 6: Context Switching

In the last chapter, [Scheduler (SchedDesc)](05_scheduler__scheddesc__.md), we learned that the Scheduler is the traffic controller that decides when a [Thread (ThreadDesc)](02_thread__threaddesc__.md)'s time is up and which Thread should run next.

But how does the system *actually* make that switch? If Thread A is currently running on the CPU, how can we instantly pause it, save its place, and immediately start Thread B running exactly where it left off, all in less than a blink of an eye?

This low-level, critical operation is called **Context Switching**.

---

## The Instant Handoff: What is Context Switching?

Context Switching is the fundamental, lightning-fast mechanism that allows `jcore` (and any operating system) to achieve **multitasking**.

Imagine two chefs (Thread A and Thread B) working in a kitchen (the CPU). They share all the same equipment and counter space.

When the manager (the Scheduler) tells Chef A to stop and Chef B to start:

1.  **Chef A must save everything:** All ingredients being used, the current recipe page, and all immediate notes must be written down and stored away in their private locker. This "locker" is the Thread's **Context**.
2.  **Chef B must retrieve everything:** Chef B must go to their locker, retrieve their saved ingredients, recipe page, and notes, and set everything up on the counter.
3.  **Start running:** Chef B immediately starts cooking from the exact spot they paused last time.

In computing terms, the "Context" is the complete snapshot of the CPU's state—the registers, the instruction pointer, and the flags—that defines what the thread was doing at the precise moment it was paused.

### The Context Descriptor (`ContextDesc`)

We saw the `ContextDesc` briefly in [Chapter 2: Thread (ThreadDesc)](02_thread__threaddesc__.md). It is a simple array that holds the values of all vital CPU components needed to resume the thread.

| Register (CPU Component) | `ContextDesc` Offset | Purpose in Switch |
| :--- | :--- | :--- |
| **EIP** (Instruction Pointer) | `PCB_EIP` (48) | The exact line of code to run next. **CRITICAL!** |
| **ESP** (Stack Pointer) | `PCB_ESP` (28) | Where the stack data ends (local variables). |
| **EAX, EBX, ECX, EDX** | `PCB_EAX...` (44, 32, 40, 36) | General purpose registers storing active calculation results. |
| **EFLAGS** (Flags Register) | `PCB_EFLAGS` (52) | Status of the CPU (e.g., if interrupts are enabled). |

The `jcore` kernel uses highly optimized Assembly language routines to quickly copy these 14 values (the `ContextDesc` array) between the CPU and the Thread's memory location.

```c
// src/Headers/context.h (Simplified ContextDesc structure)

// Offsets define the location of the register value in the array
#define PCB_EIP 12   // 48 bytes offset
#define PCB_ESP 7    // 28 bytes offset
// ... other register definitions ...

// The descriptor is an array of 14 32-bit (unsigned long) words
typedef unsigned long ContextDesc[14]; 
```

---

## Use Case: Switching from Thread A to Thread B

A Context Switch happens every time the [Scheduler](05_scheduler__scheddesc__.md) makes a decision to stop the current thread and start a new one.

Let's trace what happens when the kernel switches from `Thread A` to `Thread B`. The core function responsible for this exact save-and-restore process is `internal_switch_to`.

### 1. Saving Thread A's Context

When `internal_switch_to` is called, the first thing it must do is save the current CPU's state into Thread A's `ThreadDesc` structure. This routine is written in Assembly language because high-level C code cannot directly access and manipulate the CPU registers efficiently enough.

The Assembly code performs a sequence of `movl` (move long) instructions to copy the register contents one by one.

```assembly
// src/Assembly/switch.S (Simplified SAVE block)

internal_switch_to: 
	/* Save eflags */
	cli 

	movl    4(%esp),%ecx	/* Get pointer to Thread A's struct */
	movl	THREAD_PPCB(%ecx),%ecx /* Get ContextDesc pointer */

	/* Save the return address (EIP) */
	movl	0(%esp),%eax			
	movl	%eax,PCB_EIP(%ecx) 
	
	/* Save stack pointer (ESP) */
	movl	%esp,%eax
	addl	$4, %eax
	movl	%eax, PCB_ESP(%ecx)
	
	/* Save base pointer, index registers, etc. */
	movl	%ebp,PCB_EBP(%ecx)
	movl	%esi,PCB_ESI(%ecx)
	movl	%edi,PCB_EDI(%ecx)
	
	/* Save the EFLAGS register */
	pushf
	popl    PCB_EFLAGS(%ecx)
// ... (The rest of the registers are saved) ...
```

**Key Takeaway:** By saving the `EIP` (Instruction Pointer), the system knows exactly where to return to in Thread A's code when it runs again.

### 2. Restoring Thread B's Context

Once Thread A is securely saved, the switch routine looks up Thread B's `ContextDesc` (which was saved during Thread B's last preemption) and reverses the process: it loads the values from Thread B's memory back into the CPU registers.

This instantly makes the CPU adopt Thread B's identity, as if Thread B had been running all along.

```assembly
// src/Assembly/switch.S (Simplified RESTORE block)

// ... (Switching current thread pointers happens here) ...

	/* Restore context from Thread B */
	movl	THREAD_PPCB(%ecx),%edx /* Get ContextDesc pointer for B */

	/* Restore Stack Pointer (ESP) */
	movl	PCB_ESP(%edx),%esp 
	
	/* Push EIP and EFLAGS onto the stack */
	pushl	PCB_EIP(%edx) 
	pushl	PCB_EFLAGS(%edx) 
	
	/* Restore General Purpose Registers */
	movl	PCB_EDI(%edx),%edi
	movl	PCB_ESI(%edx),%esi
	movl	PCB_EBP(%edx),%ebp
	// ... (Restoring EAX, EBX, ECX, EDX) ...

	/* Restore EFLAGS from stack, re-enabling interrupts */
	popf 
	
	ret /* Executes EIP address just pushed onto stack */
```

The final `ret` (return) instruction is the magic moment. Since the assembly routine pushed Thread B's saved `EIP` onto the CPU stack, executing `ret` forces the CPU to jump to that saved instruction address, and **Thread B starts executing immediately.**

## Internal Workflow Visualization

Here is the entire process of the context switch orchestrated by the [Scheduler](05_scheduler__scheddesc__.md), mediated by the low-level Assembly code.

```mermaid
sequenceDiagram
    participant ThA as Thread A (Running)
    participant Kernel as JCore Kernel (C Code)
    participant ASM as Assembly Routines
    participant ThB as Thread B (Paused)

    ThA->>Kernel: Time Slice Expires (or Blocked Call)
    Kernel->>ASM: internal_switch_to(Thread A, Thread B)
    Note over ASM: Step 1: Saving Thread A's Context
    ASM->>ThA: Save CPU Registers (EIP, ESP, EAX...) into ThA.Context
    Note over ASM: Step 2: Restoring Thread B's Context
    ASM->>ThB: Load ThB.Context (EIP, ESP, EAX...) into CPU Registers
    ASM->>ASM: Execute 'ret' instruction
    Note over ASM,ThB: CPU jumps to ThB's saved EIP
    ThB->>ThB: Thread B resumes execution
```

### The Fast Path: `destroy_switch_to`

Sometimes, a Context Switch is required when the Thread being paused is actually being **destroyed** (e.g., if it completed its work, or was terminated).

In this specific case, the kernel does *not* need to waste time saving the state of the dying thread. The kernel uses a variant called `destroy_switch_to`.

```c
// Simplified C function that uses the destroy variant
jint destroy_switch_to(ThreadDesc ** current, ThreadDesc * to);

// src/Assembly/switch.S
	.globl	destroy_switch_to
destroy_switch_to:	
	/* ... No saving of current thread's state occurs here ... */
	
	/* Only jump straight to restoring the new thread's context */
	movl	8(%esp),%ecx			/* New thread (B) */
	
	// ... (Restoration logic, identical to the end of internal_switch_to) ...
```

The `destroy_switch_to` routine skips the entire Save block (Step 1) and jumps straight to the Restore block (Step 2). Since Context Switching is the highest-frequency operation in any OS, even skipping a few dozen instructions makes the kernel significantly faster and more efficient.

---

## Conclusion and Next Steps

Context Switching is the low-level, invisible magic that enables `jcore`'s multitasking. It is implemented in highly optimized Assembly language routines that instantly save the CPU state into a `ContextDesc` array and restore the state of the next [Thread](02_thread__threaddesc__.md) to run. This seamless handoff, driven by the [Scheduler](05_scheduler__scheddesc__.md), ensures system responsiveness and concurrency across all isolated [Domains](01_domain__domaindesc__.md).

We have now covered how code runs, how it's managed, and how it switches. The next major topic addresses the system's memory resources. When threads create many temporary objects, who cleans up the resulting memory mess?

In the next chapter, we will introduce the component responsible for automatic memory management: the **Garbage Collector**.

[Next Chapter: Garbage Collector (GC)](07_garbage_collector__gc__.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Assembly/call.S), [[2]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Assembly/switch.S), [[3]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/context.h), [[4]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/lowlevel.h)</sup></sub>