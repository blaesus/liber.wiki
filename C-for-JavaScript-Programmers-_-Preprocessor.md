# Preprocessor

C has a preprocessor that I sometimes hope JavaScript has.

It started as a separate program but nowadays the compiler does the preprocessing. The preprocessor uses another syntax.

```
#define SOMETHING
#define KILL_NOW 1
#define MINUTE(x) (x * 60)
```

Notice that one-liner `#define` should not be terminated with semicolon, as they are not really statements. Adding the semicolon would often break the code, as the preprocessor will insert the semicolon.

Wrap the result in brackets for expressions, and `do {} while (0)` for statements.

## Include guard
