# Development plan
See the [overview project plan](https://github.com/ourPLCC/plcc-intellij/wiki/Broad-Initial-Proposal) for broader details of the project

This project will mostly consist of the development and testing of the plugin. In order to integrate test-driven development principles, test cases in the form of PLCC files will be written with a comment in the file of what functionality the tool would have when the file is loaded in. This is good objective verification for more than half of the features being developed. For the rest of the features, manual test cases will be developed and tracked in the project's github repository. 

It would have been useful to do some user research to pick out the areas of most concern while using PLCC and try to focus on those first with the plugin, but it is too late for that since the semester has already started. I do plan on doing some informal user testing on the completed project before the deadline in order to give some more verification to my work. This could consist of 5 people currently using PLCC in the class they are enrolled in this semester.

# Prioritized Product Feature List
It is useful to produce an MVP at the end of the semester. The following are the features planning to be in the MVP. Additionally if I get time, or this project gains popularity, some stretch goals are defined as well.
## MVP
- Open a project (or start a new one) as a "PLCC project"

  This is the moduleBuilder extension point.
  - Detect PLCC if installed. If not, it should download it in the /home/$USER directory (for unix) and equivalent for Windows

    This is able to be done using the moduleBuilder extension point. It has some convenience to check for a toolchain (in our case, PLCC).
  - src directory will be marked as sources root 

    This will be achieved by loading a project template upon creation of the project using the projectTemplatesFactory extension point
  - A run configuration template exists for running PLCC with `scan`, `rep`, and `rep-t`

    This is done through the configurationType extension One can create a form with text boxes for the user to interact with.
  - able to recognize \*.plcc and \*.i.java

    For each file type, a *fileType* extension needs to be added to the plugin.xml with a class that extends LanguageFileType
- Syntax highlighting for PLCC

  First, a *.flex file needs to be created to be run with [jflex](https://jflex.de/). When created and executed, it will generate Java code to return the next "token" when the function it provides is called. Tokens are defined by a user. Next, a *.bnf file needs to be created to recognize grammar elements that can consist of many tokens. When run, it will generate the syntax recognizer for a given file.

  If the "parserDefinition" extension is registered in plugin.xml, The syntax recognizer runs for every file that has its extension, and runs every time the file contents is changed (caching previous states of the file so the file does not need to be recognized from scratch each time).

  Now that grammar rules can be recognized, an SyntaxHighlighterBase class needs to be extended that defines which color each grammar element will be. This is done by binding each grammar element to a TextAttributesKey specifying a DefaultLanguageHighlighterColors color type.
- Red underline for incorrect syntax

  This comes by default when a syntax recognizer is employed, but more useful error messages can be manually inserted. For the MVP, we will not be concerned with custom syntax error messages.
- Autocompletion

  A user should be able to write a PLCC file faster by typing less. When a user is typing the right side of a grammar rule, they should be presented with names of previously defined grammar rules and names of token types that have similar characters to what was typed so far. The user can then down-arrow through the possibilities, or just continue to type. Autocompletion will also be extended to the import of .i.java files based on if they exist or not.

  The referenceContributer and completionContributer are the necessary extensions for this functionality. A PSIElement's getReferences() method must be implemented to filter through the AST to find grammar elements that it references. After this is implemented, when a user starts to type a certain PLCC token, they will be shown other token types of that type. The BNF may need to be changed to add helper files if grammar rules are embedded in others and not easily accessible. This is called a *mixin*
- References and name resolution

  It may be useful to know where all usages of a defined grammar rule are in a given PLCC file, or even to trace back to where a grammar rule is defined. This will come for free after the referenceContributor extension is completed for the autocompletion feature.
- Auto-commenting

  When a user presses Ctrl+/ when the cursor is on any line of code in most languages built on the intellij platform, the whole line is commented out using that specific language's comment character sequence. The PLCC language supports commenting code, so this should be implemented. To do this, a simple `Commenter` class should be created with the comment character `#` as the getLineCommentPrefix() method return value.

## Stretch Goals
- Custom syntax error messages

  It is probably not the best to show the user a not useful message on why their syntax is not recognized, so it is better to give useful error messages so users can more quickly know what they wrote wrong. This is not the easiest thing to do because there are endless ways syntax could be incorrect, but it may be useful to at least take the low hanging fruit. The only problem is people create different trees. There is not a specific plan for this, but it is simply here to be a stub
- i.java file syntax highlighting

  This should not be the worst thing to do since an i.java file is simply a collection of classes and/or methods that correspond with the name of the `%%%` block they are contained in. There is a way to add in the features of another bnf definition inside an already defined definition. This is possible by implementing *ILazyParseableElementType* and parsing *Chameleon* tokens (tokens from another language)

- Error traceback to file

  Since the MVP may not address the syntax highlighting and semantic analysis of \*.i.java files, combined with the fact that it is not easily seen where these files get copied in the PLCC generated interpreter, it may be useful to direct a user to where in their i.java files their code execution broke (if their i.java file had to do with it).