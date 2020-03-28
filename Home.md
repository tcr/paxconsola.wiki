# Opcodes of Pax Consola

Pax Consola support a Forth-like programming language PAX for writing game logic in. This Forth is built to compile to a small set of opcodes that can be cross-compiled to any platform. Here is the list:

```
1. PushLiteral(u16)
2. BranchTarget(block: u16)
3. JumpIf0(block: u16)
4. Call(method: u8)
5. Load8
6. Store8
7. ReturnPop
8. ReturnPush
9. Add
10. Nand
11. Metadata(String)
12. Load
13. Store
14. Exit
15. Drop
16. LoadTemp
17. StoreTemp
18. JumpAlways(u16)
```

In addition to this list of PAX opcodes you can also convert programs into an even smaller set, called MINIPAX:


```
1. PushLiteral(value: u16)
2. JumpIf0(addr: u16)
3. Call(method: u8)
4. Load8
5. Store8
6. Load
7. Store
8. ReturnPop
9. ReturnPush
10. Add
11. Nand
```

This subset emulates regular PAX opcodes using additional opcodes, and is intended for bootstrapping or emulation on devices which can benefit from a compressed opcode space.

In addition to the above list, if `main` is fully inlined, the `Call(method)` instruction can be omitted, bringing the total opcodes to 10.