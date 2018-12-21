(Pandoc needs to be already installed)

# Pandoc parameter Syntax

```
pandoc [-t <type>] [-s] [--mathjax[=<url>]] [--slide-level <num>] [<variables>] [<input>] [-o <output>]
```

- `-t <type>`: Defines the output type. In our case `<type>` would be `revealjs`.
- `-s`: Create a standalone file. This will include the necessary HTML code to create the reveal.js presentation.
- `--mathjax[=<url>]`: Include [MathJax](https://www.mathjax.org/) for math rendering. If no url is given, mathjax hosted on [mathjax.org](https://www.mathjax.org/) gets used.
- `--slide-level <num>`: Defines which level of header creates a subslide. For Detailed Information and usage see [Slide levels](#Slide-levels)
- `<variables>`: Additional configuratiuon can be set via Variables. For Detailed Information and usage see [Variables](#Variables)
- `<input>`: Input file(s). If multiple input sources are given, they get merged in a resulting presentation. Metadata may be added as a yaml file
- `-o <output>`: Output file

## Slide levels

The slide level gets defined with the optional parameter `--slide-level <num>`, where `<num>` defines the slide level.

Because this parameter seems to be a bit [buggy](https://github.com/jgm/pandoc/issues/5168), I would recommand not use a number without a header on the same level.

The slide level seperates between sections and content. Headers with the lowest level create section slides. These can't contain content. So all content before the sldie level gets truncated.

Setting the slide level to match the lowest available header removes sections and creates a presentation with only simple slides. Subslides aren't available in this configuration!

If the slide level is not specified it is set to the second lowest detected header level. If only one header level is detected it is set to this level.

## Variables

Additional configuration is possible via variables. These have following syntax:

```
-V <name>[=<value>]
```

- `name`: Name of the Variable
- `value`: Value of the variable (optional, depends on variable)

Variables can also be defined with yaml metadata:

```
<name>: <value>
```

In yaml metadata a value is requiered. If the variable doesn't need a value, the value doesn't matter. I would recommend using `true` in this case.

# Additional Configuration with variables

All variables can be found in the [reveal.js template](https://github.com/jgm/pandoc/blob/master/data/templates/default.revealjs).

## Theme

Sets the used theme. Additional themes can be added in the reveal.js `css/theme` folder as css files.

Following themes are available with reveal.js as default:

- beige
- black
- blood
- league
- moon
- night
- serif
- simple
- sky
- solarized
- white

If no theme is specified the black theme is used.

## revealjs-url

This url specifies the used reveal.js installation. The url must point to the folder containing the `lib` and `css`folder.

A local installation is required to if the presentation should work offline. If offline usage is not requiered a CDN can be used instead of a offline installation. e.g.: <https://cdnjs.cloudflare.com/ajax/libs/reveal.js/3.7.0/>

A url must be given to produce a working reveal.js presentation.

## slideNumber

Enables slide numbering if set.