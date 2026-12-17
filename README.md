# STOR 664 — Input and Output Length in LLM Response Latency

## Data

The original GPTRC v2 workbook is included at `data/raw/classified_questions_updated.xlsx` (Sheet1).

- Dataset: https://doi.org/10.17632/wfmj9bknd7.2
- Associated article: https://doi.org/10.1016/j.dib.2025.112291

## Software and Execution

### Software Requirements

Python 3.12 is recommended. The required Python packages are listed in `requirements.txt`. The notebooks can be executed using JupyterLab or VS Code with Jupyter support.

### Local Execution

1. Extract the ZIP archive and open a terminal in the extracted project directory.

2. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

3. Activate the virtual environment.

   Windows (PowerShell):

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   macOS/Linux:

   ```bash
   source .venv/bin/activate
   ```

4. Install the required packages:

   ```bash
   python -m pip install -r requirements.txt
   python -m pip install ipykernel
   ```

5. Open the project directory in JupyterLab or VS Code and select the virtual environment as the notebook kernel. Ensure that the kernel's working directory is the project root and leave `PROJECT_DIR = ''` unchanged in each notebook.

6. Execute all cells in each notebook in the following order:

   | Notebook | Purpose |
   |---|---|
   | `01_Prepare_Data.ipynb` | Data preparation and transformations |
   | `02_Explore.ipynb` | Exploratory analysis and figures |
   | `03_Regression.ipynb` | Regression, hypothesis testing, and effect estimation |
   | `04_Diagnostics.ipynb` | Model diagnostics and sensitivity analyses |

### Alternative Environment Setup Using uv

Users with `uv` installed may replace steps 2–4 with:

```bash
uv venv --python 3.12
uv pip install -r requirements.txt
uv pip install ipykernel
```

Select the resulting `.venv` environment as the notebook kernel and proceed with execution.

## Reproducibility

All primary regression estimates use the complete cleaned dataset. Data preparation, statistical analyses, and figure generation are performed by the included notebooks using relative project paths.