# Linux File Viewing and Text Analysis

## Overview

This project demonstrates the use of essential Linux command-line utilities for viewing, analyzing, and inspecting text and binary files. The lab focuses on understanding how Linux stores and displays file data using various built-in tools.

## Objectives

* Display file contents using Linux text-processing commands
* Examine files in normal and reverse order
* View file contents in octal format
* Analyze large configuration files
* Display specific sections of files
* Identify binary file types
* Extract readable text from executable files

## Commands Used

### Viewing File Contents

```bash
cat
cat -n
tac
```

### File Analysis

```bash
od
```

### Displaying Specific Lines

```bash
head
head -5
head -3

tail
tail -5
```

### File Identification

```bash
file
```

### Extracting Readable Strings

```bash
strings
strings | less
```

## Files Examined

### /etc/hosts

* Displayed file contents
* Added line numbers
* Viewed contents in reverse order
* Compared standard and reverse output

### /etc/services

* Viewed entire file
* Displayed first and last sections
* Analyzed output using head and tail

### /bin/nice

* Determined file type
* Examined binary file contents
* Extracted readable strings

## Key Concepts Learned

### cat vs tac

* `cat` displays a file from beginning to end.
* `tac` displays a file from end to beginning.

### head vs tail

* `head` displays the first lines of a file.
* `tail` displays the last lines of a file.

### Text Files vs Binary Files

Text files can be viewed directly using tools such as:

```bash
cat
head
tail
less
```

Binary files should be inspected using:

```bash
file
strings
```

## Skills Demonstrated

* Linux command-line proficiency
* File system navigation
* Text file analysis
* Binary file inspection
* System configuration file exploration
* Terminal session recording

## Outcome

I successfully used Linux file-viewing and analysis commands to inspect system configuration files, identify executable file types, and extract meaningful information from both text and binary files.
