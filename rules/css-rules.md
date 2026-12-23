# CSS rules

`-L=css` (for `.css`). Derived from `models/` (`app.css`, `edge-cases.css`, `progressions.css`). Rules marked **proposed** are not shown by the models. They come from the other languages and are open to change. Every rule below has an example. The first block is what the author may write, the second block is what the formatter returns. Plain CSS only: scss and less are not supported.

## Principle
The formatter spaces, indents and aligns. It breaks lines in one place only: it puts the braces of rules on their own line. It also adds blank lines around rules. It never joins lines. A rule written on one line stays on one line, and so do values and selector lists. Three tokens are added (see "Tokens added" below), and no other token is added, removed or changed.

## Never touched
- Property names, values, numbers (`.5` stays `.5`), colors and their case, units, quote style, escapes.

```css
a{COLOR:#FFF;margin:.5em;content:'x';width:10PX}
```
```css
a { COLOR : #FFF; margin : .5em; content : 'x'; width : 10PX }
```

- Selectors and at-rule names, apart from the spacing described below.

```css
A:HOVER , .B{color:red}
```
```css
A:HOVER, .B { color : red }
```

- Comment text. Comments stay as written, including continuation lines of a `/* */` comment.

```css
/*   keep
     this */
a { color : red }
```
```css
/*   keep
     this */
a { color : red }
```

- The contents of strings and of `url()`.

```css
a { content : "a  b";background : url( 'x  y.png' ) }
```
```css
a { content : "a  b"; background : url( 'x  y.png' ) }
```

- Custom property values (`--x : ...`), apart from bracket spacing and the colon. A `/` there is not spaced.

```css
a
{
	--x:1/2;
	--y : calc( 1px+2px );
}
```
```css
a
{
	--x : 1/2;
	--y : calc( 1px+2px );
}
```

- The author's line breaks, apart from the own-line braces below. Existing blank lines are never removed (a whitespace-only line becomes empty).

```css
a
{
	color : red;

	margin : 0;
}
```
```css
a
{
	color : red;

	margin : 0;
}
```

- A UTF-8 byte-order mark and CRLF/LF line endings are preserved as found, including mixed endings. A line break the formatter adds uses the ending of the line it splits. A missing final newline is not added.

## Tokens added
- The last declaration of a rule gets its `;` when it lacks one and the rule has its braces on their own lines. It goes right after the value (and after `!important`) and before a comment. One-line rules are not changed. A declaration with no value, or a custom property whose value contains `{ }`, is left alone. At-rule statements such as `@import` are never given a `;`.

```css
a
{
	color : red;
	margin : 0
}

b { color : red }
```
```css
a
{
	color  : red;
	margin : 0;
}

b { color : red }
```

- Unquoted `url( x )` gets one space inside the parentheses: `url(a.png)` becomes `url( a.png )`, `url()` stays. The text inside is never changed.

```css
a
{
	background : url(a.png);
	content : url();
	mask : url( "b.png" );
}
```
```css
a
{
	background : url( a.png );
	content    : url();
	mask       : url( "b.png" );
}
```

- A top-level `/` in a declaration value gets one space on each side (contexts below).

```css
a
{
	font : 16px/1.5 serif;
}
```
```css
a
{
	font : 16px / 1.5 serif;
}
```

## Spacing
- Non-empty `( )` and `[ ]`: one space inside: `var( --x )`, `:not( .flat )`, `[ type = "text" ]`. Empty `()` is tight.

```css
a:not(.flat)
{
	width : var(--x);
}
input[type="text"]
{
	color : red;
}
b:is()
{
	color : red;
}
```
```css
a:not( .flat )
{
	width : var( --x );
}

input[ type = "text" ]
{
	color : red;
}

b:is()
{
	color : red;
}
```

- A function name hugs its parenthesis: `calc( 1px )`, `format( "woff2" )`, `:has( img )`, `url( "x" )`.

```css
a
{
	width : calc(1px);
	src : url( "x" ) format("woff2");
}
a:has(img)
{
	color : red;
}
```
```css
a
{
	width : calc( 1px );
	src   : url( "x" ) format( "woff2" );
}

a:has( img )
{
	color : red;
}
```

