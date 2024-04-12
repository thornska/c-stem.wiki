## Structure of a `C` program

  A `C` program is made of several elements, but the most common of these elements are blocks of code called "functions". These blocks, or "functions", allow programmers to group some related lines of code together under a name, and to trigger the execution of these lines of code from the name of the function.

> [!TIP]
> - The name "function" comes from the mathematical concept of the same name, and not from the word "functionality".
> - You don't need to be familiar with that concept to understand functions in programming. It's just a name.

Like a program, functions can have inputs, an output, and may perform side effects. It's not far from reality to understand a function as being a small program in itself:

```mermaid
block-beta
  %%{
    init: {
      'theme':'base',
      'themeVariables': {
        'darkMode': true,
        'fontSize': '16px',
        'fontFamily': 'verdana',
        'background': '#24292e',
        'primaryColor': '#0d1117',
        'primaryTextColor': '#ebf6ff',
        'primaryBorderColor': '#b3e4fc',
        'lineColor': '#F8B229',
        'secondaryColor': '#00FF00',
        'tertiaryColor': '#24292e'
      }
    }
  }%%

  columns 9

  input{{"input value(s)"}}:1
  inputArrow<["&nbsp;&nbsp;&nbsp;&nbsp;"]>(right):1
  function["<br/>function<br/><br/>"]:5
  outputArrow<["&nbsp;&nbsp;&nbsp;&nbsp;"]>(right):1
  output{{"output value"}}:1

  space:2
  screenArrow<["&nbsp;&nbsp;&nbsp;&nbsp;"]>(down):1
  keyboardArrow<["&nbsp;&nbsp;&nbsp;&nbsp;"]>(up):1
  fileArrow<["&nbsp;&nbsp;&nbsp;&nbsp;"]>(y):1
  networkArrow<["&nbsp;&nbsp;&nbsp;&nbsp;"]>(y):1
  memoryArrow<["&nbsp;&nbsp;&nbsp;&nbsp;"]>(y):1
  space:2

  space:2
  block:side_effects:5
    %% columns auto (default)
    screen
    keyboard
    file
    network
    memory
  end
  space:2
```

## The entry point

  Every program has to start its execution from somewhere, and that somewhere is called the "entry point" of the program. In `C`, the entry point is a specific function called `main`. The name `main` is mandatory and serves as a landmark for your operating system to find the entry point of your program when you run it.

> [!IMPORTANT]
> - The place in your code where the execution starts is called the "entry point".
> - In `C`, the entry point is the function called `main`.
> - There must be a function called `main` in your program.

## Your first `C` program

  Enough with the introduction. Now you want to read some `C` code, and we will have plenty of time to come back to learn about functions later. For now, let's keep things simple and focus on programs consisting only of a `main` function. Here is our first one:
```C
int  main() {
  return 0;
}
```

### Line 1:
```C
int main() {
```
  - `int` stands for "integer" and is called a "type". It means that the output value of the `main` function is an integer. Integers are the ordinary "whole" numbers you are familiar with, like 0, 1, 2, 3, etc.

  - `main` is the name of the function and must be exactly "main".

  - `()` is actually an empty pair of braces `(` and `)`. When a function has inputs, these inputs are listed between these braces. This specific example of a `main` function does not have any input.

  - `{` (prenounced "left curly brace") marks the start of a block of code that is closed by the corresponding right curly brace `}`. The instructions between `{` and `}` are calle the "body" of a function.

### Line 2:
```C
  return 0;
```
    - `return` is another keyword, this time an "instruction", used to finish the execution of a function. It is effectively "returning" the result of the calculation to whatever code that triggered the execution of the `main` function. Since the `main` function is where the program starts, returning from this function actually makes the program end.
    - `0` is just the regular integer number 0. Placed next to `return`, it means that the function will actually return the number 0 as a result. Since using `return` in the `main` function ends the program, the value `0` becomes the actual output of the program.
    - `;` is a semicolon. Semicolons are use to indicate the end of a line of `C` code. As a beginner, it can be confusing as to when to add a ";" at the end of a line or not. Let's not think to much about it for now.
- Line 3:  `}`
    - `}` is the matching curly brace from line 1, effectively closing the definition of the `main` function.
