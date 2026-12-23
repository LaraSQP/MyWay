# JavaScript rules

`-L=js` (for `.js`, `.mjs` and `.cjs`). Derived from `model/`. Rules marked **proposed** are not shown by the models. They come from the GDScript and JSON rules and from the seed style file, and are open to change. Every rule below has an example. The first block is what the author may write, the second block is what the formatter returns.

## Principle
The formatter spaces, indents and aligns. It breaks lines in one place only: it puts the braces of statement blocks on their own line. It also adds blank lines around statement blocks. It never joins lines. Arrays, objects, assignments, calls and expressions keep the author's line breaks. No token is added, removed or changed.

## Never touched
- Tokens: identifiers, numbers, strings (quote style, escapes), regular expressions, parentheses, `;`, trailing commas, `=>` parameter parentheses. Code without semicolons gets none.

```js
const a = 'x';
const b = "y";
let re = /ab+c/gi;
const f = x => x;
const n = 0xFF;
let c = 1
let d = [ 1, 2, ];
```
```js
const a = 'x';
const b = "y";
let re = /ab+c/gi;
const f = x => x;
const n = 0xFF;
let c = 1
let d = [ 1, 2, ];
```

- Comment text. Trailing whitespace at the end of a `//` comment is removed. `/* */` comments stay as written, including continuation lines.

```js
//   spaced   
let a = 1;   // note   
/* block
     continuation */
```
```js
//   spaced
let a = 1;   // note
/* block
     continuation */
```

- Template literal text, apart from the spacing inside `${ }`.

```js
const s = `a  ${x+1}  b
   keep ${ f(y) }`;
```
```js
const s = `a  ${ x + 1 }  b
   keep ${ f( y ) }`;
```

- The author's line breaks, apart from the own-line block braces below. Existing blank lines are never removed (a whitespace-only line becomes empty).

```js
const a = f( 1,
   2 );

const b = [
  1, 2,
  3 ];
```
```js
const a = f( 1,
			 2 );

const b = [
	1, 2,
	3 ];
```

- A UTF-8 byte-order mark and CRLF/LF line endings are preserved as found, including mixed endings. A line break the formatter adds uses the ending of the line it splits. A missing final newline is not added.

## Spacing
- Non-empty `( )`, `[ ]`, `{ }`: one space inside, also in `${ }`: `f( x )`, `[ 0, third ]`, `{ string, fret }`, `${ Pad( minutes ) }`.

```js
let a=f(x);
let b=[0,third];
let c={string,fret};
let d=`${Pad(minutes)}`;
```
```js
let a = f( x );
let b = [ 0, third ];
let c = { string, fret };
let d = `${ Pad( minutes ) }`;
```

- Empty `()` and `[]` are tight. An empty `{}` or `{ }` stays as written.

```js
let a=f( );
let b=[ ];
let c={};
let d={ };
```
```js
let a = f();
let b = [];
let c = {};
let d = { };
```

- `if`, `for`, `while`, `switch`, `catch` and `function` hug their parenthesis: `if( a )`, `function Name( a )`. A call or index hugs its name: `f( x )`, `a[ i ]`, `a.b( x )`.

```js
function Name (a)
{
	if (a)
	{
		b.c (x);
		d[ i ];
	}
}
```
```js
function Name( a )
{
	if( a )
	{
		b.c( x );
		d[ i ];
	}
}
```

- Any other keyword is followed by one space: `return ( a ) || ( b )`, `typeof x`, `new Date( y )`, `await f()`.

```js
function F()
{
	return(a)||(b);
}
let t=typeof(x);
let d=new  Date(y);
await  f();
```
```js
function F()
{
	return ( a ) || ( b );
}

let t = typeof ( x );
let d = new Date( y );
await f();
```

- No space before `,` or `;`, one space after. No space around `.` and `?.`.

```js
let a=f(x ,y ,z) ;
let b=o . p?.q;
```
```js
let a = f( x, y, z );
let b = o.p?.q;
```

- Binary operators, `=`, `=>`, and the `?` and `:` of a ternary: one space each side.

```js
let a=b+c*2;
let f=x=>x;
let t=a?b:c;
let p=a===b&&c!==d;
```
```js
let a = b + c * 2;
let f = x => x;
let t = a ? b : c;
let p = a === b && c !== d;
```

- Prefix and postfix operators are tight: `-x`, `!x`, `...rest`, `++i`, `i++`.

```js
let a=-x;
let b=! x;
let c=[ ... rest ];
++ i;
j ++;
```
```js
let a = -x;
let b = !x;
let c = [ ...rest ];
++i;
j++;
```

- Object keys: `key: value`, no space before the colon (aligned multi-line objects excepted). String keys are the same: `'font-size': 13`.

