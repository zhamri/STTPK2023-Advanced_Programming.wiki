### Goal

To introduce students to functional programming concepts in Java, focusing on the use of lambda expressions and method references to write more concise, readable, and expressive code, especially when working with collections and streams.

### 🎯 Learning Objectives
Students should be able to:
1. Explain the concept of functional programming in Java.
1. Define and use lambda expressions.
1. Identify and use functional interfaces (e.g., Predicate, Function, Consumer).
1. Convert traditional code into lambda expressions.
1. Apply lambda expressions in the Collections and Stream API.
1. Explain and use method references.
1. Differentiate between lambda expressions and method references.
1. Apply functional programming techniques in real-world scenarios.


### 📌 Topics to Cover
#### 1. Introduction to Functional Programming
- What is functional programming?
- Benefits:
  - Less boilerplate code
  - Improved readability
  - Easier parallel processing

#### 2. Functional Interfaces
- Definition: Interface with one abstract method
- Common interfaces:
  - `Predicate<T>` → returns boolean
  - `Function<T, R>` → takes input, returns output
  - `Consumer<T>` → performs action
  - `Supplier<T>` → provides value

#### 3. Lambda Expressions
Syntax:
```
(parameters) -> expression
```

Example:
```java
(a, b) -> a + b
```

#### 4. Converting Traditional Code to Lambda
Before (Anonymous Class):
```java
Runnable r = new Runnable() {
    public void run() {
        System.out.println("Hello");
    }
};
```
After (Lambda):
```java
Runnable r = () -> System.out.println("Hello");
```

#### 5. Using Lambda with Collections
```java
List<String> names = List.of("Ali", "Abu", "Siti");

names.forEach(name -> System.out.println(name));
```

#### 6. Stream API with Lambda
```java
names.stream()
     .filter(n -> n.startsWith("A"))
     .forEach(System.out::println);
```

#### 7. Method References
Instead of:
```java
name -> System.out.println(name)
```
Use:
```java
System.out::println
```

#### Types of Method References
1. Static method → `ClassName::methodName`
1. Instance method → `object::methodName`
1. Constructor → `ClassName::new`

#### 8. Lambda vs Method Reference

| Feature     | Lambda Expression | Method Reference    |
| ----------- | ----------------- | ------------------- |
| Syntax      | More flexible     | More concise        |
| Readability | Medium            | High                |
| Use Case    | Complex logic     | Simple method calls |


#### 9. Real-world Applications
- Filtering data (students, products)
- Processing collections
- Event handling
- Parallel data processing


### 🛠️ Hands-on Activity
Activity: Student Name Filter System

Scenario:
Filter and display student names that start with a specific letter.

#### Task 1: Create List
```java
List<String> names = List.of("Ali", "Abu", "Siti", "Amin");
```

#### Task 2: Use Lambda to Filter
```java
names.stream()
     .filter(name -> name.startsWith("A"))
     .forEach(name -> System.out.println(name));
```
Expected Output
```
Ali
Abu
Amin
```

#### Task 3: Use Method Reference
```java
names.forEach(System.out::println);
```

#### Task 4: Use Functional Interface
```java
Predicate<String> startsWithA = s -> s.startsWith("A");

names.stream()
     .filter(startsWithA)
     .forEach(System.out::println);
```

### Challenge Task (C4 Level)
Students must:
- Convert traditional loop into a lambda
- Use Function to transform data (e.g., lowercase → uppercase)
- Explain:
  - When to use lambda
  - When to use method reference

### 📚 Suggested Readings
1. https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html
1. https://www.tutorialspoint.com/java/java-lambda-expressions.htm
1. https://www.geeksforgeeks.org/java/lambda-expressions-java-8/
1. https://devcookies.medium.com/a-complete-guide-to-lambda-expressions-in-java-0aea2e1cea42






