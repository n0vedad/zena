## compiler

### Fixed

- A field initializer can call an earlier field that holds a function,
  as in `made: i32 = this.make();`.
- The checker reports a field initializer that uses `this` for anything
  but an earlier field: a method, a getter, `this` itself, or a closure
  that captures it. The compiler used to fail later, without a place in the
  source.
