# minishell

![Language](https://img.shields.io/badge/langage-C-blue) ![Lib](https://img.shields.io/badge/lib-readline-yellow)

Un shell UNIX fonctionnel en C. Lit une ligne de commande avec `readline`, la tokenize, construit une table de commandes, expanse les variables, branche pipes et redirections, puis exécute builtins ou binaires externes avec les bons codes de sortie — en suivant le comportement de `bash`.

## Architecture

```mermaid
flowchart LR
    A["readline<br/>prompt + historique"] --> B["LEXER<br/>découpe en tokens :<br/>mots · | · < > << >><br/>gestion des quotes"]
    B --> C["PARSER<br/>liste de tokens →<br/>table de commandes<br/>(argv + redirections)"]
    C --> D["EXPANDER<br/>$VAR · $?<br/>suppression des quotes<br/>'...' vs \"...\""]
    D --> E{EXECUTOR}
    E -- builtin --> F["cd · echo · pwd<br/>export · unset · env · exit"]
    E -- externe --> G["fork + execve<br/>résolution du PATH"]
    E -- pipeline --> H["chaîne de pipe()<br/>un fork par commande"]
    F & G & H --> I["wait & collecte<br/>code de sortie → $?"]
    I --> A
    S["SIGNAUX<br/>SIGINT : nouveau prompt<br/>SIGQUIT : ignoré<br/>(comportement bash dans les enfants)"] -.-> A
    S -.-> I
```

Chaque étape est un module séparé (`lexer/`, `parser/`, `expend/`, `exec/`, `signal/`) qui communique via des structures définies.

## Fonctionnalités

| Catégorie | Supporté |
|---|---|
| Prompt | `readline` avec historique |
| Quotes | `'simples'` (littéral) et `"doubles"` (expansion à l'intérieur) |
| Expansion | `$VAR`, `$?` (dernier code de sortie) |
| Redirections | `<`, `>`, `>>`, `<<` heredoc avec délimiteur |
| Pipes | pipelines `cmd1 \| cmd2 \| …` illimités |
| Builtins | `echo -n`, `cd`, `pwd`, `export`, `unset`, `env`, `exit` |
| Exécutables | recherche PATH, chemins relatifs & absolus, codes d'erreur 126/127 |
| Signaux | `Ctrl-C` nouveau prompt, `Ctrl-D` quitte, `Ctrl-\` ignoré — sémantique bash dans le parent et les enfants |
| Codes de sortie | `$?` propagé à travers pipelines et builtins |

## Structure

```
minishell/
├── srcs/
│   ├── main.c            # boucle REPL
│   ├── lexer/            # tokenization (quotes, opérateurs)
│   ├── parser/           # construction de la table de commandes
│   ├── expend/           # expansion des $ & suppression des quotes
│   ├── exec/
│   │   ├── builtin/      # les 7 builtins
│   │   ├── pipe_*.c      # plomberie des pipelines
│   │   ├── redirections_*.c
│   │   └── exec_*.c      # résolution de chemin, fork/execve
│   ├── shell/            # environnement & état de session
│   └── signal/           # configuration sigaction
├── inc/
└── libft/
```

## Compilation & lancement

```bash
sudo apt install libreadline-dev
make
./minishell
```

```bash
minishell$ export WHO=monde
minishell$ echo "salut $WHO" | tr a-z A-Z > out.txt
minishell$ cat < out.txt
SALUT MONDE
minishell$ echo $?
0
```
