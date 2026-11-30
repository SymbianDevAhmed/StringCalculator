
# 🧮 String Calculator – Java

<p align="center">
  A Java Maven application demonstrating string parsing, arithmetic operations, numeric type conversion, and basic input validation through a console-based calculator.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-26-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 26"/>
  <img src="https://img.shields.io/badge/Maven-Build_Tool-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven"/>
  <img src="https://img.shields.io/badge/Java-String_Processing-3776AB?style=for-the-badge" alt="String Processing"/>
  <img src="https://img.shields.io/badge/Interface-Console-1F4E78?style=for-the-badge" alt="Console"/>
</p>

---

## 📌 About the Project

The **String Calculator** is a Java Maven project developed to practise Java fundamentals, string manipulation, mathematical expression parsing, numeric type conversion, and conditional logic.

The application accepts a mathematical expression as a single string, identifies the arithmetic operator, extracts the two operands, converts them into numerical values, and performs the corresponding calculation.

The calculator supports four fundamental arithmetic operations, decimal numbers, space removal, and basic error handling.

The current implementation evaluates a single binary arithmetic operation per execution through a console-based interface.

---

## ✨ Key Features

- 📝 **Expression Input** — Accept mathematical expressions as a single string.
- 🔍 **Operator Detection** — Identify the arithmetic operator within the expression.
- 🔢 **Operand Extraction** — Extract the two numerical operands using string manipulation.
- 🔄 **Type Conversion** — Convert string operands into `double` values.
- ➕ **Addition** — Calculate the sum of two numbers.
- ➖ **Subtraction** — Calculate the difference between two numbers.
- ✖️ **Multiplication** — Calculate the product of two numbers.
- ➗ **Division** — Calculate the quotient of two numbers.
- 🎯 **Decimal Support** — Perform arithmetic operations using decimal values.
- 🧹 **Space Removal** — Remove ordinary spaces before processing the expression.
- 🛡️ **Division by Zero Handling** — Prevent calculations involving a zero divisor.
- 💻 **Console Interface** — Accept user input and display calculation results.

---

## 🧠 Java Concepts Applied

| Concept | Description |
|---|---|
| **Strings** | Store and process mathematical expressions entered by the user. |
| **String Manipulation** | Use `replace()`, `contains()`, `indexOf()`, and `substring()` to process expressions. |
| **Primitive Data Types** | Use `char`, `int`, and `double` to represent operators, indexes, and numerical values. |
| **Type Conversion** | Convert numerical strings into `double` values using `Double.parseDouble()`. |
| **Conditional Statements** | Use `if`, `else if`, and `else` to detect operators and validate conditions. |
| **Switch Statements** | Select and execute the appropriate arithmetic operation. |
| **Arithmetic Operators** | Apply addition, subtraction, multiplication, and division. |
| **Input Handling** | Read mathematical expressions using the `Scanner` class. |
| **Basic Validation** | Detect missing arithmetic operators and prevent division by zero. |
| **Control Flow** | Terminate execution when certain invalid conditions are encountered. |

---

## 🛠️ Technologies & Tools

<p align="center">
  <img src="https://img.shields.io/badge/IntelliJ_IDEA-IDE-000000?style=for-the-badge&logo=intellijidea&logoColor=white" alt="IntelliJ IDEA"/>
  <img src="https://img.shields.io/badge/Java-Standard_Library-5382A1?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java Standard Library"/>
  <img src="https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

The project uses Java 26, Apache Maven, and the standard Java library.

No external application dependencies or database configuration are required.

---

## 📂 Project Structure

```text
StringCalculator/
├── src/
│   └── main/java/com/mycompany/stringcalculator/
│       └── StringCalculator.java
├── .gitignore
├── pom.xml
└── README.md
```

### File Responsibilities

