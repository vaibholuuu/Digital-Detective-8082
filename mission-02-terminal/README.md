# Mission 2 — Become Comfortable with the Terminal

## 1. Task / Objective

The objective of this mission was to practise using the macOS Terminal for directory navigation and file management, understand command-line flags and pipes, and learn the purpose of package managers.

## 2. Work Completed

### Task 2.1 — Basic Terminal Command Reference

I explored the following commands to understand basic directory navigation and file operations.

| Operation | Command | Description |
|---|---|---|
| Show current location | `pwd` | Displays the current working directory. |
| List files | `ls` | Lists files and folders in the current directory. |
| Detailed listing | `ls -l` | Displays detailed file information. |
| Go to parent directory | `cd ..` | Moves one level up to the parent directory. |
| Create a folder | `mkdir practice` | Creates a new directory named `practice`. |
| Create a file | `touch notes.txt` | Creates an empty text file. |
| Copy a file | `cp notes.txt copy.txt` | Creates a copy of an existing file. |
| Rename a file | `mv copy.txt new-copy.txt` | Renames the file. |
| View file contents | `cat notes.txt` | Displays the contents of a text file. |

### Task 2.2 — Safe File Creation and Modification

I practised file operations inside a dedicated `terminal-practice` directory within my assignment repository.

The following commands were used:

```bash
mkdir -p terminal-practice
cd terminal-practice

printf "First line\n" > practice.txt
printf "Second line\n" >> practice.txt

cat practice.txt

cp practice.txt practice-backup.txt
mv practice-backup.txt renamed-backup.txt
```

**Understanding the operations:**

- `>` writes new content to a file, replacing any existing content.
- `>>` appends new content to the end of a file without removing existing content.
- `cp` creates a duplicate of a file while keeping the original unchanged.
- `mv` moves a file or renames it when used within the same directory.
- `pwd` displays the current working directory.
- `ls` helps inspect the files and folders available in the current directory.

**Expected output of `cat practice.txt`:**

```text
First line
Second line
```

**Expected final directory structure:**

```text
terminal-practice/
├── practice.txt
└── renamed-backup.txt
```

This exercise helped me understand how to create, modify, copy and rename files safely using Terminal commands.

### Task 2.3 — Understanding Flags and Pipes

I explored command flags and pipes to understand how commands can be customised and combined.

**Commands practised:**

```bash
ls
ls -lah
ls -l | head
```

**Explanation of flags:**

| Flag | Description |
|---|---|
| `-l` | Displays files in long listing format with detailed information. |
| `-a` | Includes hidden files and directories. |
| `-h` | Displays file sizes in a human-readable format. |

**Understanding pipes (`|`):**

A pipe sends the output of the command on its left as input to the command on its right.

For example:

```bash
ls -l | head
```

- `ls -l` generates a detailed directory listing.
- `|` passes the output to the next command.
- `head` displays only the first few lines of the output (10 lines by default).

This helped me understand how multiple commands can work together to perform operations efficiently.

### Task 2.4 — Understanding Package Managers

A package manager is a tool used to install, update and remove software while managing dependencies.

**Homebrew** is a popular package manager for macOS that simplifies software management through Terminal commands.

The following commands can be used to check its availability:

```bash
brew --version
brew list
```

**Purpose of the commands:**

- `brew --version` checks whether Homebrew is installed and displays its version.
- `brew list` displays the packages installed through Homebrew.

As instructed, I did not install or uninstall any software for this task. If Homebrew was unavailable, it was to be recorded as not installed.

**Observation:** Homebrew was already installed.

---

## 3. Commands / Tools Used

The following commands and utilities were explored during this mission:

| Category | Commands |
|---|---|
| Directory navigation | `pwd`, `cd` |
| Directory listing | `ls`, `ls -l`, `ls -lah` |
| Directory creation | `mkdir` |
| File creation and modification | `touch`, `printf` |
| File operations | `cp`, `mv` |
| File inspection | `cat`, `head` |
| Redirection operators | `>`, `>>` |
| Command piping | `\|` |
| Package management | `brew --version`, `brew list` |

---

## 4. My Understanding

Through this mission, I developed a basic understanding of how to use the macOS Terminal for everyday file and directory management.

The key concepts I learned are:

1. Terminal commands allow users to interact with the operating system through a command-line interface.
2. The current working directory determines where relative-path commands operate.
3. Commands such as `pwd` and `ls` help navigate and inspect directories.
4. File operations such as copying, moving and renaming can be performed directly through the Terminal.
5. The `>` and `>>` operators perform different types of file redirection.
6. Flags modify the behaviour and output of commands.
7. Pipes (`|`) connect commands by passing output from one command to another.
8. Package managers such as Homebrew simplify software installation and dependency management.

Overall, this mission improved my familiarity with command-line operations and helped me understand the importance of the Terminal in software development.

---

## 5. Difficulties Faced

I did not face any particular major difficulties while performing the tasks in this mission. The commands were straightforward to understand and execute, and the exercises helped reinforce the basic concepts of Terminal usage.

---

## 6. Conclusion

Mission 2 provided practical experience with the macOS Terminal. I learned how to navigate directories, manage files, use command flags and pipes, and understand the purpose of package managers.

These fundamentals will be useful in future programming assignments and development workflows involving Git, GitHub and other command-line tools.

**Status: Mission 2 — Completed.**
