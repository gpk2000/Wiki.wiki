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