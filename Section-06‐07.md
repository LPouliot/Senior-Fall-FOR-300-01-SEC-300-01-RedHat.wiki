# `Chapter 6. Manage Local Users and Groups`

## What Is a User?

A user account provides security boundaries between people and programs that can run commands.

Users have usernames to identify them to human users and for ease of working. Internally, the system distinguishes user accounts by the unique identification number, the user ID or UID, which is assigned to them. In most scenarios, if a human uses a user account, then the system assigns a secret password for the user to prove that they are the authorized user to log in.

User accounts are fundamental to system security. Every process (running program) on the system runs as a particular user. Every file has a particular user as its owner. With file ownership, the system enforces access control for users of the files. The user that is associated with a running process determines the files and directories that are accessible to that process.

> The **superuser** account administers the system. The superuser name is root and the account has a UID of 0. The superuser has full system access.
>
> The **system user** accounts are used by processes that provide supporting services. These processes, or daemons, usually do not need to run as the superuser. They are assigned non-privileged accounts to secure their files and other resources from each other and from regular users on the system. Users do not interactively log in with a system user account.
>
> Most users have **regular user** accounts for their day-to-day work. Like system users, regular users have limited access to the system.


To view information about another user, pass the username to the id command as an argument:
```
[user01@host ~]$ id user02
uid=1002(user02) gid=1001(user02) groups=1001(user02) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
```


Use the ls -l command to view the owner of a file. Use the ls -ld command to view the owner of a directory, rather than the contents of that directory. In the following output, the third column shows the username.
```
[user01@host ~]$ ls -l mytextfile.txt
-rw-rw-r--. 1 user01 user01 0 Feb  5 11:10 mytextfile.txt
[user01@host]$ ls -ld Documents
drwxrwxr-x. 2 user01 user01 6 Feb  5 11:10 Documents
```

Use the ps command to view process information. The default is to show only processes in the current shell. Use the ps command -a option to view all processes with a terminal. Use the ps command -u option to view the user that is associated with a process.

The output of the preceding command displays users by name, but internally the operating system uses UIDs to track users. The mapping of usernames to UIDs is defined in databases of account information. By default, systems use the /etc/passwd file to store information about local users.

```
[user01@host ~]$ ps -au
USER     PID %CPU %MEM    VSZ   RSS TTY    STAT START  TIME COMMAND
root    1690  0.0  0.0 220984  1052 ttyS0  Ss+  22:43  0:00 /sbin/agetty -o -p -- \u --keep-baud 1
user01  1769  0.0  0.1 377700  6844 tty2   Ssl+ 22:45  0:00 /usr/libexec/gdm-x-session --register-
user01  1773  1.3  1.3 528948 78356 tty2   Sl+  22:45  0:03 /usr/libexec/Xorg vt2 -displayfd 3 -au
user01  1800  0.0  0.3 521412 19824 tty2   Sl+  22:45  0:00 /usr/libexec/gnome-session-binary
user01  3072  0.0  0.0 224152  5756 pts/1  Ss   22:48  0:00 -bash
user01  3122  0.0  0.0 225556  3652 pts/1  R+   22:49  0:00 ps -au
```

Each line in the /etc/passwd file contains information about one user. 
```
[user01@host ~]$ cat /etc/passwd
...output omitted...
user01:x:1000:1000:User One:/home/user01:/bin/bash
```


Consider each part of the code block, separated by a colon:

* user01 : The username for this user.

* x : The user's encrypted password was historically stored here; it is now a placeholder.

* 1000 : The UID number for this user account.

* 1000 : The GID number for this user account's primary group. Groups are discussed later in this section.

* User One : A brief comment, description, or the real name for this user.

* /home/user01 : The user's home directory, and the initial working directory when the login shell starts.

* /bin/bash : The default shell program for this user that runs at login. Some accounts use the /﻿sbin/nologin shell to disallow interactive logins with that account.


## What Is a Group?

A group is a collection of users that need to share access to files and other system resources. Groups can grant access to files to a set of users instead of to a single user.

Like users, groups have group names for easier recognition. Internally, the system distinguishes groups by the unique identification number, the group ID or GID, which is assigned to them. The mapping of group names to GIDs is defined in identity management databases of group account information. By default, systems use the /etc/group file to store information about local groups.

Each line in the /etc/group file contains information about one group. Each group entry is divided into four colon-separated fields.

```
[user01@host ~]$ cat /etc/group
...output omitted...
group01:x:10000:user01,user02,user03
```

Consider each part of the code block, separated by a colon:

* group01 : Name for this group.

* x : Obsolete group password field; it is now a placeholder.

* 10000 : The GID number for this group (10000).

* user01,user02,user03 : A list of users that are members of this group as a supplementary group.

## Primary Groups and Supplementary Groups

Every user has exactly one primary group. For local users, this group is listed by GID in the /etc/passwd file. The primary group owns files that the user creates.

When a regular user is created, a group is created with the same name as the user, to be the primary group for the user. The user is the only member of this User Private Group. This group membership design simplifies the management of file permissions, to have user groups separated by default.

Users might also have supplementary groups. Membership in supplementary groups is stored in the /etc/group file. Users are granted access to files based on whether any of their groups have access, regardless of whether the groups are primary or supplementary. For example, if the user01 user has a user01 primary group and wheel and webadmin supplementary groups, then that user can read files that any of those three groups can read.

## Gain Superuser Access

Most operating systems have a superuser that has all power over the system. In Red Hat Enterprise Linux, it is the root user. This user has the power to override normal privileges on the file system, and you can use it to manage and administer the system. For tasks such as installing or removing software, and to manage system files and directories, users must escalate their privileges to the root user.

