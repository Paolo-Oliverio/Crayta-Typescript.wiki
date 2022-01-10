### Description
Macros could increase your productivity in many different and creative ways.

Main Macros system is based on [[babel-plugin-macros|https://github.com/kentcdodds/babel-plugin-macros]] and differently from preprocessing it's totally typesafe(the presence of type definitions is not guaranteed for external macros you install manually.

[[awesome-babel-macros|https://github.com/jgierer12/awesome-babel-macros]] is a list of macros you can install in main directory of Crayta-Typescript via npm.

Crayta-Typescript comes with few example macros to develop your own
[calculate-macro](../../blob/main/Macros/calculate.macro.js) is one of this macros. It precalculates whatever you pass it as argument to show just the result in the final code.

### Preinstalled external macros 
TODO as many of the actually installed macros will be removed and should be installed on user demand

### How to use macros
To use a macro in the Crayta-Typescript/Macros you should first include it.
You can use the shortcut "#/" as an alias for the Crayta-Typescript/Macros directory in your includes.

As an example [calculate-macro](../../blob/main/Macros/calculate.macro.js) is used like a normal function call declared in its supporting [.d.ts file](../../blob/main/Macros/calculate.macro.d.ts)
```typescript
include calculate from "#/calculate.macro"
let c = calculate(100 + 100)
```
get converted in lua to 
```lua
local c = 200
```

