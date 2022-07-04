## C0RT (C0 Runtime Instance)

A C0RT is an abstract class defined in `./src/types.d.ts` that contains following interface:


```typescript
declare abstract class C0VM_RT {
    abstract step_forward(UIHooks: ReactUIHook): boolean;
     /**
     * @deprecated This method "restart" is a legacy from the original
     * vanilla HTML frontend. It should not be used anymore in the React
     * frontend.
     */
    abstract restart(): void;
    abstract debug(): any;
}
```

The actual C0VM state, heap allocator and all things are encapsulated into this Runtime instance.

When the function `step_forward` is called, the C0VM will execute a single bytecode instruction from the `.bc0` string given in constructor and returns a `boolean` value.

* If result is `true`, the VM can continue "step forward".
* If result is `false`, the VM either have executed all the commands in bytecode or have met a breakpoint.

An actual implementation of this abstract class can be found in `./src/vm_core/exec/state.ts`, where we have:

```typescript
export default class C0VM_RuntimeState implements C0VM_RT{
    public raw_code: string;
    public code: C0ByteCode;
    public state: VM_State;
    public allocator: C0HeapAllocator;
    public heap_size: undefined | number

    constructor(rawByteCode: string, heapSize?: number);
    public step_forward(UIHooks: ReactUIHook): boolean;
    public restart(): never; // @deprecated method, always throw error when being called.
    public clone(): C0VM_RuntimeState;
    public debug(): any;
}
```

The `clone` method in this class is to deal with the immutability requirement of React. Calling this function will return a deep copy of original C0VM state.

## VM_State

The C0VM's state is defined in `./src/types/types.d.ts`.
```typescript
type VM_State = {
    // Bytecode file to be executed
    P: C0ByteCode,
    // Constants the VM will use
    C: VM_Constants,
    // The callstack of the virtual machine
    CallStack: VM_StackFrame[],
    // The function frame that is currently executed
    CurrFrame: VM_StackFrame,
    // The line number of .bc0 file that is currently executing
    CurrLineNumber: number,
    // The type pool (struct type information) hashmap
    TypeRecord: Map<string, Map<number, C0Type<C0TypeClass>>>
};
```

| Field            | Explanation                                                  |
| ---------------- | ------------------------------------------------------------ |
| `P`              | The program that C0VM is currently executing                 |
| `C`              | The constants stored in C0VM (string pool address, etc.)     |
| `CallStack`      | The call stack of C0VM.                                      |
| `CurrFrame`      | The function frame that is currently executed by the C0VM.   |
| `CurrLineNumber` | The line number of bytecode (mapped to input bytecode string) that C0VM is currently executing. |
| `TypeRecord`     | A hash map that collects type information during runtime.    |

The `CurrLineNumber` field will mainly be used in the `Editor` and `Debug Console`.

The `TypeRecord` will mostly be used in `Debug Console` and is updated by the runtime type inference.

Therefore, these two fields will not be discussed in this page.

## VM_StackFrame

Also defined in `./src/types/types.d.ts`, the stack frame of C0VM is defined as

```typescript
type VM_StackFrame = {
    PC: number,
    S: C0Value<C0TypeClass>[],
    V: (C0Value<C0TypeClass> | undefined)[],
    P: C0Function
};
```

Where each field represent:

