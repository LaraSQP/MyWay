# MyWay

MyWay is an opinionated code formatter with no options.

It lays out your code in one fixed style: it indents, aligns and spaces, and it adds blank lines where the style calls for them.

It never changes what your code does and you decide where lines wrap.

## Languages

- PHP
- GDScript
- JSON and JSONC
- JavaScript
- HTML
- CSS

Each language has its own style, described in the `*-rules.md` files in the `rules` folder.

## What you can download

### myway-core.exe

A command-line formatter for Windows. It reads source from standard input and writes the formatted result to standard output.

    myway-core -L=<language> < input > output

`<language>` is one of the supported languages. `myway-core -V` prints the version, and running it with no arguments prints help. If the input is invalid, it reports the line and column and writes no output.

### MyWay for vsCode (.vsix)

A vsCode extension that formats files with `myway-core.exe`, so "Format Document" uses the MyWay style.

Install it with `Extensions > ... > Install from VSIX`

The extension includes the formatter.

To use your own copy instead, set `myway-core.exePath` in the settings to its full path.

To make MyWay the default formatter for a language, add one or several of the following to your settings:

	"[php]"        : { "editor.defaultFormatter": "LaraSQP.myway-vscode" },
	"[gdscript]"   : { "editor.defaultFormatter": "LaraSQP.myway-vscode" },
	"[jsonc]"      : { "editor.defaultFormatter": "LaraSQP.myway-vscode" },
	"[json]"       : { "editor.defaultFormatter": "LaraSQP.myway-vscode" },
	"[javascript]" : { "editor.defaultFormatter": "LaraSQP.myway-vscode" },
	"[html]"       : { "editor.defaultFormatter": "LaraSQP.myway-vscode" },
	"[css]"        : { "editor.defaultFormatter": "LaraSQP.myway-vscode" },

## License

**MyWay** is released under this [license](LICENSE).
