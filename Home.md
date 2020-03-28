## Opcodes

Pax Consola support a Forth-like programming language "Pax" for writing game logic in. This Forth is built to compile to a small set of opcodes that can be cross-compiled to any platform. Here is the list:

```
1. PushLiteral(u16)
2. BranchTarget(block: u16)
3. Load8
4. Store8
5. ReturnPop
6. ReturnPush
7. Add
8. Nand
9. Metadata(String)
10. Load
11. Store
12. Exit
13. Drop
14. LoadTemp
15. StoreTemp
16. JumpAlways(u16)
17. JumpIf0(block: u16)
18. Call(method: u8)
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
11. Call(function: u8) *
```

<small>* If `main` is fully inlined or invokes no functions, the `Call(function)` instruction can be omitted.</small>

This subset emulates the full Pax opcode set using additional opcodes, and is intended for bootstrapping or emulation on devices which can benefit from compressed opcode space.
