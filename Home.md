![Robi Datathon 2019](https://axiata.com/datathon/bd/img/fbshare.png)
# Robi Axiata Datathon 2019 Problem Set Solution

Organised by Robi Axiata Ltd. and supported by Axiata Analytics, Datathon Bangladesh 2019 was Bangladesh’s first and biggest datathon revolving around the role of Big Data and Machine Learning in solving business problems.

Through this contest, the organiser provided 3 sets of problems on the real dataset which was properly anonymised, randomised and masked so that none can retrieve any private or sensitive information from this dataset.

## Terms and Conditions
```
https://axiata.com/datathon/bd/axiata-datathon-terms-and-conditions.pdf
```

## Problem 02: Find the Top 5 Popular Phone Model

### Objective
First, we need to extract the data and then need to understand its format, size and dimension. Then go through to the data description and understand more about the relationship between different fields and tables and how to get the desired outcome from SQL, filter or ML algorithm.

### Strategy

Before we look at the data description, let's look at the dataset for this problem. The desired dataset is an `unstructured dataset` named `devices.csv` with a size of `1.98 GB`. 

![Apache Spark](https://databricks.com/wp-content/uploads/2017/02/blog-illustration-01.png)

* We need to deal with a large volume of data
* Our local environment may face some difficulties with resource constraints
* So better to use cloud infrastructure to perform the required operations
* Our approach should be ELT (Extract, Load and Transform) rather ETL (Extract, Transform and Load) 
* For this problem we can develop a structured SQL query which can provide the desired outcome
* So we should adopt Apache Spark over DASK for this problem

### Data Description


| Fields  | Explanation |
| ------------- | ------------- |
| **msisdn** | Phone Number  |
| **imei_tac**  | Phone IMEI  |
| **brand_name**  | Phone Brand  |
| **model_name**  | Phone Model Name  |
| **os_name**  | Phone Operating System  |
| **os_vendor**  | Phone Operating System Vendor  |


### ETL vs ELT
![ELT vs ETL](https://blog.panoply.io/hubfs/Blog_images/http%20images%20to%20https/elt-processes-described---x----1000-420x---.jpg)
As we have a large volume of data we would prefer to go with `ELT `or `Extract, Load and Transform` approach. So, we will directly load data to the cloud infrastructure and use Apache Spark to transform data into a meaningful format and then load to the data warehouse for further SQL and ML operations.
### ER Diagram
This is the ER Diagram between tables to understand the relationship and brainstorm the probable SQL command to get the desired data.
### SQL Command
```SQL
SELECT model_name as Model, COUNT (model_name) as Total Bought
FROM devices
GROUP BY model_name
ORDER BY Total Bought DESC 
LIMIT 5
```