- In an at-rule prelude a space goes before `(` after the at-keyword, after `and`, `or`, `not`, `only` and after `)`: `@media ( min-width : 600px ) and ( max-width : 1200px )`, `@supports ( display : grid ) and ( not ( display : inline-grid ) )`. The colon inside those brackets is spaced on both sides.

```css
@media(min-width:600px) and (max-width:1200px)
{
	a
	{
		color : red;
	}
}
@supports(display:grid) and (not (display:inline-grid))
{
	a
	{
		color : red;
	}
}
```
```css
@media ( min-width : 600px ) and ( max-width : 1200px )
{
	a
	{
		color : red;
	}
}

@supports ( display : grid ) and ( not ( display : inline-grid ) )
{
	a
	{
		color : red;
	}
}
```

- Declarations are `property : value`, always with a space on each side of the colon, also when a declaration is alone. A value that starts on the next line leaves the colon at the end of its line.

```css
a
{
	color:red;
}
b
{
	transition :
		color 1s;
}
```
```css
a
{
	color : red;
}

b
{
	transition :
				 color 1s;
}
```

- No space before `,` or `;`, one space after a comma. A space after `)` when a word or string follows: `url( a.woff ) format( "woff" )`.

```css
a
{
	font-family : Arial ,serif ;
	src : url( a.woff )format("woff");
}
```
```css
a
{
	font-family : Arial, serif;
	src         : url( a.woff ) format( "woff" );
}
```

- `!important`: one space before the `!`, none after it.

```css
a
{
	color : red!important;
	margin : 0 ! important;
}
```
```css
a
{
	color  : red !important;
	margin : 0 !important;
}
```

- Attribute selectors: one space around every operator: `[ href ^= "http" ]`, `[ lang |= en ]`, `[ type = text ]`. Operators are `=`, `~=`, `|=`, `^=`, `$=` and `*=`.

```css
a[href^="http"] , b[lang|=en] , c[type=text] , d[x~=y] , e[x$=y] , f[x*=y]
{
	color : red;
}
```
```css
a[ href ^= "http" ], b[ lang |= en ], c[ type = text ], d[ x ~= y ], e[ x $= y ], f[ x *= y ]
{
	color : red;
}
```

- Combinators `>`, `+` and `~`: one space each side, outside brackets, and inside `:not()`, `:is()`, `:where()`, `:has()` and `:matches()`. Other brackets, such as `:nth-child( 2n+1 )`, are left as written. The descendant combinator (a space) stays one space where the author wrote whitespace, and stays tight where there was none.

```css
a>b+c~d
{
	color : red;
}
a:not(.x>.y)
{
	color : red;
}
e:nth-child(2n+1)
{
	color : red;
}
ul li
{
	color : red;
}
```
```css
a > b + c ~ d
{
	color : red;
}

a:not( .x > .y )
{
	color : red;
}

e:nth-child( 2n+1 )
{
	color : red;
}

ul li
{
	color : red;
}
```

- Runs of spaces collapse to one, outside strings, `url()` and comments.

```css
a   .b
{
	margin :   0    1px;
	content : "a   b";
}
```
```css
a .b
{
	margin  : 0 1px;
	content : "a   b";
}
```

- Trailing comments: at least one space after the code.

```css
a
{
	color : red;/* note */
}
```
```css
a
{
	color : red; /* note */
}
```

- One-line rules: `selector { declaration : value; other : value }`, one space inside the braces and after each `;`. An empty `{}` or `{ }` stays as written.

```css
a{color:red;margin:0}
b { }
c {}
```
```css
a { color : red; margin : 0 }
b { }
c {}
```

- **Slash** in a declaration value: `16px/1.5` becomes `16px / 1.5`. The properties and contexts where it applies (whitespace around `/` is always legal there):
  - `font`: `font : 16px / 1.5 var( --font-main )`

```css
a
{
	font : 16px/1.5 var( --font-main );
}
```
```css
a
{
	font : 16px / 1.5 var( --font-main );
}
```

  - `grid-area`, `grid-row`, `grid-column`, `grid-template`: `grid-area : 1 / 3 / 2 / 4`

