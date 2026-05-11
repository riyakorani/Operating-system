# 🚀 Operating System (OS) — FAANG-Level Introduction Notes

# What is an Operating System?

An **Operating System (OS)** is system software that acts as an interface between:

* User
* Application Programs
* Computer Hardware

The OS manages hardware resources and provides services to applications.

Without an OS:

* applications cannot run properly
* hardware cannot be managed efficiently
* users cannot interact easily with the computer

Examples:

* Windows
* Linux
* macOS
* Android
* iOS

---

# Why Do We Need an Operating System?

Imagine using hardware directly:

* manually allocating RAM
* manually controlling CPU
* directly communicating with hardware
* handling keyboard signals yourself

This would be extremely difficult.

The Operating System simplifies everything.

---

# Main Goals of an Operating System

## 1. Convenience

Makes the system easy to use.

Examples:

* opening applications
* clicking icons
* saving files

---

## 2. Efficiency

Uses hardware efficiently.

Resources include:

* CPU
* RAM
* Disk
* I/O Devices

---

## 3. Resource Management

OS allocates resources among multiple programs.

Example:

* browser uses RAM
* game uses GPU
* music player uses speakers

---

## 4. Security & Protection

Protects system from:

* unauthorized access
* malware
* memory corruption
* illegal operations

---

# Basic Structure of a Computer System

```text
+----------------------+
|        User          |
+----------------------+
           ↓
+----------------------+
| Application Programs |
| Chrome, VS Code etc. |
+----------------------+
           ↓
+----------------------+
|  Operating System    |
+----------------------+
           ↓
+----------------------+
| Hardware Components  |
| CPU, RAM, Disk etc.  |
+----------------------+
```

---

# Major Functions of an Operating System

# 1. Process Management

OS manages:

* processes
* execution
* scheduling
* synchronization

Examples:

* switching between applications
* multitasking

---

# 2. Memory Management

OS handles:

* RAM allocation
* deallocation
* paging
* virtual memory

---

# 3. File Management

OS manages:

* files
* folders
* permissions
* storage organization

Examples:

* create file
* rename file
* delete file

---

# 4. Device Management

OS controls hardware devices:

* keyboard
* mouse
* printer
* monitor
* speakers

Using:

* device drivers

---

# 5. CPU Scheduling

OS decides:

* which process gets CPU
* how long it runs

This is called scheduling.

---

# 6. Security & Protection

Provides:

* authentication
* access control
* isolation
* encryption

---

# 7. User Interface

Types:

* GUI (Graphical User Interface)
* CLI (Command Line Interface)

Examples:

* Terminal
* CMD
* Desktop Interface

---

# Kernel ⭐ MOST IMPORTANT

Kernel is the CORE part of the Operating System.

It directly interacts with hardware.

Responsibilities:

* process management
* memory management
* device management
* scheduling
* system calls

Without kernel:
Operating System cannot function.

---

# Types of Kernels

# 1. Monolithic Kernel

All services run inside kernel space.

Examples:

* Linux

Advantages:

* fast

Disadvantages:

* large kernel
* crash affects entire system

---

# 2. Microkernel

Only essential services remain in kernel.

Other services run in user space.

Advantages:

* modular
* secure

Disadvantages:

* slower communication

---

# Shell

Shell acts as interface between:

* user
* operating system

Examples:

* Bash
* PowerShell
* CMD

Example command:

```bash
mkdir project
```

Shell sends requests to kernel.

---

# User Mode vs Kernel Mode ⭐ VERY IMPORTANT

Operating systems use TWO MODES.

---

# User Mode

Applications run here.

Restrictions:

* cannot directly access hardware
* cannot access kernel memory

Examples:

* browser
* games
* editors

---

# Kernel Mode

Operating system core runs here.

Privileges:

* full memory access
* hardware control
* device management

---

# Why Two Modes Exist?

For security and stability.

Without protection:

* applications could crash system
* malware could access memory
* bugs could damage OS

---

# Mode Switching

When application needs OS service:

1. system call generated
2. CPU enters kernel mode
3. OS performs operation
4. CPU returns to user mode

---

# System Calls ⭐ VERY IMPORTANT

System calls are interface between:

* applications
* operating system

Applications request services through system calls.

Examples:

* opening files
* creating processes
* reading keyboard input

---

# Common System Calls

# Process Control

* fork()
* exec()
* exit()

---

# File Management

* open()
* read()
* write()
* close()

---

# Device Management

* ioctl()

---

# Example Flow of System Call

