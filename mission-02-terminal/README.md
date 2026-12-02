# Mission 2 — Become Comfortable with the Terminal

## 1. Task / Objective

The objective of this mission was to become familiar with the macOS Terminal and understand how to interact with the operating system using command-line instructions.

The tasks focused on:
- Navigating directories and inspecting files.
- Creating, copying, moving, renaming and deleting practice files.
- Understanding command flags and options.
- Learning how input/output redirection and pipes work.
- Understanding package managers and the role of Homebrew in macOS.

---

## 2. Work Completed

### Task 2.1 — Basic Terminal Commands

I explored the basic commands used to navigate directories and manage files through the macOS Terminal.

| Command | Purpose |
|---|---|
| `pwd` | Displays the current working directory. |
| `ls` | Lists files and folders in the current directory. |
| `ls -l` | Displays files in a detailed format, including permissions and file sizes. |
| `cd ..` | Moves one level up to the parent directory. |
| `mkdir practice` | Creates a directory named `practice`. |
| `touch practice/notes.txt` | Creates an empty text file. |
| `cp practice/notes.txt practice/notes-copy.txt` | Creates a copy of an existing file. |
| `mv practice/notes-copy.txt practice/backup.txt` | Renames or moves a file. |
| `cat practice/notes.txt` | Displays the contents of a text file. |

**Observations:**
- `pwd` helped identify the current working directory.
- `ls` displayed the files and directories available in the current location.
- `mkdir` and `touch` were useful for creating directories and files.
- `cp` created a duplicate without modifying the original.
- `mv` allowed files to be renamed or relocated.
- `cat` displayed the contents of text files directly in the Terminal.

### Task 2.2 — Safe File Creation and Modification

For this task, I used a dedicated `terminal-practice` directory to practise file operations without affecting other assignment files.

The following commands were used:

```bash
mkdir -p terminal-practice
cd terminal-practice

touch diary.txt

echo "First line" > diary.txt
echo "Second line" >> diary.txt

cat diary.txt

cp diary.txt diary-backup.txt

mv diary-backup.txt diary-copy.txt
```

**Understanding file operations:**

| Operator / Command | Explanation |
|---|---|
| `>` | Creates a file or replaces its existing contents. |
| `>>` | Appends new content without deleting existing content. |
| `cp` | Creates a duplicate of a file. |
| `mv` | Moves or renames a file. |
| `cat` | Displays file contents. |

**Expected output of `cat diary.txt`:**

```text
First line
Second line
```

**Final practice directory structure:**

```text
terminal-practice/
├── diary.txt
└── diary-copy.txt
```

This exercise demonstrated how files can be created, modified, copied and renamed using simple Terminal commands.

### Task 2.3 — Understanding Flags and Pipes

I explored command flags and pipes to understand how commands can be customised and combined.

| Command | Function |
|---|---|
| `ls` | Displays a basic directory listing. |
| `ls -l` | Displays a detailed listing. |
| `ls -la` | Displays detailed information, including hidden files. |
| `ls -lah` | Displays hidden files with detailed, human-readable file sizes. |
| `ls -lah \| head -n 5` | Displays only the first five lines of the directory listing. |

**Understanding flags:**

- `-l`: Displays files in long listing format.
- `-a`: Includes hidden files and directories.
- `-h`: Displays file sizes in a human-readable format.

**Understanding pipes (`|`):**

A pipe passes the output of one command as input to another command.

For example:

```bash
ls -lah | head -n 5
```

Here:
1. `ls -lah` generates a detailed directory listing.
2. The pipe (`|`) sends that output to the next command.
3. `head -n 5` displays only the first five lines.

This demonstrated how multiple commands can be combined to perform operations more efficiently.

### Task 2.4 — Understanding Package Managers

I studied the purpose of package managers and explored Homebrew, a popular package manager for macOS.

The following commands were used to check its availability:

```bash
brew --version
brew list
```

