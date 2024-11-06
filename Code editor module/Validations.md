UNITADE enhances the editing experience within default markdown-editing by integrating
the [Monaco Editor][1]. A key feature of this technology is its support for semantic
and syntax validations, helping user maintain code quality and catch errors early
in the development process.

> [!Important]
> In UNITADE, editor's language schema workers are isolated, and advanced helpers
> schemas may be not provided, so syntax and semantic validation may sometimes be
> limited or even doesn't appear to work.

### Syntax validation

Syntax validation involves checking the code for syntactical correctness, ensuring
it adheres to the grammar and structure defined by the programming language in use.
This validation is essential for identifying issues such as missing brackets, incorrect
keywords, or improperly structured statements.

### Semantic validation

Semantic validation extends beyond syntax checks, evaluating the code's meaning.
This validation detects logical errors, type mismatches, and other issues not
immediately apparent from syntax alone, such as using a variable before it is
declared or calling a function with incorrect arguments.

[1]: https://microsoft.github.io/monaco-editor/