The root account on Linux is similar to the local Administrator account on Microsoft Windows. In Linux, most system administrators log in to the system as an unprivileged user and use various tools to temporarily gain root privileges.

## Warning

Microsoft Windows users might be familiar with the practice of logging in as the local Administrator user to perform system administrator duties. Today, this practice is not recommended; users obtain privileges to perform administration by memberships in the Administrators group. Similarly in RHEL, Red Hat recommends that system administrators never log in directly as root. Instead, system administrators log in as a normal user and use mechanisms (su, sudo, or PolicyKit, for example) to temporarily gain superuser privileges.

When logged in as root, the entire desktop environment unnecessarily runs with administrative privileges. A security vulnerability that might normally compromise only a normal user account can potentially compromise the entire system.

## Switch User Accounts

su command from the user01 account to switch to the user02 account
```
[user01@host ~]$ su - user02
Password: user02_password
[user02@host ~]$
```

su or su - command attempts to switch to root by default.
```
[user01@host ~]$ su -
Password: root_password
[root@host ~]#
```

## Run Commands with Sudo

For security reasons, in some cases system administrators configure the root user not to have a valid password. Thus, users cannot log in to the system as root directly with a password. Moreover, you cannot use su to get an interactive shell. In this case, you can use the sudo command to get root access.

Unlike the su command, sudo normally requires users to enter their own password for authentication, not the password of the user account that they are trying to access. That is, users who use the sudo command to run commands as root do not need to know the root password. Instead, they use their own passwords to authenticate access.

## SU VS SUDO


<!--StartFragment-->
  | su | su - | sudo
-- | -- | -- | --
Become new user | Yes | Yes | Per escalated command
Environment | Current user's | New user's | Current user's
Password required | New user's | New user's | Current user's
Privileges | Same as new user | Same as new user | Defined by configuration
Activity logged | su command only | su command only | Per escalated command

<!--EndFragment-->

Additionally, you can configure the sudo command to allow specific users to run any command as some other user, or only some commands as that user. 
```
[user01@host ~]$ sudo usermod -L user02
[sudo] password for user01: user01_password
[user01@host ~]$ su - user02
Password: user02_password
su: Authentication failure
[user01@host ~]$
```

If a user tries to run a command as another user, and the sudo configuration does not permit it, then bash blocks the command, logs the attempt, and sends by default an email to the root user.
```
[user02@host ~]$ sudo tail /var/log/secure
[sudo] password for user02: user02_password
user02 is not in the sudoers file.  This incident will be reported.
[user02@host ~]$
```

Another benefit of sudo is to log by default all the executed commands to /var/log/secure.
```
[user01@host ~]$ sudo tail /var/log/secure
...output omitted...
Mar  9 20:45:46 host sudo[2577]:  user01 : TTY=pts/0 ; PWD=/home/user01 ; USER=root ; COMMAND=/sbin/usermod -L user02
...output omitted...
```

## Warning

Historically, UNIX systems use membership of the wheel group to grant or control superuser access. RHEL 6 and earlier versions do not grant the wheel group any special privileges by default. System administrators who previously used this group for a non-standard purpose must update a previous configuration, to prevent unexpected and unauthorized users from obtaining administrative access on RHEL 7 and later systems.


## Get an Interactive Root Shell with Sudo

To access the root account with sudo, use the sudo -i command. This command switches to the root account and runs that user's default shell (usually bash) and associated interactive login scripts. To run the shell without the interactive scripts, use the sudo -s command.

```
[ec2-user@host ~]$ sudo -i
[sudo] password for ec2-user: ec2-user_password
[root@host ~]#
```

## Configure sudo

The /etc/sudoers file is the main configuration file for the sudo command. To avoid problems if multiple administrators try to edit the file at the same time, you can edit it only with the special visudo command. The visudo editor also validates the file, to ensure no syntax errors.

* The %wheel string is the user or group that the rule applies to. The % symbol before the wheel word specifies a group.

* The ALL=(ALL:ALL) command specifies that on any host with this file (the first ALL), users in the wheel group can run commands as any other user (the second ALL) and as any other group (the third ALL) on the system.

* The final ALL command specifies that users in the wheel group can run any command.

By default, the /etc/sudoers file also includes the contents of any files in the /etc/sudoers.d directory as part of the configuration file. With this hierarchy, you can add sudo access for a user by putting an appropriate file in that directory.


To enable full sudo access for the user01 user, you can create the /etc/sudoers.d/user01 file with the following content:
```
user01        ALL=(ALL)       ALL
```

To enable full sudo access for the group01 group, you can create the /etc/sudoers.d/group01 file with the following content:
```
%group01        ALL=(ALL)       ALL
```


To enable users in the games group to run the id command as the operator user, you can create the /etc/sudoers.d/games file with the following content:
```
%games ALL=(operator) /bin/id
```

You can also set up sudo to allow a user to run commands as another user without entering their password, by using the NOPASSWD: ALL command:
```
ansible        ALL=(ALL)       NOPASSWD: ALL
```

Although obvious security risks apply to granting this level of access to a user or group, system administrators often use this approach with cloud instances, virtual machines, and provisioning systems for configuring servers. You must protect the account with this access and require SSH public-key authentication for a user on a remote system to access it at all.

For example, the official Amazon Machine Image (AMI) for Red Hat Enterprise Linux in the Amazon Web Services Marketplace ships with the root and the ec2-user passwords locked. The ec2-user account is set up to allow remote interactive access through SSH public-key authentication. The ec2-user user can also run any command as root without a password, because the last line of the AMI's /etc/sudoers file is set up as follows:
```
ec2-user        ALL=(ALL)       NOPASSWD: ALL
```

# Manage Local User Accounts

