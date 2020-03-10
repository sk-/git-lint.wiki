Recipes to add new linters to your configuration file. Remember to copy and edit the configuration file `.gitlint.yaml` in the root of your repo.

# [ESLint](https://eslint.org/)
Kudos to [@JHSaunders](https://github.com/JHSaunders)
```yaml
# Sample output:
#  37:1   error  Expected indentation of 2 spaces but found 0  indent
eslint:
  extensions:
  - .js
  command: eslint
  filter: "\\s+(?P<line>{lines}):(?P<column>\\d+)\\s+error\\s+(?P<message>.+)"
  installation: "npm install -g eslint"
```

# [LintR](https://github.com/jimhester/lintr)
Kudos to [@freedryk](https://github.com/freedryk)
```yaml
lintr:
  extensions:
  - .R
  command: R
  arguments:
  - "--slave"
  - "--no-save"
  - "--no-restore"
  - "-e"
  - "suppressPackageStartupMessages(library(lintr));lint(commandArgs(TRUE))"
  - "--args"
  filter: "^{filename}:(?P<line>{lines}):((?P<column>\\d+):)? (?P<severity>.+): (?P<message>.+)$"
  installation: "Install package 'lintr' within R"
```