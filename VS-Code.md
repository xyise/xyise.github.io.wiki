

# Debug

* In the debug console, `ctrl+[up arrow]` brings the cursor to the output area.
* From the output area, `ctrl+[down arrow]` brings back to the input area.
* Expand the most recent variable in the output section: with Vim plug-in, do `ctrl+[up arrow]` + `G` + `[enter]`.

![image](https://github.com/xyise/xyise.github.io/assets/37038999/7bca78c7-4281-4a98-8463-07fdaf81d447)


# Vim plug in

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