Welcome to the Ergo wiki!

This contains a wishlist for upcoming versions of Ergo. None of those mean any guarantee on features actually shipping with each version, and the list is subject to change at any time.

## v0.6.*

### Language

- (*WIP*) Overloaded operators [#375](https://github.com/accordproject/ergo/issues/375)
- Support for enums [#3](https://github.com/accordproject/ergo/issues/3)
- (*WIP*) Date&time support: more complete & aligned with public common/time.cto model [#483](https://github.com/accordproject/ergo/issues/483), [#345](https://github.com/accordproject/ergo/issues/345)
- Expression sublanguage for modifying state [#143](https://github.com/accordproject/ergo/issues/143)
- Revised dispatch, ready to replace Cicero engine dispatch

### Compiler

- Full Java backend (operating over JSON data)

### Tooling

- New testing infrastructure:
  - run javascript (ES5/ES6/Cicero)
  - run reference eval (Coq/ocaml)
  - run java
  - compare and test they are all consistent
- Chore & New built system:
  - Switch to Ocaml 4.07.1
  - Switch to Coq 8.8.2
  - Switch to dune build system
  - Always full build from source (remove generated `.js` artifacts from github)

### Bug fixes

- Long standing bug on inheritance hierarchy in JS runtime [#58](https://github.com/accordproject/ergo/issues/58)