# Computer Architecture & Operating Systems

A study reference covering core concepts in computer architecture, hardware, and operating systems.

---

## Table of Contents
1. [Insights of Computer Architecture](#a-insights-of-computer-architecture)
2. [Computer Hardware and its Role](#b-computer-hardware-and-its-role)
3. [Form Factors and their Purpose](#c-form-factors-and-their-purpose)
4. [Types of RAM and Hard Disks](#d-types-of-ram-and-hard-disks)
5. [Purpose of RAID](#e-purpose-of-raid)
6. [BIOS and UEFI](#f-bios-and-uefi)
7. [OS Architecture: Windows, Linux, UNIX, Android, iOS](#g-operating-system-architecture)
8. [OS Services and Components](#h-operating-system-services-and-components)
9. [User Mode, Kernel Mode, and Types of Kernels](#i-user-mode-kernel-mode-and-types-of-kernels)
10. [Dynamic Link Library (DLL)](#j-dynamic-link-library-dll)
11. [File System and Security Management (Hands-on)](#k-file-system-and-security-management-hands-on-windowslinux)
12. [Files, Types of Files, and File Systems](#l-files-types-of-files-and-file-systems)
13. [File Security and Permissions](#m-file-security-and-basics-of-file-permissions--access-modes)

---

## a) Insights of Computer Architecture

Computer architecture defines how a computer system is structured and how its components interact to execute instructions. It spans two layers:

- **Instruction Set Architecture (ISA)** — the interface between hardware and software (registers, instruction formats, addressing modes). Examples: x86, x86-64, ARM, RISC-V.
- **Microarchitecture** — the actual implementation of the ISA (pipelining, caching, branch prediction, execution units).

**Core components:**
- **CPU (Central Processing Unit)** — fetches, decodes, and executes instructions (Control Unit + ALU + Registers).
- **Memory Hierarchy** — registers → cache (L1/L2/L3) → RAM → secondary storage, balancing speed vs. cost vs. capacity.
- **Buses** — data, address, and control buses that move information between components.
- **I/O Subsystem** — handles communication with peripherals.

**Key design concepts:**
- **Von Neumann Architecture** — single memory for data and instructions (most general-purpose PCs).
- **Harvard Architecture** — separate memory for data and instructions (common in embedded/DSP systems).
- **Pipelining** — overlapping instruction execution stages to improve throughput.
- **Parallelism** — multi-core, multi-threading, SIMD/vector processing.

---

## b) Computer Hardware and its Role

| Component | Role |
|---|---|
| **CPU** | Executes instructions; the "brain" of the system. |
| **Motherboard** | Central circuit board connecting all components. |
| **RAM** | Volatile working memory for active processes. |
| **Storage (HDD/SSD)** | Non-volatile, persistent data storage. |
| **GPU** | Handles graphics rendering and parallel compute workloads. |
| **PSU (Power Supply Unit)** | Converts and delivers electrical power to components. |
| **Cooling System** | Dissipates heat (fans, heat sinks, liquid cooling). |
| **Input Devices** | Keyboard, mouse, scanner — send data to the system. |
| **Output Devices** | Monitor, printer, speakers — present processed data. |
| **NIC (Network Interface Card)** | Enables network communication. |

Hardware provides the physical resources; software (OS + applications) directs how those resources are used.

---

## c) Different Types of Form Factors and their Purpose

Form factor refers to the physical size, shape, and layout standard of hardware (mainly motherboards and cases).

**Motherboard form factors:**
- **ATX (Advanced Technology eXtended)** — standard desktop size, good expansion slot count.
- **Micro-ATX (mATX)** — smaller than ATX, fewer expansion slots, cost-effective.
- **Mini-ITX** — compact, used in small form factor (SFF) builds/HTPCs.
- **E-ATX (Extended ATX)** — larger, used in high-end workstations/servers with more slots.

**Server form factors:**
- **Tower Server** — standalone, like a large desktop; low density, easy cooling.
- **Rack Server** — mounted in standard racks (measured in "U" units); space-efficient for data centers.
- **Blade Server** — ultra-dense, shares power/cooling/networking via a chassis.

**Purpose:** Form factor determines compatibility (case, PSU, cooling), scalability, and deployment context — desktop, server room, embedded, or portable device.

---

## d) Types of RAM and Hard Disks

### RAM Types
- **SRAM (Static RAM)** — fast, no need for refreshing; used in CPU caches; expensive.
- **DRAM (Dynamic RAM)** — needs periodic refresh; used as main system memory; cheaper, higher density.
- **DDR SDRAM generations** — DDR3, DDR4, DDR5: each generation increases speed and reduces power consumption while maintaining backward-incompatible physical slots.
- **ECC RAM (Error-Correcting Code)** — detects/corrects memory errors; used in servers.

### Hard Disk / Storage Types
- **HDD (Hard Disk Drive)** — magnetic spinning platters; high capacity, lower cost, slower (mechanical seek time).
- **SSD (Solid State Drive)** — flash memory, no moving parts; much faster read/write, more durable, costlier per GB.
- **NVMe SSD** — SSD connected via PCIe lanes instead of SATA; drastically higher throughput and lower latency.
- **Hybrid Drives (SSHD)** — combine HDD capacity with a small SSD cache for speed.

---

## e) Purpose of RAID

**RAID (Redundant Array of Independent Disks)** combines multiple physical disks into a logical unit to improve performance, redundancy, or both.

| RAID Level | Description | Benefit |
|---|---|---|
| **RAID 0** | Striping, no redundancy | High performance, no fault tolerance |
| **RAID 1** | Mirroring | Redundancy — data duplicated on 2 disks |
| **RAID 5** | Striping with distributed parity | Balance of performance + fault tolerance (1 disk can fail) |
| **RAID 6** | Like RAID 5, dual parity | Tolerates 2 disk failures |
| **RAID 10 (1+0)** | Mirrored + striped | High performance and redundancy, needs more disks |

**Purpose:** Increase data availability, protect against disk failure, and/or boost I/O performance — critical for servers and enterprise storage.

---

## f) BIOS and UEFI

| Aspect | BIOS | UEFI |
|---|---|---|
| **Full Form** | Basic Input/Output System | Unified Extensible Firmware Interface |
| **Interface** | Text-based, keyboard only | Graphical, mouse support |
| **Boot Mode** | MBR (Master Boot Record) | GPT (GUID Partition Table) — supports larger disks |
| **Disk Support** | Max ~2TB | Supports disks beyond 2TB |
| **Boot Speed** | Slower | Faster boot |
| **Security** | No native secure boot | Supports Secure Boot (prevents unauthorized OS/bootloaders) |
| **Architecture** | 16-bit processes | 32-bit/64-bit |

**Role:** Both are firmware stored on the motherboard that initializes hardware and loads the OS during POST (Power-On Self-Test), acting as the bridge between hardware and the operating system.

---

## g) Operating System Architecture

The OS manages hardware resources and provides services to applications.

- **Windows**
  - Hybrid kernel (combines microkernel and monolithic traits).
  - Layers: Hardware Abstraction Layer (HAL) → Kernel → Executive Services → Win32 Subsystem → User Applications.
  - Uses the NTFS file system, Windows Registry for configuration.

- **Linux**
  - Monolithic kernel with loadable kernel modules (LKM) for modularity.
  - Layers: Hardware → Kernel (process/memory/device management) → Shell/System Calls → Applications.
  - Open-source; distributions include Ubuntu, Fedora, CentOS/RHEL, Debian.

- **UNIX**
  - Predecessor to Linux; also monolithic, layered design.
  - Emphasizes "everything is a file" philosophy and modular, small utility tools piped together.
  - Variants: AIX, Solaris, HP-UX, BSD.

- **Android**
  - Built on a modified Linux kernel.
  - Layers: Linux Kernel → Hardware Abstraction Layer (HAL) → Android Runtime (ART) + Native Libraries → Java API Framework → Applications.
  - Each app runs in its own sandboxed process/VM instance.

- **iOS**
  - Based on a Darwin (XNU hybrid kernel — derived from BSD and Mach).
  - Layers: Core OS → Core Services → Media Layer → Cocoa Touch (UI layer).
  - Tightly integrated with Apple hardware; strong sandboxing model.

---

## h) Operating System Services and Components

**Core Services:**
- **Process Management** — creation, scheduling, termination of processes.
- **Memory Management** — allocation, paging, virtual memory.
- **File Management** — creating, reading, writing, organizing files/directories.
- **Device Management** — drivers and I/O control.
- **Security & Access Control** — authentication, authorization, permissions.
- **Networking** — protocol stacks, socket communication.
- **User Interface** — CLI (Command Line Interface) or GUI (Graphical User Interface).
- **Error Detection & Handling** — monitoring hardware/software faults.

**Key Components:**
- **Kernel** — the core managing hardware/resources.
- **Shell** — interprets user commands (CLI, e.g., Bash, PowerShell).
- **System Calls** — interface for applications to request kernel services.
- **Device Drivers** — translate OS commands into hardware-specific instructions.
- **File System** — organizes and manages stored data.

---

## i) User Mode, Kernel Mode, and Types of Kernels

### User Mode vs Kernel Mode
| Aspect | User Mode | Kernel Mode |
|---|---|---|
| **Privilege** | Restricted; limited direct hardware access | Full, unrestricted access to hardware/memory |
| **Runs** | Applications (browsers, editors) | OS core, drivers |
| **Crash Impact** | Isolated to the process | Can crash the entire system |
| **Access to Resources** | Via system calls only | Direct |

A CPU mode-bit indicates the current privilege level; transitioning from user to kernel mode happens via system calls, interrupts, or exceptions.

### Types of Kernels
- **Monolithic Kernel** — entire OS (process, memory, file, device management) runs in kernel space as one large program. Fast, but a bug can crash the system. (e.g., Linux, traditional UNIX)
- **Microkernel** — only essential services (IPC, basic scheduling, minimal memory management) run in kernel space; other services run in user space. More stable/secure, but slower due to context switching. (e.g., Minix, QNX)
- **Hybrid Kernel** — combines monolithic speed with microkernel modularity. (e.g., Windows NT, macOS/Darwin)
- **Exokernel** — minimal abstraction; gives applications near-direct hardware access for maximum flexibility (mostly research systems).
- **Nanokernel** — even smaller than microkernel, handles only the most basic hardware abstraction (often used in embedded systems).

---

## j) Dynamic Link Library (DLL)

A **DLL** (on Windows; equivalent to a **shared object `.so`** on Linux) is a compiled library of code and data that multiple programs can use simultaneously.

**Key characteristics:**
- **Code Sharing** — multiple applications can use one DLL instance in memory, saving RAM and disk space.
- **Modularity** — functionality can be updated in the DLL without recompiling the application (as long as the interface stays consistent).
- **Dynamic Linking** — linked to a program at runtime rather than compile time (as opposed to static libraries `.lib`).
- **Loading types:**
  - **Load-time linking** — DLL loaded when the application starts.
  - **Run-time linking** — DLL loaded explicitly during execution using functions like `LoadLibrary()` (Windows) or `dlopen()` (Linux).

**Common examples:** `kernel32.dll`, `user32.dll`, `.NET` framework DLLs.

**Benefits:** reduced memory footprint, easier updates/patches, smaller executable sizes.
**Drawbacks:** "DLL Hell" — version conflicts when different apps require different versions of the same DLL.

---

## k) File System and Security Management (Hands-on Windows/Linux)

### Windows (Hands-on Basics)
```
# View file permissions (PowerShell)
Get-Acl "C:\path\to\file.txt" | Format-List

# Grant permission
icacls "C:\path\to\file.txt" /grant Username:F     # F = Full Control

# Deny permission
icacls "C:\path\to\file.txt" /deny Username:W      # W = Write

# View disk/file system info
Get-Volume
```
- Uses **NTFS** (New Technology File System) — supports permissions (ACLs), encryption (EFS), compression, journaling.
- Also supports **FAT32** (older, simpler, no permissions) and **exFAT** (for large removable drives).

### Linux (Hands-on Basics)
```bash
# View permissions
ls -l file.txt
# Output: -rwxr-xr-- 1 owner group  size date file.txt

# Change permissions
chmod 750 file.txt        # numeric mode
chmod u+x file.txt        # symbolic mode

# Change ownership
chown user:group file.txt

# View disk/file system info
df -hT
mount | column -t
```
- Common file systems: **ext4** (default on most distros), **XFS**, **Btrfs** (supports snapshots/checksums).
- Permissions model: **owner / group / others**, each with **read (r), write (w), execute (x)**.

---

## l) Files, Types of Files, and File Systems

### What is a File?
A file is a named collection of related data stored on a storage device, treated as the basic unit of storage.

### Types of Files
- **Text Files** — human-readable (`.txt`, `.csv`, `.log`).
- **Binary Files** — machine-readable (`.exe`, `.bin`, images, executables).
- **System Files** — required for OS operation (`.sys`, `.dll`, `.so`).
- **Directory/Folder Files** — special files that store references to other files.
- **Special/Device Files** (Linux/UNIX) — represent hardware devices (e.g., `/dev/sda`).
- **Executable Files** — programs the OS can run directly (`.exe`, ELF binaries).
- **Configuration Files** — store settings (`.ini`, `.conf`, `.yaml`, `.json`).
- **Compressed/Archive Files** — bundled/reduced-size data (`.zip`, `.tar.gz`, `.rar`).

### File Systems
A file system defines how data is stored, organized, named, and retrieved on a storage device.

| File System | Platform | Notes |
|---|---|---|
| **NTFS** | Windows | Journaling, permissions, encryption, large file support |
| **FAT32** | Cross-platform | Simple, 4GB file size limit, no permissions |
| **exFAT** | Cross-platform | Designed for flash drives, no 4GB limit |
| **ext4** | Linux | Journaling, default on most Linux distros |
| **XFS** | Linux | High performance, used often in enterprise/servers |
| **Btrfs** | Linux | Snapshots, checksums, self-healing features |
| **APFS** | macOS/iOS | Optimized for SSDs, encryption, snapshots |
| **HFS+** | Older macOS | Predecessor to APFS |

**Core file system functions:** naming, storage allocation (blocks/clusters), metadata tracking (size, timestamps, permissions), directory structure (hierarchical tree), and access control.

---

## m) File Security and Basics of File Permissions / Access Modes

### Windows (NTFS Permissions / ACLs)
- **Full Control, Modify, Read & Execute, List Folder Contents, Read, Write** — granular permission levels assigned per user/group via Access Control Lists (ACLs).
- **Inheritance** — subfolders/files can inherit permissions from parent folders.
- **EFS (Encrypting File System)** — file-level encryption tied to user credentials.
- **BitLocker** — full-disk encryption for data-at-rest protection.

### Linux/UNIX (Permission Model)
Each file has three permission sets — **owner, group, others** — each with **read (r=4), write (w=2), execute (x=1)**.

```
-rwxr-xr--
 │││ │││ │││
 │││ │││ └── others: r-- (read only)
 │││ └────── group:  r-x (read + execute)
 └────────── owner:  rwx (read + write + execute)
```

- **Numeric (octal) notation:** e.g., `chmod 754 file` → owner=7(rwx), group=5(r-x), others=4(r--)
- **Special permissions:**
  - **SUID (Set User ID)** — runs a file with the file owner's privileges.
  - **SGID (Set Group ID)** — runs a file with the group's privileges / inherits group on new files in a directory.
  - **Sticky Bit** — restricts deletion of files in a shared directory to the file's owner (commonly used on `/tmp`).

### General Security Principles
- **Principle of Least Privilege** — grant only the minimum access necessary.
- **Access Control Lists (ACLs)** — fine-grained permission definitions beyond basic owner/group/others.
- **Encryption at rest** — protects data even if storage media is stolen.
- **Auditing/Logging** — tracks file access for accountability and intrusion detection.

---

*End of document.*
