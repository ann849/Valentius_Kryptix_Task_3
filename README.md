# Valentius_Kryptix_Task_3


# DS-3: Real-World Laptop Dataset Cleaning & Preprocessing

An end-to-end data cleaning and preprocessing pipeline built in Python and Pandas for the **Valentius Kryptix Data Science Internship (Milestone DS-3)**.

This project transforms a raw, uncleaned laptop specification and pricing dataset (`1,303 rows × 12 columns`) into a reliable, model-ready dataset (`1,226 rows × 29 columns`) with **zero missing values** and **zero duplicate records**, documenting every decision with domain logic and statistical inspection.

---

## Repository Contents

* **`DS_3.ipynb`** — Main Jupyter/Colab notebook with step-by-step code, IQR box plots, before/after summary comparisons, and detailed Markdown explanations for each cleaning choice.
* **`laptopData.csv`** — Raw dataset containing duplicate scrapes, completely blank rows, `"?"` placeholder strings, unit-suffixed text fields, and hardware scraping errors.
* **`cleaned_laptop_data.csv`** — Final cleaned, imputed, outlier-resolved, and encoded dataset ready for downstream modeling or analysis.

---

## Key Cleaning Steps & Justifications

1. **Structural & Duplicate Removal (`1,303 → 1,244` rows)**
   * Dropped the redundant `Unnamed: 0` CSV index column first so artificial row IDs would not mask identical records.
   * Removed **30 completely blank rows** (`all NaN`), dropping missing cells from `360` to `3`.
   * Identified and dropped **29 exact duplicate scrapes** (`keep="first"`), leaving `1,244` unique listings.

2. **Hidden Null Standardization & Type Parsing**
   * Converted hidden `"?"` placeholders in `Inches`, `Memory`, and `Weight` to standard `np.nan`.
   * Stripped unit text (`GB`, `kg`) and converted `Inches`, `Ram_GB`, and `Weight_kg` to proper numeric data types.

3. **Column-by-Column Missing Value Imputation (`3 → 0` missing cells)**
   * **`Weight_kg` (1 missing — Dell Ultrabook):** Imputed with the **median weight grouped by `TypeName` (`Ultrabook`)** rather than the global median to avoid distortion from heavier gaming laptops.
   * **`Inches` (1 missing — Dell Workstation):** Imputed with the **mode screen size grouped by `TypeName` (`Workstation`)**, preserving standard manufacturing screen dimensions (`15.6"`).
   * **`Memory` (1 missing — Dell 16GB Notebook):** Imputed with the **mode storage configuration grouped by `(TypeName, Ram_GB)`**, matching realistic hardware pairings.

4. **Outlier Detection via IQR & Domain Logic (`1,244 → 1,226` rows)**
   * **Removed 18 impossible hardware errors:** Dropped 9 rows with screen sizes between `24.0"` and `35.6"` (likely centimeters recorded as inches) and 9 rows with impossible weights (`0.0002 kg` and `5.4 kg`–`11.1 kg` shipping/decimal errors).
   * **Retained valid high-end extremes:** Kept legitimate high-RAM (`16GB`–`64GB`), heavy `17.3"` gaming laptops (`3.6 kg`–`4.7 kg`), and high-priced workstations (up to `₹324,955`) to preserve real market variance.

5. **Text Standardization & Categorical Encoding (`11 → 29` columns)**
   * Standardized `"Mac OS X"` into `"macOS"` so identical operating system families were not split across separate categories.
   * Applied **Ordinal Encoding** (`0`–`9`) to `Ram_GB` (`1GB` through `64GB`) to preserve the strict physical ordering of memory tiers.
   * Grouped rare brands (`<1.5%` share) into `"Other"` before applying **One-Hot Encoding** (`drop_first=True`) to `Company_Grouped`, `TypeName`, and `OpSys`.

---

## Before vs. After Comparison

| Metric | Raw Dataset (`laptopData.csv`) | Cleaned & Encoded (`cleaned_laptop_data.csv`) |
| :--- | :---: | :---: |
| **Row Count** | 1,303 | 1,226 |
| **Column Count** | 12 | 29 |
| **Total Missing Cells** | 360 | 0 |
| **Exact Duplicate Rows** | 29 | 0 |
| **Screen Size (`Inches`) Range** | 10.1" – 35.6" (std: 1.97) | 10.1" – 18.4" (std: 1.43) |
| **Weight (`Weight_kg`) Range** | 0.0002 kg – 11.10 kg (std: 0.81) | 0.69 kg – 4.70 kg (std: 0.67) |

---

## Tools & Libraries

* **Python 3**
* **Pandas & NumPy** — Data wrangling, group-based imputation, IQR outlier filtering, and categorical encoding
* **Matplotlib & Seaborn** — Visual outlier inspection via box plots
* **Google Colab / Jupyter Notebook** — Interactive analysis and documented workflow

---

## How to Run Locally

```bash
git clone [https://github.com/ann849/YOUR_REPO_NAME.git](https://github.com/ann849/YOUR_REPO_NAME.git)
cd YOUR_REPO_NAME
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook DS_3.ipynb
