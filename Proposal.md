A basic microprocessor.

# Step I
Making the ALU and Decoder

## ALU:

###Inputs/outputs:
* A = A operand input (8 bit)
* B = B operand input (8 bit)
* C = Result output (8 bit)
* OP = operation input (4 bit)

### Character explanations: 
[ ] means available as intermediate. 

+address means instruction is 2 words. First word is the instruction, the second word is the address to be loaded into PC.

### Instruction format:
Each instruction is 16bit wide.
1 instruction = iiii-eeee-aaaa-bbbb (16 bit)

i = operation bit,
e = intermediate high bit,
a = A address bit,
b = B address bit,


### Instructions:
_Add [a], b_

b + a -> b
Adds a to b

_Sub [a], b_

b - a -> b
Subtracts a from b

_Or [a], b_

b | a -> b
Logical or

_Not a, b_

a' -> b
Logical Not

_Xor a, b_

b ^ a -> b
Logical Xor

_Micke [a], b_

a -> b
Copy a to b

_Jmp +address_

Jumps to specified address. (note: address is next word)

_Sixten a, b_

(cos a)^2 + (sin a)^2 -> b

## DECODER:
Splits the instructions to different parts:
* B-adress: address to B-register (4 bit)
* A-adress: address to A-register (4 bit)
* Intermediate: 8 bit data.
* MUX-select: 1 bit select between A-register or intermediate data.
* OP: 4 bit OPERATION-code for ALU.


# Step II

## REGISTER:
Add 16 registers (because the address is 4 bit) and it should have 2x8 reading-ports and one 8-bit writing-port. These are connected to the ALU’s A, B & C ports.  
 
# Step III
Making the Fetchy, program memory

## FETCHY:
Fetchy has the function of reading program memory and passes to the decoder or the PC if it should jump. PC is a counter which is used to pass the address to the program memory.