```css
a
{
	grid-area : 1/3/2/4;
}
```
```css
a
{
	grid-area : 1 / 3 / 2 / 4;
}
```

  - `aspect-ratio`: `aspect-ratio : 16 / 9`

```css
a
{
	aspect-ratio : 16/9;
}
```
```css
a
{
	aspect-ratio : 16 / 9;
}
```

  - `border-radius` and its longhands: `border-radius : 50% / 10%`

```css
a
{
	border-radius : 50%/10%;
}
```
```css
a
{
	border-radius : 50% / 10%;
}
```

  - `background`, `mask` and similar: `background : center / cover no-repeat`

```css
a
{
	background : center/cover no-repeat;
}
```
```css
a
{
	background : center / cover no-repeat;
}
```

  - the color functions `rgb`, `rgba`, `hsl`, `hsla`, `hwb`, `lab`, `lch`, `oklab`, `oklch`, `color`: `rgb( 0 0 0 / 20% )`

```css
a
{
	color : rgb( 0 0 0/20% );
}
```
```css
a
{
	color : rgb( 0 0 0 / 20% );
}
```

  - `calc( 100% / 8 )` and other math functions, and any other property

```css
a
{
	width : calc( 100%/8 );
	foo : 1/2;
}
```
```css
a
{
	width : calc( 100% / 8 );
	foo   : 1 / 2;
}
```

  - not applied: inside `url()` and strings, in comments, in custom property values (`--raw : 1/2`), in at-rule preludes such as `@media ( aspect-ratio : 16/9 )` and `@import`, and in selectors.

```css
a
{
	background : url( a/b.png );
	content : "1/2";
	--raw : 1/2;
}
@media ( aspect-ratio : 16/9 )
{
	b
	{
		color : red;
	}
}
```
```css
a
{
	background : url( a/b.png );
	content    : "1/2";
	--raw      : 1/2;
}

@media ( aspect-ratio : 16/9 )
{
	b
	{
		color : red;
	}
}
```

## Indentation
- One tab per level. Padding from the left margin is tabs while a tab (4 columns) fits, then spaces. Padding inside a line is spaces only.

```css
a
{
        color : red;
}
@media print
{
a
{
color : red;
}
}
```
```css
a
{
	color : red;
}

@media print
{
	a
	{
		color : red;
	}
}
```

- A rule's declarations are one tab in from its `{`, and the `}` is at the rule's indent. The rules inside `@media`, `@supports`, `@layer`, `@container` and `@keyframes` are one tab in.

```css
@media print
{
	a
	{
	color : red;
	}
}
@keyframes x
{
from
{
opacity : 0;
}
}
```
```css
@media print
{
	a
	{
		color : red;
	}
}

@keyframes x
{
	from
	{
		opacity : 0;
	}
}
```

- Selector lists: each line after a comma starts at the rule's indent. Any other continuation line of a prelude is one tab in.

```css
a,
   b,
   c
{
	color : red;
}
d
.e
{
	color : red;
}
```
```css
a,
b,
c
{
	color : red;
}

d
	.e
{
	color : red;
}
```

- A value that continues on the next lines continues under the first character of the value, which is the padded colon column plus two: `transition` and `grid-template-areas` in `edge-cases.css`.

```css
a
{
	transition : color 1s,
	background 2s;
	grid-template-areas : "a b"
	"c d";
}
```
```css
a
{
	transition          : color 1s,
						  background 2s;
	grid-template-areas : "a b"
						  "c d";
}
```

- Comment lines take the indent of the block they are in.

```css
a
{
/* first */
	color : red;
        /* second */
	margin : 0;
}
```
```css
a
{
	/* first */
	color  : red;
	/* second */
	margin : 0;
}
```

## Alignment
A block is consecutive declarations at the same indent with no blank line between them. A declaration continued over several lines belongs to the block. **A comment line inside a block does not end it** (unlike JavaScript), so the colons line up across it. A blank line ends it.
- Declarations: the colons of consecutive declarations line up. The longest property gets one space before its colon. A lone declaration is `property : value`.

```css
a
{
	display : flex;
	justify-content : center;
}

b
{
	color:red;
}
```
```css
a
{
	display         : flex;
	justify-content : center;
}

b
{
	color : red;
}
```

