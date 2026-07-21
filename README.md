                            # Python-Libraries
What  is  Python Library ?  
Python libraries are collections of pre-written code that help you perform tasks without writing everything from scratch.

Think of a library as a toolbox: instead of building tools yourself, you import a library and use its ready-made functions.

# Example without library
# numbers = [10, 20, 30]
# total = sum(numbers)

print(total)


Here, sum() comes from Python’s built-in functionality.
import math

print(math.sqrt(25))



| Library        | Purpose                                              |
| -------------- | ---------------------------------------------------- |
| `numpy`        | Numerical computing, arrays, mathematical operations |
| `pandas`       | Data cleaning, analysis, DataFrames                  |
| `matplotlib`   | Data visualization and plotting                      |
| `seaborn`      | Statistical data visualization                       |
| `scikit-learn` | Machine learning algorithms                          |
| `scipy`        | Scientific and mathematical computing                |
| `jupyter`      | Interactive notebooks                                |
| `statsmodels`  | Statistical analysis                                 |
| `plotly`       | Interactive charts and dashboards                    |




pip install tensorflow keras torch xgboost lightgbm


pip install requests beautifulsoup4 selenium

| Library          | Purpose            |
| ---------------- | ------------------ |
| `requests`       | API requests       |
| `beautifulsoup4` | Web scraping       |
| `selenium`       | Browser automation |


import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression



pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter notebook statsmodels plotly tensorflow keras torch xgboost lightgbm requests beautifulsoup4 selenium



       # Array Creation Functions
      np.array(): Converts a Python list, tuple, or sequence into an array.

       import numpy as np
       arr = np.array([1, 2, 3])
        print(arr)


    ## 🐍 Essential Python Libraries for Data Science

A curated overview of the core Python libraries used across Data Science, Machine Learning, and Artificial Intelligence workflows.

---

### 1. 📊 Data Manipulation & Numerical Computing

* **[NumPy](https://numpy.org/)**
  * **Description:** High-performance library for working with multi-dimensional arrays (`ndarray`) and matrices.
  * **Use Case:** Linear algebra, Fourier transforms, and foundational numerical operations.

* **[Pandas](https://pandas.pydata.org/)**
  * **Description:** Primary toolkit for tabular data manipulation, filtering, and analysis via `DataFrames` and `Series`.
  * **Use Case:** Data cleaning, handling missing values, merging datasets, and reading/writing CSV, Excel, and SQL data.

---

### 2. 📈 Data Visualization

* **[Matplotlib](https://matplotlib.org/)**
  * **Description:** Low-level plotting library providing comprehensive control over static, animated, and interactive figures.
  * **Use Case:** Custom plot creation, axis manipulation, and detailed graphic styling.

* **[Seaborn](https://seaborn.pydata.org/)**
  * **Description:** High-level statistical data visualization library built on top of Matplotlib.
  * **Use Case:** Creating statistical graphics like heatmaps, pair plots, and distribution charts.

* **[Plotly](https://plotly.com/python/)**
  * **Description:** Graphing library for creating interactive, publication-quality visualizations.
  * **Use Case:** Dynamic web dashboards, 3D plots, and geographic maps.

---

### 3. 🤖 Machine Learning & Statistics

* **[Scikit-learn](https://scikit-learn.org/)**
  * **Description:** Benchmark machine learning library providing efficient tools for predictive data analysis.
  * **Use Case:** Classification, regression, clustering, model evaluation, and feature scaling.

* **[XGBoost](https://xgboost.readthedocs.io/) / [LightGBM](https://lightgbm.readthedocs.io/)**
  * **Description:** Optimized gradient boosting frameworks designed for performance and speed.
  * **Use Case:** Competitive machine learning and highly accurate predictions on structured/tabular data.

* **[SciPy](https://scipy.org/)**
  * **Description:** Scientific computing library extending NumPy with advanced algorithms.
  * **Use Case:** Optimization, integration, differential equations, and statistical distributions.

---

### 🧠 Deep Learning & AI

* **[PyTorch](https://pytorch.org/)**
  * **Description:** Dynamic deep learning framework widely used in research and production.
  * **Use Case:** Neural network development, Computer Vision, and Natural Language Processing (NLP).

* **[TensorFlow](https://www.tensorflow.org/) / [Keras](https://keras.io/)**
  * **Description:** End-to-end open-source machine learning ecosystem developed by Google.
  * **Use Case:** Building, training, and deploying large-scale neural networks across cloud and mobile devices.

---

### 📋 At a Glance

| Library | Primary Domain | Common Tasks |
| :--- | :--- | :--- |
| **NumPy** | Numerical Computing | Matrix operations, vectorization |
| **Pandas** | Data Wrangling | Data cleaning, filtering, aggregation |
| **Matplotlib / Seaborn** | Visualization | Exploratory Data Analysis (EDA) |
| **Scikit-learn** | Machine Learning | Supervised & Unsupervised learning |
| **PyTorch / TensorFlow** | Deep Learning | Neural networks, Vision, NLP |

