# Final Project: Python Application Development

CS101 Spring 2026: Final Project

## Assigned and Due

* **Assigned**: Wednesday, 8th April 2026
* **Due**: Thursday, 30th April 2026 at 9:00 AM (Hard deadline: no extensions are possible.)
* **Presentation Date (Project Update)**: Friday, 24th April 2026 during lab

**Note*: This project makes up 20% of your final grade in the course.*

![logo](graphics/finalProject.png)

## Table of Contents
- [Final Project: Python Application Development](#final-project-python-application-development)
  - [Assigned and Due](#assigned-and-due)
  - [Table of Contents](#table-of-contents)
  - [🎯 Learning Objectives](#-learning-objectives)
  - [📚 Project Overview](#-project-overview)
    - [What You're Building](#what-youre-building)
    - [Working Individually or in Pairs](#working-individually-or-in-pairs)
  - [📋 Project Requirements](#-project-requirements)
    - [1. 📖 Documentation](#1--documentation)
    - [2. 💻 Code Implementation](#2--code-implementation)
    - [3. 🧪 Testing](#3--testing)
    - [4. 🎤 Presentation](#4--presentation)
    - [5. 📝 Reflection Document](#5--reflection-document)
  - [🎯 Assessment and Evaluation  Criteria](#-assessment-and-evaluation--criteria)
    - [Functionality (30%) (presented application, src/ directory)](#functionality-30-presented-application-src-directory)
    - [Code Quality (25%) (src/ directory)](#code-quality-25-src-directory)
    - [Documentation (20%) (writing/README.md)](#documentation-20-writingreadmemd)
    - [Testing (10%) (writing/testing.md)](#testing-10-writingtestingmd)
    - [Presentation (10%) In class](#presentation-10-in-class)
    - [Reflection (5%) (writing/reflection.md)](#reflection-5-writingreflectionmd)
  - [💡 Project Scope Guidelines](#-project-scope-guidelines)
    - [Appropriate Scope](#appropriate-scope)
    - [Too Simple](#too-simple)
    - [Too Complex](#too-complex)
    - [Running Your Program](#running-your-program)
    - [Installing Dependencies](#installing-dependencies)
  - [Deliverable](#deliverable)
  - [📤 Submission](#-submission)
    - [Code Submission](#code-submission)
  - [🎓 Academic Integrity](#-academic-integrity)
  - [Seeking Assistance](#seeking-assistance)

![--- --- --- --- --- --- --- --- ---](graphics/div_bar.png)

🚀 This is your opportunity to showcase everything you've learned in CS101 by building a complete Python application that solves a real-world problem or fulfills a specific need. In this work, you will implement, test, document, and present your chosen project.

This project represents the culmination of your work this semester and demonstrates your mastery of Python programming concepts, problem-solving abilities, and software development practices.

## 🎯 Learning Objectives

By completing this final project, you will:

* Apply core Python programming concepts to solve real-world problems
* Design and implement a complete software application from scratch
* Write clear documentation for code and user instructions
* Test and debug a complex program
* Communicate technical ideas effectively through presentation
* Demonstrate mastery of Python fundamentals including data structures (use of primitives, lists, dictionaries), control flow, functions, modules, file I/O, addition to other concepts that we have covered throughout the course.

## 📚 Project Overview

### What You're Building

You will create a Python application that should be functional, well-documented, and demonstrate the programming skills you have developed throughout the semester. You are to ensure that all instructions to execute the program with parameters, in addition to setting up a package manager, is included in the deliverable.

### Working Individually or in Pairs

You can decide if you would like to work individually or with a partner. Consider the following guidelines:

- **Individual Projects**: Complete all components independently
- **Pair Projects**: Up to two partners. Both partners must contribute equally to all aspects (code, documentation, testing, and presentation).
- ***Note**: Group projects should demonstrate approximately twice the complexity and features of individual projects.*

![--- --- --- --- --- --- --- --- ---](graphics/div_bar.png)

## 📋 Project Requirements

Your submission repository will contain a place for your final project and its files. The final project must include **all five** of the following components:

### 1. 📖 Documentation

You will be creating documentation for your project using a `writing/README.md` file. This file is to contain sections in the documentation that includes:

* Section **Project Description**
  * Clear explanation of what your application does.
  * The problem it solves or need it fulfills
  * Target users and use cases
  * If you have made a game, please describe the genre and gameplay: TODO
  
* Section **Setup and Installation Instructions**
  * How to set up the development environment using `uv`
  * List of all dependencies and how to install them with `uv`
  * Step-by-step instructions to get the application running using `uv run`
  
* Section **User Guide**
  * How to use the application
  * Description of features and functionality
  * Example usage scenarios
  * Please include screen shots of your project to help the user to understand how to use parameters. If you are creating a game, then still use screenshots to describe the game-play in your documentation.
  
* Section **Technical Documentation**
  * Overview of code structure and organization
  * Explanation of key functions and modules
  * Design decisions and rationale
  * Version numbers of libraries, Python etc as necessary to execute the code.

**Documentation should be written in clear, professional language in a README.md file in your project root.**

### 2. 💻 Code Implementation

Your Python code must demonstrate the following:

**Required Programming Concepts** (all must be included):

The following are concepts that we have covered in the course. Please incorporate each into your your project code.

* ✅ **Lists**: Use lists to store and manipulate collections of data
* ✅ **Dictionaries**: Use dictionaries for key-value data storage
* ✅ **Functions**: Implement multiple functions with clear purposes
* ✅ **Conditional Loops** (`while` loops): Use conditional iteration where appropriate
* ✅ **Range Loops** (`for` loops with `range()`): Use range-based iteration
* ✅ **File I/O**: Read from and/or write to files
* ✅ **Exception Handling**: Handle at least one type of error using `try-except`

**Code Quality Standards**:

Since your instructor will read through your code, please make it easy to follow!

* Follow Python naming conventions (snake_case for variables/functions)
* Use meaningful variable and function names
* Include docstrings for all functions
* Add inline comments to explain complex logic
* Organize code into logical sections or modules
* Keep functions focused on single tasks (good modularity)

**Best Practices**:

* No global variables (except constants)
* Proper indentation and formatting
* Use the "DRY" principle (An acronym for "Don't Repeat Yourself"). Instead of writing the same code over and over to do something, think of ways to use the same code repeatedly such as by writing functions that apply the code, or by using data structures with loops to iterate the code. This will *greatly* help you (and others!) to maintain the code more conveniently and reliably.
* Code should be clean and readable. You can use multiple files/modules if needed.

### 3. 🧪 Testing

Demonstrate that your application works correctly using manual and automated testing (Pytest, URL; [https://docs.pytest.org/en/stable/](https://docs.pytest.org/en/stable/))

* **Test Cases**: Create and document a set of test cases that validate your application's functionality. These can be manual or by using Pytest (see tutorial of recent Activity for ideas).
* **User Testing**: Perform user-level testing to ensure the application works as intended
* **Edge Cases**: Test boundary conditions and handle edge cases appropriately
* **Error Testing**: Verify that exception handling works correctly

**Testing Documentation**: Complete the `writing/testing.md` file to document your testing process. This document should explain how you tested your application. Using Pytest or manual testing, this document describes how the code has been tested to ensure that edge-case coding and exception handling has been applied where necessary in the code to prevent a crash.

For manual testing strategies, run your program with `uv run src/main.py` using different inputs, testing edge cases, and verifying your exception handling works as expected. for Pytest, individual functions and their outputs can be tested. Please use a mixture of both manual and automated testing with Pytest.

### 4. 🎤 Presentation

While the project due date is well-after the presentation date, this presentation is to allow the student with a way to introduce the work and to give peers an idea of what the project will yield.

Deliver a **5-10 minute presentation** to the class that includes:

* **Project Introduction** (1-2 min)

  * What is the project?
  * What problem does it solve?
  * Who is it for?
  
* **Live Demonstration** (3-5 min)

  * Show a working prototype of the application in action.
    * ***Note**: The application does not have to be fully completed by the presentation time, however your code should provide a strong indication of the final product.*
  * Discussion and demonstration of key features
  * Demonstration of application while handling different inputs, scenarios, and producing output.
  
* **Technical Highlights** (2-3 min)

  * Interesting coding challenges you solved
  * Creative approaches you took
  * Technologies or techniques you learned

**Note**: Your project does not need to be 100% polished or completely finished in order for you to present it. Instead, the project should be *functional* so that it can demonstrate its core features effectively.

**Presentation Tips**:

* Practice your demo beforehand to make sure that the code runs smoothly. Note: you only get one presentation time slot to demonstrate the code, please be sure that it runs well (*and as you intend it to execute*) when you present it.
* Have a backup plan if something does not work
* Be prepared to answer questions

### 5. 📝 Reflection Document

Complete the `writing/reflection.md` file with thoughtful responses about:

* Technical Implementation
* Challenges and Solutions
* Learning and Growth
* Project Evolution

![--- --- --- --- --- --- --- --- ---](graphics/div_bar.png)

## 🎯 Assessment and Evaluation  Criteria

Your project will be evaluated based on:

### Functionality (30%) (presented application, src/ directory)

* Able to verbally explain how to the code works
* Application works as intended
* Implements core features successfully
* Handles user input appropriately
* Error handling functions correctly

### Code Quality (25%) (src/ directory)

* Includes all required programming concepts
* Follows Python best practices
* Well-commented and documented
* Clean, organized, and readable

### Documentation (20%) (writing/README.md)

* Clear and comprehensive README
* Adequate setup instructions
* Good user guide
* Technical documentation present

### Testing (10%) (writing/testing.md)

* Adequate test coverage
* Edge cases considered
* Testing documented

### Presentation (10%) In class

* Clear communication
* Effective demonstration
* Appropriate length and content

### Reflection (5%) (writing/reflection.md)

* Thoughtful analysis
* Addresses all prompts
* Shows learning and growth

![--- --- --- --- --- --- --- --- ---](graphics/div_bar.png)

## 💡 Project Scope Guidelines

### Appropriate Scope

Your project should be:

* ✅ Completable within 2-3 weeks
* ✅ Challenging but achievable
* ✅ Demonstrative of multiple programming concepts
* ✅ Functional and testable

### Too Simple

Avoid projects that are:

* ❌ Just basic input/output
* ❌ Single-function programs
* ❌ Too similar to class exercises

### Too Complex

Avoid projects that require:

* ❌ Advanced libraries that you do not feel comfortable using
* ❌ Complex GUI frameworks (unless experienced)
* ❌ Machine learning or AI (unless specifically discussed)
* ❌ Web frameworks or databases (unless approved)

**When in doubt, consult with your instructor!**

![--- --- --- --- --- --- --- --- ---](graphics/div_bar.png)

### Running Your Program

You will have to have a main entry point for your application, typically `src/main.py`.

To run your Python program, use:

```bash
uv run src/main.py
```

### Installing Dependencies

To manage the dependencies of your project, you will need the file, `pyproject.toml` which can be created using `uv init pyproj`. Note, the file `README.md` is also crated here, but for this work, you will be modifying the one already provided; `writing/README.md`.

To add dependencies to your project, use the command:
```bash
uv add package-name
```

![--- --- --- --- --- --- --- --- ---](graphics/div_bar.png)

## Deliverable

Your completed project will comprise the following.

**Presentation**:

* You will present your work before the due date in class where you include a demonstration.

**Repository files**:

* Working code in `main.py`, along with any other necessary files in `src/`
* A project README document: `writing/README.md`
* A testing evaluation document: `writing/testing.md`
* A reflection document: `writing/reflection.md`
* Any data files or resources needed to run your application
* Test files or testing documentation

![--- --- --- --- --- --- --- --- ---](graphics/div_bar.png)


## 📤 Submission

### Code Submission

Commit and push your code regularly using Git:

```bash
git add -A
git commit -m "Descriptive message about your changes"
git push
```

**Important**: Please be sure to Verify your files appear correctly in your GitHub project repository after pushing!

![--- --- --- --- --- --- --- --- ---](graphics/div_bar.png)

## 🎓 Academic Integrity

* Your code must be your own work (or your pair's work)
* You may use online resources for learning, but if so, please be sure to cite them in your reflection
* Do not copy code directly from tutorials or other students
* Using AI tools like ChatGPT is allowed for learning, but you must understand and be able to explain all the code that you submit
* Cite any external libraries or code snippets used

## Seeking Assistance

Students who have questions about this project outside of class time are invited to ask them in the course's Discord channel or during instructor's or TL's office hours.
