## compiler

### Fixed

- A `void` expression in a template literal is an error. The compiler
  stopped with "Index out of bounds".
- A template literal in generic code shows a value of a type parameter that
  is `void` as `<void>`. The compiler stopped with an internal error.
