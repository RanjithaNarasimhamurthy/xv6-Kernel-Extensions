# xv6 Kernel Extensions

This repository contains my implementation of three Operating Systems labs based on the
xv6 teaching OS. The labs focus on extending kernel functionality, implementing system
calls, filesystem enhancements, and understanding synchronization mechanisms.

---

## Overview

The goal of these labs is to gain hands-on experience with:

- Kernel-level programming in C
- System call implementation and the kernel-user interface
- Process and memory management
- File system internals and inode structures
- Synchronization primitives for concurrent access

All implementations are done in C within the xv6 kernel.

---

## Lab Breakdown

### Lab 1 — System Calls and Process Information

**Objective:** Extend xv6 by adding custom system calls to retrieve system and
process-level information.

**Features Implemented:**

- `sysinfo(int param)` — returns system-level information such as number of
  processes and memory usage
- `procinfo(struct pinfo *info)` — retrieves per-process details including PID,
  process state, memory usage, and parent process

**Concepts Covered:**
- System call interface and dispatch table
- Kernel-user space interaction using `copyout` and `copyin`
- Process table traversal
- Struct copying between kernel and user space

---

### Lab 2 — Symbolic Links (File System)

**Objective:** Add support for symbolic links in the xv6 file system.

**Features Implemented:**

- New file type: `T_SYMLINK`
- New system call: `symlink(char *target, char *path)`
- Modified `open()` to resolve symbolic links recursively and respect the
  `O_NOFOLLOW` flag
- Depth limit to prevent infinite loops during resolution

**Key Design Decisions:**
- Symlink resolution limited to a maximum depth of 10
- Edge cases handled: cyclic links, broken links, file vs directory access

**Concepts Covered:**
- File system inodes and inode types
- Path resolution via `namei`
- File descriptor handling
- Safe kernel-level recursion

---

### Lab 3 — RCU (Read-Copy Update) Synchronization

**Objective:** Implement and analyze Read-Copy Update for safe concurrent access
in read-heavy workloads.

**Features Implemented:**

- `rcu_read_lock()` and `rcu_read_unlock()` for readers
- `synchronize_rcu()` to wait for all active readers before reclaiming memory
- Deferred memory freeing after grace period completion

**Testing Includes:**
- Concurrent readers and writers
- Preemption scenarios
- Grace period validation and memory safety checks

**Concepts Covered:**
- Lock-free synchronization
- Read-heavy workload optimization
- Grace periods and deferred reclamation
- Kernel concurrency

---

## Setup and Running

### Prerequisites

- Linux or macOS environment
- `gcc`, `make`, `qemu`

### Steps

```bash
# Clone the repository
git clone <your-repo-url>
cd xv6-labs

# Build xv6
make

# Run xv6 in QEMU
make qemu
```

---

## Testing

Each lab includes user-level test programs to validate functionality.

```bash
$ sysinfotest
$ procinfotest
$ symlinktest
$ rcutest
```

- System calls are tested via user programs in `user/`
- Symlink behavior is tested with nested and cyclic paths
- RCU is tested under concurrent read and write workloads

---

## Project Structure

```
xv6/
├── kernel/
│   ├── sysproc.c          # System call implementations
│   ├── proc.c             # Process management
│   ├── fs.c               # File system
│   ├── sysfile.c          # File-related system calls
│   └── rcu.c              # RCU synchronization
├── user/
│   ├── sysinfotest.c
│   ├── procinfotest.c
│   ├── symlinktest.c
│   └── rcutest.c
├── Makefile
└── README.md
```

---

## Challenges and Learnings

- Handling kernel-user memory safely using `copyout` and `copyin` without
  causing kernel panics
- Avoiding infinite loops in symbolic link resolution through depth limiting
- Debugging kernel panics caused by incorrect pointer handling and null dereferences
- Understanding concurrency issues in RCU — particularly grace period timing
  and race conditions between readers and writers

---

## Author

**Ranjitha Narasimhamurthy**
MS in Computer Science, UC Riverside
