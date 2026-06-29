# Netflix Dataset — Data Cleaning & Preprocessing

**Task:** Data Analyst Internship — Task 1
**Dataset:** [Netflix Titles dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows) (`netflix_titles.csv`)

## What this task was about

The goal was to take a raw, messy dataset and clean it up so it's ready for actual
analysis — handling missing values, removing duplicates, fixing inconsistent text
and date formats, and making sure every column has the correct data type.

I did this in Python using pandas, and documented every decision below so it's
clear *why* I cleaned things the way I did, not just *what* I changed.

## Files in this repo

```
netflix-data-cleaning/
├── README.md
├── data/
│   ├── raw/Netflix_Dataset.csv              <- original, untouched dataset
│   └── cleaned/netflix_dataset_cleaned.csv  <- final cleaned output
└── notebook/
    └── task1.py                    <- same logic as a plain script
```

## What I did, step by step

### 1. Loaded the raw data
Kept an untouched copy (`df_raw`) before touching anything, so I could always
restart from scratch if a cleaning step went wrong.

### 2. Handled missing values
First checked how much was missing in each column:

| Column | % Missing |
|---|---|
| director | 30.7% |
| cast | 9.2% |
| country | 6.5% |
| date_added | 0.13% |
| rating | 0.09% |

**My reasoning:**
- `director`, `cast`, `country` were missing for a large chunk of rows. Dropping
  those rows would've thrown away ~30% of the data, so I filled them with
  `"Unknown"` instead — that way the rest of each row (title, type, year, etc.)
  is still usable.
- `rating` and `date_added` were missing in under 1% of rows, so I just dropped
  those rows since guessing a rating or a date didn't make sense.

### 3. Removed duplicates
Checked for duplicates three different ways: exact row matches, matching on
`title + director + type`, and matching on `title` alone. **Found zero
duplicates** at every level. I still ran `.drop_duplicates()` anyway as a safety
net, since the task explicitly asked for it.

### 4. Standardized text values
Cleaned up whitespace and casing on `type`, `country`, and `rating`.

One bug I caught while doing this: I first tried `.str.title()` to fix casing
on the `type` column, but that turned `"TV Show"` into `"Tv Show"` — it
capitalizes every word blindly and breaks acronyms like "TV". I fixed this by
mapping the known category values explicitly instead of using a generic
title-case function.

I also noticed the `country` column sometimes lists multiple countries (e.g.
`"Poland, United States"`). I added a new `primary_country` column with just
the first country listed, to make grouping/analysis easier, while keeping the
original `country` column untouched for reference.

### 5. Converted dates to a consistent format
`date_added` was plain text like `"February 20, 2018"`. I converted it to a
real `datetime` type and added a `date_added_formatted` column showing it as
`dd-mm-yyyy`, as the task asked.

### 6. Cleaned column headers
Headers were already lowercase with no spaces, so there wasn't much to fix —
but I applied `.str.lower().str.replace(' ', '_')` anyway as a defensive habit.

### 7. Fixed data types
`release_year` was already a correct integer. But `duration` mixed two
different units in the same column — `"93 min"` for movies and `"4 Seasons"`
for TV shows. I split this into a numeric `duration_value` column and a
separate `duration_unit` column (`min` or `Season(s)`).

## Before vs After

| | Raw | Cleaned |
|---|---|---|
| Rows | 7,787 | 7,770 |
| Columns | 12 | 16 |
| Missing values | 3,631 cells | 0 |
| Duplicate rows | 0 | 0 |

## Tools used
- Python, pandas
- Jupyter Notebook

## What I learned
- Always keep a copy of the raw data before cleaning — never edit it in place.
- "Missing data" isn't one problem — the right fix (fill vs. drop) depends on
  how much is missing and whether a placeholder makes sense.
- Generic string functions like `.str.title()` can introduce new bugs (like
  breaking acronyms) — worth checking the output, not just assuming it worked.
- Mixed-unit columns (like `duration`) need to be split apart before they can
  be treated as numbers.
