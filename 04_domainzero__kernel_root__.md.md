# Chapter 4: DomainZero (Kernel Root)

In the previous chapters, we introduced the concept of secure isolation using the [Domain (DomainDesc)](01_domain__domaindesc__.md) and the active workers within them, the [Thread (ThreadDesc)](02_thread__threaddesc__.md). We also learned how these isolated Domains can communicate safely using [Portals / Services (Proxy/DEPDesc)](03_portal___service__proxy_depdesc__.md), where the kernel acts as a secure intermediary.

But who is in charge of the kernel? Who manages the Portals? Who starts the entire system?

The answer lies with the most crucial and privileged component of `jcore`: **DomainZero**, often simply called the Kernel Root.

---

## The Foundation: What is DomainZero?

If every application lives in its own secure Domain (like an apartment), **DomainZero** is the physical foundation, the building structure, and the central administrative office of the entire operating system.

DomainZero (or D0) is a special Domain that is:

1.  **The First Initialized:** It's the first Domain that the system sets up when the machine boots.
2.  **The Most Privileged:** It runs the kernel's core, low-level code that standard applications are strictly forbidden from touching.
3.  **The System Supervisor:** It hosts all essential system services that every other Domain needs to function (like memory management, device access, and Domain creation).

Crucially, **DomainZero is the entire microkernel runtime environment wrapped inside a single Domain structure.** This structure allows the kernel itself to use the same security and communication mechanisms ([Portals](03_portal___service__proxy_depdesc__.md)) that user applications use, ensuring a consistent design.

### Key Roles of DomainZero

| Role | Analogy | Description in `jcore` |
| :--- | :--- | :--- |
| **Bootstrapper** | Starting the engine | Handles the very first CPU setup, interrupts, and initializes the core internal data structures. |
| **Service Host** | The utility provider | Hosts critical system services like the `NamingService`, `DomainManager`, and `MemoryManager`. |
| **Isolation Enforcer** | The security guard | Validates and manages all interactions and data transfers that cross Domain boundaries via Portals. |
| **Device Manager** | The hardware access | Provides safe, virtualized access to physical devices (disk, network, timer) via emulation portals. |

---

## Use Case: Creating a New Domain

In [Chapter 1](01_domain__domaindesc__.md), we saw that creating a new Domain (a new application sandbox) requires calling `createDomain`. This function is not run by your application—it is a secure **service** provided by DomainZero.

**Scenario:** User Application Domain (D1) wants to start a new application Domain (D2).

D1 must talk to the `DomainManager` service, which lives securely inside DomainZero.

### The Role of DomainZero in Domain Creation

1.  **D1 sends a request:** D1 sends a secure Portal call to the Domain Manager Proxy object it holds.
2.  **D0 Kernel Intercepts:** The kernel handles the context switch and secure copying of parameters into DomainZero's memory space.
3.  **D0 Executes Logic:** A service [Thread](02_thread__threaddesc__.md) inside DomainZero runs the C code function `domainManager_createDomain`.
4.  **D0 Allocates Resources:** DomainZero uses its privileged access to allocate the descriptor and physical memory for the *new* Domain (D2).
5.  **D0 Returns Proxy:** DomainZero securely sends back a Proxy object representing D2 to D1.

This process ensures that D1, the client, never touches the critical system structures or raw memory allocations; only the trusted code inside DomainZero does the dangerous work.

```mermaid
sequenceDiagram
    participant D1 as Client Domain
    participant D0_Manager as DomainManager (In DomainZero)
    participant Kernel as JCore Kernel (Privileged Code)

    D1->>D0_Manager: Request createDomain("NewApp") via Proxy
    Note over D1,Kernel: Kernel handles secure transfer into D0.
    D0_Manager->>Kernel: Call underlying C function (e.g., specialAllocDomainDesc)
    Kernel->>Kernel: Allocate isolated resources for "NewApp"
    Kernel-->>D0_Manager: Return New Domain Pointer
    D0_Manager->>D1: Return New Domain Proxy (D2)
```

The C code that runs inside DomainZero to manage core functions like this is highly privileged and lives in files like `zero.c` and `zero_CPUManager.c`.

### Initializing the System: `start_domain_zero`

