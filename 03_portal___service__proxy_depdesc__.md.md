# Chapter 3: Portal / Service (Proxy/DEPDesc)

In [Chapter 1: Domain (DomainDesc)](01_domain__domaindesc__.md), we learned about the **Domain** as a secure, isolated container. In [Chapter 2: Thread (ThreadDesc)](02_thread__threaddesc__.md), we introduced the **Thread**, the active worker inside that container.

Now we face a crucial problem: If Domains are perfectly isolated, how does an application running in **Domain A** ask for help or use a system function provided by a powerful Domain like [DomainZero (Kernel Root)](04_domainzero__kernel_root__.md)?

Direct communication is forbidden, as that would break the fundamental security isolation of `jcore`.

The solution is the secure, standardized communication mechanism called a **Portal**.

---

## The Secure Connection: Portal / Service

A Portal (also called Inter-Domain Communication or IPC) is the system `jcore` uses to allow isolated Domains to talk to each other safely.

Think of Domains A and B as countries. They want to trade or share information, but they can't just let citizens cross the border randomly. Instead, they establish a highly controlled diplomatic communication channel.

In `jcore`, every time a Thread in one Domain wants to call a method or request a service in another Domain, it uses two specialized structures that serve as endpoints for this secure channel:

| Component | Domain Side | Role in Communication |
| :--- | :--- | :--- |
| **Proxy** | Client Domain | The local representation of the remote service. It is the "secure phone line" used to initiate the request. |
| **DEPDesc** | Server Domain | **D**omain **E**ntry **P**oint **Desc**riptor. This defines the specific service and manages the queue of waiting requests. |

When a client uses a `Proxy` (the Portal), the entire call is intercepted by the kernel, which then acts as a secure messenger, ensuring data and control flow safely across the Domain boundary to the `DEPDesc`.

## Use Case: Looking up a Service

Let's say **Domain A** (a user application) needs the system's "Naming Service" (provided by [DomainZero (Kernel Root)](04_domainzero__kernel_root__.md)) to find a resource.

Domain A cannot directly access DomainZero's internal memory or functions. Instead, Domain A holds a **Proxy** object that represents that service.

### 1. The Client Side: Proxy (The Portal)

To the programmer in Domain A, making a portal call looks exactly like calling a local function on a local object.

```c
// Domain A code (Client side)

// 1. Get the Proxy object representing the Naming Service
Proxy *namingProxy = lookupPortal("NamingService");

// 2. Call a method on the proxy object
ObjectDesc *ret = naming_lookup(namingProxy, "file_system_manager"); 

// The 'ret' object is the result copied back into Domain A.
```

When `naming_lookup` is called on the `namingProxy`, the **Proxy** object has special code inside its function table (vtable) that does *not* execute local code. Instead, it executes a system routine called `send_portalcall`.

```c
// src/portal.c (The entry point inside the proxy object)
// Simplified view of how the Proxy triggers the kernel

// The call is intercepted by this function:
jint send_portalcall(jint methodIndex, jint numParams, jint ** paramlist)
{
    // ... Setup required by the Kernel ...

    // CRITICAL: Stop the current Thread and hand off control!
    Sched_portal_handoff_to_receiver(targetServiceThread);
    
    // ... (Execution resumes here later) ...
    return (jint) curthr()->portalReturn;
}
```

This `send_portalcall` function is where the magic happens: the client [Thread (ThreadDesc)](02_thread__threaddesc__.md) stops running, its state is saved, and the request is packaged for transit.

## The Secure Transfer: The Kernel's Role

The kernel takes over immediately after the `send_portalcall` is triggered. Its main jobs are:

1.  **Stop the Sender:** The client Thread is blocked (set to a waiting state, like `STATE_PORTAL_WAIT_FOR_RET`).
2.  **Locate the Service:** Identify the correct **DEPDesc** (Service) in the target Domain.
3.  **Secure Data Transfer:** Copy parameters (data objects) from the sender's memory (Domain A) into the receiver's memory (Domain B/DomainZero). This is the crucial security step.

### Data Isolation and Copying (`copy_reference`)

In `jcore`, you cannot just pass a pointer (memory address) across Domains. If Domain A passes a pointer to Domain B, Domain B could read or modify Domain A's data, violating isolation.

The kernel ensures this never happens by performing a deep **copy** of all reference-type parameters using the function `copy_reference`.

