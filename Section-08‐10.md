# `Chapter 8.  Monitor and Manage Linux Processes`

## Process States and Lifecycle

Determine status, resource use, and ownership of running programs on a system, to control them.

## Definition of a Process

A process is a running instance of a launched, executable program. From the moment that a process is created, it consists of the following items:

* An address space of allocated memory

* Security properties, including ownership credentials and privileges

* One or more execution threads of program code

* A process state



The environment of a process is a list of information that includes the following items:

* Local and global variables

* A current scheduling context

* Allocated system resources, such as file descriptors and network ports


An existing parent process duplicates its own address space, which is known as a process fork, to create a child process structure. Every new process is assigned a unique process ID (PID) for tracking and security purposes. The PID and the parent's process ID (PPID) are elements of the new process environment. Any process can create a child process. All processes are descendants of the first system process, systemd, on a Red Hat system.

<img width="880" height="213" alt="image" src="https://github.com/user-attachments/assets/d51e8dc6-16a0-4a74-9781-93085011c270" />

Through the fork routine, a child process inherits security identities, previous and current file descriptors, port and resource privileges, environment variables, and program code. A child process can then execute its own program code.

Normally, a parent process sleeps when the child process runs, and sets a wait request to be signaled when the child completes. After the child process exits, it closes or discards its resources and environment, and leaves a zombie resource, which is an entry in the process table. The parent, which is signaled to wake when the child exits, cleans the process table of the child's entry, and it frees the last resource of the child process. The parent process then continues with its own program code execution.


## Describe Process States

In a multitasking operating system, each CPU (or CPU core) can be working on one process at a time. As a process runs, its immediate requirements for CPU time and resource allocation change. Processes are assigned a state, which changes as circumstances dictat

<img width="863" height="500" alt="image" src="https://github.com/user-attachments/assets/9c306fbc-e4b0-4ad8-92f1-2bcec5647556" />


## Linux Process States

<!--StartFragment-->
Name | Flag | Kernel-defined state name and description
-- | -- | --
Running | R | TASK_RUNNING: The process is either executing on a CPU or waiting to run. The process can be executing user routines or kernel routines (system calls), or be queued and ready when in the Running (or Runnable) state.
Sleeping | S | TASK_INTERRUPTIBLE: The process is waiting for some condition: a hardware request, system resource access, or a signal. When an event or signal satisfies the condition, the process returns to Running.
D | TASK_UNINTERRUPTIBLE: This process is also sleeping, but unlike the S state, does not respond to signals. It is used only when process interruption might cause an unpredictable device state.
K | TASK_KILLABLE: Same as the uninterruptible D state, but modified to allow a waiting task to respond to the signal to kill it (exit completely). Utilities often display Killable processes as the D state.
I | TASK_REPORT_IDLE: A subset of state D. The kernel does not count these processes when calculating the load average. It is used for kernel threads. The TASK_UNINTERRUPTIBLE and TASK_NOLOAD flags are set. It is similar to TASK_KILLABLE, and is also a subset of state D. It accepts fatal signals.
Stopped | T | TASK_STOPPED: The process is stopped (suspended), usually by being signaled by a user or another process. The process can be continued (resumed) by another signal to return to running.
T | TASK_TRACED: A process that is being debugged is also temporarily stopped and shares the T state flag.
Zombie | Z | EXIT_ZOMBIE: A child process signals to its parent as it exits. All resources except for the process identity (PID) are released.
X | EXIT_DEAD: When the parent cleans up (reaps) the remaining child process structure, the process is now released completely. This state cannot be observed in process-listing utilities.

<!--EndFragment-->


## Importance of Process States

When troubleshooting a system, it is important to understand how the kernel communicates with processes, and how processes communicate with each other. The system assigns a state to every new process. The S column of the top command or the STAT column of the ps command shows the state of each process. 

On a single CPU system, only one process can run at a time. It is possible to see several processes with an R state. However, not all processes are running consecutively; some of them are in waiting status.
```
[user@host ~]$ top
PID USER  PR  NI    VIRT    RES    SHR S  %CPU  %MEM   TIME+    COMMAND
2259 root 20   0  270856  40316   8332 S   0.3   0.7   0:00.25  sssd_kcm
   1 root 20   0  171820  16140  10356 S   0.0   0.3   0:01.62  systemd
   2 root 20   0       0      0      0 S   0.0   0.0   0:00.00  kthreadd
...output omitted...
```

```
[user@host ~]$ ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
...output omitted...
root         2  0.0  0.0      0     0 ?        S    11:57   0:00 [kthreadd]
student   3448  0.0  0.2 266904  3836 pts/0    R+   18:07   0:00 ps aux
...output omitted...
```
Use signals to suspend, stop, resume, terminate, or interrupt processes. Processes can catch signals from the kernel, other processes, and other users on the same system. 

## Listing Processes
The ps command is used for listing detailed information for current processes.

* User identification (UID), which determines process privileges

* Unique process identification (PID)

* Amount of used CPU and elapsed real time

* Amount of allocated memory

* The process stdout location, which is known as the controlling terminal

* The current process state

## Important

The Linux version of the ps command supports the following option formats:

* UNIX (POSIX) options, which can be grouped and must be preceded by a dash

* BSD options, which can be grouped and must not be used with a dash

* GNU long options, which are preceded by two dashes

For example, the ps -aux command is not the same as the ps aux command.

The common ps command aux option displays all processes including processes without a controlling terminal. A long listing (lax options) provides more detail, and gives faster results by avoiding username lookups. The similar UNIX syntax uses the -ef options to display all processes. In the following examples, scheduled kernel threads are displayed in brackets at the top of the list.

