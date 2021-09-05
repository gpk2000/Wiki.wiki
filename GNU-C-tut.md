# GNU's C tutorial Solutions

> Note: The online tutorial is present [here](http://www.it.uc3m.es/pbasanta/asng/course_notes/ctut.pdf) in pdf format

## Chapter-1

1. **Explain the distinction between high levels and low levels**
   ```
   High levels are constructed from low level objects in order to supress
   the level of detail. We can think of high level objects as black boxes. 
   It is convienient to take the working of a black box for granted for our
   purpose of using it.
   ```

2. **What is a “black box”?**
    ```
    A black box is supposed to be a magic object that does the things we
    need it to do without knowing how it does it. More simply if we have
    to achieve something, we send the input into the blackbox and get the 
    correct results. We are not concerned with how these results are arrived.
    ```

3. **Name a few advantages to programming in the C language.**
   ```
   - C is a high-level language that can offer much to the programmer
     than assembly language
   - C programs are portable unlike assembly programs
   - C has clear and simple syntax
   - You can use every resource of computer using C
   - and many more...
   ```
   
---

## Chapter-2


1. **What is a compiler?**
   ```
   A compiler is a set of programs that convert the source code (written in text)
   into executable code that can be loaded into the computer in-order to run it
   ```

2. **How does one run C program?** 
   ```
   In order to run a C program on a GNU/Linux system we use GNU's C compiler called 
   gcc and invoke it. After compiling the program we get an executable as output,
   then we type ./executable_name in order to run it from the shell.
   ``` 

3. **How does one compile C program?**

    ```
    We compile a C program under GNU/Linux system using gcc program.

    gcc filename.c

    This results in an executable called a.out, we then run this program 
    by typing ./a.out in the shell.
    ```

4. **Are upper and lower case equivalent in C?**

    ```
    No Upper case and lower case are not equivalent in C as C is case sensitive
    ```

5. **What the two main kinds of error that can occur in a program?**

    ```
    The two main kinds of error that can occur in a program are 

    1. Compile time errors
    2. Run time errors
    ```

6. **If you had some C source code that you wished to call “accounts”, under what name would you save it?**

    ```
    I would save it as accounts.c
    ```

7. **What would be the name of the executable file for the program in the last question?**

    ```
    The executable file name of the compiled program would be accounts,
    assuming it is compiled as follows

    gcc -o accounts accounts.c
    ```

8. **How would you run this program?**

    ```
    We would type ./accounts in the shell in order to run it.
    ```

---

## Chapter-3

1. **What is a block?**

    ```
    A block in C is enclosed using { and } braces. These blocks include 
    declarations, statements and other complex commands
    ```

2. **Does a C program start at the beginning? Where is the beginning?**

    ```
    Every C program should have a main function, this is the starting point.
    ```

3. **What happens when a program comes to a ‘}’ character? What does this character signify?**

    ```
    It means that we have completed writing a block or function.
    ```

4. **What vital piece of punctuation goes at the end of every simple C statement?**

    ```
    Semicolon goes at the end of every simple C statement, this is to
    indicate compiler that we have ended our statement and everything
    next is a new statement.
    ```

5. **What happens if a comment is not ended?**

    ```
    We get a compile time error say 'unterminated comment'
    ```

---

## Chapter 4

1. **Write a function that takes two values a and b, then returns the value of a * b**

    ```c
    int multiply (int a, int b)
    {
        int result;

        result = a * b;
        return result;
    }
    ```

2. **Is there anything wrong with a function that returns no value?**

    ```
    No, if a function does some independent work without returning any value
    then there is nothing wrong with it.

    Some examples including initializing a data-structure, cleaning a
    data-structure, these do not require any return values
    ```

3. **What happens if a function returns a value but you do not assign that value to anything?**

    ```
    If we do not require the value returned by a function then there is no problem,
    else the returned value is lost.
    ```

4. **What happens if a variable is assigned the result of a function, but the function does not return a value?**

    ```
    This is not advised as the variable can contain garbage value, the compiler
    warns you when you compile it.
    ```

5. **How can you make a program terminate, anywhere in the program?**

    ```
    You can use the function exit with a specified exit codes, usually 0
    means that your program ran without any errors.
    ```

---

