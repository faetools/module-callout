Import the module in the site's configuration, and have the pages render the `head/css` partial of [module-css-bundler](https://github.com/faetools/module-css-bundler) in their head, as the [example site](exampleSite/layouts/_default/baseof.html) does:

```yaml
module:
  imports:
    - path: github.com/faetools/module-callout
```

Then put Markdown into a callout:

```go-html-template
{{< callout color=yellow_background icon=💡 >}}Making a callout is *easy*!{{< /callout >}}
```

- `icon` is an emoji or other text, or the address of an image, one that starts with `http`.
- `color` is a class for the box. [module-color](https://github.com/faetools/module-color), which comes along, has `gray`, `brown`, `orange`, `yellow`, `teal`, `blue`, `purple`, `pink` and `red` for the text, and the same with `_background` for the box.

Both are optional.
