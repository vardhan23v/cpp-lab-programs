# C++ Programming Lab – 10 Programs (Part A & Part B): Code, Explanations & Expected Output

This repository documents the ten standard C++ Programming Laboratory programs, organized according to the **PC++ (CS3651-1) syllabus**:

- **Part A – Programs 1–5:** Classes & objects, function overloading, friend functions, objects as arguments, arrays of objects, and constructors in inheritance.
- **Part B – Programs 6–10:** Constructor overloading, copy/dynamic constructors, hierarchical inheritance, virtual & pure virtual functions, and operator overloading.

Each program includes:
- **Aim & Concept:** Core objective and OOP concept being demonstrated.
- **Complete Formatted Source Code:** Clean, standard-compliant C++ code.
- **Detailed Step-by-Step Explanation:** Line-by-line / section-by-section breakdown of logic, syntax, and execution flow.
- **Sample Input & Expected Output:** Realistic terminal I/O walkthroughs so you know exactly what prints on screen.
- **Viva Questions & Key Takeaways:** Essential concepts frequently asked by examiners.

A separate **[Viva Quick Notes](#viva-quick-notes-all-syllabus-topics)** section gives one-line answers for every CS3651-1 syllabus topic and all 10 experiments.

```
cpp-lab-programs/
├── part_a/    → Programs 1–5 (Part A)
├── part_b/    → Programs 6–10 (Part B)
└── README.md  → Full documentation
```

---

## Table of Contents

### Part A – Programs 1–5
1. [Program 1: Bank Account (Class, Data Abstraction & Encapsulation)](#1-bank-account)
2. [Program 2: Function Overloading and Friend Function (`COMPLEX` Addition)](#2-complex-number-function-overloading-and-friend-functions)
3. [Program 3: Time Addition Using Objects as Arguments](#3-time-addition-objects-as-arguments)
4. [Program 4: Array of Objects – Employee Details](#4-employee-array-of-objects)
5. [Program 5: Multiple Inheritance (`Alpha`, `Beta`, `Gama` with Constructors)](#5-constructors-in-a-derived-class)

### Part B – Programs 6–10
6. [Program 6: Constructor Overloading (Default, Parameterized, Copy & Default Arguments)](#6-constructor-overloading)
7. [Program 7: Dynamic Constructors and String Concatenation (`STRNG`)](#7-dynamic-constructor-and-string-concatenation)
8. [Program 8: Hierarchical Inheritance (`STUDENT` → `MEDICAL`, `ENGINEERING`)](#8-hierarchical-inheritance)
9. [Program 9: Virtual Functions and Abstract Class (`shape` → `triangle`, `rectangle`)](#9-virtual-functions-and-abstract-class)
10. [Program 10: Operator Overloading – Binary `+` and `-` for Complex Numbers](#10-operator-overloading-for-complex-numbers)

### General
11. [How to Compile and Run](#how-to-compile-and-run)
12. [Quick Viva Cheat Sheet](#quick-viva-cheat-sheet)
13. [Viva Quick Notes – All Syllabus Topics](#viva-quick-notes-all-syllabus-topics)

---

## Part A – Programs 1–5

### 1. Bank Account

**Aim:** Create a class to represent a bank account, read customer details, perform deposit and withdrawal operations with validation, and display the account balance.

### Source Code
```cpp
#include <iostream>
using namespace std;

class BankAccount
{
    char name[20];
    int accno;
    int balance;

public:
    void read()
    {
        cout << "Enter name: ";
        cin >> name;
        cout << "Enter account number: ";
        cin >> accno;
        cout << "Enter balance: ";
        cin >> balance;
    }

    void print()
    {
        cout << "\nName: " << name;
        cout << "\nAccount Number: " << accno;
        cout << "\nBalance: " << balance;
    }

    void deposit()
    {
        int amount;
        cout << "\nEnter amount to deposit: ";
        cin >> amount;
        balance = balance + amount;
    }

    void withdraw()
    {
        int amount;
        cout << "\nEnter amount to withdraw: ";
        cin >> amount;

        if (amount <= balance)
            balance = balance - amount;
        else
            cout << "\nInsufficient balance";
    }

    void put_balance()
    {
        cout << "\nCurrent Balance: " << balance;
    }
};

int main()
{
    BankAccount b1;
    b1.read();
    b1.print();
    b1.deposit();
    b1.put_balance();
    b1.withdraw();
    b1.put_balance();
    return 0;
}
```

### Detailed Explanation
1. **Class and Encapsulation:**
   - The class `BankAccount` bundles data (`name`, `accno`, `balance`) and the member functions that operate on that data.
   - By default in C++, members declared before any access specifier are **private**. Therefore, `name`, `accno`, and `balance` cannot be directly manipulated outside the class, preventing unauthorized modification (data hiding).
2. **Member Functions (`public:`):**
   - `read()`: Prompts the user to enter customer name, account number, and initial balance via `cin`.
   - `print()`: Displays the basic account details.
   - `deposit()`: Reads a positive deposit amount and increments `balance = balance + amount`.
   - `withdraw()`: Checks if requested withdrawal `amount <= balance`. If true, deducts the amount; otherwise, prints `"Insufficient balance"` leaving the balance untouched.
   - `put_balance()`: Outputs the current updated balance.
3. **Execution Flow in `main()`:**
   - `BankAccount b1;` creates an object of class `BankAccount` on the stack.
   - `b1.read()` collects initial data.
   - `b1.deposit()` deposits cash into `b1`.
   - `b1.withdraw()` tests validation and processes withdrawal.

### Sample Input & Expected Output
```text
Enter name: Rahul
Enter account number: 10245
Enter balance: 5000

Name: Rahul
Account Number: 10245
Balance: 5000
Enter amount to deposit: 2000

Current Balance: 7000
Enter amount to withdraw: 3000

Current Balance: 4000
```

*(If withdrawal exceeds balance, e.g., withdrawing 9000 when balance is 7000:)*
```text
Enter amount to withdraw: 9000

Insufficient balance
Current Balance: 7000
```

### Viva Points
- **What is Encapsulation?** Wrapping data members and member functions into a single unit (class).
- **Default access specifier:** Members in a C++ `class` are `private` by default, whereas in a `struct` they are `public`.
- **Limitation to note:** `cin >> name` stops reading at whitespace (e.g., entering "John Doe" only reads "John").

---

### 2. Complex Number: Function Overloading and Friend Functions

**Aim:** Perform addition of an integer to a complex number and addition of two complex numbers using non-member overloaded friend functions.

### Source Code
```cpp
#include <iostream>
using namespace std;

class COMPLEX
{
private:
    int r, i;

public:
    void read();
    void disp();
    friend COMPLEX ADD(int x, COMPLEX c);
    friend COMPLEX ADD(COMPLEX c1, COMPLEX c2);
};

void COMPLEX::read()
{
    cin >> r >> i;
}

void COMPLEX::disp()
{
    cout << r << "+" << i << "i";
}

COMPLEX ADD(int x, COMPLEX c)
{
    COMPLEX t;
    t.r = x + c.r;
    t.i = c.i;
    return t;
}

COMPLEX ADD(COMPLEX c1, COMPLEX c2)
{
    COMPLEX t;
    t.r = c1.r + c2.r;
    t.i = c1.i + c2.i;
    return t;
}

int main()
{
    COMPLEX c1, c2, c3, c4;
    int a;
    c1.read();
    c2.read();
    cin >> a;
    c3 = ADD(a, c2);
    c4 = ADD(c1, c2);
    c1.disp();
    c2.disp();
    c3.disp();
    c4.disp();
    return 0;
}
```

### Detailed Explanation
1. **Representing Complex Numbers:**
   - `r` represents the real component and `i` represents the imaginary component ($r + i\cdot \text{i}$).
   - `read()` inputs values for `r` and `i`; `disp()` prints in standard format `r+ii` (e.g., `3+4i`).
2. **Friend Functions:**
   - Normal non-member functions cannot access `private` members `r` and `i`.
   - The declarations `friend COMPLEX ADD(...)` inside `COMPLEX` grant the external `ADD` functions direct access to `r` and `i` of any `COMPLEX` instance.
3. **Function Overloading:**
   - Two functions share the identical name `ADD`, but possess distinct parameter signatures:
     - `ADD(int x, COMPLEX c)`: Adds scalar integer `x` to `c.r`, keeping `c.i` intact.
     - `ADD(COMPLEX c1, COMPLEX c2)`: Performs vector addition: `c1.r + c2.r` and `c1.i + c2.i`.
   - The compiler resolves which function to call at compile-time based on the types and order of supplied arguments (compile-time polymorphism).
4. **Execution Flow in `main()`:**
   - Reads `c1` (e.g., `2 3`), `c2` (e.g., `4 5`), and scalar integer `a` (e.g., `10`).
   - `c3 = ADD(a, c2)` yields $(10 + 4) + 5\text{i} = 14 + 5\text{i}$.
   - `c4 = ADD(c1, c2)` yields $(2 + 4) + (3 + 5)\text{i} = 6 + 8\text{i}$.
   - All four objects are displayed sequentially.

### Sample Input & Expected Output
**Sample Input:**
```text
2 3
4 5
10
```

**Expected Output:**
```text
2+3i4+5i14+5i6+8i
```
*(Note: Because the original `disp()` does not output spaces or newline characters (`\n`), the outputs appear concatenated together on the terminal screen).*

### Viva Points
- **What is a Friend Function?** A non-member function granted privileged access to `private` and `protected` class members.
- **Can a friend function be invoked with `.` operator?** No, it is not a member function. It is invoked like a regular C function: `ADD(a, b)`.
- **Rules of Function Overloading:** Functions must differ in their parameter count or argument types; differing only by return type is illegal.

---

### 3. Time Addition: Objects as Arguments

**Aim:** Add two time values (in hours and minutes) by passing objects as arguments to a member function and handling the minutes-to-hours carryover.

### Source Code
```cpp
#include <iostream>
using namespace std;

class Time
{
    int hours, minutes;

public:
    void read(int h, int m)
    {
        hours = h;
        minutes = m;
    }

    void put()
    {
        cout << hours << ":" << minutes;
    }

    void compute(Time t1, Time t2)
    {
        int h;
        h = (t1.minutes + t2.minutes) / 60;
        minutes = (t1.minutes + t2.minutes) % 60;
        hours = t1.hours + t2.hours + h;
    }
};

int main()
{
    Time t1, t2, t3;
    t1.read(4, 40);
    t2.read(4, 40);
    t3.compute(t1, t2);
    cout << "First Time: ";
    t1.put();
    cout << "\nSecond Time: ";
    t2.put();
    cout << "\nResult: ";
    t3.put();
    return 0;
}
```

### Detailed Explanation
1. **Data Members:**
   - `hours` and `minutes` represent time.
2. **Passing Objects as Arguments:**
   - In `compute(Time t1, Time t2)`, two objects of type `Time` are passed **by value**.
   - Inside `compute`, `t1.minutes` and `t2.minutes` are accessed directly since member functions of a class can access private members of any object of the same class.
3. **Carryover Arithmetic Logic:**
   - `(t1.minutes + t2.minutes) / 60` calculates how many full hours are contributed by total minutes (integer division).
     - Example: $40 + 40 = 80 \implies 80 / 60 = 1$ hour.
   - `(t1.minutes + t2.minutes) % 60` calculates remaining minutes using modulus:
     - Example: $80 \% 60 = 20$ minutes.
   - `hours = t1.hours + t2.hours + h` sums the base hours plus the carried hour:
     - Example: $4 + 4 + 1 = 9$ hours.
   - The result is stored into the calling object (`t3`'s `hours` and `minutes`).

### Expected Output
```text
First Time: 4:40
Second Time: 4:40
Result: 9:20
```

### Viva Points
- **What is Pass by Value for Objects?** Copies of `t1` and `t2` are passed into `compute()`. Changes made to parameters inside the function do not affect the original arguments in caller.
- **Difference between `/` and `%`:** `/` yields the integer quotient (carried hours), while `%` yields the remainder (leftover minutes).

---

### 4. Employee: Array of Objects

**Aim:** Define an `Employee` class and manage records for multiple employees using an array of objects.

### Source Code
```cpp
#include <iostream>
using namespace std;

class Employee
{
    char ename[20];
    int eno;
    float esalary;

public:
    void read()
    {
        cout << "Enter employee name: ";
        cin >> ename;
        cout << "Enter employee number: ";
        cin >> eno;
        cout << "Enter employee salary: ";
        cin >> esalary;
    }

    void print()
    {
        cout << "\nEmployee Name: " << ename;
        cout << "\nEmployee Number: " << eno;
        cout << "\nEmployee Salary: " << esalary;
    }
};

int main()
{
    Employee e[10];
    int n, i;
    cout << "Enter number of employees: ";
    cin >> n;

    for (i = 0; i < n; i++)
        e[i].read();

    for (i = 0; i < n; i++)
        e[i].print();

    return 0;
}
```

### Detailed Explanation
1. **Class Design:**
   - Data members: `ename` (string/char array), `eno` (integer ID), and `esalary` (float salary).
   - Member functions `read()` and `print()` handle individual record input and formatted output.
2. **Array of Objects:**
   - `Employee e[10];` allocates contiguous memory for 10 distinct `Employee` objects.
   - Each element `e[i]` contains its own independent copy of `ename`, `eno`, and `esalary`.
3. **Loop Traversal:**
   - The user inputs `n` (the count of employees to process, up to 10).
   - The first `for` loop `(i = 0; i < n; i++)` calls `e[i].read()` to populate each record.
   - The second `for` loop `(i = 0; i < n; i++)` calls `e[i].print()` to display each record sequentially.

### Sample Input & Expected Output
**Sample Input:**
```text
Enter number of employees: 2
Enter employee name: Alice
Enter employee number: 101
Enter employee salary: 55000.50
Enter employee name: Bob
Enter employee number: 102
Enter employee salary: 62000.00
```

**Expected Output:**
```text
Employee Name: Alice
Employee Number: 101
Employee Salary: 55000.5
Employee Name: Bob
Employee Number: 102
Employee Salary: 62000
```

### Viva Points
- **What is an Array of Objects?** A collection of multiple objects of the same class stored in contiguous memory locations, indexed from `0` to `size - 1`.
- **Memory consumption:** Total memory = `number_of_elements * sizeof(Employee)`.
- **Boundary precaution:** Array size is fixed at `10`; entering $n > 10$ causes array index out-of-bounds (undefined behavior).

---

### 5. Constructors in a Derived Class

**Aim:** Demonstrate multiple inheritance and passing arguments from a derived class constructor to base class parameterized constructors using an initialization list.

### Source Code
```cpp
#include <iostream>
using namespace std;

class Alpha
{
protected:
    int n1;

public:
    Alpha(int x)
    {
        cout << "Alpha constructed" << endl;
        n1 = x;
    }

    void putAlpha()
    {
        cout << "n1: " << n1 << endl;
    }
};

class Beta
{
protected:
    int n2;

public:
    Beta(int x)
    {
        cout << "Beta Constructed" << endl;
        n2 = x;
    }

    void putBeta()
    {
        cout << "n2: " << n2 << endl;
    }
};

class Gama : public Alpha, public Beta
{
    int n3;

public:
    Gama(int x, int y, int z)
        : Alpha(x), Beta(y)
    {
        cout << "Gama Constructed" << endl;
        n3 = z;
    }

    void putGama()
    {
        cout << "n3: " << n3 << endl;
    }
};

int main()
{
    Gama g1(10, 20, 30);
    g1.putAlpha();
    g1.putBeta();
    g1.putGama();
    return 0;
}
```

### Detailed Explanation
1. **Multiple Inheritance Architecture:**
   - `Alpha` and `Beta` are two independent base classes, each holding a `protected` variable (`n1` and `n2`).
   - `class Gama : public Alpha, public Beta` inherits from both `Alpha` and `Beta`.
2. **Order of Constructor Invocation:**
   - In multiple inheritance, base class constructors are executed **in the order they are listed in the class derivation header**, NOT the order in the constructor initializer list:
     1. `Alpha(x)` is executed first (`cout << "Alpha constructed"`).
     2. `Beta(y)` is executed second (`cout << "Beta Constructed"`).
     3. Derived class constructor `Gama` body executes last (`cout << "Gama Constructed"`).
3. **Constructor Initializer List:**
   - Syntax: `: Alpha(x), Beta(y)` passes parameter `x` to `Alpha` and `y` to `Beta`.
   - `n3 = z;` initializes `Gama`'s own data member.
4. **Member Function Access:**
   - `g1.putAlpha()`, `g1.putBeta()`, and `g1.putGama()` display `n1: 10`, `n2: 20`, and `n3: 30`.

### Expected Output
```text
Alpha constructed
Beta Constructed
Gama Constructed
n1: 10
n2: 20
n3: 30
```

### Viva Points
- **What is Multiple Inheritance?** When a single derived class inherits from two or more base classes simultaneously.
- **Destructor execution order:** The reverse of constructor execution order (Derived `~Gama`, then Base `~Beta`, then Base `~Alpha`).
- **Protected Access Specifier:** Accessible within the defining class and all derived classes, but inaccessible to the outside world.

---

## Part B – Programs 6–10

### 6. Constructor Overloading

**Aim:** Illustrate constructor overloading using default, parameterized, copy, and default-argument constructors within a single class.

### Source Code
```cpp
#include <iostream>
using namespace std;

class sample
{
    int i;
    char c;
    float f;

public:
    sample()
    {
        i = 0;
        c = '\0';
        f = 0.0;
    }

    sample(int x, char y, float z)
    {
        i = x;
        c = y;
        f = z;
    }

    sample(sample &s)
    {
        i = s.i;
        c = s.c;
        f = s.f;
    }

    sample(int x, float z, char y = 's')
    {
        i = x;
        c = y;
        f = z;
    }

    void display()
    {
        cout << "i= " << i << endl;
        cout << "c= " << c << endl;
        cout << "f= " << f << endl;
    }
};

int main()
{
    sample s1;
    cout << "S1:" << endl;
    s1.display();

    sample s2(10, 'a', 5.6);
    cout << "S2:" << endl;
    s2.display();

    sample s3(30, 4.54);
    cout << "S3:" << endl;
    s3.display();

    sample s4(s2);
    cout << "S4:" << endl;
    s4.display();

    return 0;
}
```

### Detailed Explanation
1. **Concept of Constructor Overloading:**
   - Defining more than one constructor in the same class with different parameter types or counts.
2. **Breakdown of the 4 Constructors:**
   - **Default Constructor (`sample()`):** Takes zero arguments; sets `i = 0`, `c = '\0'`, `f = 0.0`. Invoked by `sample s1;`.
   - **Parameterized Constructor (`sample(int, char, float)`):** Explicitly initializes all three fields with passed arguments `10`, `'a'`, `5.6`. Invoked by `sample s2(10, 'a', 5.6);`.
   - **Default-Argument Constructor (`sample(int x, float z, char y = 's')`):** The third parameter `y` has a default value `'s'`. When invoked with only two arguments `sample s3(30, 4.54);`, `y` automatically defaults to `'s'`.
   - **Copy Constructor (`sample(sample &s)`):** Accepts a reference to an existing object of the same class. Invoked by `sample s4(s2);`, which clones all member values from `s2` into `s4`.
3. **Display:**
   - Notice that for `s1`, `c` is initialized to the null character `'\0'`, which prints as blank/non-printable on the terminal.

### Expected Output
```text
S1:
i= 0
c= 
f= 0
S2:
i= 10
c= a
f= 5.6
S3:
i= 30
c= s
f= 4.54
S4:
i= 10
c= a
f= 5.6
```

### Viva Points
- **Why pass by reference in copy constructor (`Sample &s`)?** If passed by value (`Sample s`), it would require another call to the copy constructor to copy the argument, creating infinite recursion.
- **What is a Default Argument?** A default value specified in function/constructor parameter list that is used if the caller omits that parameter.

---

### 7. Dynamic Constructor and String Concatenation

**Aim:** Demonstrate dynamic memory allocation inside constructors (`new` operator) and perform string concatenation.

### Source Code
```cpp
#include <iostream>
#include <cstring>
using namespace std;

class STRNG
{
    int length;
    char *name;

public:
    STRNG()
    {
        length = 0;
        name = new char[1];
        name[0] = '\0';
    }

    STRNG(const char s[])
    {
        length = strlen(s);
        name = new char[length + 1];
        strcpy(name, s);
    }

    void join(STRNG A, STRNG B)
    {
        length = A.length + B.length;
        name = new char[length + 1];

        strcpy(name, A.name);
        strcat(name, B.name);
    }

    void display()
    {
        cout << "name= " << name << endl;
    }
};

int main()
{
    STRNG s1("wel");
    STRNG s2("fare");

    cout << "s1:" << endl;
    s1.display();

    cout << "s2:" << endl;
    s2.display();

    STRNG s3;
    s3.join(s1, s2);
    cout << "s3:" << endl;
    s3.display();

    STRNG s4("come");
    cout << "s4:" << endl;
    s4.display();

    STRNG s5;
    s5.join(s1, s4);
    cout << "s5:" << endl;
    s5.display();

    STRNG s6("done");
    cout << "s6:" << endl;
    s6.display();

    STRNG s7;
    s7.join(s1, s6);
    cout << "s7:" << endl;
    s7.display();

    return 0;
}
```

### Detailed Explanation
1. **Dynamic Constructor Concept:**
   - A dynamic constructor allocates memory from free store (heap) dynamically using the `new` operator at runtime when an object is created.
   - `char *name` is a pointer to dynamically allocated character storage.
2. **Length and Null Termination:**
   - `strlen(s)` computes the character length excluding the null terminator `'\0'`.
   - `new char[length + 1]` reserves additional 1 byte specifically to store the null terminator `'\0'`.
   - `strcpy(name, s)` copies the string contents into the allocated buffer.
3. **The `join()` Function:**
   - Takes two `STRNG` objects `A` and `B`.
   - Total length is computed: `A.length + B.length`.
   - Allocates new heap memory: `name = new char[length + 1]`.
   - Copies `A.name` using `strcpy` and appends `B.name` using `strcat`.
4. **Program Flow:**
   - `s1` = `"wel"`, `s2` = `"fare"` $\implies$ `s3` becomes `"welfare"`.
   - `s1` = `"wel"`, `s4` = `"come"` $\implies$ `s5` becomes `"welcome"`.
   - `s1` = `"wel"`, `s6` = `"done"` $\implies$ `s7` becomes `"weldone"`.

### Expected Output
```text
s1:
name= wel
s2:
name= fare
s3:
name= welfare
s4:
name= come
s5:
name= welcome
s6:
name= done
s7:
name= weldone
```

### Viva Points & Memory Management
- **What is `new` and `delete[]`?** `new` allocates dynamic heap memory; `delete[]` deallocates array memory.
- **Good practice:** A class utilizing dynamic memory should implement a destructor (`~String() { delete[] name; }`) to prevent memory leaks, and a deep copy constructor.
- **Why `+ 1` in `new char[length + 1]`?** To hold the null-terminating character `'\0'`, which marks the end of C-style strings.

---

### 8. Hierarchical Inheritance

**Aim:** Demonstrate hierarchical inheritance where a single base class (`student`) is inherited by multiple derived classes (`medical` and `engineering`).

### Source Code
```cpp
#include <iostream>
using namespace std;

class student
{
protected:
    char name[30];
    int age;
    int usn;

public:
    void getstudent()
    {
        cout << "Enter name" << endl;
        cin >> name;

        cout << "Enter age" << endl;
        cin >> age;

        cout << "Enter usn" << endl;
        cin >> usn;
    }
};

class medical : public student
{
    int year;

public:
    void getmedical()
    {
        cout << "Enter year" << endl;
        cin >> year;
    }

    void display()
    {
        cout << "Medical student details:" << endl;
        cout << "Name: " << name << endl;
        cout << "Age: " << age << endl;
        cout << "USN: " << usn << endl;
        cout << "Year: " << year << endl;
    }
};

class engineering : public student
{
    int sem;
    char branch[30];

public:
    void getengineering()
    {
        cout << "Enter sem" << endl;
        cin >> sem;

        cout << "Enter branch" << endl;
        cin >> branch;
    }

    void display()
    {
        cout << "Engineering student details:" << endl;
        cout << "Name: " << name << endl;
        cout << "Age: " << age << endl;
        cout << "USN: " << usn << endl;
        cout << "Semester: " << sem << endl;
        cout << "Branch: " << branch << endl;
    }
};

int main()
{
    medical m1;
    cout << "Enter medical student details" << endl;
    m1.getstudent();
    m1.getmedical();
    m1.display();

    engineering e1;
    cout << "Enter engineering student details" << endl;
    e1.getstudent();
    e1.getengineering();
    e1.display();

    return 0;
}
```

### Detailed Explanation
1. **Hierarchical Inheritance Architecture:**
   - One common base class (`student`) serves as the parent for two separate derived classes (`medical` and `engineering`).
   - ```
             [ student ]  (Base)
             /         \
            /           \
     [ medical ]    [ engineering ] (Derived)
     ```
2. **Code Reusability:**
   - Properties common to every student (`name`, `age`, `usn`) and the method to input them (`getstudent()`) are written once inside `student`.
   - Both `medical` and `engineering` inherit these members without redundant code duplication.
3. **Specialization:**
   - `medical` adds specialization member `year` and method `getmedical()`.
   - `engineering` adds specialization members `sem` and `branch` and method `getengineering()`.
4. **Protected Members:**
   - `name`, `age`, and `usn` are `protected` in `student`, which allows derived classes `medical` and `engineering` to directly print them in their respective `display()` functions.

### Sample Input & Expected Output
**Sample Input:**
```text
Arun
21
101
3
Kavya
19
205
4
CSE
```

**Expected Output:**
```text
Enter medical student details
Enter name
Enter age
Enter usn
Enter year
Medical student details:
Name: Arun
Age: 21
USN: 101
Year: 3
Enter engineering student details
Enter name
Enter age
Enter usn
Enter sem
Enter branch
Engineering student details:
Name: Kavya
Age: 19
USN: 205
Semester: 4
Branch: CSE
```

### Viva Points
- **What is Hierarchical Inheritance?** An inheritance model where multiple derived classes inherit from a single common base class.
- **Why use `protected` instead of `private`?** Private members of a base class are not accessible inside derived class member functions; protected members remain accessible to derived classes while staying private to outside code.

---

### 9. Virtual Functions and Abstract Class

**Aim:** Create a base class `shape` that stores two `double` values and provides `get_data()` to initialize them and a virtual `display_area()` to compute and print the area. Derive `triangle` and `rectangle` from `shape` and redefine `display_area()` in each to compute the area of the respective figure.

### Source Code
```cpp
#include <iostream>
using namespace std;

class shape
{
public:
    double x;
    double y;

    void get_data()
    {
        cout << "Enter the values: ";
        cin >> x >> y;
    }

    virtual void display_area() = 0;
};

class triangle : public shape
{
public:
    void display_area()
    {
        cout << "The area of the triangle is: " << endl;
        cout << 0.5 * x * y << endl;
    }
};

class rectangle : public shape
{
public:
    void display_area()
    {
        cout << "The area of the rectangle is: " << endl;
        cout << x * y << endl;
    }
};

int main()
{
    int ch;
    char c;

    triangle tr;
    rectangle re;
    shape *sptr;

    do
    {
        ch = 0;

        cout << "Enter 1 for area of triangle, "
             << "2 for area of rectangle: ";
        cin >> ch;

        switch(ch)
        {
            case 1:
                sptr = &tr;
                sptr->get_data();
                sptr->display_area();
                break;

            case 2:
                sptr = &re;
                sptr->get_data();
                sptr->display_area();
                break;

            default:
                cout << "Choice mismatch" << endl;
                break;
        }

        cout << "Do you want to continue: ";
        cin >> c;

    } while(c == 'Y' || c == 'y');

    return 0;
}
```

### Detailed Explanation
1. **Base Class `shape`:**
   - `x` and `y` are the two dimensions (base/height for a triangle, length/breadth for a rectangle).
   - `get_data()` reads both values from the keyboard.
   - `virtual void display_area() = 0;` declares a **pure virtual function**. The `= 0` means `shape` does not provide a body for this function, which makes `shape` an **abstract class** that cannot be instantiated.
2. **Derived Classes `triangle` and `rectangle`:**
   - Both inherit publicly from `shape`, so they receive `x`, `y`, and `get_data()`.
   - Each supplies its own definition of `display_area()`:
     - `triangle`: area = `0.5 * x * y`.
     - `rectangle`: area = `x * y`.
   - Providing a body for the pure virtual function in the derived class is called **overriding**, and it is what makes the derived classes concrete (instantiable).
3. **Base Class Pointer and Runtime Polymorphism:**
   - `shape *sptr;` can point to any object of a class derived from `shape`.
   - `sptr = &tr;` or `sptr = &re;` stores the address of the chosen derived object.
   - When `sptr->display_area()` is called, C++ uses the actual object type at runtime (dynamic binding via the virtual function table) and executes the `triangle` or `rectangle` version accordingly.
   - `get_data()` is non-virtual, so it is resolved normally; it is inherited by both derived classes.
4. **Menu-Driven Loop:**
   - The `do-while` loop repeatedly asks for a choice (`1` for triangle, `2` for rectangle).
   - `switch` assigns the correct object's address to `sptr`, reads the dimensions, and displays the area.
   - Any other choice prints `"Choice mismatch"`.
   - The loop continues only while the user enters `Y` or `y`.

### Sample Input & Expected Output
**Triangle:**
```text
Enter 1 for area of triangle, 2 for area of rectangle: 1
Enter the values: 10 5
The area of the triangle is:
25
Do you want to continue: n
```

**Rectangle:**
```text
Enter 1 for area of triangle, 2 for area of rectangle: 2
Enter the values: 10 5
The area of the rectangle is:
50
Do you want to continue: n
```

### Viva Points
- **What is a virtual function?** A member function declared with the `virtual` keyword in the base class and redefined in derived classes, so the version called depends on the actual object type at runtime.
- **What is a pure virtual function?** A virtual function declared with `= 0` and no definition in the base class; it forces derived classes to override it.
- **What is an abstract class?** A class containing at least one pure virtual function. It cannot be instantiated directly, but pointers/references to it can be used.
- **Why use a base class pointer?** It enables runtime polymorphism: one pointer type can invoke the correct overridden function for different derived objects.
- **Virtual vs. non-virtual:** `display_area()` is bound at runtime (dynamic/late binding); `get_data()` is bound at compile time (static/early binding).

---

### 10. Operator Overloading for Complex Numbers

**Aim:** Overload the binary `+` and `-` operators to add and subtract two complex numbers, and define member functions to read and display complex objects.

### Source Code
```cpp
#include <iostream>
using namespace std;

class Complex
{
    int real;
    float imag;

public:
    void read(int r, float i)
    {
        real = r;
        imag = i;
    }

    void display()
    {
        cout << real << "+i" << imag << endl;
    }

    Complex operator+(Complex c)
    {
        Complex temp;

        temp.real = real + c.real;
        temp.imag = imag + c.imag;

        return temp;
    }

    Complex operator-(Complex c)
    {
        Complex temp;

        temp.real = real - c.real;
        temp.imag = imag - c.imag;

        return temp;
    }
};

int main()
{
    Complex c1, c2, c3, c4;

    c1.read(1, 1.4);
    c2.read(3, 2.2);

    cout << "C1: " << endl;
    c1.display();

    cout << "C2: " << endl;
    c2.display();

    c3 = c1 + c2;

    cout << "C3: " << endl;
    c3.display();

    c4 = c2 - c1;

    cout << "C4: " << endl;
    c4.display();

    return 0;
}
```

### Detailed Explanation
1. **Data Members:**
   - `real` (integer part) and `imag` (imaginary part) are private, so they can only be accessed through member functions.
   - A complex number is represented as `real + i imag`.
2. **`read()` and `display()`:**
   - `read(int r, float i)` assigns the supplied real and imaginary values to the object.
   - `display()` prints the number in `a+ib` form, e.g., `1+i1.4`.
3. **Overloading `+` (`operator+`):**
   - `Complex operator+(Complex c)` is a member function, so the left operand is the calling object and the right operand is passed as `c`.
   - It creates a local `temp` object, adds the corresponding parts (`real + c.real`, `imag + c.imag`), and returns `temp` by value.
   - The expression `c1 + c2` is translated by the compiler into `c1.operator+(c2)`.
4. **Overloading `-` (`operator-`):**
   - Identical structure, but subtracts the components: `real - c.real` and `imag - c.imag`.
   - `c2 - c1` becomes `c2.operator-(c1)`.
5. **Execution Flow in `main()`:**
   - `c1 = 1 + i1.4`, `c2 = 3 + i2.2`.
   - `c3 = c1 + c2` gives `(1+3) + i(1.4+2.2) = 4 + i3.6`.
   - `c4 = c2 - c1` gives `(3-1) + i(2.2-1.4) = 2 + i0.8`.

### Expected Output
```text
C1:
1+i1.4
C2:
3+i2.2
C3:
4+i3.6
C4:
2+i0.8
```

### Viva Points
- **What is operator overloading?** Giving an existing operator an additional meaning when it is applied to objects of a user-defined class, without changing its original meaning for built-in types.
- **Can all operators be overloaded?** No. `::`, `.`, `.*`, `?:`, `sizeof`, and a few others cannot be overloaded. Precedence, associativity, and arity cannot be changed.
- **Member vs. friend function:** A binary operator overloaded as a member function takes one explicit argument (the right operand); overloaded as a friend/non-member function it takes two.
- **Why return by value?** The result is a new complex number (`temp`), not a modification of either operand, so a new object is returned.
- **Rule:** At least one operand must be of a user-defined type; overloading `+` for two `int`s is not allowed.

---

## How to Compile and Run

All programs can be compiled and executed using any standard C++ compiler, such as `g++` or `clang++`.

### General Instructions
```bash
# Compile any program
g++ -std=c++11 <filename>.cpp -o <executable_name>

# Execute
./<executable_name>
```

### Run Commands for Each Program
1. **Program 1: Bank Account**
   ```bash
   g++ part_a/program_1_bank_account.cpp -o program_1 && ./program_1
   ```
2. **Program 2: Complex Number Addition (Friend Functions)**
   ```bash
   g++ part_a/program_2_complex_number_function_overloading_and_friend_functions.cpp -o program_2 && ./program_2
   ```
3. **Program 3: Time Addition (Objects as Arguments)**
   ```bash
   g++ part_a/program_3_time_addition_objects_as_arguments.cpp -o program_3 && ./program_3
   ```
4. **Program 4: Employee Database (Array of Objects)**
   ```bash
   g++ part_a/program_4_employee_array_of_objects.cpp -o program_4 && ./program_4
   ```
5. **Program 5: Constructors in Derived Classes (Multiple Inheritance)**
   ```bash
   g++ part_a/program_5_constructors_in_a_derived_class.cpp -o program_5 && ./program_5
   ```
6. **Program 6: Constructor Overloading**
   ```bash
   g++ part_b/program_6_constructor_overloading.cpp -o program_6 && ./program_6
   ```
7. **Program 7: Dynamic Constructor and String Concatenation**
   ```bash
   g++ part_b/program_7_dynamic_constructor_and_string_concatenation.cpp -o program_7 && ./program_7
   ```
8. **Program 8: Hierarchical Inheritance**
   ```bash
   g++ part_b/program_8_hierarchical_inheritance.cpp -o program_8 && ./program_8
   ```
9. **Program 9: Virtual Functions (Shape, Triangle, Rectangle)**
   ```bash
   g++ part_b/program_9_virtual_function_shape.cpp -o program_9 && ./program_9
   ```
10. **Program 10: Operator Overloading (Complex Numbers)**
   ```bash
   g++ part_b/program_10_operator_overloading_complex.cpp -o program_10 && ./program_10
   ```

---

## Quick Viva Cheat Sheet

Part A covers Programs 1–5; Part B covers Programs 6–10.

| Part | Program | Core Concept | Key Syntax / Mechanism | Common Viva Question |
|---|---|---|---|---|
| A | **1. Bank Account** | Data Encapsulation & Abstraction | `class` with `private` members and `public` methods | Why are data members kept private? (Data security) |
| A | **2. Complex Addition** | Friend Functions & Function Overloading | `friend COMPLEX ADD(...)` | Why is friend function used? (Access private data without member semantics) |
| A | **3. Time Addition** | Objects as Arguments & Modulus Math | `t3.compute(t1, t2)` with `/ 60` and `% 60` | What is pass-by-value vs pass-by-reference? |
| A | **4. Employee** | Array of Objects | `Employee e[10];` in loops | How is memory allocated for an array of objects? |
| A | **5. Derived Constructors** | Multiple Inheritance & Init Lists | `Gama(...) : Alpha(x), Beta(y)` | What is the constructor execution order in multiple inheritance? |
| B | **6. Overloading Constructors** | Default, Parameterized, Copy, Default Args | `sample(sample &s)`, `char y = 's'` | Why must copy constructor parameter be a reference? |
| B | **7. Dynamic Constructor** | Dynamic Memory (`new`) & String Ops | `name = new char[len + 1];` | What happens if you forget `+ 1` in `new char[len + 1]`? |
| B | **8. Student Hierarchy** | Hierarchical Inheritance | `medical : public student`, `engineering : public student` | What is the difference between hierarchical and multiple inheritance? |
| B | **9. Shape Areas** | Virtual Functions & Abstract Class | `virtual void display_area() = 0;`, `shape *sptr` | What is the difference between a virtual function and a pure virtual function? |
| B | **10. Complex Arithmetic** | Operator Overloading | `Complex operator+(Complex c)`, `c1 + c2` | Why must a binary operator overloaded as a member take one argument? |

---

## Viva Quick Notes (All Syllabus Topics)

One-line answers for every topic in the **CS3651-1** syllabus, followed by a recap of all 10 lab experiments. Use this for last-minute revision; the full explanations are in the program sections above.

### Principles of OOP
- **Procedure-oriented programming** — Program is a set of functions; data is global and shared, so it is less secure.
- **OOP paradigm** — Program is built from objects that bundle data and functions; data is hidden.
- **Object** — A run-time instance of a class with its own state and behaviour.
- **Class** — A user-defined blueprint (data + functions) from which objects are created.
- **Data abstraction** — Exposing essential features and hiding the internal details.
- **Encapsulation** — Wrapping data and functions into one unit (the class).
- **Inheritance** — A derived class acquires properties of a base class, giving reuse.
- **Polymorphism** — One name, many forms: overloading (compile time) and virtual functions (run time).
- **Dynamic binding** — The function to run is decided at run time, not compile time.
- **Message passing** — Objects communicate by calling each other's member functions.
- **Benefits of OOP** — Reusability, data hiding, easier maintenance, modularity, real-world modelling.
- **Applications of OOP** — Simulation, GUI, databases, AI, CAD/CAM, real-time and office-automation systems.
- **Procedural vs OOP** — Procedural is top-down and function-centred; OOP is bottom-up and object-centred.
- **Object-based vs object-oriented** — Object-based languages lack inheritance and dynamic binding; object-oriented ones have them.
- **Access control** — `private`, `protected` and `public` decide who can see a member.

### Beginning with C++
- **What is C++** — Bjarne Stroustrup's object-oriented extension of C, originally "C with Classes".
- **Structure of a program** — Include files, class declarations, member function definitions, then `main()`.
- **Basic data types** — `int`, `char`, `float`, `double`, `bool`, `void` and `wchar_t`, with modifiers like `short` and `long`.
- **Derived data types** — Arrays, functions, pointers, references and constants.
- **User-defined data types** — `struct`, `union`, `enum` and `class`.
- **Dynamic initialization** — Initializing a variable at run time, e.g. `int s = a + b;`.
- **Reference variable** — An alias for an existing variable, declared with `&`, e.g. `int &r = x;`.
- **Scope resolution operator `::`** — Accesses a global variable hidden by a local one, or defines a member function outside its class.
- **Memory management operators** — `new` allocates and `delete` frees memory from the heap.
- **Type cast operators** — Explicit conversion with `(type)x` or `static_cast`, `dynamic_cast`, `const_cast`, `reinterpret_cast`.
- **Tokens and keywords** — Smallest program units: keywords, identifiers, constants, strings and operators.
- **`cout`, `cin` and namespaces** — `cout <<` and `cin >>` do console I/O; `using namespace std;` brings the standard names into scope.
- **Constants** — `const` makes a value read-only; it is preferred over `#define` as it is type-checked.
- **`bool` type** — Holds `true` or `false`, stored as `1` or `0`.
- **Call by value, reference, pointer** — Value copies the argument, while reference and pointer let the function change the original.
- **Return by reference** — A function can return an alias, so a call like `fn() = 5;` can be assigned to.
- **Implicit and explicit conversion** — The compiler promotes types automatically, while a cast forces the conversion yourself.
- **`new` vs `malloc`** — `new` calls the constructor, returns the right pointer type and can be overloaded; `malloc` does none of these.
- **Control structures** — `if-else`, `switch`, `for`, `while` and `do-while` control the flow of a program.

### Functions in C++
- **Function prototyping** — Declaring return type, name and parameters before use so the compiler can check calls.
- **Inline function** — Compiler substitutes the body at each call to save call overhead; best for small functions.
- **Default arguments** — Parameters given default values, used when the caller omits them; defaults go rightmost.
- **Function overloading** — Same name with different parameter lists, resolved at compile time.
- **Function overloading ambiguity** — If a call matches two overloads equally well, the compiler gives an ambiguity error.
- **Overloading vs default arguments** — Both give flexible calls, but overloading allows different logic per signature.
- **Inline limitations** — The compiler may ignore `inline` for loops, recursion, static variables or big bodies.
- **Call stack and recursion** — A function may call itself; each call gets its own stack frame.
- **Return type and overloading** — Return type alone cannot distinguish overloads; the parameters must differ.

### Classes and Objects
- **Specifying a class** — `class Name { private: ...; public: ...; };` with data members and member functions.
- **Member functions** — Defined inside the class (implicitly inline) or outside using the `::` operator.
- **Static data member** — One copy shared by all objects; must be defined outside the class.
- **Static member function** — Can access only static members and is called as `Class::fn()` without an object.
- **Array of objects** — Declare many objects like `Employee e[10];`; each element is a separate object.
- **Objects as function arguments** — Pass by value (copy), by reference or by pointer, e.g. `Time add(Time t1, Time t2)`.
- **Friend function** — A non-member function that can access private members; declared with the `friend` keyword.
- **Returning objects** — A function can return an object by value, e.g. a new `Complex` holding the sum.
- **Access specifiers** — `private` (default for class) hides data, `public` exposes the interface, `protected` allows derived access.
- **Class vs struct** — Members of a `class` are private by default; members of a `struct` are public.
- **Memory for objects** — Data members get separate memory per object; member functions are stored once and shared.
- **Private member function** — A helper function callable only from inside the class.
- **Const member function** — Declared with `const` after the parameter list and promises not to modify the object.
- **Nested class** — A class defined inside another class, with its scope limited to the outer class.
- **Friend class** — If class `A` is a friend of `B`, all member functions of `A` can access `B`'s private data.
- **Properties of friend functions** — Not in the class scope, called without an object, and take objects as arguments.
- **Local class** — A class defined inside a function and usable only there.

### Constructors and Destructors
- **Constructor** — Special function with the class name and no return type; auto-called when an object is created.
- **Parameterized constructor** — Takes arguments so objects start with different values.
- **Multiple constructors (overloading)** — Several constructors with different parameter lists in one class.
- **Constructor with default arguments** — One constructor that works with zero, some or all arguments supplied.
- **Copy constructor** — Initializes a new object from an existing one, with signature `X(const X &obj)`.
- **Dynamic constructor** — Allocates memory with `new` inside the constructor, e.g. for strings of varying length.
- **Destructor** — Named `~Class();`; auto-called when an object dies, used to release resources, and cannot be overloaded.
- **Default constructor** — Takes no arguments; the compiler supplies one only if you define no constructor.
- **Constructor properties** — Same name as class, no return type, usually public, and cannot be virtual or static.
- **Initialization list** — Syntax `Class(int a) : x(a) { }` that initializes members before the body runs.
- **When the copy constructor is called** — On initializing from another object, passing by value and returning by value.
- **Shallow vs deep copy** — Shallow copies pointer addresses and risks double deletion, while deep copies the pointed-to data.
- **Order of constructor and destructor calls** — Objects are constructed in order of declaration and destroyed in reverse.
- **Implicit constructor call** — `Class obj(5);` calls it directly, while `Class obj = Class(5);` calls it explicitly.

### Inheritance
- **Introduction** — Creating new classes from existing ones to reuse code.
- **Defining a derived class** — `class D : public B { ... };` with `public`, `protected` or `private` mode.
- **Single inheritance** — One base class and one derived class.
- **Protected access specifier** — Members are hidden from outside but accessible to derived classes.
- **Multilevel inheritance** — A chain: `A` to `B` to `C`, where `C` inherits from `B` which inherits from `A`.
- **Multiple inheritance** — One derived class has two or more base classes.
- **Hierarchical inheritance** — Many derived classes share one base class.
- **Hybrid inheritance** — A combination of two or more inheritance types.
- **Virtual base class** — Declared with `virtual` so only one copy of the grandparent exists, solving the diamond problem.
- **Abstract class** — A class with at least one pure virtual function; it cannot be instantiated.
- **Constructors in derived classes** — Base constructor runs first, then derived; arguments are passed through the initialization list.
- **Visibility modes** — `public` keeps base access levels, `protected` makes public members protected, `private` makes all private.
- **Private members and inheritance** — Private base members are inherited but cannot be accessed directly by the derived class.
- **Ambiguity in multiple inheritance** — Same member name in two bases needs `base::member` to resolve.
- **Diamond problem** — Two paths to one grandparent give duplicate copies, fixed by virtual base classes.
- **Order of constructors** — Base classes run first in the order they are listed, then the derived class.
- **Order of destructors** — The derived destructor runs first, then base destructors in reverse order.
- **Overriding vs overloading** — Overriding redefines a base function in a derived class; overloading uses different signatures in one scope.
- **Why inheritance** — Code reuse, extensibility and a natural is-a relationship.

### Operator Overloading and Type Conversions
- **Defining operator overloading** — Giving an operator a new meaning for user types using `operator+` style functions.
- **Overloading `++` and `--`** — `operator++()` is prefix and `operator++(int)` is postfix; the dummy `int` tells them apart.
- **Rules for overloading** — Cannot overload `::`, `.`, `.*`, `?:`, `sizeof`; cannot create new operators or change precedence.
- **Type conversions** — Basic to class via constructor, class to basic via an operator type function.
- **Operator function forms** — Written as a member function or as a friend function.
- **Unary operator overloading** — A member takes no arguments, e.g. `operator-()` for unary minus.
- **Binary operator overloading** — A member takes one argument (the right operand), while a friend takes two.
- **Member vs friend operator** — Left operand must be an object for a member; use a friend when it is a built-in type.
- **Return type of `++` and `--`** — Prefix returns a reference to the updated object, postfix returns the old value as a copy.
- **Class to class conversion** — Use a constructor in the destination class or a conversion operator in the source class.

### Exception Handling
- **Basics of exception handling** — Handles run-time errors (divide by zero, bad input) without crashing the program.
- **Mechanism** — Risky code goes in `try`, `throw` raises the error, and `catch` handles it by type.
- **Templates (in objectives)** — Generic functions and classes written once using `template<class T>`.
- **`try` block** — Encloses the code that might throw an exception.
- **`throw` statement** — Raises an exception of any type, such as `int`, `char*` or a class.
- **`catch` block** — Handles an exception whose type matches its parameter.
- **Multiple `catch` blocks** — Several handlers for different types; the first match runs.
- **Catch-all handler** — `catch(...)` catches any type of exception.
- **Rethrowing** — A bare `throw;` inside `catch` passes the exception to an outer handler.
- **Uncaught exception** — If nothing matches, `terminate()` is called and the program aborts.
- **Why exceptions over error codes** — They separate error handling from normal logic and cannot be silently ignored.

### Pointers and Virtual Functions
- **Pointer to object** — Holds an object's address and uses `->` to reach members, e.g. `p->show();`.
- **`this` pointer** — Implicit pointer to the object that called the member function.
- **Pointer to derived class** — A base pointer can point to a derived object but sees only base members unless they are virtual.
- **Virtual function** — Declared with `virtual` in the base class so a base pointer calls the derived version at run time.
- **Pure virtual function** — Declared as `virtual void f() = 0;` with no body, forcing derived classes to define it.
- **Pointer to base class** — Base class pointer can hold the address of any derived object.
- **Early vs late binding** — Early (static) binding is resolved at compile time; late (dynamic) binding is resolved at run time via `virtual`.
- **Compile-time vs run-time polymorphism** — Overloading is compile time, while virtual functions give run time.
- **`vtable` and `vptr`** — Each class with virtual functions has a table of function addresses, and each object holds a hidden pointer to it.
- **Rules for virtual functions** — Must be members, cannot be static, and signatures must match in the derived class.
- **Virtual destructor** — Needed so deleting a derived object through a base pointer runs the right destructor.
- **Abstract class and pure virtual** — Defines an interface; derived classes must override all pure virtuals to be instantiable.
- **Pointer to object array** — `p++` moves to the next object, and `p[i]` or `*(p+i)` reads an element.
- **`new` with objects** — `Class *p = new Class(args);` allocates an object on the heap, and `delete p;` destroys it.

### Lab Experiments – Part A
- **Exp 1: BankAccount** — Class with name, account number and balance; functions to initialize, deposit, withdraw (check balance) and display.
- **Exp 2: COMPLEX ADD** — Overloaded `ADD(int, Complex)` and `ADD(Complex, Complex)` written as friend functions returning a `Complex`.
- **Exp 3: Time class** — Hours and minutes with a function taking `Time` objects as arguments and normalizing 60 minutes into 1 hour.
- **Exp 4: Employee array** — `Eno`, `Ename` and salary; read `N` employees into an array of objects and print each.
- **Exp 5: Derived constructors** — Base constructor takes a parameter, and the derived constructor passes it via an initialization list.

### Lab Experiments – Part B
- **Exp 6: Constructor overloading** — Class `sample` (`int`, `char`, `float`) with default, parameterized, copy and default-argument constructors.
- **Exp 7: Dynamic constructor (`STRNG`)** — Allocate memory with `new` for the string, include display and concatenate two objects' strings, free it in the destructor.
- **Exp 8: Hierarchical inheritance** — A base `Student` class with several derived classes, each displaying its own student details.
- **Exp 9: Virtual `display_area()`** — Base `Shape` holds `x` and `y`; `Rectangle` gives `x*y` and `Triangle` gives `0.5*x*y` via a base pointer.
- **Exp 10: Complex `+` and `-`** — Overload `operator+` and `operator-` on a `Complex` class with read and display functions.

---


