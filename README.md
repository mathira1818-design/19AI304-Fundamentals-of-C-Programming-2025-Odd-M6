# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 11/12/2026
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:
#include <stdio.h>

/* Function with a parameter and no return value */
void incrementValue(float start)
{
    static int   initialized = 0;   /* static: set up only once          */
    static float value;             /* static: retains value between calls */

    if (!initialized)
    {
        value = start;              /* first call: take the input value  */
        initialized = 1;
    }

    value += 100.25f;               /* increment on every call           */
    printf("%.2f  ", value);
}

int main()
{
    float input;
    int i;

    printf("Enter the input value: ");
    if (scanf("%f", &input) != 1)
    {
        printf("Invalid input.\n");
        return 1;
    }

    printf("Output: ");
    for (i = 0; i < 5; i++)
    {
        incrementValue(input);      /* call 5 times */
    }
    printf("\n");

    return 0;
}
# Output:
<img width="1917" height="684" alt="image" src="https://github.com/user-attachments/assets/261fd621-7e9c-4d6b-9074-c4027be9cc3f" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 11/12/2026
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:
#include <stdio.h>

/* Arithmetic functions: all share the same signature so one pointer type fits them all */
float add(int a, int b)      { return (float)(a + b); }
float subtract(int a, int b) { return (float)(a - b); }
float multiply(int a, int b) { return (float)(a * b); }
float divide(int a, int b)   { return (float)a / b; }

int main()
{
    int a, b, choice;
    float result;

    /* Array of function pointers, indexed by (menu choice - 1) */
    float (*operation[4])(int, int) = { add, subtract, multiply, divide };

    printf("Enter two integers: ");
    if (scanf("%d %d", &a, &b) != 2)
    {
        printf("Invalid input.\n");
        return 1;
    }

    printf("\n===== MENU =====\n");
    printf("1. Addition\n");
    printf("2. Subtraction\n");
    printf("3. Multiplication\n");
    printf("4. Division\n");
    printf("Enter your choice (1-4): ");

    if (scanf("%d", &choice) != 1 || choice < 1 || choice > 4)
    {
        printf("Invalid choice.\n");
        return 1;
    }

    if (choice == 4 && b == 0)
    {
        printf("Error: Division by zero is not allowed.\n");
        return 1;
    }

    /* Call the selected function through its pointer */
    result = operation[choice - 1](a, b);

    if (choice == 4)
        printf("\nResult: %d / %d = %.2f\n", a, b, result);
    else
    {
        char symbol[] = { '+', '-', '*' };
        printf("\nResult: %d %c %d = %d\n", a, symbol[choice - 1], b, (int)result);
    }

    return 0;
}
# Output:
<img width="1919" height="683" alt="image" src="https://github.com/user-attachments/assets/1348f8bf-415f-46bf-827b-89bfa47321dc" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 11/12/2026
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:
#include <stdio.h>

#define MAX_EMP 100

struct Employee
{
    int   empNo;
    char  name[50];
    float salary;
};

int main()
{
    struct Employee emp[MAX_EMP];
    int n, i;
    float maxSalary;

    printf("Enter the number of employees (max %d): ", MAX_EMP);
    if (scanf("%d", &n) != 1 || n <= 0 || n > MAX_EMP)
    {
        printf("Invalid number of employees.\n");
        return 1;
    }

    /* Read employee details */
    for (i = 0; i < n; i++)
    {
        printf("\nEmployee %d\n", i + 1);

        printf("  Employee number: ");
        if (scanf("%d", &emp[i].empNo) != 1)
        {
            printf("Invalid input.\n");
            return 1;
        }

        printf("  Name: ");
        scanf(" %49[^\n]", emp[i].name);   /* reads a name with spaces */

        printf("  Salary: ");
        if (scanf("%f", &emp[i].salary) != 1)
        {
            printf("Invalid input.\n");
            return 1;
        }
    }

    /* Pass 1: find the highest salary */
    maxSalary = emp[0].salary;
    for (i = 1; i < n; i++)
    {
        if (emp[i].salary > maxSalary)
            maxSalary = emp[i].salary;
    }

    /* Pass 2: display every employee who has that salary (handles ties) */
    printf("\nEmployee(s) with the highest salary:\n");
    printf("%-10s %-20s %-10s\n", "Emp No", "Name", "Salary");
    printf("------------------------------------------\n");
    for (i = 0; i < n; i++)
    {
        if (emp[i].salary == maxSalary)
            printf("%-10d %-20s %-10.2f\n", emp[i].empNo, emp[i].name, emp[i].salary);
    }

    return 0;
}
# Output:
<img width="1919" height="685" alt="image" src="https://github.com/user-attachments/assets/4696ba3a-9719-49bd-a8b3-827a870ad2e9" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 11/12/2026
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:
#include <stdio.h>

