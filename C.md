

# L
## Links

```
# Directory containing .so files
LIB_DIR = /home/abc/lib

# Find all .so files in LIB_DIR and convert them to -l flags
LIBS = $(shell find $(LIB_DIR) -name 'lib*.so' -exec basename {} .so \; | sed 's/^lib/ABC/; s/^/-l/')

# Compiler and flags
CXX = g++
CXXFLAGS = -Wall -g
LDFLAGS = -L$(LIB_DIR) $(LIBS)
```