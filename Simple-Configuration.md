Configuring the renderer is a fairly simple task because all the settings are in the main hexo `_config.yml` file. You just need to open it in your favourite text editor and write down your configuration.

The simplest way to do that is by using the defaults that `markdown-it` already provides. But first, you have to choose the setting you would like to use.

## Default settings
### Zero
The `Zero` setting disables most of the parser functionality. It should only use this mode if you only need support for *italics* and **bold**. The renderer will not even support all the original [Markdown] functionality.

To enable `zero` mode your `_config.yml` has to look like this:
``` yaml
# Markdown-it config
## Docs: https://github.com/celsomiranda/hexo-renderer-markdown-it/wiki/
markdown: 'zero'
```

### Default (GFM)
Using the `default` option will make the parser behave like the github spec.

To enable this mode your `_config.yml` should look like this:
``` yaml
# Markdown-it config
## Docs: https://github.com/celsomiranda/hexo-renderer-markdown-it/wiki/
markdown: 'default'
``` 
### CommonMark
`CommonMark` gives you a little more functionality than the `Zero` preset. This setting will force the plugin to use whatever is the most recent [CommonMark] spec.

I've dubbed it CommonMark strict mode in the past because it's what the plugin will do when this preset is enabled. It will give you [CommonMark] and nothing more.

To enable this mode your `_config.yml` should look like this:
``` yaml
# Markdown-it config
## Docs: https://github.com/celsomiranda/hexo-renderer-markdown-it/wiki/
markdown: 'commonmark'
```

**Warning:** Choosing any of these presets will prevent you to use any of the included plugins.

[CommonMark]: http://commonmark.org/
[Markdown]: http://daringfireball.net/projects/markdown/
