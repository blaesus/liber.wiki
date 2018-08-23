## Static typing

C has static typing, which means variables (names) have "type"s defined in the source code. Type of a variable determines what kind of value the variable can hold, and cannot change while the program is running.

This is in contrast to `dynamic typing`, where types of variable can change. Generally you don't need to specify types of variables either. For example, in JavaScript:
```js
let variable = 1; // variable is a number, but I didn't say "number"
variable = 'string'; // variable is changed to a string, which is perfectly fine
variable = []; // it is now a reference to an array, which is also fine
```

## The integers

In the original C, two integer types are available: `char` and `int`.

`char`, or character, refers to the minimal unit of addressable memory (as in a character in a alphabet). C was designed before 8-bit bytes became the standard, and `char` is not guaranteed to be 8 bits. `char` can be signed or unsigned (they may be able to hold negative values, or not.

`int` can contain at least 16 bits. On 64-bit systems, `int`s are often 32-bit. `int` is signed.

Later, specifiers like `long`, `short`, `signed`, and `unsigned` are added. Therefore, you can have:

```c
char a; // 8 bits, signed or unsigned
signed char b; // guaranteed to be signed, at least [−127, +127]
signed int c; // at least [−32,767, +32,767]
long int d; // at least [−2,147,483,647, +2,147,483,647]
long e; // same as long int
unsigned long long e; // at least [0, +18,446,744,073,709,551,615]
```

In modern C, these integer types are generally to be avoided, due to their platform-dependent capabilities.

Instead, you can use type names like `uint64_t`(unsigned integer of 64 bits) and `int8_t` (signed integer of 8bits, which is what we usually mean by "byte"). These types are not keywords and must be imported from `stdint.h`:

```c
#include <stdint.h>
uint64_t a;
int16_t b;
```

There is no native support for integers of arbitrary precision (JavaScript `BigInt` or Python3 integers).

### `int` as the default type

As a relic (or heritage) from the K&R age, variables with declared with a type is assumed to be `int`. Some modern compilers, due to compatibility concerns, still allows this.

### Boolean type

C doesn't have a native Boolean type. You can include `stdbool.h` for a few `macro`s (aliases): type `bool` for `uint8_t`, `true` for `1` and `false` for `0`.

## The float types

You have `float` and `double` for floating-point numbers, generally encoded in IEEE-754 format (depending on compiler). `single` is 32-bit and `double` is 64-bit. If encoded in IEEE-754, they'll have all the gotchas of the IEEE-754 floats, such `0.1 + 0.2 != 0.3`.

There is also a `long double`, which is usually 80-bit float, but could also be 128-bit.

## Types of literals

`1` is actually `int`. Therefore, `true` is an `int`, not `bool`

`1L` is `long`, `1UL` is `unsigned long`.

`0.1` is `double` (the default). `0.1f` is `float`, `0.1L` is `long double`

### Single quoted literals

They are actually integers. `'0'` is `48`, for example (assuming ASCII).

It's syntactically possible to put multiple characters in a pair of single quotes:
`'hello'`. The meaning of so called "multi-character literal" is implementation-defined.

Not to be confused with double quoted literals, which are strings and well-defined: `"hello"`.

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



## Struct

Struct is a bit like Object in JavaScript, except that you can't directly put functions as members.

Struct is a "value"-type. When functions receive a struct, it receives a copy of it. Also, structs can be created dynamically in a function and returned for callers.

## Static "weak" typing

C is often referred to as having "weak typing". That means, in C, variables of one type will sometimes converted implicitly, without your asking the computer to do so. That's also what JavaScript does.

However, in C, almost everything is an integer, so unintended implicit conversation doesn't always produce total nonsensical results like JavaScript does when you calculate [] + {}.