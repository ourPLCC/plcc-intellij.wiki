## Prerequisites
 - A PLCC project is created/imported/opened

## Procedure
 - On the left file tree view panel, on the src directory, right click **New > File** and name it a name ending with .plcc
 - Insert the following text
```
# a new language
DO '\|'
DOT '.'
SPACE '\s'
%
<lang> **= <char> +SPACE
<char>:Do ::= DO
<char>:Dot ::= DOT

```
 - The syntax will be highlighted
