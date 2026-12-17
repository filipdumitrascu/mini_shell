# mini_shell

A Bash-like shell in C for Linux: it runs external commands, connects them with pipes and
operators, redirects their input and output, and handles variables and a few built-ins.

> The command-line parser (`util/parser`, built with flex and bison) was provided as starter code;
> command execution in `src/cmd.c`, `src/main.c` and `src/utils.c` is my implementation.

## Features

| Feature | Syntax | How it is implemented |
|---|---|---|
| External commands | `ls -l` | `fork` + `execvp`, the parent waits with `waitpid` |
| Pipes | `cat file \| grep x \| wc -l` | `pipe` + `dup2`, both sides run in their own process |
| Sequential | `cmd1 ; cmd2` | runs the second after the first ends |
| Parallel | `cmd1 & cmd2` | forks both, then waits for both |
| Conditional | `cmd1 && cmd2`, `cmd1 \|\| cmd2` | runs the second only if the first succeeds / fails |
| Input redirection | `< file` | `open` + `dup2` on stdin |
| Output redirection | `> file`, `>> file` | truncate or append, `dup2` on stdout |
| Error redirection | `2> file`, `2>> file`, `&> file` | `dup2` on stderr, or on both stdout and stderr |
| Environment variables | `NAME=value`, `$NAME` | `setenv` / `getenv`, expanded inside words |
| Built-ins | `cd`, `pwd`, `exit`, `quit` | run in the shell process itself, since a child could not change the shell's directory |

## Example

```
> mkdir demo ; cd demo ; pwd
/home/user/demo
> echo hello > a.txt && cat a.txt | wc -c
6
> NAME=world
> echo hello $NAME
hello world
> false || echo "first one failed"
first one failed
> exit
```

## Build and run

```bash
cd src
make
./mini-shell
```
