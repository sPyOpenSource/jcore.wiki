# Chapter 8: Class / Method Descriptors (ClassDesc/MethodDesc)

In our journey so far, we have covered the dynamic elements of `jcore`: the isolated containers ([Domains](01_domain__domaindesc__.md)), the active workers ([Threads](02_thread__threaddesc__.md)), the system manager ([DomainZero](04_domainzero__kernel_root__.md)), and the essential support systems like the [Scheduler](05_scheduler__scheddesc__.md) and the [Garbage Collector (GC)](07_garbage_collector__gc__.md).

These active components execute code and manipulate data, but they must know the rules. Where does the kernel store the fundamental knowledge about *what* an application is composed of?

The answer is the structural blueprint for all code and data: **Class and Method Descriptors** (`ClassDesc` and `MethodDesc`).

---

## The Application Blueprint

In `jcore`, every piece of user code—from a simple integer field to a complex multithreaded function—must be precisely defined in a way that the kernel can understand. These definitions are contained in two specialized C structures:

1.  **`ClassDesc` (Class Descriptor):** The complete definition of a data type (a Java class). It defines how big an object is, where its fields are located in memory, and what methods it has.
2.  **`MethodDesc` (Method Descriptor):** The complete definition of an executable function. It points directly to the compiled machine code the CPU needs to run and includes all necessary execution metadata.

These descriptors are the foundation of everything the embedded JVM does. They enable crucial operations like:

*   **Memory Allocation:** The kernel uses `ClassDesc` to know exactly how much memory to reserve when you call `new MyObject()`.
*   **GC Tracing:** The kernel uses `ClassDesc` to identify which parts of an object are pointers to other objects (references) so the [Garbage Collector (GC)](07_garbage_collector__gc__.md) can trace the memory graph accurately.
*   **Execution:** The kernel uses `MethodDesc` to know the precise address in memory of the function that needs to run.

---

## The Class Descriptor (`ClassDesc`)

Think of the `ClassDesc` as the official instruction manual for building and understanding a specific kind of object (like `java.lang.String` or `MyApplication.Data`).

When a compiled application library is loaded into a [Domain](01_domain__domaindesc__.md), the kernel reads this metadata and creates these `ClassDesc` structures.

Here are the most critical pieces of information stored within a `ClassDesc`:

| Field in `ClassDesc` | Purpose |
| :--- | :--- |
| `name` | The full name of the class (e.g., `java/lang/Object`). |
| `instanceSize` | How many bytes of memory are needed to store one instance of this object. |
| `vtable` & `vtableSize` | The **Virtual Method Table**—a lookup array used to find the correct method code during dynamic calls. |
| `map` | The **GC Map**—critical information telling the [Garbage Collector (GC)](07_garbage_collector__gc__.md) where object references are located inside an instance. |
| `staticFields` | Pointers to the special memory area where global (static) variables live. |

### Deep Dive: The GC Map

The `map` field is absolutely vital for memory safety. Since the kernel is written in C but manages Java objects, it cannot inherently know which memory slots contain pointers (references) and which contain raw values (like integers or booleans).

The GC map solves this: it is a compact bitmap or array included in the `ClassDesc` that explicitly labels every field in an object instance as either "Data" or "Reference." When the [Garbage Collector (GC)](07_garbage_collector__gc__.md) runs, it consults this map to ensure it only follows valid object pointers, preventing it from crashing by trying to read an integer as a memory address.

```c
// src/Headers/code.h (Simplified ClassDesc fields)

typedef struct ClassDesc_s {
    char *name;               // "java/lang/String"
    jint instanceSize;        // Memory size needed for instance data
    code_t *vtable;           // Pointer to the Virtual Method Table
    jint vtableSize;
    
    jint mapBytes;            // Size of the GC Map
    jbyte *map;               // The map for instance fields (GC tracing)
    
    // ... linkage and interface details ...
} ClassDesc;
```

---

## The Method Descriptor (`MethodDesc`)

If the `ClassDesc` is the blueprint for the data, the `MethodDesc` is the instruction manual for execution—the definition of a single function.

When a [Thread (ThreadDesc)](02_thread__threaddesc__.md) calls a method, the kernel finds the corresponding `MethodDesc` to determine where to jump and how to handle potential issues.

### Crucial Fields in `MethodDesc`

The most important information is related to execution:

| Field in `MethodDesc` | Purpose |
| :--- | :--- |
| `name` & `signature` | The method's name (e.g., `run`) and its argument/return types. |
| `code` | **The machine code pointer.** This is the direct memory address of the executable, native instructions generated by the compiler. |
| `sizeLocalVars` | How much stack space this method needs for local variables when it executes. |
| `exceptionTable` | A list of memory ranges where exceptions might be thrown, and where the handler code is located. |
| `symbols` | A table used during linking to resolve addresses (like calling other methods or accessing fields). |

