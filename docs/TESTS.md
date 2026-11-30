# Tests

## Running Tests

To run the tests, execute the following command in the exercise directory:

```shell
make
```

This assembles your solution, compiles the tests, links them into a RISC-V program and runs it under `qemu-riscv32`.
The program prints a line for each test, showing whether it passed, failed or was ignored, then a summary.

## Solving the Exercise

Solving an exercise means making all its tests pass.
Every test runs each time. The test files are protected, so leave them as they are.
