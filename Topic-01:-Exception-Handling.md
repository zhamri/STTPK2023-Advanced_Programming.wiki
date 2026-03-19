### Goal
To introduce students to the concept of exception handling in Java so they can write programs that detect, handle, and recover from runtime errors in a structured and reliable way.


### 🎯 Learning Objectives
Students should be able to:
- explain what an exception is in Java
- differentiate between syntax errors, logical errors, and runtime errors
- use try, catch, and finally blocks correctly
- handle multiple exceptions in a Java program
- use throw and throws in methods
- distinguish between checked and unchecked exceptions
- create simple user-defined exceptions

### 📌 Topics to Cover                               
1. Introduction to errors and exceptions
1. Types of errors in programming
   - syntax errors
   - logical errors
   - runtime errors

1. What is an exception in Java

1. Java exception hierarchy
   - Throwable
   - Error
   - Exception
   - RuntimeException

1. Using `try` and `catch`
1. Using multiple `catch` blocks
1. The `finally` block
1. The `throw` keyword
1. The `throws` keyword
1. Checked vs unchecked exceptions
1. Common Java exceptions
   - ArithmeticException
   - NullPointerException
   - ArrayIndexOutOfBoundsException
   - NumberFormatException
   - InputMismatchException
1. Creating custom exceptions


### 💪 Hands-on Activity
#### Activity-1: Build a Safe Java Calculator
Students will create a simple Java calculator program that:
- asks the user to enter two numbers
- asks the user to choose an operation
- handles invalid input using exception handling
- prevents division by zero
- displays appropriate error messages when exceptions occur
- uses finally to display a closing message

#### Activity-2: Custom Exception
1. Create a custom exception called InvalidAgeException or InvalidMarkException
1. Test the program with valid and invalid values

### 🛠️ Tools to Use
- IntelliJ IDEA or VS Code
- Java JDK
- Command Prompt / Terminal
- Scanner class for user input

### 📚 Suggested Readings / Videos
#### Readings
1. Oracle Java Documentation on Exceptions

#### Videos
1. YouTube tutorial on Java Exception Handling
1. Video on checked vs unchecked exceptions
1. Practical tutorial on `try-catch-finally`, `throw`, and `throws`

## References
1. https://docs.oracle.com/javase/8/docs/api/java/lang/Throwable.html