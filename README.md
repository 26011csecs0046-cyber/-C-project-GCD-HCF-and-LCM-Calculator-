GCD and LCM Calculator in C
📌 Project Description

This project is a simple C program that calculates the Greatest Common Divisor (GCD) and Least Common Multiple (LCM) of two positive integers using the Euclidean Algorithm.

The program takes two positive integers as input, calculates their GCD using a loop, and then calculates their LCM using the formula:

GCD: Calculated using the Euclidean Algorithm.
LCM: (a / gcd) * b

The program also checks whether both input numbers are positive. If the user enters zero or a negative number, it displays an error message.

This program is implemented using only the main() function without any user-defined functions.

🛠️ Technologies Used
C Programming Language
GCC Compiler
Euclidean Algorithm
💻 How to Compile and Run
Step 1: Clone the Repository
bash
git clone YOUR_REPOSITORY_URL

Step 2: Navigate to the Project Folder
bash
cd YOUR_REPOSITORY_NAME

Step 3: Compile the C Program

If you are using GCC, run:

bash
gcc gcd_lcm.c -o gcd_lcm

Step 4: Run the Program

For Windows:

bash
gcd_lcm.exe


For Linux / macOS:

bash
./gcd_lcm

📥 Sample Input
text
Enter two positive integers: 24 36

📤 Sample Output
text
GCD = 12
LCM = 72

⚙️ How It Works
The program accepts two positive integers, a and b.
It copies the values of a and b into x and y.
It uses the Euclidean Algorithm to calculate the GCD:
Calculate the remainder using rem = x % y.
Assign x = y.
Assign y = rem.
Repeat until y becomes zero.
The final value of x is the GCD.
The LCM is calculated using (a / gcd) * b.
Finally, both GCD and LCM are displayed.
📚 Formula Used

GCD: Euclidean Algorithm

LCM:

text
LCM = (a / GCD) * b

⏱️ Time Complexity
Time Complexity: O(log(min(a, b)))
Space Complexity: O(1)
🎯 Learning Outcomes
Understanding the Euclidean Algorithm.
Learning how to use while loops in C.
Understanding the use of the modulo (%) operator.
Learning how to calculate GCD and LCM.
Practicing input validation and basic C programming.
👨‍💻 Author

Created as a beginner-friendly C programming project.
