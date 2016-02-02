SDFL has a set of reserved keywords, a specific syntax and grammar. The point of this project is to have something less verbose that pure SQL, and also something standardized (data types, syntax, etc.)

### com.sdfl.code.SDFLGammar

**Purpose**: <code>SDFLGrammar</code> is an abstract class which role is to be the root of all keywords/syntax *holder classes*. It uses reflection to determine the fields of its subclasses which play the role of keywords store.

**Usage**: Its only purpose is to be subclassed to a concrete (or abstract) constants holder.

### com.sdfl.code.SDFLKeywords
**Purpose**: This class holds the reserved keywords of the language.

**Usage**: The keywords holder class is used in the interpreter as a value holder for the keywords of the language. For example, when parsing  the <code>insert into MY_TABLE</code>, we extract the first keyword and determine we need to create and <code>InsertIntoStatement</code>. To build this statement, we use the <code>InsertIntoStatementBuilder</code> which takes the SDFL code statement tokens and expect <code>into</code> to be found following the <code>insert</code> keyword like so <code>this.tokens.consumeExpected(SDFLKeywords.INTO);</code> (<code>this</code> refers to an instance of the <code>InsertIntoStatmentBuilder</code>.

### com.sdfl.code.SDFLSyntax
**Purpose**: This class holds the operators and separators of the language, like brackets or binary comparison operator.

**Usage**: See <code>SDFLKeywords</code>. The same usage is applied. Only created to improve readability and respect SRP.


[Back to Architecture](https://github.com/fragmatyc/SDFL/wiki/Project-Code-SDFL---Architecture)