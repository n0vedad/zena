## compiler

### Fixed

- A call can leave out an argument whose default value depends on a type
  parameter of the function or of its class, such as
  `change: (value: T) => T = (value) => value`. The compiler stopped with
  "open call arg" or "closure pair type mismatch".
- `super(...)` can leave out an argument whose default value reads an
  earlier parameter.
