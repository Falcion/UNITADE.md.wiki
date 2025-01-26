> [!Note]
> This file is created in a special context relative to the file it is attached to:
> <https://github.com/Falcion/UNITADE.md/wiki/About-views-and-registries>

## Standard views

The UNITADE plugin allows you to work with views directly, be it default or custom,
with the support of other plugins, here is a list of STANDARD views and their
IDs:

| Assignment (which data represented by view) | ID |
| :-: | :-: |
| Markdown | `markdown` |
| Images | `image` |
| Audio | `audio` |
| Video | `video` |
| PDF | `pdf` |
| Canvas (Obsidian) | `canvas` |

## Non-conventional standard views

Obsidian also has many default non-conventional views, i.e. either systemic or
other, the result of which is unknown and chaotic:

| Assignment (which data represented by view) | ID |
| :-: | :-: |
| Backlinks | `backlink` |
| Bookmarks | `bookmark` |
| File explorer | `file-explorer` |
| Obsidian's Graph | `graph` |
| Obsidian's local graph | `localgraph` |
| Outgoing links | `outgoing-link` |
| Outline (Obsidian) | `outline` |
| Release notes (Page) | `release-notes` |
| Search (Obsidian) | `search` |
| Tag (Obsidian) | `tag` |

## Views by UNITADE

UNITADE not only allows you to work with views, but also provides its own
for performing its basic tasks:

| Assignment (which data represented by view) | ID |
| :-: | :-: |
| Monaco (Code view) | `codeview` |
| Codemirror (Mirror view)\* | `mirrorview` |

\*- This view is used in the functionality of forced extensions and works on the
principle of generic construction (factory), i.e. it constantly creates views for
extensions, therefore direct use of it will most likely not give a result or will
be unpredictable.

## Custom views by plugin

Many plugins, such as MAKE.md or "Plugin update tracker", provide custom views that
you can also assign and work with using UNITADE.

**To find registered views in your current Vault, follow these instructions:**

1. Open "Developers Console" (`Ctrl+Shift+I`);
2. Enter "command": `this.app.viewRegistry.viewByType`;
3. Reveal JSON object and see every registered view in your Vault.

This is an example output:

```yaml
audio : ƒ(e)
backlink : ƒ(e)
bookmarks : ƒ(e)
canvas : ƒ(e)
codeview : (leaf) => new UNITADE_VIEW_CODE(leaf, this)
file-explorer : ƒ(e)
graph : ƒ(e) image : ƒ(e)
ini : (leaf) => {…} 
localgraph : ƒ(e)
make-context-view : r=>new aD(r,this.superstate,this.ui)
make-mdb-viewer : r=>new p8(r,this) 
markdown : ƒ(e)
mk-ever-view : r=>new d8(r,this.superstate,this.ui)
mk-path-view : r=>new nD(r,this.superstate,this.ui)
mk-space : r=>new zy(r,this.superstate,this.ui,Zl)
mk-space-embed : r=>new a8(r,this)
mk-space-fragment : r=>new f8(r,this)
mk-uri-view : r=>new u8(r,this.app,Wy,this.superstate)
outgoing-link : ƒ(e) 
outline : ƒ(e) 
pdf : ƒ(e) 
release-notes : ƒ(e) 
search : ƒ(e) 
swar8080/AVAILABLE_PLUGIN_UPDATES : n=>new U8(this,n) 
tag : ƒ(e) 
video : ƒ(e) 
[[Prototype]] : Object
```
