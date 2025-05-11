
* `u`: undoes the last thing
* `U`: restores the current line
* `v` vs `<CON-v>`: visual mark

* line wrap: `:set nowrap` and `:set wrap`
* white spaces:
```
:set listchars=eol:¬,tab:>·,trail:␣,extends:>,precedes:<,space:␣
:set list
```
* paste from clipboard
```
:set paste
<SHIFT-INSERT>
:set nopaste
```



# Search

## case
* case sensitive `/pattern`
* case insensitive `/pattern\c`

## whole word
* whole word: `/\<yourword\>`, or /\v<yourword
* next (`n`) and previous (`N`)

# Replacement

`:%s/\<foo\>/bar/gc`: exact match (`\< \>`) foo, replaced by bar, globally (`g`) and interactively (`c`). 
`:%s/\<foo\>/bar/gci`: and case insensitive (`i`)

# Mark

* `v` for visual marking

# Line number
