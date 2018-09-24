Compared to JavaScript, C has complex rules regarding declarations and definitions of variables and , due to manual source management, parallel file-based compilation model, but also history-burdened terminology. It is possible to be operational without exact knowledge of these rules, as intuition for JavaScript usually suffices.

# Common patterns

```c
// util.h

// util.c

// main.h
extern int global; // Declaring a global variable


// main.c
int global; // Definition of the global variable


```


Each declaration of variable and function creates a name, and a name has three attributes:

1. Type (size of the memory region),
3. Scope (where the name can be used in a file),
3. Linkage (whether identical names in different scope refer to the same thing);

In addition, the value that the name refers to may have one more attribute:

4. duration (how long the memory region is occupied).


# Type

`int`, `char`, or `int (int)`. If unspecified, the type of variables falls back to `int`, while types of return value and parameters of a function are also `int`.

# Storage class

There are two storage classes: `automatic` and `static`.

## `automatic`

`automatic` variables are "automatically" assigned memory upon declaration, and the memory space is automatically release upon exit of the surrounding block. Variables declared in a function is `automatic` by default. They are assigned memory upon declaration, and released upon function exit. Variables declared in a block (brackets) are confined in the block (like `let` and `const` variables since ES6).

Automatic variables may contain garbage and must be manually initialized:

```
int i;
printf("%i", i); // Can be anything
```

Variables declared in functions can be modified by a `static` modifier to become `static`.

## The `auto` modifier

One can explicitly set a declaration to be `automatic` with the `auto` keyword, like this:
```c
void main() {
    auto double f;
    auto int x = 0;
}
```

However, this is not useful: declarations in blocks are by default automatic, and declarations out of blocks cannot be automatic. Hence, this keyword is almost never used in C.

For reference, C++ has repurposed the `auto` keyword to mean "the type automatically deduced from context". If in a discussion about `C/C++`, you see `auto`, it most likely takes the "deduced type" meaning. C did not pick up this change.

## `static`

`static` variables keep their memory throughout the program executing. "Global variables" are by default static and can only be static. They are initialized only once, and if no initial value is given, they are set to zero.

## Lifetime of functions

Functions are always "static" in the sense that they are always loaded in memory, until program exits. However, due to scope and linkage limitations, functions can be unavailable in some source files in the project.

# Scope

C declarations can have one of two scopes: **block scope** and **file scope**.

Variables and functions declared in a block (a pair of brackets) are block-scoped. Variables and functions declared outside of functions are file-scoped. (You can't have blocks outside of functions).

Note that C distinguish function declaration and function definition. What's a "function definition" in C is a "function declaration" in JavaScript. You may *declare* functions in functions in C, but you can't *define* functions in functions in C.

Like JavaScript, C is "lexically scoped" (also termed "statically scoped"), but this is less useful in C, as it disallows function definitions in functions, and no closures can be formed. When you refer to a variable not declared in a function, you are simply referring a "global variable".

# Linkage

C declarations can have one of three linkages: **no linkage**, **internal linkage**, **external linkage**.

## external linkage

Declarations of external linkage refers to the same entity in every file being compiled together.

Functions have external linkage by default. Therefore, declare a function multiple times in multiple files will refer to the same definition.

Variables declared out of functions have external linkage by default.

## The `extern` keyword

There is an `extern` keyword. Its effect, like `static`, varies.

For variables declared out of functions, `extern` prevents the declaration from becoming a definition.
For variables declared in a function, `extern` changes the linkage to external.
For functions, `extern` does nothing.

## internal linkage

Internal linkage means the names refer to the same entity only in the file.

A variable declared out of functions can use internal linkage if declaration is prefixed with `static`, which makes it inaccessible in other files. The linkage can also be changed to external with `extern`, which means the declared name refers to some other declaration.

## "no linkage"

Variables declared in a function have no linkage at all. Each function can have variables of the same name and these variables are unrelated.

## Relationship between scope and linkage

## "Translation Unit"

Note that declarations in a header file (`.h`), being imported into a source file with `#include <header.h>`, is considered in the same file with other code in the source file, because the preprocessor simply copy the whole header file into source file, forming a "translation unit".

# Names

Names can be of arbitrary length, but only the first 31 characters matter in reference.

External names have to be able to distinguished with only the first 6 characters.

# Definitions

All names declared must have exactly one definition.
A definition also serves as a declaration.