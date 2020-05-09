*Codeforces Tool supports variable substitution in template scripts and template source files. Currently, only a fixed set of variables are supported, which have syntax `${variableName}`*

# Predefined Variables

The following variables are currently supported:

| Variable Name    | Description                                                  |
| ---------------- | ------------------------------------------------------------ |
| **${handle}**    | Username of currently logged in user session                 |
| **${date}**      | *DD-MM-YY* format of present date                            |
| **${time}**      | *HH:MM:SS* format of current (local) time                    |
|                  |                                                              |
| **${contest}**   | The contest id parsed from command arguments / folder path / URL |
| **${problem}**   | The problem id parsed from command arguments / folder path / URL |
| **${group}**     | The group id parsed from command arguments / folder path / URL |
| **${contClass}** | The class of the contest (contest / gym / group)             |
| **${file}**      | file you wish to test / submit                               |
| **${fileBase}**  | file (without extension) you wish to test / submit           |

<!--Add examples section here-->