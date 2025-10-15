# `Chapter 5.  Create, View, and Edit Text Files`

# Standard Input, Standard Output, and Standard Error

A running program, or process, reads input and writes output. When you run a command from the shell prompt, it normally reads its input from the keyboard and sends its output to the terminal window.

A process uses numbered channels called file descriptors to get input and send output. All processes start with at least three file descriptors. Standard input (channel 0) reads input from the keyboard. Standard output (channel 1) sends normal output to the terminal. Standard error (channel 2) sends error messages to the terminal.

If a program opens separate connections to other files, then it might use higher-numbered file descriptors.

<img width="1126" height="386" alt="image" src="https://github.com/user-attachments/assets/aab58617-cb9d-435f-b278-5e210de0c288" />

## Channels (File Descriptors)

<!--StartFragment-->
Number | Channel name | Description | Default connection | Usage
-- | -- | -- | -- | --
0 | stdin | Standard input | Keyboard | Read only
1 | stdout | Standard output | Terminal | Write only
2 | stderr | Standard error | Terminal | Write only
3+ | filename | Other files | None | Read, write, or both

<!--EndFragment-->


## Redirect Output to a File


The Input/Output (I/O) redirection changes how the process gets its input or output. Instead of getting input from the keyboard, or sending output and errors to the terminal, the process can read from or write to files. With redirection, you can save the messages to a file instead of displaying the output on the terminal. Alternatively, you can use redirection to discard output or errors, so they are not displayed on the terminal or saved.

You can redirect a process stdout to suppress the process output from appearing on the terminal. If you redirect stdout to a file and the file does not exist, then the file is created. If the file does exist and the redirection does not append to the file, then the redirection overwrites the file's contents. To discard the output of a process, you can redirect to the empty /dev/null special file that discards channel output that is redirected to it.

As viewed in the following table, redirecting only stdout does not suppress displaying stderr error messages on the terminal.

<img width="1161" height="1238" alt="image" src="https://github.com/user-attachments/assets/561a2e94-1638-4304-b975-fbb7b621d469" />

<img width="1162" height="597" alt="image" src="https://github.com/user-attachments/assets/16b13e9d-7c95-40fb-bded-8215cedefcbd" />


## Important

The order of redirection operations is important.

The following sequence redirects standard output to the output.log file and then redirects standard error messages to the same place as standard output (output.log).
```
 > output.log 2>&1
```

The next sequence redirects in the opposite order. This sequence redirects standard error messages to the default place for standard output (the terminal window, so no change) and then redirects only standard output to the output.log file.
```
 2>&1 > output.log
```

For this reason, some people prefer to use the merging redirection operators:
```
&> output.log instead of > output.log 2>&1

&>> output.log instead of >> output.log 2>&1 (in Bash 4 or RHEL 6 and later)
```

However, system administrators and programmers prefer to avoid the newer merging redirection operators when using alternative shells to bash (known as Bourne-compatible shells) for scripting commands. These new redirection operators are not standardized or implemented in those shells, and have other limitations.

Copy the last 100 lines from the /var/log/secure file to the /tmp/last-100-log-secure file.
```
[user@host ~]$ tail -n 100 /var/log/secure > /tmp/last-100-log-secure
```

Concatenate all four step files into one file in the tmp directory.
```
[user@host ~]$ cat step1.sh step2.log step3 step4 > /tmp/all-four-steps-in-one
```

Append a line to the existing /tmp/many-lines-of-information file.
```
[user@host ~]$ echo "new line of information" >> /tmp/many-lines-of-information
```


<img width="1182" height="485" alt="image" src="https://github.com/user-attachments/assets/015d238f-fd77-4d42-997d-ea601d48102e" />


## Construct Pipelines

A pipeline is a sequence of one or more commands that are separated by the vertical bar character (|). A pipeline connects the standard output of the first command to the standard input of the next command.

Use pipelines to manipulate and format the output of a process by other processes before it is output to the terminal. Imagine that data "flows" through the pipeline from one process to another, and is altered by each command in the pipeline that it flows through.

<img width="922" height="189" alt="image" src="https://github.com/user-attachments/assets/8e145323-8bff-4a64-930f-c7fab6997f85" />


Redirect the output of the ls command to the less command to display it on the terminal one screen at a time.
```
[user@host ~]$ ls -l /usr/bin | less
```

