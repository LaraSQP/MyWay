# GDScript rules

Derived from `model/`. Layout only: code is never changed. Every rule below has an example. The first block is what the author may write, the second block is what the formatter returns.

## Never touched
- Strings (including quote style), comment text, trailing commas, `and`/`&&`, `or`/`||`.
- The author's line breaks. `match` arms and `if` bodies are never joined or split.
- Block indentation (tabs), except where the rules below say otherwise.
- Kept as one token: `$Node/Path`, `%Unique`, `&"name"`, `^"path"`, `r"raw"`. `: =` is read as `:=`.

```gdscript
func f():
	var s = 'single'

	var d = "double"

	var n = $Node/Path

	var u = %Unique

	var p = ^"path"

	var r = r"raw"

	var t = a if b or c else d

	var x : = 1
```
```gdscript
func f():
	var s = 'single'

	var d = "double"

	var n = $Node/Path

	var u = %Unique

	var p = ^"path"

	var r = r"raw"

	var t = a if b or c else d

	var x := 1
```

## Spacing
- Non-empty `( )`, `[ ]`, `{ }`: one space inside. Empty ones are tight: `()`, `[]`, `{}`.

```gdscript
var a=[1,2,3]
var b={"k":v}
var c=f(x)
var d=[ ]
var e={ }
var g=h( )
```
```gdscript
var a = [ 1, 2, 3 ]
var b = { "k": v }
var c = f( x )
var d = []
var e = {}
var g = h()
```

- A call or index hugs its name: `f( x )`, `a[ i ]`. `.` has no space on either side.

```gdscript
var a = f (x)
var b = c [i]
var d = e . f . g(x)
```
```gdscript
var a = f( x )
var b = c[ i ]
var d = e.f.g( x )
```

- `if`, `elif`, `while`, `func` hug their parenthesis: `if( a ) && ( b ):`, `func( x )`. Any other keyword (`return`, `in`, `and`, `not`) is followed by one space: `return ( a + b )`.

```gdscript
func f(x):
	if (a)&&(b):
		return(a+b)
	elif (c):
		return
	while (d):
		pass
	for i in(xs):
		pass
	return not(x)
```
```gdscript
func f( x ):
	if( a ) && ( b ):
		return ( a + b )
	elif( c ):
		return

	while( d ):
		pass

	for i in ( xs ):
		pass

	return not ( x )
```

- `func name( params ) -> Type:`: space inside the parentheses only when there are parameters.

```gdscript
func a(x,y)->int:
	return x
func b( )->void:
	pass
func c(x: int, y: int)->int:
	return x
```
```gdscript
func a( x, y ) -> int:
	return x

func b() -> void:
	pass

func c( x: int, y: int ) -> int:
	return x
```

- No space before a comma, one after. A `;` has none before and one after.

```gdscript
var a = f( x ,y ,z )
var b = 1 ;var c = 2
```
```gdscript
var a = f( x, y, z )
var b = 1; var c = 2
```

- `name: Type` and `key: value`: no space before the colon, one after (aligned blocks excepted).

```gdscript
func f(a : int, b:String):
	var c :int = 1

	var d = { "k" : 1 }
```
```gdscript
func f( a: int, b: String ):
	var c: int = 1

	var d = { "k": 1 }
```

- Binary operators, assignments, `->` and the ternary: one space each side. Unary minus is tight: `-1`.

```gdscript
func f(a):
	var b=a+1*2
	var c=- 1
	var d=a if b else c
	a+=1
	return a-b
```
```gdscript
func f( a ):
	var b = a + 1 * 2
	var c = -1
	var d = a if b else c
	a += 1
	return a - b
```

- A slice colon is tight: `a[ 1:2 ]`.

```gdscript
var a = b[1 : 2]
```
```gdscript
var a = b[ 1:2 ]
```

- Comments: `#text` and `##text` get one space after the marker when a letter or digit follows. Other forms (`#---`, `#!x`, `#region`, `#endregion`, `# already spaced`) stay as written.

```gdscript
#plain
##doc
#---
#region R
# already spaced
#endregion
```
```gdscript
# plain
## doc
#---
#region R
# already spaced
#endregion
```

- Trailing whitespace on code lines and at the end of comments is removed. Whitespace-only lines are left alone.

```gdscript
var a = 1
var b = 2 #note
```
```gdscript
var a = 1
var b = 2 # note
```

## Indentation
- One tab per block level, as the author writes it. The formatter does not re-indent block bodies, so the spaces below stay (spaces are accepted by the formatter, but tabs are the rule).

```gdscript
func f():
        if a:
                b()
```
```gdscript
func f():
        if a:
                b()
```

- Padding from the left margin: tabs while a tab (4 columns) fits, then spaces. Padding inside a line: spaces only. The `var` keywords below sit at a margin of 4 columns, so the tab shows in the output.

