# Big Data Analytics Practical

A PySpark notebook practicing Spark DataFrame operations and a basic binary classification workflow using a cardiovascular dataset.

## Topics covered

- Create and inspect Spark DataFrames
- Load a CSV dataset, review its schema, and filter records
- Check missing values and duplicates; derive fields and summarize groups
- Use Spark windows for ranking and aggregate calculations
- Prepare features and train/evaluate a logistic regression classifier

## Requirements

- Python 3.10 or newer
- Java runtime compatible with the installed PySpark release
- Jupyter Notebook or JupyterLab
- PySpark 4.0.4 (the version shown in the original notebook environment)
- The cardiovascular dataset used by the notebook, downloaded separately from Kaggle

Install Python packages with:

```bash
python -m pip install pyspark==4.0.4 jupyter
```

## Run

1. Download the dataset from the source you are authorized to use.
2. Update the `file_path` in the notebook to the CSV location on your computer.
3. Start Jupyter and open `big-data-analytics-practical.ipynb`.
4. Run the cells from top to bottom.

The original notebook refers to a Kaggle input path, which is specific to Kaggle. Change that path when running locally. Notebook outputs were cleared from this GitHub-ready copy so sample health records are not published as saved outputs. The original file in Downloads is unchanged.
