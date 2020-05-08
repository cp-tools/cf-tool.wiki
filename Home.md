Welcome to **Codeforces Tool** - an open source tool written in `GO`, to help in
* fetching sample cases,
* testing solution against sample cases and
* submitting solutions to [CodeForces](https://codeforces.com) directly!

# Quick Start
Running command

```bash
cf --help
```

brings up the following information.
```reStructuredText
Usage:
  cf config
  cf gen    [-A]
  cf open   [<c> <p>]
  cf fetch  [<c> <p>]
  cf test   [[-i -e<e> | -C] -f<f>]
  cf submit [<c> <p> -f<f>]
  cf watch  [<c> <p> -s<cnt>]
  cf pull   [<c> <p>] -H<handle>
  cf upgrade

Options:
  -A, --all                   force the selection menu to appear
  -f, --file <f>              specify source file to test / submit [default: *.*]
  -i, --ignore-case           omit character-case differences in output
  -e, --ignore-exp <e>        omit float differences <= 1e-<e> [default: 10]
  -s, --submissions <cnt>     watch status of last <cnt> submissions [default: 0] 
  -H, --handle <handle>       cf handle (not email) of user  
  -C, --custom                run interactive session, with input from stdin
  -h, --help                  show this screen
  -v, --version               show cli version
```

Detailed explanation of these commands can be found in their respective wiki pages.

# FAQ
### How do I install and use this tool?
Place the compiled binary file in system `PATH`. Then you can run the tool from the terminal with command `cf`

### How is this different from xalanq/cf-tool?
Apart from a more polished UI and much better code structure, this tool has several major changes like
- Unification of redundant commands (`pull` and `clone`, `parse` and `race`).
- Addition of custom checkers (case insensitive, floating point difference, custom time limit).
- Active maintenance of the project.

### Where are the configuration files stored?

The configuration files are stored in the folder `cf`, created in the `$XDG_CONFIG_DIR` directory. The path to the directory containing these configuration files are:

| Operating System | Folder Path                            |
| ---------------- | -------------------------------------- |
| Darwin           | `$HOME/Library/Application Support/cf` |
| Windows          | `%AppData%/cf`                         |
| Linux            | `$HOME/.config/cf`                     |

If `$XDG_CONFIG_DIR` path can't be determined, the configurations will be saved in folder `$HOME/cf` folder.

### How do I enable tab completion in the terminal?

You can download the completion scripts (bash and zsh) provided along with every release. [Configure](https://stackoverflow.com/questions/45115260/where-to-put-bash-completion-scripts) it suitably according to your OS. Windows user might need to follow additional steps to first enable tab completion in the terminal.

Alternatively, you can try following instructions in [docopt_completion](https://github.com/Infinidat/infi.docopt_completion) to automatically add the completion scripts to the required system settings.

**Note:** If the man page changes upon subsequent release, you may have to reconfigure the tab completion.

