# Background Information

Writing a program can be considered as very specific instructions for a computer to execute. If you are not specific enough or mistakenly provide an incorrect instruction, you are potentially inviting **bugs** into your code. **Debugging** is the practice of identifying bugs and fixing them.

In many programming courses, you will often find that more time is spent debugging than is spent writing the code itself. Regardless of the amount of experience one has, programming’s incredibly precise syntax ensures that even experienced programmers will sometimes overlook one edge case or forget a step, leading to bugs. As a result, debugging effectively is an essential skill in both the classroom and the workforce.

# Definitions

### Before discussing debugging, it is important to understand the terminology associated with debugging.

* A **bug** is an unintended, usually negative mistake introduced into a program that causes incorrect or unintentional behavior.

* **Debugging** is the practice of finding and resolving bugs.

* A **test case** is an input or set of inputs into a function that a programmer might use to verify the correctness of a program. For example, if function `add(x, y)` returns `x + y`, then the test case `add(1, 1)` should return `2`.

* An **edge case** is a test case that causes the function to behave incorrectly. As the name suggests, edge cases might happen infrequently, but if they cause the function to exhibit incorrect behavior, the function is still incorrect. For example, if function `add(x, y)` returns `x + y`, and test case `add(-1, 1)` returns `2`, then `add(-1, 1)` is an edge case that should be resolved.

* **Reasoning over code** is one strategy that can be used to help debug. This involves acting as a program, and manually tracing through the execution of a program.

* An **of-by-one error** is a specific type of bug usually associated with loops or arithmetic. Often times, this error happens if a program performs an operation one too many or one too few times.

# Procedures

### When trying to debug, here are some general guidelines that can be applied regardless of coding language or situation:

**1. Understand exactly what you want your code to do.** It’s difficult to assign a program as “correct” if you are not totally sure of what correct means in the first place. As a result, make sure you have heuristics in mind. What kinds of input do you want your program to be able to take in? What kind of behavior should your program exhibit?

**2. Find one case that breaks.** With correct behavior in mind, identify a single input or set of inputs that demonstrates incorrect behavior.

**3. Begin keeping track of the variables used within a function.** Either by printing, writing down the values, or making use of a debugger, try to identify at what point your variables stop reflecting the object of your code.

**4. With the bug isolated, think about what should be changed.** Maybe your loop iterated one too many or one too few times. Maybe your math was off. In any case, if you have found a line that breaks your understanding of the code, revise to make sure it works.

**5. Try the program again with the cases you know work as well as the case you tested for.**

Repeat steps 2 through 5 until your code passes all of your test cases.

# Example

### Here is an example below:

```Python
# This function calculates the nth prime number, with n starting at 0. 
# This means, for instance, that the 0th prime number is 2, the 1st is 3, 
# the 2nd is 5, etc.
# Requires that any n passed in is non-negative.
def nthPrime(n):
   count = 0
   guess = 1
   while (n > count):
       guess += 1
       if isPrime(guess):
           count += 1
   return guess

# This function returns whether or not a given number is prime.
# Requires that the guess is greater than or equal to 2.
def isPrime(guess):
   factor = 2
   while (factor < guess):
       if (guess % factor == 0):
           return False
       factor += 1
   return True
```

Before proceeding with the following steps, try to reason through this code with smaller test cases. Can you find the bug?

We can see from the comments above each function that the programmer knows exactly what they want each function to do.

1. It seems that in this case though, every case is wrong for nthPrime. It looks as if the programmer is encountering an **off-by-one error**, indicating that they are returning prime numbers, just indexed incorrectly. For instance, nthPrime(0), which should return 2, returns only 1.
1. Knowing what the expected value is and what the actual value should be for nthPrime(0), **code tracing** can begin.
1. At the beginning, `count = 0` and `guess = 1`.
1. When we reach the while loop, we immediately violate the clause because `n = 0` is not greater than `count = 0`.
1. Thus, nothing in the while loop is executed, and we return our guess, which was `1`.
1. How should this change? If we execute our while loop even one time, we see that guess is incremented to `2`, and we increment count to `1`. Thus, we want the while loop to iterate one more time. This can be done by changing the loop guard to `while (n >= count)`.

At this point, all test cases will pass.
