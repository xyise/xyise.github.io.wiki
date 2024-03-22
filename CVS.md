# D
## diff briefly
```
cvs diff --brief .
```


# L
## Log

```
cvs log -N -S -w<username> -d">yyyymmdd"
```
e.g.
```
cvs log -N -S -wUSER -d">20240308"
```

# F
## Find changes
```
cvs -qn update
```
See [this](https://stackoverflow.com/questions/2075568/cvs-show-files-that-are-locally-changed)