```gdscript
func f():
	var Alpha = 1
	var B = 2
```
```gdscript
func f():
	var Alpha = 1
	var B     = 2
```

- Continuation lines of arguments, parameters, array items and dictionary entries align under the first item after the opening bracket.

```gdscript
var a = f( x,
y,
      z )
var b = [ 1, 2,
3, 4 ]
```
```gdscript
var a = f( x,
		   y,
		   z )
var b = [ 1, 2,
		  3, 4 ]
```

- Own-line brackets (`[` ends its line): items sit one tab in from the line that opened the bracket, the closing bracket at that line's indent. `enum` items follow the same rule and are otherwise left as written.

```gdscript
var a = [
1,
    2,
]
enum Mode
{
EDIT = 1,
VIEW = 2,
}
```
```gdscript
var a = [
	1,
	2,
]
enum Mode
{
	EDIT = 1,
	VIEW = 2,
}
```

- Hugging brackets and trailing commas are the author's choice and are preserved.

```gdscript
var a = [ 1,
          2, ]
var b = [ 1, 2 ]
```
```gdscript
var a = [ 1,
		  2, ]
var b = [ 1, 2 ]
```

## Alignment
A block is consecutive statements of the same kind and indent, with no blank line or comment line between them. Continuation lines belong to their statement. Any other statement ends the block.
- Padding applies to blocks of two or more lines. A lone line is single-spaced.
- Everything pads to the longest item, with the extra padding before the aligned token.
- Block kinds: declaration (same prefix: `var`, `const`, `@onready var`), assignment, `.connect(` call, single-line `match` arm, `signal` with parameters, inline lambda value. `var` and `const` never share a block, nor do annotated and plain declarations.

```gdscript
var Alpha = 1
const B = 2
var C = 3
```
```gdscript
var Alpha = 1
const B = 2
var C = 3
```

### Declarations
- Two or more lines with a colon (`: Type` or `:=`) line their colons up. A lone typed line is `name: Type`.

```gdscript
var Count: int
```
```gdscript
var Count: int
```

- Typed: `name : Type = v`. Types are padded to the longest type among lines that have a value.

```gdscript
var A: int = 1
var Longer: String = "x"
var C: float
```
```gdscript
var A      : int    = 1
var Longer : String = "x"
var C      : float
```

- All `:=`: the `:=` stays one token and is aligned.

```gdscript
var A := 1
var Longer := 2
```
```gdscript
var A      := 1
var Longer := 2
```

- Typed mixed with `:=`: the `:=` is split, as `var B :     = v` (valid GDScript, `:` and `=` are separate tokens).

```gdscript
var A: String = "x"
var Longer := 2
```
```gdscript
var A      : String = "x"
var Longer :        = 2
```

- Every `=` in the block lines up, untyped lines included.

```gdscript
var A: int = 1
var Longer = 2
var C: String = "c"
```
```gdscript
var A : int    = 1
var Longer     = 2
var C : String = "c"
```

- Annotations: consecutive annotated `var` lines pad the annotations so the `var` keywords line up, then follow the rules above. `@tool` and `@export_group( ... )` stand alone and end the block. Annotation arguments are spaced like any call: `@export_range( 0, 10 )`.

```gdscript
@tool
@export var Speed: float = 1.0
@export_range(0,10) var Count: int = 3
@onready var Label1: Label = $Label
@export var Name: String
@export_group("Colors")
```
```gdscript
@tool
@export                var Speed  : float = 1.0
@export_range( 0, 10 ) var Count  : int   = 3
@onready               var Label1 : Label = $Label
@export                var Name   : String
@export_group( "Colors" )
```

### Assignments
Left sides are padded to the longest. Operators are right-aligned in a field as wide as the widest, so `=` signs, then values, line up: `day    = 1` / `month += 1`.

```gdscript
func f():
	day = 1
	month += 1
	year = 2026
	seconds -= 1
```
```gdscript
func f():
	day      = 1
	month   += 1
	year     = 2026
	seconds -= 1
```

### Call chains
Only `a.b.connect(...)` lines align. Pad (one space after the longest) before the first segment where the lines differ in length. Nothing is padded if all prefixes are equal.

```gdscript
func f():
	Add.pressed.connect(_OnAddPressed)
	Remove.pressed.connect(_OnRemovePressed)
	row.OrderTapped.connect(_OnOrderTapped)
	row.PhotoRequested.connect(_OnOrderPhotoRequested)
	row.QuantityChanged.connect(_OnQuantityChanged)
```
```gdscript
func f():
	Add    .pressed.connect( _OnAddPressed )
	Remove .pressed.connect( _OnRemovePressed )
	row    .OrderTapped.connect( _OnOrderTapped )
	row    .PhotoRequested.connect( _OnOrderPhotoRequested )
	row    .QuantityChanged.connect( _OnQuantityChanged )
```

