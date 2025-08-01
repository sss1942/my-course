# Lesson 1: Introduction to Multivariate Analysis (Revised)

## 1. What is Multivariate Analysis?

In statistics, we often want to understand the world by collecting and analyzing data. The type of analysis we use depends on the number of variables we are examining at once.

*   **Univariate Analysis:** Focuses on a **single** variable. For example, analyzing the average height of students in a class. We might calculate the mean, median, standard deviation, or create a histogram.
*   **Bivariate Analysis:** Focuses on the relationship between **two** variables. For example, examining the relationship between a student's study hours and their final exam score. We might use a scatter plot or calculate a correlation coefficient.
*   **Multivariate Analysis:** This is the focus of our course. It involves the analysis of **three or more** variables simultaneously. The goal is to understand the complex relationships between them. For example, we could try to predict a student's final exam score based on their study hours, high school GPA, and attendance record all at the same time.

At its core, multivariate analysis allows us to look at the data in a more realistic way, because real-world problems are rarely simple enough to be described by just one or two variables.

## 2. Why is Multivariate Analysis Essential?

1.  **Increased Realism:** It allows us to model complex situations more accurately. A company's sales aren't just affected by its advertising budget; they're also affected by competitors' prices, the overall economy, and customer satisfaction. Multivariate analysis lets us consider all these factors together.

2.  **Richer Insights:** We can uncover hidden patterns and relationships that would be missed otherwise. For example, we might find that study hours only impact exam scores for students with a high attendance record. This is an "interaction" effect that bivariate analysis would not reveal.

3.  **Improved Prediction:** By using more information, we can build more powerful and accurate predictive models. A model that predicts a patient's health outcome based on age, weight, blood pressure, and cholesterol levels will be far more accurate than one based only on age.

## 3. Key Terminology

*   **Data Matrix:** The fundamental way we organize multivariate data. It's a table where **rows represent observations** (e.g., each student, each customer, each day) and **columns represent variables** (e.g., height, age, income, temperature).

| Observation | Variable 1 (Age) | Variable 2 (Income) | Variable 3 (Education Years) |
| :---------- | :--------------- | :------------------ | :--------------------------- |
| Person 1    | 25               | 50,000              | 16                           |
| Person 2    | 42               | 85,000              | 18                           |
| Person 3    | 31               | 42,000              | 12                           |

*   **Random Vector:** A vector whose elements are random variables. For Person 1 above, the random vector is `[25, 50000, 16]`.
*   **Covariance & Correlation:** These measures describe the relationship between two variables.
    *   **Covariance** indicates the direction of the linear relationship (positive or negative).
    *   **Correlation** (a standardized version of covariance) indicates both the direction and the strength of the linear relationship, on a scale from -1 to 1.

## 4. Classification of Multivariate Techniques

We can broadly classify multivariate techniques into two categories:

### a) Dependence Techniques
The goal is to explain or predict one or more **dependent variables** based on two or more **independent variables**.

*   **Multiple Regression:** Predicts a single continuous dependent variable from a set of independent variables. (e.g., predicting house price based on size, location, and age).
*   **MANOVA (Multivariate Analysis of Variance):** Determines if there are significant differences between the means of several groups on a combination of dependent variables. (e.g., does a new teaching method affect both math *and* reading scores?).
*   **Discriminant Analysis:** Classifies observations into predefined groups based on a set of predictor variables. (e.g., classifying a customer as likely to "buy" or "not buy" based on their browsing history and demographics).

### b) Interdependence Techniques
The goal is to understand the structure and relationships within a single set of variables, without distinguishing between dependent and independent variables.

*   **Principal Component Analysis (PCA) & Factor Analysis:** Reduces a large number of variables into a smaller, more manageable set of underlying "factors" or "components". (e.g., reducing 20 survey questions about a car into three underlying factors: "performance", "comfort", and "style").
*   **Cluster Analysis:** Groups observations into clusters so that observations within a cluster are similar to each other, but different from observations in other clusters. (e.g., segmenting customers into different groups based on their purchasing behavior).
*   **Multidimensional Scaling (MDS):** Creates a "map" that shows the perceived similarities or dissimilarities between objects. (e.g., creating a map showing how consumers perceive the similarity of different soda brands).

## 5. Software for Multivariate Analysis

These techniques are computationally intensive and require specialized software. Throughout this course, we will provide examples using:

*   **Python:** A versatile programming language with powerful libraries like `pandas` for data manipulation, `numpy` for numerical operations, and `scikit-learn` & `statsmodels` for statistical modeling.
*   **R:** A programming language specifically designed for statistical computing and graphics.
*   Other common tools include SPSS, SAS, and Stata.