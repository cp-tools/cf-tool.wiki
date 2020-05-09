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
  cf open   [<info>...]
  cf fetch  [<info>...]
  cf test   [[-i -e<e> -t<t>] | -C] [-f<f>]
  cf submit [<info>... -f<f>]
  cf watch  [<info>... -s<cnt>]
  cf pull   [<info>...] -H<handle>
  cf upgrade

Options:
  -A, --all                   force the selection menu to appear
  -f, --file <f>              specify source file to test / submit [default: *.*]
  -i, --ignore-case           omit character-case differences in output
  -e, --ignore-exp <e>        omit float differences <= 1e-<e> [default: 10]
  -t, --time-limit <t>        set time limit (secs) for each test case [default: 2] 
  -s, --submissions <cnt>     watch status of last <cnt> submissions [default: 0] 
  -H, --handle <handle>       cf handle (not email) of reqd user  
  -C, --custom                run interactive session, with input from stdin
  -h, --help                  show this screen
  -v, --version               show cli version
```

Detailed explanation of these commands can be found in their respective wiki pages.
