# ztm_ml_ds

Notebooks and exercises from the [Zero To Mastery Complete A.I., Machine Learning and Data Science Bootcamp](https://zerotomastery.io/courses/machine-learning-and-data-science-bootcamp/). I'm working through the course as a refresher on the Python data stack before moving on to modeling projects.

## Contents

| Section | Folder | Status |
|---|---|---|
| Pandas | [pandas/](pandas/) | Done: intro notebook, exercises and solutions |
| NumPy | [numpy/](numpy/) | Done: intro notebook, exercises and solutions |
| Matplotlib | [matplotlib/](matplotlib/) | In progress: intro notebook |

### pandas/

- [introduction_to_pandas.ipynb](pandas/introduction_to_pandas.ipynb): Series and DataFrames, importing and exporting CSVs, describing, selecting and manipulating data, handling missing values
- [exercises/pandas-exercises.ipynb](pandas/exercises/pandas-exercises.ipynb): the course exercises, with my attempts
- [solution/pandas-exercises-solutions.ipynb](pandas/solution/pandas-exercises-solutions.ipynb): the reference solutions
- [data/](pandas/data/): the CSVs used by the notebooks (car sales, heart disease)

### numpy/

- [introduction-to-numpy.ipynb](numpy/introduction-to-numpy.ipynb): ndarray data types and attributes, creating arrays, random seeds, viewing and indexing, arithmetic and broadcasting, aggregation, reshaping and transposing, dot product, comparison operators, sorting, and a practical example using images
- [exercise/numpy-exercises.ipynb](numpy/exercise/numpy-exercises.ipynb): the course exercises, with my attempts
- [solution/numpy-exercises-solutions.ipynb](numpy/solution/numpy-exercises-solutions.ipynb): the reference solutions
- [images/](numpy/images/): the images used in the practical example

### matplotlib/

- [introduction-to-matplotlib.ipynb](matplotlib/introduction-to-matplotlib.ipynb): first plots, and three ways to create a figure and axes (`plt.subplots()` is the recommended one)

## Setup

Requires conda (Python 3.14 was used).

```bash
conda create -n ztm python=3.14 numpy pandas matplotlib scikit-learn jupyter
conda activate ztm
jupyter lab
```

## Notes

The notebooks are meant to be read next to my own course notes, which are kept separately. A longer write-up of the course work is in progress.
