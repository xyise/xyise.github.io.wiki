

# Debug

* In the debug console, `ctrl+[up arrow]` brings the cursor to the output area.
* From the output area, `ctrl+[down arrow]` brings back to the input area.
* Expand the most recent variable in the output section: with Vim plug-in, do `ctrl+[up arrow]` + `G` + `[enter]`.

![image](https://github.com/xyise/xyise.github.io/assets/37038999/7bca78c7-4281-4a98-8463-07fdaf81d447)


# Vim plug in

* turn off some vim handles

For example, add the following to `settings.json`
```
    "vim.handleKeys": {
        "<C-b>": false,
        "<C-c>": false,
        "<C-j>": false,
        "<C-v>": false
    }
```


| key    | what vim does | alternative |
| ----------- | ----------- | -- |
| `C-b`       | backward by one page | `C-u` twice       |
| `C-c`, `C-v`   | exit insert mode, visual block        | not really needed |
| `C-j` | add a line break | `<Enter>` |


* wrap and `j' and `k':
```
"vim.normalModeKeyBindingsNonRecursive": [
    {
        "before": ["j"],
        "after": ["g", "j"]
    },
    {
        "before": ["k"],
        "after": ["g", "k"]
    }
]
```