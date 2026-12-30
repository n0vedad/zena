## compiler

### Fixed

- A program compiled with a warm `.zir` cache could keep what an imported
  library declared before an edit: a default argument, an enum's value,
  the condition of a refinement type, a contract clause that an
  implementation inherits. An edit to a class's members could stop the
  build with `zir unsupported`. Such an edit now lowers the importers again.
  An edit inside a function body still leaves their cache entries in use.
- A `.zir` file no longer holds the ids of nodes and symbols, which another
  compile can give to other declarations.
