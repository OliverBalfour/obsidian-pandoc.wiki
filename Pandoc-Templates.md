Pandoc supports using custom templates for most export types which allow you to use consistent custom formatting.

Using templates in this plugin is more or less the same as using the Pandoc CLI:

* Add `--template my_template_name` to the `Extra Pandoc arguments` setting
* Make sure `my_template_name` is in the Pandoc resource path
* Export
* :tada:

Report any issues in [this issue (#31)](https://github.com/OliverBalfour/obsidian-pandoc/issues/31)

In the future I intend to make this a little nicer by adding a custom `Template` setting with a dropdown showing all available templates, but this works for now.