You can use command-line tools to manage local user accounts. This section reviews some important tools.

## Create Users from the Command Line

The useradd username command creates a user called username. It sets up the user's home directory and account information, and creates a private group for the user called username. At this point, a valid password is not set for the account, and the user cannot log in until a password is set.

The /etc/login.defs file sets some default options for user accounts, such as the range of valid UID numbers and default password aging rules. The values in this file affect only newly created user accounts. A change to this file does not affect existing users.

In Red Hat Enterprise Linux 9, the useradd command assigns new users the first free UID that is greater than or equal to 1000, unless you explicitly specify a UID by using the -u option.

## Modify Existing Users from the Command Line

sermod --help command displays the options to modify an account. 

<!--StartFragment-->
usermod options: | Usage
-- | --
-a, --append | Use it with the -G option to add the supplementary groups to the user's current set of group memberships instead of replacing the set of supplementary groups with a new set.
-c, --comment COMMENT | Add the COMMENT text to the comment field.
-d, --home HOME_DIR | Specify a home directory for the user account.
-g, --gid GROUP | Specify the primary group for the user account.
-G, --groups GROUPS | Specify a comma-separated list of supplementary groups for the user account.
-L, --lock | Lock the user account.
-m, --move-home | Move the user's home directory to a new location. You must use it with the -d option.
-s, --shell SHELL | Specify a particular login shell for the user account.
-U, --unlock | Unlock the user account.

<!--EndFragment-->


## Delete Users from the Command Line

The userdel username command removes the username user from /etc/passwd, but leaves the user's home directory intact. The userdel -r username command removes the user from /etc/passwd and deletes the user's home directory.


## Warning

When you remove a user without specifying the userdel -r option, an unassigned UID now owns the user's files. If you create a user and that user is assigned the deleted user's UID, then the new account owns those files, which is a security risk. Typically, organization security policies disallow deleting user accounts, and instead lock them from being used, to avoid this scenario.

```
[root@host ~]# useradd user01
[root@host ~]# ls -l /home
drwx------. 3 user01  user01    74 Mar  4 15:22 user01
[root@host ~]# userdel user01
[root@host ~]# ls -l /home
drwx------. 3    1000    1000   74 Mar  4 15:22 user01
[root@host ~]# useradd -u 1000 user02
[root@host ~]# ls -l /home
drwx------. 3 user02     user02       74 Mar  4 15:23 user02
drwx------. 3 user02     user02       74 Mar  4 15:22 user01
```

Notice that user02 now owns all files that user01 previously owned. The root user can use the find / -nouser -o -nogroup command to find all unowned files and directories.

## Set Passwords from the Command Line

```
[root@host ~]# passwd user01
Changing password for user user01.
New password: redhat
BAD PASSWORD: The password is shorter than 8 characters
Retype new password: redhat
passwd: all authentication tokens updated successfully.
[root@host ~]#
```


## UID Ranges

Red Hat Enterprise Linux uses specific UID numbers and ranges of numbers for specific purposes.

* UID 0 : The superuser (root) account UID.

* UID 1-200 : System account UIDs that are statically assigned to system processes.

* UID 201-999 : UIDs that are assigned to system processes that do not own files on this system. Software that requires an unprivileged UID is dynamically assigned a UID from this available pool.

* UID 1000+ : The UID range to assign to regular, unprivileged users.

# Manage Local Group Accounts

## Manage Local Groups

Several command-line tools enable group management. Although you can use the Users GUI utility to manage groups, RedÂ Hat recommends that you use command-line tools.


## Create Groups from the Command Line

The groupadd command creates groups. Without options, the groupadd command uses the next available GID from the range that the GID_MIN and GID_MAX variables specify in the /etc/login.defs file. By default, the command assigns a GID value that is greater than any other existing GIDs, even if a lower value becomes available.

The groupadd command -g option specifies a GID for the group to use.

```
[root@host ~]# groupadd -g 10000 group01
[root@host ~]# tail /etc/group
...output omitted...
group01:x:10000:
```

## Note

Because of the automatic creation of user private groups (GID 1000+), some administrators set aside a separate range of GIDs for creating supplementary groups for other purposes. However, this extra management is unnecessary, because a user's UID and primary GID do not need to be the same number.


The groupadd command -r option creates system groups. As with normal groups, system groups use a GID from the range of listed valid system GIDs in the /etc/login.defs file. The SYS_GID_MIN and SYS_GID_MAX configuration items in the /etc/login.defs file define the range of system GIDs.
```
[root@host ~]# groupadd -r group02
[root@host ~]# tail /etc/group
...output omitted...
group01:x:10000:
group02:x:988:
```

## Modify Existing Groups from the Command Line

The groupmod command changes the properties of an existing group. The groupmod command -n option specifies a new name for the group.
```
[root@host ~]# groupmod -n group0022 group02
[root@host ~]# tail /etc/group
...output omitted...
group0022:x:988:
```

Notice that the group name updates to group0022 from group02. The groupmod command -g option specifies a new GID.
* Notice that the GID changes to 20000 from 988
```
[root@host ~]# groupmod -g 20000 group0022
[root@host ~]# tail /etc/group
...output omitted...
group0022:x:20000:
```

## Note

You cannot remove a group if it is the primary group of an existing user. Similar to using the userdel command, ensure first that you locate files that the group owns.

## Change Group Membership from the Command Line

The membership of a group is controlled with user management. Use the usermod -g command to change a user's primary group.
```
[root@host ~]# id user02
uid=1006(user02) gid=1008(user02) groups=1008(user02)
[root@host ~]# usermod -g group01 user02
[root@host ~]# id user02
uid=1006(user02) gid=10000(group01) groups=10000(group01)
```

