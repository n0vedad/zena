## compiler

### Fixed

- A module-level `let` without a type annotation keeps its inferred type when
  a library that is checked later in the same import cycle imports it.