| File | Responsibility |
|---|---|
| [`StringCalculator.java`](src/main/java/com/mycompany/stringcalculator/StringCalculator.java) | Application entry point containing input handling, expression parsing, arithmetic operations, and result display. |
| [`pom.xml`](pom.xml) | Maven project configuration, Java compiler release, and main class definition. |
| `.gitignore` | Defines files and directories excluded from version control. |
| `README.md` | Provides project documentation and execution instructions. |

---

## 🔗 System Architecture

The application follows a sequential processing model in which an input expression is transformed into a numerical result.

```mermaid
graph TD
    A["Read Mathematical Expression"] --> B["Remove Spaces"]
    B --> C["Detect Arithmetic Operator"]
    C --> D["Extract Operands"]
    D --> E["Convert Operands to Double"]
    E --> F["Perform Arithmetic Operation"]
    F --> G["Display Result"]
```

All processing stages are currently implemented within the `main()` method of the `StringCalculator` class.

---

## ➕ Supported Operations

| Operator | Operation | Example Input | Expected Result |
|:---:|---|---|---:|
| `+` | Addition | `18+9` | 27.0 |
| `-` | Subtraction | `18-9` | 9.0 |
| `*` | Multiplication | `18*9` | 162.0 |
| `/` | Division | `18/9` | 2.0 |

### Additional Supported Inputs

| Input Format | Example | Expected Result |
|---|---|---:|
| Integer operands | `10+5` | 15.0 |
| Decimal operands | `12.5+7.5` | 20.0 |
| Expression containing spaces | `18 + 9` | 27.0 |
| Fractional result | `5/2` | 2.5 |
| Negative subtraction result | `5-10` | -5.0 |
| Zero operand | `0+10` | 10.0 |

Results are represented using Java's `double` data type.

---

## ⚙️ Core Application Logic

### 1. Expression Input

The application reads the entire mathematical expression using `Scanner.nextLine()`.

```java
Scanner input = new Scanner(System.in);

System.out.print("Enter equation: ");
String equation = input.nextLine();
```

### 2. Space Removal

Ordinary spaces are removed before processing the expression.

```java
equation = equation.replace(" ", "");
```

This allows expressions such as `18 + 9` to be processed in the same way as `18+9`.

### 3. Operator Detection

The calculator uses `contains()` and `indexOf()` to identify the operator and its position within the input string.

```java
char operator = ' ';
int index = -1;

if (equation.contains("+")) {
    operator = '+';
    index = equation.indexOf('+');

} else if (equation.contains("-")) {
    operator = '-';
    index = equation.indexOf('-');

} else if (equation.contains("*")) {
    operator = '*';
    index = equation.indexOf('*');

} else if (equation.contains("/")) {
    operator = '/';
    index = equation.indexOf('/');
}
```

The detection sequence checks addition, subtraction, multiplication, and division in that order.

This sequence identifies a single operator and does not implement mathematical operator precedence.

### 4. Operand Extraction

The expression is divided into two numerical strings using the detected operator's index.

```java
String firstNumber = equation.substring(0, index);
String secondNumber = equation.substring(index + 1);
```

For example, the expression `18+9` produces:

| Component | Value |
|---|---|
| First Operand | `18` |
| Operator | `+` |
| Operator Index | `2` |
| Second Operand | `9` |

### 5. Numeric Conversion

Both operands are converted into numerical values using `Double.parseDouble()`.

```java
double num1 = Double.parseDouble(firstNumber);
double num2 = Double.parseDouble(secondNumber);
```

Using the `double` data type allows the calculator to process decimal operands and produce fractional results.

### 6. Arithmetic Execution

A `switch` statement selects the appropriate arithmetic operation.

```java
switch (operator) {

    case '+':
        result = num1 + num2;
        break;

    case '-':
        result = num1 - num2;
        break;

    case '*':
        result = num1 * num2;
        break;

    case '/':
        if (num2 == 0) {
            System.out.println("Cannot divide by zero");
            input.close();
            return;
        }

        result = num1 / num2;
        break;
}
```

