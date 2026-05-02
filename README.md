# 🧪 Automated UI Testing – Pixelssuite Website

## 📌 Project Overview

This project is developed as part of **IT3040 – ITPM Assignment 1 (Option 2)**.
The objective is to perform **functional and usability testing** on the website:

👉 https://www.pixelssuite.com/

This repository contains:

* Manual test cases
* Automated test script using Playwright
* Execution results

---

## 🎯 Objective

To verify the **preview functionality** of the image processing feature using an automated test scenario with a PNG file.

---

## 🧰 Technologies Used

* Python 3.11
* Playwright
* OpenPyXL
* VS Code

---

## ⚙️ Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/pireethika-r/test_automation_ui
cd test_automation_ui
```

### 2. Install Dependencies

```bash
pip install playwright openpyxl
```

### 3. Install Browser (Optional)

```bash
playwright install
```

> Note: If browser download fails, the script uses installed Google Chrome.

---

## 🚀 How to Run the Automation

```bash
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000
```

---

## 🧪 Automated Test Scenario

* **Feature Tested:** Image Format Conversion
* **Input:** Upload PNG image
* **Expected Result:** Image preview should be displayed
* **Actual Result:** Preview displayed successfully
* **Status:** PASS

---

## 📊 Output Files

After execution, the following files are generated:

* `execution_results.csv` → Contains test results
* `results/preview_pass.png` → Screenshot of successful test

---

## 📁 Project Structure

```
test_automation_ui/
│── image_preview_test.py
│── execution_results.csv
│── sample.png
│── results/
│   └── preview_pass.png
```

---

## ⚠️ Notes

* The automation verifies only **UI preview functionality**
* Backend, performance, and security testing are out of scope
* Ensure Python 3.11 is installed

---

## 👨‍💻 Author

Pireethika R
Registration Number: IT23623118

---

## 📌 Submission

This repository is submitted as part of the **ITPM Assignment 1** coursework.
