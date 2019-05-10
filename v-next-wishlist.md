This contains a wishlist for upcoming versions of Ergo. This list is subject to change at any time.

## v0.9.*

### Language

- Support for enums [#3](https://github.com/accordproject/ergo/issues/3)
- Support for array index [#561](https://github.com/accordproject/ergo/issues/561)
- Expression sublanguage for modifying state [#143](https://github.com/accordproject/ergo/issues/143)

### Compiler

- Cleaner compiler driver, synced up with the Q*cert compiler driver for the backend code generation
- Switch to new JS backend with imperative intermediate language just ahead of code generation

### Testing

- New testing infrastructure:
  - run javascript (ES5/ES6/Cicero)
  - run reference eval (Coq/ocaml)
  - run java
  - compare and test they are all consistent

### Build

- Always full build from source (remove generated `.js` artifacts from github)
- Switch to dune build system

## v0.10.*

### Language

- Template markup with Ergo expressions (revised Cicero parse?)
- 
