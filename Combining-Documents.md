A common use case for this plugin is to stitch together large documents where each page or chapter is an individual note.

## Using Obsidian's note embedding syntax

You can embed notes in other notes using `![[note name]]` syntax. This plugin gives links like this special treatment regardless of plugin settings. The output is designed to be completely seamless - `![[note]]` is literally replaced with the contents of `note.md` before invoking Pandoc.

## Using YAML to configure metadata

You can add title, author, etc. fields which Pandoc will give special treatment to in the [YAML front matter](https://help.obsidian.md/Advanced+topics/YAML+front+matter). (For more info on YAML metadata fields, see [here](https://stackoverflow.com/a/26490978/4642943).)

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