Use the usermod -aG command to add a user to a supplementary group.
```
[root@host ~]# id user03
uid=1007(user03) gid=1009(user03) groups=1009(user03)
[root@host ~]# usermod -aG group01 user03
[root@host ~]# id user03
uid=1007(user03) gid=1009(user03) groups=1009(user03),10000(group01)
```

## IMPORTANT 

The usermod command -a option enables the append mode. Without the -a option, the command removes the user from any of their current supplementary groups that are not included in the -G option's list.

## Compare Primary and Supplementary Group Membership

A user's primary group is the group that is viewed on the user's account in the /etc/passwd file. A user can belong to only one primary group at a time.

A user's supplementary groups are the additional groups that are configured for the user and viewed on the user's entry in the /etc/group file. A user can belong to as many supplementary groups as is necessary to implement file access and permissions effectively.

For configuring group-based file permissions, no difference exists between a user's primary and supplementary groups. If the user belongs to any group that is assigned access to specific files, then that user has access to those files.

The only distinction between a user's primary and supplementary memberships is when a user creates a file. New files must have a user owner and a group owner, which is assigned when the file is created. The user's primary group is used for the new file's group ownership, unless command options override it.


## Temporarily Change Your Primary Group

Only a user's primary group is used for new file creation attributes. However, you can temporarily switch your primary group to a supplementary group that you already belong to. You might switch if you are about to create files, manually or scripted, and want to assign a different group as owner when they are being created.

Use the newgrp command to switch your primary group, in this shell session. You can switch between any primary or supplementary group that you belong to, but only one group at a time can be primary. Your primary group returns to the default if you log out and log in again. In this example, the group01 group temporarily becomes this user's primary group.
```
[user03@host ~]# id
uid=1007(user03) gid=1009(user03) groups=1009(user03),10000(group01)
[user03@host ~]$ newgrp group01
[user03@host ~]# id
uid=1007(user03) gid=10000(group01) groups=1009(user03),10000(group01)
```

# Manage User Passwords

## Shadow Passwords and Password Policy

Originally, encrypted passwords were stored in the world-readable /etc/passwd file. These passwords were considered adequate until dictionary attacks on encrypted passwords became common. The cryptographically hashed passwords were moved to the /etc/shadow file, which only the root user can read.

Like the /etc/passwd file, each user has an entry in the /etc/shadow file. An example entry from the /etc/shadow file has nine colon-separated fields:
```
[root@host ~]# cat /etc/shadow
...output omitted...
user03:$6$CSsXsd3rwghsdfarf:17933:0:99999:7:2:18113:
```

Each field of this code block is separated by a colon:

* user03 : Name of the user account.

* $CSsXsd3rwghsdfarf : The cryptographically hashed password of the user.

* 17933 : The days from the epoch when the password was last changed, where the epoch is 1970-01-01 in the UTC time zone.

* 0 : The minimum days since the last password change before the user can change it again.

* 99999 : The maximum days without a password change before the password expires. An empty field means that the password never expires.

* 7 : The number of days ahead to warn the user that their password will expire.

* 2 : The number of days without activity, starting with the day that the password expired, before the account is automatically locked.

* 18113 : The day when the account expires in days since the epoch. An empty field means that the account never expires.

* The last field is typically empty and is reserved for future use.


## Format of an Cryptographically Hashed Password

The cryptographically hashed password field stores three pieces of information: the hashing algorithm in use, the salt, and the cryptographical hash. Salt adds random data to the cryptographical hash, for creating a unique hash to strengthen the cryptographically hashed password. Each piece of information is delimited by the dollar ($) character.

```
$6$CSsXcYG1L/4ZfHr/$2W6evvJahUfzfHpc9X.45Jc6H30E
```
* 6 : The hashing algorithm in use for this password. A 6 indicates a SHA-512 hash, the RHEL 9 default; a 1 indicates MD5; and a 5 indicates SHA-256.

* CSsXcYG1L/4ZfHr/ : The salt in use to cryptographically hash the password; it is originally chosen at random.

* 2W6evvJahUfzfHpc9X.45Jc6H30E : The cryptographical hash of the user's password; combining the salt and the plain text password and then cryptographically hashing to generate the password hash.

The primary reason to combine a salt with the password is to defend against attacks that use pre-computed lists of password hashes. Adding salts changes the resulting hashes, which makes the pre-computed list useless. If an attacker obtains a copy of an /etc/shadow file that uses salts, then they need to guess passwords with brute force, which requires more time and effort.


## Password Verification

When a user tries to log in, the system looks up the entry for the user in the /etc/shadow file, and combines the salt for the user with the plain text typed password. The system then cryptographically hashes the combination of the salt and plain text password with the specified hashing algorithm. If the result matches the cryptographical hash, then the user typed the right password. If the result does not match the cryptographical hash, then the user typed the wrong password and the login attempt fails. This method enables the system to determine whether the user typed the correct password without storing that password in a usable form for logging in.


## Configure Password Aging

The following diagram shows the relevant password aging parameters, which can be adjusted by using the chage command to implement a password aging policy. Notice that the command name is chage, which stands for "change age". Do not confuse the command with the word "change".

<img width="1121" height="404" alt="image" src="https://github.com/user-attachments/assets/1b30cafa-7623-4eeb-81b1-5886ae513aa9" />

Change command to change the password policy of the sysadmin05 user. The command defines a minimum age (-m) of zero days, a maximum age (-M) of 90 days, a warning period (-W) of 7 days, and an inactivity period (-I) of 14 days.
```
[root@host ~]# chage -m 0 -M 90 -W 7 -I 14 sysadmin05
[root@host ~]# date +%F (1)
2022-03-10
[root@host ~]# date -d "+30 days" +%F (2)
2022-04-09
[root@host ~]# chage -E $(date -d "+30 days" +%F) cloudadmin10 (3)
[root@host ~]# chage -l cloudadmin10 | grep "Account expires" (4)
Account expires						: Apr 09, 2022
```