Redirect the output of the ls command to the wc -l command, which counts the number of received lines from ls and prints that value to the terminal.
```
[user@host ~]$ ls | wc -l
```

Redirect the output of the ls -t command to the head command to display the first 10 lines, with the final result redirected to the /tmp/first-ten-changed-files file.
```
[user@host ~]$ ls -t | head -n 10 > /tmp/first-ten-changed-files
```


You can redirect standard error through a pipeline, but you cannot use the merging redirection operators (&> and &>>). The following example is the correct way to redirect both standard output and standard error through a pipeline:

```
[user@host ~]$ find / -name passwd 2>&1 | less
```

# Edit Text Files from the Shell Prompt


## Edit Files with Vim

The fundamental design principle of Linux is that it supports storage of the information and configuration settings in text-based files. These files follow various structures such as lists of settings, INI-like formats, structured XML or YAML, and others. The advantage of storing files in a text-based structure is that they are edited with any text editor.

Vim is an improved version of the vi editor, which is distributed with Linux and UNIX systems. Vim is a highly configurable and efficient editor that provides split-screen editing, color formatting, and highlighting for editing text.

With the vim-minimal package, you might install the vi editor with core features. This lightweight installation includes only the core features and the basic vi command. You can open a file for editing by using the vi command:
```
[user@host ~]$ vi filename
```

Alternatively, you can use the vim-enhanced package to install the Vim editor. This package provides a more comprehensive set of features, an online help system, and a tutorial program. Use the vim command to start Vim in this enhanced mode:
```
[user@host ~]$ vim filename
```

If vim-enhanced is installed, then a shell alias is set so that if regular users run the vi command, then they automatically get the vim command instead. This alias does not apply to the root user and to other users with UIDs below 200 (which system services use).

If vim-enhanced is installed and a regular user wants to use the vi command, then they might have to use the \vi command to override the alias temporarily. You can use \vi --version and vim --version to compare the feature sets of the two commands.


## Vim Operating Modes

The Vim editor offers various modes of operation such as command mode, extended command mode, edit mode, and visual mode. As a Vim user, always verify the current mode, because the effect of keystrokes varies between modes.

<img width="1084" height="575" alt="image" src="https://github.com/user-attachments/assets/0b30da55-0af8-40db-b5f4-0e1f24f08b9e" />


## Red Hat recommends that you learn the following Vim keys and commands:

* The u key undoes the most recent edit.

* The x key deletes a single character.

* The h key moves the cursor left.

* The j key moves the cursor down.

* The k key moves the cursor up.

* The l key moves the curser right.

* The a key appends text at the end of the current line.

* The :w command writes (saves) the file and remains in command mode for more editing.

* The :wq command writes (saves) the file and quits Vim.

* The :q! command quits Vim, and discards all file changes since the last write.


## Rearrange Existing Text

In Vim, you can yank and put (copy and paste), by using the y and p command characters. Position the cursor on the first character to select, and then enter visual mode. Use the arrow keys to expand the visual selection. When ready, press y to yank the selection into memory. Position the cursor at the new location, and then press p to put the selection at the cursor.

## Visual Mode in Vim

Visual mode is useful to highlight and manipulate text in different lines and columns. You can enter various visual modes in Vim by using the following key combinations.

* Character mode : v

* Line mode : Shift+v

* Block mode : Ctrl+v


## Vim Configuration Files

The /etc/vimrc and ~/.vimrc configuration files alter the behavior of the vim editor for the entire system or for a specific user respectively. Within these configuration files, you can specify behavior such as the default tab spacing, syntax highlighting, color schemes, and more. Modifying the behavior of the vim editor is particularly useful when working with languages such as YAML, which have strict syntax requirements. Consider the following ~/.vimrc file, which sets the default tab stop (denoted by the ts characters) to two spaces while editing YAML files. The file also includes the set number parameter to display line numbers while editing all files.

```
[user@host ~]$ cat ~/.vimrc
autocmd FileType yaml setlocal ts=2
set number
```

# Change the Shell Environment

## Shell Variable Usage

With the Bash shell, you can set shell variables to help to run commands or to modify the behavior of the shell. You can also export shell variables as environment variables, which are automatically copied to programs that are run from that shell. You can use variables for ease of running a command with a long argument, or to apply a common setting to commands that are run from that shell.


