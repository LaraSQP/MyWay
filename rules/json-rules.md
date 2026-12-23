# JSON / JSONC rules

Derived from `model/`. Layout only: the data is never changed. Two languages share one implementation:

- `-L=json`: strict JSON. Comments and trailing commas are errors. Use it for `package.json` and data files.
- `-L=jsonc`: JSON with comments (`settings.json`, `tsconfig.json`, `launch.json`, `.jsonc`). Comments are kept and trailing commas are added.

Every rule below has an example. The first block is what the author may write, the second block is what the formatter returns.

## Never touched
- Key order, duplicate keys, strings (quotes, escapes, `\u00e9`), number spelling (`9.50`, `-0`, `1E+5`), `true`/`false`/`null`.

```json
{ "b": 9.50, "a": -0, "c": 1E+5, "d": "\u00e9\n", "a": true, "e": null }
```
```json
{ "b": 9.50, "a": -0, "c": 1E+5, "d": "\u00e9\n", "a": true, "e": null }
```

- Comment text (`jsonc`), including trailing whitespace inside it. Continuation lines of a block comment stay as written.

```jsonc
{
"a": 1, //  spaced   comment
/* block
     continuation */
"b": 2
}
```
```jsonc
{
	"a": 1, //  spaced   comment
	/* block
     continuation */
	"b": 2,
}
```

- Existing blank lines. None are added or removed.

```json
{
"a": 1,



"b": 2
}
```
```json
{
	"a": 1,



	"b": 2
}
```

- A UTF-8 byte-order mark and CRLF/LF line endings are preserved as found, including mixed endings. A line break the formatter adds uses the file's first line ending. A missing final newline is not added.

## Spacing
- No space before `,` or `:`, one space after.

```json
[ 1 ,2,3 ]
```
```json
[ 1, 2, 3 ]
```

```json
{ "a" :1 , "b":2 }
```
```json
{ "a": 1, "b": 2 }
```

- Non-empty `[ ]` and `{ }` on one line: one space inside (`[ 1, 2 ]`, `{ "x": 1 }`). Empty ones are untouched (`[]`, `{}`, and `{ }` if written so).

```json
{ "a":[1,2],"b":{"x":1},"c":[],"d":{},"e":{ } }
```
```json
{ "a": [ 1, 2 ], "b": { "x": 1 }, "c": [], "d": {}, "e": { } }
```

- One space before a comment that follows code.

```jsonc
{
"a": 1,// one
"b": 2    // two
}
```
```jsonc
{
	"a" : 1, // one
	"b" : 2, // two
}
```

## Indentation
- One tab per nesting level. A closing bracket sits at its opener's level.

```json
{
        "a": [
                1,
                2
        ]
}
```
```json
{
	"a":
	[
		1,
		2
	]
}
```

- A value on the line below its key (`"a":` then `1`) is one level deeper than the key.

```json
{
"a":
1,
"b":
[ 1 ]
}
```
```json
{
	"a":
		1,
	"b":
	[ 1 ]
}
```

- Padding inside a line is spaces, never tabs. The colons below are padded with spaces, and the indent is a tab.

```json
{
"name": "x",
"version": "1"
}
```
```json
{
	"name"    : "x",
	"version" : "1"
}
```

## Alignment
- A member line starts with a key and has its value on the same line (`"name": "x"`).
- Consecutive member lines at the same depth form a block. A blank line, a comment line or any non-member line ends it. Nested objects align on their own.
- Two or more lines: keys are padded to the longest, with one space before the colon: `"name"    : "x"`. A lone member line is `"name": "x"`.

```json
{
"name": "x",
"version": "1",
"a": {
"long_key": 1,
"b": 2
}
}
```
```json
{
	"name"    : "x",
	"version" : "1",
	"a":
	{
		"long_key" : 1,
		"b"        : 2
	}
}
```

```json
{
"name": "x"
}
```
```json
{
	"name": "x"
}
```

- A blank line or a comment line ends a block.

```jsonc
{
"a": 1,
"longer": 2,

"b": 3,
"much_longer": 4,
// note
"c": 5,
"dd": 6
}
```
```jsonc
{
	"a"      : 1,
	"longer" : 2,

	"b"           : 3,
	"much_longer" : 4,
	// note
	"c"  : 5,
	"dd" : 6,
}
```