```c
// src/portal.c (Simplified copying logic inside the kernel)

ObjectDesc *copy_reference(DomainDesc * src, DomainDesc * dst, ObjectDesc * ref, u4_t * quota)
{
    if (src == dst) {
        // Optimization: No copy needed if calling locally
        return ref;
    }
    
    // Allocate space for the object in the DESTINATION Domain (dst)
    ObjectDesc *targetObj = allocObjectInDomain(dst, ref->class);

    // Copy the contents safely, field by field.
    // This consumes the resource 'quota' to prevent excessive data transfer.
    // If the object contains more references, this function calls itself (recursion).
    // ...
    return targetObj;
}
```

The concept of **quota** is also vital here: every portal call has a resource limit (like 4 KB) for how much data can be copied, protecting the system against denial-of-service (DoS) attacks via excessive data transfer.

## 3. The Service Side: DEPDesc (The Entry Point)

On the server side (Target Domain), the service is represented by a `DEPDesc`. This descriptor manages the service's available resources and tracks the Threads waiting to send requests (`firstWaitingSender`).

A designated service [Thread (ThreadDesc)](02_thread__threaddesc__.md) in the target Domain is responsible for actually executing the service logic. This thread typically runs a perpetual loop in a function like `receive_portalcall`.

Once the kernel has securely transferred the parameters, it wakes up a waiting service Thread (if one exists) or hands off control to it directly.

```c
// src/portal.c (Simplified core loop of the service thread)

void receive_portalcall(u4_t poolIndex)
{
    for (;;) { // The service Thread constantly loops for new requests
        // 1. Wait until a sender is available
        ThreadDesc *source = portal_dequeue_sender(pool); 
        
        // (Kernel takes over here to copy data)
        // ... parameter copying occurs here ...

        // 2. Execute the service logic using the copied parameters
        ret = callnative_special_portal(myparams, serviceObject, code, numArgs);
        
        // 3. Copy return value back to the source Domain
        // ... (Calls copy_reference again in reverse) ...
        
        // 4. Wake up the original sender Thread
        Sched_portal_handoff_to_sender(source, ...);
    }
}
```

Once the service function is complete, the entire process reverses: the return data is copied securely back to the original client Domain, and the kernel unblocks the client Thread, allowing it to resume execution as if the call was local.

## Workflow Visualization

This diagram illustrates the secure journey of a portal call across the isolation boundary enforced by the [JCore Kernel](04_domainzero__kernel_root__.md).

```mermaid
sequenceDiagram
    participant DomainA as Domain A (Client Thread)
    participant Kernel as JCore Kernel
    participant DomainB as Domain B (Service Thread)

    DomainA->>DomainA: Call Service via Proxy Object
    DomainA->>Kernel: send_portalcall (Request Metadata)
    Note over DomainA,Kernel: Client Thread blocked and saved.
    Kernel->>Kernel: Lookup target DEPDesc
    Kernel->>Kernel: Securely Copy Parameters (copy_reference)
    Kernel->>DomainB: Handoff Execution Control
    DomainB->>DomainB: Execute Actual Service Code
    DomainB->>Kernel: Return Result Value
    Kernel->>Kernel: Securely Copy Return Data (copy_reference)
    Kernel->>DomainA: Wake up Client Thread
    Kernel-->>DomainA: Return from Portal Call
```

Notice that Domain A and Domain B never communicate directly; all requests and all data transfers are brokered and validated by the Kernel, maintaining strict isolation.

---

## Conclusion and Next Steps

The Portal / Service mechanism is `jcore`'s solution for secure, isolated communication (IPC). The **Proxy** (on the client side) initiates the request, which the kernel intercepts. The kernel then uses the **DEPDesc** (Domain Entry Point Descriptor) to manage the service on the server side, ensuring that all data is securely copied rather than shared. This strict control guarantees that security isolation is maintained even while services are being used across Domains.

This system relies fundamentally on a highly privileged component that runs all the core system functions and orchestrates these handoffs. This privileged entity is the focus of our next chapter: [DomainZero (Kernel Root)](04_domainzero__kernel_root__.md).

[Next Chapter: DomainZero (Kernel Root)](04_domainzero__kernel_root__.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/portal.h), [[2]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/portal_proto.h), [[3]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Interface/zero_Naming.c), [[4]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/portal.c)</sup></sub>