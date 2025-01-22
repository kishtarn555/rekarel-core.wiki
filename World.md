This class holds the data of a World.

# Constructor

* `constructor (w:number, h:number)`
  * `w: number`: Width of the world
  * `h: number`: Height of the world

# Fields

* `h`:number **@readonly** - Height of the world
* `w`:number **@readonly** - Height of the world
* `runtime`:[Runtime](Runtime) **@readonly** - Runtime that this world interacts with.
* `maxInstructions`:number - Maximum number of instructions that a program can execute.
   * **@throws** - If modified while the runtime is not clean
* `maxMove`: number - Maximum number of moves that a program can execute.
   * **@throws** - If modified while the runtime is not clean
* `maxTurnLeft`: number - Maximum number of turn left that a program can execute.
   * **@throws** - If modified while the runtime is not clean
* `maxPickBuzzer`: number - Maximum number of pick buzzer that a program can execute.
   * **@throws** - If modified while the runtime is not clean