### 7. Result Display

The calculated numerical result is displayed in the console.

```java
System.out.println("Result = " + result);
```

---

## 🔄 Application Workflow

```mermaid
graph TD
    A["Start Application"] --> B["Enter Equation"]
    B --> C["Remove Spaces"]
    C --> D{"Operator Found?"}
    D -->|No| E["Display Invalid Equation"]
    D -->|Yes| F["Extract Operands"]
    F --> G["Parse Numerical Values"]
    G --> H{"Division by Zero?"}
    H -->|Yes| I["Display Division Error"]
    H -->|No| J["Calculate Result"]
    J --> K["Display Result"]
    E --> L["End Application"]
    I --> L
    K --> L
```

The application terminates after displaying a result or encountering an explicitly handled invalid condition.

Malformed numerical operands may cause an unhandled `NumberFormatException` during the parsing stage.

---

## 🔐 Input Validation & Error Handling

| Validation Rule | Current Behaviour |
|---|---|
| Missing arithmetic operator | Displays `Invalid equation`. |
| Division by zero | Displays `Cannot divide by zero`. |
| Ordinary spaces | Removes spaces before parsing. |
| Decimal operands | Supported through `Double.parseDouble()`. |
| Invalid numerical operands | May throw `NumberFormatException`. |
| Missing operands | May throw `NumberFormatException`. |
| Multiple arithmetic operations | Not supported. |
| Parentheses | Not supported. |
| Leading negative operands | Not reliably supported. |

The current implementation provides basic validation but does not include a complete mathematical expression parser or comprehensive exception handling.

---

## ▶️ How to Run

### Prerequisites

