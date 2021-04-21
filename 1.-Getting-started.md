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
This should output a executable. You can run the executable but it doesn't do anything interesting right now.