# VARIABLES

## 1. Introduction to Variables
The "Hello World!" program simply writes to the screen. It does not read anything, calculate anything, or allow for user input.

Real programs tend to produce results based on some input that the user of the program gives, rather than just outputting the same thing every time.

To read something from the keyboard, we first need somewhere in the computer's memory to _store data_. That is where variables come in.

A **variable** is simply a name that represents a particular piece of your computer's memory that has been set aside for you to store, retrieve, and use data.

In this chapter, we will learn about some of the basic data types:
- `int`: integer numbers
- `double`: floating-point numbers
- `char`: individual characters
- `string`: a sequence of characters
- `bool`: true/false values

Every variable has a **type**, which represents the kind of information you can store inside of it. It tells your compiler how much memory to set aside for the variable, and it defines what you can do with the variable.

![](https://github.com/devcre/Cplusplus/blob/master/Day02/variable_types.png)

## 2. Step 1: Declare a Variable
"Every variable in C++ must be declared before it can be used!"

Suppose we are building a game and we want to keep track of a player's score that goes from 0 to 10. We need a variable.

Before we can use a variable, we must **declare**, or create, it. To declare a variable, we need to provide two things:
- A type for the variable.
- A name for the variable.

So to declare an integer variable called `score`, we need to write:

![](https://github.com/devcre/Cplusplus/blob/master/Day02/def_score.png)

- The `int` is the type of the variable.
- The `score` is the name of the variable.
- The `;` is how we end a statement.

In C++, variable names consist only of upper/lower case letters, digits, and/or underscores.

**Note**: C++ is known as a _strongly typed_ language. If you try to give an integer value a decimal number, you are going to get unexpected results, warnings, or errors.

## 3. Step 2: Initialize a Variable
After we declare a variable, we can give it a value.

Suppose that we have declared an `int` variable called `score`, to set it to 0, we can simply write:

![](https://github.com/devcre/Cplusplus/blob/master/Day02/initialize_score.png)

- The `score` is the name of the variable.
- The `=` indicates assignment.
- The `0` is the value you want to store inside the variable.

**Note**: In C++, a single equal sign `=` does not really mean "equal". It means "assign". In the code above, we are assigning the `score` variable a value of 0.

## 4. Combining Step 1 and Step 2
We can both declare and assign a value to a variable in a single initialization statement.

Suppose we have these two lines:

![](https://github.com/devcre/Cplusplus/blob/master/Day02/separated_declare_and_initialize.png)

We can actually combine these two lines into a single line of code:

![](https://github.com/devcre/Cplusplus/blob/master/Day02/combined_declare_and_initialize.png)

This means we are  declaring an integer called `score` and setting it equal to 0.

![](https://github.com/devcre/Cplusplus/blob/master/Day02/combined_declare_and_initialize_inPicture.png)

**Note**: We only need to declare a variable one time! And it is highly suggested to initialize a variable before using it later.

## 5. Arithmetic Operators
Computers are incredible at doing calculations. Now that we have declared variables, let's use them with _arithmetic operators_ to calculate things.

Here are some arithmetic operators:
- `+` addition
- `-` subtraction
- `*` multiplication
- `/` division
- `%` modulo(divides and gives and remainder)

For example:

![](https://github.com/devcre/Cplusplus/blob/master/Day02/math_operators.png)

**Note**: The order of operations can be specified using parentheses. For example, the use of parentheses in `score = 5 * (4 + 3)` sets `score` equal to `5 * 7` rather than `20 + 3`.

## 6. Chaining
Now that we have outputted a variable and have also outputted things using multiple `cout`s. Let's take a closer look at `cout` again.

If we have the code below:

![](https://github.com/devcre/Cplusplus/blob/master/Day02/chaining_before.png)

It will output:

![](https://github.com/devcre/Cplusplus/blob/master/Day02/chaining_after.png)

Notice how we use quotes around the characters in `"Hello, I am "` but not in `age`.
- We use quotes when we want a literal string.
- We don't use quotes when we refer to the value of something with a name (like a variable.)
So now, is it possible to write the `cout` statements within a single line?

Yes. You can use multiple `<<` operators to _chain_ the things you want to output.

For the same code above you can also do:

![](https://github.com/devcre/Cplusplus/blob/master/Day02/chaining_oneLine.png)

This is called **chaining**.

## 7. User Input
Like we mentioned in the introduction, another way to assign a value to a variable is through user input. A lot of times, we want the user of the program to enter information for the program.

We have `cout` for output, and there is something called `cin` that's used for input.

![](https://github.com/devcre/Cplusplus/blob/master/Day02/userInput_cin.png)

The name `cin` refers to the standard input stream(pronounced "see-in", for **c**haracter **in**put). The second operand of the `>>` operator("get from") specified where that input goes.

To see how it works, we have to try it with a program.

![](https://github.com/devcre/Cplusplus/blob/master/Day02/UserInput_simpleEx.png)

Note: C++에서는 데이터의 입력도 데이터의 출력과 마찬가지로 별도의 포맷 지정이 필요없다. 즉, int형 변수가 오면 int형 데이터의 입력이, double형 변수가 오면 double형 데이터의 입력이 진행된다. 단, 변수 선언시 입력받는 데이터 타입과 일치하게 선언해야 한다.
## 8. Challenge: Temperature(Part 1)
Now that we've learned about the basics of variables and `cin`, let's write a program~

The mad scientist Kelvin has mastered predicting the weather in his mountain-side meteorology lab.

Recently, Kelvin began publishing his weather forecasts on his website, however, there's a problem: All of his forecasts describe the temperature in Fahrenheit degrees.

**Let's convert a temperature from Fahrenheit(F) to Celsius(C).**

The formula is the following:

![](https://github.com/devcre/Cplusplus/blob/master/Day02/formula(FtoC).png)

## 9. Challenge: Temperature(Part 2)
Let's go back to the **temperature.cpp** that we wrote. This time, instead of giving a value of the current temperature in New York, let's ask the user what the temperature is using `cin`.

## 10. Review
Here is a review of this chapter:
- A variable represents a particular piece of your computer's memory that has been set aside for you to use to store, retrieve, and manipulate data.
- C++ basic data types include:
    - `int`: integers
    - `double`: floating-point numbers
    - `char`: individual characters
    - `string`: sequence of characters
    - `bool`: true/false
- Single equal sign `=` indicates assignment, not equality in the mathematical sense.
- `cin` is how to receive input from the user.

[Variables: Cheat Sheet](https://github.com/devcre/Cplusplus/blob/master/Day02/learn-cpp-variables.pdf)