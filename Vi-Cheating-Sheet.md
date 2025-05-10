# Mark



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
