# Mission 3 — Understand the operating system

## 1. Task / objective

Explore macOS, processes, storage, paths and file permissions, and explain operating-system responsibilities.

## 2. Work completed

### Task 3.1 — System exploration

I explored basic system information and checked storage usage and running system activity on macOS.

| Information | My Observation |
|---|---|
| Operating System | macOS |
| Current Account | A user account is logged in. |
| Storage | Checked used and available storage using Terminal. |
| System Activity | Several applications and background processes were running. |

**Useful commands:**

```bash
sw_vers
df -h /
top -l 1 | head -n 12
```

Personal account names, device names and other identifying information were not included.

### Task 3.2 — Processes

A process is an instance of a program that is currently running. A PID (Process Identifier) is a number used by the operating system to distinguish running processes.

Examples of processes I observed:

- Brave
- Finder

**Questions and answers:**

- **What is a process?** A running instance of a program.
- **What does PID represent?** A unique identifier assigned to a process while it is running.

### Task 3.3 — Paths and permissions

An absolute path describes the complete location of a file starting from the filesystem root, whereas a relative path describes a file's location in relation to the current working directory.

- **Absolute path:** Shows the complete location of a file.
- **Relative path:** Shows the location based on the current folder.
- **Read (`r`):** Permission to read a file or directory.
- **Write (`w`):** Permission to modify a file or directory.
- **Execute (`x`):** Permission to execute a file or access/traverse a directory.

The `ls -l` command can be used on a practice file inside the repository to inspect its permissions.

### Task 3.4 — Operating-system responsibilities

| Responsibility | Explanation | Example |
|---|---|---|
| Process management | Schedules and manages running programs. | Sharing CPU time between a browser and editor |
| Memory management | Allocates and tracks RAM used by programs. | Giving a browser memory while it runs |
| Device management | Coordinates hardware through drivers and system services. | Managing keyboard input and display output |
| File management | Organises files and directories and controls access. | Saving a document in a folder |
| User interface / shell | Lets users interact with the computer. | macOS desktop or Terminal |
| Security and permissions | Controls access to accounts, files and resources. | Requiring permission to access protected files |

## 3. Commands / tools used

`sw_vers`, `df -h /`, `top`, `head`, `pwd`, `ls -l`, Activity Monitor.

## 4. My understanding

The operating system manages hardware resources and provides common services to applications. Processes are running programs, paths identify file locations, and permissions determine which actions are allowed.

## 5. Difficulties faced

Initially, I couldn't understand the difference between absolute and relative paths. However, after learning about both concepts and how they work, I was able to understand the difference clearly.
