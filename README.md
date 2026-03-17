# x86 Lexical Analyzer

## Introduction

This project implements a simple lexical analyzer for x86 assembly code.
It reads assembly instructions, tokenizes them, and maps each token
to a symbol table with corresponding indices.

## Features

* Tokenization of x86 assembly instructions
* Symbol table construction using hashing
* Support for:

  * identifiers
  * constants (decimal / hex)
  * operators and delimiters
  * strings
* Output token stream with (table, address) format

## Input Example

```
CODE SEGMENT PUBLIC
MAIN PROC FAR
MSG BYTE 'Green'
```

## Output Example

```
(2,1)(2,2)(2,18)
(5,93)(2,3)(2,19)
```

## Design

### Tokenization

* Splits input into tokens based on delimiters
* Handles special symbols and string literals

### Symbol Table

* Uses hashing to map tokens
* Collision handled by linear probing

### Tables

* Predefined tables for instructions
* Dynamic tables for identifiers and constants

## How to Run

```
g++ main.cpp -o lexer
./lexer
```

## Skills Demonstrated

* Compiler design basics
* Data structures (hash table)
* String parsing
* File I/O handling
