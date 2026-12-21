## compiler

### Fixed

- The checker reports indexing a value that may be null with a plain `[]`,
  and suggests `?[`. The compiler used to fail in code generation.