struct Date
{
    int day, month, year;
};

struct Person
{
    char        name[50];
    struct Date dob;                 /* date of birth        */
    struct Date today;               /* present date         */
    int         years, months, days; /* calculated age       */
};

/* Returns 1 if the year is a leap year */
int isLeap(int y)
{
    return (y % 4 == 0 && y % 100 != 0) || (y % 400 == 0);
}

/* Returns the number of days in month m of year y */
int daysInMonth(int m, int y)
{
    int d[] = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };
    if (m == 2 && isLeap(y))
        return 29;
    return d[m - 1];
}

/* Returns 1 if the date is a valid calendar date */
int isValidDate(struct Date d)
{
    if (d.year < 1 || d.month < 1 || d.month > 12)
        return 0;
    return d.day >= 1 && d.day <= daysInMonth(d.month, d.year);
}

/* Returns 1 if date a is earlier than date b */
int isBefore(struct Date a, struct Date b)
{
    if (a.year != b.year)   return a.year < b.year;
    if (a.month != b.month) return a.month < b.month;
    return a.day < b.day;
}

/* Structure passed by reference: the function fills in the age fields */
void calculateAge(struct Person *p)
{
    int prevMonth, prevYear;

    p->years  = p->today.year  - p->dob.year;
    p->months = p->today.month - p->dob.month;
    p->days   = p->today.day   - p->dob.day;

    /* Borrow days from the previous month if needed */
    if (p->days < 0)
    {
        prevMonth = p->today.month - 1;
        prevYear  = p->today.year;
        if (prevMonth == 0)
        {
            prevMonth = 12;
            prevYear--;
        }
        p->days += daysInMonth(prevMonth, prevYear);
        p->months--;
    }

    /* Borrow months from the year if needed */
    if (p->months < 0)
    {
        p->months += 12;
        p->years--;
    }
}

int main()
{
    struct Person person;

    printf("Enter name: ");
    scanf(" %49[^\n]", person.name);

    printf("Enter date of birth (dd mm yyyy): ");
    if (scanf("%d %d %d", &person.dob.day, &person.dob.month, &person.dob.year) != 3)
    {
        printf("Invalid input.\n");
        return 1;
    }

    printf("Enter today's date (dd mm yyyy): ");
    if (scanf("%d %d %d", &person.today.day, &person.today.month, &person.today.year) != 3)
    {
        printf("Invalid input.\n");
        return 1;
    }

    if (!isValidDate(person.dob) || !isValidDate(person.today))
    {
        printf("Invalid date entered.\n");
        return 1;
    }

    if (isBefore(person.today, person.dob))
    {
        printf("Date of birth cannot be after today's date.\n");
        return 1;
    }

    calculateAge(&person);   /* address of the structure is passed */

    printf("\nName         : %s\n", person.name);
    printf("Date of birth: %02d/%02d/%04d\n", person.dob.day, person.dob.month, person.dob.year);
    printf("Today's date : %02d/%02d/%04d\n", person.today.day, person.today.month, person.today.year);
    printf("Present age  : %d years, %d months, %d days\n",
           person.years, person.months, person.days);

    return 0;
}
# Output:
<img width="1535" height="547" alt="image" src="https://github.com/user-attachments/assets/f2e842a6-3f01-48b6-b9eb-864e5e51d697" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 11/12/2026
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
#include <stdio.h>

union Data
{
    int  i;
    char c;
};

int main()
{
    union Data  d;
    union Data *ptr;     /* pointer to a union */

    ptr = &d;            /* ptr now holds the address of the union */

    printf("Enter an integer value (e.g., 65): ");
    if (scanf("%d", &ptr->i) != 1)   /* store the value through the pointer */
    {
        printf("Invalid input.\n");
        return 1;
    }

    printf("\nAccessing the union through a pointer:\n");
    printf("As integer   : %d\n", ptr->i);
    printf("As character : %c\n", ptr->c);

    printf("\nSize of union     : %zu bytes\n", sizeof(union Data));
    printf("Address of union  : %p\n", (void *)ptr);
    printf("Address of ptr->i : %p\n", (void *)&ptr->i);
    printf("Address of ptr->c : %p\n", (void *)&ptr->c);

    return 0;
}
# Output:

<img width="1535" height="547" alt="image" src="https://github.com/user-attachments/assets/9f4d06bf-2cac-4f98-9f61-28b28c81d4c9" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


