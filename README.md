# Data Analysis with Pandas

A hands-on pandas course where the core lessons use a single shared dataset (`nba.csv`, a collection of NBA players). The notebooks are meant to be run in **Visual Studio Code**.

## Prerequisites

- **Python 3.11 or newer** — install from [python.org](https://www.python.org/downloads/) (on Windows, tick *"Add Python to PATH"*).
- **Visual Studio Code** — install from [code.visualstudio.com](https://code.visualstudio.com/).
- VS Code extensions:
  - **Python** (`ms-python.python`)
  - **Jupyter** (`ms-toolsai.jupyter`)

## Setup

1. Clone this repository and open the folder in VS Code:
   ```bash
   git clone <your-repo-url>
   cd <repo-folder>
   code .
   ```
2. (Recommended) Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```
3. Install the required packages:
   ```bash
   pip install pandas matplotlib jinja2 openpyxl ipykernel
   ```

## Required packages

| Package | Why it's needed |
| --- | --- |
| `pandas` | Core library used in every notebook |
| `matplotlib` | Charts in **13 – Visualization** and gradients in **14 – Table Styling** |
| `jinja2` | Powers the `DataFrame.style` tables in **14 – Table Styling** |
| `openpyxl` | Reading/writing Excel files in **12 – Input and Output** |
| `ipykernel` | Lets VS Code run the notebooks against your Python interpreter |

## Running the notebooks

1. Open any `.ipynb` file (a good starting point is `04 - DataFrames I - Introduction.ipynb`).
2. Click **Select Kernel** at the top-right and choose your Python 3.11+ interpreter (the `.venv` if you created one).
3. Run cells with `Shift + Enter`, or click **Run All** to run the whole notebook.

> Keep the notebooks and data files together in this folder so that paths like `pd.read_csv("nba.csv")` resolve correctly.

## Notes

- **12 – Input and Output** downloads a file from a URL, so that notebook needs an internet connection when run.
