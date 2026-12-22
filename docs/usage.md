# Omni Contexts (`contexts`)

# About

`contexts` is the official shared contexts repository (`https://github.com/omnishell/contexts.git`) for the [Omni Shell Framework](https://github.com/omnishell/omni).

In Omni, a **context** is a modular, lazy-loaded library of functions, types, and state encapsulated behind a strict namespace (`__<context>__` and `<context>.<attribute>`). Contexts allow environments, user shells, and tools to share reusable utilities and data structures without polluting the global shell environment.

## Repository Structure

```text
contexts/
├── README.md         # Documentation
└── contexts/         # Directory housing individual context definition files
```

---

# Install

## Via the Official `omni` Provider

Ensure the `omni` provider is installed, then activate any context from the provider:

```bash
omni providers install omni
omni contexts ls -p omni
omni contexts use <context_name> -p omni
```

## Local Provider Registration

To use a local checkout of this repository during development:

```bash
omni providers set local-contexts --type local -d /path/to/omni/contexts
omni contexts ls -p local-contexts
```

---

# Usage

## Managing Contexts with `omni contexts`

```bash
# List active contexts in the current environment
omni contexts ls

# List all contexts available across a specific provider (or all providers)
omni contexts ls -p omni
omni contexts ls -a

# Enable a context in the active (or specified) environment
omni contexts use <context> [-e|--env <env>] [-p|--provider <provider>]

# Inspect all methods/attributes defined by a context
omni contexts get <context> [-p|--provider <provider>]

# Print the implementation of a specific attribute/method in a context
omni contexts get <context> <attr> [-p|--provider <provider>]

# Disable/remove a context from an environment
omni contexts rm <context> [-e|--env <env>] [-p|--provider <provider>]
```

## Importing Contexts with `import`

When the builtin `import` tool is enabled (`omni tools use import`), you can load whole contexts or cherry-pick specific methods into your current shell or script:

```bash
# Import an entire context
import <context>
import <context> of <provider>

# Import a single function/attribute from a context
import <attr> from <context>
import <attr> from <context> in <provider>

# Import all functions under a sub-namespace using a wildcard
import <subnamespace>.* from <context>
```

### Example: Using Omni's Builtin `types` and `helper` Contexts

```bash
# Import list manipulation helpers from the `types` context
import list.* from types

my_items=("alpha" "beta")
list.append my_items "gamma"
list.reverse my_items
echo "${my_items[@]}"   # Output: gamma beta alpha
list.rm my_items "beta"
echo "${my_items[@]}"   # Output: gamma alpha
```

## Authoring a New Context

To add a new context `<name>` to this repository, create `contexts/<name>` following Omni's context conventions:

```bash
#!/usr/bin/env bash

# Optional initialization hook called when the context is loaded
function <name>.__init__() {
  :
}

# Context methods use `<name>.<method>()` naming
# Use `# @opt` and `# @flag` annotations for automatic tab-completion generation
function <name>.greet() { # @opt --user <username> # @flag --loud
  private user="world"
  private loud=false

  while [[ $# -gt 0 ]]; do
    case "$1" in
      --user) user="$2"; shift 2 ;;
      --loud) loud=true; shift ;;
      *) shift ;;
    esac
  done

  private msg="Hello, ${user}!"
  [[ "$loud" == true ]] && msg="${msg^^}"
  echo "$msg"
}

# Main context dispatcher
function __<name>__() {
  ! __is init <name> && __init <name>
  local cmd="${1}" && shift
  "<name>.${cmd}" "$@"
}
```
