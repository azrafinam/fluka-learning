# 3. Linux Concepts Used by FLUKA

Only a small part of Linux is needed to start using FLUKA. These terms caused most of the initial confusion, so they are recorded here explicitly.

## Terminal

The terminal is the application window where commands are entered. Closing a terminal does not uninstall FLUKA.

## Shell

A shell reads commands and executes programs. Bash (`bash`) is a common shell on Ubuntu.

For example, when this is entered:

```bash
rfluka example
```

Bash finds `rfluka` using the `PATH` environment variable and starts it with `example` as an argument.

## Environment variables

An environment variable is a named value made available to programs running from a shell.

`PATH` is the important one here. Conceptually it looks like a list:

```text
PATH = directory1:directory2:directory3:...
```

When a command such as:

```bash
rfluka
```

is entered, the shell searches those directories for an executable named `rfluka`.

This is why a program can often be run simply as:

```bash
rfluka example
```

instead of:

```bash
/usr/local/fluka/bin/rfluka example
```

## `.bashrc`

`.bashrc` is a configuration file read by interactive Bash shells. It is commonly used to define aliases, functions, and environment variables.

Changing `.bashrc` is not the same thing as installing a program. It only changes how future Bash shells are configured.

## Why opening a new terminal can matter

An environment change made during installation or in a shell startup file may not be visible to an already-running shell. Starting a new terminal gives Bash a chance to load the updated environment.

## `sudo` and root

Some operations modify system directories such as `/usr/local`. Ordinary users normally cannot write there. `sudo` temporarily runs a command with administrator privileges.

For example:

```bash
sudo dpkg -i package.deb
```

The package installation therefore has permission to write the installed files under `/usr/local/fluka`.

## A useful mental model

```text
Terminal
   |
   v
Bash (shell)
   |
   +---- reads command
   |
   +---- searches PATH
   |
   v
FLUKA program
```

The terminal is the window, Bash is the command interpreter, `PATH` helps Bash find programs, and FLUKA is the program being executed.
