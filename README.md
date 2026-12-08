# Ex.No.6 AI-Assisted Programming and Debugging

# Date:8-12-2026
# Register no:212225040171
1. AIM
To write and implement programs using multiple AI tools, identify and debug errors, optimize code, analyse time and space complexity, generate unit tests, and compare manual programming with AI-assisted programming.

2. AI TOOLS REQUIRED
ChatGPT – Code generation, debugging, and explanation.
Google Gemini – Alternative code generation and code review.
Python 3 – Program execution and testing.
C Compiler – Compilation and execution of C programs.
Java Compiler – Compilation and execution of Java programs.
3. EXPLANATION
AI-assisted programming uses artificial intelligence tools to generate, analyse, debug, and optimize source code. In this experiment, the same programming problem is solved using Python, C, and Java.

AI-generated solutions are compared based on correctness, code quality, efficiency, and maintainability.

Selected Application: Find the largest digit in a given positive integer.

4. PROBLEM STATEMENT
Write a program to find the largest digit in a given integer. Generate implementations in Python, C, and Java using AI tools, test the programs, identify possible bugs, optimize the code, and compare their performance and quality.

Sample Input:


text
987465
Expected Output:


text
The largest digit is 9
5. PROCEDURE
Select the programming problem.
Enter a role-based programming prompt into ChatGPT.
Generate the solution in Python, C, and Java.
Review the code using Google Gemini or another AI tool.
Identify potential bugs and correct them.
Optimize the code and analyse time and space complexity.
Generate unit test cases and execute them.
Compare manual coding and AI-assisted coding.
Record the observations and conclusion.
6. PROMPT USED
Act as an experienced software programmer and debugging engineer. Write a program to find the largest digit in a given positive integer using Python, C, and Java.

For each language:

Generate correct and readable code.
Identify possible bugs and edge cases.
Optimize the implementation.
Explain time and space complexity.
Generate at least five test cases with expected outputs.
Compare the solutions based on correctness, efficiency, readability, and maintainability.
Do not invent test execution results. Explain the expected results and mention any assumptions.

7. PROGRAM IMPLEMENTATION
A. PYTHON PROGRAM

python
def largest_digit(n):
    n = abs(n)
    largest = 0

    while n > 0:
        digit = n % 10

        if digit > largest:
            largest = digit

        n //= 10

    return largest


num = int(input())
print("The largest digit is", largest_digit(num))
Sample Output:


text
987465
The largest digit is 9
B. C PROGRAM

c
#include <stdio.h>

int main(void) {
    long long n;
    int digit, largest = 0;

    scanf("%lld", &n);

    if (n < 0)
        n = -n;

    while (n > 0) {
        digit = n % 10;

        if (digit > largest)
            largest = digit;

        n /= 10;
    }

    printf("The largest digit is %d\n", largest);

    return 0;
}
Sample Output:


text
987465
The largest digit is 9
Note: This basic C implementation assumes the input is within a range that can be safely negated by long long. The minimum representable long long value requires special handling.

C. JAVA PROGRAM

java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        long n = sc.nextLong();
        n = Math.abs(n);

        int largest = 0;

        while (n > 0) {
            int digit = (int) (n % 10);

            if (digit > largest) {
                largest = digit;
            }

            n /= 10;
        }

        System.out.println("The largest digit is " + largest);
        sc.close();
    }
}
Sample Output:


text
987465
The largest digit is 9
8. BUG IDENTIFICATION AND DEBUGGING
Consider the following incorrect Python code:


python
n = 987465
largest = 0

while n > 0:
    digit = n % 10
    largest = digit
    n //= 10

print(largest)
Bug:

The statement largest = digit replaces the current largest digit during every iteration instead of comparing the digits.

Corrected Statement:


python
if digit > largest:
    largest = digit
The corrected program compares each digit with the largest digit found so far.

For the input 987465, the correct output is 9.

Other potential issues include handling zero, negative inputs, invalid input, and numeric overflow in languages with fixed-width integer types.

9. CODE OPTIMIZATION
The optimized approach processes each digit once using the modulo and integer division operators.

% 10 extracts the last digit.
// 10 in Python, or integer division in C and Java, removes the last digit.
A comparison updates the maximum digit.
This approach avoids converting the number into a string or storing digits in an array.
10. TIME AND SPACE COMPLEXITY
Let d represent the number of digits in the input integer.


Language	Time Complexity	Auxiliary Space
Python	O(d)	O(1)
C	O(d)	O(1)
Java	O(d)	O(1)
All three implementations process each digit once and use a constant number of variables.

11. UNIT TESTING

Test Case	Input	Expected Output
1	987465	9
2	12345	5
3	1111	1
4	90807	9
5	0	0
6	56789	9
These are expected results derived from the algorithm. They should be confirmed by executing the programs.

