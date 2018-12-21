(Pandoc needs to be already installed)


```
pandoc [-t <type>] [-s] [--mathjax[=<url>]] [--slide-level <num>] [<input>] [-o <output>]
```

- `-t <type>`: Defines the output type. In our case `<type>` would be `revealjs`.
- `-s`: Create a standalone file. This will include the necessary HTML code to create the reveal.js presentation.
- `--mathjax[=<url>]`: Include [MathJax](https://www.mathjax.org/) for math rendering. If no url is given, mathjax hosted on [mathjax.org](https://www.mathjax.org/) gets used.
- `--slide-level <num>`: Defines which level of header creates a subslide. For Detailed Information and usage see [Slide levels](#Slide-levels)
- `<input>`: Input file(s). If multiple input sources are given, they get merged in a resulting presentation. Metadata may be added as a YAML file
- `-o <output>`: Output file

## Slide levels

The slide level gets defined with the optional parameter `--slide-level <num>`, where `<num>` defines the slide level.

Because this parameter seems to be a bit [buggy](https://github.com/jgm/pandoc/issues/5168), I would recommand not use a number without a header on the same level.

The slide level seperates between sections and content. Headers with the lowest level create section slides. These can't contain content. So all content before the sldie level gets truncated.

Setting the slide level to match the lowest available header removes sections and creates a presentation with only simple slides. Subslides aren't available in this configuration!

If the slide level is not specified it is set to the second lowest detected header level. If only one header level is detected it is set to this level.