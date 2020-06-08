* [Introduction](#Introduction)
* [Input](#Input)
* [Part 1](#Part-1)
* [Part 2](#Part-2)
* [Part 3](#Part-3)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction  
This ICP teaches the following concepts in Spark:
* Data frames
* Construction of Data Frames
* SparkSQL
* Transformation
* Laziness
* Actions
* Basic Commands on Data frames
* Basic commands of SQL on Data frames

The following are the tasks to be completed for this ICP:
* Part 1
    1. Import the dataset and create data frames directly on import.
    2. Save data to file.
    3. Check for Duplicate records in the dataset.
    4. Apply Union operation on the dataset and order the output by Country Name alphabetically.
    5. Use Groupby Query based on treatment.
* Part 2
    1. Apply the basic queries related to Joins and aggregate functions(at least 2)
    2. Write a query to fetch 13th Row in the dataset.
* Part 3 -Bonus
    * Write a parseLine method to split the comma-delimited row and create a Data frame.

# Input
All code is contained in a single file: [Source Code Link](https://github.com/JAWolfe04/CS5590/blob/master/ICP-10/icp10/src/main/java/icp10/icp10/App.java)


All steps in this ICP use the [survey.csv](https://github.com/JAWolfe04/CS5590/blob/master/ICP-10/Input/survey.csv) dataset. This is a csv file with 1259 rows of data and a header of 27 columns: Timestamp,  Age, Gender, Country, state, self_employed, family_history, treatment, work_interfere, no_employees, remote_work, tech_company, benefits, care_options, wellness_program, seek_help, anonymity, leave, mental_health_consequence, phys_health_consequence, coworkers, supervisor, mental_health_interview, phys_health_interview, mental_vs_physical, obs_consequence and comments.

# Part 1
### Import the dataset and create data frames directly on import
The first step is to setup the Spark session and Spark context as well as setting the log level with the following code:  
```java
SparkSession spark = SparkSession.builder().appName("MergeSort").master("local").getOrCreate();
JavaSparkContext jsc = JavaSparkContext.fromSparkContext(spark.sparkContext());
Logger.getLogger("org").setLevel(Level.ERROR);
```

Then data was imported directly into a dataframe as well as indicating the imported data has a header with the following function:
```java
Dataset<Row> data = spark.read().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-10\\Input\\survey.csv");
```

### Save data to file
For this task, the dataset was filtered to only include surveys from AL to create a new dataset then it was saved to a [file](https://github.com/JAWolfe04/CS5590/blob/master/ICP-10/Output/part1q2/part-00000-8724c983-7c4d-4e45-bbc5-ff5d65f35310-c000.csv):  
```java
Dataset<Row> q2 = data.filter("state = 'AL'");
q2.write().option("header", "true").csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-10\\Output\\part1q2");
```

### Check for Duplicate records in the dataset
This was accomplished by getting the count of the dataset then a count of the dataset with distinct rows. If they differed then there were duplicates. 
```java
long distinctCount = data.distinct().count();
boolean hasDuplicates = (data.count() - distinctCount) == 0 ? false : true;
System.out.print("Q3. Has duplicates: " + hasDuplicates + "\n");
```
The output shows "Q3. Has duplicates: false":  
![Run App](https://github.com/JAWolfe04/CS5590/blob/master/ICP-10/Documentation/Run%20App.png)

### Apply Union operation on the dataset and order the output by Country Name alphabetically
To do this task, 2 datasets needed to be made to be unioned. The first dataset came from the 2nd task. The other dataset was created by filtering out surveys from the United States. [Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-10/Output/part1q4/part-00000-a61be7eb-0d2d-492f-96b8-820e0e8859a9-c000.csv)  

```java
Dataset<Row> q4a = data.filter("country <> 'United States'");
Dataset<Row> q4 = q2.union(q4a).sort("country").coalesce(1);
q4.write().option("header", "true").csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-10\\Output\\part1q4");
```

### Use Groupby Query based on treatment
For this task, the dataset was grouped by 'treatment' and a count for each group was performed. [Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-10/Output/part1q5/part-00000-0095663e-7ce3-4b07-a6f7-40207b9a0918-c000.csv)  
```java
Dataset<Row> q5 = data.groupBy("treatment").count().coalesce(1);
q5.write().option("header", "true").csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-10\\Output\\part1q5");
```

# Part 2
### Apply the basic queries related to Joins and aggregate functions(at least 2)
To apply the join, a collection of columns, "Timestamp", "Age", "state", were selected to perform the inner join on. Two datasets were created, each with these 3 columns and each with 3 different columns. [Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-10/Output/part2q1a/part-00000-5289803f-4d0d-496e-a3ad-cedc112a2d5a-c000.csv)  
```java
Dataset<Row> q61 = data.select("Timestamp", "Age", "state", "treatment", "work_interfere", "no_employees");
Dataset<Row> q62 = data.select("Timestamp", "Age", "state", "wellness_program", "seek_help", "anonymity");
Dataset<Row> q6a = q61.join(q62, q61.col("Timestamp").equalTo(q62.col("Timestamp")).and(
    q61.col("Age").equalTo(q62.col("Age")).and(q61.col("state").equalTo(q62.col("state")))), "inner")
    .drop(q62.col("state")).drop(q62.col("Timestamp")).drop(q62.col("Age"));
q6a.write().option("header", "true").csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-10\\Output\\part2q1a");
```

To do the next part of this task, the "Age" column was changed into an integer type to perform max, min and avg aggregations then these aggregations as well as the count for treatment groups was performed. [Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-10/Output/part2q1b/part-00000-4fce5ea6-3a7d-4d40-8c14-6eb978044985-c000.csv)  
```java
data = data.withColumn("Age", data.col("Age").cast("int"));
Dataset<Row> q6b = data.groupBy("treatment").agg(count(lit(1)), min("Age"), max("Age"), avg("Age")).coalesce(1);
q6b.write().option("header", "true").csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-10\\Output\\part2q1b");
```

### Write a query to fetch 13th Row in the dataset
To do this task, the first 13 rows were collected then the 12th row was retrieved.  
```java
Row dataRow = data.takeAsList(13).get(12);
System.out.print(dataRow);
```
The output shows the 13th row "[2014-8-27 11:33:23,42, female, United States, CA..."  
![Run App](https://github.com/JAWolfe04/CS5590/blob/master/ICP-10/Documentation/Run%20App.png)

# Part 3
### Write a parseLine method to split the comma-delimited row and create a Data frame
The first step is to load the csv data into an RDD to be processed into a dataframe.  
```java
JavaRDD<String> csvData = jsc.textFile("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-10\\Input\\survey.csv");
```
Then the non-header lines will be passed into a parseLine method to separate the data for each row.  
```java
JavaRDD<Row> rowRDD = csvData.filter(s -> !s.contains("TimeStamp")).map(App::parseLine);

private static Row parseLine(String line) {
    String[] values = line.replaceAll("\"", "").split(",");
    return RowFactory.create(values[0], values[1], values[2], values[3], values[4], 
    	values[5], values[6], values[7], values[8], values[9], values[10], values[11], values[12], 
    	values[13], values[14], values[15], values[16], values[17], values[18], values[19], 
    	values[20], values[21], values[22], values[23], values[24], values[25], values[26]);
}
```

Then the schema was created and used to create a dataframe and save it to a [file](https://github.com/JAWolfe04/CS5590/blob/master/ICP-10/Output/bonus/part-00000-5f9c8462-6e6d-4bb4-85d2-ec7757b58d09-c000.csv).  
```java
List<StructField> fields = new ArrayList<>();
fields.add(DataTypes.createStructField("Timestamp", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("Age", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("Gender", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("Country", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("state", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("self_employed", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("family_history", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("treatment", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("work_interfere", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("no_employees", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("remote_work", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("tech_company", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("benefits", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("care_options", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("wellness_program", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("seek_help", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("anonymity", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("leave", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("mental_health_consequence", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("phys_health_consequence", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("coworkers", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("supervisor", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("mental_health_interview", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("phys_health_interview", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("mental_vs_physical", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("obs_consequence", DataTypes.StringType, false));
fields.add(DataTypes.createStructField("comments", DataTypes.StringType, false));
StructType schema = DataTypes.createStructType(fields);

Dataset<Row> bonusDF = spark.createDataFrame(rowRDD, schema).toDF();
bonusDF.write().csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-10\\Output\\bonus");
```

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/0ZFFUWmOtfE/0.jpg)](https://www.youtube.com/watch?v=0ZFFUWmOtfE)

# References
1. [Spark - load CSV file as DataFrame?](https://stackoverflow.com/questions/29704333/spark-load-csv-file-as-dataframe)
2. [get specific row from spark dataframe](https://stackoverflow.com/questions/35243744/get-specific-row-from-spark-dataframe)
3. [How to Join Multiple Columns in Spark SQL using Java for filtering in DataFrame](https://stackoverflow.com/questions/35211993/how-to-join-multiple-columns-in-spark-sql-using-java-for-filtering-in-dataframe)
4. [GroupBy and Aggregate Function In JAVA spark Dataset](https://stackoverflow.com/questions/48093142/groupby-and-aggregate-function-in-java-spark-dataset)