# HTML rules

`-L=html` (for `.html` and `.htm`). Derived from `models/` (`structure.html`, `attributes.html`, `inline.html`, `embedded.html`, `special.html`). Rules marked **proposed** are not shown by the models. Every rule below has an example. The first block is what the author may write, the second block is what the formatter returns.

## Principle
The formatter indents, spaces and aligns. It never joins lines and never moves a tag, attribute, text or comment to another line. It adds blank lines in a few places only (see "Blank lines"). Tags, attribute values, names and their case, quotes, entities and text are never changed.

## Never touched
- Text, entities, comment text (also its continuation lines), `<!DOCTYPE>`, `<?xml ?>` and CDATA (also the spacing inside them), and the case of tag and attribute names.

```html
<!DOCTYPE html>
<P CLASS='x'>Fish &amp;   chips</P>
<!-- a
       b -->
```
```html
<!DOCTYPE html>
<P CLASS = 'x'>Fish &amp;   chips</P>
<!-- a
       b -->
```

- A `pre` or `textarea`, tags included: the whole element stays exactly where and how it was written.

```html
<div>
<pre>
  keep   this
</pre>
<textarea>
   and   this</textarea>
</div>
```
```html
<div>
<pre>
  keep   this
</pre>
<textarea>
   and   this</textarea>
</div>
```

- Attribute values, quotes, unquoted values and attributes without a value (`disabled`). A value that spans lines is content.

```html
<input type=text disabled value='a  b'>
```
```html
<input type = text disabled value = 'a  b'>
```

- Several tags on one line, and the gaps between them, stay as written. Existing blank lines are never removed (a whitespace-only line becomes empty).

```html
<p><b>x</b>   <i>y</i></p>

<p>z</p>
```
```html
<p><b>x</b>   <i>y</i></p>

<p>z</p>
```

- A UTF-8 byte-order mark and the line endings are kept as found, also inside delegated content. A missing final newline is not added.

## Indentation
- One tab per level. Padding inside a line is spaces.

```html
<ul>
<li>a</li>
<li>
<span>b</span>
</li>
</ul>
<p>x<br>
y</p>
```
```html
<ul>
	<li>a</li>
	<li>
		<span>b</span>
	</li>
</ul>
<p>x<br>
	y</p>
```

- The end of an element ends its indent: `</ul>` is at the indent of `<ul>`. Void elements (`br`, `img`, `input`, `meta`, `link`, `hr` and the like) and `/>` tags open no level.

```html
<div>
<br>
<img src='a.png'>
<hr/>
</div>
```
```html
<div>
	<br>
	<img src = 'a.png'>
	<hr />
</div>
```

- End tags may be left out for `li`, `p`, `dt`, `dd`, `option`, `optgroup`, `tr`, `td`, `th`, `thead`, `tbody`, `tfoot`, `colgroup`. A new `li`, `p`, `option` and so on ends the open one (a `p` also ends at a block element such as `div` or `ul`), and a closing tag ends them. Nothing is ever added.

```html
<ul>
<li>one
<li>two
</ul>
<p>text
<p>more
```
```html
<ul>
	<li>one
	<li>two
</ul>
<p>text
<p>more
```

- Comment lines and text lines take the indent of the element they are in. The continuation lines of a multi-line comment stay as written.

```html
<div>
<!-- c -->
   text
<!-- multi
   line -->
</div>
```
```html
<div>
	<!-- c -->
	text
	<!-- multi
   line -->
</div>
```

## Spacing
- Attributes are `name = value`, one space each side of `=`, one space between attributes. Runs of spaces collapse.

```html
<a  href="x"   class = "y">t</a>
<br/>
<br>
```
```html
<a href = "x" class = "y">t</a>
<br />
<br>
```

- A self-closing slash has one space before it: `<br />`.

```html
<br/>
<img src="a.png"/>
```
```html
<br />
<img src = "a.png" />
```

- The text of end tags is kept as written.

```html
<div>x</DIV >
```
```html
<div>x</DIV >
```

## Alignment
- **Attributes on consecutive lines.** Consecutive lines at the same indent that each start with a one-line start tag that has attributes line up. The tag names are padded so the first attributes start in one column, then the `=` signs line up, and the values are padded so the second attributes start in one column, and so on. Only the first tag of a line takes part. A line without attributes, a blank line or a change of indent ends the group. An attribute without a value is not padded and does not take part in the columns after it (`attributes.html:6`).

```html
<div>
<input type="text" name="a">
<button class="b" id="c">x</button>
<a href="x">y</a>
<br>
<img src="a.png" alt="z">
</div>
```
```html
<div>
	<input  type  = "text" name = "a">
	<button class = "b"    id   = "c">x</button>
	<a      href  = "x">y</a>
	<br>
	<img src = "a.png" alt = "z">
</div>
```

