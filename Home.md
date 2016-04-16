## From Scala to C with Safe I/Os

This will add support for the following features:
 - [ ] Basic ASCII character & string literal -- no manipulation of string at this stage.
 - [ ] Facility to manually define C code implementation for a given Scala function.
 - [ ] Improve translation of identifiers in C -- avoiding generated postfixes (e.g. `$0`) for functions and types at least in order to use them in manual C implementation; this means we have to check for uniques of names in the Scala code at least.
 - [ ] Basic Scala API to write basic types to files with a corresponding C implementation.
 - [ ] Basic Scala API to read basic types from files with a corresponding C implementation.
 - [ ] A similar API for read/write from/to stdin/stdout.
 - [ ] A testing suite for I/O's.