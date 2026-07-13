# minishell

![Language](https://img.shields.io/badge/language-C-blue) ![Lib](https://img.shields.io/badge/lib-readline-yellow)

A functional UNIX shell in C. Reads a command line with `readline`, tokenizes it, builds a command table, expands variables, wires up pipes and redirections, and executes builtins or external binaries with correct exit codes — following `bash` behaviour.

## Architecture

```mermaid
flowchart LR
    A["readline<br/>prompt + history"] --> B["LEXER<br/>split into tokens:<br/>words · | · < > << >><br/>quote awareness"]
    B --> C["PARSER<br/>token list →<br/>command table<br/>(argv + redirections)"]
    C --> D["EXPANDER<br/>$VAR · $?<br/>quote removal<br/>'...' vs \"...\""]
    D --> E{EXECUTOR}
    E -- builtin --> F["cd · echo · pwd<br/>export · unset · env · exit"]
    E -- external --> G["fork + execve<br/>PATH resolution"]
    E -- pipeline --> H["pipe() chain<br/>one fork per command"]
    F & G & H --> I["wait & collect<br/>exit status → $?"]
    I --> A
    S["SIGNALS<br/>SIGINT: new prompt<br/>SIGQUIT: ignored<br/>(bash-like in children)"] -.-> A
    S -.-> I
```

Each stage is a separate module (`lexer/`, `parser/`, `expend/`, `exec/`, `signal/`) communicating through defined structures.

## Features

| Category | Supported |
|---|---|
| Prompt | `readline` with history |
| Quotes | `'single'` (literal) and `"double"` (expansion inside) |
| Expansion | `$VAR`, `$?` (last exit status) |
| Redirections | `<`, `>`, `>>`, `<<` heredoc with delimiter |
| Pipes | unlimited `cmd1 \| cmd2 \| …` pipelines |
| Builtins | `echo -n`, `cd`, `pwd`, `export`, `unset`, `env`, `exit` |
| Executables | PATH search, relative & absolute paths, 126/127 error codes |
| Signals | `Ctrl-C` fresh prompt, `Ctrl-D` exits, `Ctrl-\` ignored — bash semantics in parent and children |
| Exit codes | `$?` propagated across pipelines and builtins |

## Structure

```
minishell/
├── srcs/
│   ├── main.c            # REPL loop
│   ├── lexer/            # tokenization (quotes, operators)
│   ├── parser/           # command table construction
│   ├── expend/           # $ expansion & quote removal
│   ├── exec/
│   │   ├── builtin/      # the 7 builtins
│   │   ├── pipe_*.c      # pipeline plumbing
│   │   ├── redirections_*.c
│   │   └── exec_*.c      # path resolution, fork/execve
│   ├── shell/            # environment & session state
│   └── signal/           # sigaction setup
├── inc/
└── libft/
```

## Build & run

```bash
sudo apt install libreadline-dev
make
./minishell
```

```bash
minishell$ export WHO=world
minishell$ echo "hello $WHO" | tr a-z A-Z > out.txt
minishell$ cat < out.txt
HELLO WORLD
minishell$ echo $?
0
```
