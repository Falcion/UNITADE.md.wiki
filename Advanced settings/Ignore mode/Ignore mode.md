Ignore mode is a specific block created for the OLR ("on-load registry") and OLUR
("on-load unsafe registry") systems and is directly dedicated to them. This means
it *doesn't* allow you to *hide or ignore files in your Vault*. It only affects
the `create` event in your Obsidian Vault, which is the event with which OLR/OLUR
are working.

Ignore mode supports two ways to ignore files:

- [Ignoring extensions][18]
- [Ignoring files by regexp][19]

[18]: https://github.com/Falcion/UNITADE.md/wiki/Ignoring-extensions
[19]: https://github.com/Falcion/UNITADE.md/wiki/Ignoring-files-by-regexp
