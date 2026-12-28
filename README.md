# Student Management System V10.0

A simple, command-line-based Python application for managing student records. It allows users to add, delete, modify, and view student information (name, gender, and phone number) in an interactive menu.

## Features

- **Add Student Information**: Create a new student record with a name, gender, and phone number.
- **Delete Student Information**: Remove an existing student record by their assigned ID number.
- **Edit Student Information**: Update the name, gender, and phone number of an existing student.
- **Query All Student Information**: Display a formatted table of all stored student records with their corresponding ID numbers.
- **Exit Confirmation**: Safely exit the application with a confirmation prompt.

## Prerequisites

- Python 3.x installed on your system.

## How to Run

1. Open your terminal or command prompt.
2. Navigate to the directory containing the script (`student management information.py`).
3. Run the script using Python:

```bash
python "student management information.py"
```

## Usage

Once the program starts, you will see the main menu:

```text
==============================
Student Management System V10.0
1. Add Student Information
2.Delete Student Information
3.Edit Student Information
4.Query all student information
0. Exit the system
==============================
Please enter the number corresponding to the function:
```

Enter the number corresponding to the action you want to perform:

- **`1`**: Follow the prompts to enter the student's **name**, **gender**, and **phone number**.
- **`2`**: Enter the **ID number** (the `No.` shown when querying all students) of the student you wish to delete.
- **`3`**: Enter the **student ID** you want to edit, then provide the updated name, gender (`M/F`), and phone number.
- **`4`**: Prints a list of all currently saved students.
- **`0`**: Prompts you to confirm if you want to quit (`Yes` or `No`).

## Limitations & Notes

- **In-Memory Storage**: Student data is stored in a Python list (`stu_info`) while the program is running. All data will be lost once you exit the application.
- **Input Validation**: The script assumes valid numeric input for IDs when deleting or modifying records. Entering an invalid number or an out-of-range ID may raise an error.