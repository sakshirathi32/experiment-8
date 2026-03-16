Aim:
To study and implement looping constructs in Python using while loops to perform repetitive operations such as numerical calculations, sequence generation, string processing, and searching tasks.

Theory:
Loops in Python allow a block of code to be executed repeatedly as long as a specified condition remains true. The while loop is a condition-controlled loop in which the number of iterations depends on the evaluation of a logical condition. It is particularly useful when the number of repetitions is not predetermined.

The working of a while loop involves initializing a control variable, checking a condition, executing a set of statements, and updating the control variable until the condition becomes false. Control statements such as break and continue can be used to modify the normal flow of loop execution. While loops are commonly used in problems such as factorial calculation, Fibonacci series generation, reversing numbers, palindrome checking, counting digits, searching elements in lists, and filtering numbers based on conditions.

Algorithm 1: Display Numbers from 1 to 5 Using For Loop

Start

Initialize a for loop to iterate from 1 to 5 using range().

Print the value of the loop variable during each iteration.

Continue until all values in the range are completed.

Stop

Algorithm 2: Print Odd Numbers from 1 to 10 Using For Loop

Start

Initialize a for loop using range(1, 10, 2).

Display the value of the loop variable in each iteration.

Repeat until the loop completes all values in the range.

Stop

Algorithm 3: Print Even Numbers from 1 to 10 Using For Loop

Start

Initialize a for loop using range(2, 10, 2).

Display the value of the loop variable in each iteration.

Repeat until all values in the range are completed.

Stop

Algorithm 4: Find the Sum of First N Natural Numbers Using For Loop

Start

Input a number n from the user.

Initialize a variable total = 0.

Initialize a for loop from 1 to n.

Add the current loop variable to total.

Repeat until the loop ends.

Display the value stored in total.

Stop

Algorithm 5: Display Elements of a 3×3 Matrix Using Nested For Loops

Start

Create a 3×3 matrix with elements arranged in rows and columns.

Initialize an outer loop to iterate through rows (0 to 2).

Inside it, initialize an inner loop to iterate through columns (0 to 2).

Display the element at position A[i][j].

Repeat the inner loop for all columns in a row.

Move to the next line after completing each row.

Repeat until all rows are displayed.

Stop

Algorithm 6: Matrix Multiplication Using Nested For Loops

Start

Create two 3×3 matrices A and B.

Create a result matrix initialized with zeros.

Use an outer loop to iterate through rows of matrix A.

Use a second loop to iterate through columns of matrix B.

Use a third loop to multiply corresponding elements.

Multiply A[i][k] and B[k][j] and add the result to Result[i][j].

Repeat the third loop for all values of k.

Repeat the steps for all columns and rows.

Display the resulting matrix.

Stop

Algorithm 7: Print All Possible Combinations of Three Digits

Start

Initialize three digits and store them in a list.

Use the first loop to select the first digit.

Use the second loop to select the second digit.

Use the third loop to select the third digit.

Check that all three digits are different.

If they are different, display the combination.

Repeat until all possible combinations are generated.

Stop

Algorithm 8: Print an Inverted Right-Angled Triangle Pattern

Start

Initialize a for loop from 5 down to 1.

In each iteration, print the symbol “*” repeated i times.

Move to the next line after each iteration.

Repeat until the loop ends.

Stop

Algorithm 9: Print a Pyramid Star Pattern

Start

Set the number of rows for the pyramid.

Initialize a for loop from 1 to the number of rows.

Print spaces equal to (rows − current row number).

Print the symbol “ ”* repeated according to the current row number.

Move to the next line after each iteration.

Repeat until all rows are printed.

Stop

Conclusion:
Thus, looping constructs in Python were successfully studied and implemented. The experiment demonstrated how repetitive tasks and logical operations can be efficiently performed using loops. These programs help in solving mathematical problems, generating patterns, performing matrix operations, and processing data structures effectively.
