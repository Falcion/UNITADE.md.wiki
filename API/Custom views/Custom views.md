UNITADE supports two custom views on its own, which are created by default upon
plugin initialization. One of them is created for reverse compatibility with legacy
versions, and the other is created for viewing and editing files as code files.
Both have unique IDs, rendering behaviors, etc. Users can assign them to extensions
in different ways provided by the plugin itself or through the public APIs of both
Obsidian and UNITADE.

• [View (CodeMirror)][36]
• [View (Monaco)][37]

Both views are dependent on external technologies, integrated either in Obsidian
by default (Obsidian bases its functionality on [CodeMirror][0]) or by compiling
it as a non-external library (as with the [Monaco Editor][1]), meaning that they
are cross-platform.

[0]: https://codemirror.net/  
[1]: https://microsoft.github.io/monaco-editor/
[36]: https://github.com/Falcion/UNITADE.md/wiki/View-(Codemirror)  
[37]: https://github.com/Falcion/UNITADE.md/wiki/View-(Monaco)
