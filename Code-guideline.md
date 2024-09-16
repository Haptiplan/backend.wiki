# Code guideline

### Should I use camelcase or snake case?

Readability is key. Snake case is easier to read, while camel case can be harder to parse.

We'll use snake case for variables and camel case for classes and methods.

### Route names

For the routing names we use a dot to separate the words. 
Example: ->name('player.create')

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




