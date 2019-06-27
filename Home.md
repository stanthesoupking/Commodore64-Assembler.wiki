# Commodore 64 Assembler Wiki
**Written for Version 0.2.0**

This project's primary aim is to make Commodore 64 development on a PC more streamlined. The end goal is a Basic assembler that can automate many tasks which make Commodore 64 development frustrating, such as: line number management and Commodore-unique PETSCII characters. 

## Usage
```
c64_assembler <input-file> <output-file>
```

#### For example
Compiling the example program, `counter.bas`, would require the following command:
```
c64_assembler counter.bas counter.prg
```

## How it works
The assembler currently works by applying two sets of manipulations on each line of the Basic source code:  

1. Macro Expansion - Expanding macros to their PETSCII equivalents. For example: `"{CLEAR}"` translates to the PETSCII code of `147`; clear the screen. A list of all the available macro expansions can be found [here](https://github.com/stanthesoupking/Commodore64-Assembler/wiki/Macro-Expansions).

2. Basic Keyword Tokenisation - Converts keywords to their tokenised versions so that the Commodore 64 can interpret the program code. For example: `"PRINT"` becomes `153`

3. Line Linkage - Lines can be linked using user defined tags which allows the assembler to number lines automatically. [Here is an example file](https://github.com/stanthesoupking/Commodore64-Assembler/blob/master/examples/counter.bas) that shows the line linkage system in action.