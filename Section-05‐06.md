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








