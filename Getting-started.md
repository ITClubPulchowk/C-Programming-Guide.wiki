## Compiling
Download your favorite compiler. This [page](https://github.com/IT-Club-Pulchowk/C-Programming-Guide) has a list of compilers.

***

By convention C files use `.c` extension. Make a file named `main.c` and save it. Run the following command from your terminal
* Using the clang compiler (If you are using gcc compiler, replace `clang` with `gcc`)
```sh
clang main.c -o main
```
* Using the msvc compiler (If need to run the downloaded developer console for the execution of following command)
```bat
cl main.c
```
*Note: The -o main is the flag that tells the compiler to output the executable named `main` (the default name is `a`). By default msvc compiler uses the name of the input file i.e. main. If you are using clang/gcc in windows type `-o main.exe`*

***

This should output the following:
* Clang
```sh
LINK : fatal error LNK1561: entry point must be defined
clang: error: linker command failed with exit code 1561 (use -v to see invocation)
```
* Msvc
```bat
Microsoft (R) C/C++ Optimizing Compiler Version 19.27.29111 for x64
Copyright (C) Microsoft Corporation.  All rights reserved.

main.c
Microsoft (R) Incremental Linker Version 14.27.29111.0
Copyright (C) Microsoft Corporation.  All rights reserved.

/out:main.exe
main.obj
LINK : fatal error LNK1561: entry point must be defined
```

***

Let's focus on the error `entry point must be defined`.
The `entry point` is the start of the program. The C Language uses a [Main Function](https://en.cppreference.com/w/c/language/main_function) as the entry point. Type the following in your `main.c` file and compile the file.
```c
int main(void) {
    return 0;
}
```

***

## Function
This should output a executable. You can run the executable but it doesn't do anything interesting right now.
To understand what functions are, let us visit the pure [mathematical functions](https://en.wikipedia.org/wiki/Function_(mathematics)). The example of some mathematical functions are as follows:
* f(x)=sin(x<sup>2</sup>+1)
* f(a, b, t)=(1-t)\*a+t\*b
* f(x, y)=x<sup>2</sup>+y<sup>2</sup>

Mathematical functions take some input (x, y, etc), do some operation on them and return some result. C functions are the same. Let us visit the [Main Function](https://en.cppreference.com/w/c/language/main_function) again.
```c
int main(void);
```
Here:
- `int` is the [return](https://en.cppreference.com/w/c/language/return) [type](https://en.cppreference.com/w/c/language/type) i.e. what kind of value the function will be returning
- `main` is the name of the function i.e. function [identifier](https://en.cppreference.com/w/c/language/identifier)
- `void` means that the function doesn't take any input

***

## Different parts of a C function
* **Return type** : The [type](https://en.cppreference.com/w/c/language/type) the function will be returning (void if the function doesn't return)
* **Function Name** : Name that identifies the function i.e. function [identifier](https://en.cppreference.com/w/c/language/identifier)
* **Parameters** : The input to the function (void if the function doesn't take any input)
* **Function Body** : The body of the function, they are enclosed in between curly braces

## Example of C functions
```c
int foo(void) {
   return 6;
}

int seven(void) {
   return 7;
}

void i_dont_return(void) {
}

int add(int a, int b) {
    return a+b;
}

int main(void) {
   return 0;
}
```

*Note: Pure functions are the functions that doesn't modify it's input and return a value, if the function doesn't return anything or modify their inputs, they are usually called procedure or impure functions*

## Function Declaration
[Function declaration](https://en.cppreference.com/w/c/language/function_declaration) are the function without their bodies. [Function declaration](https://en.cppreference.com/w/c/language/function_declaration) are used to tell the compiler that the functions exist (more on this later).
Functions with functions body are called [Function Definitions](https://en.cppreference.com/w/c/language/function_definition)
Example of function declarations:
```c
int foo(void);
int seven(void);
void i_dont_return(void);
int add(int a, int b);
int main(void);
```

## Calling a function
A function can be called, or executed by the identifier (i.e the name of the function). The required parameters should be passed to the function, for example:

```c
// the `main` function automatically gets called by the compiler
int main(void) {
   int a = foo(); // calling `foo` and storing the result in `a`
   int b = seven(); // calling `seven` and storing the result in `b`
   i_dont_return(); // calling i_dont_return, since the funtion doesn't return, no results need to be stored
   int sum = add(5, 6); // calling `add` with `5` and `6` as parameters and the result is stored in `sum`
   return 0;
}
```

***

## Moving on...
Use reference book, links or videos [here](https://github.com/IT-Club-Pulchowk/C-Programming-Guide) for in-depth knowledge on C Programming

The different topics for covering C Programming are as follows. You are expected to read this after you are able to write basic code in C.
* [Basic Concepts](https://en.wikibooks.org/wiki/C_Programming/Structure_and_style)
* [Keyword](https://en.cppreference.com/w/c/keyword)
* [Preprocessor](https://en.wikibooks.org/wiki/C_Programming/Preprocessor_directives_and_macros)
* [Expression](https://en.cppreference.com/w/c/language/expressions)
* [Declaration](https://en.cppreference.com/w/c/language/declarations)
* [Initialization](https://en.cppreference.com/w/c/language/initialization)
* [Statements](https://en.cppreference.com/w/c/language/statements)
* [Variables](https://en.wikibooks.org/wiki/C_Programming/Variables)
* [Flow Control](https://en.wikibooks.org/wiki/C_Programming/Program_flow_control)
* [Functions](https://en.wikibooks.org/wiki/C_Programming/Procedures_and_functions)
* [Advance Data Types](https://en.wikibooks.org/wiki/C_Programming/Advanced_data_types)
* [Unions](https://www.youtube.com/watch?v=6uqU9Y578n4)
* [Type Punning](https://www.youtube.com/watch?v=8egZ_5GA9Bc)
* [Discriminated Union](https://www.embedded.com/discriminated-unions/)
* [Arrays and Strings](https://en.wikibooks.org/wiki/C_Programming/Arrays_and_strings)
* [Pointer and Arrays](https://en.wikibooks.org/wiki/C_Programming/Pointers_and_arrays)
* [Dynamic Memory Allocation](https://en.wikibooks.org/wiki/C_Programming/Memory_management)
* [Visibility and Lifetime](https://blog.feabhas.com/2010/09/scope-and-lifetime-of-variables-in-c/)
* [Translation Phases](https://en.cppreference.com/w/c/language/translation_phases)
* [Multifile compilation & Translation Units](https://www.microforum.cc/blogs/entry/37-about-translation-units-and-how-c-code-is-compiled/)
* [C Runtime Library](https://docs.microsoft.com/en-us/cpp/c-runtime-library/crt-library-features?view=msvc-160)
* [Static Linking](https://medium.com/@StueyGK/what-is-c-static-library-fb895b911db1#:~:text=In%20the%20C%20programming%20language%2C%20a%20static%20library%20is%20a,executable%20file%20need%20be%20loaded.)
* [Dynamic Libraries Windows](https://en.wikibooks.org/wiki/Windows_Programming/Dynamic_Link_Libraries)
* [Shared Libraries Linux](https://tldp.org/HOWTO/Program-Library-HOWTO/shared-libraries.html)
* [Dynamic Libraries Linux](https://www.ibm.com/docs/en/zos/2.4.0?topic=lf-dllload-load-dynamic-link-library-connect-it-application)
* [Structure Alignment and Packing](https://grandidierite.github.io/structure-alignment-and-packing-in-C-programming/)
* [Particularities of C](https://en.wikibooks.org/wiki/C_Programming/Particularities_of_C)
* [Memory](https://lwn.net/Articles/250967/)