```
[user@host ~]$ ps aux
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.1  0.2 171820 16140 ?        Ss   16:47   0:01 /usr/lib/systemd/systemd ...
root           2  0.0  0.0      0     0 ?        S    16:47   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        I<   16:47   0:00 [rcu_gp]
root           4  0.0  0.0      0     0 ?        I<   16:47   0:00 [rcu_par_gp]
root           6  0.0  0.0      0     0 ?        I<   16:47   0:00 [kworker/0:0H-events_highpri]
...output omitted...
[user@host ~]$ ps lax
F   UID     PID    PPID PRI  NI    VSZ   RSS WCHAN  STAT TTY  TIME COMMAND
4     0       1       0  20   0 171820 16140 -      Ss   ?    0:01 /usr/lib/systemd/systemd ...
1     0       2       0  20   0      0     0 -      S    ?    0:00 [kthreadd]
1     0       3       2   0 -20      0     0 -      I<   ?    0:00 [rcu_gp]
1     0       4       2   0 -20      0     0 -      I<   ?    0:00 [rcu_par_gp]
1     0       6       2   0 -20      0     0 -      I<   ?    0:00 [kworker/0:0H-events_highpri]
...output omitted...
[user@host ~]$ ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root           1       0  0 16:47 ?        00:00:01 /usr/lib/systemd/systemd ...
root           2       0  0 16:47 ?        00:00:00 [kthreadd]
root           3       2  0 16:47 ?        00:00:00 [rcu_gp]
root           4       2  0 16:47 ?        00:00:00 [rcu_par_gp]
root           6       2  0 16:47 ?        00:00:00 [kworker/0:0H-events_highpri]
...output omitted...
```

By default, the ps command with no options selects all processes with the current user's effective user ID (EUID), and selects processes that are associated with the terminal that is running the command. Zombie processes are listed with the exiting or defunct label.

You can use the ps command --forest option to display the processes in a tree format so you can view relationships between parent and child processes.

The default output of the ps command is sorted by process ID number. At first glance, the output might appear to use chronological order, but the kernel reuses process IDs, so the order is less structured than it appears. Use the ps command -O or --sort options to sort the output. The display order matches that of the system process table, which reuses table rows when processes die and spawn.

## Control Jobs

Use Bash job control to manage multiple processes that were started from the same terminal session.

## Describe Jobs and Sessions

With the job control shell feature, a single shell instance can run and manage multiple commands.

A job is associated with each pipeline that is entered at a shell prompt. All processes in that pipeline are part of the job and are members of the same process group. You can consider a minimal pipeline to be only one command that is entered in the shell prompt to create a job with only one member.

Only one job at a time can read input and keyboard-generated signals from a particular terminal window. Processes that are part of that job are foreground processes of that controlling terminal.

A background process of that controlling terminal is any other job that is associated with that terminal. Background processes of a terminal cannot read input or receive keyboard-generated interrupts from the terminal, but can write to the terminal. A background job might be stopped (suspended) or it might be running. If a running background job tries to read from the terminal, then it is automatically suspended.

Each terminal runs in its own session, and can have a foreground process and any number of background processes. A job that runs in its own session belongs to its controlling terminal.

The ps command shows the device name of the controlling terminal in the TTY column. Some processes, such as system daemons, are started by the system and not from a controlling terminal. These processes are not members of a job, and cannot be brought to the foreground. The ps command displays a question mark (?) in the TTY column for these processes.

## Run Jobs in the Background

Any command or pipeline can be started in the background by appending an ampersand (&) character to the command. The Bash shell displays a job number (unique to the session) and the PID of the new child process. The shell does not wait for the child process to terminate, but instead displays the shell prompt.
```
[user@host ~]$ sleep 10000 &
[1] 5947
[user@host ~]$
```

When a command line with a pipe (|) is sent to the background, the PID of the last command in the pipeline is displayed. All pipeline processes are members of that job.
```
[user@host ~]$ example_command | sort | mail -s "Sort output" &
[1] 5998
```

Use the jobs command to display the list of jobs for the shell's session.
```
[user@host ~]$ jobs
[1]+ Running    sleep 10000 &
[user@host ~]$
```

Use the fg command to bring a background job to the foreground. Use the (%jobNumber) format to specify the process to foreground.

the sleep command is running in the foreground on the controlling terminal. The shell itself is asleep and waiting for this child process to exit.
```
[user@host ~]$ fg %1
sleep 10000
```

To send a foreground process to the background, press the keyboard-generated suspend request (Ctrl+z) in the terminal. The job is placed in the background and suspended.
```
[user@host ~]$ sleep 10000
^Z
[1]+  Stopped                 sleep 10000
[user@host ~]$
```

The ps j command displays information about jobs. Use the ps j command to find process and session information.

* The PID is the unique process ID of the process.

* The PPID is the PID of the parent process of this process, the process that started (forked) it.

* The PGID is the PID of the process group leader, normally the first process in the job's pipeline.

The SID is the PID of the session leader, which (for a job) is normally the interactive shell that is running on its controlling terminal.

In the next example, the sleep command is currently suspended and the process state is T.
```
[user@host ~]$ ps j
 PPID   PID  PGID   SID TTY      TPGID STAT   UID   TIME COMMAND
 2764  2768  2768  2768 pts/0     6377 Ss    1000   0:00 /bin/bash
 2768  5947  5947  2768 pts/0     6377 T     1000   0:00 sleep 10000
 2768  6377  6377  2768 pts/0     6377 R+    1000   0:00 ps j
```

Use the bg command with the job ID to start running the suspended process.
```
[user@host ~]$ bg %1
[1]+ sleep 10000 &
```

The shell warns a user who attempts to exit a terminal window (session) with suspended jobs. If the user tries again to exit immediately, then the suspended jobs are killed.

# Kill Processes

## Process Control with Signals

A signal is a software interrupt that is delivered to a process. Signals report events to an executing program. Events that generate a signal can be an error, an external event (an I/O request or an expired timer), or by the explicit use of a signal-sending command or keyboard sequence.

The following table lists the fundamental signals that system administrators use for routine process management. Refer to signals by their short (HUP) or proper (SIGHUP) name.

## Fundamental process management signals


<!--StartFragment-->
Signal | Name | Definition
-- | -- | --
1 | HUP | Hangup : Reports termination of the controlling process of a terminal. Also requests process re-initialization (configuration reload) without termination.
2 | INT | Keyboard interrupt : Causes program termination. It can be blocked or handled. Sent by pressing the INTR (Interrupt) key sequence (Ctrl+c).
3 | QUIT | Keyboard quit : Similar to SIGINT; adds a process dump at termination. Sent by pressing the QUIT key sequence (Ctrl+\).
9 | KILL | Kill, unblockable : Causes abrupt program termination. It cannot be blocked, ignored, or handled; consistently fatal.
15 default | TERM | Terminate : Causes program termination. Unlike SIGKILL, it can be blocked, ignored, or handled. The "clean" way to ask a program to terminate; it allows the program to complete essential operations and self-cleanup before termination.
18 | CONT | Continue : Sent to a process to resume if stopped. It cannot be blocked. Even if handled, it always resumes the process.
19 | STOP | Stop, unblockable : Suspends the process. It cannot be blocked or handled.
20 | TSTP | Keyboard stop : Unlike SIGSTOP, it can be blocked, ignored, or handled. Sent by pressing the suspend key sequence (Ctrl+z).

