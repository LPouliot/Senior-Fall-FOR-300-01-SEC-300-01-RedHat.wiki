# `Chapter 13.  Access Linux File Systems`

Access, inspect, and use existing file systems on storage that is attached to a Linux server.

# Identify File Systems and Devices

Identify a directory in the file-system hierarchy and the device where it is stored.

## Storage Management Concepts

Red Hat Enterprise Linux (RHEL) uses the Extents File System (XFS) as the default local file system. RHEL supports the Extended File System (ext4) file system for managing local files. Starting with RHEL 9, the Extensible File Allocation Table (exFAT) file system is supported for removable media use. In an enterprise server cluster, shared disks use the Global File System 2 (GFS2) file system to manage concurrent multi-node access.

## File Systems and Mount Points

Access the contents of a file system by mounting it on an empty directory. This directory is called a mount point. When the directory is mounted, use the ls command to list its contents. Many file systems are automatically mounted when the system boots.

A mount point differs slightly from a Microsoft Windows drive letter, where each file system is a separate entity. Mount points enable multiple file system devices to be available in a single tree structure. This mount point is similar to NTFS mounted folders in Microsoft Windows.

## File Systems, Storage, and Block Devices

A block device is a file that provides low-level access to storage devices. A block device representing a hard disk drive or solid-state device (SSD) is usually partitioned into several smaller block devices, and a partition must be formatted with a file system before its file system can be mounted.

The /dev directory stores block device files, which RHEL creates automatically for all devices. In RHEL systems, the first detected Serial ATA (SATA), Serial Attached SCSI (SAS), SCSI, or USB hard drive is called the /dev/sda device; the second is the /dev/sdb device; and so on. These names represent the entire hard drive.

## Block Device Naming

<!--StartFragment-->
Type of device | Device naming pattern
-- | --
SATA/SAS/USB-attached storage (SCSI driver) | /dev/sda, /dev/sdb, /dev/sdc, …​
virtio-blk paravirtualized storage (VMs) | /dev/vda, /dev/vdb, /dev/vdc,…​
virtio-scsi paravirtualized storage (VMs) | /dev/sda, /dev/sdb, /dev/sdc, …​
NVMe-attached storage (SSDs) | /dev/nvme0, /dev/nvme1, …​
SD/MMC/eMMC storage (SD cards) | /dev/mmcblk0, /dev/mmcblk1, …​

<!--EndFragment-->

## Disk Partitions

Usually, a storage device is divided into multiple partitions.

With partitions, you can compartmentalize a disk: the various partitions might be formatted with different file systems or be used for other purposes. For example, one partition might contain user home directories, whereas another partition might contain system data and logs. Even when the home directory partition is loaded with data, the system partition might still have available space.

Partitions are block devices in their own right. For example, on the first SATA-attached storage, the first partition is the /dev/sda1 disk. The second partition of the same storage is the /dev/sda2 disk. The third partition on the third SATA-attached storage device is the /dev/sdc3 disk, and so on. Paravirtualized storage devices have a similar naming system. For example, the first partition on the first storage device is the /dev/vda1 disk. The second partition of the second storage device is the /dev/vdb2 disk, and so on.

An NVMe-attached SSD device names its partitions differently from a SATA-attached device. For NVMe storage devices, the nvmeX part of the name refers to the device; the nY part refers to the namespace; and the pZ part refers to the partition. For example, the first partition for the first namespace on the first disk is the /dev/nvme0n1p1 partition. The third partition for the first namespace on the second disk is the /dev/nvme1n1p3 partition, and so on.

SD or MMC cards can sometimes have a similar naming system to the SATA devices (/dev/sdN). In some cases, SD or MMC cards might have names such as /dev/mmcblk0p1, where the mmcblkX part of the name refers to the storage device, and the pY part of the name refers to the partition number on that device.

An extended listing of the /dev/sda1 device file on the host machine reveals the b file type, which stands for a block device:
```
[user@host ~]$ ls -l /dev/sda1
brw-rw----. 1 root disk 8, 1 Feb 22 08:00 /dev/sda1
```

## Logical Volumes

Another way of organizing disks and partitions is with Logical Volume Management (LVM). With LVM, it is possible to aggregate block devices into a volume group. Disk space in the volume group is separated into logical volumes, which are the functional equivalent of a partition on a physical disk.

The LVM system assigns names to volume groups and logical volumes on their creation. LVM creates a directory in the /dev directory that matches the group name, and creates a symbolic link within that new directory with the same name as the logical volume. That logical volume file is then available to be mounted. For example, when a myvg volume group and the mylv logical volume are present, the full path to the logical volume is the /dev/myvg/mylv file.

## Examine File Systems

Use the df command to display an overview of local and remote file-system devices, which includes the total disk space, used disk space, free disk space, and the percentage of the entire disk space.

```
[user@host ~]$ df
Filesystem     1K-blocks    Used Available Use% Mounted on
devtmpfs          912584       0    912584   0% /dev
tmpfs             936516       0    936516   0% /dev/shm
tmpfs             936516   16812    919704   2% /run
tmpfs             936516       0    936516   0% /sys/fs/cgroup
/dev/vda3        8377344 1411332   6966012  17% /
/dev/vda1        1038336  169896    868440  17% /boot
tmpfs             187300       0    187300   0% /run/user/1000
```

The partitioning shows that two physical file systems are mounted on the / and /boot directories that commonly exist on virtual machines. The tmpfs and devtmpfs devices are file systems in system memory. All files that are written to the tmpfs or devtmpfs file system disappear after a system reboot.

The df command -h or -H options are human-readable options to improve the readability of the output sizes. The -h option reports in KiB (210), MiB (220), or GiB (230), whereas the -H option reports in SI units: KB (103), MB (106), or GB (109). Hard drive manufacturers usually use SI units when advertising their products.

View the file systems on the host machine with all units converted to human-readable format:

```
[user@host ~]$ df -h
Filesystem      Size  Used Avail Use% Mounted on
devtmpfs        892M     0  892M   0% /dev
tmpfs           915M     0  915M   0% /dev/shm
tmpfs           915M   17M  899M   2% /run
tmpfs           915M     0  915M   0% /sys/fs/cgroup
/dev/vda3       8.0G  1.4G  6.7G  17% /
/dev/vda1      1014M  166M  849M  17% /boot
tmpfs           183M     0  183M   0% /run/user/1000
```