```c
// src/Headers/code.h (Simplified MethodDesc fields)

typedef struct MethodDesc_s {
    char *name;             // e.g., "init" or "start"
    char *signature;        // e.g., "()V" (no args, returns void)
    
    code_t code;            // *** THE ACTUAL POINTER TO EXECUTABLE CODE ***
    jint numberOfCodeBytes;
    
    jint sizeLocalVars;     // Stack size required
    ClassDesc *classDesc;   // Pointer back to the owning class
    
    ExceptionDesc *exceptionTable;
    // ... symbol table and argument maps ...
} MethodDesc;
```

## Use Case: Dynamic Linking (Patching the Code)

When a library is first loaded, the compiled machine code often contains gaps where memory addresses or pointers should be. These gaps are called **symbols**.

**Scenario:** The compiler generated code for `MyClass.init()` that includes a line like `call someMethod()`. The compiler doesn't know the final memory address of `someMethod()` yet, so it leaves a placeholder in the code.

The linking process, managed by the kernel loader (`linksharedlib`), uses the `MethodDesc`'s `symbols` table to find these placeholders and **patch** them with the correct, final memory address.

### The Linking Process

The kernel iterates through every method and every symbol inside it, calculating the correct destination address and writing it directly into the compiled machine code.

One key symbol type is the `SymbolDescDirectMethodCall`, which tells the linker: "Find this specific class and method, and write its starting address into the code right here."

```c
// Simplified logic inside linksharedlib
void patchDirectMethodAddress(code_t code, SymbolDesc * symbol)
{
    // Find the target method descriptor
    findClassDescAndMethod(s->className, s->methodName, s->methodSignature, &c, &m);
    
    if (m == NULL || m->code == NULL) {
        // If not found, panic or patch to an error function
        patchRelativeAddress(code, symbol, (jint) should_not_be_called);
        return;
    }
    
    // Calculate the address and write the actual pointer into the native code!
    patchRelativeAddress(code, symbol, (jint) m->code); 
}
```

This dynamic linking is critical. It allows code in one separately compiled library to correctly call functions defined in another library, even though neither knew the other's final memory layout at compile time.

## Workflow Visualization: Loading a Library

This sequence shows how the structural metadata (`ClassDesc`/`MethodDesc`) is established when an application library is loaded into the `jcore` environment.

```mermaid
sequenceDiagram
    participant Loader as Code Loader (Kernel)
    participant SharedLib as Library Data (JLL File)
    participant MethodDesc as Method Descriptor
    participant ClassDesc as Class Descriptor
    
    SharedLib->>Loader: Read Class Definition (e.g. "Logger")
    Loader->>ClassDesc: Create ClassDesc structure (Blueprint)
    SharedLib->>Loader: Read Method Code (e.g. Logger.log())
    Loader->>MethodDesc: Create MethodDesc structure (Manual)
    SharedLib->>Loader: Read Native Code Instructions
    Loader->>MethodDesc: Set MethodDesc.code pointer
    
    Note over Loader: Linker resolves symbols (patching addresses)
    Loader->>ClassDesc: Build VTable (Array of method pointers)
    Loader->>ClassDesc: Calculate and set GC Map
    
    ClassDesc->>ClassDesc: Ready for object allocation/execution
```

Once the `ClassDesc` and `MethodDesc` are linked and ready, the application's [Threads](02_thread__threaddesc__.md) can use the `ClassDesc` to allocate objects (`allocObject`) and use the `vtable`/`MethodDesc.code` pointers to execute functions.

---

## Conclusion

Class (`ClassDesc`) and Method (`MethodDesc`) Descriptors are the metadata bedrock of the entire `jcore` environment. They provide the kernel with the necessary blueprints to manage the structural layout of data (object size, field offsets, GC maps) and the precise location of executable code (the `MethodDesc.code` pointer). By separating the definition (the Descriptor) from the running code (the [Thread](02_thread__threaddesc__.md) and memory), `jcore` achieves the necessary flexibility for dynamic linking and sophisticated memory management.

With this chapter, we have completed our overview of the core components of the `jcore` microkernel environment—from isolation boundaries and active workers to the execution and structural blueprints of the code itself.

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/code.h), [[2]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/load.h), [[3]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/Headers/object.h), [[4]](https://github.com/sPyOpenSource/jcore/blob/8ba9692d53c75ad8ae7a5e4bd84d6c18f0600e56/src/load.c)</sup></sub>