- Attribute selectors: on consecutive selector lines that contain an attribute operator, the end of the first operator lines up (names are padded, so operators are right-aligned). A line without an attribute is skipped without ending the group. The `[` is never moved: a space before it would turn it into a descendant combinator.

```css
input[type=text],
a[href^="http"],
li[data-tags~=new]
{
	color : red;
}
```
```css
input[ type    = text ],
a[ href       ^= "http" ],
li[ data-tags ~= new ]
{
	color : red;
}
```

- One-line rules: the `{` of consecutive one-line rules (no blank line between) lines up.

```css
from{opacity:0}
50%{opacity:.5}
to{opacity:1}
```
```css
from { opacity : 0 }
50%  { opacity : .5 }
to   { opacity : 1 }
```

- Trailing comments: on consecutive lines they line up. The shared column is the largest, over the lines, of the end of the code plus the author's gap (at least one space). A comment on a lone line keeps its gap.

```css
a
{
	color : red; /* one */
	margin : 0; /* two */
	padding : 0;    /* three */
}
```
```css
a
{
	color   : red;  /* one */
	margin  : 0;    /* two */
	padding : 0;    /* three */
}
```

## Line breaks and blank lines
- Allman braces: the `{` of a rule or at-rule goes on its own line, at the indent of the selector. A comment after it stays on that line. A rule that has its `{` and `}` on one line is left as written. A `{` that is followed by code while its `}` is on another line is split like any other rule, so the first declaration goes on its own line. A `}` is never moved: a `}` written after a declaration stays on that line.

```css
a { /* note */
	color : red;
}
@media print {
	b {
		color : red;
	}
}
c { color : red;
	margin : 0;
}
d
{
	color : red; }
```
```css
a
{ /* note */
	color : red;
}

@media print
{
	b
	{
		color : red;
	}
}

c
{
	color  : red;
	margin : 0;
}

d
{
	color : red; }
```

- A rule with braces on their own lines (also `@media` and the like) has at least one blank line above and below. A comment directly above it belongs to it, so the blank goes above the comment. Consecutive one-line rules, `@charset` and `@import` lines get none.

```css
@import 'a.css';
@import 'b.css';
a
{
	color : red;
}
/* about b */
b
{
	color : red;
}
c { color : red }
d { color : red }
```
```css
@import 'a.css';
@import 'b.css';

a
{
	color : red;
}

/* about b */
b
{
	color : red;
}

c { color : red }
d { color : red }
```

- A blank line is never added right after an opening line, before a closing brace or at the start of the file. Existing blank lines are never removed or changed.

```css
a
{
	color : red;
}
@media print
{
	b
	{
		color : red;
	}
}
```
```css
a
{
	color : red;
}

@media print
{
	b
	{
		color : red;
	}
}
```

- Left to the author: blank lines between declarations, grouping, extra blank lines.

```css
a
{
	color : red;
	margin : 0;

	padding : 0;
}
```
```css
a
{
	color  : red;
	margin : 0;

	padding : 0;
}
```

## File
- Tabs only for indentation. No trailing whitespace on code lines.

```css
a
{
        color : red;   
}
```
```css
a
{
	color : red;
}
```

- Invalid UTF-8, an unterminated string, comment or `url(`, an unmatched or mismatched bracket or brace, a statement in a rule list without a block, or a stray `;` is reported as `line:col message` and nothing is formatted.

# Open items

Not decided yet. Each says what the formatter does today.

- **Not covered by the models:** `@layer`, `@container`, `@page`, `@property`, nested rules and `&` follow the proposed rules above. Native CSS nesting is formatted like any rule, nothing more.
- **Slash contexts the models do not show:** `grid-area`, `aspect-ratio`, `border-radius`, `background` and `calc` each need a line in `edge-cases.css` (see the unit tests in `tests/test_main.cpp` and `tests/fixtures/css/slash.in.css`).
- **Comments:** trailing comments are covered by unit tests only, no model has one. A comment inside a selector list stays where it is.
- **Several rules on one line** (minified input): each rule goes on its own line, so a line is split there.
- **Attribute selectors in one line:** `a[ href ^= "x" ], b[ c = d ]` on one line is spaced but not aligned.
