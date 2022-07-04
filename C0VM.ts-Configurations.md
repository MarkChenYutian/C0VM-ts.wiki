Declared in `./types/options.d.ts` as global variables under `globalThis`, the configurations can modify the parameter of C0VM runtime and turn on/off certain features accordingly.

To change the configuration, change the assignment of global variables in `web_main.ts` or `console_main.ts`.

| Option                   | Type                          | Explanation                                                  |
| ------------------------ | ----------------------------- | ------------------------------------------------------------ |
| `DEBUG`                  | `boolean`                     | `true` to turn on debug features (print call stack when exception caught, logging function return value, etc.) |
| `DEBUG_DUMP_MEM`         | `boolean`                     | `true` to dump the heap memory to console on the beginning of every execution. |
| `DEBUG_DUMP_STEP`        | `boolean`                     | `true` to log the `currFrame` and `PC` of each step          |
|                          |                               |                                                              |
| `MEM_BLOCK_MAX_SIZE`     | `number`                      | The maximum size of a memory , related with the implementation of allocator. |
| `MEM_POOL_SIZE`          | `number`                      | Current size of heap memory                                  |
| `MEM_POOL_MIN_SIZE`      | `number`                      | Minimum allowed size of heap memory                          |
| `MEM_POOL_MAX_SIZE`      | `number`                      | Maximum allowed size of heap memory                          |
| `MEM_POOL_DEFAULT_SIZE`  | `number`                      | The default (fallback value for) the size of heap memory     |
|                          |                               |                                                              |
| `COMPILER_BACKEND_URL`\* | `string`                      | The server address to send "compile" request to              |
|                          |                               |                                                              |
| `EDITOR_BREAKPOINTS`\*   | `Set<number>`                 | The line numbers that has breakpoints toggled                |
| `EDITOR_HIGHLIGHT_LINENUM`\* | `number`                  | The line numbers that C0VM.ts is executing currently         |
|                          |                               |                                                              |
| `UI_INPUT_ID`\*          | `string`                      | The ID of HTMLElement that act as the root of C0-editor.     |
| `UI_PRINTOUT_ID`\*       | `string`                      | The ID of HTMLElement that act as standard output.           |
| `UI_MSG_ID`\*            | `string`                      | The ID of HTMLElement that shows all the output messages (ok, warn and error). |
| `UI_DEBUG_OUTPUT_ID`\*   | `string`                      | The ID of HTMLElement that act as the output of debug console. |
|                          |                               |                                                              |
| `UI_ERR_DISPLAY_TIME_SEC` | `number`                      | The number of seconds an `error` notification will be placed on screen |
| `UI_WARN_DISPLAY_TIME_SEC` | `number`                      | The number of seconds an `warn` notification will be placed on screen |
| `UI_OK_DISPLAY_TIME_SEC` | `number`                      | The number of seconds an `ok` notification will be placed on screen |
|                          |                               |                                                              |
|                          |                               |                                                              |
| `C0_ENVIR_MODE`          | `"web"`                       | Legacy configuration. This project used to be able to compile into a node.js CLI application. *Should not be used anymore.* |
| `C0_MAX_RECURSION`       | `number`                      | The maximum level of recursion allowed. Exceeding this recursion level (having function stack greater than this size) will lead to `c0_memory_error`. |
|                          |                               |                                                              |
| `MSG_EMITTER`            | `MessageEmitter`              | By calling interface's function, C0VM can emit message to user through various methods (console, GUI, etc.) |

Variables with \* will only be used by the `web` compile target.