This page contains the documentation of the interpreter package of the SDF language. The interpreter reads, parses, validates and converts to POJOs the SDFL source code.

### com.sdfl.interpreter.SDFLInterpreter
**Purpose**: This class is the root of the interpreter. Its job is to parse the SDFL source file(s), remove the comments, remove the carriage return characters and use the <code>StatementParser</code> to build the appropriated <code>Statement</code> instance.

**Usage**: The <code>SDFLInterpreter</code> is the first actor in the compilation process. It's bundled inside a class called <code>CompilerUtilities</code> which holds all utility classes for the compiler. The interpreter is called with the source file(s) and holds a set of <code>Statements</code> to be used by the <code>SDFLCompiler</code>.

[Back to Architecture](https://github.com/fragmatyc/SDFL/wiki/Project-Code-SDFL---Architecture)