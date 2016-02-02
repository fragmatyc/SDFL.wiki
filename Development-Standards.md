This page contains the development standards of the SDFL project.

### Test-Driven Development
* This project is done using the agile technique called TDD. This point comes first because you need to have test classes done before any production code. The whole point of this is to let the architecture build by itself based on concrete test cases. The test classes are in the SDFLTests project.
* All classes to be created need a test class that is stored in the same package than the production code class and have the same name with the <code>Test</code> postfix (e.g.: <code>DeleteFromStatementBuilder</code> has a test class called <code>DeleteFromStatementBuilderTest</code>).
* All test methods need the prefix <code>testThat</code> and must be named as precisely as possible compared to what they test. 
* All test methods test only one thing.
* Expected vendor-specific SQL code produced by any <code>SQLCodeGenerator</code> should be stored in a class like the <code>OracleCodeBank</code>.

### Naming convention
* Local variables are prefixed with lower-cased <em>L</em> (e.g.: <code>ImportInputFileLoader lFileLoader = new ImportInputFileLoaderFileSystemImpl();</code>).
* Methods/Functions parameters are prefixed with a lower-cased <em>P</em> (e.g.: <code>protected abstract void compile(Statement pStatement);</code>)

### Code structure
* Make sure you respect as much as possible the OO concepts, the OO principles (STOLID, KISS, etc.).
* The root package is <code>com.sdfl</code>
* All classes related to the SDFL code (syntax and such) are under the package <code>com.sdfl.code</code>
* All classes related to parsing SDFL code into statements are under the package <code>com.sdfl.interpreter</code>
* Statements related classes (concrete statement implementations, statement builders, etc.) are under the package <code>com.sdfl.statements</code>
* Compilers implementation and vendor-specific SQL code generation classes are under the package <code>com.sdfl.compiler</code>.

### Comments
* Avoid <code>// TODO</code> at all costs.
* All classes must have the comments header (License)
* Avoid all comments (Javadoc or in the code). The priority is readability. Small functions, meaningful names and tests should document the code.

[Back to Home](https://github.com/fragmatyc/SDFL/wiki)

