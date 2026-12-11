# Exp 03 - Entity Student and CRUD Operations using Spring Boot & Hibernate Configuration

## AIM:
To develop a Spring Boot application that performs CRUD (Create, Read, Update, Delete) operations on a `Student` entity using Spring Data JPA (Hibernate) and H2 Database.

## ALGORITHM:
1. Start the process.
2. Create a new Spring Boot project using Spring Initializr or VS Code.
3. Add the required dependencies: **Spring Web**, **Spring Data JPA**, **H2 Database**, and **Spring Boot DevTools**.
4. Open `application.properties` and configure the H2 in-memory database connection details.
5. Enable Hibernate automatic table creation/updating using `spring.jpa.hibernate.ddl-auto=update`.
6. Create a `Student` entity class in `com.example.demo.model` and annotate it with `@Entity`.
7. Define the student fields (`id`, `name`, `department`, and `age`) and annotate `id` with `@Id` and `@GeneratedValue(strategy = GenerationType.IDENTITY)`.
8. Create a `StudentRepository` interface in `com.example.demo.repository` extending `JpaRepository<Student, Long>`.
9. Create a `StudentController` class in `com.example.demo.controller` annotated with `@RestController` and `@RequestMapping("/students")`.
10. Implement the REST API endpoints:
    - **POST** `/students` – Add a new student.
    - **GET** `/students` – Retrieve all students.
    - **GET** `/students/{id}` – Retrieve a student by ID.
    - **PUT** `/students/{id}` – Update student details.
    - **DELETE** `/students/{id}` – Delete a student by ID.
11. Run the Spring Boot application (`.\mvnw.cmd spring-boot:run`).
12. Open Postman and test all CRUD operations on `http://localhost:8080/students`.
13. Stop the application and end the process.

## Program:

```text
demo/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── DemoApplication.java
│       │       ├── controller/
│       │       │   └── StudentController.java
│       │       ├── model/
│       │       │   └── Student.java
│       │       └── repository/
│       │           └── StudentRepository.java
│       └── resources/
│           └── application.properties
└── pom.xml
```

### pom.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>4.2.0</version>
		<relativePath/>
	</parent>
	<groupId>com.example</groupId>
	<artifactId>demo</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>demo</name>
	<properties>
		<java.version>25</java.version>
	</properties>
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-devtools</artifactId>
			<scope>runtime</scope>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>com.h2database</groupId>
			<artifactId>h2</artifactId>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>org.projectlombok</groupId>
			<artifactId>lombok</artifactId>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>
	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>
</project>
```

### application.properties
```properties
spring.application.name=demo
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.h2.console.enabled=true
```

### Student.java
```java
package com.example.demo.model;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String department;
    private int age;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getDepartment() {
        return department;
    }

    public void setDepartment(String department) {
        this.department = department;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }
}
```

### StudentRepository.java
```java
package com.example.demo.repository;

import com.example.demo.model.Student;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {
}
```

### StudentController.java
```java
package com.example.demo.controller;

import com.example.demo.model.Student;
import com.example.demo.repository.StudentRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/students")
public class StudentController {

    @Autowired
    private StudentRepository studentRepository;

    // CREATE
    @PostMapping
    public Student addStudent(@RequestBody Student student) {
        return studentRepository.save(student);
    }

    // READ ALL
    @GetMapping
    public List<Student> getAllStudents() {
        return studentRepository.findAll();
    }

    // READ BY ID
    @GetMapping("/{id}")
    public Student getStudent(@PathVariable Long id) {
        return studentRepository.findById(id).orElseThrow();
    }

    // UPDATE
    @PutMapping("/{id}")
    public Student updateStudent(@PathVariable Long id, @RequestBody Student studentDetails) {
        Student student = studentRepository.findById(id).orElseThrow();
        student.setName(studentDetails.getName());
        student.setDepartment(studentDetails.getDepartment());
        student.setAge(studentDetails.getAge());
        return studentRepository.save(student);
    }

    // DELETE
    @DeleteMapping("/{id}")
    public String deleteStudent(@PathVariable Long id) {
        studentRepository.deleteById(id);
        return "Student with ID " + id + " deleted successfully!";
    }
}
```

### DemoApplication.java
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}

}
```

## Output:
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/9de27b30-ff03-4bb9-a4b5-fd3eb331bf00" />
<img width="1120" height="651" alt="image" src="https://github.com/user-attachments/assets/29fc8f08-9d63-4b30-99db-d4cc4bd76ad2" />

<img width="1131" height="818" alt="image" src="https://github.com/user-attachments/assets/4b3c816d-80a4-473c-a734-8d1b78698451" />
<img width="1583" height="812" alt="image" src="https://github.com/user-attachments/assets/407d09d1-e6b4-4398-95db-a0a01aa5f290" />

## Result:
Thus, the Student CRUD application was successfully developed using Spring Boot, Hibernate, Spring Data JPA, and H2 Database in VS Code. The Create, Read, Update, and Delete operations were implemented and tested successfully using Postman.
