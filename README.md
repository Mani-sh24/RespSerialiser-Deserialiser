# Resp

A lightweight C++ implementation of the Redis Serialization Protocol (RESP) parser and serializer.

## Overview

This repository contains a minimal RESP implementation with support for the following Redis protocol data types:

- Simple Strings (`+...\r\n`)
- Errors (`-...\r\n`)
- Integers (`:...\r\n`)
- Bulk Strings (`$<length>\r\n...\r\n`)
- Arrays (`*<count>\r\n...`)
- Null values / nil (`$-1\r\n`)

The code is split into three files:

- `helpers.h` — shared types, structs, and function declarations
- `serialiser.cpp` — RESP serialization logic
- `deserialiser.cpp` — RESP parsing logic and debug printing

## Files

### `helpers.h`

Defines the `RespType` enum and `RespValue` struct used by both serializer and parser.

Public API includes:

- `string serialise(const RespValue &obj)`
- `pair<RespValue, int> parse_bulk_strings(string text, int pos)`
- `pair<RespValue, int> parse_string(string text, int pos)`
- `pair<RespValue, int> parse_simple_errors(string text, int pos)`
- `pair<RespValue, int> parse_integers(string text, int pos)`
- `pair<RespValue, int> parse_array(string text, int pos)`
- `pair<RespValue, int> prcoess_parser(string buffer, int offset)`
- `void print_value(const RespValue &val, int depth = 0)`

### `serialiser.cpp`

Implements `serialise()` that converts a `RespValue` object into a RESP-formatted string.

Supported serialization paths:

- `STRING` -> `+...\r\n`
- `BULK` -> `$<length>\r\n...\r\n`
- `ERROR` -> `-...\r\n`
- `INTEGER` -> `:<value>\r\n`
- `ARRAY` -> `*<count>\r\n` plus recursive serialization of elements
- `NIL` / `BULK_NULL` -> `$-1\r\n`

### `deserialiser.cpp`

Implements parsing functions and a `print_value()` helper for debugging.

The parser reads a RESP byte stream and returns a `RespValue` plus the number of bytes consumed.

Supported parsing paths:

- `+` -> simple string
- `-` -> simple error
- `:` -> integer
- `$` -> bulk string or null bulk string
- `*` -> array or null array

## Usage

This repository is designed as a small RESP library rather than a standalone application.

### Build

Compile the code with a C++ compiler such as `g++`:

```bash
g++ -std=c++17 -o resp_test serialiser.cpp deserialiser.cpp
```

If you want to build a test binary, add a `main()` implementation that uses `prcoess_parser()` and `serialise()`.

### Example

```cpp
#include "helpers.h"
#include "serialiser.cpp"
#include "deserialiser.cpp"

int main() {
    std::string input = "+OK\r\n";
    auto [value, size] = prcoess_parser(input, 0);
    print_value(value);
    std::string output = serialise(value);
    std::cout << output;
}
```

## Notes

- The parser returns `-1` when the input buffer is incomplete or invalid.
- `print_value()` prints nested arrays with indentation for debugging.
- The implementation currently uses `std::string` for all string data.
- The code contains a parser entrypoint named `prcoess_parser` in `deserialiser.cpp`.