<!--EndFragment-->

Each signal has a default action, which is usually one of the following actions:

* Term : Terminate a program (exit) immediately.

* Core : Save a program's memory image (core dump), and then terminate.

* Stop : Stop a running program (suspend) and wait to continue (resume).

Programs react to the expected event signals by implementing handler routines to ignore, replace, or extend a signal's default action.


## Send Signals by Explicit Request

You can specify signals either by name (for example, with the -HUP or -SIGHUP options) or by number (with the related -1 option). Users can kill their processes, but root privilege is required to kill processes that other users own.

The kill command uses a PID number to send a signal to a process. Despite its name, you can use the kill command to send any signal, not just those signals for terminating programs. You can use the kill command -l option to list the names and numbers of all available signals.

```
[user@host ~]$ kill -l
 1) SIGHUP      2) SIGINT      3) SIGQUIT     4) SIGILL      5) SIGTRAP
 6) SIGABRT     7) SIGBUS      8) SIGFPE      9) SIGKILL    10) SIGUSR1
11) SIGSEGV    12) SIGUSR2    13) SIGPIPE    14) SIGALRM    15) SIGTERM
16) SIGSTKFLT  17) SIGCHLD    18) SIGCONT    19) SIGSTOP    20) SIGTSTP
...output omitted...
```
```
[user@host ~]$ ps aux | grep job
5194 0.0 0.1 222448 2980 pts/1 S  16:39 0:00 /bin/bash /home/user/bin/control job1
5199 0.0 0.1 222448 3132 pts/1 S  16:39 0:00 /bin/bash /home/user/bin/control job2
5205 0.0 0.1 222448 3124 pts/1 S  16:39 0:00 /bin/bash /home/user/bin/control job3
5430 0.0 0.0 221860 1096 pts/1 S+ 16:41 0:00 grep --color=auto job
```
```
[user@host ~]$ kill 5194
[user@host ~]$ ps aux | grep job
user   5199  0.0  0.1 222448  3132 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job2
user   5205  0.0  0.1 222448  3124 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job3
user   5783  0.0  0.0 221860   964 pts/1    S+   16:43   0:00 grep --color=auto job
[1]   Terminated              control job1
```
```
[user@host ~]$ kill -9 5199
[user@host ~]$ ps aux | grep job
user   5205  0.0  0.1 222448  3124 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job3
user   5930  0.0  0.0 221860  1048 pts/1    S+   16:44   0:00 grep --color=auto job
[2]-  Killed                  control job2
```
```
[user@host ~]$ kill -SIGTERM 5205
user   5986  0.0  0.0 221860  1048 pts/1  S+  16:45  0:00 grep --color=auto job
[3]+  Terminated              control job3
```

## Control Specific Processes

Use the pkill command to signal one or more processes that match selection criteria. Selection criteria can be a command name, a process that a specific user owns, or all system-wide processes. Processes and sessions can be individually or collectively signaled.

Because the initial process in a login session (session leader) is designed to handle session termination requests and to ignore unintended keyboard signals, killing all of a user's processes and login shells requires the SIGKILL signal.

When a process is in the T (stopped/traced) state, such as after receiving a SIGSTOP signal, the process cannot respond to signals like SIGTERM, which is what the pkill and killall commands send by default. As a result, the process remains in the T state and is displayed in the output of the top and ps commands, even after using the pkill command.

Use the pgrep command to identify the PID numbers to kill. This command operates similarly to the pkill command, including most of the same options, except that the pgrep command lists processes rather than killing them.

Use the pgrep command with the -l option to list the process names and IDs. Use either command with the -u option to specify the ID of the user who owns the processes. The following example lists the processes for the bob user and then sends the SIGKILL signal to all processes of that user.
```
[root@host ~]# pgrep -l -u bob
6964 bash
6998 sleep
6999 sleep
7000 sleep
[root@host ~]# pkill -SIGKILL -u bob
[root@host ~]# pgrep -l -u bob
```

When processes that require attention are in the same login session, killing all of a user's processes might not be needed. Use the w command to determine the controlling terminal for the session, and then kill only the processes that reference the same terminal ID.

Unless SIGKILL is specified, the session leader (here, the Bash login shell) successfully handles and survives the termination request, but terminates all other session processes.

Use the -t option to match processes with a specific terminal ID.

```
[root@host ~]# pgrep -l -u bob
7391 bash
7426 sleep
7427 sleep
7428 sleep
[root@host ~]# w -u bob
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
bob      tty3                      18:37    5:04   0.03s  0.03s -bash
[root@host ~]# pkill -t tty3
[root@host ~]# pgrep -l -u bob
7391 bash
[root@host ~]# pkill -SIGKILL -t tty3
[root@host ~]# pgrep -l -u bob
[root@host ~]#
```

## Important

Administrators commonly use SIGKILL.

It is always fatal, because the SIGKILL signal cannot be handled or ignored. However, it forces termination without allowing the killed process to run self-cleanup routines. Red Hat recommends sending SIGTERM first, and then trying SIGINT; and only if both fail, trying again with SIGKILL.


You can apply the same selective process termination with parent and child process relationships. Use the pstree command to view a process tree for the system or a single user. Use the parent process's PID to kill all children that it created. The parent Bash login shell survives this time, because the signal is directed only at its child processes.

```
[root@host ~]# pstree -p bob
bash(8391)─┬─sleep(8425)
           ├─sleep(8426)
           └─sleep(8427)
[root@host ~]# pkill -P 8391
[root@host ~]# pgrep -l -u bob
bash(8391)
[root@host ~]# pkill -SIGKILL -P 8391
[root@host ~]# pgrep -l -u bob
bash(8391)
```

## Signal Multiple Processes


The killall command can signal multiple processes, based on their command name.

```
[user@host ~]$ ps aux | grep job
5194  0.0  0.1 222448  2980 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job1
5199  0.0  0.1 222448  3132 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job2
5205  0.0  0.1 222448  3124 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job3
5430  0.0  0.0 221860  1096 pts/1    S+   16:41   0:00 grep --color=auto job
[user@host ~]$ killall control
[1]   Terminated              control job1
[2]-  Terminated              control job2
[3]+  Terminated              control job3
[user@host ~]$
```

## Terminate Background Jobs

To terminate background jobs, use the kill command and specify the job number.

