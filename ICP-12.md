* [Introduction](#Introduction)
* [Input](#Input)
* [Part 1](#Part-1)
* [Bonus](#Bonus)
* [Limitations](#Limitations)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
[Source Code](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Source%20Code/graphframes/src/main/java/icp12/graphframes/App.java)  
  
In this ICP, we use Graphframes with Spark to perform graphical analyses of a dataset of trip data. There were 2 parts: a part 1 that included basic utilization of Graphframes and bonus that contained more complex queries. There is only 1 screenshot from here because every graph except for the motif graph were output into files instead of printing to the console. Each section will contain a description of the code, a code selection, and either a output file or a screenshot. All parts used the same input data.  
  
* Part 1
    * Import the dataset as a csv file and create data frames directly on import then create graph out of the data frame created.
    * Concatenate chunks into list & convert to DataFrame
    * Remove duplicates
    * Name Columns
    * Output DataFrame
    * Create vertices
    * Show some vertices
    * Show some edges
    * Vertex in-Degree
    * Vertex out-Degree
    * Apply the motif findings
* Bonus
    * Vertex degree
    * What are the most common destinations in the dataset from location to location
    * What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start.
    * Save graphs generated to a file.

# Input
[201508_station_data.csv](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Input/201508_station_data.csv)  
[201508_trip_data.csv](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Input/201508_trip_data.csv)  
  
This ICP uses 2 datasets, 201508_station_data.csv for vertices and 201508_trip_data.csv for edge data. The station data consists of 70 rows with 7 columns: station_id, name, lat, long, dockcount, landmark and installation. The trip data consists of 51927 rows and 11 columns: Trip ID, Duration, Start Date, Start Station, Start Terminal, End Date, End Station, End Terminal, Bike #, Subscriber Type and Zip Code.

# Part 1
## Import the Dataset
Import the dataset as a csv file and create data frames directly on import then create graph out of the data frame created.  
The first part of this required creating schemas to add to the imported csv. Then the data were imported with the schemas and the graph was created from these imported dataframes.
```java
StructType edgeSchema = new StructType(new StructField[] {
    new StructField("Trip ID", DataTypes.IntegerType, false, Metadata.empty()),
    new StructField("Duration", DataTypes.IntegerType, false, Metadata.empty()),
    new StructField("Start Date", DataTypes.StringType, false, Metadata.empty()),
    new StructField("Start Station", DataTypes.StringType, false, Metadata.empty()),
    new StructField("Start Terminal", DataTypes.IntegerType, false, Metadata.empty()),
    new StructField("End Date", DataTypes.StringType, false, Metadata.empty()),
    new StructField("End Station", DataTypes.StringType, false, Metadata.empty()),
    new StructField("End Terminal", DataTypes.IntegerType, false, Metadata.empty()),
    new StructField("Bike #", DataTypes.IntegerType, false, Metadata.empty()),
    new StructField("Subscriber Type", DataTypes.StringType, false, Metadata.empty()),
    new StructField("Zip Code", DataTypes.IntegerType, false, Metadata.empty())
});
    	
StructType vertexSchema = new StructType(new StructField[] {
    new StructField("station_id", DataTypes.IntegerType, false, Metadata.empty()),
    new StructField("name", DataTypes.StringType, false, Metadata.empty()),
    new StructField("lat", DataTypes.DoubleType, false, Metadata.empty()),
    new StructField("long", DataTypes.DoubleType, false, Metadata.empty()),
    new StructField("dockcount", DataTypes.IntegerType, false, Metadata.empty()),
    new StructField("landmark", DataTypes.StringType, false, Metadata.empty()),
    new StructField("installation", DataTypes.StringType, false, Metadata.empty())
});

Dataset<Row> edgeDF = spark.read().option("header", "true").schema(edgeSchema)
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-12\\Input\\201508_trip_data.csv");
Dataset<Row> vertexDF = spark.read().option("header", "true").schema(vertexSchema)
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-12\\Input\\201508_station_data.csv");

GraphFrame g = new GraphFrame(vertexDF, edgeDF);
```

## Concatenate chunks
There is no output for this part until the Output DataFrame section.  
  
For this part, the latitude and longitude columns were merged into a single coordinates column and the latitude and longitude columns were dropped.    
```java
vertexDF = vertexDF.withColumn("Coords", concat(col("lat"), lit(','), col("long"))).drop("lat").drop("long");
```

## Remove duplicates
There is no output for this part until the Output DataFrame section.  
  
This was just a simple removal of duplicate entries.  
```java
vertexDF = vertexDF.distinct();
```

## Rename Columns
There is no output for this part until the Output DataFrame section.  
  
The following columns were renamed to comply with the requirement of utilizing the graph analyses: Start Terminal to src, End Terminal to dst and station_id to id.
```java
edgeDF = edgeDF.withColumnRenamed("Start Terminal", "src");
edgeDF = edgeDF.withColumnRenamed("End Terminal", "dst");
vertexDF = vertexDF.withColumnRenamed("station_id", "id");
```

## Output DataFrame
[Output File](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Output/Part1q5/part-00000-82b0ada3-df06-4e40-9851-6ea793da1ab2-c000.csv)  
  
After the columns were concatenated, duplicates removed and columns renamed, the vertex dataframe was output to a file.
```java
vertexDF.coalesce(1).write().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-12\\Output\\Part1q5");
```

## Create vertices
The vertices were created in the input phase. There is no output for this part because it was in the Output DataFrame section.  
  
```java
StructType vertexSchema = new StructType(new StructField[] {
    new StructField("station_id", DataTypes.IntegerType, false, Metadata.empty()),
    new StructField("name", DataTypes.StringType, false, Metadata.empty()),
    new StructField("lat", DataTypes.DoubleType, false, Metadata.empty()),
    new StructField("long", DataTypes.DoubleType, false, Metadata.empty()),
    new StructField("dockcount", DataTypes.IntegerType, false, Metadata.empty()),
    new StructField("landmark", DataTypes.StringType, false, Metadata.empty()),
    new StructField("installation", DataTypes.StringType, false, Metadata.empty())
});

Dataset<Row> vertexDF = spark.read().option("header", "true").schema(vertexSchema)
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-12\\Input\\201508_station_data.csv");
```

## Show some vertices
[Output File](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Output/Part1q7/part-00000-9b057e52-268a-43e8-b773-63f3d2ece7cd-c000.csv)  
  
This is a simple call to vertices for the graphframe.  
```java
g.vertices().coalesce(1).write().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-12\\Output\\Part1q7");
```

## Show some edges
[Output File](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Output/Part1q8/part-00000-f2beb680-6be0-445e-993c-d242d558958b-c000.csv)  
  
Just like the previous section except edges was used in the place of vertices.  
```java
g.edges()
    .coalesce(1).write().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-12\\Output\\Part1q8");
```

## Vertex in-Degree
[Output File](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Output/Part1q9/part-00000-9fca4abd-d983-441f-a065-79e8b7b4e5f6-c000.csv)  
  
The function inDegrees() returns the number of edges going into each vertex.
```java
g.inDegrees().orderBy(desc("inDegree"))
    .coalesce(1).write().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-12\\Output\\Part1q9");
```

## Vertex out-Degree
[Output File](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Output/Part1q10/part-00000-c5902566-77ae-4c4f-8d33-995377d721ac-c000.csv)  
  
The function outDegrees() returns the number of edges going out of each vertex.
```java
g.outDegrees().orderBy(desc("outDegree"))
    .coalesce(1).write().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-12\\Output\\Part1q10");
```

## Apply the motif findings
The output of this section was taking too long to generate thus there is only a screenshot down below.  
  
This was find function looks for a designated pattern with () expressing vertices, [] expressing edges and the expression ()-[]->() designates a source vertex, the connecting edge and destination vertex. A name can be give for each vertex and edge to designate a pattern. The pattern I selected was to look for paths that formed a triangle. I tried more complex paths but I ran out of memory and was forced to do more simple paths. I also tried finding two vertices that did not have a direct path between them except for an intermediate vertex but I stopped the process after 18 minutes as it was taking too long.
```java
g.find("(a)-[e1]->(b); (b)-[e2]->(c); (c)-[]->(a)").show();
```
![Motif Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Documentation/MotifOutput.png)

# Bonus
## Vertex degree
[Output File](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Output/PartBonusq1/part-00000-986c197e-06d0-464d-943d-a0a19d18cbc8-c000.csv)  
  
Like the in and out degrees, this function, degree, returns the number of edges going into and out of each vertex.  
```java
g.degrees().orderBy(desc("degree"))
    .coalesce(1).write().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-12\\Output\\PartBonusq1");
```

## Most common destinations
[Output File](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Output/PartBonusq2/part-00000-eef885d9-e172-45b9-b0a6-70a73933902c-c000.csv)  
  
To find the most common destinations, I got the destinations of the edges and grouped them together, performed an aggregate count then sorted them in descending order. The most common destination is station_id 70.
```java
g.edges().groupBy("dst").agg(count(lit(1)).alias("count")).orderBy(desc("count"))
    .coalesce(1).write().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-12\\Output\\PartBonusq2");
```

## Highest ratio of in degrees but fewest out degrees
[Output File](https://github.com/JAWolfe04/CS5590/blob/master/ICP-12/Output/PartBonusq3/part-00000-af9262b1-8b0d-4bd9-92e4-4266d53f20cc-c000.csv)  
  
To find the station with the highest ratio of in degrees to out degrees, join the in and out degrees into a table, divide each row's in degree by the out degree then sort the resulting division in descending order. The largest sink vertex is station_id 23 and the largest source is station_id is 16.
```java
Dataset<Row> sink = g.inDegrees().join(g.outDegrees(), 
    g.inDegrees().col("id").equalTo(g.outDegrees().col("id"))).drop(g.inDegrees().col("id"));
sink = sink.withColumn("Sink_ratio", sink.col("inDegree").divide(sink.col("outDegree"))).sort(desc("Sink_ratio"));
    	
sink.coalesce(1).write().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-12\\Output\\PartBonusq3");
```

## Save graphs generated to a file
All graphs were saved to files and presented in previous parts.

# Limitations
* Motifs can run out of memory if given a path greater than 4 points.
* The vertex schema must contain a column named 'id' and edges require columns named 'src' and  'dst'.

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/wJUKqsmUSTk/0.jpg)](https://www.youtube.com/watch?v=wJUKqsmUSTk)

# References
1. [grapframes/user-guide](https://github.com/graphframes/graphframes/blob/master/docs/user-guide.md)
2. [Analyzing Flight Delays with Apache Spark GraphFrames and MapR Database](https://mapr.com/blog/analyzing-flight-delays-with-apache-spark-graphframes-and-mapr-db/)