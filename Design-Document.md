# Prioritized Product Feature List
## MVP
- Open a project (or start a new one) as a "PLCC project"
  - src directory will be marked as sources root
  - A run configuration template exists for running PLCC with `scan`, `rep`, and `rep-t` 
  - able to recognize \*.plcc and \*.i.java
    
    For each file type, a *fileType* extension needs to be added to the plugin.xml with a class that extends LanguageFileType
- Syntax highlighting for PLCC

  First, a *.flex file needs to be created to be run with [jflex](https://jflex.de/). When created and executed, it will generate Java code to return the next "token" when the function it provides is called. Tokens are defined by a user. Next, a *.bnf file needs to be created to recognize grammar elements that can consist of many tokens. When run, it will generate the syntax recognizer for a given file.

  If the "parserDefinition" extension is registered in plugin..xml, The syntax recognizer runs for every file that has its extension, and runs every time the file contents is changed (caching previous states of the file so the file does not need to be recognized from scratch each time).

  Now that grammar rules can be recognised, an SyntaxHighlighterBase class needs to be extended that defines which color each grammar element will be. This is done by binding each grammar element to a TextAttributesKey specifying a DefaultLanguageHighlighterColors color type.
## Stretch Goals