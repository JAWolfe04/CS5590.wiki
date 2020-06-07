* [Introduction](#Introduction)
* [Features](#Features)
* [Input](#Input)
* [Output](#Output)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
Apache Spark is a unified analytics engine for big data processing, with built-in modules for streaming, SQL, machine learning and graph processing. The first part of this ICP uses transformations and actions with Spark to process data stored as a RDD to perform an analysis of the data. I used the work of Shakespeare in a text as the input to perform a word count of words beginning with z and removing all punctuation, empty lines, converting to lowercase and ordering the words in descending order.  

![MapReduce Process](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-8/Documentation/Map%20Reduce%20Process.png)

The second part of the ICP performs a secondary sort on a dataset by using a partition. The dataset consists of temperatures for corresponding dates. The program groups the dates by month and lists the temperatures for each month with the dates and temperatures sorted.

# Features
* Part 1 - Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. 
     * Present your use case in map reduce paradigm as shown below (for word count).
* Part 2 -Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.

# Input

### Part 1
The Shakespeare text file consists of the work of Shakespeare with 175431 lines. Some lines are empty and most consist of various lines of prose with varying punctuation.
* [Shakespeare Input](https://github.com/JAWolfe04/CS5590/tree/master/ICP-8/Input/all-shakespeare.txt)

### Part 2
The Temperature dataset is a set of dates and temperatures with 15 lines and 4 columns. Column 1 - Year, Column 2 - Month, Column 3 - Day, Column 4 - Temperature
* [Temperature Input](https://github.com/JAWolfe04/CS5590/tree/master/ICP-8/Input/Temperature.txt)

# Approach

### Part 1
[Part 1 Source Code](https://github.com/JAWolfe04/CS5590/tree/master/ICP-8/ICP8/src/main/java/ICP8/ICP8/App.java)  


The first part of the program is to create a Spark context and import the text file with the spark context.  
```java
SparkSession spark = SparkSession.builder().appName("ICP8").master("local").getOrCreate();
JavaSparkContext jsc = JavaSparkContext.fromSparkContext(spark.sparkContext());

JavaRDD<String> data = jsc.textFile("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-8\\Input", 1);
```

The data was then processed and saved to a text file using the transformations: map, flatmap, filter, mapToPair and sortByKey; and actions: reduceByKey, coalesce and saveAsTextFile.  
```java
JavaPairRDD<String, Integer> wordCount = data
    	// remove , . | ( ) : ' ? - ! ;
    	.map(s -> s.replaceAll("[\\,\\.\\|\\(\\)\\:\\'\\?\\-\\!\\;]",""))
    			
    	// split by spaces
    	.flatMap(s -> Arrays.asList(s.split(" ")).iterator())
    			
    	// split by tabs
    	.flatMap(s -> Arrays.asList(s.split("\t")).iterator())
    			
    	// remove empty entries
    	.filter(s -> s.length() > 0)
    	
    	// convert to lowercase to make case insensitive
    	.map(s -> s.toLowerCase())
    			
    	// return counts of words beginning with z
    	.filter(s -> s.charAt(0) == 'z')
    			
    	// map words
    	.mapToPair(s -> new Tuple2<>(s, 1))
    			
    	// reduce like words
    	.reduceByKey((a, b) -> a + b)
    			
    	// exchange word and count
    	.mapToPair(x -> x.swap())
    			
    	// sort with highest count first
    	.sortByKey(false)
    			
    	// swap again
    	.mapToPair(x -> x.swap());

wordCount.coalesce(1).saveAsTextFile("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-8\\Output\\Part1");
```

Once the code was complete, it was run on eclipse:  
![Run Part 1](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-8/Documentation/Run%20Part%201.png)

### Part 2
[Part 2 Source Code](https://github.com/JAWolfe04/CS5590/tree/master/ICP-8/secondarysort/src/main/java/ICP8/secondarysort/App.java)  


The first part of the program is to create a Spark context and import the text file with the spark context. 
```java
SparkSession spark = SparkSession.builder().appName("ICP8").master("local").getOrCreate();
JavaSparkContext jsc = JavaSparkContext.fromSparkContext(spark.sparkContext());

JavaRDD<String> data = jsc.textFile("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-8\\Input\\Temperature.txt", 1);
```

Then the data was mapped to tuples and partitioned:  
```java
JavaPairRDD<Tuple2<String, Integer>,Integer> nestedData = data.mapToPair(e -> createNestedData(e));
JavaPairRDD<Tuple2<String, Integer>,Integer> partedData = nestedData.partitionBy(new HashPartitioner(2));
```

A tuple was nested inside another tuple of date and temperature data with the format, ((date, temperature), temperature)  
```java
private static Tuple2<Tuple2<String, Integer>,Integer> createNestedData(String line) {
	String[] data = line.split(",");
	int temperature = Integer.parseInt(data[3]);
	String date = data[0] + "-" + data[1];
	Tuple2<String, Integer> out = new Tuple2<String, Integer>(date, temperature);
	return new Tuple2<>(out, temperature);
}
```

A new tuple was then created from the date and temperature data grouped by date, the list of temperatures are then sorted and finally the keys are sorted.  
```java
JavaPairRDD<String, List<Integer>> result = partedData
    // Create a new tuple with the date and temperature for grouping
    .mapToPair(s -> new Tuple2<>(s._1._1, s._2))
    // Group similar keys
    .groupByKey()
    // Sort the values
    .mapValues(s -> { 
    	List<Integer> val = new ArrayList<Integer>();
    	s.iterator().forEachRemaining(val::add);
    	Collections.sort(val);
    	return val; 
    })
    // Sort by key to have ordered keys
    .sortByKey();
```

The processed data is then condensed and saved to a text file.  
```java
result.coalesce(1).saveAsTextFile("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-8\\Output\\Part2");
```

Once the code was complete, it was run on eclipse:  
![Run Part 2](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-8/Documentation/Run%20Part%202.png)

# Output
This output consists of all the words beginning with z and the count for each sorted in descending order.
* [Part 1 Output](https://github.com/JAWolfe04/CS5590/tree/master/ICP-8/Output/Part1/part-00000)

This output consists of the temperatures grouped by month with the months sorted in ascending order and the temperatures listed in ascending order.
* [Part 2 Output](https://github.com/JAWolfe04/CS5590/tree/master/ICP-8/Output/Part2/part-00000)

# Youtube Video
Sorry about the bad audio quality of the video.  
[![Video Demonstration](https://img.youtube.com/vi/2EOS-IivT3M/0.jpg)](https://www.youtube.com/watch?v=2EOS-IivT3M)

# References
1. [Apache Spark Examples](https://spark.apache.org/examples.html)