## Prerequisites
 - A PLCC project is open
 - An empty .plcc file is open

## Procedure
 - Insert the following text
```
# a new language
DO '\|'
DOT '\.'
SPACE '\s'
%
<program> ::= <randomString>
<randomString> **= <char> +SPACE
<char>:Do ::= DO
<char>:Dot ::= DOT

```
 - The syntax will be highlighted
