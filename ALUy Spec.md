8bit alu

# Inputs
- A[8..0]: A operand input
- B[8..0]: B operand input
- op[8..0]: Operation input
- carry_in: Carry input

# Outputs
- C[8..0]: Operation result
- carry_out: Carry output

# Operations
**NOP, no operation**

Does nothing. It should not write anything to C.

**MOV, copy A**

Copies A to C