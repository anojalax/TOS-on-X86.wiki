Welcome to the TOS-on-X86 wiki!
Source: http://tos.sfsu.edu/slides/06-debugging.pdf

Compile TOS with test cases enabled. 
cd ~/tos 
make tests 

Run the TOS Test Center (TTC) 
Make sure .bochsrc includes the line: 
com2: enabled=1, mode=socket, dev=localhost:8899 

Launch TTC with:  
java -jar ttc.jar 
Start (or re-start) Bochs  

TOS contains the binaries of a reference implementation. You can run 
a test case against the reference implementation to see what the 
output of the test case should look like. 
