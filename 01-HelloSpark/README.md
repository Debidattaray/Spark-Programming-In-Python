# HelloSpark: Your First Spark Application

This lesson introduces you to the fundamentals of Apache Spark by walking you through a simple application, `HelloSpark.py`. This application reads a survey data file, performs a basic transformation and action, and prints the result to the console.

## Understanding the Code

The `HelloSpark.py` script performs the following steps:

1.  **Imports necessary libraries:** `pyspark.sql` for Spark SQL functionalities, and custom utility modules for logging and Spark configuration.
2.  **Initializes a SparkSession:** This is the entry point to any Spark functionality.
3.  **Sets up logging:** Uses a custom `Log4j` class to enable logging within the Spark application.
4.  **Reads command-line arguments:** Expects a single argument, which is the path to the input data file.
5.  **Loads the data:** Reads the survey data from a CSV file into a DataFrame.
6.  **Performs transformations:**
    *   `repartition(2)`: Divides the DataFrame into 2 partitions. This is a narrow transformation.
    *   `count_by_country()`: A custom function (defined in `lib/utils.py`) that groups the data by country and counts the occurrences. This is a wide transformation.
7.  **Executes an action:** `show()` displays the first 20 rows of the resulting DataFrame in the console.
8.  **Stops the SparkSession:** Releases the resources used by Spark.

## Key Concepts

### SparkSession

A `SparkSession` is the entry point to Spark functionality. It provides a single point of entry to interact with underlying Spark features and allows you to create DataFrames and Datasets.

Key methods used in `HelloSpark.py`:

*   `builder`: A builder pattern to construct a `SparkSession`.
*   `appName("HelloSpark")`: Sets a name for the application, which will appear in the Spark UI.
*   `master("local[2]")`: Sets the Spark master URL to connect to. `local[2]` means we are running Spark locally with 2 worker threads.
*   `getOrCreate()`: Gets an existing `SparkSession` or, if there is none, creates a new one.

### DataFrame

A DataFrame is a distributed collection of data organized into named columns. It is conceptually equivalent to a table in a relational database or a data frame in R/Python, but with optimizations for distributed processing.

### Transformations and Actions

Spark operations are divided into two categories: transformations and actions.

*   **Transformations:** These are operations that create a new DataFrame from an existing one. Transformations are lazy, meaning they are not executed until an action is called. Examples in `HelloSpark.py` include `repartition()` and `groupBy().count()` (within `count_by_country`).
*   **Actions:** These are operations that trigger the execution of the transformations and return a value to the driver program or write data to an external storage system. `show()` is an action that displays the content of the DataFrame.

## Figure

![Spark Execution Model](httpshttps://www.nvidia.com/content/dam/en-zz/Solutions/ai-data-science/spark-ebook/Page_20.png)

## Interview Questions

1.  What is the difference between a SparkSession and a SparkContext?
2.  What is the difference between a transformation and an action in Spark? Give examples of each.
3.  What does it mean that Spark transformations are "lazy"?
4.  What is the purpose of `repartition()`? Is it a narrow or wide transformation?
5.  What happens when you call `show()` on a DataFrame?
6.  Explain the difference between `local` and cluster mode in Spark.