- Java Development Kit (JDK 26)
- Apache Maven
- IntelliJ IDEA or another Java-compatible IDE
- Git (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/SymbianDevAhmed/StringCalculator.git
cd StringCalculator
```

### 2. Configure the Project

1. Open the project directory in IntelliJ IDEA.
2. Import the project as a Maven project using `pom.xml`.
3. Set the Project SDK to JDK 26.
4. Reload the Maven project if required.

### 3. Run the Application

**Using IntelliJ IDEA**

1. Navigate to [`StringCalculator.java`](src/main/java/com/mycompany/stringcalculator/StringCalculator.java).
2. Run the `main()` method.
3. Enter a mathematical expression when prompted.
4. Review the calculated result in the console.

**Using the Command Line**

From the project root:

```bash
mvn clean compile
java -cp target/classes com.mycompany.stringcalculator.StringCalculator
```

The calculator processes one expression per execution.

---

## 📊 Example Output

### Addition

```text
Enter equation: 18+9
Result = 27.0
```

### Subtraction

```text
Enter equation: 18-9
Result = 9.0
```

### Multiplication

```text
Enter equation: 18*9
Result = 162.0
```

### Division

```text
Enter equation: 18/9
Result = 2.0
```

### Decimal Numbers

```text
Enter equation: 12.5+7.5
Result = 20.0
```

### Expression Containing Spaces

```text
Enter equation: 18 + 9
Result = 27.0
```

### Division by Zero

```text
Enter equation: 10/0
Cannot divide by zero
```

### Missing Operator

```text
Enter equation: 100
Invalid equation
```

---

## 🧪 Suggested Manual Test Scenarios

The following scenarios can be used to verify arithmetic operations, input processing, boundary conditions, and error handling.

| Test ID | Test Scenario | Input | Expected Result |
|---|---|---|---|
| TC-01 | Integer addition | `18+9` | `27.0` |
| TC-02 | Integer subtraction | `18-9` | `9.0` |
| TC-03 | Integer multiplication | `18*9` | `162.0` |
| TC-04 | Integer division | `18/9` | `2.0` |
| TC-05 | Decimal addition | `12.5+7.5` | `20.0` |
| TC-06 | Decimal multiplication | `2.5*4` | `10.0` |
| TC-07 | Fractional division result | `5/2` | `2.5` |
| TC-08 | Input containing spaces | `18 + 9` | `27.0` |
| TC-09 | Negative calculation result | `5-10` | `-5.0` |
| TC-10 | Addition involving zero | `0+10` | `10.0` |
| TC-11 | Multiplication by zero | `10*0` | `0.0` |
| TC-12 | Division by zero | `10/0` | Division error message |
| TC-13 | Zero divided by zero | `0/0` | Division error message |
| TC-14 | Missing operator | `100` | Invalid equation message |
| TC-15 | Empty expression | Empty input | Invalid equation message |
| TC-16 | Invalid numerical operand | `abc+5` | Graceful validation error |
| TC-17 | Missing second operand | `10+` | Graceful validation error |
| TC-18 | Leading negative operand | `-5+3` | `-2.0` |
| TC-19 | Multiple operations | `17+9/3` | `20.0` |
| TC-20 | Parenthesised expression | `(2+3)*4` | `20.0` |

### Known Behaviour & Coverage

| Test Cases | Current Implementation |
|---|---|
| TC-01 to TC-15 | Expected to behave as specified based on source code analysis. |
| TC-16 to TC-17 | Malformed operands are not handled gracefully. |
| TC-18 | Expected to work for this specific expression, but signed operands are not reliably supported. |
| TC-19 to TC-20 | Require advanced expression parsing that is not currently implemented. |

These scenarios are proposed manual checks based on the current source code and desired calculator behaviour.

They are not recorded test execution results.

---

## 📋 Project Scope

This project focuses on Java fundamentals, string manipulation, arithmetic operations, and introductory expression parsing rather than implementing a complete mathematical expression evaluation engine.

### Current Limitations

- Supports a single binary arithmetic operation per execution.
- Does not implement standard operator precedence.
- Does not support mathematical parentheses.
- Negative operands are not consistently handled.
- Malformed numerical operands may cause an unhandled exception.
- Does not validate non-finite values such as `NaN` and `Infinity`.
- Uses floating-point arithmetic, which may introduce rounding differences.
- Does not provide calculation history.
- Does not include a graphical user interface.
- Does not include an automated test suite.

---

## 🚀 Future Improvements

- [x] Support fundamental arithmetic operations.
- [x] Support decimal operands.
- [x] Remove ordinary spaces from expressions.
- [x] Handle division by zero.
- [x] Detect missing arithmetic operators.
- [ ] Implement comprehensive expression validation.
- [ ] Handle invalid numerical input using exception handling.
- [ ] Support signed numerical operands consistently.
- [ ] Support multiple arithmetic operations.
- [ ] Implement standard mathematical operator precedence.
- [ ] Support parenthesised expressions.
- [ ] Separate parsing and calculation logic into reusable methods.
- [ ] Support repeated calculations within a single execution.
- [ ] Implement automated unit tests using JUnit.

### Advanced Expression Evaluation

A future enhancement could allow the calculator to evaluate expressions containing multiple arithmetic operations while respecting the standard order of operations.

```text
Enter equation: 17+9/3
Result = 20.0
```

This example represents planned functionality and is not supported by the current implementation.

---

## 🎯 Learning Objectives

- Apply Java fundamentals to a practical calculation scenario.
- Understand string manipulation and expression parsing.
- Extract numerical operands using string indexes and substrings.
- Convert string values into numerical data types.
- Apply conditional statements and switch-based control flow.
- Implement fundamental arithmetic operations.
- Work with integer and floating-point values.
- Handle basic invalid input conditions.
- Understand the limitations of introductory expression parsing.
- Identify boundary conditions and negative test scenarios.
- Design manual test cases for arithmetic and input validation.
- Organise Java applications using the standard Maven project structure.

---

## 👨‍💻 Author

**[Ahmed Gaber](https://github.com/SymbianDevAhmed)**