1. Use the date command to get the current date.

2. Use the date command to get the date 30 days from now.

3. Use the chage command -E option to change the expiration date for the cloudadmin10 user.

4. Use the chage command -l option to display the password aging policy for the cloudadmin10 user.


To change the password right away:
* The next time that the cloudadmin10 user logs in, the user is prompted to change the password.
```
[root@host ~]# chage -d 0 cloudadmin10
```

The date command can calculate a future date. The -u option reports the time in UTC.
```
[user01@host ~]$ date -d "+45 days" -u
Thu May 23 17:01:20 UTC 2019
```

## Adjust Password Aging for New Users

To change the default password aging configuration system-wide, you can modify the /etc/login.defs file. This file contains several key parameters:

PASS_MAX_DAYS
* Sets the maximum number of days a password is valid before a user is required to change it.

PASS_MIN_DAYS
* Specifies the minumum number of days that must pass before a password can be changed.

PASS_WARN_AGE
* Determines how many days in advance a user receives a warning about their password expiring.


For new user accounts, the useradd command also pulls default values from the /etc/default/useradd file. This is where you can set the default inactivity period and account expiration date if you want these settings to apply automatically to all new users created with the useradd command.
```
[root@host ~]# cat /etc/default/useradd
...output omitted...
INACTIVE=21
EXPIRE=2025-12-31
...output omitted...
```

## Restrict Access

You can use the usermod command to modify account expiration for a user. For example, the usermod command -L option locks a user account and the user cannot log in to the system.
```
[root@host ~]# usermod -L sysadmin03
[user01@host ~]$ su - sysadmin03
Password: redhat
su: Authentication failure
```

If a user leaves the company on a certain date, then you can lock and expire the account with a single usermod command. The date must be the number of days since 1970-01-01, or else use the YYYY-MM-DD format. In the following example, the usermod command locks and expires the cloudadmin10 user at 2022-08-14.
```
[root@host ~]# usermod -L -e 2022-08-14 cloudadmin10
```

## The nologin Shell

The nologin shell acts as a replacement shell for the user accounts that are not intended to log in interactively to the system. It is good security practice to disable an account from logging in to the system when the account does not require it. For example, a mail server might require an account to store mail and a password for the user to authenticate with a mail client to retrieve mail. That user does not need to log in directly to the system.

A common solution to this situation is to set the user's login shell to /sbin/nologin. If the user attempts to log in to the system directly, then the nologin shell closes the connection.
```
[root@host ~]# usermod -s /sbin/nologin newapp
[root@host ~]# su - newapp
Last login: Wed Feb  6 17:03:06 IST 2019 on pts/0
This account is currently not available.
```

## Important
The nologin shell prevents interactive use of the system, but does not prevent all access. Users might be able to authenticate and upload or retrieve files through applications such as web applications, file transfer programs, or mail readers if they use the user's password for authentication.

# `Chapter 7.  Control Access to Files`

## Linux File-system Permissions

Files have three user categories that permissions apply to. The file is owned by a user, normally the file creator. The file is also owned by a single group, which is usually the primary group of the user who created the file, but you can change it.

You can set different permissions for the owning user (user permissions), the owning group (group permissions), and for all other users on the system that are not the user or a member of the owning group (other permissions).

The most specific permissions take precedence. User permissions override group permissions, which override other permissions.

Effects of Permissions on Files and Directories

<!--StartFragment-->
Permission | Effect on files | Effect on directories
-- | -- | --
r (read) | File contents can be read. | Contents of the directory (the file names) can be listed.
w (write) | File contents can be changed. | Any file in the directory can be created or deleted.
x (execute) | Files can be executed as commands. | The directory can become the current working directory. You can run the cd command to it, but it also requires read permission to list files there.

<!--EndFragment-->


## View File and Directory Permissions and Ownership


The ls command -l option shows detailed information about permissions and ownership:
```
[user@host ~]$ ls -l test
-rw-rw-r--. 1 student student 0 Mar  8 17:36 test
```

Use the ls command -d option to show detailed information about a directory itself, and not its contents.
```
[user@host ~]$ ls -ld /home
drwxr-xr-x. 5 root root 4096 Feb 31 22:00 /home
```

The first character of the long listing is the file type, and is interpreted as follows:

> - is a regular file.
>
> d is a directory.
>
> l is a symbolic link.
>
> c is a character device file.
>
> b is a block device file.
>
> p is a named pipe file.
>
> s is a local socket file.

The next nine characters represent the file permissions. These characters are interpreted as three sets of three characters: The first set are permissions that apply to the file owner. The second set are for the file's group owner. The last set applies to all other (world) users. If a set is an rwx string, then that set has all three permissions: read, write, and execute. If a letter is replaced by a - dash character, then that set does not have that permission.

After the second column (the link count), the first name specifies the file owner, and the second name is the file's group owner.

## Examples of Permission Effects


<!--StartFragment-->
User | Group Memberships
-- | --
operator1 | operator1, consultant1
database1 | database1, consultant1
database2 | database2, operator2
contractor1 | contractor1, operator2

<!--EndFragment-->

