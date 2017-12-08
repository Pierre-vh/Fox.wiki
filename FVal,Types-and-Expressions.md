# FVal 
The **FValue** or **FVal** for short, works like this : 

`// Alias for a variant holding every type possible in the interpreter.`<br>
`typedef std::variant<int, float, char, std::string, bool> FVal;`

With it,I added a few helper functions and defines.

To represent the invalid state: <br>
`#define invalid_index std::numeric_limits<std::size_t>::max()`

To check the type of a FVal with its index. <br>
`#define fval_int 0`
`#define fval_float 1`
`#define fval_char 2`
`#define fval_str 3`
`#define fval_bool 4`


To "dump" a FVal's content: <br>
`std::string Moonshot::dumpFVal(const FVal &var);`

To get a sample FVal from an index.<br>
This function will return a FVal with a sample value of the type requested. If you call it with `fval_int` It'll return you a FVal, holding a int value of zero.
`FVal getSampleFValForIndex(const std::size_t& t);`

# Types
## General comments & typing discipline.

Here's a small table !
![](https://i.imgur.com/xluq2OY.png)

(tba)

## Typecast system
(tba)
## Runtime Expression Evaluation
(tba)

