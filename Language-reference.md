This document will evolve to eventually be a complete language reference, with a formal grammar definition. For this early release, it will remain an informal yet thorough coverage of the language's syntax and features.

## Source code representation

The source code files should be encoded in UTF-8.

## Lexical elements

### Comments

Agora supports two forms of comments:

* Line comments start with `//` and end at the end of the line
* Block comments start with `/*` and end at the next `*/`

### Semicolons

Statements are terminated with a semicolon, but the may be omitted in the source code. The scanner stage of the compiler automatically inserts the semicolons if the last token on the line is:

* an identifier
* a literal value
* one of the keywords `return`, `debug`, `break` or `continue`
* one of `++`, `--`, `)`, `]` or `}`

### Identifiers

An identifier is a sequence of letters, underscores and numbers. It must start with a letter.

The following identifiers are keywords in the language and may not be used as identifiers:

* if
* else
* for
* func
* return
* debug
* break
* continue

Additionally, the following identifiers are reserved and may not be used as variables:

* true
* false
* nil
* import
* panic
* recover
* len
* this
* args