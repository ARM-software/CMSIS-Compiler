# CORE Component {#rt_core}

**CMSIS-Compiler:CORE** connects the standard C library to the retargeting components selected by the application.

Application code uses functions such as `printf()` and `getchar()`. When the C library needs to perform I/O, it calls
the low-level entry points or stream callbacks provided by CORE. CORE forwards the operation to the selected
CMSIS-Compiler interface for that stream. For example, output to `stdout` reaches the selected **STDOUT** component
through `stdout_putchar()`.

## Architecture {#rt_core_architecture}

```mermaid
flowchart TD
    accTitle: CMSIS-Compiler CORE retargeting path
    accDescr: Application I/O goes through the standard C library, CORE, and the selected retarget component to the target interface.
    App["Application code"] --> Lib["Standard C library"]
    Lib -->|Library-specific hooks or stream callbacks| Core["CMSIS-Compiler:CORE"]
    Core -->|CMSIS-Compiler retarget interface| Retarget["Selected retarget component"]
    Retarget --> Target["Target interface (for example, UART or RTT)"]
```

The pack selects the CORE implementation for the active toolchain. Component selection generates macros in
`RTE_Components.h` that enable the corresponding retarget paths. For example, selecting a UART stream variant that uses
CMSIS-Driver adds a shared USART adapter and its configuration headers to the build. The selected CMSIS-Driver USART
implementation handles the hardware access.

See \ref usage for component selection, \ref rt_io for stream and file retargeting, and \ref rt_os for multithreading
support through the OS Interface.

## Toolchains {#rt_core_toolchains}

The table lists the I/O components that each CORE implementation connects to its C library. Component selection in the
pack tools can also depend on the target device. See \ref rt_os_components "OS Interface" for multithreading support.

| Toolchain                                               | C library              | Supported I/O components                   |
| ------------------------------------------------------- | ---------------------- | ------------------------------------------ |
| \ref rt_core_ac6 "Arm Compiler for Embedded (AC6)"      | Standard Arm C library | STDIN, STDOUT, STDERR, TTY, File Interface |
| \ref rt_core_ac6 "Arm Compiler for Embedded (AC6)"      | MicroLib               | STDIN, STDOUT, STDERR                      |
| \ref rt_core_gcc "Arm GNU Toolchain (GCC)"              | Newlib                 | STDIN, STDOUT, STDERR, File Interface      |
| \ref rt_core_clang "Arm Toolchain for Embedded (CLANG)" | LLVM-libc              | STDIN, STDOUT, STDERR                      |
| \ref rt_core_clang "Arm Toolchain for Embedded (CLANG)" | Picolibc               | STDIN, STDOUT, STDERR                      |
| \ref rt_core_iar "IAR (IAR)"                            | IAR C library          | STDIN, STDOUT, STDERR, File Interface      |
| \ref rt_core_xc "Microchip MPLAB XC32 (XC)"             | musl                   | STDIN, STDOUT, STDERR                      |

### Arm Compiler for Embedded (AC6) {#rt_core_ac6}

CORE supports the standard Arm C library and MicroLib.

- **Standard Arm C library** is the default linker selection, no special link options are required.
  Full support for \ref rt_io is available.
