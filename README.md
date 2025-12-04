# Java Code Coverage Demo

## Project Structure

```
HIICodeCoverageDemo/
├── src/                    # Java source files
│   ├── Calculator.java     # Sample calculator class
│   └── StringUtils.java    # Sample string utilities class
├── tests/                  # JUnit test files
│   ├── CalculatorTest.java # Tests for Calculator
│   └── StringUtilsTest.java # Tests for StringUtils
├── pom.xml                 # Maven configuration with JaCoCo
├── codecoverage            # Shell script to run coverage analysis
└── README.md               # This file
```

## Prerequisites

- Java 11 or higher
- Maven 3.6 or higher

### Installing Maven

**macOS:**
```bash
brew install maven
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get install maven
```

**Windows:**
Download from https://maven.apache.org/download.cgi

## Usage

### Running Code Coverage

Simply execute the codecoverage script:

```bash
./codecoverage
```

This script will:
1. Clean any previous builds
2. Compile the source code
3. Compile the test code
4. Run all tests with JaCoCo coverage agent
5. Generate coverage reports in multiple formats
6. Display a detailed coverage report directly in your terminal

### Manual Maven Commands

You can also run Maven commands directly:

```bash
# Run tests with coverage
mvn clean test

# Generate coverage report
mvn jacoco:report

# Check coverage thresholds
mvn jacoco:check
```

## Coverage Report Terminal Output

The script displays coverage information with:
- **Color-coded progress bars:**
  - Green bars (≥80% coverage) - Excellent coverage
  - Yellow bars (≥50% coverage) - Moderate coverage
  - Red bars (<50% coverage) - Needs improvement

- **Per-class coverage breakdown** showing:
  - Instructions coverage
  - Lines coverage
  - Branches coverage
  - Uncovered line ranges (e.g., "Lines 29-30,32")

- **Overall package summary** showing:
  - Instructions coverage (aggregated)
  - Lines coverage (aggregated)
  - Methods coverage (how many methods were tested)
  - Branches coverage (aggregated)

**Example output:**
```
Class Coverage:

StringUtils
  Instructions: ███████████████████████████████░░░░░░░░░  79% (66/83)
  Lines:        █████████████████████████████████░░░░░░░  84% (16/19)
  Branches:     ████████████████████████████░░░░░░░░░░░░  71% (10/14)
  Uncovered:    Lines 35-36,38

Calculator
  Instructions: ██████████████████████████░░░░░░░░░░░░░░  66% (34/51)
  Lines:        ████████████████████████████░░░░░░░░░░░░  72% (8/11)
  Branches:     ██████████████████████████░░░░░░░░░░░░░░  66% (4/6)
  Uncovered:    Lines 29-30,32

Overall Package Coverage:

  Instructions: █████████████████████████████░░░░░░░░░░░  74% (100/134)
  Lines:        ████████████████████████████████░░░░░░░░  80% (24/30)
  Methods:      █████████████████████████████████░░░░░░░  83% (10/12)
  Branches:     ████████████████████████████░░░░░░░░░░░░  70% (14/20)
```

## About the Demo

### Source Files

**Calculator.java** - Contains basic arithmetic operations:
- `add()` - Addition
- `subtract()` - Subtraction
- `multiply()` - Multiplication
- `divide()` - Division with error handling
- `isEven()` - Check if number is even
- `fibonacci()` - Calculate Fibonacci number (NOT tested)

**StringUtils.java** - Contains string manipulation methods:
- `reverse()` - Reverse a string
- `isPalindrome()` - Check if string is palindrome
- `countVowels()` - Count vowels in string
- `capitalize()` - Capitalize first letter (NOT tested)

### Intentional Coverage Gaps

Some methods are intentionally left untested to demonstrate what incomplete coverage looks like:
- `Calculator.fibonacci()` - No tests
- `StringUtils.capitalize()` - No tests

The coverage report will highlight these gaps, showing you which code paths need additional testing.

## Understanding Coverage Metrics

The coverage report shows three main metrics. Here's what each one means:

### Instructions (Bytecode Coverage)
**Most granular metric** - tracks coverage at the JVM bytecode level.

When Java compiles your code, each source line becomes multiple bytecode instructions. This metric tracks which individual instructions were executed.

**Example:**
```java
int result = a + b * c;
// Compiles to ~6 bytecode instructions:
// 1. load 'a'  2. load 'b'  3. load 'c'
// 4. multiply  5. add  6. store to 'result'
```

**Why it matters:** Most precise coverage metric - shows exactly what code executed.

### Lines (Source Code Coverage)
**Most intuitive metric** - tracks which source code lines were executed at least once.

If any bytecode instruction from a line runs, the line counts as covered.

**Example:**
```java
System.out.println("Hello");  // Covered if executed once
int x = 5;                    // Covered if executed once
```

**Why it matters:** Directly maps to the code you write - easiest to understand and act on.

### Branches (Decision Coverage)
**Most important for quality** - tracks whether all paths through conditional statements were tested.

For every `if`, `switch`, `while`, etc., did tests execute both the TRUE and FALSE paths?

**Examples:**

**Fully covered (100% branch coverage):**
```java
if (x > 0) {
    doSomething();  // ✓ Tested with x > 0
} else {
    doOther();      // ✓ Tested with x <= 0
}
// Both branches executed = 100% branch coverage
```

**Partially covered (50% branch coverage):**
```java
if (x > 0) {
    doSomething();  // ✓ Tested with x > 0
} else {
    doOther();      // ✗ NEVER tested with x <= 0
}
// Only one branch = 50% branch coverage
```

**Why it matters:** Ensures edge cases are tested - prevents bugs hiding in untested code paths.

### Methods (Method Coverage)
**Tracks how many methods were executed** - shows what percentage of your methods have been called by tests.

A method is considered covered if it was invoked at least once during testing, regardless of how thoroughly its internal code was tested.

**Example:**
```java
public class Calculator {
    public int add(int a, int b) { return a + b; }      // ✓ Called by tests
    public int subtract(int a, int b) { return a - b; } // ✓ Called by tests
    public int fibonacci(int n) { /* ... */ }           // ✗ NEVER called
}
// Method coverage: 66% (2 out of 3 methods)
```

**Why it matters:** Quickly identifies entire methods that have zero test coverage - low-hanging fruit for improving tests.

**Note:** High method coverage doesn't guarantee quality - a method might be called but not thoroughly tested. Use in combination with line and branch coverage.

**Pro tip:** Branch coverage is often the most important because it catches bugs hiding in untested `if/else` paths!

## Customizing Coverage Thresholds

Edit `pom.xml` to adjust the minimum coverage requirements. Currently set to 50% line coverage:

```xml
<limit>
    <counter>LINE</counter>
    <value>COVEREDRATIO</value>
    <minimum>0.50</minimum>
</limit>
```

## Technologies Used

- **Java 11** - Programming language
- **JUnit 5** - Testing framework
- **Maven** - Build and dependency management
- **JaCoCo** - Java code coverage library