Use the jobs command to find the job number of the process to terminate.
```
[user@host ~]$ jobs
[1]-  Running                 sleep 500 &
[2]+  Running                 sleep 1000 &
[user@host ~]$
```

Terminate a specific job by using the kill command. Prefix the job number with a percent sign (%).
```
[user@host ~]$ kill -SIGTERM %1
[user@host ~]$ jobs
[2]+  Running                 sleep 1000 &
```

## Administratively Log Out Users

First, to log off a user, identify the login session to be terminated. Use the w command to list user logins and currently running processes. Note the TTY and FROM columns to determine the closing sessions.

All user login sessions are associated with a terminal device (TTY). If the device name is pts/N, then it is a pseudo-terminal that is associated with a graphical terminal window or a remote login session. If it is ttyN, then the user is on a system console, an alternative console, or another directly connected terminal device.


```
[user@host ~]$ w -f
 12:43:06 up 27 min,  5 users,  load average: 0.03, 0.17, 0.66
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
root     tty2                      12:26   14:58   0.04s  0.04s -bash
bob      tty3                      12:28   14:42   0.02s  0.02s -bash
user     pts/1    desktop.example.com 12:41    2.00s  0.03s  0.03s w
[user@host ~]$
```

Discover how long a user has been on the system by viewing the session login time. CPU resources that current jobs consume, including background tasks and child processes, are in the JCPU column for each session. Current foreground process CPU consumption is in the PCPU column.

# Monitor Process Activity

Define load average and determine resource-intensive server processes.

## Describe Load Average

Load average is a measurement that the Linux kernel provides, to represent the perceived system load for a period of time. It can be used as a rough gauge of how many system resource requests are pending, to determine whether system load increases or decreases.

The kernel collects the current load number every five seconds based on the number of processes in runnable and uninterruptible states. This number is accumulated and reported as an exponential moving average over the most recent 1, 5, and 15 minutes.

## Load Average Calculation

The load average represents the perceived system load for a period of time. Linux determines load average by reporting how many processes are ready to run on a CPU and how many processes are waiting for disk or network I/O to complete.

* The load number is a running average of the number of processes that are ready to run (in process state R) or are waiting for I/O to complete (in process state D).

* Some UNIX systems consider only CPU usage or run queue length to indicate system load. Linux also includes disk or network usage, because the high usage of these resources can significantly impact system performance as CPU load. For high load averages with minimal CPU activity, examine disk and network activity.

Load average is a rough measurement of how many processes are currently waiting for a request to complete before they do anything else. The request might be for CPU time to run the process. Alternatively, the request might be for a critical disk I/O operation to complete, and the process cannot be run on the CPU until the request completes, even though the CPU is idle. Either way, system load is impacted, and the system appears to run more slowly because processes are waiting to run.


## Interpret Load Average Values

The uptime command is one way to display the current load average. It prints the current time, how long the machine has been up, how many user sessions are running, and the current load average.

```
[user@host ~]$ uptime
 15:29:03 up 14 min,  2 users,  load average: 2.92, 4.48, 5.20
```

The three values for the load average represent the load over the last 1, 5, and 15 minutes. It indicates whether the system load appears to be increasing or decreasing.

If the main contribution to load average is from processes that are waiting for the CPU, then you can calculate the approximate load value per CPU to determine whether the system is experiencing significant waiting.

Use the lscpu command to determine the number of CPUs on a system.

In the following example, the system is a dual-core single-socket system with two hyper threads per core. Linux treats this CPU configuration as a four-CPU system for scheduling purposes.
```
[user@host ~]$ lscpu
Architecture:        x86_64
CPU op-mode(s):      32-bit, 64-bit
Byte Order:          Little Endian
CPU(s):              4
On-line CPU(s) list: 0-3
Thread(s) per core:  2
Core(s) per socket:  2
Socket(s):           1
NUMA node(s):        1
...output omitted...
```

Imagine that the only contribution to the load number is from processes that need CPU time. Then you can divide the displayed load average values by the number of logical CPUs in the system. A value below 1 indicates adequate resource use and minimal wait times. A value above 1 indicates resource saturation and some processing delay.

```
# From lscpu, the system has four logical CPUs, so divide by 4:
#                               load average: 2.92, 4.48, 5.20
#           divide by number of logical CPUs:    4     4     4
#                                             ----  ----  ----
#                       per-CPU load average: 0.73  1.12  1.30
#
# This system's load average appears to be decreasing.
# With a load average of 2.92 on four CPUs, all CPUs were in use ~73% of the time.
# During the last 5 minutes, the system was overloaded by ~12%.
# During the last 15 minutes, the system was overloaded by ~30%.
```

An idle CPU queue has a load number of 0. Each process that waits for a CPU adds a count of 1 to the load number. If one process is running on a CPU, then the load number is 1, and the resource (the CPU) is in use, but no requests are waiting. If that process runs for an entire minute, then its contribution to the one-minute load average is 1.

However, processes that are uninterruptibly sleeping for critical I/O due to a busy disk or network resource are also included in the count and increase the load average. Although not indicating CPU use, these processes are added to the queue count, because they wait for resources and cannot run on a CPU until they get the resources. This metric is still considered as system load due to resource limitations that cause processes not to run.

Until resource saturation, a load average remains below 1, because tasks are seldom found waiting in the queue. Load average increases only when resource saturation causes requests to remain queued, and the load calculation routine counts them. When resource use approaches 100%, each extra request starts experiencing service wait time.


## Real-time Process Monitoring


The top command displays a dynamic view of the system's processes and a summary header followed by a process or thread list. Unlike the static ps command output, the top command continuously refreshes at a configurable interval and provides column reordering, sorting, and highlighting. You can make persistent changes to the top settings. The default top output columns are as follows:

* The process ID (PID).

* The process owner username (USER).

* Virtual memory (VIRT) is all the memory that the process uses, including the resident set, shared libraries, and any mapped or swapped memory pages (labeled VSZ in the ps command).

* Resident memory (RES) is the physical memory that the process uses, including any resident, shared objects (labeled RSS in the ps command).

* Process state (S) can be one of the following states:

> D = Uninterruptible Sleeping
>
> R = Running or Runnable
>
> S = Sleeping
>
> T = Stopped or Traced
>
> Z = Zombie

* CPU time (TIME) is the total processing time since the process started. It can be toggled to include a cumulative time of all previous children.

* The process command name (COMMAND).

## Fundamental Keystrokes in top Command

