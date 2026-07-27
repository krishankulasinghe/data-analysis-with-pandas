# Data Analysis with Pandas

A hands-on Pandas course built as 15 notebooks for **Visual Studio Code**. Many of the core DataFrame lessons use `nba.csv`, while other lessons use the included Pokemon, stock-market, ecommerce, library, visualization, and input/output datasets.

## Prerequisites

- **Python 3.11 or newer** — install from [python.org](https://www.python.org/downloads/) (on Windows, select **Add python.exe to PATH**).
- **Visual Studio Code** — install from [code.visualstudio.com](https://code.visualstudio.com/).
- VS Code extensions:
  - **Python** (`ms-python.python`)
  - **Jupyter** (`ms-toolsai.jupyter`)

## Setup

1. Clone this repository and open the folder in VS Code:
   ```bash
   git clone https://github.com/krishankulasinghe/data-analysis-with-pandas.git
   cd data-analysis-with-pandas
   code .
   ```
   Alternatively, open the cloned `data-analysis-with-pandas` folder with **File > Open Folder** in VS Code.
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
   python -m pip install "pandas>=3.0,<4.0" matplotlib jinja2 openpyxl ipykernel
   ```

## Required packages

| Package | Why it's needed |
| --- | --- |
| `pandas>=3.0,<4.0` | Core library used throughout the course; examples demonstrate Pandas 3 behavior |
| `matplotlib` | Charts in **13 – Visualization** and gradients in **14 – Table Styling** |
| `jinja2` | Powers the `DataFrame.style` tables in **14 – Table Styling** |
| `openpyxl` | Reading/writing Excel files in **12 – Input and Output** |
| `ipykernel` | Lets VS Code run the notebooks against your Python interpreter |

## Running the notebooks

1. Start with `01 - Installation and Setup.ipynb`, then continue through the numbered notebooks in order. Beginners should complete `02 - Python Crash Course.ipynb` before the Pandas lessons.
2. Click **Select Kernel** at the top-right and choose your Python 3.11+ interpreter (the `.venv` if you created one).
3. Run cells with `Shift + Enter`, or click **Run All** to run the whole notebook.

> Keep the notebooks and data files together in this folder so that paths like `pd.read_csv("nba.csv")` resolve correctly.

## Notes

- **12 – Input and Output** downloads a CSV file from a URL, so that notebook needs an internet connection for those examples.
- Some examples in **12 – Input and Output** write CSV and Excel files into the project folder.
