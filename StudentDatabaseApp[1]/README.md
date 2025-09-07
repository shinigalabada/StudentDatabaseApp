# Student Database App (Java + JDBC)
This is a console application that manages student records using Java and MySQL. It supports 'CRUD operations'

##  Setup Instructions
1. **Install MySQL** and create the database:
   ```sql
   CREATE DATABASE studentdb;
   USE studentdb;
   CREATE TABLE students (
       id INT AUTO_INCREMENT PRIMARY KEY,
       name VARCHAR(100),
       age INT,
       grade VARCHAR(10)
   );
   ```

2. **Download the MySQL Connector/J** from the official MySQL website and place the JAR inside `lib/` folder:  
   

3. **Update DB credentials** in `src/StudentDatabaseApp.java` if needed:
   ```java
   private static final String USER = "root";  
   private static final String PASSWORD = "";  
   ```

4. **Compile and run**:
   ```bash
   javac -cp ".;lib/mysql-connector-java-8.0.xx.jar" src/StudentDatabaseApp.java
   java -cp ".;lib/mysql-connector-java-8.0.xx.jar;src" StudentDatabaseApp
   ```


---

##  Features
- Add new students  
- View all students  
- Update student info  
- Delete student  

##  Notes
- Works with **Java 8** or **later**
- Tested on **Java 11** + **MySQL 8**  
- Uses JDBC `PreparedStatement` and exception handling  

###**index = s16691**
