## Binary data and source code

The code and graphic data of SMB3 is in a binary format to make it easier for the NES to process during game play. However when the developers were working on the game code, they did so while it was in text form.

To create the binary ROM data from the code in text form, also called source code, you use a tool called an assembler.

## Disassembling a ROM

In order for fans to be able to change the code of the game, rather than just swapping stock [[Level | level structure]] data for their own, the fans had to either get access to the original source code Nintendo used back in the day, or they would have to take the binary data of the ROM, figure out where the code and where the level and graphics data is and reverse engineer it.

## SMB3's disassembly

That means, that they needed to look at the binary data, deduce the individual code instructions and recreate the source code from that. This work has been done for SMB3 by a user called [[CaptainSouthbird | https://github.com/captainsouthbird/]]. They disassembled the binary ROM file of SMB3 and recreated the source code in a way, that re-assembles into the exact same ROM, giving fans the opportunity to change the code the same way a Nintendo developer would be able to back in the day. And they published it in a [[repository | https://github.com/captainsouthbird/smb3]] on GitHub.

## Working with the disassembly

The code and the level files are in plain text, so any text editor will let you make changes to the source code, as long as they are valid [[6502 assembly | https://codeburst.io/7c11fa6b9cb9]] code.

To transform the source code into the binary ROM format needed by the NES, you need a tool called an assembler. There are many different options. The most popular seems to be `nesasm.exe`, with the currently most feature-rich version being [[ClusterM/nesasm| https://github.com/ClusterM/nesasm]].

Running the assembler from your command line, for example like `nesasm.exe -l3 smb3.asm` will produce a ROM file, or show you errors in your code.

See also the [[Links]] page for NES development tutorials, among other links.