### Lambdas
- `func( x )`: the keyword hugs the parenthesis.
- Inline lambdas as values of consecutive declaration or assignment lines: the `:` before the body aligns, with a space before it: `func( x )           : return x * 2`.

```gdscript
var F = func(x): return x * 2
var G = func(a,b)->int: return a+b
```
```gdscript
var F = func( x )           : return x * 2
var G = func( a, b ) -> int : return a + b
```

- Elsewhere (a lone line, or inside brackets) the colon is tight: `func( i ): return i.Name`.

```gdscript
Items.map(func(i) : return i.Name)
var H = func(x) : return x
```
```gdscript
Items.map( func( i ): return i.Name )
var H = func( x ): return x
```

- A multiline lambda body is left as written.

```gdscript
var F = func( x ):
	return x * 2
```
```gdscript
var F = func( x ):
	return x * 2
```

### Signals
Two or more consecutive signals with parameters: names are padded so the `(` aligns, with a space before it. A lone signal is `signal Picked( index: int )`. A signal without parameters is not part of the block.

```gdscript
signal Changed
signal Picked(index: int, name: String)
signal OnRename(index: int, newName: String)
signal OnNewExercise(newName: String)
```
```gdscript
signal Changed
signal Picked        ( index: int, name: String )
signal OnRename      ( index: int, newName: String )
signal OnNewExercise ( newName: String )
```

```gdscript
signal Picked(index:int)
```
```gdscript
signal Picked( index: int )
```

### Dictionaries
- Entries on two or more lines: space before `:`, keys padded so colons and values align, continuation lines under the first key.

```gdscript
var D = { "a": 1,
"long_key": 2,
"c": 3 }
```
```gdscript
var D = { "a"        : 1,
		  "long_key" : 2,
		  "c"        : 3 }
```

- One line: `{ "k": v }`, no padding.

```gdscript
var D = {"a":1,"long_key" :2}
```
```gdscript
var D = { "a": 1, "long_key": 2 }
```

### `match`
- Single-line arms in a block: patterns padded, space before `:`, so the colons align.

```gdscript
func f(x):
	match x:
		1: return "one"
		10: return "ten"
		_: return "many"
```
```gdscript
func f( x ):
	match x:
		1  : return "one"
		10 : return "ten"
		_  : return "many"
```

- Arms with an indented body: `pattern:`, no padding.

```gdscript
func f(x):
	match x:
		1 :
			print( "one" )
		_ :
			print( "many" )
```
```gdscript
func f( x ):
	match x:
		1:
			print( "one" )
		_:
			print( "many" )
```

### Parameters
Parameters on two or more lines: `name : Type` with the colons aligned.

```gdscript
func Build( a: int,
b: String,
longer: float ) -> void:
	pass
```
```gdscript
func Build( a      : int,
			b      : String,
			longer : float ) -> void:
	pass
```

### Comments
Trailing comments on consecutive lines are aligned with spaces.

```gdscript
var A = 1 # first
var Longer = 2 # second
var C = 3 #third
```
```gdscript
var A      = 1 # first
var Longer = 2 # second
var C      = 3 # third
```

## Line breaks and blank lines
Blank lines are the only thing the formatter adds. It never moves or joins lines.
- An `if`/`elif`/`else` chain, `for`, `while`, `match`, and a multiline `func` or inner `class` (also `static func`, `@annotation func`) each have at least one blank line above and below. A comment directly above belongs to the unit, so the blank goes above the comment.

```gdscript
func f():
	var a = 1
	# check
	if a:
		pass
	else:
		pass
	for i in 3:
		pass
	return a
func g():
	pass
class Inner:
	var x = 1
```
```gdscript
func f():
	var a = 1

	# check
	if a:
		pass
	else:
		pass

	for i in 3:
		pass

	return a

func g():
	pass

class Inner:
	var x = 1
```

- The formatter only ensures one. It adds exactly one, and never removes or changes blank lines the author wrote.

```gdscript
func f():
	var a = 1



	if a:
		pass
```
```gdscript
func f():
	var a = 1



	if a:
		pass
```

- Never added: at the start of the file, right after an opening line, before `elif`/`else`, before a dedent, or around one-line functions.

```gdscript
func a(): return 1
func b(): return 2
var x = 1
```
```gdscript
func a(): return 1
func b(): return 2
var x = 1
```

- Left to the author: blank lines around `return`/`break`/`continue`/`pass`, between `match` arms, inside functions, extra blank lines, grouping by statement kind.

```gdscript
func f(x):
	var a = 1
	return a
	match x:
		1: pass
		2: pass
```
```gdscript
func f( x ):
	var a = 1
	return a

	match x:
		1 : pass
		2 : pass
```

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
