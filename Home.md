# Hexo Renderer: Markdown-it
Welcome to the new and improved documentation for `hexo-renderer-markdown-it`. Inside you can find everything you need to know on how to use and configure of this plugin.

If you're really good at writing docs and dedicated enough to help me improve this, let me know. I'm always looking for help on these kinds of things.

## Table of contents
- [x] [Getting started](#getting-started)
- [x] [Simple configuration](#simple-configuration)
- [ ] ~~[Advanced configuration](#advanced-configuration)~~
- [ ] ~~[Changelog](#changelog)~~
- [ ] ~~[Contributions](#contributions)~~

***

## Getting Started
### Install
**Warning:** make sure you're inside the main hexo directory before starting this guide.

A default Hexo installation will include a markdown renderer plugin which uses `marked`, so you will have to remove it if you want to use `hexo-renderer-markdown-it`.
``` PowerShell
$ npm un hexo-renderer-marked --save
```

If you have already removed the default renderer, and others you might of added, you can now safely install `hexo-renderer-markdown-it`
``` powershell
$ npm i hexo-renderer-markdown-it --save
```

***

## Simple Configuration
Configuring the renderer is a fairly simple task because all the settings are in the main hexo `_config.yml` file. You just need to open it in your favourite text editor and write down your configuration.

The simplest way to do that is by using the defaults that `markdown-it` already provides. But first, you have to choose the setting you would like to use.

### Default settings
#### Zero
The `Zero` setting disables most of the parser functionality. It should only use this mode if you only need support for *italics* and **bold**. The renderer will not even support all the original [Markdown] functionality.

To enable `zero` mode your `_config.yml` has to look like this:
``` yaml
# Markdown-it config
## Docs: https://github.com/celsomiranda/hexo-renderer-markdown-it/wiki/
markdown: 'zero'
```

#### CommonMark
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
[Markdown-it]: https://github.com/markdown-it/markdown-it
[Hexo]: http://hexo.io/
