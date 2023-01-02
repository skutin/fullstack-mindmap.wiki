# Algorithms & data structures

#### Common data structures
- Array
- Queue (FIFO principle, First-in First-out)
- Stack (LIFO principle, Last-in First-out)
- Linked list
- Hash table
- Graph
- Tree (connected graph without loops)
- Trie (digital tree or prefix tree)
- Matrix

#### Programming paradigm
Common programming paradigms include:
- **imperative** in which the programmer instructs the machine how to change its state.
	- **procedural** which groups instructions into procedures.
	- **object-oriented** which groups instructions with the part of the state they operate on.
- **declarative** in which the programmer merely declares properties of the desired result, but not how to compute it.
	- **functional** in which the desired result is declared as the value of a series of function applications.
	- **logic** in which the desired result is declared as the answer to a question about a system of facts and rules.
	- **mathematical** in which the desired result is declared as the solution of an optimization problem.
	- **reactive** in which the desired result is declared with data streams and the propagation of change.

Most programming languages (their abstract models, maybe with some particular constructs that assume finite memory omitted), conventional and unconventional, are **Turing-complete**.

#### Time complexity
Time complexity of algorithm is commonly expressed using big `O` notation - **O(n)**, where `n` is the input size in units of bits needed to represent the input.

Examples:
- constant time **O(1)**: Finding the median value in a sorted array of numbers
- linear time **O(n)**: Finding the smallest or largest item in an unsorted array, Kadane's algorithm, linear search
- quadratic time **O(n2)**: Bubble sort; Insertion sort; Direct convolution

#### Program lifecycle phases
1. Edit time
2. Compile time
3. Link time
4. Distribution time
5. Installation time
6. Load time
7. Run time

#### Types of code
- Source code: human-readable
- Object code: intermediate product of a compiler
- Bytecode (portable code, p-code): instruction set designed for efficient execution by a interpreter, in virtual machine
- Machine code: low-level language
- Microcode: hardware-level instuctions

#### Translators

**Compiler**
Translates source code from a high-level programming language to a lower level language (e.g. assembly language, object code, or machine code) to create an executable program.
Processor-dependent and platform-dependent.

Phases:
- preprocessing
- lexical analysis
- parsing
- semantic analysis (syntax-directed translation)
- intermediate representation
- code optimization
- code generation

**Interpreter**
Executes source code, without requiring it previously to have been compiled into a machine language program.
Processor-independent, run.

Strategies:
- Compile and execute directly (line-by-line).
- Translate source code into some efficient intermediate representation or object code and immediately execute that.
- Explicitly execute stored precompiled code made by a compiler which is part of the interpreter system.

**JIT compiler**
Just-in-time compilation (also dynamic translation or run-time compilation) - compilation during execution of a program (at run time) rather than before execution.

#### Concurrency (RU: Параллелизм)
**Concurrency** is the ability of different parts or units of a program, algorithm, or problem to be executed out-of-order or at the same time simultaneously partial order, without affecting the final outcome. This allows for parallel execution of the concurrent units, which can significantly improve overall speed of the execution in multi-processor and multi-core systems.

**Thread** of execution is the smallest sequence of programmed instructions that can be managed independently by a scheduler, which is typically a part of the operating system.

**Scheduling** is the action of assigning resources to perform tasks.

**Concurrency control** ensures that correct results for concurrent operations are generated.

**Process** is the instance of a computer program that is being executed by one or many threads.
 
Example concurrency methods:
- Locking
- Serialization graph checking (also called Serializability, or Conflict, or Precedence graph checking)
- Timestamp ordering (TO)
- Commitment ordering (CO)
- Fork–join model

#### Type checking
**Static** — type checking at compile-time (C, Java, C#)
**Dynamic** — type checking at run-time (PHP, Python, JavaScript, Ruby)

#### Type system
**Strong** (Java, Python, Haskell, Lisp)
**Weak (loosely)** — with conversion/casting (PHP, C, JavaScript, Visual Basic)

> RU:
> Система типов
> **Сильная (Строгая) и Слабая (Нестрогая)**
>
> Сильная типизация не позволяет смешивать в выражениях различные типы и не выполняет автоматические неявные преобразования.

#### Type inference
**Explicit** — with type declarations (C++, D, C#)
**Implicit** (PHP, Lua, JavaScript)

> RU:
> Вывод типов
> **Явный и Неявный**
>
> Явно-типизированные языки отличаются тем, что тип новых переменных, функций, их аргументов нужно задавать явно.

In **duck** typing, an object's suitability is determined by the presence of certain methods and properties, rather than the type of the object itself.

> RU:
>
> Неявная типизация, латентная типизация или утиная типизация в ООП-языках — определение факта реализации определённого интерфейса объектом без явного указания или наследования этого интерфейса, а просто по реализации полного набора его методов.
