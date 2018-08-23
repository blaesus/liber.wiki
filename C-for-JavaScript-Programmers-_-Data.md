# Data

C data types: integer types, float types, array, pointer.
boolean is just integer.
String is stored in arrays.
You have to initialize local variables.

## Array

C Arrays are of fixed size (the number of elements are fixed in source code) and homogenous (the memory size of each element is identical and fixed).

Though, C99 introduced Variable-Length Arrays which allows arrays whose length is determined at runtime.

#### Array decay
C arrays are not first class citizens. The name of an array is in general treated like a pointer to its first element except in exactly four situations:

```c
sizeof(array)
&array
array = “str”
alignof
```

That also means, when arrays are passed as parameters to a function, the function receives only a pointer to the first element. It is idiomatic to pass an array parameter's length to a function, as the function can't otherwise determine the length of the array, which has been reduced to a pointer.

Therefore, a common type, an array of strings, are often declared as
```c
char **array_of_strings;
```

Rather than
```c
char array_of_strings[][];
```

## String

Strings are stored in arrays.
String literals.
You cannot switch on `string`s.

Sometimes you can receive a usable string from functions like `inet_ntoa` . The string is stored in a static variable. You need to utilize the result immediately.

### strcmp()

### strcpy()

### Single quoted literals

They are actually numbers.


## Struct

Struct is a bit like Object in JavaScript, except that you can't directly put functions as members.

Struct is a "value"-type. When functions receive a struct, it receives a copy of it. Also, structs can be created dynamically in a function and returned for callers.

## "Weak typing"

C is often referred to as having "weak typing". That means, in C, variables of one type will sometimes converted implicitly, without your asking the computer to do so. That's also what JavaScript does.

However, in C, almost everything is an integer, so unintended implicit conversation doesn't always produce total nonsensical results like JavaScript does when you calculate [] + {}.