<!--StartFragment-->
Key | Purpose
-- | --
? or h | Help for interactive keystrokes.
l, t, m | Toggles for load, threads, and memory header lines.
1 | Toggle for individual CPUs or a summary for all CPUs in the header.
s | Change the refresh (screen) rate, in decimal seconds (such as 0.5, 1, 5).
b | Toggle reverse highlighting for Running processes; the default is bold only.
Shift+b | Enables bold use in display, in the header, and for Running processes.
Shift+h | Toggle threads; show process summary or individual threads.
u, Shift+u | Filter for any username (effective, real).
Shift+m | Sort process listing by memory usage, in descending order.
Shift+p | Sort process listing by processor use, in descending order.
k | Kill a process. When prompted, enter PID, and then signal.
r | Renice a process. When prompted, enter PID, and then nice_value.
Shift+w | Write (save) the current display configuration for use at the next top restart.
q | Quit.
f | Manage the columns by enabling or disabling fields. You can also set the sort field for top.

<!--EndFragment-->

## Chapter 9.  Control Services and Daemons

## Identify Automatically Started System Processes

List system daemons and network services that were started by the systemd service and socket units.

## Introduction to the systemd Daemon

The systemd daemon manages the startup process for Linux, including service startup and service management in general. The systemd daemon activates system resources, server daemons, and other processes, both at boot time and on a running system.

Daemons are processes that either wait or run in the background, to perform various tasks. Generally, daemons start automatically at boot time and continue to run until shutdown or until you manually stop them. By convention, daemon names end with d.

A service in the systemd sense often refers to one or more daemons. However, starting or stopping a service might instead change the state of the system once, without leaving a running daemon process afterward (called oneshot).


## Service Units Description

A systemd unit is an abstract concept to define objects that the system knows how to manage.

A unit has a name and a unit type. The name provides a unique identity to the unit. The unit type enables grouping units together with other similar unit types.

The systemd daemon uses units to manage different types of objects:

* Service units have a .service extension and represent system services. You can use service units to start often-accessed daemons, such as a web server.

* Socket units have a .socket extension and represent inter-process communication (IPC) sockets that systemd should monitor. If a client connects to the socket, then the systemd manager starts a daemon and passes the connection to it. You can use socket units to delay the start of a service at boot time and to start less often used services on demand.

* Path units have a .path extension and delay the activation of a service until a specific file-system change occurs. You can use path units for services that use spool directories, such as a printing system.

## List Service Units

```
[root@host ~]# systemctl list-units --type=service
UNIT                  LOAD    ACTIVE  SUB      DESCRIPTION
atd.service           loaded  active  running  Job spooling tools
auditd.service        loaded  active  running  Security Auditing Service
chronyd.service       loaded  active  running  NTP client/server
crond.service         loaded  active  running  Command Scheduler
dbus.service          loaded  active  running  D-Bus System Message Bus
...output omitted...
```

In this example, the --type=service option limits the type of systemd units to service units. The output has the following columns:

* UNIT
> The service unit name.

* LOAD
> Whether the systemd daemon correctly parsed the unit's configuration and loaded the unit into memory.

* ACTIVE
> The high-level activation state of the unit. This information indicates whether the unit started successfully.

* SUB
> The low-level activation state of the unit. This information indicates more detailed information about the unit. The information varies based on unit type, state, and how the unit is executed.

* DESCRIPTION
> The short description of the unit.

By default, the systemctl list-units --type=service command lists only the service units with active activation states. The systemctl list-units --all option lists all service units regardless of the activation states. Use the --state= option to filter by the values in the LOAD, ACTIVE, or SUB fields.

```
[root@host ~]# systemctl list-units --type=service --all
UNIT                          LOAD      ACTIVE   SUB     DESCRIPTION
  atd.service                 loaded    active   running Job spooling tools
  auditd.service              loaded    active   running Security Auditing ...
  auth-rpcgss-module.service  loaded    inactive dead    Kernel Module ...
  chronyd.service             loaded    active   running NTP client/server
  cpupower.service            loaded    inactive dead    Configure CPU power ...
  crond.service               loaded    active   running Command Scheduler
  dbus.service                loaded    active   running D-Bus System Message Bus
● display-manager.service     not-found inactive dead    display-manager.service
...output omitted...
```

The systemctl command without any arguments lists units that are both loaded and active.
```
[root@host ~]# systemctl
UNIT                                 LOAD   ACTIVE SUB       DESCRIPTION
proc-sys-fs-binfmt_misc.automount    loaded active waiting   Arbitrary...
sys-devices-....device               loaded active plugged   Virtio network...
sys-subsystem-net-devices-ens3.deviceloaded active plugged   Virtio network...
...output omitted...
-.mount                              loaded active mounted   Root Mount
boot.mount                           loaded active mounted   /boot
...output omitted...
systemd-ask-password-plymouth.path   loaded active waiting   Forward Password...
systemd-ask-password-wall.path       loaded active waiting   Forward Password...
init.scope                           loaded active running   System and Servi...
session-1.scope                      loaded active running   Session 1 of...
atd.service                          loaded active running   Job spooling tools
auditd.service                       loaded active running   Security Auditing...
chronyd.service                      loaded active running   NTP client/server
crond.service                        loaded active running   Command Scheduler
...output omitted...
```

The systemctl command list-units option displays units that the systemd service attempts to parse and load into memory. This option does not display services that are installed but not enabled. You can use the systemctl command list-unit-files option to see the state of all the installed unit files:
```
[root@host ~]# systemctl list-unit-files --type=service
UNIT FILE                         STATE       VENDOR PRESET
arp-ethers.service                disabled    disabled
atd.service                       enabled     enabled
auditd.service                    enabled     enabled
auth-rpcgss-module.service        static      -
autovt@.service                   alias       -
blk-availability.service          disabled    disabled
...output omitted...
```

View Service States
```
[root@host ~]# systemctl status sshd.service
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2022-03-14 05:38:12 EDT; 25min ago
       Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 1114 (sshd)
      Tasks: 1 (limit: 35578)
     Memory: 5.2M
        CPU: 64ms
     CGroup: /system.slice/sshd.service
             └─1114 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

Mar 14 05:38:12 workstation systemd[1]: Starting OpenSSH server daemon...
Mar 14 05:38:12 workstation sshd[1114]: Server listening on 0.0.0.0 port 22.
Mar 14 05:38:12 workstation sshd[1114]: Server listening on :: port 22.
Mar 14 05:38:12 workstation systemd[1]: Started OpenSSH server daemon.
...output omitted...
```

