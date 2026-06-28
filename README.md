# C Programming Masterclass 🚀

Welcome to the **C Programming Masterclass** repository! This repository serves as a complete, chapter-wise reference guide and code archive for learning C programming from scratch. 

## 📖 About This Repository

This repository is organized logically into chapters. Each chapter folder contains:
- `notes.md`: Detailed theoretical concepts, definitions, and syntax.
- `*.c` files: Practical C programs and examples demonstrating the concepts.

## 🗂️ Chapter Index

Navigate through the folders below to find specific topics, notes, and code:

* **[📁 Chapter 01: Introduction](./C1_Introduction)**
    * History of C, Dennis Ritchie, Middle-level language concepts, and the first `hello_world.c` program.
* **[📁 Chapter 02: Basics and Data Types](./C2_Basics_and_Data_Types)**
    * Variables, Keywords, Identifiers, and Data Types sizes (int, float, char, double).
* **[📁 Chapter 03: Operators](./C3_Operators)**
    * Arithmetic, Relational, Logical, Bitwise, Assignment, Increment/Decrement, and Ternary operators.
* **[📁 Chapter 04: Control Flow](./C4_Control_Flow)**
    * Decision-making statements: `if`, `if-else`, `nested if`, `else-if ladder`, and `switch-case`.
* **[📁 Chapter 05: Loops and Jumping Statements](./C5_Loops_and_Jumping)**
    * Iterative statements: `for`, `while`, and `do-while` loops. 
    * Jumping statements: `break`, `continue`, `goto`, and `exit()`.
* **[📁 Chapter 06: Arrays](./C6_Arrays)**
    * 1D Arrays, 2D Arrays (Matrix), Memory representation, and Array operations.
* **[📁 Chapter 07: Strings](./C_Strings)**
    * String initialization, unformatted I/O (`gets`, `puts`), and string handling functions (`strlen`, `strcpy`, `strcmp`, `strrev`, `strupr`, `strlwr`).
* **[📁 Chapter 08: Pointers](./C8_Pointers)**
    * Pointer basics, Address-of (`&`) and Indirection (`*`) operators, Pointer arithmetic, and Pointer-to-Pointer.
* **[📁 Chapter 09: Functions](./C9_Functions)**
    * Pre-defined vs User-defined functions, Call by Value, Call by Reference, and Recursion.
* **[📁 Chapter 10: Storage Classes](./C10_Storage_Classes)**
    * Scope and Lifetime of variables: `auto`, `static`, `extern`, and `register`.
* **[📁 Chapter 11: Structures and Unions](./C11_Structures_and_Unions)**
    * User-defined data types, Array of structures, differences in memory allocation, and `typedef`.
* **[📁 Chapter 12: Macros and Preprocessors](./C12_Macros)**
    * `#define`, simple macros, and function-like macros.
* **[📁 Chapter 13: File Handling](./C13_File_Handling)**
    * Storing and accessing data externally, file pointers, and modes (`r`, `w`, `a`, `r+`, `w+`).

## 🛠️ Tools & Setup

All the `.c` files in this repository are written and compiled using the following setup:
* **Editor:** [Visual Studio Code](https://code.visualstudio.com/)
* **Compiler:** MinGW (GCC Compiler) for Windows

**Recommended VS Code Extensions:**
1. **C/C++ by Microsoft:** This gives you IntelliSense (auto-completion), debugging, and code navigation.
2. **Code Runner:** Once installed, you can simply click a "Play" button in the top right corner of VS Code to compile and run your C programs instantly, so you don't have to type the GCC commands manually every time.

**How to run the code manually:**
1. Open the specific chapter folder in VS Code.
2. Open the integrated terminal (`Ctrl` + `` ` ``).
3. Compile the code using GCC: `gcc filename.c -o filename`
4. Run the executable: `.\filename`
