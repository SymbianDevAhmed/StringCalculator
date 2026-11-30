# 🧮 Java String Calculator

> A Java-based String Calculator project that parses mathematical expressions entered as a single string and performs the requested arithmetic operation.

---

## 🧪 Try these inputs

| Input | Console result |
|---|---|
| `18+9` | `Result = 27.0` |
| `10 - 3` | `Result = 7.0` |
| `2.5 * 4` | `Result = 10.0` |
| `9 / 2` | `Result = 4.5` |
| `8/0` | `Cannot divide by zero` |
| `42` | `Invalid equation` |

The parser removes ordinary spaces and uses `double` values. Enter one operation between two operands. Malformed operands or chained expressions can throw a number-format exception. The parser treats a leading minus as an operator in some inputs, so signed operands are only partially supported.

---

## 📌 Project Overview

The system accepts a mathematical expression such as `18+9`, identifies the operator and operands, performs the calculation, and displays the result.

It allows the system to:

- Read a mathematical expression as a String.
- Detect the arithmetic operator.
- Extract the two operands.
- Convert the operands from String to numeric values.
- Perform the requested arithmetic operation.
- Display the calculated result.

---

## ✨ Features

- 📝 Read mathematical expressions as Strings.
- 🔍 Detect arithmetic operators.
- 🔢 Extract and convert operands.
- ➕ Perform addition.
- ➖ Perform subtraction.
- ✖️ Perform multiplication.
- ➗ Perform division.
- 📊 Display the calculated result.

---

## ➕ Supported Operations

| Operator | Description |
|----------|-------------|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |

---

## 🧠 Java Concepts Demonstrated

- Strings
- Variables
- Conditional Statements
- Arithmetic Operators
- Type Conversion
- Methods
- Object-Oriented Programming concepts where applicable

---

## 🛠️ Technologies Used

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ%20IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 🏗️ Project Structure

The project is a Java Maven project:

```text
StringCalculator/
├── src/
│   └── main/
│       └── java/
│           └── ...
├── pom.xml
├── README.md
└── .gitignore
```

---

## 💡 Example

**Input:**

```text
Enter equation: 18+9
```

**Output:**

```text
Result = 27.0
```

---

## ▶️ How to Run

1. Clone or download the repository.
2. Open the project in IntelliJ IDEA.
3. Configure Maven with JDK 26.
4. Open [`StringCalculator.java`](src/main/java/com/mycompany/stringcalculator/StringCalculator.java).
5. Run the `main()` method.
6. Enter a mathematical expression when prompted.
7. The calculated result will be displayed in the console.

---

## 🎯 Learning Objective

The purpose of this project is to strengthen practical understanding of Java fundamentals by building a simple String-based calculator.

The project provides practical experience with:

- Working with Strings.
- Parsing mathematical expressions.
- Using conditional statements.
- Applying arithmetic operators.
- Converting String values to numeric values.
- Creating and using methods.
- Working with Maven projects.

---

## 👨‍💻 Developer

**[Ahmed Gaber](https://github.com/SymbianDevAhmed)**
