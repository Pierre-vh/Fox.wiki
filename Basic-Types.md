There are 5 Basic types in the Fox Programming language:

* `char` : a single character, or UTF-8 code point. It is 32 bits in size.
* `int` : a 64 Bits signed integer.
* `string`: a UTF-8 encoded string of variable length.
* `bool` : a boolean value. 0 means false, 1 (or everything that's not zero) means true. You can also use the `true` and `false` keywords to set its value.
* `float`: a single precision floating point value.

Out of theses 5 types, 3 are considered arithmetic: float, int, bool. This means you can freely perform conversions between them, and use the all the binary and unary operators on them.

As a result, the number of operators you can use on string and char are restricted. Currently, you can use : 

* \+ : This operator will perform a "concatenation". It accepts both the string and char as lhs/rhs and will always return a string. Example usages:
* * `"Hello Worl" + 'd' == "Hello World"`
* * `'a' + 'b' + 'c' == "abc"`
* * `"Hello" + ' ' + "World" == "Hello World"`
* Comparison operators : On strings, the < > <= >= operators will perform a lexicographical comparison. On Chars, they'll compare the unicode values. However, do note that theses operators are currently not encoding aware, so you could get unexpected results with special UTF-8 characters.

