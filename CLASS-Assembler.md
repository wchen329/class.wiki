# CLASS Assembler

The first part of the CLASS system is the assembler.

## Building It
CLASS is built rather easily with no dependencies except the usual clib. It has only been tested on Linux.
To build it, just type `make bin/class` in the repository root folder. To run it, navigate to the newly created "bin" directory and then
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
Alright so you can now run CLASS as a MIPS assembler, but you probably don't want just MIPS. The good thing though is that most of you have RISC-like instruction sets, so a MIPS ISA assembler might get you rather darn close to your final custom ISA.

Now to bridge the cap between MIPS and your custom ISA, you will primarily modify the following files
* mips.cpp
* mips.h

It is recommended you do **not** modify any other file, since I might push bug fixes or enhancements to the general text processor or symbols table system used for the assembler. I will not push updates to mips.cpp or mips.h. If you encounter bugs, please make an issue ticket on GitHub and I'll push the bug fixes to everyone using CLASS.

The sole exception is shell.cpp, but *only* to change the instantiation of MIPS_32 at line 173 to a different ISA class. Be careful of changing anything else.

### A Quick Tour
The important part of mips.cpp is the mBW::assemble(...) member function of the MIPS_32 ISA class.
This function creates a single mBW as the output. An mBW is a typedef of shared_ptr for a generic **b**it**w**ord (defined in primitives.h). 

There are three flavors of bitword: BW_64, BW_32, and BW_16 (corresponding to length). MIPS_32 implements 32-bit instruction words, so it sends back a BW_32.

Also, UPStrings are typedefs of std::string. Arg_Vecs are typedefs of std::vector<std::string>. These are defined in `priscas_global.h.`

The assembly function takes in three arguments. These are (1) the current line to assemble with junk such as comments, whitespace, tabs, newlines, label declarations, and separators cut out; (2) baseAddress, which is the PC value corresponding to the instruction being assembled; and (3) a reference to the global symbols table, which contains mapping from labels to PCs (and vice-versa).

For example, if the input assembly instruction was the string `addi $s0, $s0, 5` then args would be organized:
{"addi", "$s0", $s0", "5"} (it's a typedef of an std::vector).

The following describes the assembler at a high level (you might need to refer to your MIPS greencard from 552 to remember the exact fields):
* Look at mnemonic (args[0]). Assign opcode field and funct field.
* Look at (args[1]). Depending on the instruction, that can be a label/immediate to encode, or a register field to encode.
* Look at (args[2]). This can again be a register field to encode, or the immediates for store instructions, for example.
* Look at (args[3]). This can be an immediate, including for branch instructions, or a third register argument (rt) for R-format instructions.

Once the program has converted each of the arguments into the corresponding bitfields, the function uses generic_mips32_encode to pack the binary values into a compact 32-bit instruction word.

### Endian
I noticed a lot of your teams opted to use Little Endian for your ISA. That is fine, but you will need to switch CLASS to output little endian. To do so, go to `mips.h`, find the class definition for MIPS_32, and change `virtual ISA_Attrib::endian get_endian() { return ISA_Attrib::CPU_BIG_ENDIAN; }` to `virtual ISA_Attrib::endian get_endian() { return ISA_Attrib::CPU_LITTLE_ENDIAN; }.`

### Other Questions or Suggestions?
Feel free to send a message over E-mail or Teams.

Have fun!
