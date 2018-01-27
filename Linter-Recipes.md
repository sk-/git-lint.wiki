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
  filter: "(?P<line>{lines}):(?P<column>\\d+)\\s+error\\s+(?P<message>.+)"
  installation: "npm install -g eslint"
```