Assign a value to a shell variable with the following syntax:
```
[user@host ~]$ VARIABLENAME=value
```

Variable names can contain uppercase or lowercase letters, digits, and the underscore character (_). For example, the following commands set shell variables:
```
[user@host ~]$ COUNT=40
[user@host ~]$ first_name=John
[user@host ~]$ file1=/tmp/abc
[user@host ~]$ _ID=RH123
```

You can use the set command to list all shell variables that are currently set. (It also lists all shell functions, which you can ignore.) To improve readability, you can pipe the output to the less command so that you can view it one page at a time.
```
[user@host ~]$ set | less
BASH=/bin/bash
BASHOPTS=checkwinsize:cmdhist:complete_fullquote:expand_aliases:extglob:extquote\
:force_fignore:globasciiranges:histappend:interactive_comments:login_shell:progc\
omp:promptvars:sourcepath
BASHRCSOURCED=Y
...output omitted...
```

If you enter instead the echo $COUNT command, then it prints the value of the COUNT variable.
```
[user@host ~]$ echo $COUNT
40
```

You can also use a variable to refer to a long file name for multiple commands.
```
[user@host ~]$ file1=/tmp/tmp.z9pXW0HqcC
[user@host ~]$ ls -l $file1
-rw-------. 1 student student 1452 Jan 22 14:39 /tmp/tmp.z9pXW0HqcC
[user@host ~]$ rm $file1
[user@host ~]$ ls -l $file1
total 0
```


In the following example, the echo command tries to expand the nonexistent variable COUNTx, but returns nothing. The command does not report any errors either.
```
[user@host ~]$ echo Repeat $COUNTx
Repeat
```


If any trailing characters are next to a variable name, then delimit the variable name with curly braces. In the following example, the echo command now expands the COUNT variable.
```
[user@host ~]$ echo Repeat ${COUNT}x
Repeat 40x
```


## Configure Bash with Shell Variables

Some shell variables are set when Bash starts. You can modify them to adjust the shell's behavior.

For example, the HISTFILE, HISTFILESIZE, and HISTTIMEFORMAT shell variables affect the shell history and the history command. The HISTFILE variable specifies which file to save the shell history to, and defaults to the ~/.bash_history file. The HISTFILESIZE variable specifies how many commands to save in that file from the history. The HISTTIMEFORMAT variable defines the time stamp format for every command in the history. This variable does not exist by default.

```
[user@host ~]$ history
...output omitted...
    6  ls /etc
    7  uptime
    8  ls -l
    9  date
   10  history
[user@host ~]$ HISTTIMEFORMAT="%F %T "
[user@host ~]$ history
...output omitted...
    6  2022-05-03 04:58:11 ls /etc
    7  2022-05-03 04:58:13 uptime
    8  2022-05-03 04:58:15 ls -l
    9  2022-05-03 04:58:16 date
   10  2022-05-03 04:58:18 history
   11  2022-05-03 04:59:10 HISTTIMEFORMAT="%F %T "
   12  2022-05-03 04:59:12 history
```



Another example is the PS1 variable, which controls the appearance of the shell prompt. If you change this value, then it changes the appearance of your shell prompt. Various special character expansions that the prompt supports are listed in the "PROMPTING" section of the bash(1) man page.

Because the value that the PS1 variable sets is a prompt, RedÂ Hat recommends ending the prompt with a trailing space. Also, whenever a variable value contains some form of space, including a space, a tab, or a return, the value must be enclosed in either single or double quotation marks. Unexpected results might occur if the quotation marks are omitted. The previous PS1 variable conforms to both the trailing space recommendation and the quotation marks rule.

```
[user@host ~]$ PS1="bash\$ "
bash$ PS1="[\u@\h \W]\$ "
[user@host ~]$
```

## Configure Programs with Environment Variables

The shell provides an environment for the programs that you run from that shell. Among other items, this environment includes information about the current working directory on the file system, the command-line options that are passed to the program, and the values of environment variables. The programs might use these environment variables to change their behavior or their default settings.

If a shell variable is not an environment variable, then only the shell can use it. However, if a shell variable is an environment variable, then the shell and any programs that run from that shell can use the variable.

