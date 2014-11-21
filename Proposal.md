610tastic
Step 1
Making the ALU and Decoder
ALU
Character explanations: < > means available as intermediate. +address means instruction is 2 words. First word is the instruction, the second word is the address to be loaded into PC.
Instructions:
Add <a>, b
Adds a to b
Sub <a>, b
Subtracts a from b
Or <a>, b
Logical or
Not a, b
Logical Not
Xor a, b
Logical Xor
Micke <a>, b
Copy a to b
Jmp +address
Jumps to specified address. (note: address is next word)

DECODER
Splits the instructions to different parts:
•	B-adress: address to B-register (4 bit)
•	A-adress: address to A-register (4 bit)
•	Intermediate: 8 bit data.
•	MUX-select: 1 bit select between A-register or intermediate data.
•	OP: 4 bit OPERATION-code for ALU.


Step 2
Making the Register
Add 16 registers (because the address is 4 bit) and it should have 2x8 reading-ports and one 8-bit writing-port. These are connected to the ALU’s A, B & C ports.   
Step 3
Making the Fetchy, program memory
Add Fetchy and PC. 
Fetchy has the function of reading program memory and passes to the decoder or the PC if it should jump. PC is a counter which is used to pass the address to the program memory.



