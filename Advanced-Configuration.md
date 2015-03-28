With `hexo-renderer-markdown-it` you're able to pass very specific configurations to the [Markdown-it] parser.

## Available Settings (Explained)
### html
The `html` setting defines whether or not HTML content inside the document should be escaped or passed to the final result.

``` yaml
html: true # Doesn't escape HTML content
    ## OR
html: false # Escapes HTML content so the tags will appear as text.
```

### xhtmlOut
The `xhtmlOut` setting defines whether the parser will export fully XHTML compatible tags. This only needs to be `true` for complete [CommonMark] support.

``` yaml
xhtmlOut: true # Parser produces fully XHTML compliant code.
               # Ex: A line breaks will be <br />
    ## OR
xhtmlOut: false # Parser will not produce XHTML compliant code.
                # Ex: A line break will be <br>
```

### breaks
Makes line breaks in the source file will be parsed into `<br>` tags. So every time you press the `Enter` key you will create a line break, which is not the default Markdown, CommonMark, or GFM behaviour.

``` yaml
breaks: true # Parser produces `<br>` tags every time there is a line break in the source document.
    ## OR
breaks: false # Parser will ignore line breaks in the source document.
              #Default double line break creates paragraph is still supported
```

### linkify
The parser has the ability to inline links pasted directly into the text. If you write a piece of text that looks like a link it will be rendered as `<a src="http://example.com">http://example.com</a>`.

``` yaml
linkify: true # Returns text links as proper links inlined with the paragraph.
    ## OR
linkify: false # Returns text links as text.
```

### typographer
This is enables the substitution for common typography elements like &copy;, curly quotes, dashes, etc.

``` yaml
typographer: true # Substitution of common typographical elements will take place.
    ## OR
typographer: false # No substitution, so dumb quotes will remain dumb quotes, etc.
```

### quotes
Defines the double and single quotes used for substituting dumb quotes if typographer is set to `true`.

``` yaml
quotes: '“”‘’' # "double" will be turned into “single”
               # 'single' will be turned into ‘single’
    ## OR
quotes: '«»“”' # "double" will be turned into «single»
               # 'single' will be turned into “single”
```

### Example configuration
``` yaml
# Markdown-it config
## Docs: https://github.com/celsomiranda/hexo-renderer-markdown-it/wiki
markdown:
  render:
    html: true
    xhtmlOut: false
    breaks: false
    linkify: true
    typographer: true
    quotes: '“”‘’'
```

## Header Anchors
Header anchors enable you to automatically create ID's for the headings so you can link back to them. This introduces a limitation though. 

If you use the same exact title, even if across different heading levels you create a DOM collision, because an ID should be unique to an element.

Enable them in the global `_config.yml` like so:

``` yaml
markdown:
  anchors:
    level: 2           # Minimum level for ID creation. Only creates ID's from that level and down. [h2, - , h6]
    slugify            # `NO VALUE!` Uses the slugify function to make the id's into slugs. (Don't remove) 
    permalink: false              # If `true`, creates an anchor tag with a permalink besides the heading.
    permalinkClass: header-anchor # Class used for the permalink anchor tag.
    permalinkSymbol: ¶            # The symbol used to make the permalink

```

## Plugins
As of now, there are three plugins available.

- footnotes
- sub
- sup

These can be enabled in the global `_config.yml` like so:
``` yaml
markdown:
  plugins:
    - markdown-it-footnote
    - markdown-it-sub
    - markdown-it-sup
```

## All options configuration
``` yaml
# Markdown-it config
## Docs: https://github.com/celsomiranda/hexo-renderer-markdown-it/wiki
markdown:
  render:
    html: true
    xhtmlOut: false
    breaks: true
    linkify: true
    typographer: true
    quotes: '“”‘’'
  plugins:
    - markdown-it-footnote
    - markdown-it-sup
    - markdown-it-sub
  anchors:
    level: 2
    permalink: true
    permalinkClass: header-anchor
    permalinkSymbol: ¶
```
[Markdown-it]: https://github.com/markdown-it/markdown-it