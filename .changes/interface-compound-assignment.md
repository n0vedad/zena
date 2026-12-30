## compiler

### Fixed

- `counter.count += 1` works where `counter` is of an interface type. The
  compiler stopped with "interface compound member assign".