Use the du command for a detailed breakdown of disk usage within a specific directory tree. By default, the command recursively displays the size of all files and subdirectories in the current working directory, using 1024-byte units. To make the output easier to read, you can add the -h or -H options to display the sizes in a human-readable format, which is similar to the df command.

```
[root@host ~]# du -h /usr/share
...output omitted...
176K  /usr/share/smartmontools
184K  /usr/share/nano
8.0K  /usr/share/cmake/bash-completion
8.0K  /usr/share/cmake
369M  /usr/share
```

To show only a summary of the total disk usage for a file or directory, add the -s option to the du command. You can also provide multiple directories as arguments to the command.

```
[root@host ~]# du -sh /etc /boot /var
23M     /etc
170M    /boot
133M    /var
```

# Mount and Unmount File Systems

Access the contents of file systems by adding and removing file systems in the file-system hierarchy.

## Mount File Systems Manually

To access the file system on a removable storage device, you must mount the storage device. With the mount command, the root user can mount a file system manually. The first argument of the mount command specifies the file system to mount. The second argument specifies the directory as the mount point in the file-system hierarchy.

You can mount the file system in one of the following ways with the mount command:

* With the device file name in the /dev directory.

* With the UUID, a universally unique identifier of the device.

Then, identify the device to mount, ensure that the mount point exists, and mount the device on the mount point.

## Note

If you mount a file system with the mount command, and then reboot your system, the file system is not automatically remounted. 

## Identify a Block Device

A hot-pluggable storage device, whether a hard disk drive (HDD) or a solid-state device (SSD) in a server, or alternatively a USB storage device, might be plugged each time into a different port on a system. Use the lsblk command to list the details of a specified block device or of all the available devices.

```
[root@host ~]# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda    252:0    0   10G  0 disk
├─vda1 252:1    0    1M  0 part
├─vda2 252:2    0  200M  0 part /boot/efi
├─vda3 252:3    0  500M  0 part /boot
└─vda4 252:4    0  9.3G  0 part /
vdb    252:16   0    5G  0 disk
vdc    252:32   0    5G  0 disk
vdd    252:48   0    5G  0 disk
```

The partition size helps to identify the device when the partition name is unknown. For example, considering the previous output, if the size of the identified partition is 9.3 GB, then mount the /﻿dev/vda4 partition.

## Mount File System with the Partition Name

The following example mounts the /dev/vda4 partition on the /mnt/data mount point.
```
[root@host ~]# mount /dev/vda4 /mnt/data
```

The mount point directory must exist before mounting the file system. The /mnt directory exists for use as a temporary mount point.

Device detection order and storage device naming can change when devices are added or removed on a system. It is recommended to use an unchanging device identifier to mount file systems consistently.

## Important

If a directory to use as a mount point is not empty, then the existing files are hidden and not accessible when a file system is mounted there. The original files are accessible again after the mounted file system is unmounted.

## Mount File System with Partition UUID

One stable identifier that is associated with a file system is its universally unique identifier (UUID). This UUID is stored in the file system superblock and remains the same until the file system is re-created.

The lsblk -fp command lists the full path of the device, the UUIDs and mount points, and the partition's file-system type. The mount point is blank when the file system is not mounted.

```
[root@host ~]# lsblk -fp
NAME        FSTYPE FSVER LABEL UUID                   FSAVAIL FSUSE% MOUNTPOINTS
/dev/vda
├─/dev/vda1
├─/dev/vda2 vfat   FAT16       7B77-95E7              192.3M     4% /boot/efi
├─/dev/vda3 xfs          boot  2d67e6d0-...-1f091bf1  334.9M    32% /boot
└─/dev/vda4 xfs          root  efd314d0-...-ae98f652    7.7G    18% /
/dev/vdb
/dev/vdc
/dev/vdd
```

Mount the file system by the file-system UUID.
```
[root@host ~]# mount UUID="efd314d0-b56e-45db-bbb3-3f32ae98f652" /mnt/data
```

## Automatically Mount Removable Storage Devices

With the graphical desktop environment, the system automatically mounts removable storage media when the media presence is detected.

The removable storage device mounts at the /run/media/USERNAME/LABEL location. USERNAME is the name of the user that is logged in to the graphical environment. LABEL is an identifier, which is typically the label on the storage media.

To safely detach a removable device, manually unmount all file systems on the device first.

## Unmount File Systems

System shutdown and reboot procedures unmount all file systems automatically. All file-system data is flushed to the storage device, to ensure file-system data integrity.

The umount command uses the mount point as an argument to unmount a file system.
```
[root@host ~]# umount /mnt/data
```

Unmounting is not possible when the mounted file system is in use. For the umount command to succeed, all processes must stop accessing data under the mount point.

In the following example, the umount command fails because the shell uses the /mnt/data directory as its current working directory, and thus generates an error message.
```
[root@host ~]# cd /mnt/data
[root@host data]# umount /mnt/data
umount: /mnt/data: target is busy.
```

The lsof command lists all open files and the processes that are accessing the file system. The list helps to identify which processes are preventing the file system from successfully unmounting.
```
[root@host data]# lsof /mnt/data
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
bash    1593 root  cwd    DIR 253,17        6  128 /mnt/data
lsof    2532 root  cwd    DIR 253,17       19  128 /mnt/data
lsof    2533 root  cwd    DIR 253,17       19  128 /mnt/data
```

Identify and wait for the processes to complete, or send the SIGTERM or SIGKILL signal to terminate them. In this case, it is sufficient to change to a current working directory that is outside the mount point.
```
[root@host data]# cd
[root@host ~]# umount /mnt/data
```

## Warning

File-system data uses memory cache during normal operation. You must unmount a removable drive's file systems before unplugging the drive. The unmount procedure flushes data to disk before releasing the drive.

## Locate Files on the System

Search for files on mounted file systems with the find and locate commands.

## Search for Files

A system administrator needs tools to search for files that match specific criteria on the file system. This section discusses two commands to search for files in the file-system hierarchy:

* The locate command searches a pre-generated index for file names or file paths, and returns the results instantly.

