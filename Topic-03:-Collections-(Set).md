### Goal

To introduce students to the Set interface in Java Collections Framework and develop their understanding of how Sets manage unique data, including their role in preventing duplicates in real-world applications.

### 🎯 Learning Objectives
Students should be able to:
1. Define and explain the concept of a `Set` in Java.
1. Describe the key characteristics of Set (no duplicates, no index).
1. Differentiate `Set` from other collections such as `List`.
1. Use `Set` methods such as `add()`, `remove()`, `contains()`, and `size()`.
1. Demonstrate how `Set` automatically prevents duplicate values.
1. Identify real-world scenarios where `Set` is more suitable than List.
1. Explain the role of `equals()` and `hashCode()` in determining uniqueness (basic understanding).

### 📌 Topics to Cover
#### 1. Introduction to Java Collections Framework
- Overview of Collections
- Position of Set in the framework

#### 2. What is a Set?
- Definition of Set
- Characteristics:
  - No duplicate elements
  - No index-based access
  - Stores unique values only

#### 3. Common Set Implementations
- `HashSet` → fast, unordered
- `LinkedHashSet` → maintains insertion order
- `TreeSet` → sorted order

#### 4. Basic Operations in Set
- `add()`
- `remove()`
- `contains()`
- `size()`
- `isEmpty()`

#### 5. Set vs List
| Feature   | Set     | List  |
| --------- | ------- | ----- |
| Duplicate | ❌ No    | ✔ Yes |
| Order     | Depends | ✔ Yes |
| Index     | ❌ No    | ✔ Yes |

#### 6. Internal Concept (Basic)
- Role of `equals()` and `hashCode()`
- How duplicates are detected

#### 7. Real-world Applications
- Unique student IDs
- Email validation systems
- Removing duplicate records from datasets
- Tag systems

### 🛠️ Hands-on Activity
Activity: Unique Item Checker

Scenario:
You are building a system to store product names that disallow duplicates.

#### Task 1: Create a Set
```java
Set<String> products = new HashSet<>();
```

#### Task 2: Add Items
```java
products.add("Apple");
products.add("Banana");
products.add("Apple"); // duplicate
```

#### Task 3: Display Output
```java
System.out.println(products);
```
Expected Output
```
[Apple, Banana]
```

#### Task 4: Check Existence
```java
System.out.println(products.contains("Apple"));
```

#### Task 5: Remove Item
```java
products.remove("Banana");
```

### Challenge Task (C4 Level)
Students must:
1. Compare output using:
   - HashSet
   - LinkedHashSet
   - TreeSet
2. Explain:
   - Why duplicates are removed
   - Why is the order different
   - Which implementation is best for:
   - performance
   - ordering
   - sorting

### 📚 Suggested Readings
1. https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html
1. https://docs.oracle.com/javase/8/docs/api/java/util/Set.html
1. https://www.w3schools.com/Java/java_set.asp
1. https://www.geeksforgeeks.org/java/set-in-java/
1. https://en.wikipedia.org/wiki/Java_collections_framework





















