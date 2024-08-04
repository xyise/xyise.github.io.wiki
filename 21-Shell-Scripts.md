# C
## C-Shell

* Fix arrow key issues (see [this](https://forums.freebsd.org/threads/my-terminal-returns-5a-5d-5b-5c-whenever-i-use-ctrl-arrow.52001/))
  ```
    bindkey '\e[3~'         delete-char
    bindkey '\e[1;5C'       forward-word
    bindkey '\e[1;5D'       backward-word
  ```

## CVS

* Dummy update: `cvs -qn update`
* Show brief diff: `cvs -q diff --brief`

# F

## find

* `find . -name [pattern]`: with relative path
* `find $PWD -name [pattern]`: with absolute path

# G

## grep

* `grep -FR pattern .`: `-R` (recursive), `-F` (fixed string, not regular expression)
* `grep -R pattern . | grep -vF .git`: To exclude (`-v`) and fixed pattern (`-F`)

# L

## ls

* `ls -l | grep ^d`: find directories