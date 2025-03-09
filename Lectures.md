### Summarizing Java features using AttendanceManagement System

- The `AttendanceManagememt.java` maintains a list of students and teachers and
can be compiled and run directly from the `java/attendance` directory as follow:
```
javac AttendanceManagement.java 
java AttendanceManagement
```

- The `AttendanceDatabaseSystem.java` attaches to a SQL database in the background and needs the following setup.
> Install MySQL: Follow instructions based on your machine and start the server (Follow all step 3 - 5 and 7 in the link.)
> ```
> [SQL Installation ](https://www3.ntu.edu.sg/home/ehchua/programming/sql/MySQL_HowTo.html)
> ```


> Create the database (studentdb).
> > ```
> > -- Create a new database called 'studentdb'
> > mysql> create database if not exists studentdb;
> > ```

> Create a new table called attendance.
> > ```
> > mysql> CREATE TABLE attendance (
> >     student_id VARCHAR(10),
> >     date DATE NOT NULL,
> >     status BOOLEAN NOT NULL DEFAULT FALSE,
> >     FOREIGN KEY (student_id) REFERENCES students(id)
> >     );
> > ```

> Update the database credentials (DB_URL, DB_USER, DB_PASSWORD).
> > ```
> > mysql> alter user 'root'@'localhost' identified by 'xxxx';
> > ```

- Compiling and Running `AttendanceDatabaseSystem.java', we need to download `mysql-connector-j-9.2.0.jar`(https://dev.mysql.com/downloads/connector/j/) and pass its path to the `java` interpreter.
```
javac AttendanceDatabaseSystem.java 
java -cp .:/Users/aegis/myWebProject/mysql-connector-j-9.2.0/mysql-connector-j-9.2.0.jar AttendanceDatabaseSystem
``` 

- Finally, to add the encryption to the messages sent, we will run `AttendanceSystemWithBCrypt.java` as follows:
> > Download jbcrypt-0.4.jar (already done and extracted in the attendance directory).
> > So, simply go to the `attendance` directory and run
```
 javac AttendanceSystemWithBCrypt.java
 java -cp .:/Users/aegis/myWebProject/mysql-connector-j-9.2.0/mysql-connector-j-9.2.0.jar AttendanceSystemWithBCrypt
```