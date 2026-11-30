# Installation

Solutions on this track are written in 32-bit RISC-V assembly and run under emulation, so no RISC-V hardware is needed.
Each exercise ships with a Makefile that builds the tests and runs them.
To use it, you need three tools:

- [Zig][zig], which provides the RISC-V assembler, C compiler and linker through `zig cc`.
- [Make][make], which runs the build.
- `qemu-riscv32` from [QEMU][qemu], which runs the resulting program.

## macOS

Launch a Linux virtual machine using any suitable virtualization solution (e.g., [Lima][lima]) and follow a Linux distribution section below.

## Windows

Use [Windows Subsystem for Linux][wsl] and follow a Linux distribution section below.
Alternatively, set up a Linux virtual machine.

## Debian / Ubuntu

Install Make and QEMU's user-mode emulators:

```shell
sudo apt install make qemu-user
```

Then install Zig 0.16.0, the version that the course scorer uses.
The CMSC 125 `b1` manual gives the commands.

## Other Distributions

Install Make and QEMU's user-mode emulators with your package manager.
Then install Zig 0.16.0.

## Checking Your Installation

Confirm that all three tools are found:

```shell
zig version
make --version
qemu-riscv32 --version
```

Then run one exercise from the root of your fork:

```shell
make test EXERCISE=hello-world
```

[zig]: https://ziglang.org/
[make]: https://www.gnu.org/software/make/
[qemu]: https://www.qemu.org/
[wsl]: https://docs.microsoft.com/en-gb/windows/wsl/about
[lima]: https://lima-vm.io/
