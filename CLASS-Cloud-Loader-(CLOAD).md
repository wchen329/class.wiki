# CLASS Cloud Loader (CLOAD)
The second part of CLASS is of course, the Cloud Loader. CLOAD is used to make files and input bytes (like maybe your CPU instructions or input datasets) visible to the FPGA.

## Note About Building
The master branch has an experimental version of CLOAD which links into several libraries from the [OPAE-SDK](https://github.com/OPAE/OPAE-SDK) in order to support FPGA DMA. That being said, it will not build or run except for on Intel(R) DevCloud(TM), unless you build the OPAE-SDK(TM) and the MPF Intel(R) Building Block modules on your local Linux installation. If you want to start your implementation of DMA right now, you can start by working off the intel-training-modules dma-loopback example. Alternatively you can wait until the memory controller is finished.

The dumb-cload branch has a "dumb" version of CLOAD which is mostly used for testing off the DevCloud. It does not interface with FPGAs, and is currently available for those who want to test out how CLOAD is intended to work (except for FPGA connectivity, it is more or less feature complete).

To build either version, just type in `make bin/cload` in the repository root folder.

## Running CLOAD
To run CLOAD you can either navigate to bin and type ./cload, or you can run it directly with `./bin/cload`.

## Using CLOAD
Once you run CLOAD you will be greeted with an interactive prompt of two arrows (>>).
When CLOAD first runs, it creates a 64MB memory region (26-bits) for you which can be used to store program instructions or program data.
The memory region is zeroed out on startup.

To get help on commands, you can enter `.help`.

The first thing you'll probably want to do, is call `.rst`.

If you need memory, say like 512MB of addressing, you can expand your address space to 29-bits using .resize:
`.resize 29`

(and no, sorry, we don't support memory sizes that are not powers of two).

If you want to import a file into your address space starting at address 0x0, perhaps your program named program.bin, you can use the
.sr command:
`.sr -r program.bin 0x0`

Or maybe you want to do the opposite, pack bytes from address 0 to 100 into a file called random.dump:
`.sr -s random.dump 0x0,100`

You also might want to wait until the byte at address 0x200 to become the value 0x10:
`.wait 0x200 0x10 0`

You can also take a peek at the bytes at addresses 0 through 10 in memory:
`.mem 0:10`

(Tip: you can interrupt .wait using CTRL+C)

Or finally you might just want to exit:
`.exit`

Each of these calls are documented more in detail in online help(TM), accessible through the `.help` command.

### But this Looks Tedious!
When testing your AFU on DevCloud, it might just be that you will need to use a combination of these commands to (1) initalize memory, (2) feed the inputs, and (3) save the corresponding output to a file.

To make CLOAD less tedious to use, you can specify a plaintext file with the commands you want to invoke. For example, if we wanted
to run the ex.cload file inside the examples directory in the repository, we could launch cload as follows:

`./bin/cload -i example/ex.cload`

If you write a script no need to specify commands interactively anymore.

## Integrating CLOAD with your RTL
*Tentative*: We will be providing you with a memctrl.sv which serves as a memory controller that can fetch 64-byte blocks from the CLOAD host-FPGA shared address space. You will be able to connect your cache controllers to this mem_ctrl.sv.

## Misc: Pronunciation
So how does one exactly pronounce "CLOAD?"

One might say "see-load" but it's probably more fitting to pronounce it as "cuh-load", or "cloud." It might even be the official pronunciation(TM).