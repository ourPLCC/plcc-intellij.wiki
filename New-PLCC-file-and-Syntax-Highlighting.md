## Prerequisites
 - A PLCC project is open

## Procedure
 - On the left file tree view panel, on the src directory, right click **New > File** and name it a name ending with .plcc
 - Insert the following text
```
# a new language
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
