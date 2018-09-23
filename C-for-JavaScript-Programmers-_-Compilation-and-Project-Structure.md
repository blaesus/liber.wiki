# Compilation

C source files are translated into machine code **separately** in parallel. In other words, when one `.c` file is being compiled, it can use functions and variables defined in other `.c` files, without knowing their definitions. This also means that call signature of functions and types of variables must be supplied separately if they are to be shared by other source files.

At a later stage, a "linker" binds the machine code and piece together function calls and variable references.

Therefore, to compile a multi-source-file C project, we need to supply a list of all source files.

In JavaScript, we directly import functions and variables themselves. Compiler/Bundlers like tsc, Webpack and Browserify automatically extract definitions so separate declarations are never necessary (nor possible syntactically in JavaScript). In this case, we only supply the "entry file", while the compilers build a dependency graph, so it is not necessary to manually manage file list.