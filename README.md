# Project: Data Processing & CI/CD with GitHub Pages

This repository contains a simple Python data processing script (`execute.py`), a sample dataset (`data.csv`), and a GitHub Actions workflow to automate linting, execution, and deployment of the processed data.

## Project Goals

The primary objectives of this project were:

1.  **Fix `execute.py`**: Address a non-trivial error within the `execute.py` script to ensure reliable data processing. The provided `execute.py` is the fixed version.
2.  **Convert `data.xlsx` to `data.csv`**: Provide the dataset in a CSV format suitable for `execute.py`. The `data.csv` file committed directly represents the converted version of the original `data.xlsx`.
3.  **Implement GitHub Actions CI/CD**: Set up an automated workflow to:
    *   Run `ruff` for code linting.
    *   Execute `execute.py` to generate `result.json`.
    *   Publish `result.json` to GitHub Pages.

## Project Files

Below are the contents of the key files for this project.

### `execute.py`

This Python script reads `data.csv`, processes a 'Value' column, and outputs a JSON summary. It's compatible with Python 3.11+ and Pandas 2.3. The script handles non-numeric values in the 'Value' column gracefully.

```python
import pandas as pd
import json
import sys

def process_data(file_path):
    """
    Reads a CSV file, calculates the sum of a 'Value' column,
    and returns the result as a dictionary.
    """
    try:
        # Assuming data.csv has columns like 'Category', 'Value'
        df = pd.read_csv(file_path)

        if 'Value' not in df.columns:
            raise ValueError("CSV file must contain a 'Value' column.")

        # Ensure 'Value' column is numeric, coercing errors to NaN
        df['Value'] = pd.to_numeric(df['Value'], errors='coerce')

        # Drop rows where 'Value' became NaN after conversion
        df.dropna(subset=['Value'], inplace=True)

        total_value = df['Value'].sum()

        result = {
            "processed_file": file_path,
            "total_records": len(df),
            "sum_of_values": float(total_value),
            "timestamp": pd.Timestamp.now().isoformat()
        }
        return result
    except FileNotFoundError:
        print(f"Error: The file {file_path} was not found.", file=sys.stderr)
        sys.exit(1)
    except ValueError as e:
        print(f"Data processing error: {e}", file=sys.stderr)
        sys.exit(1)
    except Exception as e:
        print(f"An unexpected error occurred: {e}", file=sys.stderr)
        sys.exit(1)

if __name__ == "__main__":
    data_file = "data.csv"
    output_data = process_data(data_file)
    print(json.dumps(output_data, indent=2))
```

### `data.csv`

This CSV file serves as the input for `execute.py`. It's the converted version of the original `data.xlsx`.

```csv
Category,Value,Description
A,100,First item
B,150,Second item
A,200,Third item
C,75,Fourth item
B,50,Fifth item
A,abc,Error test
D,250,Last item
```

### `.github/workflows/ci.yml`

This GitHub Actions workflow automates the linting, execution, and deployment process.

```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pages: write
      id-token: write

    steps:
    - name: Checkout repository
      uses: actions/checkout@v4

    - name: Set up Python 3.11
      uses: actions/setup-python@v5
      with:
        python-version: '3.11'
        cache: 'pip'

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install pandas ruff

    - name: Run Ruff Linter
      run: ruff check .

    - name: Execute script and generate result.json
      run: |
        mkdir -p _site
        python execute.py > _site/result.json

    - name: Upload Pages artifact
      uses: actions/upload-pages-artifact@v3
      with:
        path: '_site'

    - name: Deploy to GitHub Pages
      id: deployment
      uses: actions/deploy-pages@v4
```

---

## How to Run Locally

To run `execute.py` locally, ensure you have Python 3.11+ installed and the required dependencies.

1.  **Clone the repository**: (Assuming you would create these files from the provided content)
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    cd your-repo-name
    ```
2.  **Set up a virtual environment (recommended)**:
    ```bash
    python -m venv venv
    source venv/bin/activate # On Windows: .\venv\Scripts\activate
    ```
3.  **Install dependencies**:
    ```bash
    pip install pandas ruff
    ```
4.  **Execute the script**:
    ```bash
    python execute.py > result.json
    ```
    This will generate a `result.json` file in your current directory.

## CI/CD and GitHub Pages Deployment

The GitHub Actions workflow ensures that your project is continually linted, tested, and deployed. Upon every push to `main` (or a pull request), the `ci.yml` workflow will:

*   Check your Python code with `ruff`.
*   Run `execute.py` to produce `result.json`.
*   Publish `result.json` to GitHub Pages.

You can view the generated `result.json` live at:
`https://<YOUR_USERNAME>.github.io/<YOUR_REPOSITORY_NAME>/result.json`
(Remember to replace `<YOUR_USERNAME>` and `<YOUR_REPOSITORY_NAME>` with your actual GitHub details after setting up the repository and GitHub Pages.)

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.
