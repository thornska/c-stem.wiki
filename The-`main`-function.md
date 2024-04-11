A `C` program is mostly made of blocks of code called "functions". Very similarly to how we defined a program before, these blocks, or "functions", are a way to group together lines of codes used towards a specific goal. Like a program, functions can have inputs, an output, and may perform side effects. It's not far from reality to understand a function as a small program in itself.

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
  function:5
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
We will come back to functions later in great details. For now, let's forget about them except for a very special one: the `main` function. This particular block of code is the only element that is mandatory when writing a `C` program: it is called the "entry point" of the program.

> ℹ️ The entry point of a program is the code executed first when the program starts.


Let's discover our very first `C` program that consists only in a simple `main` function:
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
