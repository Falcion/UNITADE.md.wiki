The **Compatibility Module** in UNITADE is a unique feature that stands apart from
others by its functionality and purpose. It aims to provide a seamless and user-
friendly experience when updating the plugin and migrating between configuration
versions. This allows major updates to occur without disrupting the user’s established
Vault ecosystem.

- **An example of the module's critical role can be found in:**\
  [issue #63](https://github.com/Falcion/UNITADE.md/issues/63)

From a programming standpoint, the Compatibility Module serves as a failsafe within
the user’s environment, helping to maintain stability when significant updates are
made. It is an essential part of UNITADE's workflow, ensuring continuity in case
updates lead to unexpected issues.

### Version Appending Logic

Even at its early stages, UNITADE has introduced several major updates that redefine
how various files integrate within the Obsidian Vault ecosystem. However, many of
these changes can be managed by “appending” new configurations to existing ones.

> [!Note]  
> This means that updates introducing new settings and features without altering
> existing ones can be appended directly to the config files.

**Sample code illustrating how the Compatibility Module handles appending versions
(this may vary in the actual source):**

```typescript
const next = {
  ...DEFAULT_SETTINGS,
  ...this._plugin.settings,
  ...settingsMap[version], // Migration process.
  manifest_version: this.current_manifest.version,
};

await this._plugin.uptSettings(next);
```

### Version Migration Logic

While some updates can be appended, others require “parsing” or “migrating” to
align with new workflows and features. Below is a table summarizing version (or
generation) changes and the associated logic behind each update.

| Version (or Generation) from which migration happens | Changes (Parsing) |
| :----------------------: | :---------------: |
| v1.*                     | 1. Replace "`,`" with "`>`" in "`extensions`"<br>2. Rename "`force_extensions`" to "`forced_extensions`"<br>3. Rename "`is_dynamic_on`" to "`is_onload`" |
| v2.0.*                   | 1. Replace "`,`" with "`>`" in "`extensions`"<br>2. Replace "`,`" with "`>`" in "`grouped_extensions`" |
| v2.1.*                   | 1. Replace "`;`" with "`>`" in "`extensions`"<br>2. Replace "`;`" with "`>`" in "`grouped_extensions`"<br>3. Replace "`;`" with "`>`" in "`forced_extensions`"<br>4. Replace "`;`" with "`>`" in "`ignore_extensions`"<br>5. Replace "`;`" with "`>`" in "`ignore_masks`" |
| v2.4.*                   | Same as v2.1.* |

> [!Note]
> Compatibility module also works with mobile config.

For more details on the Compatibility Module, version mapping, and more, please
refer to the source code:\
[/compatibility.ts](https://github.com/Falcion/UNITADE.md/blob/main/source/addons/compatibility.ts)
