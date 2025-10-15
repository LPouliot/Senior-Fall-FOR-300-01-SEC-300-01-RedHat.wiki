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










