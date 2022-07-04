## C0Native Type

Defined in `./src/types/types.d.ts`, a C0Native object represents a native function in the C0 Virtual Machine that can be called during the runtime.

```typescript
type C0Native = {
    numArgs: number;
    readonly functionType: C0NativeFuncType;
    readonly f: (hooks: ReactUIHook, mem: C0HeapAllocator, ...args: C0Value<C0TypeClass>[]) => 
        C0Value<C0TypeClass>;
};
```

Specifically, the property of `f` represents the code of native function that can be dynamically loaded during runtime.

The function header of `f` is defined as 

```typescript
type f: (hooks: ReactUIHook, mem: C0HeapAllocator, ...args: C0Value<C0TypeClass>[]) => 
        C0Value<C0TypeClass>;
```

This means `f` will take a bunch of react hooks to update the react state (e.g. printout value), a memory allocator (to allocate or extract value from heap memory), and taking several (1 to more) C0Value arguments.

## Implementation Progress

In original C0VM, a bunch of native functions are implemented in C and connected to C0VM to support the system calls (e.g. receive user input, etc.).

The list of native functions is listed below:

> :white_check_mark: - Currently Support
>
> :hourglass: - Development in Progress, will be supported
>
> :x: - No Recent Plan for implementation

### Command Line Arguments

| Native Functions   | Support?    |
| ------------------ | ----------- |
| NATIVE_ARGS_FLAG   | :hourglass: |
| NATIVE_ARGS_INT    | :hourglass: |
| NATIVE_ARGS_PARSE  | :hourglass: |
| NATIVE_ARGS_STRING | :hourglass: |

### Standard I/O

| Native Functions | Support?           |
| ---------------- | ------------------ |
| NATIVE_EOF       | :x:                |
| NATIVE_FLUSH     | :hourglass:        |
| NATIVE_PRINT     | :white_check_mark: |
| NATIVE_PRINTBOOL | :white_check_mark: |
| NATIVE_PRINTCHAR | :white_check_mark: |
| NATIVE_PRINTINT  | :white_check_mark: |
| NATIVE_PRINTLN   | :white_check_mark: |
| NATIVE_READLINE  | :white_check_mark: |

### Cursor :x:

> There are no recent plans to implement native functions in this category (`NATIVE_INDEX = [12, 54]`)

### Double Arithmetic :x:

> We will not support this since there is no `double` type in C0/C1 language. (`NATIVE_INDEX=[55, 62)`)

### File I/O :x:

> There are no recent plans to implement native functions in this category (`NATIVE_INDEX=[62, 67)`)

### Float Arithmetic :x:

> We will not support this since there is no `float` type in C0/C1 language. (`NATIVE_INDEX=[67, 77)`)

| Native Functions | Support?    |
| ---------------- | ----------- |
| NATIVE_PRINT_HEX | :hourglass: |
| NATIVE_PRINT_INT | :hourglass: |

### Image :x:

> There are no recent plans to implement native functions in this category (`NATIVE_INDEX = [77, 85)`)

### Parse String

| Native Functions    | Support?    |
| ------------------- | ----------- |
| NATIVE_INT_TOKENS   | :hourglass: |
| NATIVE_NUM_TOKENS   | :hourglass: |
| NATIVE_PARSE_BOOL   | :hourglass: |
| NATIVE_PARSE_INT    | :hourglass: |
| NATIVE_PARSE_INTS   | :hourglass: |
| NATIVE_PARSE_TOKENS | :hourglass: |

### String Operations

| Native Functions             | Support?           |
| ---------------------------- | ------------------ |
| NATIVE_CHAR_CHR              | :hourglass:        |
| NATIVE_CHAR_ORD              | :hourglass:        |
| NATIVE_STRING_CHARAT         | :hourglass:        |
| NATIVE_STRING_COMPARE        | :white_check_mark: |
| NATIVE_STRING_EQUAL          | :white_check_mark: |
| NATIVE_STRING_FROM_CHARARRAY | :white_check_mark: |
| NATIVE_STRING_FROMBOOL       | :white_check_mark: |
| NATIVE_STRING_FROMCHAR       | :white_check_mark: |
| NATIVE_STRING_FROMINT        | :white_check_mark: |
| NATIVE_STRING_JOIN           | :white_check_mark: |
| NATIVE_STRING_LENGTH         | :white_check_mark: |
| NATIVE_STRING_SUB            | :hourglass:        |
| NATIVE_STRING_TERMINATED     | :hourglass:        |
| NATIVE_STRING_TO_CHARARRAY   | :white_check_mark: |
| NATIVE_STRING_TOLOWER        | :hourglass:        |