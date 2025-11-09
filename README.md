# K- Language Interpreter

This repository contains a full-featured interpreter for K-, an imperative language with procedures, records, and multiple parameter-passing styles [cite: 1400-1402, 1433-1446].

This project was built from scratch in OCaml using the Dune build system. It is an extension of a simpler K-- interpreter (HW3), adding advanced language features.

## Project Context

* **Course:** 4190.310 Programming Languages (Spring 2025)
* **Institution:** Seoul National University
* **Tech Stack:** **OCaml**, **Dune**

---

## Core Interpreter Features

This interpreter correctly parses and executes K- programs according to their formal semantics.

* **Procedures (Functions):** Supports procedure definition (`let proc ... in`) and execution (`CALLV`, `CALLR`) [cite: 43-48, 848].
* **Parameter Passing:** Implements both major parameter passing mechanisms:
    * **Call-by-Value** (`CALLV`): Arguments are evaluated and their values are passed to new memory locations [cite: 44-45, 849-854].
    * **Call-by-Reference** (`CALLR`): The memory *address* (reference) of a variable is passed, allowing for mutation of the original variable [cite: 46-48, 855-857].
* **Records (Data Structures):** Supports creating record data types (like C `struct`s), looking up field values (`e.x`), and assigning new values to fields (`e.x := e2`) [cite: 49-56, 810-814, 835-836].
* **State Management:** Manages program state by separating the `environment` (variable-to-address mapping) from `memory` (address-to-value mapping).
* **Imperative Constructs:** Includes full support for variables (`letv`), assignment (`:=`), loops (`while`), conditionals (`if`), and I/O (`read`, `write`) [cite: 31-42, 809-863].

---

## Build & Run

This is a standard Dune project.

1.  **Build the project:**
    ```sh
    dune build --release
    ```

2.  **Run the interpreter** on an example K- program (e.g., `examples/test1.k-`):
    ```sh
    dune exec --release k_ examples/test1.k-
    ```