# C programming and data structures

Standalone exercises in C, with additional C++ data structure practice.

## Layout

- `Basics/`: introductory C programs.
- `chapter__1/`: chapter exercises.
- `DSA_practice/`: C++ data structure exercises.

## Running the examples

With GCC installed, compile individual source files:

```sh
gcc Basics/hello_world_program___1.c -o hello
./hello
```

Use a C++ compiler for the files ending in .cpp. Do not rely on the committed executable files; build from source instead.

This repository is a learning collection. Compilation and correctness across all examples have not yet been verified.

## Exercise index

| Source | Topic |
| --- | --- |
| Basics/hello_world_program___1.c | Introductory C example |
| Basics/hello_world_program___2.c | Introductory C example |
| chapter__1/Q1.c | Chapter exercise |
| DSA_practice/transverse.cpp | Array traversal |
| DSA_practice/codepratice1.cpp | Fixed-capacity stack using a library-book scenario |

## Stack exercise

The stack stores up to five book names and supports push, pop, peek and display. Push and pop check overflow and underflow respectively. Push, pop and peek use constant time; display visits the stored elements. Try an empty pop, five insertions, a sixth insertion and reverse-order removal.

```sh
g++ -std=c++17 -Wall -Wextra DSA_practice/codepratice1.cpp -o stack
./stack
```

The array traversal example prints 1 through 5. These behaviors are derived from source inspection rather than a fresh execution.
