### Goal

To introduce students to the List interface in the Java Collections Framework and develop their ability to manage ordered collections of data, including handling duplicates and accessing elements using index-based operations.

### 🎯 Learning Objectives
Students should be able to:
1. Define and explain the concept of a List in Java.
1. Describe the key characteristics of List (ordered, allows duplicates, indexed).
1. Differentiate List from Set and Map.
1. Use common List methods such as `add()`, `get()`, `remove()`, and `size()`.
1. Demonstrate how List maintains insertion order.
1. Apply List in real-world applications such as storing dynamic data.
1. Compare different List implementations (ArrayList, LinkedList).

### 📌 Topics to Cover
#### 1. Introduction to List
- Definition of List
- Characteristics:
- Ordered collection
- Allows duplicate elements
- Supports index-based access

#### 2. Common List Implementations
##### a. ArrayList
- Dynamic array
- Fast access (index-based)
- Slower insertion/removal in middle

##### b. LinkedList
- Doubly linked list
- Faster insertion/deletion
- Slower random access

#### 3. Basic List Operations
```java
List<String> list = new ArrayList<>();

list.add("Ali");
list.add("Abu");
list.add("Ali"); // duplicate allowed
```
- `add()` → insert element
- `get(index)` → access element
- `remove(index)` → delete element
- `size()` → number of elements
- `isEmpty()` → check if empty

#### 4. Iterating Through List
```java
for (String name : list) {
    System.out.println(name);
}
```

#### 5. List vs Set vs Map

| Feature   | List         | Set          | Map             |
| --------- | ------------ | ------------ | --------------- |
| Order     | ✔ Yes        | Depends      | Depends         |
| Duplicate | ✔ Yes        | ❌ No         | Value ✔ / Key ❌ |
| Index     | ✔ Yes        | ❌ No         | ❌ No            |
| Structure | Single value | Single value | Key-Value Pair  |


6. Real-world Applications
- Task management systems


### 🛠️ Hands-on Activity
Activity: Shopping Cart System

Scenario:
Create a simple system to store items in a shopping cart.


#### Task 1: Create List
```java
List<String> cart = new ArrayList<>();
```

#### Task 2: Add Items
```java
cart.add("Apple");
cart.add("Banana");
cart.add("Apple"); // duplicate allowed
```

#### Task 3: Display Items
```java
System.out.println(cart);
```
Expected Output
```
[Apple, Banana, Apple]
```

#### Task 4: Access Item
```java
System.out.println(cart.get(0)); // Apple
```

#### Task 5: Remove Item
```java
cart.remove(1); // remove Banana
```

#### Task 6: Loop Through List
```java
for (String item : cart) {
    System.out.println(item);
}
```

## Challenge Task (C4 Level)
Students must:
1. Compare ArrayList and LinkedList
1. Explain:
   - Why duplicates are allowed
   - When to use ArrayList vs LinkedList
1. Modify program to:
   - Remove duplicate items manually
   - Display total number of items

### 📚 Suggested Readings
1. https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html
1. https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html
1. https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html
1. https://www.w3schools.com/java/java_list.asp
1. https://www.w3schools.com/java/java_arraylist.asp
1. https://www.w3schools.com/java/java_linkedlist.asp
1. https://www.geeksforgeeks.org/java/linked-list-in-java/








