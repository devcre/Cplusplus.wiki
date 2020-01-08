# HELLO WORLD

## 1. Introduction to C  
C++ is a programming language created by Bjarne Stroustrup in 1979. Forty years later, it is one of the most widely used languages in the world. We can find C++ applications everywhere, from the bottom of the oceans to the surface of Mars.

As the name implies, C++ was derived from the C languages. Bjarne's goal was to add object-oriented programming into C, a language well-respected for its portability and low-level functionality.

So why learn C++?
Among many other things:
- It is fast and flexible.
- It is well-supported.
- It forces you to think in new and creative ways.

## 2. Hello World!
Take a look at the **hello.cpp** file in just below. It's a C++ program!

![](https://github.com/devcre/Cplusplus/blob/master/Day01/hello.cpp.png)

In most code editor, the file name is at the top like "hello.cpp".
C++ programs are stored in files which usually have the file extension **.cpp**, which simply stands for "C Plus Plus".

The code inside our C++ file is a classic first step all new programmers take. if you run this code, it will print `Hello World!`.

## 3. Output
C++, like most programming languages, runs line by line, from top to bottom. Here is the structure of a C++ program:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/structureofcpp.png)

In between the curly braces is what we are going to focus on for now.

![](https://github.com/devcre/Cplusplus/blob/master/Day01/stdcout.png)

- `std::cout` is the "character output stream". It is pronounced "see-out".
- `<<` is an operator that comes right after it.
- `"Hello World!\n"` is what's being outputted here. You need double quotes around text. The `\n` is a special character that indicates a new line.
- `;` is a punctuation that tells the computer that you are at the end of a statement. It is similar to a period in a sentence.

## 4. Pattern
We learned how to output a line of text with the following code:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/cout1.png)

It will output:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/outp1.png)

We can also output multiple lines by adding more `std::cout` statements:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/cout2.png)

This will output:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/outp2.png)

## 5. Review
In this chapter, We have learned:
- C++ is a general purpose coding language.
- C++ runs line by line, from top to bottom.
- `std::cout` is how you output to the terminal


# COMPILE & EXECUTE

## 1. Code → Save → Compile → Execute
C++ is a compiled language. That means that to get a C++ program to run, you must first translate it from a human-readable form to something a machine can "understand". That translation is done by a program called a _compiler_.

When you program in C++, you mainly go through 4 phases during development:
1. **Code** -- writing the program
2. **Save** -- saving the program
3. **Compile** -- compiling via the terminal
4. **Execute** -- executing via the terminal
And repeat(debug the errors if needed).

![](https://github.com/devcre/Cplusplus/blob/master/Day01/4phases.png)

## 2. Compile and Execute
**Compile:** A computer can only understand machine code. A _compiler_ can translate the C++ programs that we write into machine code. To compile a file, you need to type `g++` followed by the file name in the terminal:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/terminal.png)

Or in windows:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/terminal_win.png)

**Note:** But i recommend you to use terminal in macOS or linux. It will be more easier than windows platform. Or use Powershell.

Other documents: [More Info](https://www.lesstif.com/pages/viewpage.action?pageId=71401723)

The compiler will then translate the C++ program **hello.cpp** and create a machine code file called **a.out**

**Execute:** to execute the new machine code file, all you need to do is type `./` and the machine code file name in the terminal:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/a.out.png)

The executable file will then be loaded to computer memory and the computer's CPU(**C**entral **P**rocessing **U**nit) executes the program one instruction at a time.

## 3. Compile and Execute(Naming Executables)
**Compile:** Sometimes when we compile, we want to give the output executable file a specific name. To do so, the compile command is slightly different. We still need to write `g++` and the file name in the terminal. After that, there should be `-o` and then the name that you want to give to the executable file:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/compile_o.png)

the compiler will then translate the C++ program **hello.cpp** and create a machine code file called **hello**.

**Execute:** To execute the new machine code file, all you need to do is type `./` and the machine code file name in the terminal:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/compile_o_execute.png)

The executable file will then be loaded to computer memory and the computer's CPU will execute the program one instruction at a time.

## 4. Comments
Programming is often highly collaborative. In addition, our own code can quickly become difficult to understand when we return to it -- sometimes only a few hours later! For these reasons, it's often useful to leave notes in our code for ourselves or other developers.
As we write a C++ program, we can write **comments** in the code that the compiler will ignore as our program runs. These comments exist just for human readers.
Comments can explain what the code is doing, leave instructions for developers using the code, or add any other useful annotations.

There are two types of code comments in C++:
- A _single line comment_ will comment out a single line and is denoted with two forward slashes `//` preceding it:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/comments-single1.png)

You can also use a single line comment after a line of code:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/comments-single2.png)

- A _multi-line comment_ will comment out multiple lines and is denoted with `/*` to begin the comment, and `*/` to end the comment:

![](https://github.com/devcre/Cplusplus/blob/master/Day01/comments-multi.png)

## 5. Review
In this chapter, you have learned:
- Compilation and execution using the terminal.

![](https://github.com/devcre/Cplusplus/blob/master/Day01/compile_o.png)

![](https://github.com/devcre/Cplusplus/blob/master/Day01/compile_o_execute.png)

- Single line comments can be created using `//`.
- Multi-line comments can be created using `/*` `*/`.

[C++ Reference Guide: Hello World](https://github.com/devcre/Cplusplus/blob/master/Day01/learn-cpp-hello-world.pdf)