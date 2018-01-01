# FVal 
The **FValue** or **FVal** for short, works like this : 

`// Alias for a variant holding every type possible in the interpreter.` <br>
`typedef void* FVAL_NULLTYPE; // This is used to represent the "void" state of a variant.`
`typedef std::variant<FVAL_NULLTYPE,int, float, char, std::string, bool, Moonshot::var::varattr> FVal;`

With it,I added a few helper functions and defines.

To represent the invalid state: <br>
`#define invalid_index std::numeric_limits<std::size_t>::max()`

To check the type of a FVal with its index. <br>
`// for the invalid_index state, used as an "error" index`<br>
`static constexpr std::size_t invalid_index = std::numeric_limits<std::size_t>::max();`<br>
`static constexpr std::size_t fval_void = 0;`<br>
`static constexpr std::size_t fval_int = 1;`<br>
`static constexpr std::size_t fval_float = 2;`<br>
`static constexpr std::size_t fval_char = 3;`<br>
`static constexpr std::size_t fval_str = 4;`<br>
`static constexpr std::size_t fval_bool = 5;`<br>
`static constexpr std::size_t fval_vattr = 6;`<br>


To "dump" a FVal's content: <br>
`std::string Moonshot::dumpFVal(const FVal &var);`

To get a sample FVal from an index.<br>
`FVal getSampleFValForIndex(const std::size_t& t);`
This function will return a FVal with a sample value of the type requested. If you call it with `fval_int` It'll return you a FVal, holding a int value of zero. <br>


# Types
## General comments & typing discipline.
The type discipline is quite static-strong oriented. Every type is known at compile time, and variable's type can not be changed later.

When your perform operations on 2 variables/const/etc. The result's type is the one of the lhs/rhs, depending on which is the largest. This is decided by the function `getBiggest`in Types.(h/cpp).

This is the general rule, but there's a few exceptions : 
* Comparisons return booleans. This is true for OR (||), AND (&&) and the other comparison operators (<=,>,==,etc.)
* Division returns a float. If you have a statement such as "let foo : int = 4/3;", the result of the division between 4 and 3 is first returned as a float, then converted (silently) to a integer.

## Typecast system
Anything can be cast, explicitely (with <expr> as <type>) or implicitely, if one of the following condition are met : 
* If the base expression returns an arithmetic type (int,char,bool,float) and the goal type is a basic type. (arithmetic types + strings).
* If the base expression returns a string, and the goal type is a string too. This results in a "pointless" cast.

## Runtime Expression Evaluation
(tba - Not fully implemented yet.)

