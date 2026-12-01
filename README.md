# 📘 R Programming: Exploring Data

> Group project for **MIS 302 – R Programming** at Becamex Business School, Eastern International University (EIU), Quarter 1, 2025–2026.
> Lecturer: Tran Bao Khuyen · **Group 3**

A step-by-step guide to working with data in **R** and **RStudio**: from understanding data frames, to importing and cleaning data, to exploring it with visualizations and checking it for bias.

📄 **Full slides:** [`MIS 302.pdf`](MIS%20302.pdf)

---

## 📑 Table of contents

| Part | Topic | Key packages / functions |
|:---:|---|---|
| I | [R Data Frames](#i-r-data-frames) | `data.frame`, `head()`, `str()`, `colnames()`, `mutate()`, `as_tibble()` |
| II | [Data Import](#ii-data-import) | `data()`, `readr`, `readxl` |
| III | [Data Cleaning](#iii-data-cleaning) | `here`, `skimr`, `janitor`, `dplyr`, `tidyr` |
| IV | [Take a Closer Look with Data](#iv-take-a-closer-look-with-data) | `Tmisc`, `SimDesign`, `themis` |

---

## I. R Data Frames

### 1.1 Introduction to data frames
A **data frame** is a collection of columns that puts data into a format that is easy to read and use.
Key rules:
- columns should be named;
- the data stored can be many different types;
- each column should contain the same number of data items.

<p align="center"><img src="images/01_intro_data_frames.png" width="800" alt="Introduction to data frames"/></p>

### 1.2 Working with data frames
Using the built-in **`diamonds`** dataset (from `ggplot2`), we walk through the basic functions for looking at a data frame.

**Step 1–2: Load the data.** Install `tidyverse`, load `ggplot2` and `diamonds`, then open the dataset.
<p align="center"><img src="images/02_load_diamonds.png" width="800" alt="Load diamonds dataset"/></p>

**Step 3: `head(diamonds)`** shows the first six rows.
<p align="center"><img src="images/03_head.png" width="800" alt="head()"/></p>

**Step 4: `str(diamonds)`** shows the structure: column types and sample values.
<p align="center"><img src="images/04_str.png" width="800" alt="str()"/></p>

**Step 5: `colnames(diamonds)`** lists the column names.
<p align="center"><img src="images/05_colnames.png" width="800" alt="colnames()"/></p>

**Step 6: `library(tidyverse)`** loads the tidyverse, which is needed before using `mutate()`.
<p align="center"><img src="images/06_load_tidyverse.png" width="800" alt="Load tidyverse"/></p>

**Step 7: `mutate(diamonds, carat_2 = carat * 100)`** creates a new column, `carat_2`.
<p align="center"><img src="images/07_mutate_new_column.png" width="800" alt="mutate() new column"/></p>

### 1.3 Tibbles: the tidyverse version of data frames
**Tibbles** are streamlined data frames:
- they never change input data types or variable names;
- they never create row names;
- they make printing easier.

This keeps data exploration efficient and consistent, and tibbles fit naturally into the tidyverse.

### 1.4 Practicing with tibbles
**Step 8: `as_tibble(diamonds)`** converts the data frame into a tibble that prints neatly.
<p align="center"><img src="images/08_create_tibble.png" width="800" alt="Create a tibble"/></p>

### 1.5 Tidy data in R
**Tidy data** is a standard way to organize data:
- variables are in **columns**;
- observations are in **rows**;
- each value has its **own cell**.

<p align="center"><img src="images/09_tidy_data.png" width="800" alt="Tidy data"/></p>

---

## II. Data Import
- **`data()`** lists the built-in datasets. `data(mtcars)` and `View(mtcars)` load and open a specific one.
- **`readr`** (core tidyverse) reads rectangular data such as `.csv`, `.tsv` and `.fwf`. It detects separators and column types and returns a tibble. Practice: `read_csv(readr_example("chickens.csv"))`.
- **`readxl`** imports Excel files (`.xls`, `.xlsx`) without needing Excel installed. Practice: `read_xls(readxl_example("datasets.xls"))`.

## III. Data Cleaning
- **Exploring the data:** `skim_without_charts()`, `glimpse()`, `head()` and `select()`, practiced on the **Palmer Penguins** dataset.
- **Renaming columns:** `rename()`, `rename_with()` and `clean_names()` (from `janitor`).
- **File naming conventions:** clear, consistent names with standard dates (`YYYY-MM-DD`) and no spaces or special characters.
- **R operators:** assignment, arithmetic, relational and logical.
- **Organizing data:** `arrange()`, `group_by()` + `summarize()` and `filter()`.
- **Transforming data:** `separate()`, `unite()` and `mutate()`.
- **Reshaping between wide and long formats:** `pivot_longer()` and `pivot_wider()`.

## IV. Take a Closer Look with Data
- **Anscombe's Quartet** (`Tmisc`): four datasets with the same summary statistics but very different shapes when plotted. Visualizing data reveals what summary numbers hide.
- **Quantifying bias:** `bias()` from `SimDesign` measures the average difference between actual and predicted values. A result close to 0 means the predictions are unbiased.
- **Working with biased data:**
  - randomizing order with `sample()`;
  - balancing imbalanced classes with `nearmiss()` (undersampling) and `smote()` (oversampling) from `themis`.

---

## 👥 Team (Group 3)
Pham Vu Thuy Duyen · Huynh Trung Hau · **Than Que Ngoc** · Le Chau Thanh Dat · Nguyen Thi Ngoc Ha · Le Yen Vy · Nguyen Hoang Duy · Ha Phuong · Tran Thi Thuy Trang

## 🛠️ Tools
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![RStudio](https://img.shields.io/badge/RStudio-75AADB?style=flat-square&logo=rstudioide&logoColor=white)
![tidyverse](https://img.shields.io/badge/tidyverse-1A162D?style=flat-square&logo=tidyverse&logoColor=white)