| Field | Explanation                                                  |
| ----- | ------------------------------------------------------------ |
| `PC`  | The Program Counter (#bytecode will be executed in next step) |
| `S`   | Operand Stack                                                |
| `V`   | Array that stores the Local Variables. When a local variable is not initialized, its value will be `undefined`. |
| `P`   | The function that is currently executing                     |

When a function returns (the `OpCode.RETURN` is executed), the function will push its return value back to the operand stack of previous stack frame.

## C0 Heap Allocator

> See `./utility/memory.ts`

```typescript
interface C0HeapAllocator {
		// Basic Operations
    malloc(size: number): C0Pointer
    free(ptr: C0Pointer): void
  	// Clear the whole heap memory, called when C0VM restarts
    clear(): void

  	// Return the memory pool as ArrayBuffer - used for debug only
  	// Should not change the memory by altering the ArrayBuffer here
    debug_getMemPool(): ArrayBuffer | undefined
    // Operations on Heap Memory
    cmstore(ptr: C0Pointer, value: DataView): void
    cmload(ptr: C0Pointer): DataView

    imstore(ptr: C0Pointer, value: DataView): void
    imload(ptr: C0Pointer): DataView

    amstore(ptr: C0Pointer, stored_ptr: C0Pointer): void
    amload(ptr: C0Pointer): DataView

    deref(ptr: C0Pointer, block_size: number): DataView
}

// Factory Function for HeapAllocator
export function createHeap(allocator: C0HeapAllocatorConstructor, size ?: number): C0HeapAllocator
```

In C0VM.ts, we use a `ArrayBuffer` to simulate the heap memory of a C program.

Since we are following the C's convention (`0x0000000000000000` is a `NULL`pointer), the memory address at `0x00` is reserved and never touched. 

### `malloc` & `free` Functions

A `C0HeapAllocator` is able to manage its own memory pool and encapsulate the details with `malloc` and `free` interface.

`malloc` will allocate a block of memory and return a `C0Pointer` that referes to the starting position of the allocated memory segment.

`free` will free/release a block of memory. When the pointer given to `free` does not points to the start of memory segment, `c0_memory_error` should be throw to caller. (since free a memory with result of pointer arithmetic will lead to undefined behavior in C)

### `deref` Function

The `deref` function is a simulation of the `*` operator in C.

Given a `C0Pointer`, the `deref` function will return a `DataView` that is an alias of the `ArrayBuffer` of the memory block that pointer is pointing to.

> Example: For some pointer `0x0000_0000_0070_00FF`, passing it to `deref` will return you a `DataView` of the segment `[0x0000_0070, 0x0000_00FF)`.
>
> ```
> 0x0000_0000                            0x0000_00FF
> |=====================^================|
> ^- addr = 0x0000_0000 ^- offset = 0x0070
> ```

:bulb: It is always recommended to use this function to access heap memory.

### Naïve Implementation of C0HeapAllocator

A naïve implementation of `C0HeapAllocator` is the `VM_Memory` class. Defined as follow:

```typescript
export class VM_Memory implements C0HeapAllocator {
    private memory_pool: ArrayBuffer;
    private heap_top_address: number;
    private memory_size: number;

    constructor(size?: number);

    malloc(size: number): C0Pointer;
    free(ptr: C0Pointer): void;
    clear(): void;

    debug_getMemPool(): ArrayBuffer;

    cmstore(ptr: C0Pointer, value: DataView): void;
    cmload(ptr: C0Pointer): DataView;
    imstore(ptr: C0Pointer, value: DataView): void;
    imload(ptr: C0Pointer): DataView;
    amstore(ptr: C0Pointer, stored_ptr: DataView): void;
    amload(ptr: C0Pointer): DataView;

    deref(ptr: DataView, block_size: number): DataView
}
```

Written in `./utility/memory.ts`, the `VM_Memory` class is a naïve implementation to the `C0HeapAllocator` interface.

The private property `heap_top_address` will keep track of the boundary between allocated and unallocated parts of the memory pool. Whenever a `malloc` is called to allocate `n` bytes of heap memory, the allocator will give the memory segment `[heap_top, heap_top + n)`  to the caller and make `heap_top += n`.

Since `0x00` is reserved for `NULL`, allocator will start to allocate memory from `0x01`.

>  :construction: `free` is not implemented in this naive implementation! Currently, calling the `free` will only write zero to the memory block the pointer is pointing at. Memory will NOT be re-claimed or re-allocated anyway.
>
>  In the future, we may implement a fancy allocator which will re-claim the freed memory.

## Data Types (in C0VM)

> :warning: Note: this section is not the `Type Inference` section. This section will not discuss how the actual type of variable is inferenced during runtime. We only focus on the `w32` (value type) and `*` (pointer type) here.

In `C0VM.ts`, **everything** is eventually a segment of `ArrayBuffer`. We use `DataView` to wrap up the `ArrayBuffer` with two benefits:

* `DataView` provides an interface that allow us to read and write the `ArrayBuffer`
* `DataView` allow us to create alias to a specific segment of `ArrayBuffer`

### C0Pointer `*t`

`C0Pointer` is a `DataView` with byte-length of `8` (64-bit). However, different from what C actually do to pointer, we only use the first `6` bytes to store the memory address. The remaining `2` bytes are used to annotate the size of allocated memory segment. This allow C0VM.ts to check memory-access out of bound and throw error when dereferencing (or even creating!) such pointer.

| Start Index (include) | End Index (exclude) | Representation                                               |
| --------------------- | ------------------- | ------------------------------------------------------------ |
| `0`                   | `4`                 | `Uint32` - (address) Address of Memory block this pointer is pointing to |
| `4`                   | `6`                 | `Uint16` - (offset) Offset of the pointer on the pointed memory block |
| `6`                   | `8`                 | `Uint16` - (size) The size of memory block                   |

> :spiral_notepad: *Explanation:* A pointer points at allocated memory segment `[address, address + size)` with precise address as `address + offset`.

#### NULL Pointer

:warning: By C convention, if a pointer is `0x0000000000000000` (64-bit zero), we say this pointer is a `NULL` Pointer.

Since the definition of NULL pointer is subject to chnage in the future, it is **highly recommended** to use the function 

```typescript
export function isNullPtr(ptr: C0Pointer): boolean;
```

to verify whether a pointer is `NULL` or not.

#### Read Pointer

A helper function 

```typescript
export function read_ptr(ptr: C0Pointer): [number, number, number];

// usage example
const [addr, offset, size] = read_ptr(ptr);
```

is defined in `utility/pointer_ops.ts`. Giving the function a `C0Pointer` (which is, in fact, only an alias of `DataView`), it will return the `address`, `offset` of pointer and `size` of memory segment.

#### Function Pointer\* (C1 Standard)

Currently, I planned to use functions with 

| Field   | Value                |
| ------- | -------------------- |
| Address | `0x0000_0000`        |
| Offset  | `0x0000` to `0xFFFF` |
| Size    | `0x0000`             |

### Int, Boolean and Char `w32`

`int`, `boolean` and `char` are all a `DataView` with length of `4` bytes. That is to say, they are all stored in a segment of `ArrayBuffer`.

In C0VM Writeup, these 4-bytes values are all annotated as `w32` type.

For types of `boolean` and `char`, their value will be stored in the **last byte** of the 4-byte `ArrayBuffer` (little endian representation).

### Array `t[]`

For any type `t` with size `s`, we can create an array of it. The array is described by structure like this

| Starting Index (Include) | Ending Byte Index (Exclude) | Meaning                           |
| ------------------------ | --------------------------- | --------------------------------- |
| `0`                      | `4`                         | Size of each element of the array |
| `4`                      | `4 + n * s`                 | An `n`-element array              |

## C0Value

> Defined in `./src/types/types.d.ts`

`C0Value` is a wrapper for the actual values in C0VM with type information recorder to allow us perform run-time type inference.

```typescript
declare const enum C0TypeClass {
    unknown = "<unknown>",
    value = "value",
    ptr = "ptr",
    string = "string"
}

type C0Value<T extends C0TypeClass> = {
    type: C0Type<T>;
    value: DataView;
};
```

The `type` is the inferenced data type that can be used for visualization and debug console. This will be further discussed in the *Type Inference* section.

> :construction: In the future, some more options will be added to the `C0TypeClass` to make it compatible with `tagged_pointer` and `func_pointer` (C1 Standard).

## Arithmetic Operations

> See `utility/arithmetic.ts`

Since the JavaScript only have `number` type, which is an abstraction of `float`/`int`. We use functions in `arithmetic.ts` to perform basic arithmetic operations like `+`, `-`, `*` or `/`.

```typescript
export function c_add(x: DataView, y: DataView): DataView;	// x + y
export function c_sub(x: DataView, y: DataView): DataView;	// x - y
export function c_mul(x: DataView, y: DataView, Issue_Handler: MessageEmitter): DataView;	// x * y
export function c_div(x: DataView, y: DataView): DataView;	// x / y
export function c_rem(x: DataView, y: DataView): DataView;  // x % y
export function c_lsh(x: DataView, y: DataView): DataView;	// x << y
export function c_rsh(x: DataView, y: DataView): DataView;	// x >> y

export function c_and(x: DataView, y: DataView): DataView; 	// x & y
export function c_or(x: DataView, y: DataView): DataView;   // x | y
export function c_xor(x: DataView, y: DataView): DataView;  // x ^ y
```

These functions will *try its best* to mimic the overflow behavior of C program. 

> **What is `Issue_Handler` in `c_mul`'s header'?**
>
> These functions are not perfect. A specific example is shown below:
>
> ```
> cmul(2147483647, 25165823) = 2122317824 (JS)
> 2147483647 * 25165823 = 2122317825 (C)
> ```
>
> This is due to the **precision lost** problem of `float`. When such precision lost is detected, C0VM.ts *will NOT interrupt the execution.* However, we do want the user to realize such imprecise calculation. Therefore, we will use `IssueHandler` to emit a **warning** to user. The `IssueHandler` is an object that follows the `MessageEmitter` interface.
>
> By passing in different implementation of `MessageEmitter`, we may have one of the following behaviors: 1) log a warning in the console, 2) popup a warning in the GUI, etc.
