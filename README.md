# Student Grade Calculator

**Author:** Ayush Singh  
**Module:** Week 2 — Making Decisions & Repeating Tasks in Python

## Project Overview

The **Student Grade Calculator** is a beginner-friendly Python command-line application that takes a student's name and marks (`0–100`), validates the inputs against invalid entries, assigns the corresponding letter grade using `if-elif-else` conditional logic, and displays a formatted report with an encouraging message.

**Goals & Objectives:**
- Implement decision-making using `if-elif-else` statements and comparison operators.
- Handle invalid inputs cleanly using `while` loops and `try`/`except` error handling so the program does not crash.
- Organize code into small, reusable functions following a clear Day 1–Day 5 build progression.
- Document test cases, validation behavior, and sample terminal outputs in a clean GitHub repository.

## Setup Instructions

### 1. Prerequisites
- **Python 3.x** installed on your system
- **Visual Studio Code** (or any terminal such as Command Prompt or PowerShell)
- **No external packages required** — the script uses only Python built-in features.

### 2. Verify Python Configuration
Open your terminal in VS Code (or Windows Command Prompt) and check that Python is accessible from `PATH`:

```bash
python --version
```

If Python is not installed yet, download Python 3 from `python.org`, enable **"Add python.exe to PATH"** during setup, and reopen the terminal.

### 3. Clone or Set Up the Project Folder
```bash
git clone [https://github.com/your-username/student-grade-calculator.git](https://github.com/your-username/student-grade-calculator.git)
cd student-grade-calculator
```

*(If you are running it locally before pushing to GitHub, open your `student-grade-calculator` folder directly in VS Code.)*

### 4. Run the Program
```bash
python grade_calculator.py
```

Enter a non-empty student name and a numeric score between `0` and `100` when prompted.

## Code Structure

```text
student-grade-calculator/
├── README.md
├── grade_calculator.py
├── test_cases.txt
└── screenshots/
    ├── grade_b_priya.png
    ├── grade_a_and_boundaries.png
    └── input_validation.png
```

| File / Folder | Description |
| :--- | :--- |
| `grade_calculator.py` | Main script structured in five commented milestones (Day 1–Day 5) covering rules, input, grading logic, validation loops, and formatted output. |
| `test_cases.txt` | Documented test scenarios covering every grade band, boundary scores, decimal marks, and invalid inputs. |
| `screenshots/` | Terminal screenshots showing working grade calculations and validation retries. |
| `README.md` | Complete project documentation, setup instructions, and architecture overview. |

### Day-by-Day Build Layout Inside `grade_calculator.py`
- **Day 1 — Understand Grading System:** Documents the `A–F` mark ranges and corresponding encouraging messages at the top of the file.
- **Day 2 — Create Input System:** Defines raw input helper functions (`get_student_name()` and `get_raw_marks()`).
- **Day 3 — Add Grading Logic:** Implements `calculate_grade(marks)` using `if-elif-else` conditions.
- **Day 4 — Add Validation & Loop:** Wraps inputs in `while True` loops (`get_valid_name()` and `get_valid_marks()`) with range checks and `try`/`except ValueError` error handling.
- **Day 5 — Create Final Program:** Adds mark formatting (`format_marks()`), result printing (`display_result()`), and the `main()` entry point.

## Technical Details

### Grading Logic

| Marks Range | Condition Checked | Grade | Encouraging Message |
| :--- | :---: | :---: | :--- |
| 90 – 100 | `marks >= 90` | **A** | Outstanding work! Keep aiming high! 🌟 |
| 80 – 89 | `marks >= 80` | **B** | Very Good! Keep it up! 👍 |
| 70 – 79 | `marks >= 70` | **C** | Good job! You're on the right track — keep pushing! 💪 |
| 60 – 69 | `marks >= 60` | **D** | Nice effort! With a bit more practice, you can climb higher! 📚 |
| 0 – 59 | `else` | **F** | Don't give up! Review the concepts and bounce back stronger! 🚀 |

**Why top-down ordering matters:** Conditions are evaluated from highest (`>= 90`) to lowest (`else`). Because `elif` stops at the first matching condition, a score like `85` fails `>= 90`, matches `>= 80`, and returns grade **B** without needing separate upper-bound checks on each branch. Decimal values such as `89.5` are supported cleanly and fall into **B** (`< 90` and `>= 80`).

### Functions Used

| Function | Day | Purpose | Key Concepts Used |
| :--- | :---: | :--- | :--- |
| `get_student_name()` | Day 2 | Prompts for and trims leading/trailing whitespace from the student name | `input()`, `.strip()` |
| `get_raw_marks()` | Day 2 | Prompts for and trims the raw marks string | `input()`, `.strip()` |
| `calculate_grade(marks)` | Day 3 | Maps validated numeric marks to `(grade, message)` | `if-elif-else`, comparison operators, tuple return |
| `get_valid_name()` | Day 4 | Re-prompts until a non-empty student name is entered | `while True`, truthiness check |
| `get_valid_marks()` | Day 4 | Parses marks as `float` and ensures `0 <= marks <= 100` | `while True`, `try`/`except ValueError`, `continue`, chained comparison |
| `format_marks(marks)` | Day 5 | Formats whole numbers without `.0` (e.g., `85`) while keeping decimals (e.g., `89.5`) | `.is_integer()`, conditional expression |
| `display_result(name, marks, grade, message)` | Day 5 | Prints the formatted result summary | f-strings, `.upper()` |
| `main()` | Day 5 | Coordinates input, grade calculation, and display | Function composition, `if __name__ == "__main__":` |

### Data Types & Input Validation Flow
- **Data types:** Names are stored as `str`; marks are read as `str`, parsed to `float` for decimal support, and formatted back to `str` for display; grades and messages are returned together as a 2-item `tuple` `(grade, message)`.
- **Empty or whitespace-only name:** Stripped by `.strip()` inside `get_student_name()` so `if name:` catches blanks and repeats the `while True` prompt.
- **Non-numeric marks (e.g., `abc`):** Caught by `except ValueError`, printing a numeric error message and skipping to the next iteration with `continue`.
- **Out-of-range marks (e.g., `-5`, `105`):** Rejected by `0 <= marks <= 100` (which also safely rejects `nan` and `inf`), keeping the user inside the validation loop until a valid score is entered.

### Sample Output

```text
Enter student name: Priya
Enter marks (0-100): 85

📊 RESULT FOR PRIYA:
Marks: 85/100
Grade: B
Message: Very Good! Keep it up! 👍
```

## Visual Documentation

Add the three captured terminal screenshots inside the `screenshots/` folder using the filenames below so they render automatically on GitHub:

### Standard Grade Calculation (Grade B)
![Sample run for Priya with marks 85 producing Grade B](screenshots/grade_b_priya.png)

### Grade A & Boundary Values
![Boundary tests for Grade A and threshold transitions](screenshots/grade_a_and_boundaries.png)

### Input Validation & Error Handling
![Validation loop rejecting blank names, text, negative numbers, and marks over 100](screenshots/input_validation.png)
