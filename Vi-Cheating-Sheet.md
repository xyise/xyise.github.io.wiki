
* `u`: undoes the last thing
* `U`: restores the current line
* `v` vs `<CON-v>`: visual mark

* line wrap: `:set nowrap` and `:set wrap`
* white spaces:
```
:set listchars=eol:¬,tab:>·,trail:␣,extends:>,precedes:<,space:␣
:set list
```
* insert: `i` (at), `a` (after), `A` (line end), `I` (non-whitespace line begin)

* copy: `yl` ((next) character), `yy` (line)
* cut: `dl` = `x` ((next) character), `dd` (line)
* paste: `p` (after), `P` (before)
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
   * `0` (line begin), `$` (line end), `_` = `^` (non-whitespace begin), 
   * `<CON-u/d>` (1/2 page backward / forward), `<CON-b/f>` (a page backward / forward), 
   * `<CON-o>` (older position), `<CON-i>` (newer position)

* screen: `H`, `M`, `L`
* `v` / `V` for visual marking by character / line
* select all: `ggVG`

* search
   * case sensitive: `/foo`
   * case insensitive: `/foo\c`
   * word: `/\<foo\>` (whole word), `/\<foo` (start with), `/foo\>` (end with)
   * line: `/^foo` (start with), `/foo$` (end with)
   * next (`n`) and previous (`N`)

* replacement
   * `:%s/\<foo\>/bar/gc`: exact match (`\< \>`) foo, replaced by bar, globally (`g`) and interactively (`c`). 
   * `:%s/\<foo\>/bar/gci`: and case insensitive (`i`)

* line number: `set nu`


* split: 
  * `:split` (horizontal), `:vsplit` (vertical), `<C-w i/j/k/l>` (move)
  * `<CON+w> <HL>` (horizontal to vertical), `<CON+w> <KJ>` (vertical to horizontal)
* tab: `:tabnew`
* files: `:e .` = `:Ex` (browse), `bro[wse] ol[dfiles][!]` (old files)

REMOTE? 

Tree (v8 +)
```
let g:netrw_banner = 0
let g:netrw_browse_split = 4
let g:netrw_winsize = 25
let g:netrw_altv = 1
let g:netrw_alto = 1

map <silent> <C-E> :Lexplore<CR>
```


# Extensions

* https://kien.github.io/ctrlp.vim/
