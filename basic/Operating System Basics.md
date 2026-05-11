# 🧠 Operating System Basics — FAANG-Level Deep Notes# What Happens When You Press the Power Button? ⭐Booting Process:```textPower Button Pressed        ↓SMPS supplies power        ↓BIOS/UEFI starts        ↓POST runs        ↓Bootloader loads        ↓Kernel loads into RAM        ↓OS starts services        ↓Login Screen Appears

BIOS vs UEFI
BIOSUEFIOlder firmwareModern firmwareSlowerFasterMBR partitioningGPT partitioningLimited featuresAdvanced featuresText interfaceBetter UI support

POST (Power-On Self Test)
Checks:


RAM


CPU


Keyboard


Storage


Hardware devices


If hardware fails:


beep sounds


error messages appear



Bootloader ⭐
Bootloader loads Operating System kernel into memory.
Examples:


GRUB


Windows Boot Manager


Responsibilities:


locate OS


load kernel


start execution



Kernel Loading
Kernel initializes:


memory


scheduler


device drivers


process tables


file systems


After this:
OS becomes operational.

What is a Process? ⭐ VERY IMPORTANT
A Process is:

A program under execution.

Examples:


running Chrome


music player


VS Code



Process Components
A process contains:
+-------------------+| Program Code      |+-------------------+| Data Section      |+-------------------+| Heap              |+-------------------+| Stack             |+-------------------+

1. Code Section
Contains:


instructions


executable code



2. Data Section
Stores:


global variables


static variables



3. Heap ⭐
Used for:


dynamic memory allocation


Examples:


malloc()


new


Heap grows upward.

4. Stack ⭐
Stores:


function calls


local variables


return addresses


Stack grows downward.

Heap vs Stack ⭐ IMPORTANT
HeapStackDynamic memoryFunction memorySlowerFasterLarge memorySmaller memoryManual managementAutomatic managementPossible memory leaksAutomatically cleared

Process States ⭐ MOST IMPORTANT
A process changes states during execution.

Process State Diagram
        +------+        | New  |        +------+            ↓        +------+        | Ready|        +------+            ↓        +--------+        |Running |        +--------+         ↓     ↓      Waiting  Terminated

1. New State
Process is being created.

2. Ready State
Process is:


loaded in memory


waiting for CPU



3. Running State
CPU is executing instructions.

4. Waiting / Blocked State
Process waits for:


I/O


keyboard input


disk operation



5. Terminated State
Execution completed.

What is PCB? ⭐ VERY IMPORTANT
PCB = Process Control Block
OS stores process information inside PCB.

PCB Contains
+----------------------+| Process ID (PID)     || Process State        || CPU Registers        || Program Counter      || Memory Info          || Scheduling Info      || Open Files           |+----------------------+

Why PCB is Important?
During context switching:
OS saves process information inside PCB.
Without PCB:
process execution cannot resume correctly.

What is Context Switching? ⭐
CPU switches from one process to another.

Context Switching Flow
Process A running        ↓Interrupt occurs        ↓OS saves Process A state        ↓Loads Process B state        ↓CPU executes Process B

Why Context Switching is Expensive?
Because OS must:


save registers


save program counter


load new process state


switch memory mappings


This adds overhead.

CPU Scheduler ⭐
CPU Scheduler decides:

Which process gets CPU next.


Types of Schedulers
1. Long-Term Scheduler
Selects:


which processes enter memory


Controls:


degree of multiprogramming



2. Short-Term Scheduler ⭐
Selects:


next process for CPU


Runs VERY frequently.

3. Medium-Term Scheduler
Temporarily removes processes from memory.
Used in swapping.

What is a Thread? ⭐
Thread:

Smallest unit of CPU execution.

A process can contain multiple threads.
Example:


Chrome tabs


video rendering


games



Process vs Thread ⭐ IMPORTANT
ProcessThreadHeavyweightLightweightSeparate memoryShared memorySlower switchingFaster switchingMore overheadLess overhead

Why Threads are Faster?
Threads share:


code


memory


files


So switching requires less work.

Multithreading ⭐
Multiple threads execute within same process.
Advantages:


responsiveness


parallelism


better CPU utilization



Concurrency vs Parallelism ⭐ FAANG FAVORITE
ConcurrencyParallelismMultiple tasks progress togetherMultiple tasks run simultaneouslySingle CPU possibleRequires multiple cores

Example
Concurrency:
CPU rapidly switches:Task A → Task B → Task A
Parallelism:
Core 1 → Task ACore 2 → Task B

CPU-Bound vs I/O-Bound Processes ⭐
CPU-Bound
Spends more time using CPU.
Examples:


gaming


calculations


AI training



I/O-Bound
Spends more time waiting for I/O.
Examples:


downloading


file reading


database queries



Multiprocessing ⭐
Using multiple CPUs/cores simultaneously.
Advantages:


high performance


true parallelism



Symmetric Multiprocessing (SMP)
All processors are equal.
Modern systems use SMP.

Dual Mode Operation ⭐
Operating systems use:


User Mode


Kernel Mode


To protect system from dangerous instructions.

Privileged Instructions
Can only execute in kernel mode.
Examples:


I/O operations


memory management


interrupt handling



Why User Programs Cannot Access Hardware Directly?
Security + Stability.
Otherwise:


apps could corrupt memory


malware could destroy system


crashes become common



DMA (Direct Memory Access) ⭐
DMA allows devices to transfer data directly to RAM.
Without CPU involvement.
Advantages:


faster I/O


less CPU overhead



Polling vs Interrupts ⭐
PollingInterruptCPU continuously checks deviceDevice notifies CPUWastefulEfficientBusy waitingBetter utilization

Trap ⭐
Trap:

Software-generated interrupt.

Examples:


divide by zero


invalid memory access


system calls



Real-Life Analogy for OS ⭐
Imagine Airport System:
Real WorldOS ConceptPassengersProcessesRunwayCPUAir Traffic ControlSchedulerLuggage AreaMemorySecurityProtection Mechanism
OS coordinates entire system like airport management.

FAANG-Level Interview Questions ⭐
Basic


What is a process?


Difference between process and thread?


What is PCB?



Intermediate


Why is context switching expensive?


Difference between concurrency and parallelism?


Why are threads lightweight?



Advanced


Why does multithreading improve performance?


Why does excessive context switching reduce performance?


Why is DMA faster?


Why are interrupts better than polling?



Quick Revision Sheet 🚀
TopicKey IdeaProcessProgram under executionPCBStores process infoThreadLightweight processSchedulerSelects next processContext SwitchCPU switches processHeapDynamic memoryStackFunction/local memoryConcurrencyTasks progress togetherParallelismTasks run simultaneouslyDMADirect device-memory transfer
