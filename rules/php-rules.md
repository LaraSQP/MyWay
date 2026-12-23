# PHP rules

`-L=php` (for `.php`). Derived from `models/` (`structure.php`, `classes.php`, `control.php`, `expressions.php`, `template.php`), and `input/` holds scrambled copies that format to exactly the models. Every rule below has an example. The first block is what the author may write, the second block is what the formatter returns. Examples show PHP code only, without the tags around them.

## Principle
The formatter spaces, indents and aligns. It breaks lines in one place only: it puts the braces of statement blocks on their own line. It also adds blank lines around statement blocks. It never joins lines. Arrays, calls, assignments and expressions keep the author's line breaks. Apart from the few additions listed under "What the formatter adds", no token is added, removed or changed.

## Never touched
- Tokens: identifiers and their case, numbers, strings (quotes, escapes, interpolation), operators, semicolons, trailing commas, parentheses the author wrote, `use` order, modifier order.
- Comment text, docblocks included. Trailing whitespace at the end of a `//` or `#` comment is removed. The continuation lines of a `/* */` comment stay as written.
- Heredoc and nowdoc, the body and the closing marker, whatever the indent around them.
- The author's line breaks, apart from the own-line braces below. Existing blank lines are never removed (a whitespace-only line becomes empty).
- A UTF-8 byte-order mark and the line endings (LF or CRLF) are kept as found. A line the formatter adds uses the ending of the line next to it.
- A one-line block whose `{` is followed by code stays as written, and so does an empty `{}`.

```php
if( $a ) { b(); }
class Tiny {}
$f = function( $n ) { return $n; };
$kind = match( $mode ) { 1 => 'a', default => 'b' };
```

## What the formatter adds
Three things only, each one a PHP convention and not a layout choice.

**Braces for a braceless body** of `if`, `elseif`, `else`, `for`, `foreach` and `while`, each on its own line (Allman). The body statement moves into the block. `else if` and `elseif` are kept as written. A body that ends in a block (`switch`, `try`) or in a closing tag is left alone.
```php
if( $a ) b();
foreach( $xs as $x ) echo $x;
if( $a ) if( $b ) c(); else d();
```
```php
if( $a )
{
	b();
}

foreach( $xs as $x )
{
	echo $x;
}

if( $a )
{
	if( $b )
	{
		c();
	}
	else
	{
		d();
	}
}
```

**A blank line after the opening tag** of a PHP file, and after a top-level `declare( ... );`. Code written after `<?php` on the same line moves to the next line.
```php
<?php declare( strict_types = 1 );
echo 1;
?>
```
```php
<?php

declare( strict_types = 1 );

echo 1;
?>
```

**The closing tag `?>`** at the end of a PHP file that has none, with a blank line above it. A closing tag the author wrote stays where it is, and nothing is added to a file that ends in HTML.
```php
<?php

echo 1;
```
```php
<?php

echo 1;

?>
```

