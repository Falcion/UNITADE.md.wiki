UNITADE enhances the editing experience within [Obsidian][0] by integrating the
[Monaco Editor][1], widely used in applications like [VS Code][2]. A key feature
of this plugin is its support for semantic and syntax validations, helping users
maintain code quality and catch errors early in the development process.

### Syntax validation

Syntax validation involves checking the code for syntactical correctness, ensuring
it adheres to the grammar and structure defined by the programming language in use.
This validation is essential for identifying issues such as missing brackets, incorrect
keywords, or improperly structured statements.

Within the [Monaco Editor][1], syntax validation can be toggled using the `syntaxValidation`
option. When enabled, the editor highlights syntax errors (if possible) in real
time as users type, providing instant feedback and helping to reduce debugging time.

> [!Important]
> In UNITADE, Monaco’s language schema workers are isolated, and advanced IntelliSense
> schemas are not provided, so syntax validation may sometimes be limited.

### Semantic validation

Semantic validation extends beyond syntax checks, evaluating the code's meaning.
This validation detects logical errors, type mismatches, and other issues not
immediately apparent from syntax alone, such as using a variable before it is
declared or calling a function with incorrect arguments.

Using [Monaco Editor][1] enables semantic validation through the `semanticValidation`
option. Activating this feature provides a comprehensive code analysis, leading to
improved reliability and maintainability.

> [!Important]
> In UNITADE, Monaco’s language schema workers are isolated, and advanced IntelliSense
> schemas are not provided, so syntax validation may sometimes be limited.

[0]: https://obsidian.md/
[1]: https://microsoft.github.io/monaco-editor/
[2]: https://code.visualstudio.com/
