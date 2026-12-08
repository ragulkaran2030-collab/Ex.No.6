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


# Result: The corresponding Prompt is executed successfully.