The implementations support zero. Python and Java handle negative inputs by taking the absolute value, subject to Java's minimum long edge case.

12. COMPARISON OF AI TOOLS

Evaluation Criterion	ChatGPT	Google Gemini
Code Generation	Generates implementations in multiple languages	Can generate alternative implementations
Bug Detection	Can identify logic errors and edge cases	Can review logic and suggest corrections
Optimization	Explains efficient algorithms	Can suggest alternative approaches
Complexity Analysis	Explains time and space complexity	Can provide complexity analysis
Unit Testing	Can generate test cases	Can generate test cases
Observation:

This is a qualitative comparison of the tools' capabilities, not a measured head-to-head benchmark. Both tools may produce incorrect code, so their outputs must be compiled, executed, and verified.

13. MANUAL CODING VS AI-ASSISTED CODING

Factor	Manual Coding	AI-Assisted Coding
Coding Speed	Depends on experience	Often faster for routine tasks
Debugging	Requires manual investigation	AI can suggest likely errors
Learning	Builds independent problem-solving skills	Provides explanations and examples
Accuracy	Depends on programmer skill	Requires independent verification
Code Optimization	Requires algorithm knowledge	Can suggest optimization ideas
Testing	Tests must be designed manually	Can generate test cases quickly
14. CODE QUALITY ANALYSIS
The three implementations use simple loops, clear variable names, and constant auxiliary space. Their basic algorithm is efficient for finding the largest digit.

However, the C and Java implementations have fixed-width integer limits, and robust applications should validate input and handle extreme values safely.

AI-generated code is useful as a starting point, but compilation, testing, and manual review are necessary before deployment.

15. CONCLUSION
AI-assisted programming helps developers generate code in multiple languages, identify logical errors, improve implementations, analyse complexity, and create unit tests.

Comparing AI-assisted and manual coding shows that AI can reduce routine development effort, while human verification remains essential for correctness and reliability.

16. RESULT
The experiment was completed by developing Python, C, and Java programs to find the largest digit in a number, analysing potential bugs, optimizing the algorithm, studying time and space complexity, and preparing unit tests.

The comparison demonstrated the usefulness of AI tools in programming and debugging.

இதுதான் final copy-paste format. மேலே உள்ள content-ஐ அப்படியே Word-ல் paste செய்து record work-க்கு பயன்படுத்தலாம்.


ithu na full va github paste pannu da

சரி da! 😎 GitHub-ல் நேரடியாக paste பண்ணக்கூடிய முழு README.md Markdown format கீழே கொடுத்திருக்கேன்.

Writing


AI-Assisted Programming Using Multiple AI Tools
1. AIM
To write and implement programs using multiple AI tools, identify and debug errors, optimize code, analyse time and space complexity, generate unit tests, and compare manual programming with AI-assisted programming.

2. AI TOOLS REQUIRED
ChatGPT – Code generation, debugging, and explanation.
Google Gemini – Alternative code generation and code review.
Python 3 – Program execution and testing.
C Compiler – Compilation and execution of C programs.
Java Compiler – Compilation and execution of Java programs.
3. EXPLANATION
AI-assisted programming uses artificial intelligence tools to generate, analyse, debug, and optimize source code.

In this experiment, the same programming problem is solved using Python, C, and Java. AI-generated solutions are compared based on correctness, code quality, efficiency, and maintainability.

Selected Application: Find the largest digit in a given positive integer.

4. PROBLEM STATEMENT
Write a program to find the largest digit in a given integer. Generate implementations in Python, C, and Java using AI tools, test the programs, identify possible bugs, optimize the code, and compare their performance and quality.

Sample Input:


text
987465
Expected Output:


text
The largest digit is 9
5. PROCEDURE
Select the programming problem.
Enter a role-based programming prompt into ChatGPT.
Generate the solution in Python, C, and Java.
Review the code using Google Gemini or another AI tool.
Identify potential bugs and correct them.
Optimize the code and analyse time and space complexity.
Generate unit test cases and execute them.
Compare manual coding and AI-assisted coding.
Record the observations and conclusion.
6. PROMPT USED

text
Act as an experienced software programmer and debugging engineer.
Write a program to find the largest digit in a given positive integer
using Python, C, and Java.

For each language:

1. Generate correct and readable code.
2. Identify possible bugs and edge cases.
3. Optimize the implementation.
4. Explain time and space complexity.
5. Generate at least five test cases with expected outputs.
6. Compare the solutions based on correctness, efficiency,
   readability, and maintainability.

Do not invent test execution results. Explain the expected
results and mention any assumptions.
7. PROGRAM IMPLEMENTATION
A. Python Program

