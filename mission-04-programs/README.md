# Mission 4 — How programs run

## 1. Task / objective

Create and run a simple Python program and compare compilers with interpreters.

## 2. Work completed

### Task 4.1 — Creating and running a Python program

Created a Python file named `hello.py` containing the following code:

```python
print("Hello from Python")
```

Executed the program from the same directory using:

```bash
python3 hello.py
```

**Expected output:**

```text
Hello from Python
```

### Task 4.2 — Compiler and interpreter comparison

| Point | Compiler | Interpreter |
|---|---|---|
| When translation / execution happens | Translates source code before the resulting program is run. | Executes instructions at runtime, often while reading or processing the program. |
| Typical output | Often produces machine code or another executable form. | Often executes directly or uses an intermediate representation/runtime. |
| One example | A C compiler such as Clang. | A Python interpreter such as CPython. |
| One advantage | The resulting program can run without recompiling the source each time. | Convenient for interactive use and quick testing. |

A compiler generally translates a program before it runs, while an interpreter carries out instructions at runtime. The distinction is not absolute: modern language implementations may combine compilation and interpretation.

Python's implementation commonly compiles source code into bytecode and then executes that bytecode using its virtual machine.

## 3. Commands / tools used

- `python3 hello.py` — Runs the Python script.
- Text editor — Used to create and save the `hello.py` file.

## 4. My understanding

A program is a set of instructions that tells a computer what to do. A compiler and an interpreter are different approaches to translating or executing those instructions. I also learned that real-world language implementations, such as Python, can combine both approaches.

## 5. Difficulties faced

No major difficulties.
