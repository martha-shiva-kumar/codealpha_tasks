# CodeAlpha Python Programming Internship Tasks

A collection of four core Python projects built during the CodeAlpha Python Programming Internship, demonstrating CLI game logic, financial portfolio calculation, file/task automation, and conversational rule-based routing.

## Project Summary

| Task | Folder & Script | Objective | Key Implementation Details |
| :--- | :--- | :--- | :--- |
| **Task 1: Hangman Game** | `Task1_Hangman/hangman.py` | Interactive command-line word guessing game | Tracks guessed letters, remaining attempts, and dynamic word-mask state in a loop until win/loss termination. |
| **Task 2: Stock Portfolio Tracker** | `Task2_StockPortfolio/stock_portfolio.py` | Calculate total investment value across stock holdings | Maps ticker symbols to reference stock prices, aggregates multi-share totals, and exports portfolio summaries. |
| **Task 3: Task Automation** | `Task3_Automation/automation.py` | Automate repetitive local file/data processing workflows | Uses Python standard library modules (`os`, `shutil`, `re`) to scan, organize, or extract structured data without manual intervention. |
| **Task 4: Basic Chatbot** | `Task4_Chatbot/chatbot.py` | Rule-based conversational CLI assistant | Parses normalized user text inputs against predefined intent patterns to return contextual responses in real time. |

## Tech Stack
* **Language:** Python 3 (Standard Library: `random`, `os`, `shutil`, `re`, `csv`)

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/martha-shiva-kumar/codealpha_tasks.git](https://github.com/martha-shiva-kumar/codealpha_tasks.git)
   cd codealpha_tasks
Run each task script individually using Python 3:
# Task 1: Hangman Game
python Task1_Hangman/hangman.py

# Task 2: Stock Portfolio Tracker
python Task2_StockPortfolio/stock_portfolio.py

# Task 3: Task Automation
python Task3_Automation/automation.py

# Task 4: Basic Chatbot
python Task4_Chatbot/chatbot.py