- Only the first colon of a line is aligned.

```json
{
"a": 1, "b": 2,
"long_key": 3
}
```
```json
{
	"a"        : 1, "b": 2,
	"long_key" : 3
}
```

- Width is counted in characters, not display columns, so wide characters look uneven.

```json
{
"名前": 1,
"ab": 2
}
```
```json
{
	"名前" : 1,
	"ab" : 2
}
```

## Line breaks
The formatter adds line breaks only for the bracket rule below.
- An object or array the author already spread over several lines (opener and closer on different lines) is laid out Allman style: `{` or `[` alone on a line at the indent of the line it came from, items one tab in, `}` or `]` alone on a line.

```json
{ "scripts": {
"build": "tsc"
},
"files": [ "a",
"b" ] }
```
```json
{
	"scripts":
	{
		"build": "tsc"
	},
	"files":
	[
		"a",
		"b"
	]
}
```

- A trailing comment on the opener's line stays there (`{ // note`).

```jsonc
{ // note
"a": 1
}
```
```jsonc
{ // note
	"a": 1,
}
```

- One-liners stay one line: `[ 1, 2, 3 ]`, `{ "x": 1 }`. Empty containers are untouched, including `{ }` and `{` newline `}`.

```json
{
"a": [1,2,3],
"b": {"x":1},
"c": { },
"d": {
}
}
```
```json
{
	"a" : [ 1, 2, 3 ],
	"b" : { "x": 1 },
	"c" : { },
	"d" : {
	}
}
```

- A one-liner may sit inside a multi-line container. A multi-line container inside an otherwise one-line container makes the outer one multi-line.

```json
[ { "a": 1 }, [ 1,
2 ] ]
```
```json
[
	{ "a": 1 },
	[
		1,
		2
	]
]
```

## Trailing commas
- `jsonc`: added after the last item of every multi-line object and array, directly after the value and before any trailing comment. Existing trailing commas are kept. Never added to one-liners or empty containers.

```jsonc
{
"a": [
1,
2 // last
],
"b": { "x": 1 },
"c": [],
"d": {
"y": 1,
}
}
```
```jsonc
{
	"a":
	[
		1,
		2, // last
	],
	"b" : { "x": 1 },
	"c" : [],
	"d":
	{
		"y": 1,
	},
}
```

- `json`: a trailing comma is an error, and so is a comment. Nothing is written to stdout.

```
[ 1, 2, ]            error: 1:7 trailing comma is not allowed in JSON (use the jsonc language)
```

## Errors
- Reported as `line:col message`, with no output and exit 2. Causes: invalid UTF-8, unterminated string or comment, control character or bad escape in a string, invalid number (`01`, `1.`, `+1`, `.5`), a bare word other than `true`/`false`/`null`, a missing `,` `:` or closing bracket, a mismatched bracket, content after the top-level value, nesting deeper than 256, input over 16 MiB.
- Any top-level value is accepted (`[1]`, `"x"`, `3`). An empty file, or one holding only comments, is left as is.

```json
[1]
```
```json
[ 1 ]
```

# Open items

Not decided yet. Each says what the formatter does today.

- **Closing bracket:** for a multi-line container the closer is also moved to its own line, so the container is fully Allman. Only the opener was requested. Leaving the closer where it was would give `2]` after the items.
- **Items after an opener:** `[` goes alone on its line and the items start on the next, keeping the author's breaks between them. A number grid stays a grid.
- **Several members on one line:** only the first colon is aligned and the line is never split. Splitting would mean the formatter decides wrapping.
- **Trailing comments:** one space before the comment, not aligned across lines (GDScript aligns them).
- **Wide characters:** keys with Japanese or other wide characters are padded by character count, so colons look uneven where those characters take two columns.
- **Top and end of file:** leading blank lines, trailing blank lines and a missing final newline are left as written. A rule such as "exactly one final newline" is not defined.
- **Other file types:** `.json5`, `.jsonl` and `.code-workspace` are not supported.
- **Strict JSON with comments or trailing commas:** `json` rejects them instead of fixing them, because that would change the author's file. Format such a file as `jsonc`.
