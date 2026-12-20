# L22 compiler

A compiler, written in C++17, for **L22**: a small imperative language with function literals (`var f = (int x) -> int:`), pointers and strings, specified for the Compilers course at Instituto Superior Técnico (2022). It turns `.l22` source into x86 assembly, built on IST's Compiler Development Kit (CDK).

## What it does

```
source.l22 ──► scanner (flex) ──► parser (bison) ──► AST ──┬─► XML dump of the tree (debugging)
                                                           ├─► type checker
                                                           └─► code generator ──► x86 assembly ──► executable
```

- **Scanner and parser:** [`l22_scanner.l`](l22_scanner.l), [`l22_parser.y`](l22_parser.y). An LALR grammar with explicit precedence and associativity for every operator.
- **AST:** [`ast/`](ast) has one node class per construct: functions and calls, blocks, `if`/`elif`/`else`, `while` with `stop`/`again`, variable declarations, pointer indexing, address-of, stack allocation, `sizeof`, `input` and `write`/`writeln`.
- **Visitors** ([`targets/`](targets)): each pass walks the same tree.
  - [`type_checker`](targets/type_checker.cpp) infers and checks types: `int`, `double`, `text`, `void`, pointers and function types, with int-to-double promotion.
  - [`postfix_writer`](targets/postfix_writer.cpp) generates stack-machine code that CDK lowers to x86 assembly.
  - [`xml_writer`](targets/xml_writer.cpp) prints the tree for inspection.
- **Symbols and scopes:** [`symbol.h`](targets/symbol.h); modules can declare `public`, `use` and `foreign` symbols, so separately compiled units link together.

## Tests

[`auto-tests/`](auto-tests) holds 46 L22 programs, each with the expected XML tree and assembly. They cover expressions, control flow, functions, pointers and I/O.

## Build

Needs flex, bison, a C++17 compiler and the CDK libraries (from the course), installed under `$HOME/compiladores/root`. Edit `ROOT` in the [`Makefile`](Makefile) if they live elsewhere.

```sh
make        # builds the l22 compiler
```
