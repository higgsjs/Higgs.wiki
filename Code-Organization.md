This page describes the organization of the [/source](https://github.com/maximecb/Higgs/tree/master/source) directory.

# /source/parser

This directory contains the source code of the lexer and parser and related tests. Both are written from scratch without the help of lexer/parser generators (e.g.: lex and yacc).

# /source/runtime

vm.d defines the VM class and other structures, such as value/type pairs at the core of the Higgs virtual machine.

runtime.js contains the self-hosted runtime primitives, written in extended JavaScript. The semantics of arithmetic and logical operators are defined in this file.

# /source/jit

Implementation of the lazy incremental Higgs JIT and x86 machine code generation.

# /source/tests

Unit tests meant to ensure that Higgs produces the expected results. We are always adding new tests in this directory. Tests relating to custom libraries should go under /source/tests/lib.

# /source/benchmarks

Benchmarks used to test the performance and proper functioning of Higgs.