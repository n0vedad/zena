## compiler

### Fixed

- A tagged template that accepts `Box<i32>` takes a value whose type is a
  refinement of `i32`, such as the length of an array.
