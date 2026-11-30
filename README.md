# 🧮 String Calculator – Java

<p align="center">
  A Java console calculator that reads an expression and evaluates one arithmetic operation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-26-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 26"/>
  <img src="https://img.shields.io/badge/Maven-Build_Tool-C71A36?style=for-the-badge" alt="Maven Build_Tool"/>
  <img src="https://img.shields.io/badge/Console-Java_Application-3776AB?style=for-the-badge" alt="Console Java_Application"/>
</p>

---

## 📌 About the Project

The system accepts a mathematical expression such as `18+9`, identifies the operator and operands, performs the calculation, and displays the result.

It allows the system to:

- Read a mathematical expression as a String.
- Detect the arithmetic operator.
- Extract the two operands.
- Convert the operands from String to numeric values.
- Perform the requested arithmetic operation.
- Display the calculated result.

---

## ✨ Key Features

- 📋 Parse addition, subtraction, multiplication, and division.
- ⚙️ Accept decimal operands and ordinary spaces.
- 📊 Display a message for division by zero.

---

## 🚀 First demo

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

## 🧠 Java Concepts Applied

- Strings
- Variables
- Conditional Statements
- Arithmetic Operators
- Type Conversion
- Methods
- Object-Oriented Programming concepts where applicable

---

## 🛠️ Technologies & Tools

<p align="center">
  <img src="https://img.shields.io/badge/Maven-Build_Tool-C71A36?style=for-the-badge" alt="Maven Build_Tool"/>
  <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/>
</p>

Maven compiles the Java sources.

---

## 📂 Project Structure

```text
StringCalculator/
├── src/main/java/com/mycompany/stringcalculator/
│   └── StringCalculator.java
├── pom.xml
└── README.md
```

---

## ▶️ How to Run

### Prerequisites

- JDK 26
- Maven

### Run from the terminal

```bash
git clone https://github.com/SymbianDevAhmed/StringCalculator.git
cd StringCalculator
mvn compile
java -cp target/classes com.mycompany.stringcalculator.StringCalculator
```

In a Java IDE, open `pom.xml` and run [`com.mycompany.stringcalculator.StringCalculator`](src/main/java/com/mycompany/stringcalculator/StringCalculator.java).

---

## 🎯 Learning Objectives

- Practise string parsing, numeric conversion, branching, and arithmetic.

---

## 👨‍💻 Developer

**[Ahmed Gaber](https://github.com/SymbianDevAhmed)**
