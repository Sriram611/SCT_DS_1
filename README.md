# Age Distribution Histogram Project

This project demonstrates how to plot a **histogram** using Python
(Anaconda) with a small sample dataset stored in a CSV file.

## Files in this Project

-   `age_distribution_sample.csv` → Sample dataset containing age and
    gender data.
-   `histogram_plot.py` → Python script to generate a histogram.
-   `README.md` → Instructions for using this project.

## Dataset Description

The CSV file contains the following columns:

-   `person_id` : Unique ID for each person\
-   `age` : Age of the person\
-   `gender` : Gender of the person

Example rows:

    person_id,age,gender
    1,5,Male
    2,12,Female
    3,18,Male
    ...

## How to Run the Histogram in Anaconda

1.  Open **Anaconda Navigator**
2.  Launch **Spyder** or **Jupyter Notebook**
3.  Place `age_distribution_sample.csv` in your working directory
4.  Use the following Python code:

``` python
import pandas as pd
import matplotlib.pyplot as plt

# Load the CSV file
data = pd.read_csv("age_distribution_sample.csv")

# Plot histogram with gaps
plt.figure()
plt.hist(data["age"], bins=5, rwidth=0.8)
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.title("Age Distribution Histogram")
plt.show()
```

## Output

-   A histogram showing the distribution of ages.
-   Bars include small gaps for better visualization.

## Notes

-   Histograms are used for **continuous data** like age.
-   For **categorical data**, use a **bar chart** instead.

## Author

Created for educational and data visualization practice.
