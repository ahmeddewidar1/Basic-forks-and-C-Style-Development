  # Assignment 2

## Title
Basic forks and C Style Development

## Description
This repository contains the source files and materials for Assignment 2 of OS . The code examples reproduce Lab 5 exactly and demonstrate basic process creation, background process management, and the roles of the linker and loader.

## Contents
- `process_creation.c` — demonstrates `fork()` with parent/child messages.
- `file1.c`, `file2.c` — example showing how the linker combines object files.
- `simple_program.c` — simple program used to inspect dynamic libraries with `ldd`.
- `Makefile` — builds the examples.
- `answers.txt` — explanations of each example and the roles of linker/loader.
- `LICENSE` — MIT License.

## Build & Run
1. Build all programs:
   ```
   make all
   ```
2. Run the examples:
   - Process creation:
     ```
     ./process_creation
     ```
   - Linker example:
     ```
     ./output_program
     ```
   - Simple program:
     ```
     ./simple_program
     ```
3. Inspect dynamic libraries used by `simple_program`:
   ```
   ldd simple_program
   ```

## License
This project is licensed under the MIT License (see `LICENSE`).

## Author
Gebreil - OS .
