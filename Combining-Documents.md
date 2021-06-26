A common use case for this plugin is to stitch together large documents where each page or chapter is an individual note.

## Using Obsidian's note embedding syntax

You can embed notes in other notes using `![[note name]]` syntax. This plugin gives links like this special treatment regardless of plugin settings. The output is designed to be completely seamless - `![[note]]` is literally replaced with the contents of `note.md` before invoking Pandoc.

## Using YAML to configure metadata

You can add title, author, etc. fields which Pandoc will give special treatment to in the [YAML front matter](https://help.obsidian.md/Advanced+topics/YAML+front+matter). (For more info on YAML metadata fields, see the [docs](https://pandoc.org/MANUAL.html#metadata-variables) and some [caveats](https://stackoverflow.com/a/26490978/4642943).)

## Complete example

```md
---
title: My Awesome Book
subtitle: How you can make one too
author: Oliver
date: 1 January 2000
---

![[Chapter1]]
![[Chapter2]]
![[Chapter3]]
![[Glossary]]
```
## Further information

**Bugs**:
* [Embed syntax with block references doesn't work (#23)](https://github.com/OliverBalfour/obsidian-pandoc/issues/23)

**Useful tips**:
* If you want to export a folder as one document without manually creating a file of `![[includes]]`, see the [instructions here](https://github.com/OliverBalfour/obsidian-pandoc/issues/41). (Requires some command-line foo and will only work on Mac/Linux, or Windows in WSL or Git Bash)

**Feature requests**: (if these would be useful for you, just hit the :+1: react on the issue)
* [Export from outline (#43)](https://github.com/OliverBalfour/obsidian-pandoc/issues/43)
* [Export a folder as one file (#41)](https://github.com/OliverBalfour/obsidian-pandoc/issues/41)
