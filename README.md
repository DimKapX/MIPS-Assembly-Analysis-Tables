# MIPS-Assembly-Analysis-Manager
A MIPS assembly project implementing sparse array operations (read, create, display, combine). Built for the  QtSpim MIPS Simulator.


Files
A.s - Read 10 integers into Array A
B.s - Read array + create sparse representation
C.s/C.asm - Create sparse array and print positions
BC.asm - Parts B+C combined
E.asm - Full menu-driven program (main entry point)


Requirements
Download the appropriate installation QtSpim package based on your computer's operating system.


How to Run
1. Configure QtSpim Settings
   
Before loading any file, go to Simulator → Settings and apply the following:

MIPS tab:
✅ Accept Pseudo Instructions
☐ Bare Machine
☐ Enable Delayed Branches
☐ Enable Mapped IO
☐ Load Exception Handler

Run Parameters (Simulator → Run Parameters):
Set the start address to 0x00400000



2. Load and Run
   
Go to File → Load File and open E.asm
Click Run/Continue (F5)
Interact with the program via the console

Arrays have a fixed size of 10 elements
Sparse arrays store (position, value) pairs for non-zero elements only
