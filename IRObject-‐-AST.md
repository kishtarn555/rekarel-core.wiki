An IRObject is an interface containing a Karel program after performing syntax analysis, contains the program [Abstract Syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree)

It has the following structure

```typescript
interface IRObject {
    /**
     * Represents the name of the compiler syntax. 
     */
    compiler: string,
    /**
     * The language that the compiler targeted
     */
    language: string,
    /**
     * List of packages to use
     */
    packages: [string, YYLoc][],
    /**
     * The main program AST
     */
    program: IRInstruction[],
    /**
     * The functions to include
     */
    functions: IRFunction[],
    /**
     * Flag that specifies if the function requiere Function prototypes to compile
     */
    requieresFunctionPrototypes: boolean,
    /**
     * Flag that specifies if a variable can be interpreted as a parameter-less call (e.g. ReKarel Pascal)
     */
    variablesCanBeFunctions: boolean
    /**
     * JISON Parser
     */
    yy: YY
}
```