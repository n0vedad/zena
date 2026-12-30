## compiler

### Fixed

- Arrays and maps can hold `void`: array literals, `growable<void>([])`,
  iteration, patterns, and reads and assignments with `[]`. The compiler
  stopped with an internal error.