Service Unit Information

<!--StartFragment-->
Field | Description
-- | --
Loaded | Whether the service unit is loaded into memory
Active | Whether the service unit is running, and if so, for how long
Docs | Where to find more information about the service
Main PID | The main process ID of the service, including the command name
Status | More information about the service
Process | More information about related processes
CGroup | More information about related control groups

<!--EndFragment-->


Service States in the Output of systemctl

<!--StartFragment-->
Keyword | Description
-- | --
loaded | The unit configuration file is processed.
active (running) | The service is running with continuing processes.
active (exited) | The service successfully completed a one-time configuration.
active (waiting) | The service is running but is waiting for an event.
inactive | The service is not running.
enabled | The service starts at boot time.
disabled | The service is not set to start at boot time.
static | The service cannot be enabled, but an enabled unit might start it automatically.

<!--EndFragment-->


## Verify the Status of a Service

```
[root@host ~]# systemctl is-active sshd.service
active
```

```
[root@host ~]# systemctl is-enabled sshd.service
enabled
```

```
[root@host ~]# systemctl is-failed sshd.service
active
```

To list all the failed units, run the systemctl --failed --type=service command.


# Control System Services

## Start and Stop Services

Use the systemctl status command to verify the status of a service, if the service is running or stopped.
```
[root@host ~]# systemctl status sshd.service
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2022-03-23 11:58:18 EDT; 2min 56s ago
...output omitted...
```

Start services 
```
[root@host ~]# systemctl start sshd
```



Stop Services 
```
[root@host ~]# systemctl stop sshd.service
```

## Restart and Reload Services

Restart a running service; the service first stops and then starts again. On the service restart, the new process gets a new ID during the startup and thus the process ID changes.
```
[root@host ~]# systemctl restart sshd.service
```

Some services can reload their configuration files without requiring a restart, which is called a service reload. Reloading a service does not change the process ID that is associated with various service processes. 
```
[root@host ~]# systemctl reload sshd.service
```


unsure whether the service has the function to reload the configuration file changes, use the systemctl command reload-or-restart option. The command reloads the configuration changes if the reloading function is available. Otherwise, the command restarts the service to implement the new configuration changes:
```
[root@host ~]# systemctl reload-or-restart sshd.service
```

## List Unit Dependencies

Some services require other services to be running first, which creates dependencies on the other services. Other services start only on demand, rather than at boot time. In both cases, the systemd and systemctl commands start services as needed, whether to resolve the dependency or to start an infrequently used service. 

```
[root@host ~]# systemctl stop cups.service
Warning: Stopping cups, but it can still be activated by:
  cups.path
  cups.socket
```

However, to stop all the printing services on a system, you must stop all three units. Disabling the service disables the dependencies.

The systemctl list-dependencies UNIT command displays a hierarchy mapping of dependencies to start the service unit. To list reverse dependencies (units that depend on the specified unit), use the --reverse option with the command.

```
[root@host ~]# systemctl list-dependencies sshd.service
sshd.service
● ├─system.slice
● ├─sshd-keygen.target
● │ ├─sshd-keygen@ecdsa.service
● │ ├─sshd-keygen@ed25519.service
● │ └─sshd-keygen@rsa.service
● └─sysinit.target
...output omitted...
```

## Mask and Unmask Services

At times, some installed services on your system might conflict with each other. For example, many ways exist to manage mail servers (the postfix and sendmail services). Masking a service prevents an administrator from accidentally starting a service that conflicts with other services. Masking creates a link in the configuration directories to the /dev/null file, which prevents the service from starting.

```
[root@host ~]# systemctl mask sendmail.service
Created symlink /etc/systemd/system/sendmail.service → /dev/null.
```

Then, verify the state of the service 
```
[root@host ~]# systemctl list-unit-files --type=service
UNIT FILE                                   STATE
...output omitted...
sendmail.service                            masked
...output omitted...
```

Attempting to start a masked service unit fails with the following output:
```
[root@host ~]# systemctl start sendmail.service
Failed to start sendmail.service: Unit sendmail.service is masked.
```

Use the systemctl unmask command to unmask the service unit.
```
[root@host ~]# systemctl unmask sendmail
Removed /etc/systemd/system/sendmail.service.
```

## Important

You, or another unit file, can manually start a disabled service, but it does not start automatically at boot. A masked service does not start manually or automatically.


## Enable Services to Start or Stop at Boot

Starting a service on a running system does not guarantee that the service automatically starts when the system reboots. Similarly, stopping a service on a running system does not prevent it from starting again when the system reboots. Creating links in the systemd configuration directories enables the service to start at boot. You can create or remove these links by using the systemctl command with the enable or disable option.
```
[root@root ~]# systemctl enable sshd.service
Created symlink /etc/systemd/system/multi-user.target.wants/sshd.service → /usr/lib/systemd/system/sshd.service.
```

This command creates a symbolic link from the service unit file, usually in the /usr/lib/systemd/system directory, to the disk location where the systemd command looks for files, in the /etc/systemd/system/TARGETNAME.target.wants directory. Enabling a service does not start the service in the current session. To start the service and enable it to start automatically during boot, you can execute both the systemctl start and systemctl enable commands, or use the equivalent systemctl enable --now command.
```
[root@root ~]# systemctl enable --now sshd.service
Created symlink /etc/systemd/system/multi-user.target.wants/sshd.service → /usr/lib/systemd/system/sshd.service.
```

To disable the service from starting automatically, use the systemctl disable command, which removes the symbolic link that was created when enabling a service. Disabling a service does not stop the service if it is currently running. To disable and stop a service, you can execute both the systemctl stop and systemctl disable commands, or use the equivalent systemctl disable --now command.
```
[root@host ~]# systemctl disable --now sshd.service
Removed /etc/systemd/system/multi-user.target.wants/sshd.service.
```

To verify whether the service is enabled or disabled, use the systemctl is-enabled command.
```
[root@host ~]# systemctl is-enabled sshd.service
enabled
```

## Summary - Putting it together 

<!--StartFragment-->
Command | Task
-- | --
systemctl status UNIT | View detailed information about a unit's state.
systemctl stop UNIT | Stop a service on a running system.
systemctl start UNIT | Start a service on a running system.
systemctl restart UNIT | Restart a service on a running system.
systemctl reload UNIT | Reload the configuration file of a running service.
systemctl mask UNIT | Disable a service from being started, both manually and at boot.
systemctl unmask UNIT | Make available a masked service.
systemctl enable UNIT | Configure a service to start at boot time. Use the --now option to also start the service.
systemctl disable UNIT | Disable a service from starting at boot time. Use the --now option to also stop the service.