* The find command searches for files in real time by parsing the file-system hierarchy.

## Locate Files by Name

The locate command searches for files based on the name or path to the file. The command is fast, because it looks up this information from the mlocate database. However, this database does not update in real time and requires frequent updates for accurate results. This feature also means that the locate command does not search for files that were created since the last database update.

The locate database updates automatically every day. However, the root user might issue the updatedb command to force an immediate update.
```
[root@host ~]# updatedb
```

The locate command restricts results for unprivileged users. To see the resulting file name, the user must have search permission on the directory where the file resides. For example, locate the files that the developer user can read, and that match the passwd keyword in the name or path:
```
[developer@host ~]$ locate passwd
/etc/passwd
/etc/passwd-
/etc/pam.d/passwd
...output omitted...
```

The following example shows the file name or path for a partial match with the search query:
```
[root@host ~]# locate image
/etc/selinux/targeted/contexts/virtual+_+image_context
/usr/bin/grub2-mkimage
/usr/lib/sysimage
...output omitted...
```

The locate command -i option performs a case-insensitive search. This option returns all possible combinations of matching uppercase and lowercase letters:
```
[developer@host ~]$ locate -i messages
...output omitted...
/usr/share/locale/zza/LC_MESSAGES
/usr/share/makedumpfile/eppic_scripts/ap_messages_3_10_to_4_8.c
/usr/share/vim/vim82/ftplugin/msmessages.vim
...output omitted...
```

The locate command -n option limits the number of returned search results. The following example limits the search results from the locate command to the first five matches:
```
[developer@host ~]$ locate -n 5 passwd
/etc/passwd
/etc/passwd-
/etc/pam.d/passwd
...output omitted...
```

## Search for Files in Real Time

The find command locates files by searching in real time in the file-system hierarchy. This command is slower but more accurate than the locate command. The find command also searches for files based on criteria other than the file name, such as the file's permissions, type of file, size, or modification time.

The find command looks at files in the file system with the user account that executed the search. The user that runs the find command must have read and execute permission on a directory to examine its contents.

The first argument to the find command is the directory to search. If the find command omits the directory argument, then it starts the search in the current directory and looks for matches in any subdirectory.

To search for files by file name, use the find command -name FILENAME option to return the path of files that match FILENAME exactly. For example, to search for the sshd_config files in the root / directory, run the following command:
```
[root@host ~]# find / -name sshd_config
/etc/ssh/sshd_config
```

Wildcards are available to search for a file name and to return all results for a partial match. With wildcards, it is essential to quote the file name, to prevent the terminal from misinterpreting the wildcard.

In the following example, starting in the / directory, search for files that end with the .txt extension:
```
[root@host ~]# find / -name '*.txt'
...output omitted...
/usr/share/libgpg-error/errorref.txt
/usr/share/licenses/audit-libs/lgpl-2.1.txt
/usr/share/licenses/pam/gpl-2.0.txt
...output omitted...
```

To search for files in the /etc/ directory that contain the pass string, run the following command:
```
[root@host ~]# find /etc -name '*pass*'
/etc/passwd-
/etc/passwd
/etc/security/opasswd
...output omitted...
```

To perform a case-insensitive search for a file name, use the find command -iname option, followed by the file name to search. To search files with case-insensitive text that matches the messages string in their names in the root / directory, run the following command:
```
[root@host ~]# find / -iname '*messages*'
/sys/power/pm_debug_messages
/usr/lib/locale/C.utf8/LC_MESSAGES
/usr/lib/locale/C.utf8/LC_MESSAGES/SYS_LC_MESSAGES
...output omitted...
```

## Search for Files Based on Ownership or Permission

The find command searches for files based on their ownership or permissions. The find command -user and -group options search by a user and group name, or by user ID and group ID.

To search for files in the /home/developer directory that the developer user owns:
```
[developer@host ~]$ find -user developer
.
./.bash_logout
./.bash_profile
...output omitted...
```

To search for files in the /home/developer directory that the developer group owns:
```
[developer@host ~]$ find -group developer
.
./.bash_logout
./.bash_profile
...output omitted...
```

To search for files in the /home/developer directory that the 1000 user ID owns:
```
[developer@host ~]$ find -uid 1000
.
./.bash_logout
./.bash_profile
...output omitted...
```

To search for files in the /home/developer directory that the 1000 group ID owns:
```
[developer@host ~]$ find -gid 1000
.
./.bash_logout
./.bash_profile
...output omitted...
```

The find command -user and -group options search for files where the file owner and group owner are different. The following example lists files that the root user owns and with the mail group:
```
[root@host ~]# find / -user root -group mail
/var/spool/mail
...output omitted...
```

The find command -perm option looks for files with a particular permission set. The octal values define the permissions with 4, 2, and 1 for read, write, and execute. Permissions are preceded with a / or - sign to control the search results.

Octal permission that is preceded by the / sign matches files where at least one permission is set for user, group, or other for that permission set. A file with the r--r--r-- permissions does not match the /222 permission but matches the rw-r--r-- permission. A - sign before the permission means that all three parts of the permissions must match. For the previous example, files with the rw-rw-rw- permissions match. You can also use the find command -perm option with the symbolic method for permissions.

```
[root@host ~]# find /home -perm 764
...output omitted...
[root@host ~]# find /home -perm u=rwx,g=rw,o=r
...output omitted...
```

The find command -ls option is convenient when searching files by permissions, because it provides information for the files that includes their permissions.
```
[root@host ~]# find /home -perm 764 -ls
 26207447   0 -rwxrw-r--   1 user  user   0 May 10 04:29 /home/user/file1
```

To search for files for which the user has at least write and execute permissions, and the group has at least write permission, and others have at least read permission, run the following command:
```
[root@host ~]# find /home -perm -324
...output omitted...
[root@host ~]# find /home -perm -u=wx,g=w,o=r
...output omitted...
```

To search for files for which the user has read permissions, or the group has at least read permissions, or others have at least write permission, run the following command:
```
[root@host ~]# find /home -perm /442
...output omitted...
[root@host ~]# find /home -perm /u=r,g=r,o=w
...output omitted...
```

When used with / or - signs, the 0 value works as a wildcard, because it means any permission.

