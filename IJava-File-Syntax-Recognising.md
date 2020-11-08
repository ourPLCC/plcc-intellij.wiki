# Prerequisites
- A PLCC project is open
- A empty .ijava file is open

# Procedure

## Valid Program
1. Insert the following text
```
AGrammarName
%%%
// Here be Java code
%%%
```
2. There is a green check mark in the upper right of the editor which means the syntax is valid (not necessarily the Java syntax inside the three % signs)

## Invalid Program
1. Insert the following text
```
AGrammarName
%
// Here be Java code
%%%
```
2. There will be a red underline under the erroneous single % sign. If you hover the cursor over it, it will give you a possibly helpful error message about what type of token(s) was expected, and what token was received.