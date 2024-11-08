The "Rename multiple files" modal allows you to rename multiple files selected
through the file navigation menu. By right-clicking on a selected range of files,
you can change their names.

*Preview:*
![modal_preview](https://github.com/Falcion/UNITADE.md/blob/main/docs/images/rename_multiple_files_modal_preview.gif)

> [!Note]
> If you rename multiple files with the same extension to the same name, their
> names will be appended with `(--number of the file with the same name)`.

This means you will get a range of files named as follows:

```powershell
# Original files
DifferentName1
DifferentName2
DifferentName3
DifferentName4

# Renaming them to "Example"
Example (1)
Example (2)
Example (3)
Example (4)
```