To search for any file in the /home/developer directory for which others have at least read access on the host machine, run the following command:
```
[developer@host ~]$ find -perm -004
...output omitted...
[developer@host ~]$ find -perm -o=r
...output omitted...
```

To search for all files in the /home/developer directory where others have write permission, run the following command:
```
[developer@host ~]$ find -perm -002
...output omitted...
[developer@host ~]$ find -perm -o=w
...output omitted...
```

## Find Files Based on Size

The find command -size option is followed by a numeric value, and the unit looks up files that match a specified size. Use the following list for the units with the find command -size option:

* For kilobytes, use the k unit with k always in lowercase.

* For megabytes, use the M unit with M always in uppercase.

* For gigabytes, use the G unit with G always in uppercase.

You can use the plus + and minus - characters to include files that are larger and smaller than the given size, respectively. The following example shows a search for files with an exact size of 10 megabytes:
```
[developer@host ~]$ find -size 10M
...output omitted...
```

To search for files with a size of more than 10 gigabytes:
```
[developer@host ~]$ find -size +10G
...output omitted...
```

To search for files with a size of less than 10 kilobytes:
```
[developer@host ~]$ find -size -10k
...output omitted...
```

## Important

The find command -size option rounds everything to single units. For example, the find -size 1M command shows files that are smaller than 1 MB, because it rounds up all files to 1 MB.


## Search for Files Based on Modification Time

The find command -mmin option, followed by the time in minutes, searches for all files with content that changed n minutes ago. The file's time stamp is rounded down and supports fractional values with the +n and -n range.

To search for all files with content that changed 120 minutes ago:

> [root@host ~]# find / -mmin 120
>
> ...output omitted...


The + modifier in front of the minutes finds all files in the / directory that changed more than n minutes ago. To search for all files with content that changed more than 200 minutes ago:

> [root@host ~]# find / -mmin +200
>
> ...output omitted...


The - modifier searches for all files in the / directory that changed less than n minutes ago. The following example lists files that changed less than 150 minutes ago:

> [root@host ~]# find / -mmin -150
>
> ...output omitted...


## Search for Files Based on File Type

The find command -type option limits the search scope to a given file type. Use the following flags to limit the search scope:

* For regular files, use the f flag.

* For directories, use the d flag.

* For soft links, use the l flag.

* For block devices, use the b flag.

Search for all directories in the /etc directory:

```
[root@host ~]# find /etc -type d
/etc
/etc/tmpfiles.d
/etc/systemd
/etc/systemd/system
/etc/systemd/system/getty.target.wants
...output omitted...
```

Search for all soft links in the / directory:

```
[root@host ~]# find / -type l
...output omitted...
```

Search for all block devices in the /dev directory:

```
[root@host ~]# find /dev -type b
/dev/vda1
/dev/vda
```

The find command -links option followed by a number looks for all files with a specific hard link count. The number preceded by a + modifier looks for files with a higher count than the given hard link count. If the number precedes a - modifier, then the search is limited to files with a lower hard link count than the given number.

Search for all regular files with more than one hard link:

```
[root@host ~]# find / -type f -links +1
...output omitted...
```

# `Chapter 14.  Analyze Servers and Get Support`

Investigate and resolve issues in the web-based management interface, getting support from Red Hat to help solve problems.

# Analyze and Manage Remote Servers

Activate the web console management interface to remotely manage and monitor the performance of a Red Hat Enterprise Linux server.

## Describe the Web Console

The web console is a web-based management interface for Red Hat Enterprise Linux. The interface is designed for managing and monitoring your servers, and is based on the open-source Cockpit service.

You can use the web console to monitor system logs and to view graphs of system performance. Additionally, you can use your web browser to change settings by using graphical tools in the web console interface, including a fully functional interactive terminal session.


## Enable the Web Console

the web console is installed by default in all installation variants except in a minimal installation. You can use the following command to install the web console:

```
[root@host ~]# dnf install cockpit
```

Then, enable and start the cockpit.socket service, which runs a web server. This step is necessary if you need to connect to the system through the web interface.

```
[root@host ~]# systemctl enable --now cockpit.socket
Created symlink /etc/systemd/system/sockets.target.wants/cockpit.socket -> /usr/lib/systemd/system/cockpit.socket.
```

If you are using a custom firewall profile, then you must add the cockpit service to firewalld to open port 9090 in the firewall:

```
[root@host ~]# firewall-cmd --add-service=cockpit --permanent
success
[root@host ~]# firewall-cmd --reload
success
```

## Log in to the Web Console

The web console provides its own web server. Launch your web browser to log in to the web console.

Open https://servername:9090 in your web browser, where servername is the hostname or IP address of your server. The web console protects the connection by a Transport Layer Security (TLS) session. By default, the cockpit service installs the web console with a self-signed TLS certificate. When you connect to the web console for the first time, the web browser probably displays a security warning. The cockpit-ws(8) man page provides instructions on how to replace the TLS certificate with a correctly signed one.

To log in to the web console, enter your username and password at the login screen. You can log in with the username and password of any local account on the system, including the root user.

<img width="1320" height="670" alt="image" src="https://github.com/user-attachments/assets/9f8559c6-a65d-4fbc-80ad-0286aa099f65" />


Click Log In.

After you log in, the web console displays the username on the left side of the title bar. The default access to the web console is with limited rights, as you can see in the following Limited access button and in the "Web console is running in limited access mode" message.

<img width="1320" height="67" alt="image" src="https://github.com/user-attachments/assets/1fad043b-f937-470a-901d-ef9f2839c145" />

If your account is configured with the appropriate privileges, then you can escalate privileges by switching to administrative access, by clicking the Limited access or Turn on administrative access buttons. During the escalation privileges process, you need to enter your password. When you have escalated privileges, the Limited access button changes to Administrative access.

You can switch back to limited access mode by clicking the Administrative access button and then clicking the Limit access button in the pop-up window that it shows.

<img width="1320" height="67" alt="image" src="https://github.com/user-attachments/assets/3a319b52-7676-4d03-8f3b-96c432a8a5a0" />

## Troubleshoot with the Web Console

The web console is a powerful troubleshooting tool. You can monitor system statistics in real time, inspect system logs, and switch to a terminal session within the web console to gather additional information from the command-line interface.

