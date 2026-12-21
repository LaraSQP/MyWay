# HTML rules

`-L=html` (for `.html` and `.htm`). Derived from `models/` (`structure.html`, `attributes.html`, `inline.html`, `embedded.html`, `special.html`). Rules marked **proposed** are not shown by the models.

## Principle
The formatter indents, spaces and aligns. It never joins lines and never moves a tag, attribute, text or comment to another line. It adds blank lines in a few places only (see "Blank lines"). Tags, attribute values, names and their case, quotes, entities and text are never changed.

## Never touched
- Text, entities, comment text (also its continuation lines), `<!DOCTYPE>`, `<?xml ?>` and CDATA (also the spacing inside them), and the case of tag and attribute names.
- A `pre` or `textarea`, tags included: the whole element stays exactly where and how it was written.
- Attribute values, quotes, unquoted values and attributes without a value (`disabled`). A value that spans lines is content.
- Several tags on one line, and the gaps between them, stay as written. Existing blank lines are never removed (a whitespace-only line becomes empty).
- A UTF-8 byte-order mark and the line endings are kept as found, also inside delegated content. A missing final newline is not added.

## Indentation
- One tab per level. Padding inside a line is spaces.
- The end of an element ends its indent: `</ul>` is at the indent of `<ul>`. Void elements (`br`, `img`, `input`, `meta`, `link`, `hr` and the like) and `/>` tags open no level.
- End tags may be left out for `li`, `p`, `dt`, `dd`, `option`, `optgroup`, `tr`, `td`, `th`, `thead`, `tbody`, `tfoot`, `colgroup`. A new `li`, `p`, `option` and so on ends the open one (a `p` also ends at a block element such as `div` or `ul`), and a closing tag ends them. Nothing is ever added.
- Comment lines and text lines take the indent of the element they are in. The continuation lines of a multi-line comment stay as written.

## Spacing
- Attributes are `name = value`, one space each side of `=`, one space between attributes. Runs of spaces collapse.
- A self-closing slash has one space before it: `<br />`.
- The text of end tags is kept as written.

## Alignment
- **Attributes on consecutive lines.** Consecutive lines at the same indent that each start with a one-line start tag that has attributes line up. The tag names are padded so the first attributes start in one column, then the `=` signs line up, and the values are padded so the second attributes start in one column, and so on. Only the first tag of a line takes part. A line without attributes, a blank line or a change of indent ends the group. An attribute without a value is not padded and does not take part in the columns after it (`attributes.html:6`).
- **A tag the author broke over lines.** One attribute per line, one tab in, the `=` signs of the attributes that start a line lined up. A `>` or `/>` that starts a line stays at the tag's indent, otherwise it stays at the end of the last attribute. The breaks are the author's: the formatter neither adds nor removes them.
- **Trailing comments.** A comment that ends a line, after code, lines up with those on the consecutive lines. The shared column is the largest, over the lines, of the end of the code plus the author's gap (at least one space).

## Blank lines
Blank lines are never removed. The formatter adds one in these places only, and models show nothing else:
- Above and below `head` and `body`, also right after `<html>` and before `</html>`. A comment right above `head` or `body` belongs to it, so the blank goes above the comment. Not at the start of the file.
- Above and below a style or script element that spans lines, when it has siblings. None right after its parent opens or before its parent closes, and none for one-line or empty ones.

## Style and script
- The content of `style` is formatted by the css formatter. The content of `script` is formatted by the js formatter when it has no `type` or a JavaScript type (`module`, `text/javascript` and the like), and by the json formatter for `application/json`, `application/ld+json` and `importmap`. The formatted lines are indented one tab inside the tag. The tags stay where they are.
- Only when the content starts on the line after the opening tag and ends on a line before the closing tag. A one-line, glued or empty element stays as written.
- Any other `type` (`text/template` and the like): the content stays as written, only the closing tag line is re-indented. **Chosen by the formatter, please check.**
- JavaScript that contains a backtick (a template literal) stays as written, because indenting a multi-line string would change it.
- Delegated content is dedented by the content indent before it is formatted, so formatting twice gives the same result. Line endings inside it become the ones of the opening tag line.
- An error reported by the css, js or json formatter is reported as `line:col message` with the position in the html file. Nothing is formatted.

## File
- Tabs only for indentation. No trailing whitespace on lines the formatter writes.
- An unterminated comment, tag, attribute value or CDATA, an unclosed element, an end tag without its start tag or that does not match the open element, nesting deeper than 256 levels, or invalid UTF-8 is reported as `line:col message` and nothing is formatted.

# Open items

Each says what the formatter does today.

- Other script types keep their content (see above). They could be re-indented one tab like the formatted ones.
- A blank line is not added above a comment that belongs to a style or script element.
- `p` and `li` ended by an end tag that is missing in the middle of unusual nesting follow the lists above, not the full HTML parsing rules.
- Wide characters count one column in alignment.
- Conditional comments are comments, their content is never touched.
