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
```
[root@host ~]# find / -mmin 120
...output omitted...
```

The + modifier in front of the minutes finds all files in the / directory that changed more than n minutes ago. To search for all files with content that changed more than 200 minutes ago:
```
[root@host ~]# find / -mmin +200
...output omitted...
```

The - modifier searches for all files in the / directory that changed less than n minutes ago. The following example lists files that changed less than 150 minutes ago:
```
[root@host ~]# find / -mmin -150
...output omitted...
```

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
````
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