## Monitor System Statistics in Real Time

Click the Overview button on the navigation bar to view information about the system, such as its type of hardware, operating system, hostname, and more. If you log in as a non-privileged user, then you can see all the information but not modify any value. The following image displays the Overview page.

<img width="1320" height="796" alt="image" src="https://github.com/user-attachments/assets/ab941015-e980-49d2-abef-85c6eb4d1100" />

Click View details and history on the Overview page to view details of current system performance for CPU activity, memory use, disk I/O, and network usage.

<img width="1320" height="504" alt="image" src="https://github.com/user-attachments/assets/9d258833-797b-4b9d-aca6-d4009079ae9e" />

## Inspect and Filter Syslog Events

The Logs section in the navigation bar provides access to analysis tools for the system logs. You can use the scroll menus on the page to filter log messages by a logging date range, or priority, or both. The web console uses the current date as the default; you can click the date menu and specify any range of dates. Similarly, the Priority menu provides options that range from Debug and above (at the lowest level) to more specific severity conditions such as Alert and above or Error and above.

<img width="1306" height="534" alt="image" src="https://github.com/user-attachments/assets/2d47ff13-c950-4cd4-bcef-12dc458c0309" />

Click a row to view details of the log report. In the following example, note the first row that reports on a sudo log message.

<img width="1320" height="361" alt="image" src="https://github.com/user-attachments/assets/34ecff72-7905-4f66-877a-cd84fc15e66a" />

The following example shows the details that the web console displays when you click the sudo row. Details of the report include the selected log entry (sudo), the date, time, priority, and syslog facility of the log entry, and the hostname of the system that reported the log message.

<img width="1305" height="570" alt="image" src="https://github.com/user-attachments/assets/e885706c-dcad-45a9-bc80-6a2f7788cf03" />


## Run Commands from a Terminal Session

The Terminal button in the navigation bar provides access to a fully functional terminal session within the web console interface. In this web console terminal, you can run arbitrary commands to manage and work with the system, and for tasks that the other web console tools do not support.

## Create Diagnostic Reports

A diagnostic report is a collection of configuration details, system information, and diagnostic information from a Red Hat Enterprise Linux system. Data that is collected in the report includes system logs and debug information that you can use to troubleshoot issues.

To generate a diagnostic report, log in to the web console as a privileged user. Click the Diagnostic Reports button on the navigation bar to open the page that creates these reports. Click the Create report button to generate a new diagnostic report.

<img width="1320" height="607" alt="image" src="https://github.com/user-attachments/assets/47d4030b-9f8c-4b36-bc54-29fa0f886261" />

After some minutes, the interface displays Done! when the report is complete. Click the Download report button to save the report to your local system.

<img width="840" height="287" alt="image" src="https://github.com/user-attachments/assets/8e8ee113-891d-4b38-b60e-5e3b716172d4" />

## Manage System Services with the Web Console

As a privileged web console user, you can stop, start, enable, and restart system services. Additionally, you can configure network interfaces, configure firewall services, administer user accounts, and more.

## Configure Network Interfaces and the Firewall

To manage firewall rules and network interfaces, click the Networking button on the navigation bar. The following example shows how to gather information about network interfaces and how to manage them.

<img width="1300" height="765" alt="image" src="https://github.com/user-attachments/assets/91ab3676-10df-4fd2-bcf2-747d2e7a076f" />

Click the appropriate interface name in the Interfaces section to access the management page. In this example, the eth0 interface is selected. The top part of the management page displays network traffic activity for the selected device. Scroll down to view configuration settings and management options.

<img width="1320" height="719" alt="image" src="https://github.com/user-attachments/assets/c985c842-5e3c-48a7-a698-fc624943a5d9" />

To modify or add configuration options in an interface, click the highlighted links for the wanted configuration. In this example, the IPv4 link shows a single IP address and netmask, 172.25.250.9/24 for the eth0 network interface. To add an IP address to the eth0 network interface, click the edit link.

Click the + symbol on the right side of the Manual list selection to add an IP address. Enter an IP address and network mask in the appropriate fields. Click Apply to activate the new settings.

<img width="840" height="713" alt="image" src="https://github.com/user-attachments/assets/d69be2a5-2983-4c65-a676-fdda3ec76074" />

The display automatically switches back to the interface's management page where you can confirm the new IP address.

<img width="1320" height="718" alt="image" src="https://github.com/user-attachments/assets/e7d1f815-506c-4013-95b0-930fc459fcf1" />

## Administer User Accounts

As a privileged user, you can create user accounts in the web console. Click Accounts on the navigation bar to view existing accounts. Click Create new account to open the account management page.

<img width="1320" height="460" alt="image" src="https://github.com/user-attachments/assets/da3ffcbb-8fad-4eeb-a705-cf78c6760ce2" />

# Create a Diagnostics Report

Describe and use Red Hat Customer Portal key resources to find information from Red Hat documentation and the Knowledgebase.

## Resources on the Red Hat Customer Portal

The Red Hat Customer Portal at https://access.redhat.com/ gives customers access to documentation, downloads, tools, and technical expertise. The Knowledgebase enables customers to search for solutions, FAQs, and articles. The following list shows some functions of the Red Hat Customer Portal:

Access official product documentation, solutions, and FAQs.

* Submit and manage support cases.

* Manage software subscriptions and entitlements.

* Obtain software downloads, updates, and evaluations.

* Access a catalog of security advisories for Red Hat products.

* Access an integrated search engine for Red Hat resources.

* Access white papers, information sheets, and multimedia presentations.

* Participate in community discussions.

Parts of the site are publicly accessible, whereas other areas require an active subscription. Visit https://access.redhat.com/help/ for help with accessing the Red Hat Customer Portal.

## Contact Red Hat Customer Support

The Red Hat Customer Portal provides access to technical support for customers with an active subscription. You can contact support by opening a support case or a chat session, or by phone. For detailed information, visit the https://access.redhat.com/support/policy/support_process address.


## Prepare a Support Case

Before contacting Red Hat support, it is important to gather relevant information for the report.

Define the problem. State the problem and its symptoms specifically. Provide detailed steps to reproduce the problem.

