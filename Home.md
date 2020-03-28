Pax Consola is a programming environment for retro consoles that can target multiple consoles with a single configuration.

## Targets

Pax Consola targets classic 8-bit and 16-bit consoles, as well as a native WebAssembly target for developing in the browser.

* Browser (WebAssembly) &mdash; Playable
* Gameboy (z80-like) &mdash; Very slow
* Commodore 64 (6502-like) &mdash; Mostly broken

## Programming Basics

Pax Consola supports a Forth-like programming language "Pax" for writing game logic. It's a minimal AOT-compiled language that consists of a data stack, a return stack, and a memory-addressible space for variables.

1. `4 6 +` pushes the values `4` and `6` to the data stack. The function `+` is called immediately, which pops the top two values to the data stack, and pushes their sum. The data stack is now `10`.
2. `1 2 r> 3 + r<` pushes the values `1` and `2` to the data stack. We then pop the top of the data stack *to the return stack*. The return stack is an alternate stack that must always be reset by the end of a function. We then push the value `3` to the stack and perform `+`. The data stack is now `4`. We can finally pop the return stack, removing all items from it, and push the value to the data stack, which is now `4, 2`.
3. `variable myvar` declares a global 16-bit value `myvar`.
4. `: mydup myvar ! myvar @ myvar @ ;` declares a function "mydup" that writes the value at the top of the data stack to `myvar` using `!`. Then we loads the value using `@`, then load it again. This is equivalent to the built-in "dup" function.

Read more about Forth languages with [Easy Forth by Nick Morgan](https://skilldrick.github.io/easyforth/).

In this programming environment, you have access to functions that control the target game console. TODO: document `tiles`, `background`, and more.

## Opcodes

Pax language is built to compile to a small set of opcodes that can be cross-compiled to any platform. Here is the list:

```
1. PushLiteral(value: u16)
2. Load8
3. Store8
4. Load
5. Store
6. LoadTemp
7. StoreTemp
8. Drop
9. ReturnPop
10. ReturnPush
11. Add
12. Nand
13. BranchTarget(block: u16)
14. JumpAlways(u16)
15. JumpIf0(block: u16)
16. Call(function: u16)
```

In addition to this list of Pax opcodes you can also convert programs into an even smaller set, MiniPax:

```
1. PushLiteral(value: u16)
2. Load8
3. Store8
4. Load
5. Store
6. ReturnPop
7. ReturnPush
8. Add
9. Nand
10. JumpIf0(addr: u16)
11. Call(function: u16) *
```

<sub>* If `main` is fully inlined or invokes no functions, the `Call(function)` instruction can be omitted.</sub>

This subset emulates the full Pax opcode set using additional opcodes, and is intended for bootstrapping or emulation on devices which can benefit from compressed opcode space.
