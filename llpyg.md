# llpyg

llpyg aims to be a tool for automatically generating [LLGo](https://github.com/xgo-dev/llgo) bindings for Python libraries, enhancing the experience of integrating LLGo with Python.

With llpyg, you point the tool at a Python library, and it produces a Go package that LLGo can compile and link against the real Python library. You can then call that library from LLGo code as if it were a native Go package, without writing the binding layer by hand.

## Why llpyg

Python has a huge ecosystem (numerical computing, machine learning, data processing and more). LLGo can call into it through the Python C API, but hand-writing bindings for every function, class and method is tedious and error-prone. llpyg automates that work:

- Inspects a Python library and collects its public modules, functions, classes and methods.
- Maps Python signatures and docstrings to Go declarations that LLGo understands.
- Writes out a ready-to-use Go module, so you can import it right away.

## Prerequisites

- [LLGo](https://github.com/xgo-dev/llgo) installed and working.
- A Python 3 installation, with the library you want to bind already installed (for example via `pip install numpy`).

## Installation

```sh
go install github.com/goplus/llpyg@latest
```

Check that it is available:

```sh
llpyg -h
```

## Quick Start

Generate bindings for a Python library by passing its name:

```sh
llpyg numpy
```

This creates a Go module for the library in the current directory. Use the options below to control where the output goes and how deep llpyg walks into the library.

### Command line

```sh
llpyg [-o output_dir] [-mod module_name] [-d depth] pythonLib
```

| Option | Description |
| --- | --- |
| `-o` | Directory the generated Go module is written to. |
| `-mod` | Go module path of the generated package. |
| `-d` | How deep to descend into the library's submodules. |
| `pythonLib` | Name of the Python library to generate bindings for. |

Run `llpyg -h` for the authoritative list of options in your installed version.

## Using the generated bindings

The generated package is an ordinary Go package, so you import it and call it from LLGo code:

```go
package main

import (
	"github.com/goplus/lib/py"
	"github.com/goplus/lib/py/std"

	"example.com/bindings/numpy"
)

func main() {
	arr := numpy.Arange(py.Long(0), py.Long(10))
	std.Print(arr)
}
```

Build and run it with LLGo:

```sh
llgo run .
```

LLGo links against your system Python, so make sure the interpreter and the target library are discoverable at build time and at run time.

## How it works

1. llpyg loads the target Python library and walks its public API up to the requested depth.
2. For each module, it extracts function and class signatures along with their documentation.
3. It converts them into Go declarations built on LLGo's Python support (`github.com/goplus/lib/py`), where Python objects are represented as `*py.Object`.
4. It writes the result as a Go module, which can be committed, versioned and imported like any other dependency.

Because the generated code only describes how to reach the real library, behavior always comes from the Python library you have installed.

## Relationship to llcppg

llpyg is the Python counterpart of [llcppg](https://github.com/goplus/llcppg), which generates LLGo bindings for C/C++ libraries. They share the same goal: make it painless to bring an existing ecosystem into LLGo. Use llcppg for C/C++ libraries and llpyg for Python libraries.

## Contributing

Issues and pull requests are welcome. If a Python library produces a binding that does not compile or behaves oddly, please open an issue with the library name and version, your Python version, and the llpyg command you ran.