Gather background information. Which product and version are affected? Be ready to provide relevant diagnostic information. This information might include the output of the sos report command. For kernel problems, the information might consist of the system's kdump crash dump or a digital photo of the kernel backtrace that is displayed on the monitor of a crashed system.

Determine the severity level. Red Hat uses four severity levels to classify issues. Urgent and High severity problem reports must be followed by a phone call to the relevant local support center (see https://access.redhat.com/support/contact/technicalSupport).

<!--StartFragment-->
Severity | Description
-- | --
Urgent (Severity 1) | A problem that severely impacts your use of the software in a production environment. This severity includes loss of production data or malfunctioning production systems. The situation halts your business operations, and no procedural workaround exists.
High (Severity 2) | A problem where the software is functioning but its use in a production environment is severely reduced. The situation is causing a high impact on your business operations, and no procedural workaround exists.
Medium (Severity 3) | A problem that involves partial, non-critical loss of use of the software in a production environment or development environment. The problem involves a medium to low impact on your business for production environments. The business continues to function by using a procedural workaround. For development environments, the situation is causing problems with migrating your project into production.
Low (Severity 4) | A general usage question, reporting of a documentation error, or recommendation for a future product enhancement or modification. The problem involves low to no impact on your business or the performance or functioning of your system. The problem involves medium to low impact on your business for development environments, but your business continues to function by using a procedural workaround.

<!--EndFragment-->

## The sos Report Utility

The sos report is generally the starting point for Red Hat technical support to investigate the reported problem. This utility provides a standardized way to collect diagnostic information that Red Hat technical support needs for investigating the reported issues. The sos report command collects various debugging information from one or more systems, and provides an option to remove sensitive data. This report is attached to the Red Hat support case. The sos collect command runs and collects individual sos reports from a specified set of nodes. The sos clean command obfuscates potentially sensitive information such as usernames, hostnames, IP or MAC addresses, or other user-specified data.

The following list contains information that can be collected in a report:

* The running kernel version

* Loaded kernel modules

* System and service configuration files

* Diagnostic command output

* A list of installed packages

You can generate a diagnostics report to submit to Red Hat technical support by using either the web console or the command line.

## Generate an sos Report from the Command Line

Red Hat Enterprise Linux installs the sos report utility with the sos package:
```
[root@host ~]# dnf install sos
...output omitted...
Complete!
```

Generating the sos report requires root privileges. Run the sos report command to generate the report.
```
[root@host ~]# sos report
...output omitted...
Press ENTER to continue, or CTRL-C to quit.

Optionally, please enter the case id that you are generating this report for []:
...output omitted...
Your sosreport has been generated and saved in:
  /var/tmp/sosreport-host-2022-03-29-wixbhpz.tar.xz
..output omitted...
Please send this file to your support representative.
```

When you provide any support case ID in the previous command, the report attaches directly to the previously created support case. You can also use the sos report command --upload option to send the report to technical support.

Verify that the sos report command created the archive file at the previous location.
```
[root@host ~]# ls -l /var/tmp/
total 9388
-rw-------. 1 root root 9605952 Mar 29 02:09 sosreport-host-2022-03-29-wixbhpz.tar.xz
-rw-r--r--. 1 root root      65 Mar 29 02:09 sosreport-host-2022-03-29-wixbhpz.tar.xz.sha256
...output omitted...
```

The sos clean command obfuscates personal information from the report.
```
[root@host ~]# sos clean /var/tmp/sosreport-host-2022-03-29-wixbhpz.tar.xz
...output omitted...
Press ENTER to continue, or CTRL-C to quit.
...output omitted...
The obfuscated archive is available at
  /var/tmp/sosreport-host0-2022-03-29-wixbhpz-obfuscated.tar.xz
...output omitted...
Please send the obfuscated archive to your support representative and keep the mapping file private
```

## Send an sos Report to Red Hat Technical Support

Select one of these methods to send an sos report to Red Hat Technical Support.

* Send an sos report by using the sos report command --upload option.

* Send an sos report to the Red Hat Customer Portal by attaching it with the support case.

# Detect and Resolve Issues with Red Hat Insights

Use Red Hat Insights to analyze servers for issues, remediate or resolve them, and confirm that the solution worked.

## Introduction to Red Hat Insights

Red Hat Insights is a predictive analytics tool to help you to identify and remediate threats to security, performance, availability, and stability on systems in your infrastructure that run Red Hat products. Red Hat delivers Red Hat Insights as a Software-as-a-Service (SaaS) product, so that you can deploy and scale it with no additional infrastructure requirements. In addition, you can take advantage of the latest recommendations and updates from Red Hat that apply to your deployed systems.

Red Hat regularly updates the knowledge base, based on common support risks, security vulnerabilities, known-bad configurations, and other issues that Red Hat identifies. Red Hat validates and verifies the actions to mitigate or remediate these issues. With this support, you can proactively identify, prioritize, and resolve issues before they become a larger problem.

For each detected issue, Red Hat Insights provides risk estimates and recommendations on how to mitigate or remediate the problem. These recommendations might suggest materials such as Ansible Playbooks, or provide step-by-step instructions to help you to resolve the issue.

Red Hat Insights tailors recommendations to each system that you register to the service. To start using Red Hat Insights, install the agent in each client system to collect metadata about the runtime configuration of the system. This data is a subset of what you might provide to Red Hat Support by using the sosreport command to resolve a support ticket.

You can limit or obfuscate the data that your client systems send. By limiting the data, you might block some analytic rules from operating, depending on what you limit.

After you register a server and it completes the initial system metadata synchronization, you should be able to see your server and any recommendations for it in the Insights console in the Red Hat Cloud Portal.

Red Hat Insights currently provides predictive analytics and recommendations for these Red Hat products:

* Red Hat Enterprise Linux 6.4 and later

* Red Hat Virtualization

* Red Hat Satellite 6 and later

* Red Hat OpenShift Container Platform

* Red Hat OpenStack Platform 7 and later

* Red Hat Ansible Automation Platform

## Red Hat Insights Architecture Description

When you register a system with Red Hat Insights, it immediately sends metadata about its current configuration to the Red Hat Insights platform. After registration, the system periodically updates the metadata that it provides to Red Hat Insights. The system sends the metadata with TLS encryption to protect it in transit.

The Red Hat Insights platform analyzes the received data, and displays the result on the https://console.redhat.com/insights site.

<img width="678" height="400" alt="image" src="https://github.com/user-attachments/assets/819c9636-2756-411d-a0df-4a6917618e86" />

## Register a RHEL System with Red Hat Insights

Use the rhc connect command to register your system to Red Hat and enable Red Hat Insights with a single command.
```
[root@host ~]# rhc connect -a host_key -o 117018
Connecting host.lab.example.com to Red Hat.
This might take a few seconds.

● Connected to Red Hat Subscription Management
● Connected to Red Hat Insights
● Activated the Red Hat connector daemon

Manage your Red Hat connector systems: https://red.ht/connector
```

## Install Red Hat Insights Clients

Insights is included with Red Hat Enterprise Linux 9 as part of the subscription. Earlier versions of Red Hat Enterprise Linux servers required installing the insights-client package on the system. The insights-client package replaced the redhat-access-insights package starting with Red Hat Enterprise Linux 7.5.

The Insights client periodically updates the metadata that is provided to Insights.

Use the insights-client --register command to register the system with the Insights service and to upload initial system metadata.
```
[root@host ~]# insights-client --register
This host has already been registered.
Automatic scheduling for Insights has been enabled.
Starting to collect Insights data for host.lab.example.com
...output omitted...

Writing RHSM facts to /etc/rhsm/facts/insights-client.facts ...
Uploading Insights data.
Successfully uploaded report from host.lab.example.com to account 60766.
View the Red Hat Insights console at https://console.redhat.com/insights/
View details about this system on console.redhat.com:
https://console.redhat.com/insights/inventory/a47b1970-750b-4ff2-b79e-825efea65
```

Use the insights-client command to refresh the client's metadata.
```
[root@host ~]# insights-client
Starting to collect Insights data for host.lab.example.com
...output omitted...
Writing RHSM facts to /etc/rhsm/facts/insights-client.facts ...
Uploading Insights data.
Successfully uploaded report from host.lab.example.com to account 60766.
View details about this system on console.redhat.com:
https://console.redhat.com/insights/inventory/a47b1970-750b-4ff2-b79e-825efea65e
```

On Red Hat Insights (https://console.redhat.com/insights), ensure that you are logged in and that the system is visible under the Inventory section of the web UI.

## Detect Configuration Issues with the Advisor Service

The Advisor service reports configuration issues that impact your systems. You can access the service from the Advisor → Recommendations menu.

<img width="1920" height="926" alt="image" src="https://github.com/user-attachments/assets/9e7fb34a-82b9-4265-b04a-a5a66aac2e3c" />

For each issue, Red Hat Insights provides information to help you to understand the problem, prioritize work to address it, determine what mitigation or remediation is available, and automate resolution with an Ansible Playbook. Red Hat Insights also provides links to Knowledgebase articles on the Customer Portal.

<img width="1920" height="926" alt="image" src="https://github.com/user-attachments/assets/e24f4ecd-9106-4cb0-a93e-0d0d5058f87e" />

The Advisor service evaluates in two categories the risk that an issue presents to your system:

Total risk
* Indicates the impact of the issue on your system.

Risk of change
* **Indicates the impact of the remediation action to your system. For example, you might need to restart the system.**


## Assess Security with the Vulnerability Service

The Vulnerability service reports common vulnerabilities and exposures (CVEs) that impact your systems. You access the service from the Vulnerability → CVEs menu.

<img width="1920" height="926" alt="image" src="https://github.com/user-attachments/assets/b8ce158b-8a54-4d56-a417-2d0a50fd8257" />

For each CVE, Insights provides additional information and lists the exposed systems. You can click the Remediate button to create an Ansible Playbook for remediation.

<img width="1920" height="926" alt="image" src="https://github.com/user-attachments/assets/d92ea715-3eaa-4bb4-b6b7-414834876587" />

## Analyze Compliance by Using the Compliance Service

The Compliance service analyzes your systems and reports their compliance level to an OpenSCAP policy. The OpenSCAP project implements tools to verify the compliance of a system against a set of rules. Red Hat Insights provides the rules to evaluate your systems against different policies, such as the Payment Card Industry Data Security Standard (PCI DSS).

## Update Packages with the Patch Service

The Patch service lists the Red Hat Product Advisories that apply to your systems. It can also generate an Ansible Playbook, which you can run to update the relevant RPM packages for the applicable advisories. To access the list of advisories for a specific system, use the Patch → Systems menu. Click the Apply all applicable advisories button to generate the Ansible Playbook for a system.

<img width="1920" height="926" alt="image" src="https://github.com/user-attachments/assets/7d68d3cf-7310-4a3e-ab87-eba2a63e4854" />

## Compare Systems with the Drift Service

With the Drift service, you can compare systems, or obtain a system history. You can use this service for troubleshooting, by comparing a system to a similar system, or to a previous system state. You can access the service from the Drift → Comparison menu.

The following figure shows that you can use Red Hat Insights to compare the same system at two different times:

<img width="1920" height="926" alt="image" src="https://github.com/user-attachments/assets/fc5d3947-728f-4a2f-8bf5-fbf3f4b837b2" />

## Trigger Alerts with the Policies Service

By using the Policies service, you can create rules to monitor your systems and send alerts when a system does not comply with your rules. Red Hat Insights evaluates the rules every time that a system synchronizes its metadata. You can access the Policies service from the Policies menu.

<img width="1920" height="926" alt="image" src="https://github.com/user-attachments/assets/8cab3785-5cde-4d71-ba94-6009521f2c33" />

## Inventory, Remediation Playbooks, and Subscriptions Monitoring

The Inventory page provides a list of the systems that you registered with Red Hat Insights. The Last seen column displays the time of the most recent metadata update for each system. By clicking a system name, you can review its details and directly access the Advisor, Vulnerability, Compliance, and Patch services for that system.

The Remediations page lists all the Ansible Playbooks that you created for remediation. You can download the playbooks from that page.

By using the Subscription page, you can monitor your Red Hat subscription usage.

# `Chapter 15.  Comprehensive Review`

Review tasks from Red Hat System Administration I.

Before beginning the comprehensive review for this course, you should be comfortable with the topics covered in each chapter. Do not hesitate to ask the instructor for extra guidance or clarification on these topics.

## [Chapter 1, Get Started with Red Hat Enterprise Linux](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch01/9053d987-f83b-48e8-9bfd-b2340471af49)

Define open source, Linux, Linux distributions, and Red Hat Enterprise Linux.

* Explain the purpose of open source, Linux, Linux distributions, and Red Hat Enterprise Linux.

## [Chapter 2, Access the Command Line](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch02/9053d987-f83b-48e8-9bfd-b2340471af49)

Log in to a Linux system and run simple commands from the shell.

* Log in to a Linux system and run simple commands from the shell.

* Log in to the Linux system with the GNOME desktop environment to run commands from a shell prompt in a terminal program.

* Save time when running commands from a shell prompt with Bash shortcuts.

## [Chapter 3, Manage Files from the Command Line](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch03/9053d987-f83b-48e8-9bfd-b2340471af49)

Copy, move, create, delete, and organize files from the Bash shell.

* Describe how Linux organizes files, and the purposes of various directories in the file-system hierarchy.

* Specify the absolute location and relative location of files to the current working directory, determine and change the working directory, and list the contents of directories.

* Create, copy, move, and remove files and directories.

* Create multiple file name references to the same file with hard links and symbolic (or "soft") links.

* Efficiently run commands that affect many files by using pattern matching features of the Bash shell.

## [Chapter 4, Get Help in Red Hat Enterprise Linux](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch04/9053d987-f83b-48e8-9bfd-b2340471af49)

Resolve problems by using local help systems.

* Find information in local Linux system manual pages.

## [Chapter 5, Create, View, and Edit Text Files](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch05/9053d987-f83b-48e8-9bfd-b2340471af49)

Create, view, and edit text files from command output or in a text editor.

* Save output or errors to a file with shell redirection, and process command output through multiple command-line programs with pipes.

* Create and edit text files from the command line with the vim editor.

* Set shell variables to run commands, and edit Bash startup scripts to set shell and environment variables to modify the behavior of the shell and programs that are run from the shell.

## [Chapter 6, Manage Local Users and Groups](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch06/9053d987-f83b-48e8-9bfd-b2340471af49)

Create, manage, and delete local users and groups, and administer local password policies.

* Describe the purpose of users and groups on a Linux system.

* Switch to the superuser account to manage a Linux system, and grant other users superuser access through the sudo command.

* Create, manage, and delete local user accounts.

* Create, modify, and delete local group accounts.

* Set a password management policy for users, and manually lock and unlock user accounts.

## [Chapter 7, Control Access to Files](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch07/9053d987-f83b-48e8-9bfd-b2340471af49)

Set Linux file-system permissions on files and interpret the security effects of different permission settings.

* List file-system permissions on files and directories, and interpret the effects of those permissions on access by users and groups.

* Change the permissions and ownership of files with command-line tools.

* Control the default permissions of user-created files, explain the effects of special permissions, and use special and default permissions to set the group owner of files that are created in a directory.

## [Chapter 8, Monitor and Manage Linux Processes](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch08/9053d987-f83b-48e8-9bfd-b2340471af49)

Evaluate and control processes that run on a Red Hat Enterprise Linux system.

* Determine status, resource use, and ownership of running programs on a system, to control them.

* Use Bash job control to manage multiple processes that were started from the same terminal session.

* Use commands to kill and communicate with processes, define the characteristics of a daemon process, and stop user sessions and processes.

* Define load average and determine resource-intensive server processes.

## [Chapter 9, Control Services and Daemons](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch09/9053d987-f83b-48e8-9bfd-b2340471af49)

Control and monitor network services and system daemons with the systemd service.

* List system daemons and network services that the systemd service and socket units started.

* Control system daemons and network services with the systemctl command.

## [Chapter 10, Configure and Secure SSH](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch10/9053d987-f83b-48e8-9bfd-b2340471af49)

Configure secure command-line service on remote systems with OpenSSH.

* Log in to a remote system and run commands with ssh.

* Configure a user account to use key-based authentication to log in to remote systems securely without a password.

* Disable direct logins as root and password-based authentication for the OpenSSH service.


## [Chapter 11, Manage Networking](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch11/9053d987-f83b-48e8-9bfd-b2340471af49)

Configure network interfaces and settings on Red Hat Enterprise Linux servers.

* Describe fundamental concepts of network addressing and routing for a server.

* Test and inspect the current network configuration with command-line utilities.

* Manage network settings and devices with the nmcli command.

* Modify network configuration by editing configuration files.

* Configure a server's static hostname and its name resolution and test the results.


## [Chapter 12, Install and Update Software Packages](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch12/9053d987-f83b-48e8-9bfd-b2340471af49)

Download, install, update, and manage software packages from Red Hat and DNF package repositories.

* Register a system by using your Red Hat account and assign it entitlements for software updates and support services provided by Red Hat.

* Explain how software is provided as RPM packages, and investigate the DNF and RPM installed system packages.

* Find, install, and update software packages with the dnf command.

* Enable and disable server use of Red Hat or third-party DNF repositories.

## [Chapter 13, Access Linux File Systems](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch13/9053d987-f83b-48e8-9bfd-b2340471af49)

* Access, inspect, and use existing file systems on storage that is attached to a Linux server.

* Identify a directory in the file-system hierarchy and the device where it is stored.

* Access the contents of file systems by adding and removing file systems in the file-system hierarchy.

* Search for files on mounted file systems with the find and locate commands.

## [Chapter 14, Analyze Servers and Get Support](https://rha.ole.redhat.com/rha/app/courses/rh124-9.3/pages/ch14/9053d987-f83b-48e8-9bfd-b2340471af49)

Investigate and resolve issues in the web-based management interface, getting support from Red Hat to help solve problems.

* Activate the web console management interface to remotely manage and monitor the performance of a Red Hat Enterprise Linux server.

* Describe and use the Red Hat Customer Portal key resources to find information from Red Hat documentation and the Knowledgebase.

* Use Red Hat Insights to analyze servers for issues, remediate or resolve them, and confirm that the solution worked.




