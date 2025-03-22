The "Create file with extension" feature allows you to create a file with a custom
extension in your workspace. You can right-click on a folder or file (or within the
root of the Vault), and the file will be created at the specified path after the
modal dialog.

*Preview:*
![modal_preview](https://github.com/Falcion/UNITADE.md/blob/main/docs/images/create_file_with_extensions_modal_preview.gif)

> [!Note]
> When using "Create file with extension" on a file in the workspace, it will create
> the new file in the same folder as the right-clicked file.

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
