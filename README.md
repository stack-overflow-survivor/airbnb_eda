# Airbnb Exploratory Data Analysis

Explores an Airbnb dataset in a Jupyter notebook with Pandas Matplotlib Seaborn and Missingno.

**Status:** Notebook analysis | **Stack:** Python, Jupyter, Pandas | **Run:** Open `text_generation.ipynb` in Jupyter

[What It Does](#what-it-does) · [Quickstart](#quickstart) · [Project Structure](#project-structure)

The notebook explores a table of Airbnb listings with 10019 rows. Columns cover listing and host identifiers, neighbourhood, coordinates, room type, price, reviews, availability, rating, stays, and listing date.

Despite its file name, the notebook contains listing analysis rather than text generation. The dataset ships in the repo as `airbnb.csv`.

## What It Does

* **Data inspection**: Checks shape, types, summary statistics, and missing values per column.
* **Type cleanup**: Converts review and listing dates, splits coordinates into latitude and longitude, and splits neighbourhood fields.
* **Category cleanup**: Normalizes room type labels into shared room, entire place, private room, and hotel room values.
* **Rating checks**: Plots the rating distribution and drops rows with ratings above 5.
* **Missing data views**: Uses Missingno matrix, bar, and heatmap views, then fills selected review and stay fields with zero.
* **Price comparison**: Compares price by room type with a box plot capped at 500 on the price axis.

## Quickstart

Install the notebook libraries:

```bash
pip install numpy pandas matplotlib seaborn missingno
```

Then open `text_generation.ipynb` in Jupyter and run the cells in order. The first data cell reads the CSV from an absolute path on the original machine, so point that cell at the `airbnb.csv` file in this repo before running.

## Project Structure

```text
text_generation.ipynb   Listing exploration and cleanup notebook
airbnb.csv              Listing dataset with 10019 rows
README.md               Original project notes
```

## Limits And Next Steps

* **Local path**: The notebook will not run unchanged on a new machine until the CSV path is fixed.
* **File name**: Renaming the notebook to match the listing analysis would help readers find the right file.
* **Findings**: Conclusions live in cell outputs rather than a written summary, so a short findings section is the natural next addition.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
