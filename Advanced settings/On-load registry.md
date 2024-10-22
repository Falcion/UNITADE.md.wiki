UNITADE works with a huge array of files and provides an experience-feature that
automatically handles custom extension files added to the Vault during the working
process. Instead of typing every custom extension manually, users may want to
automatically add them to the configuration when files are created.

UNITADE supplies this feature, called "on-load registry." As the name suggests,
it creates a registry of extensions "on load." When files are added to the Vault,
the "on-load registry" (OLR) reads them and separates the file name and extension
from the file data.

> [!Warning]
> In certain cases, such as network folders, this feature is highly recommended
> to be disabled. During network connections or uploads, every file would be read
> and inserted into Obsidian's view and extensions registry, potentially causing
> unstable behavior. Obsidian does not handle binary files well, including Excel
> tables, Word documents, etc.

### Practice

In practice, OLR requires the creation (or "magical appearance") of a file in
the Vault where the plugin is loaded, triggering a specialized working process
that follows these common steps:

1. Assume a file was inserted or created in the Vault.
2. The plugin catches the `create` event of the Obsidian Vault, which signifies
   the creation or insertion of the file in the Vault.
3. The plugin checks other settings set up for the `create` event.
4. It checks if the injected extension already exists in the plugin settings.
5. If everything is correct, it tries to apply the "total extension" of the given
   event's file.
   - A "total extension" refers to every part of the file extension after the first
     dot (`.`), so:

```bash
# Input (filename):
file.data.json

# Transforming file
Name: 'file'
Extension: 'data.json'

# Intermediate output (if "case-insensitive mode enabled"):
['data.json']

# Output (if "case-insensitive mode enabled"):
['data.jsoN', 'Data.json', 'Data.jsoN', 'DAta.JSoN' ...]
```

> [!Warning]
> Keep in mind, OLR system, if "case-insensitive extensions" enabled, every
> extension would be registered through $O(n*2^n)$ function of generating variants
> of extensions.
>
> More about it:
> ["Case-insensitive extensions mode"][0]

**Here is an example of the program implementation (may differ in source):**

```typescript
if (this.settings.is_onload) {
    if (this.settings.ignore_extensions.split(';').includes(filename.last()!) && this.settings.is_ignore)
        return;
    if (this.settings.extensions.split(';').includes(filename.last()!))
        return;
    if (this.settings.mobile_settings.enable &&
        this.settings.mobile_settings.extensions.split(';').includes(filename.last()!))
        return;

    try {
        this.__tryApply(filename.last()!, 'markdown');

        const __settings = this.settings.extensions.split(';');

        __settings.push(`${filename.last()!}`);

        this.settings.extensions = __settings.join(';');

        if (this.settings.mobile_settings.enable) {

            const __mb_settings = this.settings.mobile_settings.extensions.split(';');

            __mb_settings.push(`${filename.last()!}`);

            this.settings.mobile_settings.extensions = __mb_settings.join(';');
        }
    } catch (err: any) {
        if (!this.settings.silence_errors) {
            new Notification(this.locale.getLocaleItem('ERROR_COMMON_MESSAGE')[0]!, { body: `${err}` });

            console.error(err);
        } else {
            console.debug(`[UNITADE-ERROR]: ERROR IS SILENCED, ERROR: ${err}`);
        }
    }
}
```

> [!Note]
> Since this method is paired with the `create` file-event of the Obsidian Vault,
> it may cause bugs and lags when used with other plugins or infrastructures. For
> example, the `MAKE.md` plugin for Obsidian or `npm` modules initialization can
> lead to crashes not only of the app but also of the entire machine running Obsidian.

[0]: https://github.com/Falcion/UNITADE.md/wiki/Case-insensitive-extensions-mode
