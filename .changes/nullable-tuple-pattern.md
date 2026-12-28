## compiler

### Fixed

- `if (let (a, b) = x)` compiles for an `x` of type `(A, B) | null`, and does
  not match when `x` is null.
