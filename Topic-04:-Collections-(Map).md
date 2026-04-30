### Goal

To introduce students to the Map interface in the Java Collections Framework and enable them to understand how key-value data structures are used to efficiently store, retrieve, and manage paired data in real-world applications.

### 🎯 Learning Objectives
Students should be able to:
1. Define and explain the concept of a Map in Java.
1. Differentiate between Map and Collection (List/Set).
1. Describe how key-value pairs work.
1. Use common Map methods such as put(), get(), remove(), and containsKey().
1. Explain how Map handles unique keys and duplicate values.
1. Differentiate between HashMap, LinkedHashMap, and TreeMap.
1. Apply Map in real-world scenarios such as storing user data or configurations.


### 📌 Topics to Cover
#### 1. Introduction to Map
- Definition of Map
- Key-value pair concept
- Difference between Map and Collection

#### 2. Characteristics of Map
- Keys must be unique
- Values can be duplicated
- Each key maps to exactly one value

#### 3. Common Map Implementations
##### a. HashMap
- No order
- Fast performance (O(1))
- Allows one null key

##### b. LinkedHashMap
- Maintains insertion order
- Slightly slower than HashMap

##### c. TreeMap
- Sorted by key
- Uses Red-Black Tree
- Slower performance (O(log n))


#### 4. Basic Map Operations
```java
Map<String, Integer> map = new HashMap<>();

map.put("Ali", 80);
map.put("Abu", 75);
map.put("Ali", 90); // overwrite value
```
- `put()` → add/update
- `get()` → retrieve value
- `remove()` → delete entry
- `containsKey()` → check key
- `size()` → number of entries

#### 5. Iterating Through Map
```java
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
    }
```

#### 6. Map vs Set vs List

| Feature         | Map            | Set          | List         |
| --------------- | -------------- | ------------ | ------------ |
| Structure       | Key-Value Pair | Single Value | Single Value |
| Duplicate Key   | ❌ No           | ❌ No         | ✔ Yes        |
| Duplicate Value | ✔ Yes          | ❌ No         | ✔ Yes        |
| Order           | Depends        | Depends      | ✔ Yes        |


#### 7. Real-world Applications
- Student records (ID → Name)
- Login systems (username → password)
- Product catalog (productID → price)
- Configuration settings (key → value)


### 🛠️ Hands-on Activity
Activity: Student Marks System

Scenario:
Store student names and their marks using a Map.

#### Task 1: Create Map
```java
Map<String, Integer> marks = new HashMap<>();
```

#### Task 2: Add Data
```java
marks.put("Ali", 80);
marks.put("Abu", 75);
marks.put("Siti", 90);
```

#### Task 3: Update Value
```java
marks.put("Ali", 85); // update
```

#### Task 4: Display Data
```
for (Map.Entry<String, Integer> entry : marks.entrySet()) {
    System.out.println(entry.getKey() + " : " + entry.getValue());
}
```

#### Task 5: Retrieve Value
```java
System.out.println("Ali's marks: " + marks.get("Ali"));
```

#### Task 6: Remove Entry
```java
marks.remove("Abu");
```

### Note
1. HashMap stores data in key-value pairs
1. Keys must be unique, but values can be duplicated
1. If the same key is inserted again, the value will be updated (overwritten)
1. Order is NOT guaranteed

### Challenge Task (C4 Level)
Students must:
1. Compare:
   - HashMap
   - LinkedHashMap
   - TreeMap
2. Explain:
   - Why keys must be unique
   - What happens when duplicate key is inserted
   - When to use each Map type

### 📚 Suggested Readings
1. https://docs.oracle.com/javase/8/docs/api/java/util/Collections.html
1. https://www.w3schools.com/java/java_collections.asp
1. https://docs.oracle.com/javase/tutorial/collections/interfaces/map.html
1. https://docs.oracle.com/javase/8/docs/api/java/util/Map.html
1. https://www.w3schools.com/java/java_map.asp
1. https://www.geeksforgeeks.org/java/map-interface-in-java/
1. https://www.geeksforgeeks.org/java/difference-between-list-set-and-map-in-java/