<!--EndFragment-->

# `Chapter 10.  Configure and Secure SSH`

## Identifying Remote Users

The w command displays a list of users that are currently logged in to the system. It also displays the remote system location and commands that the user ran.
```
[developer1@host ~]$ ssh developer1@hosta
developer1@hosta's password: redhat
[developer1@hosta ~]$ w -f
 16:13:38 up 36 min,  1 user,  load average: 0.00, 0.00, 0.00
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
developer2   pts/0    172.25.250.10    16:13    7:30   0.01s  0.01s -bash
developer1   pts/1    172.25.250.10    16:24    3.00s  0.01s  0.00s w
[developer2@hosta ~]$
```

## SSH Host Keys

### `Strict Host Key Checking`

The StrictHostKeyChecking parameter is set in the user-specific ~/.ssh/config file, or in the system-wide /etc/ssh/ssh_config file, or by specifying the -o StrictHostKeyChecking= option of the ssh command.

* If the StrictHostKeyChecking parameter is set to yes, then the ssh command always aborts the SSH connection if the public keys do not match.

* If the StrictHostKeyChecking parameter is set to no, then the ssh command enables the connection and adds the key of the target host to the ~/.ssh/known_hosts file.

If the target host SSH key changed since the last time that you connected to it, then the ssh command asks for confirmation to log in and accept the new key.

If you accept the new key, then a copy of the public key is saved in the ~/.ssh/known_hosts file to automatically confirm the server's identity on subsequent connections.

```
[developer1@host ~]$ ssh hostb
The authenticity of host 'hostb (172.25.250.12)' can't be established.
ECDSA key fingerprint is SHA256:qaS0PToLrqlCO2XGklA0iY7CaP7aPKimerDoaUkv720.
Are you sure you want to continue connecting (yes/no)? no
[developer1@host ~]$
```

Verify the fingerprint of the target server's SSH host key by using the ssh-keygen command. In this example, the ssh-keygen command is run on the hostb target server.

```
[developer1@hostb ~]$ ssh-keygen -lf /etc/ssh/ssh_host_ecdsa_key.pub
256 SHA256:qaS0PToLrqlCO2XGklA0iY7CaP7aPKimerDoaUkv720 root@server (ECDSA)
```
After you verify the key on the target host, you can accept the key and connect to the target host.
```
[developer1@host ~]$ ssh hostb
The authenticity of host 'hostb (172.25.250.12)' can't be established.
ECDSA key fingerprint is SHA256:qaS0PToLrqlCO2XGklA0iY7CaP7aPKimerDoaUkv720.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'hostb,172.25.250.12' (ECDSA) to the list of known hosts.
developer1@hostb's password: redhat
...output omitted...
[developer1@hostb ~]$
```

### `SSH Known Hosts Key Management`

Information about known remote systems and their keys are stored in either of the following places:

* The system-wide /etc/ssh/ssh_known_hosts file.

* The ~/.ssh/known_hosts file in each user's home directory.

The /etc/ssh/ssh_known_hosts file is a system-wide file that stores the public keys for hosts that the system knows. You must create and manage this file, either manually or through some automated method such as by using Ansible or a script that uses the ssh-keyscan utility.


If you connect to a remote system and the public key of that system is not in the /etc/ssh/ssh_known_hosts file, then the SSH client searches for the key in the ~/.ssh/known_hosts file.

* Each known host key entry consists of one line that contains three fields:

* The first field is the list of hostnames and IP addresses that share the public key.

* The second field is the encryption algorithm that is used for the key.

* The last field is the key itself.

```
[developer1@host ~]$ cat ~/.ssh/known_hosts
server1 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOmiLKMExRnsS1g7OTxMsOmgHuUSGQBUxHhuUGcv19uT
server1 ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQC8WDOooY+rh6NPa9yhLsNQXBqcQknTL/WSd3zPvHLLd7KaC4IiEUxnwbfLBit8tRcirbQFxO20Am
...output omitted...
```

# Configure SSH Key-based Authentication

## SSH Key-based Authentication

You can configure your account for passwordless access to SSH servers that enabled key-based authentication, which is based on public key encryption (PKI).

## SSH Keys Generation

```
[user@host ~]$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/user/.ssh/id_rsa): Enter
Created directory '/home/user/.ssh'.
Enter passphrase (empty for no passphrase): Enter
Enter same passphrase again: Enter
Your identification has been saved in /home/user/.ssh/id_rsa.
Your public key has been saved in /home/user/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:vxutUNPio3QDCyvkYm1 user@host.lab.example.com
The key's randomart image is:
```

A passphrase-protected private key is created with the public key. The ssh-keygen command -f option specifies the files to save the keys in. In the preceding example, the ssh-keygen command saved the key pair in the /home/user/.ssh/key-with-pass and /home/user/.ssh/key-with-pass.pub files.

```
[user@host ~]$ ssh-keygen -f .ssh/key-with-pass
Generating public/private rsa key pair.
Enter passphrase (empty for no passphrase): your_passphrase
Enter same passphrase again: your_passphrase
Your identification has been saved in .ssh/key-with-pass.
Your public key has been saved in .ssh/key-with-pass.pub.
The key fingerprint is:
SHA256:w3GGB7EyHUry4aOcNPKmhNKS7dl1YsMVLvFZJ77VxAo user@host.lab.example.com
The key's randomart image is:
```

## Warning

During new ssh-keygen command use, if you specify the name of an existing pair of key files, including the default id_rsa pair, you overwrite that existing key pair, which can be restored only if you have a backup for those files. Overwriting a key pair loses the original private key that is required to access accounts that you configured with the corresponding public key on remote servers.

If you cannot restore your local private key, then you lose access to remote servers until you distribute your new public key to replace the previous public key on each server. Always create backups of your keys, if they are overwritten or lost.


## Share the Public Key

```
[user@host ~]$ ssh-copy-id -i .ssh/key-with-pass.pub user@remotehost
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/user/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
user@remotehost's password: redhat
Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'user@remotehost'"
and check to make sure that only the key(s) you wanted were added.
```

Test the remote access, with the corresponding private key. If the configuration is correct, you access your account on the remote system without being asked for your account password. If you do not specify a private key file, then the ssh command uses the default ~/.ssh/id_rsa file if it exists.

