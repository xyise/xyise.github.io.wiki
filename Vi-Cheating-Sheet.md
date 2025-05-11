
* `u`: undoes the last thing
* `U`: restores the current line
* `v` vs `<CON-v>`: visual mark

* line wrap: `:set nowrap` and `:set wrap`
* white spaces:
```
:set listchars=eol:¬,tab:>·,trail:␣,extends:>,precedes:<,space:␣
:set list
```

* copy: `yl` ((next) character), `yy` (line)
* cut: `dl` = `x` ((next) character), `dd` (line)

* paste from clipboard
```
:set paste
<SHIFT-INSERT>
:set nopaste
```

* navigation text: 
   * `i`, `j`, `k`, `l`
   * `gg` (start), `G` (end), `[number]G` (go)
   * `w` (next word), `b` (back/begin word), `e` (end of word)

* screen: `H`, `M`, `L`
* `v` / `V` for visual marking by character / line
* select all: `ggVG`

* search
   * case sensitive: `/pattern`
   * case insensitive: `/pattern\c`
   * whole word: `/\<yourword\>`, or /\v<yourword
   * next (`n`) and previous (`N`)

* replacement
   * `:%s/\<foo\>/bar/gc`: exact match (`\< \>`) foo, replaced by bar, globally (`g`) and interactively (`c`). 
   * `:%s/\<foo\>/bar/gci`: and case insensitive (`i`)

* line number: `set nu`