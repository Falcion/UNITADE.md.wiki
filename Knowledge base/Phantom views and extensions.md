### Phantom Views and Extensions

Phantom views and extensions refer to views and extensions displayed by Obsidian
due to state update issues, plugin conflicts, or similar reasons, even when they
don’t technically exist—or, conversely, are absent when they should be visible.
This introduces the term "phantom objects" within UNITADE:

> **Phantom Object** - An object in Obsidian that logically should not be visible
> to the user under any condition, yet appears due to unplanned circumstances.

### Phantom Views

As of the "v3.*" plugin generation, phantom views occur primarily when using the
"forced" extensions option (more information available [here][0]). They may show
either a blank view or a message indicating "the plugin is not loaded" (not an
exact quote).

#### How to Fix

Implement either the standard "vanilla" registry (extensions-as-markdown) or the
"code" registry (extensions-as-code), which can resolve this issue. Alternatively,
use the registry manipulation features offered by UNITADE.

> [!Warning]
> If this error occurs, it suggests a significant issue not only with the plugin
> but also with your Vault setup.

### Phantom Extensions

Phantom extensions are not visible to the average user; they are extensions that
reside in the "extensions" registry (for more, see ["About views and extensions"][1]).
Phantom extensions arise due to inconsistencies in input processing and error-handling
methods used by the plugin and application.

#### How to Fix

Reload the registry, or perform a hard reset by fully deleting all data, then use
UNITADE’s "reload to default" feature. This action clears all data, including phantom
entries, ensuring stability until the next input or app restart.

An example is when entering extensions in the "default" extensions input block,
which registers input on the "`onChange()`" event. For instance, entering `txt`
may create:

```powershell
['t', 'tx', 'txt']
# When case-insensitive mode is enabled, it generates combinations of "phantom" extensions as well,
# creating excessive phantom entries.
```

[0]: https://github.com/Falcion/UNITADE.md/wiki/Forced-extensions
[1]: https://github.com/Falcion/UNITADE.md/wiki/About-views-and-registries
