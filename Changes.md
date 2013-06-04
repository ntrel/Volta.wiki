# Planned/implemented changes
This is not a full list by any means. Just few examples to give an impression where the project is directed to.

## Memory management

Volt maintains D position that safe, reliable memory management with garbage collector support is a good default starting point. However, contrary to D, one of most important goals for Volt is to make sidestepping from those defaults as simple and convenient as possible with variety of tools to have a tight control of application memory management.

### Allocation hook

Volt already have a per thread local allocator delegate that handles all allocations made from a thread: see [here](https://github.com/VoltLang/Volta/blob/master/rt/src/object.v#L5) and [here](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2FVoltLang%2FVolta%2Fblob%2Fmaster%2Frt%2Fsrc%2Fvrt%2Fgc.v%23L30&sa=D&sntz=1&usg=AFQjCNFGwgUp_0kgLVheqGs57yKJhOgRNg). All automatic allocations, of course. It can be supplied from application code without and rt modifications.

### Syntax sugar

Inbuilt alloca support for arrays. Ability to supply custom allocator inline with built-in allocation primitives (new). Compiler attribute similar to @nogc proposed for D or some similar tool to enforce specific memory management pattern within some parts of the code.
Watt

Volt’s standard library, Watt, has a basic design goal to not make any hidden heap allocations on its own.

## RTTI

Volt TypeInfo's are designed to be small and unlike D doesn't hold onto all of the static functions of classes nor have TypeInfo’s of all of the fields of the types, and could be made smaller if needed with a compiler option --mini-rtti which would make a TypeInfo size on magnitude of several dozens of bytes somewhat limiting their capabilities.
Object file generation

All type qualifiers are mangled to preserve type system guarantees between binary boundaries. Strict rules are planned to determine what symbols may be exported from resulting binary, what needs to be emitted to object file and what has internal linkage. For example, templates are planned to have internal linkage by default and can be completely eliminated by compiler if needed, reducing possible binary bloat.
