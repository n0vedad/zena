## compiler

### Fixed

- The checker reports a comparison of an inline value with `null`, such as
  `map.get(key) != null`, and suggests `if (let (true, value) = …)`. The
  compiler used to fail in code generation.
