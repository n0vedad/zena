## compiler

### Changed

- **Breaking:** A closure or function no longer sees a `var` of the code
  around it as narrowed. It may run after the `var` was assigned
  something else, and then trapped on null. Test the `var` in the closure, or
  copy it to a `let` first.
