# Welcome to the Haptiplan wiki!

## table of contents:
[Code guideline](https://github.com/Haptiplan/backend/wiki/Code-guideline)

### Should I use camelcase or snake case?

First, consider readability. In general, snake case is considered easier to read because the underscores make it clear where one word ends and the next begins. Camel case, on the other hand, can be harder to read because the lack of separators can make it difficult to quickly parse a variable name.
So in this project we are gonna use snake case for variable names and for class names and method names we are gonna use camelCase.

### Should I code in English or in German ?

We do code mostly in English. Here is Why:
* We sometimes have non-German people working with us so it it's easy for them
* We have some code coming from third parties (lib, framework,etc..), and this code is often in English, so we don't want to end up with a patchwork of  German-English code.

## Coding Standards & Best Practices To Follow

* Write as few lines as possible.
* Use appropriate naming conventions.
* Don’t use lengthy functions. Ideally, a single function should carry out a single task.
* Use the DRY (Don’t Repeat Yourself) principle. Automate repetitive tasks whenever necessary. The same piece of code should not be repeated in the script.
* Avoid Deep Nesting. Too many nesting levels make code harder to read and follow.
* Capitalize SQL special words and function names to distinguish them from table and column names.
* Avoid long lines. It is easier for humans to read blocks of lines that are horizontally short and vertically long.
* Use indentation to mark the beginning and end of control structures. Specify the code between them (Tips: There is a Plugin in VS code called Prettier that makes it automatically)