## Spacing
- Non-empty `( )`, `[ ]`, `{ }` and `#[ ]` have one space inside. Empty ones are tight.
```php
$a = [1,2,3];
$b = array( );
$c = f( $x );
$d = [];
```
```php
$a = [ 1, 2, 3 ];
$b = array();
$c = f( $x );
$d = [];
```
- Keywords that take a condition hug their parenthesis: `if(`, `elseif(`, `for(`, `foreach(`, `while(`, `switch(`, `catch(`, `declare(`, `function(`, `fn(`, `match(`, `new class(`. A call hugs its name, and so do `array(`, `list(`, `isset(`, `unset(`, `empty(` and `exit(`.
```php
if ($a) { f ($b); }
$g = function ($x) use ($y) { return $x; };
$h = fn ($x) => $x;
```
```php
if( $a ) { f( $b ); }
$g = function( $x ) use ( $y ) { return $x; };
$h = fn( $x ) => $x;
```
- Any other keyword is followed by one space: `return`, `echo`, `print`, `new`, `clone`, `throw`, `yield`, `include`, `require`, `use`, `as`, `instanceof`, `and`, `or`, `xor`, `case`.
```php
echo($a);
return($b);
$o = new  Foo( 1 );
```
```php
echo ( $a );
return ( $b );
$o = new Foo( 1 );
```
- No space before `,` or `;`, one space after.
```php
f( $a ,$b ,$c ) ;
```
```php
f( $a, $b, $c );
```
- Binary operators, `=`, `=>`, `.`, `?:`, `??` and the `?` and `:` of a ternary: one space each side.
```php
$a=$b+$c*2;
$s='x'.$y.'z';
$t=$a?$b:$c;
$u=$a?:$b;
$v=$a??$b;
```
```php
$a = $b + $c * 2;
$s = 'x' . $y . 'z';
$t = $a ? $b : $c;
$u = $a ?: $b;
$v = $a ?? $b;
```
- Prefix and postfix operators are tight: `-$x`, `!$x`, `~$x`, `@f()`, `...$rest`, `++$i`, `$i++`, `&$ref`.
```php
$a = - $b + + $c;
$d = ! $e;
$f = @ g();
$i ++;
```
```php
$a = -$b + +$c;
$d = !$e;
$f = @g();
$i++;
```
- Member access is tight: `->`, `?->`, `::`.
```php
$a = $b -> c ?-> d;
$e = F :: G :: $h;
```
```php
$a = $b->c?->d;
$e = F::G::$h;
```
- A cast is one tight token: `(int)$x`. Spaces inside the parentheses go away.
```php
$a = ( int ) $b;
$c = (string) $d . (float)$e;
```
```php
$a = (int)$b;
$c = (string)$d . (float)$e;
```
- Named arguments and the colon of an alternative syntax or a `case`: no space before the colon, one after. The colon of a return type is the same.
```php
f( name : 1 );
function g() : int { return 1; }
case 1 :
```
```php
f( name: 1 );
function g(): int { return 1; }
case 1:
```
- A nullable type, a reference parameter and a spread are tight to what they apply to. A union or intersection type written without spaces stays tight, one written with spaces keeps its spaces.
```php
function f( ?int  $a ,array &$b,int ...$c,int|string  $d ,A&B $e ) {}
```
```php
function f( ?int $a, array &$b, int ...$c, int|string $d, A&B $e ) {}
```
- Attributes: `#[ Name( args ) ]`, one space after `#[` and before `]`.
```php
#[Route('/x',methods:['GET'])]
function f() {}
```
```php
#[ Route( '/x', methods: [ 'GET' ] ) ]
function f() {}
```
- A group `use` has the braces tight to the backslash.
```php
use App\Models\{Customer,Payment};
```
```php
use App\Models\{ Customer, Payment };
```
- Trailing comments: at least one space after the code.
```php
$a = 1;// one
```
```php
$a = 1; // one
```

## Indentation
- One tab per level. Padding from the left margin is tabs while a tab (4 columns) fits, then spaces. Padding inside a line is spaces only.
- A block body is one tab in from the line holding its `{`, and its `}` is at that line's indent.
```php
class A
{
public function f()
{
if( $a )
{
b();
}
}
}
```
```php
class A
{
	public function f()
	{
		if( $a )
		{
			b();
		}
	}
}
```
- Continuation lines inside brackets align under the first item after the opening bracket. If the bracket ends its line, the items are one tab in and the closing bracket is at the indent of the line that opened it. A closing bracket for items that started after the opener goes under the opener.
```php
$a = [ 1, 2,
3, 4,
];
$b = f( $x,
$y );
```
```php
$a = [ 1, 2,
       3, 4,
     ];
$b = f( $x,
        $y );
```
- An own-line `[` after a line ending in `=` or `=>` is at that line's indent, its items are one tab in.
```php
$config =
[
'host' => 'x',
'port' => 1,
];
```
```php
$config =
[
	'host' => 'x',
	'port' => 1,
];
```
- A line starting with `&&`, `||`, `?`, `:`, `.` or another binary operator aligns under the start of the expression, after the last `=`, `=>` or `return` of the statement. A line starting with `->` aligns under the first `->` of the statement, or is one tab in when the first line has none.
```php
$tern = ( $a > $b )
? 'greater'
: 'not greater';

$r = $q->select( 'id' )
->where( 'x' )
->get();

$s = $q
->select( 'id' )
->get();
```
```php
$tern = ( $a > $b )
		? 'greater'
		: 'not greater';

$r = $q->select( 'id' )
	   ->where( 'x' )
	   ->get();

$s = $q
	->select( 'id' )
	->get();
```
- The `{` of a closure that sits inside a call is at the indent of the line that holds the closure's header, its body one tab in.
```php
$evens = array_filter( $numbers, function( $n )
{
return $n % 2 === 0;
} );
```
```php
$evens = array_filter( $numbers, function( $n )
{
	return $n % 2 === 0;
} );
```
- Comment lines and attribute lines take the indent of the line below them.
```php
class A
{
// the field
public $a;
}
```
```php
class A
{
	// the field
	public $a;
}
```
- Alternative syntax (`if( ):` ... `endif;`, and the same for `for`, `foreach`, `while`, `switch`, `declare`) indents its body like a brace block, with `else:`, `elseif( ):` and the `end` line at the opening line's indent.
```php
if( $a ):
b();
elseif( $c ):
d();
else:
e();
endif;
```
```php
if( $a ):
	b();
elseif( $c ):
	d();
else:
	e();
endif;
```
- In a `switch`, `case` and `default` are one tab in from the brace and their statements one more.
```php
switch( $x )
{
case 1:
a();
break;
default:
b();
}
```
```php
switch( $x )
{
	case 1:
		a();
		break;
	default:
		b();
}
```

