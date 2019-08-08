This contains a wishlist for upcoming versions of Ergo. This list is subject to change at any time.

## v0.10.*

### Language

- New string template syntax `` `This is text with {% expression %} and more text` ``
- Support for enumerated values, with proper typing and pattern matching support [#3](https://github.com/accordproject/ergo/issues/3)
- Expression sublanguage for modifying state [#143](https://github.com/accordproject/ergo/issues/143)

### Bug fixes

- `now` is no longer a magic variables (https://github.com/accordproject/ergo/issues/642)
- toString now properly format numeric values based on their types (https://github.com/accordproject/ergo/issues/575)
- constants are now properly imported and scoped, and can be accessed using an explicit namespace (https://github.com/accordproject/ergo/issues/465)

## v0.11.*

### Language

### Compiler

- Cleaner compiler driver, synced up with the Q*cert compiler driver for the backend code generation
- Switch to new JS backend with imperative intermediate language just ahead of code generation

### Build

- Always full build from source (remove generated `.js` artifacts from github)
- Switch to dune build system

### Testing

- New testing infrastructure:
  - run javascript (ES5/ES6/Cicero)
  - run reference eval (Coq/ocaml)
  - run java
  - compare and test they are all consistent

