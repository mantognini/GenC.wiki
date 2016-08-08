## From Scala to C with Safe I/Os

:o: denotes tasks that are postponed.

This will add support for the following features:
 - [x] Basic ASCII character & string literal -- no manipulation of string at this stage:
    - [x] See [this SO question](http://stackoverflow.com/questions/9970295/life-time-of-string-literal-in-c) for lifetime of string literals.
    - [ ] :o: Decide whether a dedicated type for C string is required, or whether Scala's `String` is enough.
    - [ ] :o: Related to the previous point, due to the limitation on the character domain, decide whether `Byte` should be used instead of `Char` in Scala to represent `char` in C.
 - [x] Facility to manually define C code implementation for a given Scala function or type:
    - [x] Case class can be mapped with `@cCode.typedef(alias[, include])`;
    - [x] Function can be mapped with `@cCode.function(code[, includes])`;
    - [x] Function and type can be ignored with `@cCode.drop`
 - [ ] :o: Improve translation of identifiers in C:
    - [ ] :o: avoiding generated postfixes (e.g. `$0`) for functions and types at least in order to use them in manual C implementation; this means we have to check for uniques of names in the Scala code, at least.
    - [ ] :o: for ambiguous names (e.g. function overloads) the `$` dollar sign should be changed to something else as it's not C99 compliant (but many compilers support it).
 - [x] Basic Scala API to write basic types to files with a corresponding C implementation, following the C99 API:
    - [x] `fopen`
    - [x] `fclose`
    - [x] `isOpen` (for error checking)
    - [x] `fprintf` for int32
    - [x] `fprintf` for char
    - [x] `fprintf` for string
    - [x] Transform the API to reflect stateness.
    - [ ] :o: Handle parsing/EOF errors using `Option`s (when inheritance is supported).
 - [ ] Basic Scala API to read basic types from files with a corresponding C implementation:
    - [x] `fopen`
    - [x] `fclose`
    - [x] `isOpen` (for error checking)
    - [x] `fscanf` for int32
    - [ ] :o: `fscanf` for char
    - [ ] :o: `fscanf` for string (when string operations are implemented).
    - [ ] :o: Handle parsing/EOF errors using `Option`s (when inheritance is supported).
    - [x] Add Scala implementations
 - [ ] A similar API for read/write from/to stdin/stdout:
    - [x] `printf` for int32
    - [x] `printf` for char
    - [x] `printf` for string
    - [x] `scanf` for int32
    - [ ] :o: `scanf` for char
    - [ ] :o: `scanf` for string (when string operations are implemented).
    - [ ] :o: Handle parsing/EOF errors using `Option`s (when inheritance is supported).
    - [x] Fix Scala implementations for `leon.io.StdIn.nativeReadInt` 
    - [ ] :o: ⚠️ Fix Scala implementations: `scala.io.StdIn.read*` methods read the entire line to extract the data.
 - [ ] A testing suite for I/O's:
    - [x] read input from a file
    - [x] compare output with a file
    - [ ] add complete test suite for nativeReadInt
 - [x] Consider binary I/O's as well: √ (this is just a matter of what is written and how it is interpreted).
 - [x] Update the documentation
 - [ ] :o: Miscellaneous notes for later improvements
    - [ ] :o: Improve types for the `this` argument in methods: it should be a reference. If we assuming no chaining, this should work smoothly as we can ensure the lifetime of the object englobes the lifetime of the method invocation.

### Annex for Debugging:

 - [x] Fix Orb test cases.

    Currently Orb tests fails because `Int` is not supported by it and those tests (incorrectly?) attempt to use some function with unsupported parameters. See [here](https://github.com/epfl-lara/leon/commit/d70f658da8a03debace352d4f16ac80d9387fc17#commitcomment-17935841).

    Ravi managed to fix this.

 - [x] Fix Isabelle test cases.

    Done -- added missing @annotations.

 - [x] `run src/test/resources/regression/genc/valid/Print.scala --eval --extern` fails:

   ```
[info] [  Info  ]  - Evaluating getFileName
[info] [  Info  ]   => "test.txt"
[info] [  Info  ]  - Evaluating main
[info] [Internal] String is not a jvm class type ?!?
[info] [Internal] Please inform the authors of Leon about this message
java.lang.RuntimeException: Nonzero exit code returned from runner: 1
	at scala.sys.package$.error(package.scala:27)
```

 - [x] `TypeParameters` not supported by `ScalacEvaluator`, for example:
    ```scala
    package test
    
    import leon.annotation._
    
    object OpionGet {

      @extern // without it, no problem (but not acceptable for my true code)
      def runOptExtern() = {
        val opt: leon.lang.Option[Int] = leon.lang.Some[Int](42) // Option[Int] is the root of the bug
        val x = opt.get // the bug happens when reaching this instruction
        x
      }

      @extern
      def myprint(x: Int): Unit = {
        println(x)
      }

      def main() = {
        val x = runOptExtern() // CRASH

        myprint(x)

        0
      }

    }
    ```
  It so happens that, because those type parameters are erased at runtime on the JVM and Leon need them, generic types declared in Leon cannot be shared at runtime between Leon's runtime mechanism and Java's. ~~We therefore need to implement `FileOutputStream` differently for the time being.~~

  Instead of relying on `ScalacEvaluator`, we will from now on use the following fish function to run "natively" the scala code on the JVM:

    ```fish
    function nativeeval
    	    # <class> <scala file> [<scala file> ...]
            set scripts $HOME/Prog/Projects/Leon/git/leon/scripts/
            set class $argv[1]
            set inputs (grealpath --relative-to=$scripts $argv[2..-1] | xargs echo)
            pushd $scripts
            rm -r ../out-classes
            ./scalacleon $inputs; and ./scalaleon $class
            popd
    end
    ```

  This however means we have to add a proper main function to our tests. The current `main()` function will be renamed into `_main()` and this code will be added to existing tests:

    ```scala
    @extern
    def main(args: Array[String]): Unit = _main()
    ```

  For compatibility purpose between Java and C, if `_main()` returns an `Int` then the corresponding main function in C will look like what follows instead of returning `0` on every run.

     ```C
     int32_t main(int32_t argc, char** argv) {
         return _main();
     }
     ```