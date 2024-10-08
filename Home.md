
¡Welcome to the @ReKarel/Core wiki!

ReKarel/Core is a typescript package that enables the usage of ReKarel. You may use it to include ReKarel into an IDE, package, or even create your own ReKarel compatible language.

This library includes a Compiler for both ReKarel Java and ReKarel Pascal, and a interpreter (virtual machine) to run the code. As well as a compilers


The library can be seen in two parts. The compiler and the VM.

# Compiler

First let's check the compiler:

![ReKarelCore drawio](https://github.com/user-attachments/assets/e1b94421-1cdb-405f-babf-8bede370223f)



ReKarel works on the Karel Virtual Machine, which can run a small instruction set to perform the instructions.



## Compile

This function takes a source code and generates

Arguments
* code: string
* export: boolean (default false). If true, it returns a DebugData object containing extra information about the program

