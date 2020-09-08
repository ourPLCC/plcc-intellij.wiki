Student: Mark Nash

Advisor: James Heliotis

## Terms and Definitions
[PLCC](https://www.researchgate.net/publication/261961091_PLCC_A_programming_language_compiler_compiler) (Programming Language Compiler Compiler) is a command line interface (CLI) application written by RIT professors that receives input of a programming language specification and generates Java code that is an interpreter for the specified programming language. The language specification consists of one grammar and lexical specification file as well as zero or more partial java code files.

## Problem
PLCC currently is used for Rochester Institute of Technology’s Programing Language Concepts class within the Computer Science major. The tool helps students create programming languages without having to implement a tokenizer and parser every time they want to create one. They simply specify the tokens, the grammar, and any code they want executed when a grammar rule is recognised.

This is great except when syntax errors are detected in a grammar file and/or the included java code files. The errors that PLCC gives may be hard to decipher and/or hard to trace back to the input files. This wastes time and can make students frustrated.

This class has some prerequisite classes in which students program in Python, Java and C. These programming languages have high level IDEs publicly available, with most being open-source, that offer features like syntax highlighting, syntax error hints, and code completion. PLCC does not currently have this in any IDE

## Solution
IDEs usually offer the ability to add functionality to them through a plugin. RIT encourages the use of the JetBrains IDEs for [Java](https://www.jetbrains.com/idea/) and [Python](https://www.jetbrains.com/pycharm/) which have become quite popular. [VSCode](https://code.visualstudio.com/) is another IDE that is considered the most used IDE for the past 3 years according to the Stack Overflow developer survey. Since we know RIT students are familiar with the JetBrains IDEA platform, this is the only IDE being targeted for this project. 

The plugin will be called PLCC-JetBrains under the [ourPLCC](https://github.com/ourPLCC) github organization. It will be open source with a permissive license. The GitHub integrated issue tracker can be used to track issues. Students using the tool in the future can log bugs there so a future developer can fix them. The plugin will be published on the [Jetbrains Plugin Repository](https://plugins.jetbrains.com/) with each release >= 1.0.0. The plugin will use [Semantic Versioning](https://semver.org/).
The first feature to be developed is syntax highlighting. First the plugin needs to recognise the file structure. If it is recognised, it should make the project a PLCC project and do the syntax highlighting. If not, it should error. A user can also create a new PLCC project with the default file structure and PLCC file.

Different types of tokens will be highlighted in a different color so they are distinguishable. If a file syntax is incorrect, that line where the syntax differs will simply be the default non-highlighted color so the user knows it is not correct. This will first be implemented in the PLCC file, and a stretch goal would be to have this be implemented in a partial java file.

The second feature to be developed is the autocompletion of grammar rules. The tool should simply keep track of the current defined grammar rules and suggest them as the user types a right hand side of a grammar.

The third feature to be developed is syntax error hints. This includes squiggly lines under common invalid syntax when highlighted, like a missing ending quote to a regex string, unknown character somewhere, or omission of a % sign

The fourth feature would be to implement semantics error hints like an undefined regex, or undefined grammar rule, or undefined ijava file.

### Work Schedule

#### Milestone 1: September 11, 2020

Complete background work on plug-in framework for IntelliJ/IDEA.
Finalize and prioritize product feature list.
Develop and document software design plan

#### Milestone 2: October 9, 2020

Demonstrate partial implementation of the software, working inside the IDE.
Present an up-to-date informal document on software development status, and what is left to be done. (This may be facilitated by GitHub tools.)

#### Milestone 3: November 6, 2020

Demonstrate a largely bug-free complete implementation of the software.
Submit a draft of the final report, with a full outline and minimally the introductory/background material filled in.

### Deliverables
- Working code committed to the [ourPLCC GitHub organization](https://github.com/ourPLCC/) PLCC Jetbrains Plugin project
- Poster
- Final Report
- Educational conference paper (maybe)
