# CONDITIONAL & LOGIC
## 1. Introduction to conditionals & Logic
Every program we've seen so far has only had one possible path of execution -- they all execute line by line, from top to bottom. But we like options.

In this chapter, we will explore how programs make decisions by evaluating conditions and introduce logic into our code.

![](https://github.com/devcre/Cplusplus/blob/master/Day03/Images/trueFalse.png)

We'll be covering the following concepts:
- `if`, `else if`, and `else` statements
- `switch` statements
- Relational operators
- Logical operators
So if you've already learned these concepts in another language, go to the next chapter.

## 2. If Statement
An `if` statement is used to test an expression for truth and execute some code based on it. Here's a simple form of the `if` statement:

![](https://github.com/devcre/Cplusplus/blob/master/Day03/Images/simple_if_statement.png)

If the _condition_ is `true`, then the _statements_ within are executed. Otherwise, the _statements_ are skipped and the program continues on.

![](https://github.com/devcre/Cplusplus/blob/master/Day03/Images/if_statement_example.png)

- The `if` keyword is followed by a set of parentheses `()`.
- Inside the parentheses `()`, a condition is provided that evaluates to `true` or `false`.
- If the condition evaluates to `true`, the code inside the curly braces `{}` runs, or executes.
- If the condition evaluates to `false`, the block won't execute.

So in the code above, if `flip` is equal to `, the program outputs "Heads"; if it does not, then nothing happens and the program continues.

## 3. Relational Operators
When writing conditional statements, sometimes we need to use different types of operators to compare values. These operators are called _relational operators_.

To have a condition, we need relational operators:
- `==` equal to
- `!=` not equal to
- `>` greater than
- `<` less than
- `>=` grater than or equal to
- `<=` less than or equal to

Relational operators compare the value on the left with the value on the right.

## 4. Else Clause
We can also add an `else` clause to an `if` statement to provide code that will only be executed if the condition is `false`. Here's a form of an `if` statement that includes an `else` clause:

![](https://github.com/devcre/Cplusplus/blob/master/Day03/Images/if_statement_elseClause.png)

- If _condition_ is `true`, _statement1_ is executed. Then the program _skips_ _statement2_ and executes any code statements following the `if`/`else` clause.
- If _condition_ is `false`, _statement1_ is _skipped_ and _statement2_ is executed. After _statement2_ completes, the program executes any code statements following the `if`/`else` clause.

![](https://github.com/devcre/Cplusplus/blob/master/Day03/Images/if_statement_example_withElse.png)

So in the code above, if `coin` is equal to 1, the program outputs "Heads"; if it does not, then it outputs "Tails".
**Note**: It's either or -- only one of them will execute!

## 5. Else If
So what happens if you want more than two possible outcomes?

This where `else if` comes in

![](https://github.com/devcre/Cplusplus/blob/master/Day03/Images/if_statement_elseIf.png)

The `else if` statement always comes after the `if` statement and before the `else` statement. The `else if` statement also takes a condition.

And you con have more than one of them~ Here's an example with three of them:

![](https://github.com/devcre/Cplusplus/blob/master/Day03/Images/if_statement_example_withelseIf.png)