## Alignment
A block is consecutive statements of the same kind and indent, with no blank line or comment line between them. A statement continuing over further lines belongs to the block. Padding applies to blocks of two or more, a lone statement is single-spaced. Padding is spaces and the longest line has one space.

**Assignments:** the left sides are padded and the operators end in the same column, so `=`, `+=` and `.=` line up on their right edge.
```php
$name = 'Ada';
$isActive = true;
$ratio += 0.5;
```
```php
$name     = 'Ada';
$isActive = true;
$ratio   += 0.5;
```

**Class members and constants:** the `=` of consecutive `const`, property and enum `case` lines, whatever their modifiers.
```php
public const TABLE = 'models';
public const VERSION = 2;
```
```php
public const TABLE   = 'models';
public const VERSION = 2;
```
```php
public static int $count = 0;
protected ?string $label = null;
private array $data = [];
```
```php
public static int $count = 0;
protected ?string $label = null;
private array $data      = [];
```

**Calls:** consecutive single-line calls of the same function pad the first argument whose width differs (never the last), so the next argument lines up.
```php
Log( 'info', 'started' );
Log( 'debug', 'configuration loaded' );
Log( 'error', 'nothing' );
```
```php
Log( 'info',  'started' );
Log( 'debug', 'configuration loaded' );
Log( 'error', 'nothing' );
```

**Conditions:** consecutive continuation lines starting with `||` or `&&` line up the comparison operator of their first parenthesized comparison. The first line of the condition is not padded.
```php
if( ( $a > 0 )
&& ( $mode < 10 )
&& ( count( $items ) > 0 ) )
{
	b();
}
```
```php
if( ( $a > 0 )
	&& ( $mode           < 10 )
	&& ( count( $items ) > 0 ) )
{
	b();
}
```

**Arrays and match arms over several lines:** the `=>` of the lines line up. Lines without `=>` (a spread, a plain item) are skipped without ending the block. A blank line or a comment line ends it. A lone line is not padded.
```php
$config = [
'host' => 'localhost',
'database' => 'app',
...$defaults,
'x' => 1,
];

$label = match( true )
{
$a < 0 => 'negative',
$a === 0 => 'zero',
default => 'positive',
};
```
```php
$config = [
	'host'     => 'localhost',
	'database' => 'app',
	...$defaults,
	'x'        => 1,
];

$label = match( true )
{
	$a < 0   => 'negative',
	$a === 0 => 'zero',
	default  => 'positive',
};
```

**Trailing comments** on consecutive lines line up. The shared column is the largest, over the lines, of the end of the code plus the author's gap (at least one space).
```php
$a = 1; // first
$bcd = 22;   // second
```
```php
$a   = 1;    // first
$bcd = 22;   // second
```