- **A tag the author broke over lines.** One attribute per line, one tab in, the `=` signs of the attributes that start a line lined up. A `>` or `/>` that starts a line stays at the tag's indent, otherwise it stays at the end of the last attribute. The breaks are the author's: the formatter neither adds nor removes them.

```html
<input
type="text"
  name="a"
   value="b"
>
<img
src="a.png"
alt="x" />
```
```html
<input
	type  = "text"
	name  = "a"
	value = "b"
>
<img
	src = "a.png"
	alt = "x" />
```

- **Trailing comments.** A comment that ends a line, after code, lines up with those on the consecutive lines. The shared column is the largest, over the lines, of the end of the code plus the author's gap (at least one space).

```html
<div>
<p>a</p> <!-- one -->
<p>bbbb</p> <!-- two -->
</div>
```
```html
<div>
	<p>a</p>    <!-- one -->
	<p>bbbb</p> <!-- two -->
</div>
```

## Blank lines
Blank lines are never removed. The formatter adds one in these places only, and models show nothing else:
- Above and below `head` and `body`, also right after `<html>` and before `</html>`. A comment right above `head` or `body` belongs to it, so the blank goes above the comment. Not at the start of the file.

```html
<html>
<!-- top -->
<head>
<title>x</title>
</head>
<body>
<p>y</p>
</body>
</html>
```
```html
<html>

	<!-- top -->
	<head>
		<title>x</title>
	</head>

	<body>
		<p>y</p>
	</body>

</html>
```

- Above and below a style or script element that spans lines, when it has siblings. None right after its parent opens or before its parent closes, and none for one-line or empty ones.

```html
<div>
<p>x</p>
<script>
f();
</script>
<p>y</p>
<style>
a{color:red}
</style>
<script src="a.js"></script>
</div>
```
```html
<div>
	<p>x</p>

	<script>
		f();
	</script>

	<p>y</p>

	<style>
		a { color : red }
	</style>

	<script src = "a.js"></script>
</div>
```

## Style and script
- The content of `style` is formatted by the css formatter. The content of `script` is formatted by the js formatter when it has no `type` or a JavaScript type (`module`, `text/javascript` and the like), and by the json formatter for `application/json`, `application/ld+json` and `importmap`. The formatted lines are indented one tab inside the tag. The tags stay where they are.

```html
<style>
a{color:red;margin:0}
</style>
<script>
let a=f(x);
</script>
<script type="application/json">
{"a":[1,2]}
</script>
```
```html
<style>
	a { color : red; margin : 0 }
</style>

<script>
	let a = f( x );
</script>

<script type = "application/json">
	{ "a": [ 1, 2 ] }
</script>
```

- Only when the content starts on the line after the opening tag and ends on a line before the closing tag. A one-line, glued or empty element stays as written.

```html
<style>a{color:red}</style>
<script></script>
<script>f( 1 )</script>
```
```html
<style>a{color:red}</style>
<script></script>
<script>f( 1 )</script>
```

- Any other `type` (`text/template` and the like): the content stays as written, only the closing tag line is re-indented. **Chosen by the formatter, please check.**

```html
<script type="text/template">
  <b>{{x}}</b>
    </script>
```
```html
<script type = "text/template">
  <b>{{x}}</b>
</script>
```

- JavaScript that contains a backtick (a template literal) stays as written, because indenting a multi-line string would change it.

```html
<script>
let s=`a
   b`;
</script>
```
```html
<script>
let s=`a
   b`;
</script>
```

- Delegated content is dedented by the content indent before it is formatted, so formatting twice gives the same result. Line endings inside it become the ones of the opening tag line.

```html
<div>
<script>
	let a=1;
</script>
</div>
```
```html
<div>
	<script>
		let a = 1;
	</script>
</div>
```

- An error reported by the css, js or json formatter is reported as `line:col message` with the position in the html file. Nothing is formatted.

## File
- Tabs only for indentation. No trailing whitespace on lines the formatter writes.

```html
<div>
        <p>x</p>   
</div>
```
```html
<div>
	<p>x</p>
</div>
```

- An unterminated comment, tag, attribute value or CDATA, an unclosed element, an end tag without its start tag or that does not match the open element, nesting deeper than 256 levels, or invalid UTF-8 is reported as `line:col message` and nothing is formatted.

# Open items

Each says what the formatter does today.

- Other script types keep their content (see above). They could be re-indented one tab like the formatted ones.
- A blank line is not added above a comment that belongs to a style or script element.
- `p` and `li` ended by an end tag that is missing in the middle of unusual nesting follow the lists above, not the full HTML parsing rules.
- Wide characters count one column in alignment.
- Conditional comments are comments, their content is never touched.