```text
User opens file
      ↓
Application requests OS
      ↓
System call generated
      ↓
Kernel accesses disk
      ↓
Data returned
```

---

# What Happens When You Open an Application?

Example:
Opening Chrome.

Steps:

1. executable loaded into RAM
2. process created
3. memory allocated
4. CPU scheduled
5. UI displayed

Operating System manages EVERYTHING.

---

# Interrupts ⭐ VERY IMPORTANT

Interrupt:
A signal sent to CPU indicating attention is required.

Examples:

* keyboard press
* mouse click
* disk completion
* timer completion

---

# Why Interrupts Are Needed?

Without interrupts:
CPU would continuously check devices.

This wastes CPU time.

Interrupts improve:

* efficiency
* responsiveness
* CPU utilization

---

# Interrupt Handling Flow

```text
Device sends interrupt
         ↓
CPU pauses current task
         ↓
Interrupt Handler executes
         ↓
CPU resumes previous task
```

---

# Types of Interrupts

# 1. Hardware Interrupt

Generated by hardware.

Examples:

* keyboard
* network card

---

# 2. Software Interrupt

Generated by software.

Examples:

* system calls

---

# Boot Process ⭐ IMPORTANT

Booting:
Process of starting computer.

---

# Boot Steps

# 1. Power On

Computer receives power.

---

# 2. BIOS / UEFI Executes

Checks hardware.

Called:
POST (Power-On Self Test)

---

# 3. Bootloader Loads

Bootloader loads OS kernel into memory.

Examples:

* GRUB

---

# 4. Kernel Starts

Kernel initializes:

* memory
* CPU
* drivers

---

# 5. System Ready

Login screen appears.

---

# Multiprogramming

Multiple programs remain in memory simultaneously.

CPU switches between them.

Goal:
maximize CPU utilization.

---

# Multitasking

Running multiple tasks apparently at same time.

Actually:
CPU rapidly switches between tasks.

Examples:

* coding while music plays
* browser + editor + video

---

# Time Sharing

CPU time divided among users/processes.

Each gets small time slice.

---

# Real-Time Operating System (RTOS)

Used where response time is critical.

Examples:

* robotics
* aircraft systems
* medical systems

---

# Distributed Operating System

Multiple computers behave like single system.

---

# Network Operating System

Designed for network management.

Examples:

* server operating systems

---

# Program vs Process ⭐

| Program        | Process           |
| -------------- | ----------------- |
| Passive        | Active            |
| Stored on disk | Running in memory |
| Static         | Dynamic           |
| No execution   | Under execution   |

Example:

* Chrome installer → Program
* Running Chrome → Process

---

# Important Terms

| Term           | Meaning              |
| -------------- | -------------------- |
| Process        | Running program      |
| Thread         | Lightweight process  |
| Kernel         | Core of OS           |
| System Call    | Request to OS        |
| Interrupt      | Attention signal     |
| Scheduler      | Chooses next process |
| Context Switch | CPU switches process |

---

# Real-Life Analogy

Imagine a restaurant.

| Real World | OS Concept       |
| ---------- | ---------------- |
| Customers  | Users            |
| Waiter     | Operating System |
| Kitchen    | Hardware         |
| Orders     | Processes        |

Operating System coordinates everything like waiter.

---

# FAANG-Level Interview Questions ⭐

# Basic Questions

1. What is an Operating System?
2. What are the functions of OS?
3. Difference between kernel and shell?
4. Difference between user mode and kernel mode?

---

# Intermediate Questions

5. Why are system calls needed?
6. Why are interrupts important?
7. What happens during booting?
8. Difference between program and process?

---

# Advanced Questions

9. Why is kernel mode dangerous?
10. Why is context switching expensive?
11. Why does multiprogramming improve CPU utilization?
12. Why are interrupts better than polling?

---

# Quick Revision Sheet 🚀

| Topic            | Key Idea                            |
| ---------------- | ----------------------------------- |
| OS               | Interface between user and hardware |
| Kernel           | Core of OS                          |
| Shell            | User interface to OS                |
| Process          | Running program                     |
| System Call      | Application requests OS service     |
| Interrupt        | Signal requiring CPU attention      |
| User Mode        | Restricted mode                     |
| Kernel Mode      | Privileged mode                     |
| Multitasking     | Multiple tasks together             |
| Multiprogramming | Multiple programs in memory         |

---

# Summary

Operating System:

* manages hardware
* executes programs
* allocates resources
* handles memory
* schedules CPU
* provides security
* enables multitasking

It is the MOST IMPORTANT software layer in a computer system.

---