- To use **MicroLib**, compile with `-D__MICROLIB` and link with
  [`--library_type=microlib`](https://support.arm.com/documentation/101754/latest/armlink-Reference/armlink-Command-line-Options/--library-type-lib).
  MicroLib only supports standard I/O streams, hence only \ref rt_io_components are supported.

#### Standard Arm C library

List of retargeted functions:

| Function     | Retargeted Operation                 |
| ------------ | ------------------------------------ |
| `_sys_open`  | Standard stream I/O, File Interface  |
| `_sys_close` | Standard stream I/O, File Interface  |
| `_sys_read`  | Standard stream I/O, File Interface  |
| `_sys_write` | Standard stream I/O, File Interface  |
| `_sys_istty` | Check whether a stream is a terminal |
| `_sys_seek`  | File Interface                       |
| `_sys_flen`  | File Interface                       |
| `_ttywrch`   | Standard stream I/O                  |

#### MicroLib

List of retargeted functions:

| Function         | Retargeted Operation                          |
| ---------------- | --------------------------------------------- |
| `fgetc`          | Standard stream I/O                           |
| `fputc`          | Standard stream I/O                           |
| `__backspace`    | Standard stream I/O                           |
| `__aeabi_assert` | Report an assertion failure to standard error |
| `abort`          | Termination                                   |

### Arm GNU Toolchain (GCC) {#rt_core_gcc}

CORE routes Newlib syscalls for standard streams and file descriptors. Full support for
\ref rt_io is available.

CORE provides a weak `_sbrk_r()` implementation that grows the heap from the linker symbol `end`.
To check heap growth against a limit, define `SBRK_HEAP_LIMIT_CHECK` to a nonzero value in the
project compiler settings and provide `__HeapLimit` in the linker script.

List of retargeted functions:

| Function  | Retargeted Operation                 |
| --------- | ------------------------------------ |
| `_read`   | Standard stream I/O, File Interface  |
| `_write`  | Standard stream I/O, File Interface  |
| `_isatty` | Check whether a stream is a terminal |
| `_open`   | File Interface                       |
| `_close`  | File Interface                       |
| `_lseek`  | File Interface                       |
| `_fstat`  | File Interface                       |
| `_link`   | File Interface                       |
| `_unlink` | File Interface                       |
| `_stat`   | Not supported, returns error         |
| `_sbrk_r` | Heap growth                          |
| `_exit`   | Termination                          |

### Arm Toolchain for Embedded (CLANG) {#rt_core_clang}

CORE selects the implementation based on the C library headers. The LLVM libc path checks `__LLVM_LIBC__`, and the
Picolibc path checks `__PICOLIBC_VERSION__`.

#### LLVM-libc {#rt_core_llvm_libc}

LLVM-libc currently only supports standard I/O streams, hence only \ref rt_io_components are supported.

List of retargeted functions:

| Function                          | Retargeted Operation    |
| --------------------------------- | ----------------------- |
| `__llvm_libc_stdio_read`          | Standard stream I/O     |
| `__llvm_libc_stdio_write`         | Standard stream I/O     |
| `__llvm_libc_exit`                | Termination             |
| `_platform_setup_exceptions`      | Implementation override |
| `_platform_setup_memory`          | Implementation override |
| `_platform_setup_arch_extensions` | Implementation override |

For LLVM-libc, CORE provides empty platform setup hooks to preserve the exception, memory, and architecture
extension configuration established by the device startup code and `SystemInit()`.

To use a startup library hook or provide an application hook, add the corresponding define
to the project compiler settings so it applies when compiling CORE component.

| Hook                              | Project define                                               |
| --------------------------------- | ------------------------------------------------------------ |
| `_platform_setup_exceptions`      | `CMSIS_Compiler_CORE_PLATFORM_SETUP_EXCEPTIONS_DISABLE`      |
| `_platform_setup_memory`          | `CMSIS_Compiler_CORE_PLATFORM_SETUP_MEMORY_DISABLE`          |
| `_platform_setup_arch_extensions` | `CMSIS_Compiler_CORE_PLATFORM_SETUP_ARCH_EXTENSIONS_DISABLE` |

#### Picolibc {#rt_core_picolibc}

For Picolibc, CORE supports standard I/O streams, hence \ref rt_io_components are supported.

List of retargeted functions:

| Function      | Retargeted Operation |
| ------------- | -------------------- |
| `stdin_getc`  | Standard stream I/O  |
| `stdout_putc` | Standard stream I/O  |
| `stderr_putc` | Standard stream I/O  |
| `_exit`       | Termination          |

### IAR (IAR) {#rt_core_iar}

CORE uses the IAR C library's low-Level I/O interface (part of DLIB runtime environment) to retarget
standard streams and file descriptors. Full support for \ref rt_io is available.

List of retargeted functions:

| Function  | Retargeted Operation                |
| --------- | ----------------------------------- |
| `__read`  | Standard stream I/O, File Interface |
| `__write` | Standard stream I/O, File Interface |
| `__open`  | File Interface                      |
| `__close` | File Interface                      |
| `__lseek` | File Interface                      |

### Microchip MPLAB XC32 (XC) {#rt_core_xc}

XC32 reuses the GCC CORE source.

When `__XC32` is defined, CORE exposes the POSIX stream entry points used by `musl`.
XC32 provides its own `_sbrk()` for heap growth.

List of retargeted functions:

| Function | Retargeted Operation |
| -------- | -------------------- |
| `read`   | Standard stream I/O  |
| `write`  | Standard stream I/O  |
| `_exit`  | Termination          |