```js
let o={a : 1,'font-size' :13};
let p = {
	a : 1,
	'b-c': 2
};
```
```js
let o = { a: 1, 'font-size': 13 };
let p = {
	a     : 1,
	'b-c' : 2
};
```

- Trailing comments: at least one space after the code.

```js
let a = 1;// one
```
```js
let a = 1; // one
```

- **Proposed:** `case x:` and labels have no space before the colon. `class A extends B`, `get x()`, `static y` and `async f()` have one space between words, and the name hugs its parenthesis. `import { a, b } from 'x'` and `export default` follow the same rules as the rest. `for( ;; )` has one space inside the parentheses and none between empty semicolons.

```js
switch( x )
{
	case 1 :
		break;
	default :
		break;
}
class A  extends B
{
	get  x ()
	{
		return 1;
	}
	static  y = 2;
	async  f ()
	{
	}
}
import {a,b} from 'x';
for(;;)
{
}
```
```js
switch( x )
{
	case 1:
		break;
	default:
		break;
}

class A extends B
{
	get x()
	{
		return 1;
	}

	static y = 2;

	async f()
	{
	}
}

import { a, b } from 'x';

for( ;; )
{
}
```

## Indentation
- One tab per level. Padding from the left margin is tabs while a tab (4 columns) fits, then spaces. Padding inside a line is spaces only.

```js
function F()
{
if( a )
{
        b();
}
}
```
```js
function F()
{
	if( a )
	{
		b();
	}
}
```

- A block body is one tab in from the line holding its `{`, and its `}` is at that line's indent.

```js
function F() {
b();
}
if( a ) {
c();
}
```
```js
function F()
{
	b();
}

if( a )
{
	c();
}
```

- Continuation lines inside brackets align under the first item after the opening bracket. If the bracket ends its line, the items are one tab in from the line that opened it and the closing bracket is at that line's indent. A closing bracket for items that started after the opener goes under the opener.

```js
let a = f( x,
y,
      z );
let b = [
1,
   2
];
let c = {
k: 1,
   l: 2
};
```
```js
let a = f( x,
		   y,
		   z );
let b = [
	1,
	2
];
let c = {
	k : 1,
	l : 2
};
```

- A line starting with `&&`, `||`, `?`, `:`, `+` or another binary operator aligns under the start of the expression: after the last `=`, `=>` or `return` of the statement, or at the first item of the bracket it is in (after the last `=>` there). A line starting with `.` aligns under the first `.` of the statement.

```js
let a = b
|| c
  && d;
return x
? y
: z;
let s = a
.b()
   .c();
```
```js
let a = b
		|| c
		&& d;
return x
	   ? y
	   : z;
let s = a
	.b()
	.c();
```

- An own-line `{` after a line ending in `=>` is at that line's indent, with its body one tab in.

```js
list.forEach( x =>
{
f( x );
} );
```
```js
list.forEach( x =>
{
	f( x );
} );
```

- Comment lines take the indent of the line below them (one tab more when that line starts with a closing bracket).

```js
function F()
{
// first
let a = 1;
      // before close
}
let b = [
// item
1,
// last
];
```
```js
function F()
{
	// first
	let a = 1;
	// before close
}

let b = [
	// item
	1,
	// last
];
```

- **Proposed:** the body of a braceless `if`, `for` or `while` is one tab in, and `else` goes back to the `if`'s indent. In a `switch`, `case` and `default` are one tab in from the brace and their statements one more.

```js
if( a )
b();
else
c();
switch( x )
{
case 1:
f();
break;
default:
g();
}
```
```js
if( a )
	b();
else
	c();

switch( x )
{
	case 1:
		f();
		break;
	default:
		g();
}
```

## Alignment
A block is consecutive statements of the same kind and indent, with no blank line or comment line between them. A statement continuing over further lines belongs to the block.
- Padding applies to blocks of two or more. A lone statement is single-spaced.
- Padding is spaces, up to the longest item, so the longest line has one space.

**Declarations:** the `=` of consecutive `const`, `let` or `var` lines. The three kinds do not mix.

```js
const hours = 1;
const minutes = 2;
let x = 3;
```
```js
const hours   = 1;
const minutes = 2;
let x = 3;
```

**Assignments:** left sides are padded and operators right-aligned, so `=` and `+=` end in the same column.

```js
clockBefore += x;
clockStart = null;
```
```js
clockBefore += x;
clockStart   = null;
```

**Calls:** consecutive single-line calls with the same callee pad the first argument whose width differs (never the last), so the next argument lines up. If the last argument is a comparison, the comparison operators line up too.

```js
OnClick( 'major-button', () => SelectThird( MAJOR_THIRD ) );
OnClick( 'sharps-button', () => SelectNames( SHARP_NAMES ) );
```
```js
OnClick( 'major-button',  () => SelectThird( MAJOR_THIRD ) );
OnClick( 'sharps-button', () => SelectNames( SHARP_NAMES ) );
```

