## compiler

### Fixed

- A record can have fields of type `void`, optional ones and those of
  generic code at a `void` type argument included. The compiler stopped with
  an internal error.
- A record pattern in a `match` can bind a field or element that is `void`.
- Two inline records with an optional field can be compared with `==`. The
  compiler stopped with "structural equality operand".