```
[user@host ~]$ ssh -i .ssh/key-with-pass user@remotehost
Enter passphrase for key '.ssh/key-with-pass': your_passphrase
...output omitted...
[user@remotehost ~]$
```

## Non-interactive Authentication with the Key Manager

If you encrypt your private key with a passphrase, then you must enter the passphrase each time that you use the private key for authentication. However, you can configure the ssh-agent key manager to cache passphrases. Then, each time you use SSH, the ssh-agent key manager provides the passphrase for you. Using a key manager is convenient and can improve security by providing fewer opportunities for other people to observe your passphrase.

The ssh-agent key manager can be configured to start automatically when you log in. The GNOME graphical desktop environment can automatically start and configure the ssh-agent key manager. If you log in to a text environment, then you must start the ssh-agent program manually for each session. 

To start
```
[user@host ~]$ eval $(ssh-agent)
Agent pid 10155
```

You can manually load your private key passphrase to the key manager by using the ssh-add command.

The following example ssh-add commands add the private keys from the default ~/.ssh/id_rsa file and then from a ~/.ssh/key-with-pass file:

```
[user@host ~]$ ssh-add
Identity added: /home/user/.ssh/id_rsa (user@host.lab.example.com)
[user@host ~]$ ssh-add .ssh/key-with-pass
Enter passphrase for .ssh/key-with-pass: your_passphrase
Identity added: .ssh/key-with-pass (user@host.lab.example.com)
```

The following ssh command uses the ~/.ssh/key-with-pass private key to access your account on the remote server. The private key in this example was previously decrypted and added to the ssh-agent key manager; therefore the ssh command does not prompt you for the passphrase to decrypt the private key.
```
[user@host ~]$ ssh -i .ssh/key-with-pass user@remotehost
Last login: Mon Mar 14 06:58:43 2022 from host.example.com
[user@remotehost ~]$
```

## Basic SSH Connection Troubleshooting

The next example demonstrates the information that is provided when using the lowest verbosity option

```
[user@host ~]$ ssh -v user@remotehost
OpenSSH_8.7p1, OpenSSL 3.0.1 14 Dec 2021 [1]
debug1: Reading configuration data /etc/ssh/ssh_config [2]
debug1: Reading configuration data /etc/ssh/ssh_config.d/01-training.conf
debug1: /etc/ssh/ssh_config.d/01-training.conf line 1: Applying options for *
debug1: Reading configuration data /etc/ssh/ssh_config.d/50-redhat.conf
...output omitted...
debug1: Connecting to remotehost [192.168.1.10] port 22. [3]
debug1: Connection established.
...output omitted...
debug1: Authenticating to remotehost:22 as 'user' [4]
...output omitted...
debug1: Authentications that can continue: publickey,gssapi-keyex,gssapi-with-mic,password [5]
...output omitted...
debug1: Next authentication method: publickey [6]
debug1: Offering public key: /home/user/.ssh/id_rsa RSA SHA256:hDVJjD7xrUjXGZVRJQixxFV6NF/ssMjS6AuQ1+VqUc4 [7]
debug1: Server accepts key: /home/user/.ssh/id_rsa RSA SHA256:hDVJjD7xrUjXGZVRJQixxFV6NF/ssMjS6AuQ1+VqUc4 [8]
Authenticated to remotehost ([192.168.1.10]:22) using "publickey".
...output omitted...
[user@remotehost ~]$
```

<!--StartFragment-->
  | OpenSSH and OpenSSL versions.
-- | --
  | OpenSSH configuration files.
  | Connection to the remote host.
  | Trying to authenticate the user on the remote host.
  | Authentication methods that the remote host allows.
  | Trying to authenticate the user by using the SSH key.
  | Using the /home/user/.ssh/id_rsa key file to authenticate.
  | The remote hosts accepts the SSH key.

<!--EndFragment-->

## SSH Client Configuration

You can create the ~/.ssh/config file to preconfigure SSH connections. Within the configuration file, you can specify connection parameters such as users, keys, and ports for specific hosts. This file eliminates the need to manually specify command parameters each time that you connect to a host. Consider the following ~/.ssh/config file, which preconfigures two host connections with different users and keys:
```
[user@host ~]$ cat ~/.ssh/config
host servera
     HostName                      servera.example.com
     User                          usera
     IdentityFile                  ~/.ssh/id_rsa_servera

host serverb
     HostName                      serverb.example.com
     User                          userb
     IdentityFile                  ~/.ssh/id_rsa_serverb
```

# Customize OpenSSH Service Configuration

## Configure the OpenSSH Server

The sshd daemon provides the OpenSSH service. You can configure the service by editing the /﻿etc/ssh/sshd_config file.

## Prohibit the Superuser from Logging In

It is a good practice to prohibit direct login to the root user account from remote systems. Some risks of allowing direct login as the root user include the following cases:

* The root username exists on every Linux system by default, so a potential attacker needs only to guess the password, instead of a valid username and password combination. This scenario reduces complexity for an attacker.

* The root user has unrestricted privileges, so its compromise can lead to maximum damage to the system.

* From an auditing perspective, it can be hard to track which authorized user logged in as the root user and made changes. If users must log in as a regular user and switch to the root account, then you can view a log event for accountability.

The OpenSSH server uses the PermitRootLogin configuration setting in the /etc/ssh/sshd_config file to allow or prohibit users to log in to the system as the root user. 

If the PermitRootLogin parameter is set to the yes value, then anyone can log in as the root user remotely. To prevent this situation, set the value to no. Alternatively, to prevent password-based authentication but to allow private key-based authentication for root, set the PermitRootLogin parameter to without-password.

The SSH server (sshd) must be reloaded to apply any changes.
```
[root@host ~]# systemctl reload sshd
```

## Prohibit Password-based Authentication for SSH

The OpenSSH server uses the PasswordAuthentication parameter in the /etc/ssh/sshd_config file to control whether users can use password-based authentication to log in to the system.

```
PasswordAuthentication yes
```

With the default value of yes for the PasswordAuthentication parameter in the /etc/ssh/sshd_config file, the SSH server allows users to use password-based authentication when logging in. The value of no for PasswordAuthentication prevents users from using password-based authentication.

Whenever you change the /etc/ssh/sshd_config file, you must reload the sshd service to apply the changes.


## Important

If you turn off password-based authentication for ssh, then you must ensure that the user's ~/.ssh/authorized_keys file on the remote server is populated with their public key, so that they can log in.












