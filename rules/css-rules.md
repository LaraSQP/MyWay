# CSS rules

`-L=css` (for `.css`). Derived from `models/` (`app.css`, `edge-cases.css`, `progressions.css`). Rules marked **proposed** are not shown by the models. They come from the other languages and are open to change. Plain CSS only: scss and less are not supported.

## Principle
The formatter spaces, indents and aligns. It breaks lines in one place only: it puts the braces of rules on their own line. It also adds blank lines around rules. It never joins lines. A rule written on one line stays on one line, and so do values and selector lists. Three tokens are added (see "Tokens added" below), and no other token is added, removed or changed.

## Never touched
- Property names, values, numbers (`.5` stays `.5`), colors and their case, units, quote style, escapes.
- Selectors and at-rule names, apart from the spacing described below.
- Comment text. Comments stay as written, including continuation lines of a `/* */` comment.
- The contents of strings and of `url()`.
- Custom property values (`--x : ...`), apart from bracket spacing and the colon. A `/` there is not spaced.
- The author's line breaks, apart from the own-line braces below. Existing blank lines are never removed (a whitespace-only line becomes empty).
- A UTF-8 byte-order mark and CRLF/LF line endings are preserved as found, including mixed endings. A line break the formatter adds uses the ending of the line it splits. A missing final newline is not added.

## Tokens added
- The last declaration of a rule gets its `;` when it lacks one and the rule has its braces on their own lines. It goes right after the value (and after `!important`) and before a comment. One-line rules are not changed. A declaration with no value, or a custom property whose value contains `{ }`, is left alone. At-rule statements such as `@import` are never given a `;`.
- Unquoted `url( x )` gets one space inside the parentheses: `url(a.png)` becomes `url( a.png )`, `url()` stays. The text inside is never changed.
- A top-level `/` in a declaration value gets one space on each side (contexts below).

## Spacing
- Non-empty `( )` and `[ ]`: one space inside: `var( --x )`, `:not( .flat )`, `[ type = "text" ]`. Empty `()` is tight.
- A function name hugs its parenthesis: `calc( 1px )`, `format( "woff2" )`, `:has( img )`, `url( "x" )`.
- In an at-rule prelude a space goes before `(` after the at-keyword, after `and`, `or`, `not`, `only` and after `)`: `@media ( min-width : 600px ) and ( max-width : 1200px )`, `@supports ( display : grid ) and ( not ( display : inline-grid ) )`. The colon inside those brackets is spaced on both sides.
- Declarations are `property : value`, always with a space on each side of the colon, also when a declaration is alone. A value that starts on the next line leaves the colon at the end of its line.
- No space before `,` or `;`, one space after a comma. A space after `)` when a word or string follows: `url( a.woff ) format( "woff" )`.
- `!important`: one space before the `!`, none after it.
- Attribute selectors: one space around every operator: `[ href ^= "http" ]`, `[ lang |= en ]`, `[ type = text ]`. Operators are `=`, `~=`, `|=`, `^=`, `$=` and `*=`.
- Combinators `>`, `+` and `~`: one space each side, outside brackets, and inside `:not()`, `:is()`, `:where()`, `:has()` and `:matches()`. Other brackets, such as `:nth-child( 2n+1 )`, are left as written. The descendant combinator (a space) stays one space where the author wrote whitespace, and stays tight where there was none.
- Runs of spaces collapse to one, outside strings, `url()` and comments.
- Trailing comments: at least one space after the code.
- One-line rules: `selector { declaration : value; other : value }`, one space inside the braces and after each `;`. An empty `{}` or `{ }` stays as written.
- **Slash** in a declaration value: `16px/1.5` becomes `16px / 1.5`. The properties and contexts where it applies (whitespace around `/` is always legal there):
  - `font`: `font : 16px / 1.5 var( --font-main )`
  - `grid-area`, `grid-row`, `grid-column`, `grid-template`: `grid-area : 1 / 3 / 2 / 4`
  - `aspect-ratio`: `aspect-ratio : 16 / 9`
  - `border-radius` and its longhands: `border-radius : 50% / 10%`
  - `background`, `mask` and similar: `background : center / cover no-repeat`
  - the color functions `rgb`, `rgba`, `hsl`, `hsla`, `hwb`, `lab`, `lch`, `oklab`, `oklch`, `color`: `rgb( 0 0 0 / 20% )`
  - `calc( 100% / 8 )` and other math functions, and any other property
  - not applied: inside `url()` and strings, in comments, in custom property values (`--raw : 1/2`), in at-rule preludes such as `@media ( aspect-ratio : 16/9 )` and `@import`, and in selectors.

