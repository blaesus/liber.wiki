## Importing and exporting

You can "import" with `#include` instruction:
```c
#include <stdlib.h>        // Brackets generally used for system libraries
#include "myawesomeutil.h" // Quotes generally used for code written by coders
```

You don't need to specified what to export. When `include`ed, every line in the target file is loaded to replace the `#include` instruction.

See preprocessor and library sections for more information.

## Flow control

C has flow control structures that you're probably already familiar with:
For selection: `if` and `switch`
For looping: `for` `while...do` and `do...while`

## Variable declaration

In C, variables always have to be declared before use: with its _name_ and _type_ specified.

```c
int i; // integer-typed variable, named i
i = 0; // This is a use

int i = 0; // Declaration and initiation combined

x = 0; // compile-time error
```

C has an idea that declaration should look like use.

Therefore,

int *p;
*p = 1;

int array[] = {0};
array[1] = 0;

## The spiral rule

http://c-faq.com/decl/spiral.anderson.html

In older times, declarations must be at the top of the block. Some developers and tutorial authors inherited this habit. It is usually more readable if you declare variables around their first use.