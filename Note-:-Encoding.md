The encoding used for Char and String literals in Fox is UTF-8. It supports a wide variety of characters from a lot of languages. Currently, it supports Unicode 1.1.0 through the UTFCPP library.

As a result, the encoding for your files must be UTF-8 (with or without BOM) or ASCII to ensure a smooth compilation process without unexpected unicode shenanigans. 