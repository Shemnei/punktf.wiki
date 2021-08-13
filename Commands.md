# Command

The main command is `punktf`.

```
USAGE:
    punktf [OPTIONS] <SUBCOMMAND>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -s, --source <source>    [env: PUNKTF_SOURCE=]
```

# Subcommands

Available subcommands:
- `deploy`: Compiles and deploys the dotfiles
- `help`: Prints usage instructions

## Deploy

Used to deploy punktf profiles.

```
USAGE:
    punktf deploy [FLAGS] <profile>

ARGS:
    <profile>    

FLAGS:
    -d, --dry-run    
    -h, --help       Prints help information
    -V, --version    Prints version information
```

Example commands:
```sh
# deploy 'windows' profile
punktf deploy windows

# deploy (custom source folder)
punktf --source /home/demo/mydotfiles deploy windows
```