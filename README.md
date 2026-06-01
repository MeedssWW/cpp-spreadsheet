# C++ Spreadsheet Engine

Spreadsheet Engine is a simplified spreadsheet core written in modern C++. It supports cells, text values, formulas, referenced cells, printable area calculation, and circular dependency validation.

The project is focused on internal application architecture rather than UI: it models how spreadsheet data is stored, parsed, evaluated, and printed.

## Features

- Stores cells by spreadsheet positions such as `A1`, `B2`, `AA10`.
- Supports plain text and escaped text.
- Supports formulas through an ANTLR-based parser.
- Tracks referenced cells used by formulas.
- Detects circular dependencies before applying changes.
- Calculates printable spreadsheet bounds.
- Prints values and formulas in table format.

## Tech Stack

- C++17 / C++20
- STL containers
- Smart pointers and polymorphism
- ANTLR grammar for formulas
- CMake
- Custom lightweight test runner

## Project Structure

```text
spreadsheet/
|-- CMakeLists.txt
|-- Formula.g4              # Formula grammar
|-- FormulaAST.*            # Formula AST
|-- formula.*               # Formula parsing and evaluation wrapper
|-- cell.*                  # Cell implementations
|-- sheet.*                 # Spreadsheet storage and dependency logic
|-- common.h                # Shared interfaces and types
|-- structures.cpp          # Position and size utilities
|-- test_runner_p.h         # Test helpers
`-- main.cpp                # Tests / executable entry point
```

## Build

```bash
cd spreadsheet
mkdir build
cd build
cmake ..
cmake --build .
```

ANTLR is required because formula parsing is based on `Formula.g4`.

## Usage Example

```cpp
auto sheet = CreateSheet();

sheet->SetCell(Position::FromString("A1"), "10");
sheet->SetCell(Position::FromString("B1"), "20");
sheet->SetCell(Position::FromString("C1"), "=A1+B1");

std::cout << sheet->GetCell(Position::FromString("C1"))->GetValue();
```

Expected value:

```text
30
```

## What This Project Demonstrates

- Spreadsheet-style coordinate parsing and formatting.
- Clean separation between cell storage, cell behavior, formula evaluation, and output.
- Use of polymorphism for different cell implementations.
- Dependency graph handling and circular dependency protection.
- Testing of edge cases around formulas, invalid positions, and printable size.

## Possible Improvements

- Split tests from `main.cpp` into a dedicated test target.
- Add GitHub Actions for CMake builds.
- Add more formula evaluation examples.
- Add sanitizer builds for memory and undefined behavior checks.
- Add a small CLI mode for interactive spreadsheet input.
