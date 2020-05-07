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
```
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

Detailed explanation of these commands can be found in their respective wiki pages

# FAQ
### How do I install and use this tool?
Place the compiled binary file in system `PATH`. Then you can run the tool from the terminal with command `cf`

### How is this different from xalanq/cf-tool?
Apart from a more polished UI and much better code structure, this tool has several major changes like
- Unification of redundant commands (`pull` and `clone`, `parse` and `race`)
- Inclusion of custom checkers (case insensitive checker, floating point difference validator, custom time limit)
- Active maintainance of the project
