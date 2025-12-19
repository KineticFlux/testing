
## Notes
- Processor = CPU, same thing
- Is the thing that **processes** instructions from [[Main Memory]]
- Holds the [[Program Counter]], its **assistant**
- Is constantly active
- Is constantly ready for the next instruction the [[Program Counter]] lines up for it
- Once it executes or **processes** something it tells the [[Program Counter]], **NEXT**
- Is a simple man, lives by simple rules
- **System:**
	1. Reads the instructions the [[Program Counter]] points at
	2. Interprets the instructions
	3. Does what it's told
	4. Tells [[Program Counter]], "Point to the next one"
- Only does a few operations
- Usually have to do with [[Main Memory]], the [[Register File]]
- and the [[Arithmetic Logic Unit]]
- **Operations:**
	- **Load**: Copy a byte from [[Main Memory]] into a register
		- usually overwrites the register, loads up a save game file
	- **Store**: Copy a byte from a register to somewhere in [[Main Memory]]
		- Seems like the opposite of **Load**
	- **Operate**: Copy the contents of two registers to the [[Arithmetic Logic Unit]]
		- do something with them
		- store that something in a register 
	- **Jump**: Extract a word from the instruction
		- Copy that word into the [[Program Counter]]
		- Overwrites the previous value

## Terms / Definitions
- 

## Questions / Confusion
- Why revolve around register file, ALU, and main memory?
- What's the benefit of a jump?
	- Why repeat a portion/entirety of an instruction?
- Would we ever go straight to main memory?
	- [[Direct Memory Access]]
- How often is the ALU running? Everytime we need new data?
	- Definition says it addresses values maybe that's why it works along side the register file
- Are things moving up the register file like a sequence, or is the register file front loaded, hits the ALU, then heads off to main memory?
- How is it that the hello program loads from Disk, when did it get there?
	- [[Direct Memory Access]]
- 

## Examples / Commands
```bash
# optional
```

**Running the *hello* program**:
- we start at the shell and start typing in the command to run the program
- as we press a key, the shell reads it into a register and then stores it in memory, passing through the processor
- once we hit enter, the computer says, "ah you're trying to run hello"
- it runs it from the disk, and copies the information to [[Main Memory]]
	- does not hit the processor thanks to [[Direct Memory Access]]
- that code and those instructions make their way to the processor
- where the processor starts working off the instructions it got from the hello code
- part of the instructions are to copy the bytes to the register file
- finally makes its way down to the screen
