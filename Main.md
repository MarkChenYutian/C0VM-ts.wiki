# Welcome to the C0VM.ts wiki!

## 🚀User Guide

> Not Implemented Yet.

## 📦Developer Guide

### C0VM.ts Project Structure

This project contains multiple GitHub Repositories, shown as follow:

* **C0VM-ts** is the main repository of this project, it contains the `C0VM` frontend GUI and the actual code of `C0VM`.

  [MarkChenYutian/C0VM-ts (github.com)](https://github.com/MarkChenYutian/C0VM-ts)

* **C0VM-ts-server** is the backend server that receives `C0` source code and compile it to `bc0` bytecode for the frontend C0VM to execute.

  [MarkChenYutian/C0VM-ts-server (github.com)](https://github.com/MarkChenYutian/C0VM-ts-server)

* **C0VM-ts-bc0-syntax** is the parser-generator configuration for `bc0` bytecode file format. It's build product is used to perform syntax highlighting in the code editor of C0VM-ts.

  [MarkChenYutian/c0vm-ts-bc0-syntax (github.com)](https://github.com/MarkChenYutian/c0vm-ts-bc0-syntax)

### C0VM.ts Configurations - [[Link | C0VM.ts Configurations]]

C0VM.ts have a series of configurable settings defined by global variables and initialized in `./src/index.tsx`.

This documentation will show all the global configurations and explain the use of them.

### C0VM.ts Core - [[Link | C0VM.ts Core]]

Implemented inside path `./src/vm_core/`, the C0 Virtual Machine is the core of this project. However, since the C0 byte code contains pointer arithmetic, we can't emulate the C0 struct using TypeScript object.

Specifically, we need to use `ArrayBuffer` in JavaScript to emulate the heap memory (allocated memory) in C0. This makes the C0VM.ts very different from original C0VM in C0 Language.

This documentation will provide detailed explanation of the design of C0VM.ts.

### C0VM.ts Native Functions - [[Link | C0VM.ts Native Functions]]

Implemented in path `./src/vm_core/native`, the native functions allow C0VM to do many interesting and useful things (like printing to `stdout`!).

This documentation will provide detailed explanation on how we transcribe C Native Functions works into TypeScript. We will also show the native functions we planned to implement and our progress on them.

### C0VM.ts Runtime Type Inference [[Link | C0VM.ts Runtime Type Inference]]

Since we are using `ArrayBuffer` to emulate the heap memory, we need to have the type message of each variable to display them properly to users. (We don't want to show a raw byte array to user!)

Unfortunately, when a C0 source code is compiled into the C0 Bytecode, most type information are lost. All the information are reduced into two types: `w32` (value type) and `*` (pointer).

However, it is possible for us to reconstruct some traces of type information from the comments in `.bc0` file and Native Functions. These traces can be collected in a systematically way and allow us to inference the type information during runtime.

This documentation will provide detailed explanation on how this is done, and the situation that we can't resolve the conflict.

### C0VM.ts Front-end GUI 

Originally, we used vanilla HTML and JavaScript to create a front-end experience. However, with the growing complexity of this project, we decided to transplant the project front-end into React framework.

In this documentation, we will explain the structure of this project's front-end.

### C0VM.ts Editor [[Link | C0VM.ts Editor]]

To create a good user experience, we also need to implement a well-developed code editor alongside the C0VM. By using the `CodeMirror 6` editor and developing a series of extensions for this project, we provide some basic debugger feature, syntax highlighting and other editor features to the code editor.

This documentation will focus on the plugins in code editor.

### C0VM.ts Debug Console

The main target of this project is to create a direct visualization of the memory situation during program runtime. Therefore, a well-developed debug console will be necessary.

This documentation will focus on the debugging console in C0VM.ts.

