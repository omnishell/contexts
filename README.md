```python
                                 /00                           /00
                                | 00                          | 00
  /0000000  /000000  /0000000  /000000    /000000  /00   /00 /000000   /0000000
 /00_____/ /00__  00| 00__  00|_  00_/   /00__  00|  00 /00/|_  00_/  /00_____/
| 00      | 00  \ 00| 00  \ 00  | 00    | 00000000 \  0000/   | 00   |  000000
| 00      | 00  | 00| 00  | 00  | 00 /00| 00_____/  >00  00   | 00 /00\____  00
|  0000000|  000000/| 00  | 00  |  0000/|  0000000 /00/\  00  |  0000//0000000/
 \_______/ \______/ |__/  |__/   \___/   \_______/|__/  \__/   \___/ |_______/
```

# About

`contexts` is the official shared contexts repository for the [Omni framework](https://github.com/omnishell/omni). It provides modular, lazy-loaded libraries of functions, types, and state encapsulated behind strict namespaces.

# Install

## Dependencies

- `bash`
- [Omni](../omni/README.md)

## Installation

```bash
omni providers install omni
omni contexts ls -p omni
omni contexts use <context> -p omni
```

For a local checkout:

```bash
omni providers set local-contexts --type local -d /path/to/contexts
omni contexts ls -p local-contexts
```

# Basic Usage

```bash
# List and inspect contexts
omni contexts ls
omni contexts get types

# Import a context or individual attribute
import list.* from types
```

# Docs

For more details, see [docs/](docs/) or execute `omni doc contexts`.