**Conditions:** consecutive continuation lines starting with `||` or `&&` line up the comparison operator of their first parenthesized comparison. The first line of the condition is not padded.

```js
if( ( event.ctrlKey === true )
|| ( event.metaKey === true )
|| ( IsDialogOpen() === true ) )
{
	f();
}
```
```js
if( ( event.ctrlKey === true )
	|| ( event.metaKey  === true )
	|| ( IsDialogOpen() === true ) )
{
	f();
}
```

**Objects over several lines:** keys are padded so the colons line up, with one space before the colon. Only the first colon of a line is aligned. Shorthand (`label,`) and spread (`...extra`) lines are skipped without ending the block. A blank line or comment line ends it. A lone `key: value` line is not padded.

```js
let c = {
fill: '#a8977a',
ring: '#1c1a19',
textColor: '#15120f',
};
```
```js
let c = {
	fill      : '#a8977a',
	ring      : '#1c1a19',
	textColor : '#15120f',
};
```

**Trailing `//` comments:** on consecutive lines they line up. The shared column is the largest, over the lines, of the end of the code plus the author's gap (at least one space). A comment on a lone line keeps its gap.

```js
let a = 1; // one
let longer = 2; // two
f();   // three
```
```js
let a      = 1; // one
let longer = 2; // two
f();            // three
```

## Line breaks and blank lines
- Allman braces: the `{` of `function`, `if`, `else`, `for`, `while`, `try`, `catch` and `finally` goes on its own line when it ends a line. A comment after it stays on the line it came from. `else`, `catch` and `finally` start their own line after the `}`, so `} else {` becomes three lines. **Proposed:** the same for `class`, `switch` and methods.

```js
function F() {
if( a ) { // note
b();
} else {
c();
}
try {
d();
} catch( e ) {
g();
} finally {
h();
}
}
```
```js
function F()
{
	if( a ) // note
	{
		b();
	}
	else
	{
		c();
	}

	try
	{
		d();
	}
	catch( e )
	{
		g();
	}
	finally
	{
		h();
	}
}
```

- Not moved: arrow-function bodies (`() => {`), object literals, and blocks whose `{` is followed by code on the same line (`if( a ) { b(); }`, `catch { }`). A `}` is never moved.

```js
const f = () => {
return 1;
};
const o = {
	a: 1
};
if( a ) { b(); }
const g = function() { return 1; };
```
```js
const f = () => {
	return 1;
};

const o = {
	a: 1
};
if( a ) { b(); }
const g = function() { return 1; };
```

- A statement block has at least one blank line above and below. This covers `if`/`else` chains, loops, `try`, `switch`, a function or class, and a call with a multi-line arrow body. A comment directly above belongs to the block, so the blank goes above the comment.

```js
let a = 1;
// check
if( a )
{
	b();
}
for( const x of xs )
{
	f( x );
}
let c = 2;
function G()
{
}
let d = 3;
```
```js
let a = 1;

// check
if( a )
{
	b();
}

for( const x of xs )
{
	f( x );
}

let c = 2;

function G()
{
}

let d = 3;
```

- A blank line is never added right after an opening line (`{`), before a closing bracket, before `else`/`catch`/`finally`, at the start of the file, or after a `case x:` line. Existing blank lines are never removed or changed.

```js
function F()
{
	if( a )
	{
		b();
	}
}
switch( x )
{
	case 1:
		break;
}
```
```js
function F()
{
	if( a )
	{
		b();
	}
}

switch( x )
{
	case 1:
		break;
}
```

- Left to the author: blank lines around `return` and other statements, grouping, extra blank lines.

```js
function F()
{
	let a = 1;
	return a;

	let b = 2;
}
```
```js
function F()
{
	let a = 1;
	return a;

	let b = 2;
}
```

## File
- Tabs only for indentation. No trailing whitespace on code lines.

```js
function F()
{
        let a = 1;   
}
```
```js
function F()
{
	let a = 1;
}
```

- Invalid UTF-8, an unterminated string, template or comment, or an unmatched or mismatched bracket is reported as `line:col message`, and nothing is formatted.

# Open items

Not decided yet. Each says what the formatter does today.

- **Not covered by the models:** classes, `switch`, `async`/`await`, `import`/`export`, getters and setters, labels and braceless `if` bodies follow the proposed rules only. JSX, TypeScript, decorators and Flow are not supported.
- **One-line blocks:** `if( a ) { b(); }` and `else { c(); }` stay as written, because their `{` is followed by code. Only a `{` that ends its line is moved.
- **Trailing comment gap:** the author's gap is kept and only one space is enforced. One wide gap moves the others on consecutive lines.
