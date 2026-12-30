## compiler

### Fixed

- A field in the header of a case class can implement a field of an
  interface: `class Person(name: String) implements Named`. The compiler
  stopped with "class Person does not implement interface method".
