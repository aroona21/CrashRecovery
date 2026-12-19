# Crash Recovery and Journaling System Using Write-Ahead Logging (WAL)

A C++-based Operating Systems project demonstrating transaction logging, simulated system crashes, and crash recovery through a file-based key-value storage system.

## 1. Project Overview

The **Crash Recovery and Journaling System** demonstrates how a storage system can maintain data consistency when a program is unexpectedly interrupted during a transaction.

The project implements a file-based key-value store that uses **Write-Ahead Logging (WAL)** to record operations before applying changes to the main storage file.

When the application restarts, its recovery mechanism examines the log, replays committed operations, and ignores incomplete transactions.

The project also demonstrates basic process management by creating a separate worker process using Windows process APIs.

## 2. Project Objectives

- Implement basic key-value storage operations.
- Demonstrate Write-Ahead Logging (WAL).
- Maintain a separate log file for transaction records.
- Distinguish committed and incomplete transactions.
- Simulate crashes during transaction execution.
- Recover committed operations after restarting the application.
- Demonstrate parent-child process interaction.

## 3. Operating Systems Concepts

| Concept | Implementation |
|---|---|
| File Management | Data and transaction logs are maintained in text files. |
| Write-Ahead Logging | Operations are recorded in the WAL before being applied to storage. |
| Crash Recovery | The recovery module examines the log and replays committed operations. |
| Transaction Management | Commit records distinguish completed transactions from incomplete ones. |
| Process Management | A parent process launches and waits for a separate worker process. |

## 4. Main Features

### Key-Value Storage Operations

The application supports:

- **SET:** Creates a new key-value pair.
- **GET:** Retrieves the value associated with a key.
- **UPDATE:** Modifies an existing value.
- **DELETE:** Removes an existing key-value pair.

### Write-Ahead Logging

Before an operation is applied to the main storage file, its information is recorded in the Write-Ahead Log.

A commit record is used to identify completed transactions.

### Crash Simulation

The application demonstrates two crash scenarios:

1. **Committed Transaction Crash:** Simulates a crash after a transaction has been committed but before its changes have been applied to the main storage file. Recovery replays the committed operation after restarting.

2. **Incomplete Transaction Crash:** Simulates a crash before a transaction is committed. Recovery ignores the incomplete operation.

### Automatic Recovery

When the application starts, the recovery mechanism checks the WAL and restores the changes represented by committed log records.

### Process Management

The application can launch a separate worker process using Windows `CreateProcessA()`. The parent process waits for the child process using `WaitForSingleObject()` and retrieves its exit status.

## 5. Project Structure

```text
CrashRecovery/
│
├── main.cpp
├── storage.cpp
├── storage.h
├── wal.cpp
├── wal.h
├── recovery.cpp
├── recovery.h
│
├── data/
│   ├── storage.txt
│   └── wal.txt
│
├── test/
│   └── test_cases.txt
│
├── README.md
├── Makefile
└── .gitignore
```

### File Descriptions

| File | Description |
|---|---|
| `main.cpp` | Contains the main menu, user interaction, program flow and process management. |
| `storage.cpp` | Implements storage operations such as SET, GET, UPDATE and DELETE. |
| `storage.h` | Contains declarations for storage-related functions. |
| `wal.cpp` | Implements Write-Ahead Logging and transaction logging. |
| `wal.h` | Contains declarations for WAL-related functions. |
| `recovery.cpp` | Implements the crash recovery mechanism. |
| `recovery.h` | Contains declarations for recovery functions. |
| `data/storage.txt` | Stores the main key-value records. |
| `data/wal.txt` | Stores transaction log records. |
| `test/test_cases.txt` | Contains project test cases. |
| `Makefile` | Provides build instructions. |

## 6. Technologies Used

- **Programming Language:** C++
- **Compiler:** GCC (g++)
- **Development Environment:** Visual Studio Code
- **Compiler Distribution:** MSYS2 UCRT64
- **Operating System:** Windows
- **Storage:** Text files
- **Process Management:** Windows API

## 7. Installation and Execution

### Prerequisites

Ensure that the following are installed:

- Windows operating system
- Visual Studio Code
- GCC C++ compiler (g++)
- MSYS2 UCRT64 toolchain

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project directory:

```bash
cd CrashRecovery
```

### Step 2: Compile the Project

Run the following command in the VS Code terminal:

```bash
g++ -std=c++11 -Wall main.cpp storage.cpp wal.cpp recovery.cpp -o main.exe
```

### Step 3: Run the Application

```powershell
.\main.exe
```

**Note:** The project uses Windows-specific process management APIs, so the current implementation is intended to run on Windows.

## 8. Application Menu

The application provides the following menu options:

| Option | Operation |
|---|---|
| 1 | SET |
| 2 | GET |
| 3 | DELETE |
| 4 | UPDATE |
| 5 | Recover |
| 6 | Simulate Committed Crash |
| 7 | Exit |
| 8 | Simulate Incomplete Transaction |
| 9 | Run Child Process |

## 9. Testing

The project includes test cases covering normal storage operations, crash recovery and process management.

| Test Case | Description |
|---|---|
| TC-01 | SET operation |
| TC-02 | GET operation |
| TC-03 | UPDATE operation |
| TC-04 | DELETE operation |
| TC-05 | Recovery of a committed transaction after a simulated crash |
| TC-06 | Ignoring an incomplete transaction during recovery |
| TC-07 | Child process execution |
| TC-08 | Handling an invalid menu choice |

Test cases are documented in the `test/test_cases.txt` file.


## 10. Academic Information

**Project:** Crash Recovery and Journaling System Using Write-Ahead Logging (WAL)  
**Course:** Operating Systems  
**Institution:** Bahria University, Islamabad  
**Semester:** 5th Semester  
**Degree Program:** BS Computer Science

