
¡Welcome to the @ReKarel/Core wiki!

ReKarel/Core is a typescript package that enables the usage of ReKarel. You may use it to include ReKarel into an IDE, package, or even create your own ReKarel compatible language.

This library includes a Compiler for both ReKarel Java and ReKarel Pascal, and a interpreter (virtual machine) to run the code. As well as a compilers


The library can be seen in two parts. The compiler and the VM.

# Compiler

First let's check the compiler:

![ReKarelCore drawio](https://github.com/user-attachments/assets/e1b94421-1cdb-405f-babf-8bede370223f)



ReKarel works on the Karel Virtual Machine, which can run a small instruction set to perform the instructions.



## compile(code, exportDebug?)

This function takes either a java source code or a pascal source code and generates the program for the VM, it may also generate extra data about the program.

Arguments
* `code`: string
* `exportDebug`: boolean - (optional, default false). If false, DebugData will be null.

Returns
* [program, DebugData] - A pair containing both the array of instructions for the VM and extra data about the program, useful for debuging it.

Throws
* If the source code is not valid, it throws an compiler error

### Example 

```javascript
compile("class program { program() { move(); }}", false)
```

```javascript
[
 [["LINE",0,28],["WORLDWALLS"],["ORIENTATION"],["MASK"],["AND"],["NOT"],["EZ","WALL"],["FORWARD"],["LINE",0,0],["HALT"]],
 null
]

```

## detectLanguage(code)

This functions detects the language using the first token ("iniciar-programa"/"usa" or "class"/"import")

Arguments
* `code`: string - The source code to analyze 

Returns
* "java" | "pascal" | "unknown" - A string with the identified language, if it cannot identify a valid syntax, it returns "unknown"

### Example

```javascript
detectLanguage("class") // returns 'java'
detectLanguage("inicia-ejecucion") // returns 'pascal'
detectLanguage("Random string") // returns 'unknown'
detectLanguage("/* comment */ import") // returns 'java'
detectLanguage("{ comment } usa") // returns 'pascal'
```

## javaCompiler(code, exportDebug?)

This function takes a java source code and generates the program for the VM, it may also generate extra data about the program.

Arguments
* `code`: string
* `exportDebug`: boolean - (optional, default false). If false, DebugData will be null.

Returns
* [program, DebugData] - A pair containing both the array of instructions for the VM and extra data about the program, useful for debuging it.

Throws
* If the source code is not valid, it throws an compiler error

## pascalCompiler(code, exportDebug?)

This function takes a pascal source code and generates the program for the VM, it may also generate extra data about the program.

Arguments
* `code`: string
* `exportDebug`: boolean - (optional, default false). If false, DebugData will be null.

Returns
* [program, DebugData] - A pair containing both the array of instructions for the VM and extra data about the program, useful for debuging it.

Throws
* If the source code is not valid, it throws an compiler error
