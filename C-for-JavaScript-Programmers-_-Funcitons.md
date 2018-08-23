# Functions

C only allows pass-by-value, like JavaScript. That means functions get a copy of the parameters.

If functions are expected to modify the variable, the caller should pass the pointer to the function.

Pointers to value types can also be manipulated in this manner.

# errors

As a convention, many functions returns 0 to signal normal exit, and returns non-zero to signal a failure, the returned value being error code.