Those users work with files in the dir directory. A long listing of the files in that directory is as follows:
```
[database1@host dir]$ ls -la
total 24
drwxrwxr-x.  2 database1 consultant1   4096 Mar  4 10:23 .
drwxr-xr-x. 10 root      root          4096 Mar  1 17:34 ..
-rw-rw-r--.  1 operator1 operator1     1024 Mar  4 11:02 app1.log
-rw-r--rw-.  1 operator1 consultant1   3144 Mar  4 11:02 app2.log
-rw-rw-r--.  1 database1 consultant1  10234 Mar  4 10:14 db1.conf
-rw-r-----.  1 database1 consultant1   2048 Mar  4 10:18 db2.conf
```

The ls command -a option shows the permissions of hidden files, including the special files to represent the directory and its parent.

For the db1.conf file, the user that owns the file (database1) has read and write permissions but not execute permission. The group that owns the file (consultant1) has read and write permissions but not execute permission. All other users have read permission but not write or execute permissions.

<!--StartFragment-->
Effect | Why is this effect true?
-- | --
The operator1 user can change the contents of the db1.conf file. | The operator1 user is a member of the consultant1 group, and that group has both read and write permissions on the db1.conf file.
The database1 user can view and modify the contents of the db2.conf file. | The database1 user owns the db2.conf file and has both read and write access.
The operator1 user can view but not modify the contents of the db2.conf file. | The operator1 user is a member of the consultant1 group, and that group has only read access to the db2.conf file.
The database2 and contractor1 users do not have any access to the contents of the db2.conf file. | The other permissions apply to the database2 and contractor1 users, and those permissions do not include the read or write permission.
The operator1 user is the only user who can change the contents of the app1.log file. | The operator1 user and members of the operator1 group have write permission on the file, whereas other users do not. However, the only member of the operator1 group is the operator1 user.
The database2 user can change the contents of the app2.log file. | The database2 user is not the owner of the app2.log file and is not in the consultant1 group, and so the other permissions apply. The other permissions grant write permission to the file.
The database1 user can view the contents of the app2.log file, but cannot modify the contents of the app2.log file. | The database1 user is a member of the consultant1 group, and that group has only read permissions on the app2.log file. Even though the other permissions include write permission, the group permissions take precedence.
The database1 user can delete the app1.log and app2.log files. | The database1 user has write permissions on the dir directory, which the . special directory shows, and therefore can delete any file in that directory. This operation is possible even if the database1 user does not have write permission on the files directly.

<!--EndFragment-->

# Manage File System Permissions from the Command Line

## Change File and Directory Permissions

The chmod command has the following characteristics: It changes file and directory permissions from the command line. It can be interpreted as "change mode", because the mode of a file is another name for file permissions. It takes a permission instruction followed by a list of files or directories to change. You can set the permission instruction either symbolically or in octal (numeric) notation.

## Change Permissions with the Symbolic Method

```
chmod Who/What/Which file|directory
```

Who is the class of user, as in the following table. If you do not provide a class of user, then the chmod command uses the all group as the default.


<!--StartFragment-->
Who | Set | Description
-- | -- | --
u | user | The file owner.
g | group | Member of the file's group.
o | other | Users who are not the file owner nor members of the file's group.
a | all | All the three previous groups.

<!--EndFragment-->

What is the operator that modifies the Which, as in the following table.

<!--StartFragment-->
What | Operation | Description
-- | -- | --
+ | add | Adds the permissions to the file.
- | remove | Removes the permissions to the file.
= | set exactly | Sets exactly the provided permissions to the file.

<!--EndFragment-->

Which is the mode, and specifies the permissions to the files or directories, as in the following table.

<!--StartFragment-->
r | read | Read access to the file. Listing access to the directory.
-- | -- | --
w | write | Write permissions to the file or directory.
x | execute | Execute permissions to the file. Allows entering the directory, and accessing files and subdirectories inside the directory.
X | special execute | Execute permissions to a directory, or execute permissions to a file if at least one of the execute bits is set.

<!--EndFragment-->

The symbolic method of changing file permissions uses letters to represent the permission groups: u for user, g for group, o for other, and a for all.

With the symbolic method, you do not need to set a complete new group of permissions. Instead, you can change one or more of the existing permissions. Use the plus (+) or the minus (-) characters to add or remove permissions, respectively, or use the equal (=) character to replace the entire set for a group of permissions.


Remove read and write permission for group and other on the document.pdf file:
```
[user@host ~]$ chmod go-rw document.pdf
```

Add execute permission for everyone on the myscript.sh file:
```
[user@host ~]$ chmod a+x myscript.sh
```

You can use the chmod command -R option to recursively set permissions on the files in an entire directory tree.
```
[user@host ~]$ chmod -R g+rwx /home/user/myfolder
```

You can also use the chmod command -R option with the -X option to set permissions symbolically. With the chmod command X option, you can set the execute (search) permission on directories so that their contents can be accessed, without changing permissions on most files. However, be cautious with the X option, because if any execute permission is set on a file, then the X option sets the specified execute permission on that file as well.

```
[root@host opt]# chmod -R g+rwX demodir
```

## Change Permissions with the Octal Method

You can use the chmod command to change file permissions with the octal method instead of the symbolic method. In the following example, the # character represents a digit.

```
chmod ### file|directory
```
With the octal method, you can represent permissions as a 3-digit (or 4-digit, when setting advanced permissions) octal number. A single octal digit can represent any single value from 0-7.


In the 3-digit octal representation of permissions, each digit stands for one access level, from left to right: user, group, and other. To determine each digit:
* Start with 0.

* To add read permissions for this access level, add 4.

* To add write permissions, add 2.

* To add execute permissions, add 1.

The following diagram illustrates how systems interpret the 644 octal permission value.

<img width="833" height="223" alt="image" src="https://github.com/user-attachments/assets/4f38d47d-df0f-493f-83e8-206acb26bd9a" />


