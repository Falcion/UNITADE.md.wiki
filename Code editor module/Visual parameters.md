The UNITADE Code Editor module supports several basic visual parameters, including
line numbers, folding, word wrapping, and other hidden visual elements.

> [!Important]
> Occasionally, after adjusting any visual performance settings for the code editor
> in UNITADE, the changes may not apply. In such cases, try restarting the plugin,
> and if that doesn’t help, restart the app.

### Line Numbers

Line numbers are a feature in visual configurations that assigns unique "line
identifiers" to each line of code, meaning every line in the file has its own
corresponding number.

*Preview:*
![line_numbers_preview](https://github.com/Falcion/UNITADE.md/blob/main/docs/images/line_numbers_preview.gif)

### Line Folding

Line folding, or simply "folding," is a visual configuration feature that allows
users to collapse specific code blocks within a file, such as functions, imports/
exports, and other elements.

*Preview:*
![line_folding_preview](https://github.com/Falcion/UNITADE.md/blob/main/docs/images/line_folding_preview.gif)

### Word Wrapping

Word wrapping is a configuration feature that allows long lines of text to wrap
onto the next line instead of extending horizontally off-screen.

> [!Note]
> Word wrapping behavior is largely dependent on screen width.

*Preview:*
![word_wrapping_preview](https://github.com/Falcion/UNITADE.md/blob/main/docs/images/word_wrapping_preview.gif)

### Theme

Code editor module supports multiple vanilla themes and one exclusive mode for them:
"AUTO" mode for themes, which when equipped automatically changes theme of an editor
accordingly to Obsidian's theme.

Remaining themes are:

- [`vs-dark` (Visual Studio Dark)](https://github.com/Falcion/UNITADE.md/blob/main/docs/images/vs-dark-preview.png)
- [`vs` (Visual Studio Light)](https://github.com/Falcion/UNITADE.md/blob/main/docs/images/vs-light-preview.png)
- [`hc-black` (Pitch Black)](https://github.com/Falcion/UNITADE.md/blob/main/docs/images/hc-light-preview.png)
- [`hc-light` (Pitch Light)](https://github.com/Falcion/UNITADE.md/blob/main/docs/images/hc-light-preview.png)

Represented in code  as (may differ in source):

```typescript
/**
 * Initial theme to be used for rendering.
 * The current out-of-the-box available themes are: 'vs' (default), 'vs-dark', 'hc-black', 'hc-light.**/
public static themes: Record<string, string> = {
'vs-dark': 'DARK',
'vs': 'LIGHT',
'hc-black': 'PITCH-BLACK',
'hc-light': 'PITCH-LIGHT',
'auto': 'AUTO'
};
```

> [!Note]
> In theory, UNITADE with help of custom contributions and contributors may support
> custom themes just like any "monaco-dependent" code editor.
