# Titanic Dataset EDA

This project performs Exploratory Data Analysis (EDA) on the Titanic dataset (`tested.csv`). The analysis covers data loading, cleaning, visualization, and key insights extraction.

## Project Structure

-   `notebook.ipynb`: Jupyter Notebook containing the complete EDA process.
-   `tested.csv`: The Titanic dataset used for analysis.

## Libraries Used

-   `pandas`: Data manipulation and analysis.
-   `numpy`: Numerical computing.
-   `matplotlib`: Data visualization.
-   `seaborn`: Statistical data visualization.
-   `scipy`: Scientific computing.
-   `warnings`: For handling warning messages.

## EDA Steps

1.  **Loading and Initial Data Inspection**:
    -   Loading the dataset using `pandas`.
    -   Displaying the shape, first 5 rows, and last 5 rows of the dataset.

2.  **Data Types and Basic Information**:
    -   Printing data types of each column.
    -   Displaying dataset information using `df.info()`.

3.  **Missing Values Analysis**:
    -   Calculating and displaying missing values for each column.
    -   Visualizing missing values using a heatmap.

4.  **Duplicate Data Check**:
    -   Checking and printing the number of duplicate rows.

5.  **Descriptive Statistics**:
    -   Generating descriptive statistics for numerical columns.
    -   Generating descriptive statistics for categorical columns.

6.  **Univariate Analysis**:
    -   Distribution of numerical variables using histograms.
    -   Distribution of categorical variables using bar plots.

7.  **Bivariate Analysis**:
    -   Survival rate by `Pclass`, `Sex`, and `Embarked`.
    -   Visualizing survival by different features using count plots and box plots.

8.  **Correlation Analysis**:
    -   Calculating and visualizing the correlation matrix using a heatmap.
    -   Printing correlation with the `Survived` column.

9.  **Outlier Detection**:
    -   Detecting outliers in numerical columns using box plots.

10. **Detailed Feature Analysis**:
    -   Age Analysis:
        -   Calculating and printing age statistics (mean, median, min, max, missing values).
        -   Visualizing age distribution by survival status using histograms.
    -   Fare Analysis:
        -   Calculating and printing fare statistics (mean, median, min, max, missing values).
        -   Visualizing fare distribution by passenger class using box plots.
    -   Family Size Analysis:
        -   Creating `FamilySize` and `IsAlone` features.
        -   Analyzing and visualizing family size and survival relationships.

11. **Multivariate Analysis**:
    -   Survival rate by `Pclass` and `Sex` using a heatmap.
    -   Visualizing age and fare by survival and passenger class using a FacetGrid.

12. **Data Quality Assessment**:
    -   Total records, complete records, and percentage of complete records.
    -   Checking for negative ages, negative fares, and zero fares.

13. **Key Insights Summary**:
    -   Summarizing key findings from the EDA.

14. **Recommendations for Data Preprocessing**:
    -   Handling missing `Age` values (imputation needed).
    -   Handling the single missing `Fare` value.
    -   Considering dropping the `Cabin` column (high missing percentage).
    -   Creating age groups for better analysis.
    -   Considering fare binning for categorical analysis.
    -   Noting that `FamilySize` and `IsAlone` features are ready for modeling.
    -   Considering creating title extraction from the `Name` column.

## Key Findings

-   Dataset has 418 passengers and 14 features.
-   Overall survival rate: 36.4%.
-   Missing data: Age (86), Fare (1), Cabin (327).
-   Strongest correlation with survival: Fare (0.192).
-   Female survival rate: 100.0%.
-   Male survival rate: 0.0%.
-   1st Class survival rate: 46.7%.
-   Average family size: 1.8.

## Usage

1.  Clone the repository.
2.  Ensure you have the required libraries installed (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`).
3.  Open and run the `notebook.ipynb` file in Jupyter Notebook.