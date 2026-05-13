# NurseSync: Healthcare Staff Scheduling System

NurseSync is a robust Python-based terminal application designed to streamline nurse scheduling while ensuring strict adherence to labor regulations and rest requirements. It uses an SQLite database to maintain real-time tracking of staff hours, specialties, and shift history.

## 🌟 Key Features

* **Automated Validation:** Checks shift eligibility based on weekly hour limits (40h) and mandatory rest periods.
* **Intelligent Rest Logic:** * Standard shifts require at least **1 day** off.
    * 24-hour intensive shifts trigger a mandatory **3-day** recovery period.
* **Weekly Auto-Reset:** Automatically detects a new week based on the ISO calendar and resets current working hours.
* **Persistent Storage:** Uses SQLite to ensure no data is lost between sessions.
* **Reporting:** Generates a clean status report using `pandas` for management overview.

## 🛠️ Technical Stack

* **Language:** Python 3.x
* **Database:** SQLite3
* **Data Handling:** Pandas
* **Environment:** Jupyter Notebook / Google Colab or Local Terminal

## 🚀 How to Use

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/yourusername/NurseSync.git](https://github.com/yourusername/NurseSync.git)
    cd NurseSync
    ```

2.  **Install Dependencies:**
    ```bash
    pip install pandas
    ```

3.  **Run the Application:**
    Open the `.ipynb` file in VS Code or Jupyter, or convert it to a `.py` script and run:
    ```bash
    python NurseSync.py
    ```

## 📋 System Logic & Rules

| Rule Category | Condition | Constraint |
| :--- | :--- | :--- |
| **Weekly Limit** | Total hours per week | Max 40 Hours |
| **Standard Rest** | Shift < 24h | 1 Day Required |
| **Intensive Rest** | Shift = 24h | 3 Days Required |
| **New Week** | Date change (ISO week) | Hours reset to 0 |

## 🏗️ Database Schema

The system maintains two primary tables:
* `Nurses`: Stores personnel info, specialty, and cumulative hours.
* `Assignments`: Logs every successful shift assignment for auditing.

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
