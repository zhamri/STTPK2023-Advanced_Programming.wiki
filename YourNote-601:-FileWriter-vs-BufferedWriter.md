# FileWriter vs BufferedWriter

Both **FileWriter** and **BufferedWriter** are used to write data to files in Java, but they differ in performance and how they handle writing operations.

---

## 1. FileWriter

`FileWriter` writes data directly to a file.

### Example

```java
import java.io.FileWriter;
import java.io.IOException;

public class TestFileWriter {
    public static void main(String[] args) {

        try {
            FileWriter writer = new FileWriter("student.txt");

            writer.write("Ali\n");
            writer.write("Siti\n");
            writer.write("Kumar\n");

            writer.close();

            System.out.println("Data saved successfully.");

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### Advantages

- Simple and easy to use.
- Suitable for writing small amounts of data.

### Disadvantages

- Each `write()` operation may access the file directly.
- Slower when writing large amounts of data.

---

## 2. BufferedWriter

`BufferedWriter` uses a buffer (temporary memory storage).

Data is first stored in memory and then written to the file in larger chunks.

### Example

```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class TestBufferedWriter {
    public static void main(String[] args) {

        try {
            BufferedWriter writer = new BufferedWriter(new FileWriter("student.txt"));

            writer.write("Ali");
            writer.newLine();

            writer.write("Siti");
            writer.newLine();

            writer.write("Kumar");
            writer.newLine();

            writer.close();

            System.out.println("Data saved successfully.");

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### Advantages

- Faster performance.
- Reduces the number of file access operations.
- Suitable for writing large amounts of data.

### Disadvantages

- Slightly more complex because it uses buffering.

---

# Relationship Between FileWriter and BufferedWriter

Typically, `BufferedWriter` wraps around a `FileWriter`.

```java
BufferedWriter writer = new BufferedWriter(new FileWriter("student.txt"));
```

The flow is:

```text
Program
   ↓
BufferedWriter
   ↓
FileWriter
   ↓
File
```

`BufferedWriter` stores data temporarily in memory and only sends it to `FileWriter` when:

- The buffer becomes full.
- `flush()` is called.
- `close()` is called.

---

# flush() vs close()

## flush()

Forces any buffered data to be written to the file, but keeps the stream open.

```java
writer.write("Hello");
writer.flush();
```

## close()

Writes any remaining buffered data and closes the stream.

```java
writer.close();
```

---

# Using try-with-resources

```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Example {

    public static void main(String[] args) {

        try (BufferedWriter writer = new BufferedWriter(new FileWriter("student.txt"))) {

            writer.write("Ali");
            writer.newLine();

            writer.write("Siti");
            writer.newLine();

            writer.write("Kumar");

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

No need to call `close()` because Java automatically closes the stream.

---

# Quick Comparison

| Feature | FileWriter | BufferedWriter |
|----------|-----------|---------------|
| Writes directly to file | ✅ | ❌ |
| Uses a buffer | ❌ | ✅ |
| Performance for large data | Slower | Faster |
| Suitable for small files | ✅ | ✅ |
| Suitable for large files | ❌ | ✅ |
| Has `newLine()` method | ❌ | ✅ |
| Commonly used together with FileWriter | ❌ | ✅ |

---


# Summary

| Aspect | FileWriter | BufferedWriter |
|---------|------------|---------------|
| Speed | Slower | Faster |
| Memory Usage | Lower | Slightly Higher |
| Best For | Small files | Large files |
| Buffer Support | No | Yes |
| newLine() Method | No | Yes |
| Recommended for Production | No | Yes |

### Rule of Thumb

- Use **FileWriter** for simple and small file-writing tasks.
- Use **BufferedWriter** for better performance, especially when writing large amounts of text.
- In real-world applications, **BufferedWriter + FileWriter** is the preferred approach.