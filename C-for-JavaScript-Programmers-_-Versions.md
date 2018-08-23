## Versions

C was created in 1970s and has gone through some changes. JavaScript is younger but also received a lot of changes. In order to give you some impression of the versions of C, I map them roughly to the JavaScript versions.

### K&R C - "JavaScript 1.x"

Actually, in its nascent form, C looks quite like a "script" language.
Variables and functions need not be annotated with types. Untyped variables are assumed to be `int`s.

### C89 - ES1
First standardization
C89 is made by ANSI, therefore it is referred to as ANSI C.

### C90 - ES2

A minor update with style changes.

The main difference is that C90 is made by ISO.

### C95&C99 - ES3&ES5

Finally something shiny looking.

C95 is an amendment to C90, so C95 is also referred to as AMD1.

C95: wide chars
C99: long integers, native complex support, variable-length arrays, //comments.

ES3: Regex and exception
ES5: strict mode, setters and getters, JSON

### C11 - ES6

Modern.

C11: Generics, multi-threading, better unicode support
ES6 block-scope, arrow functions, class, generators, and many others...

ES6 is a greater leap than C11. 

## C18 - ES2016+ES2017...

C18 is the upcoming standard, which is a bug-fix for C11. It is sometimes referred to as C17.

ES has since adopted an annual release schedule and no longer comparable.

## Trends

C has mostly stablised, while JavaScript is growing very fast.

## Undefined behaviours

C standard contains many undefined behaviours (UBs), like the implementation-defined behaviours in JavaScript.

When undefined behaviour is triggered, the compiler is allowed to do whatever it sees fit. Sometimes the end result works for you so you don't even notice that you triggered it. Until it doesn't, then you're fucked.