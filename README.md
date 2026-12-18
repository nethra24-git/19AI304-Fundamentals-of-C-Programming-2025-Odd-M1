# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:
#include <stdio.h>

int main() {
    int decimalLit = 42;
    int octalLit = 052;
    int hexLit = 0x2A;
    long longLit = 100000L;
    unsigned int unsignedLit = 50U;

    float floatLit = 3.14f;
    double doubleLit = 99.99;
    double expLit = 2.5e3;

    char charLit = 'A';
    char newlineLit = '\n';
    char tabLit = '\t';

    char stringLit[] = "Hello, C Programming!";
    const char *ptrString = "Constant String";

    printf("--- Integer Literals ---\n");
    printf("Decimal: %d\n", decimalLit);
    printf("Octal (052 in decimal): %d\n", octalLit);
    printf("Hexadecimal (0x2A in decimal): %d\n", hexLit);
    printf("Long: %ld\n", longLit);
    printf("Unsigned: %u\n\n", unsignedLit);

    printf("--- Floating-Point Literals ---\n");
    printf("Float: %.2f\n", floatLit);
    printf("Double: %.2lf\n", doubleLit);
    printf("Exponential (2.5e3): %.1lf\n\n", expLit);

    printf("--- Character Literals ---\n");
    printf("Character: %c\n", charLit);
    printf("Tab example:%cTabbed Text%c", tabLit, newlineLit);

    printf("\n--- String Literals ---\n");
    printf("String Array: %s\n", stringLit);
    printf("String Pointer: %s\n", ptrString);

    return 0;
}

# Output:
--- Integer Literals ---
Decimal: 42
Octal (052 in decimal): 42
Hexadecimal (0x2A in decimal): 42
Long: 100000
Unsigned: 50

--- Floating-Point Literals ---
Float: 3.14
Double: 99.99
Exponential (2.5e3): 2500.0

--- Character Literals ---
Character: A
Tab example:	Tabbed Text

--- String Literals ---
String Array: Hello, C Programming!
String Pointer: Constant String

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:
#include <stdio.h>

#define MACRO_CONST 100

int main() {
    const int constVar = 200;

    printf("Macro Constant Value: %d\n", MACRO_CONST);
    printf("Constant Variable Value: %d\n", constVar);

    return 0;
}

# Output:
Macro Constant Value: 100
Constant Variable Value: 200

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:
#include <stdio.h>

int main() {
    int intVar = 25;
    float floatVar = 12.34f;
    double doubleVar = 123.456789;
    char charVar = 'C';

    printf("Integer Value: %d\n", intVar);
    printf("Float Value: %.2f\n", floatVar);
    printf("Double Value: %.6lf\n", doubleVar);
    printf("Character Value: %c\n", charVar);

    return 0;
}

# Output:
Integer Value: 25
Float Value: 12.34
Double Value: 123.456789
Character Value: C

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main() {
    int a, b;

    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    printf("\n--- Arithmetic Operations ---\n");
    printf("Addition (%d + %d): %d\n", a, b, a + b);
    printf("Subtraction (%d - %d): %d\n", a, b, a - b);
    printf("Multiplication (%d * %d): %d\n", a, b, a * b);

    if (b != 0) {
        printf("Division (%d / %d): %d\n", a, b, a / b);
        printf("Remainder (%d %% %d): %d\n", a, b, a % b);
    } else {
        printf("Division: Undefined (division by zero)\n");
        printf("Remainder: Undefined (division by zero)\n");
    }

    printf("\n--- Bitwise Operations ---\n");
    printf("Bitwise AND (%d & %d): %d\n", a, b, a & b);
    printf("Bitwise OR (%d | %d): %d\n", a, b, a | b);
    printf("Bitwise XOR (%d ^ %d): %d\n", a, b, a ^ b);
    printf("Left Shift (%d << 1): %d\n", a, a << 1);
    printf("Right Shift (%d >> 1): %d\n", a, a >> 1);
    printf("Bitwise NOT (~%d): %d\n", a, ~a);
    printf("Bitwise NOT (~%d): %d\n", b, ~b);

    return 0;
}

# Output:
Enter two integers: 10 3

--- Arithmetic Operations ---
Addition (10 + 3): 13
Subtraction (10 - 3): 7
Multiplication (10 * 3): 30
Division (10 / 3): 3
Remainder (10 % 3): 1

--- Bitwise Operations ---
Bitwise AND (10 & 3): 2
Bitwise OR (10 | 3): 11
Bitwise XOR (10 ^ 3): 9
Left Shift (10 << 1): 20
Right Shift (10 >> 1): 5
Bitwise NOT (~10): -11
Bitwise NOT (~3): -4

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main() {
    char ch;

    printf("Enter a character: ");
    scanf(" %c", &ch);

    (ch >= '0' && ch <= '9') ? printf("%c is a Digit\n", ch) :
    ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z')) ? 
        ((ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U' ||
          ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u') ?
            printf("%c is a Vowel\n", ch) :
            printf("%c is a Consonant\n", ch)) :
    printf("%c is a Special Symbol\n", ch);

    return 0;
}

# Output:
Enter a character: E
E is a Vowel

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