**Purpose of the commands:**

- `brew --version`: Checks whether Homebrew is installed and displays its version.
- `brew list`: Displays the packages installed through Homebrew.

**What is a package manager?**

A package manager is a tool that simplifies the installation, updating and removal of software.

Homebrew helps macOS users manage software packages and their dependencies through Terminal commands rather than manually downloading and configuring every application.

**My observation:**

[FILL IN: State whether Homebrew was already installed. If installed, mention its version. If not installed, write "Homebrew was not installed on my system."]

No additional software was installed or removed during this task.

---

## 3. Commands and Tools Used

The following commands and utilities were explored during this mission:

| Category | Commands |
|---|---|
| Directory navigation | `pwd`, `cd` |
| Directory inspection | `ls`, `ls -l`, `ls -la`, `ls -lah` |
| Directory creation | `mkdir` |
| File creation | `touch`, `echo` |
| File operations | `cp`, `mv` |
| File inspection | `cat`, `head` |
| Input/output redirection | `>`, `>>` |
| Command combination | `|` |
| Package management | `brew --version`, `brew list` |

---

## 4. My Understanding

Through this mission, I developed a better understanding of how the macOS Terminal works and how command-line operations can simplify everyday file management.

Key concepts I learned:

1. The Terminal allows users to interact with the operating system through text-based commands.
2. Directories are folders used to organise files and other directories.
3. Relative paths are interpreted from the current working directory.
4. The `pwd` command helps identify the location in which commands will operate.
5. The `>` and `>>` operators perform different types of file redirection.
6. Command flags modify the behaviour and output of commands.
7. Pipes allow the output of one command to become the input of another.
8. Package managers such as Homebrew simplify software installation and dependency management.

Overall, this mission helped me become more comfortable with command-line operations and understand why the Terminal is an important tool for developers.

---

## 5. Difficulties Faced

[FILL IN AFTER VERIFYING]

If no significant issues were encountered:

No major difficulties were encountered while performing the basic Terminal operations. The commands were relatively straightforward once I understood the purpose of each command and its syntax.

---

## 6. How I Resolved Them

[FILL IN AFTER VERIFYING]

If no significant issues were encountered:

Not applicable. The tasks were completed using the provided command instructions and by observing the output generated in the Terminal.

---

## 7. Evidence / Files

The following evidence can be included to demonstrate the completion of this mission:

- [ ] Screenshot of `pwd` and `ls` commands.
- [ ] Screenshot showing the `terminal-practice` directory.
- [ ] Screenshot showing the contents of `diary.txt`.
- [ ] Screenshot showing `diary-copy.txt` after copying and renaming.
- [ ] Screenshot demonstrating command flags and pipes.
- [ ] Screenshot showing the Homebrew version or its unavailability.
- [ ] Screenshot of the final practice directory structure.

**Privacy note:** Personal usernames, private directory paths and other sensitive information should be hidden or redacted before uploading screenshots to GitHub.

---

## 8. Commit Details

| Field | Details |
|---|---|
| Commit message | `[FILL IN AFTER COMMITTING]` |
| Pushed to GitHub | `[YES / NO — VERIFY ON GITHUB]` |
| Commit short hash | `[FILL IN AFTER COMMITTING]` |
| Commit URL | `[FILL IN AFTER COMMITTING]` |

**Suggested commit message:**

```bash
git add .
git commit -m "Complete Mission 2 - Terminal Basics"
git push
```

The commit and push should be performed from the assignment repository after verifying the files and changes.

---

## 9. Conclusion

Mission 2 provided practical exposure to the macOS command-line environment. I learned how to navigate directories, create and manage files, inspect command output, use flags and pipes, and understand the role of package managers.

These fundamentals will be useful in future development tasks, especially when working with Git, GitHub, programming environments and command-line development tools.

**Mission 2 completed — Building confidence with the macOS Terminal.**
