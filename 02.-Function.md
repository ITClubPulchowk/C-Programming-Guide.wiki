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
