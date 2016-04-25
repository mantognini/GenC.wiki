## From Scala to C with Safe I/Os

This will add support for the following features:
 - [x] Basic ASCII character & string literal -- no manipulation of string at this stage.
    - [x] See [this SO question](http://stackoverflow.com/questions/9970295/life-time-of-string-literal-in-c) for lifetime of string literals.
 - [x] Facility to manually define C code implementation for a given Scala function or type.
    - [x] Case class can be mapped with `@cCode.typedef(alias[, include])`;
    - [x] Function can be mapped with `@cCode.function(code[, includes])`;
 - [ ] Improve translation of identifiers in C:
    - [ ] avoiding generated postfixes (e.g. `$0`) for functions and types at least in order to use them in manual C implementation; this means we have to check for uniques of names in the Scala code, at least.
    - [ ] for ambiguous names (e.g. function overloads) the `$` dollar sign should be changed to something else as it's not C99 compliant (but many compilers support it).
 - [x] Basic Scala API to write basic types to files with a corresponding C implementation, following the C99 API
    - [x] `fopen`
    - [x] `fclose`
    - [x] `isOpen` (for error checking)
    - [x] `fprintf` for int32
    - [x] `fprintf` for char
    - [x] `fprintf` for string
    - [x] Transform the API to reflect stateness.
 - [ ] Basic Scala API to read basic types from files with a corresponding C implementation.
    - [ ] `fopen`
    - [ ] `fclose`
    - [ ] `isOpen` (for error checking)
    - [ ] `fscanf` for int32
    - [ ] `fscanf` for char
    - [ ] ~~`fscanf` for string~~ (when string operations are implemented)
 - [ ] A similar API for read/write from/to stdin/stdout.
    - [ ] `printf` for int32
    - [ ] `printf` for char
    - [ ] `printf` for string
    - [ ] `scanf` for int32
    - [ ] `scanf` for char
    - [ ] ~~`scanf` for string~~ (when string operations are implemented)
 - [ ] A testing suite for I/O's.
 - [ ] Consider binary I/O's as well.
 - [ ] Update the documentation

### Annex Debugging:

 - `run src/test/resources/regression/genc/valid/Print.scala --eval --extern` fails:

   ```
[info] [  Info  ]  - Evaluating getFileName
[info] [  Info  ]   => "test.txt"
[info] [  Info  ]  - Evaluating main
[info] [Internal] String is not a jvm class type ?!?
[info] [Internal] Please inform the authors of Leon about this message
java.lang.RuntimeException: Nonzero exit code returned from runner: 1
	at scala.sys.package$.error(package.scala:27)
```

 - `run src/test/resources/regression/genc/valid/Print.scala` crashes:

   ```
[error] Exception in thread "main" smtlib.parser.Parser$UnexpectedEOFException: Unexpected end of file. Expected: [OParen]
[error] 	at smtlib.parser.ParserUtils$class.check(ParserUtils.scala:80)
[error] 	at smtlib.parser.Parser.check(Parser.scala:8)
[error] 	at smtlib.parser.ParserCommandsResponses$class.parseGenResponse(ParserCommandsResponses.scala:31)
[error] 	at smtlib.parser.Parser.parseGenResponse(Parser.scala:8)
[error] 	at smtlib.interpreters.CVC4Interpreter.<init>(CVC4Interpreter.scala:14)
[error] 	at leon.solvers.SolverFactory$.liftedTree3$1(SolverFactory.scala:190)
[error] 	at leon.solvers.SolverFactory$.hasCVC4$lzycompute(SolverFactory.scala:189)
[error] 	at leon.solvers.SolverFactory$.hasCVC4(SolverFactory.scala:189)
[error] 	at leon.solvers.SolverFactory$.getFromSettings(SolverFactory.scala:63)
[error] 	at leon.verification.VerificationPhase$.apply(VerificationPhase.scala:30)
[error] 	at leon.verification.VerificationPhase$.apply(VerificationPhase.scala:13)
[error] 	at leon.SimpleLeonPhase$class.run(LeonPhase.scala:14)
[error] 	at leon.verification.VerificationPhase$.run(VerificationPhase.scala:13)
[error] 	at leon.Pipeline$$anon$1.run(Pipeline.scala:10)
[error] 	at leon.Pipeline$$anon$1.run(Pipeline.scala:10)
[error] 	at leon.Pipeline$$anon$1.run(Pipeline.scala:12)
[error] 	at leon.Main$.execute(Main.scala:267)
[error] 	at leon.Main$.main(Main.scala:251)
[error] 	at leon.Main.main(Main.scala)
java.lang.RuntimeException: Nonzero exit code returned from runner: 1
	at scala.sys.package$.error(package.scala:27)
```