# Chapter 5.  Create, View, and Edit Text Files

## Standard Input, Standard Output, and Standard Error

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