Set read and write permissions for user, and read permission for group and other, on the sample.txt file:
```
[user@host ~]$ chmod 644 sample.txt
```

Set read, write, and execute permissions for user, read and execute permissions for group, and no permission for other on the sampledir directory:
```
[user@host ~]$ chmod 750 sampledir
```

## Change File and Directory User or Group Ownership

The user owns a file that it creates. By default, new files have a group ownership that is the primary group of the user that creates the file. In Red Hat Enterprise Linux, a user's primary group is usually a private group with only that user as a member. To grant access to a file based on group membership, you might need to change the group that owns the file.

Only the root user can change the user that owns a file. However, the file's owner and the root user can set group ownership. The root user can grant file ownership to any group, but regular users can ONLY change the file's group ownership if they are a member of the destination group.

You can change file ownership by using the chown (change owner) command
```
[root@host ~]# chown student app.conf
```

The chown command -R option recursively changes the ownership of an entire directory tree
```
[root@host ~]# chown -R student Pictures
```

You can also use the chown command to change group ownership of a file by preceding the group name with a colon (:)
```
[root@host ~]# chown :admins Pictures
```

You can use the chown command to change both owner and group at the same time by using the owner:group syntax. 
```
[root@host ~]# chown visitor:guests Pictures
```

Instead of using the chown command, some users change the group ownership by using the chgrp command. This command works similarly to chown, except that you can use it only to change group ownership, and the colon (:) before the group name is not required.

## Important 

You might encounter alternative chown syntax that separates owner and group with a period character instead of a colon:
```
[root@host ~]# chown owner.group filename
```

Red Hat recommends not using this syntax, and always using a colon. Because a period is a valid character in a username, a chown command might misinterpret your intent. The command might interpret the user and group as a file name. Instead, only use a colon character when setting the user and group at the same time.

# Manage Default Permissions and File Access

## Special Permissions

Special permissions are a fourth permission type in addition to the user, group, and other types. As the name implies, special permissions provide additional access-related features beyond what the basic permission types allow. This section describes the impact of special permissions, which are summarized in the following table.


<!--StartFragment-->
Permission | Effect on files | Effect on directories
-- | -- | --
u+s (suid) | File executes as the user that owns the file, not as the user that ran the file. | No effect.
g+s (sgid) | File executes as the group that owns the file. | Files that are created in the directory have a group owner to match the group owner of the directory.
o+t (sticky) | No effect. | Users with write access to the directory cannot delete or rename files that they do not own.

<!--EndFragment-->

The setuid permission on an executable file means that commands run as the user that owns that file, rather than as the user that ran the command.
```
[user@host ~]$ ls -l /usr/bin/passwd
-rwsr-xr-x. 1 root root 35504 Jul 16  2010 /usr/bin/passwd
```

In a long listing, you can identify the setuid permissions by a lowercase s character in the place where you would normally expect the x character (owner execute permissions). If the owner does not have execute permissions, then this character is replaced by an uppercase S character.

The setgid special permission on a directory means that created files in the directory inherit their group ownership from the directory, rather than inheriting group ownership from the creating user. This feature is commonly used on group collaborative directories to automatically change a file from the default private group to the shared group, or if a specific group should always own files in a directory. An example of this behavior is the /run/log/journal directory:

```
[user@host ~]$ ls -ld /run/log/journal
drwxr-sr-x. 3 root systemd-journal 60 May 18 09:15 /run/log/journal
```

If setgid is set on an executable file, then commands run as the group that owns that file, rather than as the primary group of the user that ran the command.
```
[user@host ~]$ ls -ld /usr/bin/locate
-rwx--s--x. 1 root slocate 47128 Aug 12 17:17 /usr/bin/locate
```

In a long listing, you can identify the setgid permissions by a lowercase s character in the place where you would normally expect the x character (group execute permissions). If the group does not have execute permissions, then this character is replaced by an uppercase S character.

Finally, the sticky bit for a directory sets a special restriction on deletion of files. Only the owner of the file (and the root user) can delete files within the directory. 
```
[user@host ~]$ ls -ld /tmp
drwxrwxrwt. 39 root root 4096 Feb  8 20:52 /tmp
```

In a long listing, you can identify the sticky permissions by a lowercase t character in the place where you would normally expect the x character (other execute permissions). If other does not have execute permissions, then this character is replaced by an uppercase T character.

## Setting Special Permissions

* Symbolic : setuid = u+s; setgid = g+s; sticky = o+t

* Octal : In the added fourth preceding digit; setuid = 4; setgid = 2; sticky = 1

## Examples of Special Permissions

Add the setgid bit on the example directory by using the symbolic method:
```
[user@host ~]# chmod g+s example
```

Remove the sticky bit from the example directory by using the symbolic method:
```
[user@host ~]# chmod o-t example
```

Set the setgid bit and add read, write, and execute permissions for user and group, with no access for others, on the example directory by using the octal method:
```
[user@host ~]# chmod 2770 example
```


Remove the setgid bit and add read, write, and execute permissions for user and group, with no access for others, on the example directory by using the octal method. Note that you need to add an extra 0 at the beginning of the permissions value when removing special permissions by using the octal method:
```
[user@host ~]# chmod 00770 example
```

## Default File Permissions

On creation, a file is assigned initial permissions. Two factors affect these initial permissions. The first is whether you are creating a regular file or a directory. The second is the current umask, which stands for user file-creation mask.

If you create a directory, then its initial octal permissions are 0777 (drwxrwxrwx). If you create a regular file, then its initial octal permissions are 0666 (-rw-rw-rw-). You must always explicitly add execute permission to a regular file. This step makes it harder for an attacker to compromise a system, create a malicious file, and run it.


