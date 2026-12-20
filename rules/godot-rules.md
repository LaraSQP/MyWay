# GDScript rules

Derived from `model/`. Layout only: code is never changed.

## Never touched
- Strings (including quote style), comment text, trailing commas, `and`/`&&`, `or`/`||`.
- The author's line breaks. `match` arms and `if` bodies are never joined or split.
- Block indentation (tabs), except where the rules below say otherwise.
- Kept as one token: `$Node/Path`, `%Unique`, `&"name"`, `^"path"`, `r"raw"`. `: =` is read as `:=`.

## Spacing
- Non-empty `( )`, `[ ]`, `{ }`: one space inside. Empty ones are tight: `()`, `[]`, `{}`.
- A call or index hugs its name: `f( x )`, `a[ i ]`. `.` has no space on either side.
- `if`, `elif`, `while`, `func` hug their parenthesis: `if( a ) && ( b ):`, `func( x )`. Any other keyword (`return`, `in`, `and`, `not`) is followed by one space: `return ( a + b )`.
- `func name( params ) -> Type:`: space inside the parentheses only when there are parameters.
- No space before a comma, one after. A `;` has none before and one after.
- `name: Type` and `key: value`: no space before the colon, one after (aligned blocks excepted).
- Binary operators, assignments, `->` and the ternary: one space each side. Unary minus is tight: `-1`.
- A slice colon is tight: `a[ 1:2 ]`.
- Comments: `#text` and `##text` get one space after the marker when a letter or digit follows. Other forms (`#---`, `#!x`, `#region`, `#endregion`, `# already spaced`) stay as written.
- Trailing whitespace on code lines and at the end of comments is removed. Whitespace-only lines are left alone.

## Indentation
- One tab per block level.
- Padding from the left margin: tabs while a tab (4 columns) fits, then spaces. Padding inside a line: spaces only.
- Continuation lines of arguments, parameters, array items and dictionary entries align under the first item after the opening bracket.
- Own-line brackets (`[` ends its line): items sit one tab in from the line that opened the bracket, the closing bracket at that line's indent. `enum` items follow the same rule and are otherwise left as written.
- Hugging brackets and trailing commas are the author's choice and are preserved.

## Alignment
A block is consecutive statements of the same kind and indent, with no blank line or comment line between them. Continuation lines belong to their statement. Any other statement ends the block.
- Padding applies to blocks of two or more lines. A lone line is single-spaced.
- Everything pads to the longest item, with the extra padding before the aligned token.
- Block kinds: declaration (same prefix: `var`, `const`, `@onready var`), assignment, `.connect(` call, single-line `match` arm, `signal` with parameters, inline lambda value. `var` and `const` never share a block, nor do annotated and plain declarations.

### Declarations
- Two or more lines with a colon (`: Type` or `:=`) line their colons up. A lone typed line is `name: Type`.
- Typed: `name : Type = v`. Types are padded to the longest type among lines that have a value.
- All `:=`: the `:=` stays one token and is aligned.
- Typed mixed with `:=`: the `:=` is split, as `var B :     = v` (valid GDScript, `:` and `=` are separate tokens).
- Every `=` in the block lines up, untyped lines included.
- Annotations: consecutive annotated `var` lines pad the annotations so the `var` keywords line up, then follow the rules above. `@tool` and `@export_group( ... )` stand alone and end the block. Annotation arguments are spaced like any call: `@export_range( 0, 10 )`.

### Assignments
Left sides are padded to the longest. Operators are right-aligned in a field as wide as the widest, so `=` signs, then values, line up: `day    = 1` / `month += 1`.

### Call chains
Only `a.b.connect(...)` lines align. Pad (one space after the longest) before the first segment where the lines differ in length. Nothing is padded if all prefixes are equal.

```
Add    .pressed.connect( _OnAddPressed )
Remove .pressed.connect( _OnRemovePressed )

row.OrderTapped     .connect( _OnOrderTapped )
row.PhotoRequested  .connect( _OnOrderPhotoRequested )
row.QuantityChanged .connect( _OnQuantityChanged )
```

### Lambdas
- `func( x )`: the keyword hugs the parenthesis.
- Inline lambdas as values of consecutive declaration or assignment lines: the `:` before the body aligns, with a space before it: `func( x )           : return x * 2`.
- Elsewhere (a lone line, or inside brackets) the colon is tight: `func( i ): return i.Name`.
- A multiline lambda body is left as written.

### Signals
Two or more consecutive signals with parameters: names are padded so the `(` aligns, with a space before it. A lone signal is `signal Picked( index: int )`. A signal without parameters is not part of the block.

### Dictionaries
- Entries on two or more lines: space before `:`, keys padded so colons and values align, continuation lines under the first key.
- One line: `{ "k": v }`, no padding.

### `match`
- Single-line arms in a block: patterns padded, space before `:`, so the colons align.
- Arms with an indented body: `pattern:`, no padding.

### Parameters
Parameters on two or more lines: `name : Type` with the colons aligned.

### Comments
Trailing comments on consecutive lines are aligned with spaces.

## Line breaks and blank lines
Blank lines are the only thing the formatter adds. It never moves or joins lines.
- An `if`/`elif`/`else` chain, `for`, `while`, `match`, and a multiline `func` or inner `class` (also `static func`, `@annotation func`) each have at least one blank line above and below. A comment directly above belongs to the unit, so the blank goes above the comment.
- The formatter only ensures one. It adds exactly one, and never removes or changes blank lines the author wrote.
- Never added: at the start of the file, right after an opening line, before `elif`/`else`, before a dedent, or around one-line functions.
- Left to the author: blank lines around `return`/`break`/`continue`/`pass`, between `match` arms, inside functions, extra blank lines, grouping by statement kind.

## File
- A UTF-8 byte-order mark and CRLF/LF line endings are preserved as found, including mixed endings. A missing final newline is not added.
- Invalid UTF-8, an unterminated string, an unmatched bracket or a backslash line continuation is reported as `line:col message`, and nothing is formatted.

# Open items

Not decided yet. Each says what the formatter does today.

- **Strings and quotes:** unchanged. Converting quotes could change meaning, so any rule needs a decision.
- **Top of file:** spacing only (`extends Node`, `class_name Foo`, `var s1 = 'a'`). No blank line is added between `extends`, `class_name` and the first declaration.
- **`match` arms:** no blank-line rule between arms.
- **`signal`:** the space before `(` in an aligned block is to be confirmed.
- **`enum`:** items get `A = 1,` and `B = 2,`, with the `=` not aligned.
- **Alignment edge cases:** padding ignores the length of right-hand sides and trailing comments. Whether very long names should break a block is undecided.
- **Backslash continuation:** an error (`backslash line continuation is not supported`). Nothing is formatted.
