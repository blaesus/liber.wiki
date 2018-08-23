# Scope

C has two scopes: global and local.

Functions are only global. You cannot create functions within functions.

Blocks create scope. Any variable declared in a block is only visible in that block.

## Memory control

C has no garbage collection. There are two mechanisms to allocate memory for variables: automatic variables and manual ones.

By default, local variables (declared in functions) are automatic. You do not need to explicit allocate memories for them, and they are automatically removed after the scope has exited.

Automatic variables should not be used after the scope has exited.

If your function needs to return an "object" to its caller, it is idiomatic for the caller to pass a pointer to a buffer, and the callee function to directly write the result to the buffer, and returns a number representing the length of the result.

## The call stack

Although not specified in the C standard, automatic variables are generally implemented as values on the call stack. Each stack frame has a maximum size (which differs from system to system; on my 64-bit macOS it's 8MB), which means there is a maximum size for all automatically allocated variables in a function. If your functions declares automatic variables that occupies too much space, your program will crash upon entering the function (but not before).

The famous Stack Overflow error occurs when you have too many stack frames in the call stack, for example, when recusing too many levels deep.

## Manual memory control

### malloc() and calloc()

Beware of `Node *ptrNode = malloc(sizeof(ptr));`
You just give the size of a pointer (on 64bit machines, this is 64bit or 8 bytes). So *ptr would work as a node when the data is within 8 bytes, then perhaps breaks when you try to access data out of 8 bytes.

The correct form is `Node *ptrNode = malloc(sizeof(*ptrNode))`.
If you are not sure, you can always
`Node *ptrNode = malloc(sizeof(Node))`.

### free()

### memcpy()

### memset()

## Storage classes

### static

Static variables keep their value even after the scope has exited.

### extern

### automatic

Signified by the keyword auto. You probably never need to use this, as the default class of local variables are automatic.