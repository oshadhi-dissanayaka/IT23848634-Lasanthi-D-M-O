# Transliteration Accuracy Testing Automation

This project automates the testing of Singlish to Sinhala transliteration accuracy for the website [PixelSuite Chat Translator](https://www.pixelssuite.com/chat-translator).

## Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

## Installation

1. Install the required Python packages:
   ```bash
   pip install playwright openpyxl
   ```

2. Install Playwright browsers:
   ```bash
   playwright install chromium
   ```

## Project Structure

- `test_automation/`: Contains the automation script and the test cases.
  - `test_automation.py`: The main Playwright script for automation.
  - `Assignment 1 - Test cases.xlsx`: Excel file containing the 50 negative test cases and where results are recorded.

## Running the Tests

To run the automation and update the Excel results, execute the following command from the `test_automation/test_automation` directory:

```bash
python test_automation.py --headless
```

### Optional Arguments

- `--excel`: Path to the Excel file (default: `Assignment 1 - Test cases.xlsx`)
- `--wait-ms`: Time to wait for transliteration (default: 5000ms)
- `--retries`: Number of retries to capture output (default: 8)
- `--headless`: Run without showing the browser window.

## Test Cases

The project identifies 50 test cases where the system fails to correctly transliterate Chat-style Singlish into Sinhala. These cover all 24 Singlish input types specified in the assignment requirements.
