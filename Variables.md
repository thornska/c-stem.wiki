Let's write a simple program that calculates the area of a two rooms appartment. We are told that the first room is 3m wide and 4m long, and the second room is 9m wide and 7m long. We can easily calculate that the area of the first room is 3m x 4m = 12m2, and the second one's is 9m x 7m = 63m2. Therefore, the appartment has an area of 12m2 + 63m2 = 75m2.
You already know enough `C` to write a simple program that does this calculation for you:
```c
int  main() {
  return 3*4 + 9*7;
}
```
This program calculates the correct value, and you understand what the calculation does. But it's likely that if you read this program again later after having writen a lot more code, you might not remember exactly why you wrote this calculation this way or what each value means.

Now, let's consider an improved version of this program, introducing something new:
```c
int  main() {
  int area_room_1 = 3*4;
  int area_room_2 = 9*7;
  int area_appartment = area_room_1 + area_room_2;
  return area_appartment;
}
```
The first thing you might notice is that it's longer. But even though you might not understand every details, you probably understand intutively what the program seems to be doing: binding some names to some calculations and using these names in further calculations. That's pretty close to the truth, but it's actually a little bit more complicated than that.

The words `area_room_1`, `area_room_2` and `area_appartment` are the names of the 3 "variables" created and used in this program. A variable could be understood as a box bearing a useful name of your choice, and in which you can store a value. In our previous example, the variable `area_room_1` stores the value `12` resulting of the calculation `3*4`.

The act of creating a new variable is called "declaring" a variable, and it must be declared of a certain "type". This is the same word "type" that we used earlier when describing the output type `int` of the `main` function. For example, writing `int area_room_1` declares a new variable called `area_room_1` of type `int`. This means that only values of type `int` can be stored in that variable.  

It's still too early to dive into a detailled `C` data types explanation for now, but discovering the existence of variables allows us to introduce some interesting information about types:

- **Meaning**: a type defines the meaning of a value of that type. So far, we have encountered the type `int` only, and we know that it stands for an interger. Therefore, whe know that any value of type `int` in a program must be understood as a whole number in the mathematical sense of the term, and not, say, a phone number or a bank acccount number although they might look like whole numbers.

- **Size**: In `C`, types also define the size that a value of this type will hold in memory. That size is calculated in "bytes", and we don't have to understand what a "byte" is for now. It's enough to understand "one byte" as "one unit of memory". `C`'s basic types, like the `int` type, have an arbitrary size that is defined by the language itself. There are not that many basic types, and remembering their size is easy for the most common ones. In the case of `int`, its size is `4` bytes. This means that any value of type `int` will use 4 "units of memory", regardless if that value is 0 or a very large number. However, the fixed size of a type introduces a limitation: the number of values representable within that size is not infinite. We'll get back to this last comment later when we'll discover how values are actually encoded in the memory.
Let's write a simple program that calculates the area of a two rooms appartment. We are told that the first room is 3m wide and 4m long, and the second room is 9m wide and 7m long. We can easily calculate that the area of the first room is 3m x 4m = 12m2, and the second one's is 9m x 7m = 63m2. Therefore, the appartment has an area of 12m2 + 63m2 = 75m2.
You already know enough `C` to write a simple program that does this calculation for you:
```c
int  main() {
  return 3*4 + 9*7;
}
```
This program calculates the correct value, and you understand what the calculation does. But it's likely that if you read this program again later after having writen a lot more code, you might not remember exactly why you wrote this calculation this way or what each value means.

Now, let's consider an improved version of this program, introducing something new:
```c
int  main() {
  int area_room_1 = 3*4;
  int area_room_2 = 9*7;
  int area_appartment = area_room_1 + area_room_2;
  return area_appartment;
}
```
The first thing you might notice is that it's longer. But even though you might not understand every details, you probably understand intutively what the program seems to be doing: binding some names to some calculations and using these names in further calculations. That's pretty close to the truth, but it's actually a little bit more complicated than that.

The words `area_room_1`, `area_room_2` and `area_appartment` are the names of the 3 "variables" created and used in this program. A variable could be understood as a box bearing a useful name of your choice, and in which you can store a value. In our previous example, the variable `area_room_1` stores the value `12` resulting of the calculation `3*4`.

The act of creating a new variable is called "declaring" a variable, and it must be declared of a certain "type". This is the same word "type" that we used earlier when describing the output type `int` of the `main` function. For example, writing `int area_room_1` declares a new variable called `area_room_1` of type `int`. This means that only values of type `int` can be stored in that variable.  

It's still too early to dive into a detailled `C` data types explanation for now, but discovering the existence of variables allows us to introduce some interesting information about types:

- **Meaning**: a type defines the meaning of a value of that type. So far, we have encountered the type `int` only, and we know that it stands for an interger. Therefore, whe know that any value of type `int` in a program must be understood as a whole number in the mathematical sense of the term, and not, say, a phone number or a bank acccount number although they might look like whole numbers.

- **Size**: In `C`, types also define the size that a value of this type will hold in memory. That size is calculated in "bytes", and we don't have to understand what a "byte" is for now. It's enough to understand "one byte" as "one unit of memory". `C`'s basic types, like the `int` type, have an arbitrary size that is defined by the language itself. There are not that many basic types, and remembering their size is easy for the most common ones. In the case of `int`, its size is `4` bytes. This means that any value of type `int` will use 4 "units of memory", regardless if that value is 0 or a very large number. However, the fixed size of a type introduces a limitation: the number of values representable within that size is not infinite. We'll get back to this last comment later when we'll discover how values are actually encoded in the memory.
