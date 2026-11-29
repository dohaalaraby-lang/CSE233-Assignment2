# Operating Systems Assignment 2

**Basic Forks and C Style Development**

- Student: Doha Mahmoud Alaraby
- Student ID: 24100571
- Course: CSE233 - Operating Systems

## Description

This project contains three C examples from Lab 5. They show how a
process is created using `fork()`, how two C files are linked together,
and how the shared libraries of an executable can be inspected using `ldd`.

## Project Structure

```text
Doha-Alaraby-OS-Assignment2/
├── process_creation.c
├── file1.c
├── file2.c
├── program.c
├── Makefile
├── answers.txt
├── README.md
├── LICENSE
├── process_creation.png
├── linker.png
└── loader.png
```

The three PNG files are added after running the programs.

## Requirements

- Ubuntu or another Linux distribution
- GCC
- GNU Make
- `ldd` (normally included with Ubuntu)

## Installation

Open the terminal in the project directory. If GCC and Make are not
installed on Ubuntu, run:

```bash
sudo apt update
sudo apt install gcc make
```

## Usage

Build all three executables:

```bash
make
```

### 1. Process creation

```bash
./process_creation
```

The program prints the parent and child process IDs. Their order and
PID values may differ between runs.

### 2. Linker example

```bash
./output_program
```

Expected output:

```text
hello from file!
```

The two source files are compiled and linked into one executable.

### 3. Loader example

```bash
./program
ldd ./program
```

Expected program output:

```text
this is a program.
```

The `ldd` command lists shared libraries. Library paths and addresses
may differ between systems.

### Clean the project

```bash
make clean
```

## Screenshots

Add screenshots from the actual compilation and execution in Ubuntu
in the main project directory (next to README.md) using the following
filenames before submitting the project.

### Process creation and compilation

![Process creation](SCREEN%20SHOTS/process_creation/process_creation.jpeg)

### Linker

![Linker](SCREEN%20SHOTS/linker/linker.jpeg)

### Loader

![Loader](SCREEN%20SHOTS/loader/loader.jpeg)

## Support

Questions about the programs can be discussed in the course lab.
See [answers.txt](answers.txt) for explanations of the examples.

## Contributing

This repository is intended for an individual course assignment.
External contributions are not requested.

## Authors and Acknowledgments

Student: Doha Mahmoud Alaraby (24100571).
The C examples are based on CSE233 Lab 5 (Process Management).

## License

The [MIT License](LICENSE).
