The lexer is the first part of the interpretation chain.

Its role is to transform the input into a **stream of tokens**. Each token is then recognized in one of thoses categories.

_This is for internal manipulation. You don't really need to know this._

* IDENTIFIER : user-defined id that are accepted by the regex `([A-Z]|[a-z]|_)([A-Z]|[0-9]|[a-z]|_)+`
* KEYWORD : A Reserved id. e.g. `let int func`
* SIGN : A Sign, a character `. + - ; ^ {` are signs !
* VALUE : Constant values

After that, they're divised in sub-categories.

For IDs, there is no sub-category. for Keywords, it's just assigned an enum, e.g. `T_INT` is the enum of `int`. <br>
For Signs, it's the same, e.g. : `P_COLON` is for `,` and finally values are recognized by one of the following : 		`VAL_CHAR VAL_INTEGER VAL_FLOAT VAL_BOOL VAL_STRING`

Potential errors that the lexer can 'throw' : 
* Met the end of the file before a closing delimiter for char/strings
* Newline characters (\\n) in string values declarations are illegal.Token concerned: + curtok_
* etc.