* The HISTFILE, HISTFILESIZE, and PS1 variables from the previous section do not need to be exported as environment variables, because only the shell itself uses them, not the programs that you run from the shell.

You can assign any variable that is defined in the shell as an environment variable by marking it for export with the export command.
```
[user@host ~]$ EDITOR=vim
[user@host ~]$ export EDITOR
```

You can set and export a variable in one step:
```
[user@host ~]$ export EDITOR=vim
```

Another example is the LANG variable, which sets the locale encoding. This variable adjusts the preferred language for program output; the character set; the formatting of dates, numbers, and currency; and the sort order for programs. If it is set to en_US.UTF-8, then the locale uses US English with UTF-8 Unicode character encoding. If it is set, for example, to fr_FR.UTF-8, then it uses French UTF-8 Unicode encoding.

```
[user@host ~]$ date
Tue Jan 22 16:37:45 CST 2019
[user@host ~]$ export LANG=fr_FR.UTF-8
[user@host ~]$ date
mar. janv. 22 16:38:14 CST 2019
```

Another important environment variable is PATH. The PATH variable contains a list of colon-separated directories that contain programs:
```
[user@host ~]$ echo $PATH
/home/user/.local/bin:/home/user/bin:/usr/share/Modules/bin:/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin
```


You can append directories to your PATH variable. For example, perhaps you want to run some executable programs or scripts such as regular commands in the /home/user/sbin directory. You can append the /home/user/sbin directory to your PATH for the current session as follows:
```
[user@host ~]$ export PATH=${PATH}:/home/user/sbin
```

To list all the environment variables for a shell, run the env command:
```
[user@host ~]$ env
...output omitted...
LANG=en_US.UTF-8
HISTCONTROL=ignoredups
HOSTNAME=host.example.com
XDG_SESSION_ID=4
...output omitted...
```


The EDITOR environment variable specifies your default text editor for command-line programs. Many programs use the vi or vim editor if it is not specified, and you can override this preference:
```
[user@host ~]$ export EDITOR=nano
```


## Set Variables Automatically

When Bash starts, several text files run with shell commands that initialize the shell environment.

To set shell or environment variables automatically when your shell starts, you can edit these Bash startup scripts.

The exact scripts that run depend on whether the shell is interactive or non-interactive, and a login or non-login shell. A user directly enters commands into an interactive shell, whereas a non-interactive shell, such as a script, runs in the background without user intervention. A login shell is invoked when a user logs in locally via the terminal or remotely via the SSH protocol. A non-login shell is invoked from an existing session, such as to open a terminal from the GNOME GUI.

For interactive login shells, the /etc/profile and ~/.bash_profile files configure the Bash environment. The /etc/profile and ~/.bash_profile files also source the /etc/bashrc and ~/.bashrc files respectively. For interactive non-login shells, only the /etc/bashrc and ~/.bashrc files configure the Bash environment. Whereas the /etc/profile and /etc/bashrc files apply to the whole system, the ~/.bash_profile and ~/.bashrc files are user-specific. Non-interactive shells invoke any files that the BASH_ENV variable defines. This variable is not defined by default.

To create a variable that is available to all of your interactive shells, edit the ~/.bashrc file. To apply a variable only once after the user logs in, define it in the ~/.bash_profile file.

For example, to change the default editor when you log in via SSH, you can modify the EDITOR variable in your ~/.bash_profile file:
```
# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi

# User specific environment and startup programs
export EDITOR=nano
```

## Bash Aliases

Bash aliases are shortcuts to other Bash commands. For example, if you must often type a long command, then you can create a shorter alias to invoke it. You use the alias command to create aliases. 

```
[user@host ~]$ alias hello='echo "Hello, this is a long string."'
```

```
[user@host ~]$ hello
Hello, this is a long string.
```

## Unset and Unexport Variables and Aliases

To unset and unexport a variable, use the unset command:
```
[user@host ~]$ echo $file1
/tmp/tmp.z9pXW0HqcC
[user@host ~]$ unset file1
[user@host ~]$ echo $file1

[user@host ~]$
```

To unexport a variable without unsetting it, use the export -n command:
```
[user@host ~]$ export -n PS1
```

To unset an alias, use the unalias command:
```
[user@host ~]$ unalias hello
```