When `jcore` boots, the entire system starts with a single initial [Thread](02_thread__threaddesc__.md) executing the `main` function, which quickly calls `start_domain_zero`.

This function is responsible for turning the low-level machine state into the secure, isolated `jcore` environment.

```c
// src/main.c (Inside main and start_domain_zero - simplified)

void start_domain_zero()
{
    DISABLE_IRQ; // No interruptions during critical setup

    // 1. Hardware Setup (CPU, Timer, Interrupts)
    setTimer();
    sti(); // Enable interrupts for the first time

    // 2. Load Core System Code (zero.jll)
    lib = load(domainZero, "zero.jll");
    zeroLib = lib->sharedLib;

    // 3. Initialize all system Portals (DEPDescs)
    init_zero_from_lib(domainZero, lib->sharedLib); 
    
    // 4. Create the first user Domain (Init) using the newly created manager
    domainManager_createDomain(... "Init" ...);

    // 5. Cleanup and exit this initial thread
    thread_exit(); 
}
```

The call to `init_zero_from_lib` is crucial, as it registers all the essential, hard-coded system services (like the Naming Service, CPU Manager, etc.) as [Portals](03_portal___service__proxy_depdesc__.md) within DomainZero.

---

## Hosting Core Services

DomainZero hosts dozens of vital services. These services are initialized using specialized C functions that create the `DEPDesc` (the entry point for the service) and register the Proxy so other Domains can find and use it.

When DomainZero sets up the `CPUManager` service (which handles low-level thread control, yielding, and creating new threads), it uses a function called `init_cpumanager_portal`.

```c
// src/Interface/zero_CPUManager.c (Initialization)

void init_cpumanager_portal()
{
    init_zero_dep_without_thread(
        "jx/zero/CPUManager", // Interface class name
        "CPUManager",         // The name clients use to look it up
        cpuManagerMethods,    // The list of functions this service offers
        sizeof(cpuManagerMethods), 
        "<jx/zero/CPUManager>"
    );
}
```

This short function does all the setup necessary to create the service endpoint inside DomainZero and registers it globally under the name "CPUManager".

### Example: The `cpuManager_unblock` function

One method provided by the CPUManager is `cpuManager_unblock`. When an application Domain (D1) calls this method via its Proxy to wake up a blocked thread, the actual execution happens here, inside DomainZero, using kernel privileges.

```c
// src/Interface/zero_CPUManager.c (Simplified unblock logic)

jboolean _cpuManager_unblock(ThreadDesc * cpuState)
{
    DISABLE_IRQ;
    
    // Check if the thread is actually blocked in the way we expect
    if (cpuState->state != STATE_BLOCKEDUSER) {
        cpuState->unblockedWithoutBeingBlocked = 1;
        ret = JNI_FALSE;
    } else {
        // If it is blocked, call the internal kernel function to wake it up
        threadunblock(cpuState); 
        ret = JNI_TRUE;
    }
    
    RESTORE_IRQ;
    return ret;
}
```
Notice the use of `DISABLE_IRQ` and `RESTORE_IRQ`. Because DomainZero handles low-level tasks like thread management, it frequently needs to temporarily disable interrupts to ensure that no other CPU action interferes with critical internal data structures, highlighting its unique, high-privilege status.

---

## Conclusion and Next Steps

DomainZero is the unprivileged root of the `jcore` microkernel. It is the first Domain initialized, it holds all kernel-level C code, and it provides all fundamental system services to user Domains via secure [Portals](03_portal___service__proxy_depdesc__.md). By strictly isolating the kernel's privileged code within DomainZero, `jcore` enforces system integrity and security.

We have now covered the primary entities in the `jcore` environment: Domains, Threads, Portals, and the privileged DomainZero. These active workers and service requests must be managed and coordinated efficiently so all applications get a fair share of the CPU time.

The component responsible for coordinating all these active [Threads](02_thread__threaddesc__.md) across Domain boundaries is the **Scheduler**, which we will explore next.

[Next Chapter: Scheduler (SchedDesc)](05_scheduler__scheddesc__.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Interface/zero.c), [[2]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Interface/zero.h), [[3]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Interface/zero_CPUManager.c), [[4]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/main.c)</sup></sub>