## Prerequisites
 - A PLCC project is open
 - An empty .plcc file is open

## Procedure

### Valid Syntax
1. Insert the following text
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
2. The syntax will be highlighted

### Invalid Syntax
1. Insert the following text
```
# a new language
DO '\|'
%
<thing/> ::= DO

```

2. The syntax will be highlighted but there will be a red underline under the erroneous forward slash.
If you hover the cursor over it, it will give you a possibly helpful error message about what type of token(s) was expected, and what token was received.
