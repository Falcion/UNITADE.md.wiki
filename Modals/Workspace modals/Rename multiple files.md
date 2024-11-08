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

### Modal Subsettings

This modal includes two toggle settings to integrate it with other UNITADE features:

*Below is an example image of these options in the modal:*

![subsettings-preview](https://github.com/Falcion/UNITADE.md/blob/main/docs/images/generic-modal-subsettings.png)

- **Include in extensions registry:**

   Enabling this setting will add "EVERY" sub-extension of the full filename to the
   [default extensions][0], similar to the [on-load unsafe registry][1] but disregarding
   [case-insensitive mode][2]. For example:

   ```powershell
   # Example of filename created:
   example.conf.dat.dts

   # Output for the extensions ("extensions" setting):
   ['conf', 'dat', 'dts']
   ```

- **Include in code editor module:**

   Enabling this setting will add "EVERY" sub-extension of the full filename to
   the [code editor extensions][3], similar to the [on-load unsafe registry][1] while
   also disregarding [case-insensitive mode][2].

> [!Warning]
> This toggle is closely related to the code editor module and its behavior with
> extensions. For more information, refer to:
> ["Code editor - working with extensions"][3]

As noted, it is not recommended to enable both toggles simultaneously due to potential
instability and/or issues. For more details on this mode and how it behaves in edge
cases, see the corresponding article.

[0]: https://github.com/Falcion/UNITADE.md/wiki/Extensions
[1]: https://github.com/Falcion/UNITADE.md/wiki/On-load-unsafe-registry
[2]: https://github.com/Falcion/UNITADE.md/wiki/Case-insensitive-extensions-mode
[3]: https://github.com/Falcion/UNITADE.md/wiki/Working-with-extensions
