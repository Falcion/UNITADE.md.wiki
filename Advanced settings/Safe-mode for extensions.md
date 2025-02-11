UNITADE allows Obsidian to work with literally all possible file extensions, but
this is not always good. The main problem is the fact that Obsidian "does not like"
third-party extensions, and even more so it does not like "non-text format" extensions,
i.e. binary or executable extensions, etc., when it tries to open them, it often
damages their metadata or even completely damages the file.

To solve this problem, a "safe mode" was created (enabled by default), which allows
you to enter extensions into the plugin config, but you can no longer run and integrate
them into the system, they are blocked at the system level when applying extensions.

> [!Important]
> Safe mode only works with "markdown" file representations, i.e. you can also safely
edit files as code (codeview) regardless of safe mode.

Safe mode checks the received extension for the presence of it in the registry of
"unsafe" (binary) file extensions regardless of the case, you can see the extension
matrix at this link:

- [Safe-mode matrix][52]

[52]: https://github.com/Falcion/UNITADE.md/wiki/Safe-mode-matrix
