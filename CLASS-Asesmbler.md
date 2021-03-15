# CLASS Assembler

The first part of the CLASS system is the assembler.

## Building It
CLASS is built rather easily with no dependencies except the usual clib. It has only been tested on Linux.
To build it, just type `make class` in the repository root folder. To run it, navigate to the newly created "bin" directory and then
type `./class`:

Or you can just run it directly:

`
./bin/class
`

## Running It
Now that you've built CLASS, you can assemble basic machine code for the MIPS Core Instruction Set. A general run will look like this

`./bin/class -i sourcefile.s -o executable`

where
- `-i sourcefile.s` specifies the input assembly source code as "sourcefile.s"
- `-o executable` specifies the name of the output machine code as "executable"

Try running this with the input file as example/core_instructions.s

## Modifying It
Alright so you can now run CLASS as a MIPS assembler, but you probably don't want just MIPS.

