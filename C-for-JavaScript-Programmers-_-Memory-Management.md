C provides no garbage collection. There are two mechanisms to allocate memory for variables: automatic variables and manual ones.

By default, local variables (declared in functions) are automatic. You do not need to explicit allocate memories for them, and they are automatically removed after the scope has exited.

Automatic variables should not be used after the scope has exited. This means that "function returning a new array", a common practice in JavaScript, is not straightforward

If your function needs to return an "object" to its caller, several idioms exist:

1. the caller creates a buffer (say an array of bytes), get the pointer to the buffer, pass the pointer to called, and the callee function to directly write the result to the buffer, and returns a number representing the length of the result.

2. the callee would dynamically create an object (see below), whose pointer is returned to the caller, and the caller needs to release the memory assigned to the object.

3. the callee could also create a `struct`, which is copied in passing like primitive integers and floats.

## The call stack

Although not specified in the C standard, automatic variables are generally implemented as values on the call stack. Each stack frame has a maximum size (which differs from system to system; on my 64-bit macOS it's 8MB), which means there is a maximum size for all automatically allocated variables in a function. If automatic variables in a function claim too much space, the program will crash upon entering the function.

The famous "Stack Overflow" error occurs when you have too many stack frames in the call stack, for example, when recusing too many levels deep.

## Manual memory control

### malloc() and calloc()

The standard method of claiming memory space is `malloc()` and `calloc()`. The difference is that `calloc` initialize the memory to 0.

Beware of `Node *ptr = malloc(sizeof(ptr));`
You just give the size of a pointer (on 64bit machines, the size is 64-bit or 8-byte). So *ptr would work as a node when the data is within 8 bytes, then possibly breaks when you try to access data out of 8 bytes.

The correct form is `Node *ptrNode = malloc(sizeof(*ptrNode))`.
If you are not sure, you can always
`Node *ptrNode = malloc(sizeof(Node))`.

### free()

### memcpy()

### memset()

Set n bytes starting from destionation to value. A common idiom is 

```c
memset(someStruct, 0, sizeof(someStruct));
```

Consider using `calloc` though.