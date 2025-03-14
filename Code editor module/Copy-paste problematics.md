
When working with the code editor, the user may encounter issues with copying and
pasting data; this problem began to appear with version v1.8* of the Obsidian installer
(note: not the application itself, but only the installers of the latest versions).

- more details on this topic can be found in issue #104.

The core of the issue is the inability to use the `Ctrl+V` key combination to paste
text—this particular combination is affected, while all other CTRL+[KEY] combinations
work normally. In these versions (edge cases), pasting is implemented via an event
command on the `CTRL+SHIFT+V` keys in the standard Monaco setup.

### What is the solution?

UNITADE offers, within the code editor settings, the option to enable or disable
forced interpretation of the `Ctrl+V` combination as a paste action: by default,
this setting is disabled, as it is unclear which version the user is running.

> [!Important]  
> Due to the "makeshift" nature of this solution, the capabilities of these command
> actions are limited: visually (there are no effects after selection, etc.) and
> functionally (the cursor remains at its original position before the paste).