## Line breaks and blank lines
- Allman braces: the `{` of `function`, closures, `if`, `else`, `elseif`, `for`, `foreach`, `while`, `do`, `try`, `catch`, `finally`, `switch`, `match`, `class`, `interface`, `trait`, `enum`, `namespace`, trait `use` blocks, methods and bare blocks goes on its own line when it ends a line. A comment after it stays on the line it came from. `else`, `elseif`, `catch` and `finally` start their own line after the `}`, so `} else {` becomes three lines.
```php
class A extends B {
	public function f() {
		if( $a ) {
			b();
		} else {
			c();
		}
	}
}
```
```php
class A extends B
{
	public function f()
	{
		if( $a )
		{
			b();
		}
		else
		{
			c();
		}
	}
}
```
- Not moved: object-like braces (`$o->{ $name }`, `use A\{ B, C }`), blocks whose `{` is followed by code on the same line, and a `}`.
- A statement block has at least one blank line above and below. This covers `if` chains, loops, `try`, `switch`, functions, methods, classes, interfaces, traits, enums and a call with a multi-line closure. A comment or an attribute line directly above belongs to the block, so the blank goes above it.
```php
$a = 1;
if( $b )
{
	c();
}
$d = 2;
```
```php
$a = 1;

if( $b )
{
	c();
}

$d = 2;
```
```php
class A
{
	public $x = 1;
	#[ Deprecated ]
	public function f()
	{
	}
	public $y = 2;
}
```
```php
class A
{
	public $x = 1;

	#[ Deprecated ]
	public function f()
	{
	}

	public $y = 2;
}
```
- A blank line is never added right after an opening line, before a closing bracket, before `else`, `elseif`, `catch`, `finally` or the `while` of a `do`, at the start of the file, or after a `case x:` line. Existing blank lines are never removed or changed.
- A `match` is an expression, so it gets no blank lines of its own.
- Left to the author: blank lines around `return` and other statements, grouping, extra blank lines.

## Files and templates
- A PHP file (an optional `#!` line, `<?php`, code, an optional `?>`) is formatted as code only, with the rules above.
- Any other file is a template: HTML with PHP islands. The formatter replaces each island by a placeholder, hands the HTML to the html formatter (see `html-rules.md`) and puts the islands back. HTML text, attributes and tags follow the html rules.
```php
<ul>
<?php foreach($xs as $x): ?>
<li class="item"><?=$x?></li>
<?php endforeach; ?>
</ul>
```
```php
<ul>
	<?php foreach( $xs as $x ): ?>
		<li class = "item"><?= $x ?></li>
	<?php endforeach; ?>
</ul>
```
- An island alone on its line that opens a block (`if( ):`, `foreach( ):`, `... {`) indents the HTML up to the island that closes it (`endif;`, `endforeach;`, `}`). `else:`, `elseif( ):` and `} else {` close and open again. An island in the middle of a line does not change the depth.
```php
<?php foreach( $rows as $row ) { ?>
<p><?= $row ?></p>
<?php } ?>
```
```php
<?php foreach( $rows as $row ) { ?>
	<p><?= $row ?></p>
<?php } ?>
```
- A one-line island is `<?php code ?>` or `<?= expression ?>`, one space inside the tags, and its code follows the spacing rules above. Braces and Allman rules do not apply inside it.
```php
<?php   include 'a.php';?>
<?=$title?>
```
```php
<?php include 'a.php'; ?>
<?= $title ?>
```
- A multi-line island keeps its tags on their own lines. Its code is formatted like a PHP file, one tab in from the line of the opening tag, and `?>` goes back to that indent.
```php
<div>
<?php
$user=Current();
if($user)
{
echo 1;
}
?>
</div>
```
```php
<div>
	<?php
		$user = Current();

		if( $user )
		{
			echo 1;
		}
	?>
</div>
```
- Style and script contents go to the css and js formatters through the html formatter. PHP islands inside them are kept as words.
- The `case` lines of a `switch` in a template (which PHP only allows in tags of their own) are not supported. Use `if( ): ... elseif( ): ... endif;`.

## File
- Tabs only for indentation. No trailing whitespace on lines the formatter writes.
- Invalid UTF-8, an unterminated string, heredoc or comment, or an unmatched or mismatched bracket is reported as `line:col message`, and nothing is formatted. A template whose html cannot be formatted (an unclosed element for instance) is reported by the html formatter in the same way.

# Open items

Each says what the formatter does today.

- **Short tags:** only `<?php` and `<?=` open PHP. `<?` alone is left as text, so `<?xml` is never touched.
- **Unusual nesting in templates:** an island that opens in one HTML element and closes in another makes the html formatter fail. The formatter then retries without any indent from the islands.
- **Wide characters** count one column in alignment.
- **Union and intersection types:** `A|B` written without spaces stays tight, `FLAG_A|FLAG_B` (bit flags) too. Written with spaces they keep one space.
- **Braceless `do ... while`, and `else` after an alternative syntax block** are not given braces.
