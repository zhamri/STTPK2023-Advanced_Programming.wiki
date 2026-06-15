# Text Files vs Binary Files

| Feature | Text File | Binary File |
|----------|-----------|-------------|
| Data Format | Stored as readable characters | Stored as raw bytes |
| Human Readable | Yes | No |
| File Extension | `.txt`, `.csv`, `.xml`, `.json` | `.dat`, `.bin`, `.ser` |
| Storage Size | Usually larger | Usually smaller |
| Processing Speed | Slower | Faster |
| Editing | Can be opened and edited with Notepad/TextEdit | Requires a program to interpret |
| Java Classes | `FileWriter`, `BufferedWriter`, `PrintWriter` | `FileOutputStream`, `DataOutputStream`, `ObjectOutputStream` |
| Suitable For | Reports, logs, configuration files | Images, audio, video, serialized objects, structured data |

---

# Example 1: Text File

## Data Stored

```text
1001,Ali,3.45
1002,Siti,3.89
1003,Kumar,3.21
```

## Java Code

```java
import java.io.PrintWriter;

public class TextFileExample {
    public static void main(String[] args) throws Exception {

        PrintWriter writer = new PrintWriter("students.txt");

        writer.println("1001,Ali,3.45");
        writer.println("1002,Siti,3.89");
        writer.println("1003,Kumar,3.21");

        writer.close();

        System.out.println("Data saved to students.txt");
    }
}
```

## File Content

```text
1001,Ali,3.45
1002,Siti,3.89
1003,Kumar,3.21
```

A human can open and read this file directly.

---

# Example 2: Binary File

## Java Code

```java
import java.io.DataOutputStream;
import java.io.FileOutputStream;

public class BinaryFileExample {
    public static void main(String[] args) throws Exception {

        DataOutputStream out = new DataOutputStream(new FileOutputStream("students.dat"));

        out.writeInt(1001);
        out.writeUTF("Ali");
        out.writeDouble(3.45);

        out.writeInt(1002);
        out.writeUTF("Siti");
        out.writeDouble(3.89);

        out.close();

        System.out.println("Data saved to students.dat");
    }
}
```

## File Content

If opened with Notepad/TextEdit:

```text
��Ali@������
```

The data appears unreadable because it is stored in binary format.

---

# Advantages of Text Files

- Easy to read and edit manually.
- Portable between different systems.
- Useful for configuration files, logs, and reports.

## Disadvantages

- Larger file size.
- Slower processing.
- Data type conversion is required.

---

# Advantages of Binary Files

- Faster read and write operations.
- Smaller file size.
- Preserves original data types (`int`, `double`, `boolean`, etc.).

## Disadvantages

- Not human-readable.
- Requires a program to interpret the data.

---

# When to Use?

| Use Case | Recommended File Type |
|-----------|----------------------|
| Student report | Text File |
| Application log | Text File |
| Configuration file | Text File |
| Database export (CSV) | Text File |
| Student records for system processing | Binary File |
| Images | Binary File |
| Audio/Video | Binary File |
| Java object serialization | Binary File |
