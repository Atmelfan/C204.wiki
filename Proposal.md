610tastic
# Step 1
Making the ALU and Decoder

## ALU:

### Character explanations: 

< > means available as intermediate. 

+address means instruction is 2 words. First word is the instruction, the second word is the address to be loaded into PC.

### Instructions:

_Add <a>, b_

Adds a to b

_Sub <a>, b_

Subtracts a from b

_Or <a>, b_

Logical or

_Not a, b_

Logical Not

_Xor a, b_

Logical Xor

_Micke <a>, b_

Copy a to b

_Jmp +address_

Jumps to specified address. (note: address is next word)

## DECODER:

Splits the instructions to different parts:
* B-adress: address to B-register (4 bit)
* A-adress: address to A-register (4 bit)
* Intermediate: 8 bit data.
* MUX-select: 1 bit select between A-register or intermediate data.
* OP: 4 bit OPERATION-code for ALU.


# Step 2

## REGISTER:

Add 16 registers (because the address is 4 bit) and it should have 2x8 reading-ports and one 8-bit writing-port. These are connected to the ALU’s A, B & C ports.  
 
# Step 3

Making the Fetchy, program memory

## FETCHY:

Fetchy has the function of reading program memory and passes to the decoder or the PC if it should jump. PC is a counter which is used to pass the address to the program memory.



