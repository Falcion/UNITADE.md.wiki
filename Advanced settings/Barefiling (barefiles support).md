Barefiling is a special "dedicated-yet-simple" feature created to support files
without extensions (for example, `data` or `config`).

> [!Note]
> Barefiling mode renders an "empty" extension in the Obsidian Vault. You can achieve
> the same result by inserting `;;` in the input of any settings block.

**Here is an example of the program implementation (may differ in source):**

```typescript
if (this.plugin.settings.barefiling) {
    this.plugin.tryApply('', 'markdown');
} else {
    /**@ts-expect-error: not part of public API, accessing through runtime. */
    this.plugin.app.viewRegistry.unregisterExtensions(['']);
}
```
