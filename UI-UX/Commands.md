Commands are one of the functional capabilities of the Obsidian API, which UNITADE
implements in order to improve the user experience of using the plugin. They come
in several types: "command pallete" commands and keybind commands, where the former
must be entered via the built-in CLI (activated by pressing `Ctrl+P` by default)
or with (if configured) special key combinations, i.e. keybinds.

UNITADE presents the basic functionality of commands that are designed to quickly
work with some settings in order to avoid the need to constantly go into settings,
etc.

### Command pallete commands

> Regarding the command "pallete", read the official Obsidian documentation:
> <https://help.obsidian.md/plugins/command-palette>

Such commands are activated ONLY via the user line (CLI), keybinds cannot be attached
to them and they are tied to a system of third-party modals that require a prompt.\
**Even though, you can assign custom hotkeys for this commands.**

> [!Note]
> Docs about modal "input prompt" you can find in different category of UI/UX docs:
> ["Modals" → "Customs" → "Prompt-modals"][59]

1) **Add extensions to the extensions as markdown:**\
   This command adds input to the extensions as markdown. More about it read here:\
   ["Vanilla extensions"][2]

2) **Add extensions to the extensions as code editor:**\
   This command adds input to the extensions as code editor. More about it read here:\
   ["Code editor extensions"][22]

> [!Important]
> This command invokes a prompt-modal[^59] which output WILL BE PARSED, meaning
> input provided as "it is" in settings. This command ignores any "sinergies" between
> two modes of parsing extensions, so, if you put extensions as any mode[^2][^22],
> they also would be integrated as "it is", into extensions as given mode.
>
> This setting also ignores safe-mode, which provides "brute-force" functionality
> for user: be careful with its usage.

### Keybind commands

Keybind commands are even simpler than comand pallete commands: they can be activated
both by pressing combination of hotkeys and invoked through command pallete (CLI)
of Obsidian.

1) **Toggle case-insensitive mode:**\
   Toggles case-insensitive mode, more about the feature here:\
   ["Case-insensitive mode"][4]
2) **Toggle markdown overcharge:**\
   Toggles markdown overcharge, more about the feature here:\
   ["Markdown overcharge"][1]
3) **Toggle safe-mode:**\
   Toggles safe-mode setting, more about the feature here:\
   ["Safe-mode"][60]

You can find default hotkeys settings and info about known conflicts at:\
["Keybinds of commands"][61]

[2]: https://github.com/Falcion/UNITADE.md/wiki/Extensions
[^2]: <https://github.com/Falcion/UNITADE.md/wiki/Extensions>

[22]: https://github.com/Falcion/UNITADE.md/wiki/Working-with-extensions
[^22]: <https://github.com/Falcion/UNITADE.md/wiki/Working-with-extensions>

[59]: https://github.com/Falcion/UNITADE.md/wiki/Prompt-modals
[^59]: <https://github.com/Falcion/UNITADE.md/wiki/Prompt-modals>

[4]: https://github.com/Falcion/UNITADE.md/wiki/Case-insensitive-extensions-mode
[1]: https://github.com/Falcion/UNITADE.md/wiki/Markdown-overcharge
[60]: https://github.com/Falcion/UNITADE.md/wiki/Safe-mode
[61]: https://github.com/Falcion/UNITADE.md/wiki/Keybinds-of-commands
