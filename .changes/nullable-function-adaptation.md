## compiler

### Fixed

- A function value that can be null can be used where a nullable function type
  that returns an interface is expected, such as a `(() => Person) | null` as a
  `(() => Named) | null`.
