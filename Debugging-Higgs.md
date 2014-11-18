# Instruction Trace

You can log a trace of all executed IR instructions with the `--trace_instrs` command-line option. This slows down the program execution significantly, and so makes this approach unsuitable for long-running programs. It may be necessary to try and shorten your program to make it crash/fail faster.

# Using GNU Debugger (GDB)

To do this, Higgs must first be compiled with debug information. You can compile a debug binary with the `make debug` command from the source directory. It is then possible to run the debug executable with gdb.

# Print Statements

When all else fails, `print()` statements may be used to follow the execution flow. This does not always work, because the `print()` JavaScript function itself may disrupt the execution of your program by allocating data. Two low level IR instructions are available which can print without triggering the GC. These are `$ir_print_str()` and `$ir_print_ptr()`. The former can print JS strings, and the second one interprets values as pointers and prints them in hexadecimal notation.