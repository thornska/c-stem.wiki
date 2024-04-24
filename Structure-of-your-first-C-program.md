## The recipe for programming

  Real world programs can be quite complex and span across many files. However, that complexity lies mostly in the scale of the program and in what it is actually achieving. Programming languages themselves are often not that complex, and once their basic syntax and rules are understood, programming becomes assembling simple elements into increasingly complex agregates until the target problem is solved.

  In `C`, the most common of these simple elements is called a "statement". A statement is the name given to an action to be carried out by the computer in a program. Statements are arranged in a sequence that the computer will execute in the order of that sequence. At this point, it can be helpful to compare a sequence of statements to a cooking recipe:

| Programming                           | Cooking                       |
----------------------------------------|-------------------------------|
| Store 10 in memory                    | Break 3 eggs in a bowl        |
| Add 1                                 | Add a pinch a salt            |
| While memory is greater than 0, sub 1 | Stir until the eggs are foamy |


are blocks of code called "functions". Functions are used to group some related lines of code together under a name, very much like the recipe of a cake . It then becomes possible to trigger the execution of these lines of codes from the name of the function, a bit like a shortcut.

> [!TIP]
> - The name "function" comes from the mathematical concept of the same name.
> - You don't need to be familiar with that mathematical concept to understand functions in programming.
> - As a beginner, it's fine to think of functions as "functionalities" if that helps you remember or understand the name.

Functions can have inputs, an output, and may perform side effects. It's not far from reality to understand a function as being a small program in itself:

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

  Every program starts its execution from somewhere, and that somewhere is called the "entry point" of the program. In `C`, the entry point is a specific function called `main`. The name `main` is mandatory and serves as a landmark for your operating system to find the entry point of your program when you run it.

  Once the execution of the `main` function is completed, the program will end successfully. There are other ways to stop a program, but they usually result from an error during the execution.

> [!IMPORTANT]
> - The place in your code where the execution starts is called the "entry point".
> - In `C`, the entry point is the function called `main`.
> - There must be a function called `main` in your program.
> - Once the code of the `main` function is executed, the program ends successfully.

## Command-line arguments and exit status

The `main` function serves another important role besides being the entry point: it is also the interface between the shell that triggered the execution of the program and the program itself. It will receive the inputs of the program (if any) from the shell, and send back the result output once completed.

> [!IMPORTANT]
> - The proper name of the inputs from the shell to a program are called "__command-line arguments__". Even when a program is run from a graphical interface and not from a shell, the name still applies.
> - The proper name of the output from the program back to the shell is called "__exit status__".

Here is an example of running a program with 3 command-line arguments from a shell, and displaying the exit status:
```shell
$> ./program arg1 arg2 arg3
$> echo $?
0
$>
```

## Your first `C` program

  Enough with the introduction. Now you want to read some `C` code, and we will have plenty of time to learn about functions later. For now, let's keep things simple and focus on programs consisting only of a `main` function. Here is our first one:
```C
int  main() {
  return 0;
}
```
These 3 lines of `C` are actually what's called a "function definition", and more specificaly the definition of the `main` function of a program.

>[!IMPORTANT]
> - The code `int main()` is called the "signature" of the function.
> - The characters `{` and `}` are called left and right "curly braces" and are used to enclose a space called the "body" of the function.
> - Together, the signature and the body form the "definition" of the function.

### The signature of the `main` function

The signature of the `main` function features 3 elements written in a specific order:
- `int` stands for "integer". It is a keyword of `C` and it means that the output value of the `main` function is an integer. Integers are the ordinary "whole" numbers you are familiar with, like 0, 1, 2, 3, etc.
- `main` is the name of the function.
- `()` is actually an empty pair of braces `(` and `)`. When a function has inputs, these inputs are listed between these braces. This specific example of a `main` function does not have any input.

> [!TIP]
> A keyword is a reserved word that has a special meaning to the language. Keywords cannot be used for anything else than their intended use.

### The body of the `main` function
The body of the `main` function is the block of code enclosed between the curly braces `{` and `}`.
In this example, the body is made of a single line: the "statement" `return 0;`
- `return` is another keyword of the language used to finish the execution of a function. For now, you can understand it as "returning" the result of the calculation to whatever code triggered the execution of the `main` function. Since the `main` function is where the program starts, returning from this function actually makes the program end.
- `0` is just the regular integer number 0. Placed next to `return`, it means that the function will actually return the value `0` as its output, which naturaly becomes the output value of the program.
- `;` is a semicolon and is used to signal the end of the statement.