## Indentation
- One tab per level. Padding from the left margin is tabs while a tab (4 columns) fits, then spaces. Padding inside a line is spaces only.
- A rule's declarations are one tab in from its `{`, and the `}` is at the rule's indent. The rules inside `@media`, `@supports`, `@layer`, `@container` and `@keyframes` are one tab in.
- Selector lists: each line after a comma starts at the rule's indent. Any other continuation line of a prelude is one tab in.
- A value that continues on the next lines continues under the first character of the value, which is the padded colon column plus two: `transition` and `grid-template-areas` in `edge-cases.css`.
- Comment lines take the indent of the block they are in.

## Alignment
A block is consecutive declarations at the same indent with no blank line between them. A declaration continued over several lines belongs to the block. **A comment line inside a block does not end it** (unlike JavaScript), so the colons line up across it. A blank line ends it.
- Declarations: the colons of consecutive declarations line up. The longest property gets one space before its colon. A lone declaration is `property : value`.
```
display         : flex;
justify-content : center;
```
- Attribute selectors: on consecutive selector lines that contain an attribute operator, the end of the first operator lines up (names are padded, so operators are right-aligned). A line without an attribute is skipped without ending the group. The `[` is never moved: a space before it would turn it into a descendant combinator.
```
input[ type    = text ],
a[ href       ^= "http" ],
li[ data-tags ~= new ]
```
- One-line rules: the `{` of consecutive one-line rules (no blank line between) lines up.
```
from { opacity : 0 }
50%  { opacity : .5 }
to   { opacity : 1 }
```
- Trailing comments: on consecutive lines they line up. The shared column is the largest, over the lines, of the end of the code plus the author's gap (at least one space). A comment on a lone line keeps its gap.

## Line breaks and blank lines
- Allman braces: the `{` of a rule or at-rule goes on its own line, at the indent of the selector. A comment after it stays on that line. A rule that has its `{` and `}` on one line is left as written. A `{` that is followed by code while its `}` is on another line is split like any other rule, so the first declaration goes on its own line. A `}` is never moved: a `}` written after a declaration stays on that line.
- A rule with braces on their own lines (also `@media` and the like) has at least one blank line above and below. A comment directly above it belongs to it, so the blank goes above the comment. Consecutive one-line rules, `@charset` and `@import` lines get none.
- A blank line is never added right after an opening line, before a closing brace or at the start of the file. Existing blank lines are never removed or changed.
- Left to the author: blank lines between declarations, grouping, extra blank lines.

## File
- Tabs only for indentation. No trailing whitespace on code lines.
- Invalid UTF-8, an unterminated string, comment or `url(`, an unmatched or mismatched bracket or brace, a statement in a rule list without a block, or a stray `;` is reported as `line:col message` and nothing is formatted.

# Open items

Not decided yet. Each says what the formatter does today.

- **Not covered by the models:** `@layer`, `@container`, `@page`, `@property`, nested rules and `&` follow the proposed rules above. Native CSS nesting is formatted like any rule, nothing more.
- **Slash contexts the models do not show:** `grid-area`, `aspect-ratio`, `border-radius`, `background` and `calc` each need a line in `edge-cases.css` (see the unit tests in `tests/test_main.cpp` and `tests/fixtures/css/slash.in.css`).
- **Comments:** trailing comments are covered by unit tests only, no model has one. A comment inside a selector list stays where it is.
- **Several rules on one line** (minified input): each rule goes on its own line, so a line is split there.
- **Attribute selectors in one line:** `a[ href ^= "x" ], b[ c = d ]` on one line is spaced but not aligned.
