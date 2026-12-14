# Kata 1

## Description

This project is part of a series of programming exercises focused on practising Java development, using IntelliJ IDEA, and becoming familiar with Git and GitHub.

The kata consists of creating a simple Java application with two classes: `Student` and `Main`.

The `Student` class represents a student and stores two attributes: `name` and `age`. It provides methods to retrieve these values and to check whether the student is an adult.

The `Main` class creates a `Student` object, calls its methods, and displays the results in the console.

## Technologies

- Java 27
- Maven
- IntelliJ IDEA
- Git
- GitHub

## Project Structure

```text
kata1/
├── src/
│   └── main/
│       └── java/
│           └── software/
│               └── ulpgc/
│                   ├── Main.java
│                   └── Student.java
├── .gitignore
└── pom.xml
```

## Development Workflow

The exercise was repeated three times to practise the development workflow and reinforce the concepts introduced in the kata.

Git was used to manage the project history and organise development through two branches:

- `master`: contains the main version of the project.
- `develop`: used for development before merging the changes into `master`.

The project was also published on GitHub and tested by cloning the repository into another directory.

## Debugging

IntelliJ IDEA's debugger was used to understand the program's execution.

Breakpoints were placed in the `Student` constructor and the `isAdult()` method to inspect the execution flow and check how the object's attributes were used.

## Refactoring

IntelliJ IDEA's refactoring tools and keyboard shortcuts were practised to become more familiar with the IDE and improve the development workflow.

## Execution

To run the application:

1. Clone or download the repository.
2. Open the project in IntelliJ IDEA.
3. Load the Maven project.
4. Open `Main.java`.
5. Run the `main` method.

The application creates a student and prints the following information to the console:

- Student's age.
- Student's name.
- Whether the student is an adult.

## Explanatory Video

[Watch the explanatory video](https://youtu.be/ngvuqA9g240)
