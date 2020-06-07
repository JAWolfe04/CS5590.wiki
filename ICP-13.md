* [Introduction](#Introduction)
* [Input](#Input)
* [Steps](#Steps)
* [Limitations](#Limitations)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
This ICP focuses on the more complex algorithms using GraphX and GraphFrames extending the material from the previous ICP.  
In this ICP the requirements are:  
* Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.
* Triangle Count
* Find Shortest Paths w.r.t. Landmarks
* Apply Page Rank algorithm on the dataset
* Save graphs generated to a file
* Apply Label Propagation Algorithm
* Apply BFS algorithm

# Input
[201508_station_data.csv](https://github.com/JAWolfe04/CS5590/tree/master/ICP-13/Input/201508_station_data.csv)  
[201508_trip_data.csv](https://github.com/JAWolfe04/CS5590/tree/master/ICP-13/Input/201508_trip_data.csv)  

This ICP uses 2 datasets, 201508_station_data.csv for vertices and 201508_trip_data.csv for edge data. The station data consists of 70 rows with 7 columns: station_id, name, lat, long, dockcount, landmark and installation. The trip data consists of 51927 rows and 11 columns: Trip ID, Duration, Start Date, Start Station, Start Terminal, End Date, End Station, End Terminal, Bike #, Subscriber Type and Zip Code.

# Steps
## Import Dataset
The first step is to import the csv data sets with their schema; rename columns to indicate vertex identifier(id), source vertex(src) and destination vertex(dst); and remove duplicate rows:  
```java
StructType edgeSchema = new StructType(new StructField[] {
    new StructField("Trip ID", DataTypes.StringType, false, Metadata.empty()),
    new StructField("Duration", DataTypes.StringType, false, Metadata.empty()),
    new StructField("Start Date", DataTypes.StringType, false, Metadata.empty()),
    new StructField("Start Station", DataTypes.StringType, false, Metadata.empty()),
    new StructField("Start Terminal", DataTypes.StringType, false, Metadata.empty()),
    new StructField("End Date", DataTypes.StringType, false, Metadata.empty()),
    new StructField("End Station", DataTypes.StringType, false, Metadata.empty()),
    new StructField("End Terminal", DataTypes.StringType, false, Metadata.empty()),
    new StructField("Bike #", DataTypes.StringType, false, Metadata.empty()),
    new StructField("Subscriber Type", DataTypes.StringType, false, Metadata.empty()),
    new StructField("Zip Code", DataTypes.StringType, false, Metadata.empty())
});

StructType vertexSchema = new StructType(new StructField[] {
    new StructField("station_id", DataTypes.StringType, false, Metadata.empty()),
    new StructField("name", DataTypes.StringType, false, Metadata.empty()),
    new StructField("lat", DataTypes.StringType, false, Metadata.empty()),
    new StructField("long", DataTypes.StringType, false, Metadata.empty()),
    new StructField("dockcount", DataTypes.StringType, false, Metadata.empty()),
    new StructField("landmark", DataTypes.StringType, false, Metadata.empty()),
    new StructField("installation", DataTypes.StringType, false, Metadata.empty())
});

Dataset<Row> edgeDF = spark.read().option("header", "true").schema(edgeSchema)
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-13\\Input\\201508_trip_data.csv");
Dataset<Row> vertexDF = spark.read().option("header", "true").schema(vertexSchema)
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-13\\Input\\201508_station_data.csv");

edgeDF = edgeDF.withColumnRenamed("Start Terminal", "src");
edgeDF = edgeDF.withColumnRenamed("End Terminal", "dst");
vertexDF = vertexDF.withColumnRenamed("station_id", "id");

vertexDF = vertexDF.distinct();
edgeDF = edgeDF.distinct();

GraphFrame graph = new GraphFrame(vertexDF, edgeDF);
```
## Triangle Count
[Triangle Count Output](https://github.com/JAWolfe04/CS5590/tree/master/ICP-13/Output/TriangleCount.csv/part-00000-8ce9b9fe-e250-432f-a533-692d6e9f8d7f-c000.csv)  
The Triangle Count is an algorithm that determines the amount of triangles connected to a vertex to show the connectedness of each vertex to the community. The output shows that 34/70 vertices have 561 triangles thus these are likely a large interconnected network whereas 9 vertices have fewer than 20 triangles and are outlying vertices.

```java
Dataset<Row> triangles = graph.triangleCount().run();
```

## Shortest Paths
[Shortest Paths Output](https://github.com/JAWolfe04/CS5590/tree/master/ICP-13/Output/ShortestPath.json/part-00000-6cb6a1cb-bcff-4142-a83f-adca1e2c0199-c000.json)  
This algorithm finds the shortest path between two points. In this case, I am looking for the shortest paths to vertex 50 and 76. 35 out of 70 nodes can reach 50 and 76 while the rest cannot. The output lists the vertices with a map containing the landmarks and the lengths of the shortest paths.  
```java
ArrayList<Object> ids = new ArrayList<Object>();
ids.add("50");
ids.add("76");
Dataset<Row> shortestPath = graph.shortestPaths().landmarks(ids).run().select("id", "distances");
```

## Page Rank algorithm
[Page Rank Output](https://github.com/JAWolfe04/CS5590/tree/master/ICP-13/Output/PageRank.csv/part-00000-01f896e4-5356-4abe-a5e1-6e147c8e818b-c000.csv)  
This algorithm ranks the importance of each vertex depending on its inter-connectivity and connections to other important vertices. Nodes with few incoming edges of low importance will be of low importance but those with a few high importance or many moderate importance nodes will have a high importance. For the case of traveling between stations, a node with high importance is a transportation hub and will allow individuals to easily travel to anywhere in the system. The most important node is San Jose Diridon Caltrain Station with San Francisco Caltrain (Townsend at 4th) in second and 	Mountain View Caltrain Station third.  
```java
GraphFrame result = graph.pageRank().resetProbability(0.15).maxIter(3).run();
```

## Save graphs
All of the graphs were either saved as csv or json format:  
```java
triangles.coalesce(1).write().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-13\\Output\\TriangleCount.csv");
shortestPath.coalesce(1).write().option("header", "true")
    .json("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-13\\Output\\ShortestPath.json");
result.vertices().sort(desc("pagerank")).coalesce(1).write().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-13\\Output\\PageRank.csv");
labeling.coalesce(1).write().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-13\\Output\\LabelProp.csv");
bfs.coalesce(1).write().option("header", "true")
    .json("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-13\\Output\\BFS.json");
```

## Label Propagation
[Label Propagation Output](https://github.com/JAWolfe04/CS5590/tree/master/ICP-13/Output/LabelProp.csv/part-00000-afed1d12-d01d-4315-9b06-f4cd5be43413-c000.csv)  
This algorithm assigns labels to node and subsequently labels its adjacent nodes repeating this process of label propagation until all nodes are labeled to identify groups of interconnected networks. 35 nodes are part of a network 463856467968, 11 in network 1623497637888, 6 in network 249108103168, 4 in 249108103169, 5 in network 1425929142272, 3 in network 171798691840, 1 in network 1340029796352, 1 in network 867583393792, 1 in network 498216206336, 1 in network 283467841537, 1 in network 429496729600 and 1 in network 120259084288. With a total of 12 networks and 1 major network.
```java
Dataset<Row> labeling = graph.labelPropagation().maxIter(5).run().select("id", "label");
```

## BFS Algorithm
[BFS Algorithm Output](https://github.com/JAWolfe04/CS5590/tree/master/ICP-13/Output/BFS.json/part-00000-191a1e13-fa00-4442-9e14-257f9618c08c-c000.json)  
This algorithm searches for paths by checking all adjacent nodes, then checking their adjacent nodes and continuing this pattern until all paths are found or a maximum length is reached. For this case, I am looking for paths from vertex 50 to vertex 76. For this algorithm, 46 paths were found where all of them are paths directly connecting 50 to 76.
```java
Dataset<Row> bfs = graph.bfs().fromExpr("id = 50").toExpr("id = 76").maxPathLength(3).run();
```

![Run App](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-13/Documentation/Run%20App.png)

# Limitations
* The input required strings otherwise there was a mismatch error
* Laptop storage was routinely an issue limiting the algorithms
* Time was also an issue as several of the larger tests might have completed but I limited the run time to an hour

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/cxay23KsV1A/0.jpg)](https://www.youtube.com/watch?v=cxay23KsV1A)

# References
1. https://graphframes.github.io/graphframes/docs/_site/user-guide.html