python
def largest_digit(n):
    n = abs(n)
    largest = 0

    while n > 0:
        digit = n % 10

        if digit > largest:
            largest = digit

        n //= 10

    return largest


num = int(input())
print("The largest digit is", largest_digit(num))
Sample Output:


text
987465
The largest digit is 9
B. C Program

c
#include <stdio.h>

int main(void) {
    long long n;
    int digit, largest = 0;

    scanf("%lld", &n);

    if (n < 0)
        n = -n;

    while (n > 0) {
        digit = n % 10;

        if (digit > largest)
            largest = digit;

        n /= 10;
    }

    printf("The largest digit is %d\n", largest);

    return 0;
}
Sample Output:


text
987465
The largest digit is 9
Note: This basic C implementation assumes the input is within a range that can be safely negated by long long. The minimum representable long long value requires special handling.

C. Java Program

java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        long n = sc.nextLong();
        n = Math.abs(n);

        int largest = 0;

        while (n > 0) {
            int digit = (int) (n % 10);

            if (digit > largest) {
                largest = digit;
            }

            n /= 10;
        }

        System.out.println("The largest digit is " + largest);
        sc.close();
    }
}
Sample Output:


text
987465
The largest digit is 9
8. BUG IDENTIFICATION AND DEBUGGING
Consider the following incorrect Python code:


python
n = 987465
largest = 0

while n > 0:
    digit = n % 10
    largest = digit
    n //= 10

print(largest)
Bug:

The statement largest = digit replaces the current largest digit during every iteration instead of comparing the digits.

Corrected Statement:


python
if digit > largest:
    largest = digit
The corrected program compares each digit with the largest digit found so far.

For the input 987465, the correct output is 9.

Other potential issues include handling zero, negative inputs, invalid input, and numeric overflow in languages with fixed-width integer types.

9. CODE OPTIMIZATION
The optimized approach processes each digit once using the modulo and integer division operators.

% 10 extracts the last digit.
// 10 in Python, or integer division in C and Java, removes the last digit.
A comparison updates the maximum digit.
This approach avoids converting the number into a string or storing digits in an array.
10. TIME AND SPACE COMPLEXITY
Let d represent the number of digits in the input integer.


Language	Time Complexity	Auxiliary Space
Python	O(d)	O(1)
C	O(d)	O(1)
Java	O(d)	O(1)
All three implementations process each digit once and use a constant number of variables.

11. UNIT TESTING

Test Case	Input	Expected Output
1	987465	9
2	12345	5
3	1111	1
4	90807	9
5	0	0
6	56789	9
These are expected results derived from the algorithm. They should be confirmed by executing the programs.

The implementations support zero. Python and Java handle negative inputs by taking the absolute value, subject to Java's minimum long edge case.

12. COMPARISON OF AI TOOLS

Evaluation Criterion	ChatGPT	Google Gemini
Code Generation	Generates implementations in multiple languages	Can generate alternative implementations
Bug Detection	Can identify logic errors and edge cases	Can review logic and suggest corrections
Optimization	Explains efficient algorithms	Can suggest alternative approaches
Complexity Analysis	Explains time and space complexity	Can provide complexity analysis
Unit Testing	Can generate test cases	Can generate test cases
Observation:

This is a qualitative comparison of the tools' capabilities, not a measured head-to-head benchmark. Both tools may produce incorrect code, so their outputs must be compiled, executed, and verified.

13. MANUAL CODING VS AI-ASSISTED CODING

Factor	Manual Coding	AI-Assisted Coding
Coding Speed	Depends on experience	Often faster for routine tasks
Debugging	Requires manual investigation	AI can suggest likely errors
Learning	Builds independent problem-solving skills	Provides explanations and examples
Accuracy	Depends on programmer skill	Requires independent verification
Code Optimization	Requires algorithm knowledge	Can suggest optimization ideas
Testing	Tests must be designed manually	Can generate test cases quickly
14. CODE QUALITY ANALYSIS
The three implementations use simple loops, clear variable names, and constant auxiliary space. Their basic algorithm is efficient for finding the largest digit.

However, the C and Java implementations have fixed-width integer limits, and robust applications should validate input and handle extreme values safely.

AI-generated code is useful as a starting point, but compilation, testing, and manual review are necessary before deployment.

15. CONCLUSION
AI-assisted programming helps developers generate code in multiple languages, identify logical errors, improve implementations, analyse complexity, and create unit tests.

Comparing AI-assisted and manual coding shows that AI can reduce routine development effort, while human verification remains essential for correctness and reliability.

16. RESULT
The experiment was completed by developing Python, C, and Java programs to find the largest digit in a number, analysing potential bugs, optimizing the algorithm, studying time and space complexity, and preparing unit tests.

The comparison demonstrated the usefulness of AI tools in programming and debugging.



# Result: The corresponding Prompt is executed successfully.
