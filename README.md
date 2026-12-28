# 📊 Functional Treat: Data Analyzer and Transformer Program

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CLI-222222?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2ea44f?style=for-the-badge)

## 📖 Project Description

**Functional Treat: Data Analyzer and Transformer Program** is a menu-driven Python CLI application for entering, inspecting, filtering, sorting, and analyzing 1D numerical datasets. It demonstrates core functional programming concepts in Python, including recursion, lambda expressions with `filter()`, `*args` and `**kwargs` signatures, tuple unpacking for multiple return values, and shared state management.

## ✨ Features

- 📥 Input 1D numerical arrays (space-separated integers)
- 📋 Display data summary (count, min, max, sum, average)
- 🔁 Calculate factorials recursively (`calculate_factorial`)
- 🔎 Filter values using `lambda` and `filter()` against a threshold
- ↕️ Sort datasets in ascending or descending order
- 📈 Retrieve and display dataset statistics via tuple returns
- 🚪 Menu-driven CLI loop with clean exit

## 🛠️ Technologies Used

- **Python 3.x**
- Functions (`*args`, `**kwargs`, multiple return values)
- Recursion
- Lambda functions & built-ins (`len`, `min`, `max`, `sum`, `sorted`, `filter`)
- Lists & CLI I/O

## 📥 Installation & Execution

### Prerequisites
Install **Python 3.x**.

### Run the Program
1. Place `function treat.py` and `function treat.png` in the same project directory.
2. Open a terminal in that folder and run:

```bash
python "function treat.py"
```

## ▶️ Usage

1. Choose **1** to enter space-separated integers (e.g., `10 20 30 40 50`).
2. Choose **2** to view the data summary.
3. Choose **3** to compute a factorial recursively.
4. Choose **4** to filter values meeting the threshold.
5. Choose **5** to sort in ascending or descending order.
6. Choose **6** to view dataset statistics.
7. Choose **7** to exit.

## 📁 Project Structure

```text
Functional-Treat/
├── function treat.py
├── function treat.png
└── README.md
```

## 🔄 Flowchart

```text
                 ┌───────────────┐
                 │     START     │
                 └───────┬───────┘
                         ▼
              ┌─────────────────────┐
              │ Display Main Menu   │
              └──────────┬──────────┘
                         ▼
                 ┌───────────────┐
                 │ Enter Choice  │
                 └───────┬───────┘
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
   Input / Summary  Factorial / Filter  Sort / Stats
        └────────────────┼────────────────┘
                         ▼
                  ┌─────────────┐
                  │  Exit (7)?  │
                  └──────┬──────┘
                    No   │   Yes
        ┌────────────────┘   ▼
        ▼                 ┌─────┐
  Display Menu            │ END │
                          └─────┘
```

## 📸 Screenshot & Sample Output

![Functional Treat Output](function%20treat.png)

```text
Welcome to the Data Analyzer and Transformer Program
...
Factorial of 5 is : 120
Filtered Data:
30, 40, 50
Ascending Order
10, 20, 30, 40, 50
Descending Order
50, 40, 30, 20, 10
```

## 🚀 Future Improvements

- Add input validation (`try/except` for non-integer inputs and empty datasets)
- Persist datasets and export summaries to CSV or JSON
- Add unit tests (`pytest`) for recursion, filtering, and sorting
- Replace module-level mutable state with a class or explicit state passing

## 👨‍💻 Author

- **Name:** Armin Khareghat
- **Course:** Python Programming
- **Project:** Functional Treat — Data Analyzer and Transformer Program

## 📄 License

Created for educational and learning purposes.