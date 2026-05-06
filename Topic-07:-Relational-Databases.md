## Goal
To introduce students to database connectivity concepts in Java using JDBC, enabling them to connect Java applications to relational databases, execute SQL statements, process query results, and develop database-driven applications.

## 🎯 Learning Objectives

Students should be able to:
1. Explain the concept of database connectivity and JDBC architecture.
1. Understand the role of JDBC interfaces such as `Driver`, `Connection`, `Statement`, `PreparedStatement` and `ResultSet`.
1. Load and configure JDBC drivers for database access.
1. Establish a connection between Java applications and relational databases.
1. Execute SQL statements using `Statement` and `PreparedStatement`.
1. Process and retrieve data from a `ResultSet`.
1. Perform CRUD (Create, Read, Update, Delete) operations using SQL.
1. Apply parameterized queries using `PreparedStatement`.
1. Use batch processing to execute multiple SQL statements efficiently.
1. Retrieve database metadata using `DatabaseMetaData`.
1. Develop simple Java database applications integrated with MySQL.


## 📌 Topics to Cover

1. Introduction to Database Applications
   - Components of database systems
   - Database management systems (DBMS)
   - Client-server database applications
1. Introduction to JDBC
   - JDBC overview
   - Advantages of JDBC
   - JDBC architecture
1. JDBC Interfaces and Components
   - `DriverManager`
   - `Connection`
   - `Statement`
   - `PreparedStatement`
   - `ResultSet`
1. Steps in JDBC Application Development
   - Load JDBC driver
   - Establish database connection
   - Create SQL statements
   - Execute queries
   - Process query results
   - Close resources
1. Connecting Java with MySQL
   - MySQL Connector/J
   - JDBC URL format
   - Database authentication
1. Executing SQL Statements
   - `executeQuery()`
   - `executeUpdate()`
1. Processing Result Sets
   - Navigating rows
   - Retrieving column values
   - Getter methods:
     - `getInt()`
     - `getString()`
     - `getDouble()`
1. Prepared Statements
   - Parameterized SQL queries
   - Preventing SQL injection
   - `setString()`, `setInt()`, etc.
1. Batch Processing
   - `addBatch()`
   - `executeBatch()`
   - Performance optimization
1. Database Metadata
   - `DatabaseMetaData`
   - Database structure information
   - Supported database features
1. Basic SQL for JDBC
   - `CREATE TABLE`
   - `SELECT`
   - `WHERE`
   - `ORDER BY`
   - `INSERT`
   - `UPDATE`
   - `DELETE`


## 🛠️ Hands-on Activity

### Activity 1: JDBC Database Connection

Students create a Java program that:
- Connects to a MySQL database
- Displays a successful connection message

---

### Activity 2: Create Student Table

Students write SQL code and Java programs to:
- Create a `students` table
- Define columns such as:
  - id
  - name
  - program
  - cgpa

Example:
```sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    program VARCHAR(50),
    cgpa DOUBLE
);
```

---

### Activity 3: Insert Data Using PreparedStatement

Students develop a Java application that:
- Accepts student data from keyboard input
- Inserts records into the database using `PreparedStatement`

---

### Activity 4: Retrieve and Display Records

Students create a program that:
- Retrieves all records using `SELECT`
- Displays the data using `ResultSet`

Example Output:
```
ID    Name         Program      CGPA
1     Ali          Software Eng 3.50
2     Siti         AI           3.80
```

---

### Activity 5: Update and Delete Records

Students implement:
- Record update functionality
- Record deletion functionality
- SQL queries using `WHERE` clause

---

### Activity 6: Batch Processing

Students develop a Java program that:
- Inserts multiple records using batch processing
- Measures execution efficiency

---

### Activity 7: Database Metadata Viewer

Students create a program that:
- Retrieves database metadata
- Displays:
  - Database name
  - Driver version
  - Supported SQL features

---

## 📚 Suggested Readings
1. https://docs.oracle.com/en/database/oracle/oracle-database/26/jjdbc/introducing-JDBC.html#GUID-864DB502-5E50-4044-8132-33D6AAF8927A
1. JDBC Online Tutorial @ http://download.oracle.com/javase/tutorial/jdbc/index.html.
1. JDBC Home Page @ http://www.oracle.com/technetwork/java/javase/jdbc/index.html.
1. MySQL Home Page @ https://dev.mysql.com/, and documentation.
1. MySQL 8.0 Reference Manual @ https://dev.mysql.com/doc/refman/8.0/en/.
1. https://docs.oracle.com/javase/tutorial/jdbc/basics/index.html
1. https://en.wikipedia.org/wiki/Java_Database_Connectivity
1. https://www3.ntu.edu.sg/home/ehchua/programming/java/JDBC_Basic.html
1. https://www.baeldung.com/java-jdbc
1. https://medium.com/@Bharat2044/what-is-jdbc-introduction-to-java-database-connectivity-649677818a8b
1. https://www.tutorialspoint.com/jdbc/index.htm
1. https://www.geeksforgeeks.org/java/jdbc-tutorial/



