This page lists the words that ship in Laskin's builtin dictionary. Programs are stack-based: values are pushed onto a data stack, and words consume and produce values according to their stack effect.

Stack effects use Forth-style notation: values before `--` are inputs (deepest first, top of stack last), and values after `--` are outputs.

Many words are registered with a type prefix such as `string:length` or `number:sin`. When the top of the stack has a matching type, the short name (for example `length` or `sin`) is looked up as `type:name` first, so you can usually write the unprefixed form.

## Table of contents

- [General words](#general-words)
- [Boolean](#boolean)
- [Number](#number)
- [String](#string)
- [Vector](#vector)
- [Record](#record)
- [Quote](#quote)
- [Date](#date)
- [Time](#time)
- [Month](#month)
- [Weekday](#weekday)

## General words

### Comparison and arithmetic

#### `=`

**Stack effect:** `( any any -- boolean )`

Tests whether the given values are equal.

#### `<>`

**Stack effect:** `( any any -- boolean )`

Tests whether the given values are not equal.

#### `>`

**Stack effect:** `( any any -- boolean )`

Performs greater than comparison on the values.

#### `<`

**Stack effect:** `( any any -- boolean )`

Performs less than comparison on the values.

#### `>=`

**Stack effect:** `( any any -- boolean )`

Performs greater than or equals comparison on the values.

#### `<=`

**Stack effect:** `( any any -- boolean )`

Performs less than or equals comparison on the values.

#### `+`

**Stack effect:** `( any any -- any )`

Performs addition on the values.

#### `-`

**Stack effect:** `( any any -- any )`

Performs substraction on the values.

#### `*`

**Stack effect:** `( any any -- any )`

Performs multiplication on the values.

#### `/`

**Stack effect:** `( any any -- any )`

Performs division on the values.

#### `%`

**Stack effect:** `( any any -- any )`

Performs modulation on the values.

### Type predicates

#### `boolean?`

**Stack effect:** `( any -- any boolean )`

Tests whether given value is boolean.

#### `date?`

**Stack effect:** `( any -- any boolean )`

Tests whether given value is date.

#### `month?`

**Stack effect:** `( any -- any boolean )`

Tests whether given value is month.

#### `number?`

**Stack effect:** `( any -- any boolean )`

Tests whether given value is number.

#### `vector?`

**Stack effect:** `( any -- any boolean )`

Tests whether given value is vector.

#### `record?`

**Stack effect:** `( any -- any boolean )`

Tests whether given value is record.

#### `string?`

**Stack effect:** `( any -- any boolean )`

Tests whether given value is string.

#### `time?`

**Stack effect:** `( any -- any boolean )`

Tests whether given value is time.

#### `quote?`

**Stack effect:** `( any -- any boolean )`

Tests whether given value is quote.

#### `weekday?`

**Stack effect:** `( any -- any boolean )`

Tests whether given value is weekday.

### Stack

#### `clear`

**Stack effect:** `( -- )`

Removes every value from the stack.

#### `dup`

**Stack effect:** `( any -- any any )`

Duplicates topmost value of the stack.

#### `drop`

**Stack effect:** `( any -- )`

Removes topmost value of the stack.

#### `nip`

**Stack effect:** `( any any -- any )`

Drops the first value and pushes the second value onto stack.

#### `over`

**Stack effect:** `( any any -- any any any )`

Copies second topmost value of the stack into topmost value of the stack.

#### `rot`

**Stack effect:** `( any any any -- any any any )`

Rotates the three topmost values on the stack.

#### `swap`

**Stack effect:** `( any any -- any any )`

Swaps positions of the two topmost values on the stack.

#### `tuck`

**Stack effect:** `( any any -- any any any )`

Copies the topmost value of the stack as the third topmost value of the stack.

#### `depth`

**Stack effect:** `( -- number )`

Returns the number of values in the stack.

### Conversion and output

#### `>string`

**Stack effect:** `( any -- string )`

Returns textual representation of the topmost value of the stack.

#### `>source`

**Stack effect:** `( any -- string )`

Converts topmost value of the stack into source code.

#### `.`

**Stack effect:** `( any -- )`

Outputs textual presentation of the topmost value of the stack with a newline after it.

#### `..`

**Stack effect:** `( any -- )`

Outputs textual presentation of the topmost value of the stack without printing a newline afterwards.

#### `.s`

**Stack effect:** `( -- )`

Outputs textual presentation of first ten values in the stack to the output.

### Control flow

#### `quit`

**Stack effect:** `( -- )`

Terminates the interpreter.

#### `if`

**Stack effect:** `( quote boolean -- )`

Executes quote if given boolean value is true.

#### `if-else`

**Stack effect:** `( quote quote boolean -- )`

Executes first quote if given boolean value is true and the second one otherwise.

#### `while`

**Stack effect:** `( quote quote -- )`

Executes first quote as long as second quote pushes true into the stack.

#### `try`

**Stack effect:** `( quote quote -- )`

Executes first quote if second quote throws an error.

#### `try-else`

**Stack effect:** `( quote quote quote -- )`

Executes first quote if third quote does not throw error and second quote otherwise.

### Dictionary

#### `lookup`

**Stack effect:** `( string -- quote )`

Searches for an word from the dictionary and returns quote associated with it. Name error will be thrown if dictionary does not contain such entry.

#### `define`

**Stack effect:** `( quote string -- )`

Inserts an word into the dictionary where quote is associated with the name given as string.

#### `delete`

**Stack effect:** `( string -- )`

Removes an word from the dictionary. Name error will be thrown if dictionary does not contain such entry.

#### `symbols`

**Stack effect:** `( -- vector )`

Constructs vector containing all words in the dictionary as strings.

### Modules and snapshots

#### `import`

**Stack effect:** `( string -- )`

Loads either a Laskin source file or a dynamically loaded library, depending on the file extension.

#### `snapshot`

**Stack effect:** `( string -- )`

Writes the current data stack and non-native dictionary words into a JSON snapshot file. Not available in WebAssembly builds.

## Boolean

### `true`

**Stack effect:** `( -- boolean )`

Returns boolean value of true.

### `false`

**Stack effect:** `( -- boolean )`

Returns boolean value of false.

### `boolean:not`

**Stack effect:** `( boolean -- boolean )`

Performs negation on the given boolean value.

### `boolean:and`

**Stack effect:** `( boolean boolean -- boolean )`

Performs logical and on the given boolean values.

### `boolean:or`

**Stack effect:** `( boolean boolean -- boolean )`

Performs logical or on the given boolean values.

### `boolean:xor`

**Stack effect:** `( boolean boolean -- boolean )`

Performs exclusive or on the given boolean values.

## Number

### `pi`

**Stack effect:** `( -- number )`

Returns value of pi.

### `e`

**Stack effect:** `( -- number )`

Returns Euler's number.

### `inf`

**Stack effect:** `( -- number )`

Returns infinity.

### `-inf`

**Stack effect:** `( -- number )`

Returns negative infinity.

### `nan`

**Stack effect:** `( -- number )`

Returns not a number.

### `number:has-unit?`

**Stack effect:** `( number -- number boolean )`

Tests whether number has measurement unit.

### `number:unit`

**Stack effect:** `( number -- number string )`

Returns symbol of the measurement unit that the number has. For example kilometer would be "km", minutes "min" and so on. Unit error will be thrown if the number does not have measurement unit.

### `number:unit-type`

**Stack effect:** `( number -- number string )`

Returns textual description of the measurement unit type that the number has. For example kilometer would return "length", kilogram would return "weight" and minutes would return "time". Unit error will be thrown if the number does not have measurement unit.

### `number:drop-unit`

**Stack effect:** `( number -- number )`

Removes the measurement unit from the number, if it has one.

### `number:inf?`

**Stack effect:** `( number -- number boolean )`

Tests whether number represents infinity.

### `number:nan?`

**Stack effect:** `( number -- number boolean )`

Tests whether number represents NaN.

### `number:range`

**Stack effect:** `( number number -- vector )`

Constructs an vector of numbers within between the given minimum and maximum boundaries. For example `1 3 range` would return vector containing numbers 1 and 2.

### `number:clamp`

**Stack effect:** `( number number number -- number )`

Ensures that number is between given minimum and maximum boundaries.

### `number:times`

**Stack effect:** `( quote number -- )`

Executes quote given number of times.

### `number:ceil`

**Stack effect:** `( number -- number )`

Rounds the number to the next higher or equal representable integer.

### `number:floor`

**Stack effect:** `( number -- number )`

Rounds the number to the next lower or equal representable integer.

### `number:round`

**Stack effect:** `( number -- number )`

Rounds the number to the nearest representable integer, rounding halfway cases away from zero.

### `number:round-places`

**Stack effect:** `( number number -- number )`

Rounds the deeper number to the given number of decimal places (top of stack), rounding halfway cases away from zero.

### `number:exp`

**Stack effect:** `( number -- number )`

Computes *e* raised to the power of the number.

### `number:exp2`

**Stack effect:** `( number -- number )`

Computes 2 raised to the power of the number.

### `number:expm1`

**Stack effect:** `( number -- number )`

Computes *e*^x − 1 for the number *x*.

### `number:log`

**Stack effect:** `( number -- number )`

Computes the natural logarithm of the number.

### `number:log10`

**Stack effect:** `( number -- number )`

Computes the base-10 logarithm of the number.

### `number:log2`

**Stack effect:** `( number -- number )`

Computes the base-2 logarithm of the number.

### `number:log1p`

**Stack effect:** `( number -- number )`

Computes ln(1 + *x*) for the number *x*.

### `number:pow`

**Stack effect:** `( number number -- number )`

Raises the deeper number to the power of the topmost number.

### `number:sqrt`

**Stack effect:** `( number -- number )`

Computes the square root of the number.

### `number:cbrt`

**Stack effect:** `( number -- number )`

Computes the cube root of the number.

### `number:hypot`

**Stack effect:** `( number number -- number )`

Computes the hypotenuse √(a² + b²) of the two numbers.

### `number:acos`

**Stack effect:** `( number -- number )`

Computes the inverse cosine of the number (radians).

### `number:asin`

**Stack effect:** `( number -- number )`

Computes the inverse sine of the number (radians).

### `number:atan`

**Stack effect:** `( number -- number )`

Computes the inverse tangent of the number (radians).

### `number:atan2`

**Stack effect:** `( number number -- number )`

Computes the two-argument inverse tangent of the numbers.

### `number:cos`

**Stack effect:** `( number -- number )`

Computes the cosine of the number (radians).

### `number:sin`

**Stack effect:** `( number -- number )`

Computes the sine of the number (radians).

### `number:tan`

**Stack effect:** `( number -- number )`

Computes the tangent of the number (radians).

### `number:deg`

**Stack effect:** `( number -- number )`

Converts radians to degrees.

### `number:rad`

**Stack effect:** `( number -- number )`

Converts degrees to radians.

### `number:sinh`

**Stack effect:** `( number -- number )`

Computes the hyperbolic sine of the number.

### `number:cosh`

**Stack effect:** `( number -- number )`

Computes the hyperbolic cosine of the number.

### `number:tanh`

**Stack effect:** `( number -- number )`

Computes the hyperbolic tangent of the number.

### `number:asinh`

**Stack effect:** `( number -- number )`

Computes the inverse hyperbolic sine of the number.

### `number:acosh`

**Stack effect:** `( number -- number )`

Computes the inverse hyperbolic cosine of the number.

### `number:atanh`

**Stack effect:** `( number -- number )`

Computes the inverse hyperbolic tangent of the number.

### `number:>month`

**Stack effect:** `( number -- month )`

Converts number into a month assuming that January is 1 and December is 12 and so on. Range error will be thrown if the number is out of range.

### `number:>weekday`

**Stack effect:** `( number -- weekday )`

Converts number into day of week assuming that Sunday is 1 and Saturday is 7 and so on. Range error will be thrown if the number is out of range.

## String

### `string:length`

**Stack effect:** `( string -- string number )`

Returns the number of characters in the string.

### `string:chars`

**Stack effect:** `( string -- string vector )`

Extracts characters from string and returns them in vector of substrings.

### `string:runes`

**Stack effect:** `( string -- string vector )`

Extracts all Unicode code points of characters in the string and returns them as numbers inside vector.

### `string:words`

**Stack effect:** `( string -- string vector )`

Extracts all whitespace separated words from the string and returns them in vector.

### `string:lines`

**Stack effect:** `( string -- string vector )`

Extracts all lines from the string and returns them in vector.

### `string:starts-with?`

**Stack effect:** `( string string -- boolean )`

Tests whether string has the same prefix than the other string.

### `string:ends-with?`

**Stack effect:** `( string string -- boolean )`

Tests whether string has the same suffix than the other string.

### `string:includes?`

**Stack effect:** `( string string -- boolean )`

Tests whether string contains the other string somewhere in it's contents.

### `string:index-of`

**Stack effect:** `( string string -- boolean|number )`

Finds first position of substring from a string and returns it's index, or false if the substring does not exist in the string.

### `string:last-index-of`

**Stack effect:** `( string string -- boolean|number )`

Finds last position of substring from a string and returns it's index, or false if the substring does not exist in the string.

### `string:reverse`

**Stack effect:** `( string -- string )`

Returns reversed copy of the string.

### `string:lower-case`

**Stack effect:** `( string -- string )`

Converts all upper case characters into lower case.

### `string:upper-case`

**Stack effect:** `( string -- string )`

Converts all lower case characters into upper case.

### `string:swap-case`

**Stack effect:** `( string -- string )`

Converts all lower case characters into upper case and vice versa.

### `string:trim`

**Stack effect:** `( string -- string )`

Removes whitespace from beginning and end of the string.

### `string:trim-start`

**Stack effect:** `( string -- string )`

Removes whitespace from beginning of the string.

### `string:trim-end`

**Stack effect:** `( string -- string )`

Removes whitespace from the end of the string.

### `string:substring`

**Stack effect:** `( number number string -- string )`

Returns portion of the string based on given begin and end index. Negative indices are supported. Range error will be thrown if either of the indices are out of bounds.

### `string:split`

**Stack effect:** `( string string -- vector )`

Splits the string into substrings based on pattern given as another string.

### `string:repeat`

**Stack effect:** `( number string -- string )`

Repeats string given number of times.

### `string:replace`

**Stack effect:** `( string string string -- string )`

Finds a substring from a string and replaces it with given replacement returning result.

### `string:pad-start`

**Stack effect:** `( number string string -- string )`

Makes sure that a string is long enough by adding a padding string to it's start required number of times.

### `string:pad-end`

**Stack effect:** `( number string string -- string )`

Makes sure that a string is long enough by adding a padding string to it's end required number of times.

### `string:@`

**Stack effect:** `( number string -- string )`

Picks a character from given index and returns it as a string. Negative indices are supported. Range error will be thrown if the index is out of bounds.

### `string:>number`

**Stack effect:** `( string -- number )`

Parses string as number and returns result. Range error will be thrown if the string cannot be parsed as number.

### `string:>quote`

**Stack effect:** `( string -- quote )`

Parses string as Laskin program and turns it into an executable quote.

## Vector

### `vector`

**Stack effect:** `( number -- vector )`

Constructs vector from given number of values extracted from the stack.

### `vector:length`

**Stack effect:** `( vector -- vector number )`

Returns the number of elements in the vector.

### `vector:max`

**Stack effect:** `( vector -- any )`

Returns the maximum value contained in the vector. Range error is thrown if the vector is empty.

### `vector:min`

**Stack effect:** `( vector -- any )`

Returns the minimum value contained in the vector. Range error is thrown if the vector is empty.

### `vector:mean`

**Stack effect:** `( vector -- any )`

Returns the mean value contained in the vector. Range error is thrown if the vector is empty.

### `vector:sum`

**Stack effect:** `( vector -- any )`

Sums all values inside the vector together. Range error is thrown if the vector is empty.

### `vector:for-each`

**Stack effect:** `( quote vector -- )`

Executes quote once for each value in the vector.

### `vector:map`

**Stack effect:** `( quote vector -- vector )`

Constructs new vector from results of what executing the given quote once for every value in the vector will return.

### `vector:filter`

**Stack effect:** `( quote vector -- vector )`

Constructs new vector by filtering the existing one by executing the quote once for every value in the vector, leaving out those for which the quote returns false.

### `vector:reduce`

**Stack effect:** `( quote vector -- any )`

Performs reduce operation on the vector by calling the quote once for every other value in the vector except the first one. Range error will be thrown if the vector is empty.

### `vector:prepend`

**Stack effect:** `( any vector -- vector )`

Constructs new vector from the one given with the new value prepended into it.

### `vector:append`

**Stack effect:** `( any vector -- vector )`

Constructs new vector from the one given with the new value appended into it.

### `vector:insert`

**Stack effect:** `( any number vector -- vector )`

Inserts new value at the given index. Negative indices are supported. Throws range error if given index is out of bounds.

### `vector:reverse`

**Stack effect:** `( vector -- vector )`

Returns reversed copy of the vector.

### `vector:extract`

**Stack effect:** `( vector -- any... )`

Pushes all values inside the vector onto the stack.

### `vector:sort`

**Stack effect:** `( vector -- vector )`

Performs quicksort on the vector.

### `vector:@`

**Stack effect:** `( number vector -- any )`

Extracts an value from given index from the vector. Negative indices are supported. Range error will be thrown if given index is out of bounds.

### `vector:@=`

**Stack effect:** `( any number vector -- vector )`

Constructs new vector by replacing value in the existing one on given index. Negative indices are supported. Range error will be thrown if given index is out of bounds.

### `vector:>date`

**Stack effect:** `( vector -- date )`

Assumes that the vector contains date data (year, month, day of month) and constructs an date from it. Range error will be thrown if the values inside the vector cannot be used to construct a date.

### `vector:>time`

**Stack effect:** `( vector -- time )`

Assumes that the vector contains time data (hour, minute, second) and constructs a time value from it. Range error will be thrown if the values inside the vector cannot be used to construct a time.

## Record

### `record:size`

**Stack effect:** `( record -- record number )`

Returns the number of properties in the quote.

### `record:keys`

**Stack effect:** `( record -- record vector )`

Returns all property names of the record in an vector.

### `record:values`

**Stack effect:** `( record -- record vector )`

Returns all property values of the record in an vector.

### `record:for-each`

**Stack effect:** `( quote record -- )`

Executes quote once for each property (name and value) in the record.

### `record:map`

**Stack effect:** `( quote record -- record )`

Constructs an record from results of executing the quote once for each property (name and value) in the record.

### `record:filter`

**Stack effect:** `( quote record -- record )`

Constructs an record from properties of the record for which the execution of the quote (with name and value given) returns true.

### `record:@`

**Stack effect:** `( string record -- any )`

Extracts property from the record. Range error will be thrown if no such property exist in the record.

### `record:@=`

**Stack effect:** `( any string record -- record )`

Constructs new record with new property injected (or old one replaced) to it.

### `record:>vector`

**Stack effect:** `( record -- vector )`

Converts record into vector of key-value pairs made from properties of the record.

## Quote

### `quote:call`

**Stack effect:** `( quote -- )`

Executes quote.

### `quote:compose`

**Stack effect:** `( quote quote -- quote )`

Constructs quote that calls two quotes.

### `quote:curry`

**Stack effect:** `( any quote -- quote )`

Constructs quote that curries given value as argument for the quote.

### `quote:negate`

**Stack effect:** `( quote -- quote )`

Constructs quote that negates result of given quote.

### `quote:dip`

**Stack effect:** `( any quote -- any )`

Temporarily hides given value from the stack and calls given quote. Once the quote has returned from it's execution, hidden value will be placed back on the stack.

## Date

### `today`

**Stack effect:** `( -- date )`

Returns current date.

### `tomorrow`

**Stack effect:** `( -- date )`

Returns tomorrow's date.

### `yesterday`

**Stack effect:** `( -- date )`

Returns yesterday's date.

### `date:year`

**Stack effect:** `( date -- date number )`

Extracts year from the date.

### `date:month`

**Stack effect:** `( date -- date month )`

Extracts month from the date.

### `date:day`

**Stack effect:** `( date -- date number )`

Extracts day of the month from the date.

### `date:weekday`

**Stack effect:** `( date -- date weekday )`

Extracts day of the week from the date.

### `date:day-of-year`

**Stack effect:** `( date -- date number )`

Extracts day of the year from the date.

### `date:days-in-month`

**Stack effect:** `( date -- date number )`

Determines how many days there are in the month of the date.

### `date:days-in-year`

**Stack effect:** `( date -- date number )`

Determines how many days there are in the year of the date.

### `date:leap-year?`

**Stack effect:** `( date -- date boolean )`

Tests whether given date occurs on leap year.

### `date:format`

**Stack effect:** `( string date -- string )`

Formats date with strftime().

### `date:>number`

**Stack effect:** `( date -- number )`

Converts date into UNIX timestamp.

### `date:>vector`

**Stack effect:** `( date -- vector )`

Extracts year, month and day of month from the date and returns them inside an vector.

## Time

### `now`

**Stack effect:** `( -- time )`

Returns current time.

### `time:hour`

**Stack effect:** `( time -- time number )`

Returns hour of the time.

### `time:minute`

**Stack effect:** `( time -- time number )`

Returns minute of the time.

### `time:second`

**Stack effect:** `( time -- time number )`

Returns seconds of the time.

### `time:format`

**Stack effect:** `( string time -- string )`

Formats time with strftime().

### `time:>number`

**Stack effect:** `( time -- number )`

Constructs UNIX timestamp from the time.

### `time:>vector`

**Stack effect:** `( time -- vector )`

Extracts hour, minutes and seconds from the time and returns them as a vector of number.

## Month

### `january`

**Stack effect:** `( -- month )`

Returns January.

### `february`

**Stack effect:** `( -- month )`

Returns February.

### `march`

**Stack effect:** `( -- month )`

Return March.

### `april`

**Stack effect:** `( -- month )`

Returns April.

### `may`

**Stack effect:** `( -- month )`

Returns May.

### `june`

**Stack effect:** `( -- month )`

Returns June.

### `july`

**Stack effect:** `( -- month )`

Returns July.

### `august`

**Stack effect:** `( -- month )`

Returns August.

### `september`

**Stack effect:** `( -- month )`

Returns September.

### `october`

**Stack effect:** `( -- month )`

Returns October.

### `november`

**Stack effect:** `( -- month )`

Returns November.

### `december`

**Stack effect:** `( -- month )`

Returns December.

### `month:>number`

**Stack effect:** `( month -- number )`

Converts month into a number. January is 1, December 12 and so on.

## Weekday

### `sunday`

**Stack effect:** `( -- weekday )`

Returns Sunday.

### `monday`

**Stack effect:** `( -- weekday )`

Returns Monday.

### `tuesday`

**Stack effect:** `( -- weekday )`

Returns Tuesday.

### `wednesday`

**Stack effect:** `( -- weekday )`

Returns Wednesday.

### `thursday`

**Stack effect:** `( -- weekday )`

Returns Thursday.

### `friday`

**Stack effect:** `( -- weekday )`

Returns Friday.

### `saturday`

**Stack effect:** `( -- saturday )`

Returns Saturday.

### `weekday:weekend?`

**Stack effect:** `( weekday -- weekday boolean )`

Tests whether given day of the week is on weekend.

### `weekday:>number`

**Stack effect:** `( weekday -- number )`

Converts day of the week into number where Sunday is 1 and Saturday 7.