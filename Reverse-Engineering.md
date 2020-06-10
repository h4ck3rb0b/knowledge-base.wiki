Resources/Tools
- [Ghidra](https://ghidra-sre.org/)
- [revenge (Android)](https://revenge.readthedocs.io/en/latest/) [example](https://bannsecurity.github.io/writeups/2020/05/24/m0leCon-teaser-2020-rev-andry/)

# GDB

GDB, the GNU Debugger, is useful for peeking inside binaries.

## Useful GDB commands
- `layout reg`, shortcut for `layout register`: shows windows that contain
  registers and the execution
- `conti`, shortcut for `continue`: continue execution
- `b *0x...`, shortcut for `breakpoint`: break at the memory address `0x...`
- `ni`, shortcut for `next instruction`: go to the next instruction
- `si`, shortcut for `step instruction`: step inside a function call
- `x/16x ...`: view the next 16 bytes of memory of a certain address. e.g.
  `x/16x *0xffffde00` or `x/16x $esp` (for stack pointer)
- `x/16s ...`: view the next 16 null-terminated strings
- `start`: runs the program and breaks in the entrypoint
- `start < ...`: starts the program with input from a certain file

## Useful GDB args
- `gdb -x bin.gdb ./bin`: starts `./bin` on gdb and auto execute the commands
  listed in `bin.gdb`
- `gdb --args ./bin a b`: starts `./bin a b` on gdb

# Buffer overflow
Basically, if you copy stuff but the length of it is not checked, the copied
stuff can overflow the array. See [Wikipedia article](https://en.wikipedia.org/wiki/Buffer_overflow)
for more details.

# The x86 stack
The stack grows from a higher address to a lower address. `bp` and its other
formats (`ebp`, `rbp`) points to the base of the stack which is the highest
address. `sp` and its other formats (`esp`, `rsp`) points to the top of the
stack which is the lowest address.

There are the `push` and `pop` commands. See https://en.wikibooks.org/wiki/X86_Disassembly/The_Stack

## Stack frame
https://en.wikibooks.org/wiki/X86_Disassembly/Functions_and_Stack_Frames

> When a function is called, a new stack frame is created at the current `esp`
> location. A stack frame acts like a partition on the stack. All items from
> previous functions are higher up on the stack, and should not be modified.
> Each current function has access to the remainder of the stack, from the
> stack frame until the end of the stack page. The current function always has
> access to the "top" of the stack, and so functions do not need to take
> account of the memory usage of other functions or programs.

https://wiki.osdev.org/Stack

```
Memory address:   Stack elements:

               +----------------------------+
 0x105000      | Parameter 1 for routine 1  | \
               +----------------------------+  |
 0x104FFC      | First callers return addr. |   >  Stack frame 1
               +----------------------------+  |
 0x104FF8      | First callers EBP          | /
               +----------------------------+
 0x104FF4   +->| Parameter 2 for routine 2  | \  <-- Routine 1's EBP
            |  +----------------------------+  |
 0x104FF0   |  | Parameter 1 for routine 2  |  |
            |  +----------------------------+  |
 0x104FEC   |  | Return address, routine 1  |  |
            |  +----------------------------+  |
 0x104FE8   +--| EBP value for routine 1    |   >  Stack frame 2
               +----------------------------+  |
 0x104FE4   +->| Local data                 |  | <-- Routine 2's EBP
            |  +----------------------------+  |
 0x104FE0   |  | Local data                 |  |
            |  +----------------------------+  |
 0x104FDC   |  | Local data                 | /
            |  +----------------------------+
 0x104FD8   |  | Parameter 1 for routine 3  | \
            |  +----------------------------+  |
 0x104FD4   |  | Return address, routine 2  |  |
            |  +----------------------------+   >  Stack frame 3
 0x104FD0   +--| EBP value for routine 2    |  |
               +----------------------------+  |
 0x104FCC   +->| Local data                 | /  <-- Routine 3's EBP
            |  +----------------------------+
 0x104FC8   |  | Return address, routine 3  | \
            |  +----------------------------+  |
 0x104FC4   +--| EBP value for routine 3    |  |
               +----------------------------+   >  Stack frame 4
 0x104FC0      | Local data                 |  | <-- Current EBP
               +----------------------------+  |
 0x104FBC      | Local data                 | /
               +----------------------------+
 0x104FB8      |                            |    <-- Current ESP
                \/\/\/\/\/\/\/\/\/\/\/\/\/\/
```

When leaving a function, two things will be called:
- `leave`: set `esp` to `ebp`, pop to `ebp`
- `ret`: pop `ip` (instruction pointer), then jump to it

If this `ip` is written (e.g. by buffer overflow), we can jump to anywhere

# Android

`apk` files are basically just zip files. Use `unzip`, and then convert the `*.dex` files using https://github.com/pxb1988/dex2jar.

https://java-decompiler.github.io/ is a decent Java bytecode decompiler.

If there's any native code, you can use Ghidra to decompile

# System calls (syscalls)

Syscalls is a way to request the kernel to do stuff.

In assembly you can do this via `int 0x80` (`CD 80`) or `syscall` (`0F 05`).

The list of syscalls for x86 can be found [here](https://www.informatik.htw-dresden.de/~beck/ASM/syscall_list.html).
Basically, put the number into the `eax` register and the arguments into
`ebx`, `ecx`, `edx`, `esx`, `edi` (see the table headers). Some useful ones:
- 3 for read
- 4 for write
- 5 for open
- 11 for execve (execute program)

# Format string attacks

When you can control a string to be `printf`, you can try supplying format
strings. You can check out the spec
[here](https://en.wikipedia.org/wiki/Printf_format_string#Format_placeholder_specification).

For example:
- `%x` prints the value in hexadecimal
- `%s` prints the (null-terminated) string value of the pointer (might segfault)
- `%n` writes the number of characters before the format string, as an integer,
  to the pointer specified (this is the only format string that can write
  instead of read)

You can also control where the parameter is to be by using `n$`, e.g. `%3$n` for
the 3rd parameter. In reality this means the 3rd location after the string in
the stack.

# mprotect

Mprotect is a syscall as well as a libc function to change stack permissions.
This is useful to make a certain part of the binary writable and executable.

It takes 3 args: the address, the length, and the new protection scheme.

The address needs to be aligned with the start of a page boundary. You can check
the pages of a process by opening `/proc/(pid)/maps`, or in gdb, you can run
`i proc m` (short for `info process mappings`).

The protection scheme is in Linux chmod format. i.e. pass in 7 for `rwx`.
