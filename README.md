
# Ex.No.7 – AI-Assisted Programming and Debugging


**Register No:** 212224230274

## Aim

To generate and implement Python, C, and Java programs using AI tools. To identify bugs, optimize code, explain time and space complexity, generate unit test cases, and compare manual coding with AI-assisted coding.

## AI Tools Required

- ChatGPT
- Google Gemini
- GitHub Copilot

## Explanation

AI-assisted programming helps developers write, debug, and optimize programs using Artificial Intelligence tools. In this experiment, the Persona Pattern is used by assigning the role of an experienced programmer to different AI tools.

The selected application is a Student Grade Calculator. It accepts student marks, calculates the average, assigns a grade, and displays the result.

The same programming task is implemented using Python, C, and Java with the assistance of AI tools. The generated programs are compared based on correctness, readability, debugging, optimization, and execution efficiency.

## Procedure

1. Select a programming problem related to Student Grade Calculation.
2. Assign the role of an experienced programmer to multiple AI tools.
3. Generate Python code using ChatGPT.
4. Generate C code using Google Gemini.
5. Generate Java code using GitHub Copilot.
6. Execute the programs and compare their outputs.
7. Identify bugs and correct coding errors.
8. Optimize the code for better performance.
9. Analyze time and space complexity.
10. Generate unit test cases.
11. Compare manual coding with AI-assisted coding.
12. Analyze the overall code quality.

## Prompt Used

### ChatGPT Prompt

Act as an experienced Python programmer. Develop a Student Grade Calculator using Python. Accept student marks, calculate the average, assign grades, and display the result. Identify possible bugs and write clean and efficient code.

### Google Gemini Prompt

Act as a professional C programmer. Develop a Student Grade Calculator using C. Accept student marks, calculate the average, assign grades, and display the result. Identify errors, optimize the program, explain time and space complexity, and generate unit test cases.

### GitHub Copilot Prompt

Act as an experienced Java developer. Create a Student Grade Calculator using Java. Accept student marks, calculate the average, assign grades, and display the result. Include input validation, debugging, code optimization, complexity analysis, and unit testing.

## Program

### 1. Python Program

```python
def calculate_grade(marks):
    if not marks:
        print("No marks available")
        return

    average = sum(marks) / len(marks)

    if average >= 90:
        grade = "A+"
    elif average >= 80:
        grade = "A"
    elif average >= 70:
        grade = "B"
    elif average >= 60:
        grade = "C"
    else:
        grade = "D"

    print("Average:", round(average, 2))
    print("Grade:", grade)


marks = list(map(int, input("Enter marks: ").split()))
calculate_grade(marks)
```

### 2. C Program

```c
#include <stdio.h>

int main() {
    int n, i, mark, total = 0;
    float average;

    printf("Enter number of subjects: ");
    scanf("%d", &n);

    if (n <= 0) {
        printf("Invalid input");
        return 0;
    }

    for (i = 0; i < n; i++) {
        printf("Enter mark: ");
        scanf("%d", &mark);

        if (mark < 0 || mark > 100) {
            printf("Invalid mark");
            return 0;
        }

        total += mark;
    }

    average = (float)total / n;

    printf("Average: %.2f\n", average);

    if (average >= 90)
        printf("Grade: A+");
    else if (average >= 80)
        printf("Grade: A");
    else if (average >= 70)
        printf("Grade: B");
    else if (average >= 60)
        printf("Grade: C");
    else
        printf("Grade: D");

    return 0;
}
```

### 3. Java Program

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of subjects: ");
        int n = sc.nextInt();

        if (n <= 0) {
            System.out.println("Invalid input");
            return;
        }

        int total = 0;

        for (int i = 0; i < n; i++) {
            System.out.print("Enter mark: ");
            int mark = sc.nextInt();

            if (mark < 0 || mark > 100) {
                System.out.println("Invalid mark");
                return;
            }

            total += mark;
        }

        double average = (double) total / n;

        System.out.println("Average: " + average);

        if (average >= 90)
            System.out.println("Grade: A+");
        else if (average >= 80)
            System.out.println("Grade: A");
        else if (average >= 70)
            System.out.println("Grade: B");
        else if (average >= 60)
            System.out.println("Grade: C");
        else
            System.out.println("Grade: D");

        sc.close();
    }
}
```

## Sample Output

**Input:**

```text
Enter marks: 85 90 80 95 90
```

**Python Output:**

```text
Average: 88.0
Grade: A
```

**C Output:**

```text
Average: 88.00
Grade: A
```

**Java Output:**

```text
Average: 88.0
Grade: A
```

## Bug Identification and Optimization

- Checked whether the marks list is empty.
- Added input validation to prevent invalid marks.
- Used loops to process multiple subject marks.
- Used conditional statements to assign grades correctly.
- Used built-in functions such as `sum()` and `len()` in Python.
- Optimized the code by calculating the total in a single iteration.
- Improved code readability and maintainability.

## Time and Space Complexity

**Time Complexity: O(n)**

The program processes each subject mark once to calculate the total and average. Therefore, the time complexity is O(n).

**Space Complexity:**

- Python: O(n), because marks are stored in a list.
- C: O(1), because only variables are used.
- Java: O(1), because only variables are used.

## Unit Testing

| Test Case | Input Marks | Expected Average | Expected Grade |
|---|---|---|---|
| 1 | 90, 95, 85 | 90.00 | A+ |
| 2 | 80, 85, 75 | 80.00 | A |
| 3 | 70, 75, 72 | 72.33 | B |
| 4 | 60, 65, 62 | 62.33 | C |
| 5 | 45, 50, 55 | 50.00 | D |
| 6 | Empty input | No marks | No marks available |

## Comparison of AI Tools

| Criteria | ChatGPT | Google Gemini | GitHub Copilot |
|---|---|---|---|
| Code Generation | Generates Python code | Generates C code | Generates Java code |
| Readability | Easy to understand | Easy to understand | Easy to understand |
| Debugging | Identifies errors | Suggests corrections | Helps fix errors |
| Optimization | Suggests improvements | Improves performance | Suggests efficient code |
| Unit Testing | Generates test cases | Generates test cases | Generates test cases |

## Manual Coding vs AI-Assisted Coding

| Manual Coding | AI-Assisted Coding |
|---|---|
| Requires more time | Saves development time |
| Errors are identified manually | AI helps identify errors |
| Optimization is done manually | AI suggests improvements |
| Test cases are written manually | AI generates test cases |
| Requires programming knowledge | Helps beginners understand code |

## Code Quality Analysis

The generated programs were analyzed based on correctness, readability, reusability, efficiency, and maintainability.

Python provides simple and readable syntax. C provides efficient execution with low memory usage. Java provides object-oriented programming features and platform independence.

AI tools helped generate programs, identify possible errors, suggest improvements, explain complexity, and create unit test cases.

## Conclusion

AI-assisted programming helps developers generate programs in different programming languages, reduce coding time, identify bugs, optimize code, and improve software quality. Comparing manual coding with AI-assisted coding helps learners understand the advantages of AI tools in software development.

## Result

Thus, Python, C, and Java programs were successfully generated and implemented with the assistance of AI tools. Bugs were identified, code was optimized, time and space complexity were analyzed, unit test cases were generated, and manual coding was compared with AI-assisted coding.
