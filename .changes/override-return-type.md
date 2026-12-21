## compiler

### Changed

- **Breaking:** An override whose return type is not assignable to the one it
  inherits is an error. A call through the base class used to trap on such a
  result.
