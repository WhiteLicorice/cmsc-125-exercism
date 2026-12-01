# CMSC 125 Exercise Fork

This repository holds the CMSC 125 RISC-V exercises.
Each student forks this repository one time.
The repository comes from the Exercism RISC-V track.
The fork keeps the full upstream practice catalog of 77 exercises with the exact difficulty value that upstream assigns to each exercise.
Read [UPSTREAM.md](UPSTREAM.md) for the original text and the attribution.

## Your Identity

Fill in this table before you submit your work.

| Field | Value |
|:--|:--|
| Full name | <your full name> |
| Student number | <your student number> |
| GitHub account | <your GitHub username> |

## What You Do

1. Enable workflows in the **Actions** tab of your fork.
2. Fill in the identity table.
3. Pick exercises and aim for 100 points or more.
4. Write each solution in RISC-V assembly, in `exercises/practice/<slug>/<snake_slug>.S`.
   `<slug>` is the entry of the exercise in the Slug column of `CATALOG.md`.
   `<snake_slug>` is the slug with `_` in place of each `-`.
   For `hello-world`, the file is `exercises/practice/hello-world/hello_world.S`.
5. Claim each finished exercise in `completed.txt`.
6. Explain each solution in `EXPLANATIONS.md`.
7. Push your work.
8. Email the repository URL, the full commit hash, and a screenshot of the green Lab 0 run.

Each exercise states its task in `.docs/instructions.md`.
Some exercises add `.docs/introduction.md` for background.
Some exercises add `.docs/instructions.append.md` with details such as the output format.
The test file declares each function that your solution must define, in an `extern` line.
The dot hides the `.docs` folder, so list it with `ls -a`.

## Points

| Difficulty | Classification | Points |
|--:|:--|--:|
| 1 to 3 | easy | 10 |
| 4 to 7 | medium | 15 |
| 8 to 10 | hard | 20 |

The exercise marks are 0.3 times the points.
The marks are uncapped.
Ten easy exercises reach 100 points.
`CATALOG.md` lists every exercise, its difficulty, its classification, and its points.

## Run One Exercise

Run the public test suite of one exercise:

```shell
make test EXERCISE=hello-world
```

The command builds the solution and the test with Zig.
It runs the test program with `qemu-riscv32` and prints the test result.
An unknown slug stops with an error.

## Score Your Claims

Run the scorer:

```shell
make test-lab0
```

The scorer reads `completed.txt`.
It runs each claimed exercise with a 60-second limit.
It prints the number of passed, failed, and skipped tests of each exercise.
It prints the earned points and the marks.
An exercise earns its points only when every test runs and passes.
A skipped test, a compile failure, a crash, and a timeout each make the exercise incomplete.

The scorer reads the points and the test names before any solution runs.
It runs each claim in a private copy of the exercise.
It hashes the scoring inputs before the claims run.
The inputs are `catalog.tsv`, the root `Makefile`, `bin/`, and the exercise files other than the student solutions.
It hashes those inputs again after each claim.
A change stops the scorer.
The scorer prints `reason=tamper` with the changed path.
It then prints 0 points and 0 marks. The run ends with a `make: ***` error line.
The instructor review compares the other protected files with the course tag.
Those files include `config.json` and `.github/`.
The instructor review also flags a system call in a solution.

## Claim an Exercise

Put one slug on each line of `completed.txt`.
The file ignores a blank line and a line that starts with `#`.

```
hello-world
leap
```

Write one entry for each claim in `EXPLANATIONS.md`.
Start each entry with a `## ` heading that holds the slug.
The instructor reads the entries during review.
Explanations carry no separate score.
CI prints a warning when an entry is missing. The points stay.

## Files That You May Change

Change only these files:

- `README.md`, the identity table
- `completed.txt`
- `EXPLANATIONS.md`
- the solution file of an exercise, `exercises/practice/<slug>/<snake_slug>.S`

Every other file is protected.
The tests, `vendor/`, every `Makefile`, `.meta/`, `config.json`, the catalog,
`bin/`, and `.github/` are protected.
The instructor compares your fork with the course tag `v1.7`.

Each exercise has an example solution in `.meta/example.S`.
The exercise `Makefile` does not compile this file.
The example is public. Do not copy it.
A copy earns no marks.

## The Toolchain

The exercises use Zig, C, and Unity.
The test program runs with `qemu-riscv32`.
`qemu-riscv32` is QEMU user mode. It runs Linux binaries.
It exists only on a Linux host.
A Windows student uses WSL. Install `make`, `qemu-user`, and Zig 0.16.0 in WSL.
A macOS student runs Ubuntu 24.04 Server in a UTM virtual machine.
Install the same tools inside that virtual machine.
The CMSC 125 `b1` manual, Part 4, gives the steps.
A Linux student installs the same tools on the Linux host.

The course operating system later uses Clang and QEMU system mode, `qemu-system-riscv32`.
That is a different runtime.

## Continuous Integration

The workflow `.github/workflows/lab0.yml` scores the submitted commit.
It prints the full commit hash before it scores.
The score from the workflow is the exercise score.

## Licence

The track keeps the upstream MIT licence. See [LICENSE](LICENSE).
