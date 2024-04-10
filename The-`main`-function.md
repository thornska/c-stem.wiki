A `C` program is mostly made of blocks of code called "functions". Very similarly to how we defined a program before, these blocks, or "functions", are a way to group together lines of codes used towards a specific goal. Like a program, functions can have inputs, an output, and may perform side effects. It's not far from reality to understand a function as a small program in itself.

We will come back to functions later in great details. For now, let's forget about them except for a very special one: the `main` function. This particular function is the only element that is mandatory when writing a `C` program: it is called the "entry point" of the program.

> The `main` function is the first code executed when the program starts.

Let's write and compile the shortest reasonable `C` program to discover the basix elements of its syntax:
```shell
$> ls
main.c
$> cat main.c
int  main() {
  return 0;
}
$> cc -o main main.c
$> ls
main
main.c
$> ./main
$> echo $?
0
$>
```

Let's break the program down and discover what everything means line by line:
- Line 1: `int main() {`
  - `int` stands for "integer". Like several other similar keywords that we will discover later, `int` belongs to a category of keywords called "types". Here, `int` defines the "type" of the value the `main` function will output as a result after its execution. Integers are the ordinary "whole" numbers you are familiar with, like 0, 1, 2, 3, etc.
  - `main` is the name of the function.
  - `()` is actually an empty pair of braces `(` and `)`. When a function has inputs, these inputs are listed between the braces. This specific example of a `main` function does not have any input.
  - `{` (prenounced "left curly brace") marks the start of a block of code that is closed by the corresponding right curly brace `}`.
- Line 2: `return 0;`
    - `return` is another keyword, this time an "instruction", used to finish the execution of a function. It is effectively "returning" the result of the calculation to whatever code that triggered the execution of the `main` function. Since the `main` function is where the program starts, returning from this function actually makes the program end.
    - `0` is just the regular integer number 0. Placed next to `return`, it means that the function will actually return the number 0 as a result. Since using `return` in the `main` function ends the program, the value `0` becomes the actual output of the program.
    - `;` is a semicolon. Semicolons are use to indicate the end of a line of `C` code. As a beginner, it can be confusing as to when to add a ";" at the end of a line or not. Let's not think to much about it for now.
- Line 3:  `}`
    - `}` is the matching curly brace from line 1, effectively closing the definition of the `main` function.