Additionally, the shell session sets a umask to further restrict the initial permissions of a file. The umask is an octal bitmask that clears the permissions of new files and directories that a process creates. If a bit is set in the umask, then the corresponding permission is cleared on new files. For example, the umask 0002 clears the write bit for other users. The leading zeros indicate that the special, user, and group permissions are not cleared. A umask of 0077 clears all the group and other permissions of newly created files.

The umask command without arguments displays the current value of the shell's umask:
```
[user@host ~]$ umask
0022
```

Use the umask command with a single octal argument to change the umask of the current shell. The argument should be an octal value that corresponds to the new umask value. You can omit any leading zeros in the umask. For example, umask 077 is the same as umask 0077.

The system's default umask values for Bash shell users are defined in the /etc/login.defs file, and in the /etc/bashrc file. Users can override the system defaults in the .bash_profile or .bashrc files in their home directories

## Important

In Red Hat Enterprise Linux 8 and earlier, if a user account has a UID of 200 or greater and the username and the account's primary group name are the same, then its default umask is 0002. Otherwise, its default umask is 0022.

Red Hat Enterprise Linux 9 is in the process of changing the default umask so that all accounts have a umask of 0022. In RHEL 9.0 and 9.1, when you start a login shell, your umask is 0022. However, when you start an interactive non-login shell (such as when you start gnome-terminal in the graphical UI), your umask is 0002 if your account's UID is 200 or greater and your primary group has the same name as your user account. This default umask is expected to change in future versions of Red Hat Enterprise Linux 9 so that the umask defaults to 0022 in all circumstances.


## Effect of umask Utility on Permissions

The following example explains how the umask affects the permissions of files and directories. Look at the default umask permissions for both files and directories in the current shell.

(((The following examples assume that the umask of the shell is set to 0022.)))

If you create a regular file, then its initial octal permissions are 0666 (000 110 110 110, in binary representation). Then, the 0022 umask (000 000 010 010) disables the write permission bit for group and others. Thus, the owner has both read and write permission on files, and both group and other are set to read (000 110 100 100).

<img width="717" height="173" alt="image" src="https://github.com/user-attachments/assets/99a80f83-d681-46e4-9fbe-4a9becec1a94" />

```
[user@host ~]$ umask
0022
[user@host ~]$ touch default.txt
[user@host ~]$ ls -l default.txt
-rw-r--r--. 1 user user 0 May  9 01:54 default.txt
```

If you create a directory, then its initial octal permissions are 0777 (000 111 111 111). Then, the 0022 umask (000 000 010 010) disables the write permission bit for group and other. Thus, the owner has read, write, and execute permissions on directories, and both group and other are set for read and execution (000 111 101 101).

<img width="717" height="177" alt="image" src="https://github.com/user-attachments/assets/0d949775-5edd-4d60-9257-a30485091414" />

```
[user@host ~]$ umask
0022
[user@host ~]$ mkdir default
[user@host ~]$ ls -ld default
drwxr-xr-x. 2 user user 0 May  9 01:54 default
```

By setting the umask value to 0, the file permissions for other change from read to read and write. The directory permissions for other change from read and execute to read, write, and execute.

```
[user@host ~]$ umask 0
[user@host ~]$ touch zero.txt
[user@host ~]$ ls -l zero.txt
-rw-rw-rw-. 1 user user 0 May  9 01:54 zero.txt
[user@host ~]$ mkdir zero
[user@host ~]$ ls -ld zero
drwxrwxrwx. 2 user user 0 May  9 01:54 zero
```

To mask all file and directory permissions for other, set the umask value to 007.

```
[user@host ~]$ umask 007
[user@host ~]$ touch seven.txt
[user@host ~]$ ls -l seven.txt
-rw-rw----. 1 user user 0 May  9 01:55 seven.txt
[user@host ~]$ mkdir seven
[user@host ~]$ ls -ld seven
drwxrwx---. 2 user user 0 May  9 01:54 seven
```

A umask of 027 ensures that new files have read and write permissions for user and read permission for group. New directories have read and execute permissions for group and no permissions for other.
```
[user@host ~]$ umask 027
[user@host ~]$ touch two-seven.txt
[user@host ~]$ ls -l two-seven.txt
-rw-r-----. 1 user user 0 May  9 01:55 two-seven.txt
[user@host ~]$ mkdir two-seven
[user@host ~]$ ls -ld two-seven
drwxr-x---. 2 user user 0 May  9 01:54 two-seven
```


## Changing Default Permissions

In Red Hat Enterprise Linux 9, the /etc/login.defs file sets the default umask for users. By default, its UMASK line specifies that the default umask is 0022.

In Red Hat Enterprise Linux 9.0 and 9.1, this file affects only login shells. If you start a new terminal window or start an interactive non-login shell in some other way, then settings in /etc/bashrc still apply. For these shells, if the account's UID is 200 or greater and the username and primary group name are the same, then the account is assigned a umask of 0002. Otherwise, the umask is 0022.

The root user can change the default umask for interactive non-login shells by adding a local-umask.sh shell startup script in the /etc/profile.d/ directory.

```
[root@host ~]# cat /etc/profile.d/local-umask.sh
# Overrides default umask configuration asda sda
if [ $UID -gt 199 ] && [ "`id -gn`" = "`id -un`" ]; then
    umask 007
else
    umask 022
fi
```

The preceding example sets the umask to 0007 for users with a UID greater than 199 and with a username and primary group name that match, and to 0022 for everyone else. (Leading zeros can be omitted.) To set the umask to 0022 for everyone, then create that file with the following content:
```
# Overrides default umask configuration
umask 022
```

The current umask of a shell applies until you log out of the shell and log back in, or until you change it manually with the umask command.










