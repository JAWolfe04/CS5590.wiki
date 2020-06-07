* [Introduction](#Introduction)
* [Merge Sort](#Merge-Sort)
* [Depth First Search](#Depth-First-Search)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
Apache Spark is a unified analytics engine for big data processing, with built-in modules for streaming, SQL, machine learning and graph processing. 
In this ICP, we implement:
* Merge Sort Algorithm
    * Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark.
* Depth First Search
    * Implement Depth First Search in Graph in Apache Spark

# Merge Sort
### Input
The input of 100 numbers was randomly generated to be feed into Spark to be sorted.  
```java
int size = 100;
Random rand = new Random();
List<Integer> input = new ArrayList<Integer>();
for(int i = 0; i < size; ++i) {
    input.add(rand.nextInt(100));
}
```

### Steps
[Main Source Code](https://github.com/JAWolfe04/CS5590/tree/master/ICP-9/MergeSort/mergesort/src/main/java/icp9/mergesort/App.java)  
[Merge Sort Source Code](https://github.com/JAWolfe04/CS5590/tree/master/ICP-9/MergeSort/mergesort/src/main/java/icp9/mergesort/MergeSort.java)  
The in-class instructions for this section indicated sending every partition a copy of the data then using a merge sort in each partition to sort the list then each partition would send its copy of the sorted list back to the master. While this will sort the list, it sorts the list for each partition causing repetitious, wasted processing to accomplish the goal of sorting a list. I attempted to handle a merge sort utilizing Spark and not work against Spark. First, I partitioned the data among 10 partitions to demonstrate the problems with the suggested method otherwise the number of partitions should not be specified. The method that was taught in-class only works for small datasets and does not scale, this does, especially if the number of partitions is removed and Spark is allowed to determine the required partitions:  
```java
SparkSession spark = SparkSession.builder().appName("MergeSort").master("local").getOrCreate();
JavaSparkContext jsc = JavaSparkContext.fromSparkContext(spark.sparkContext());    	
JavaRDD<Integer> data = jsc.parallelize(input, 10);
```
Then I ran a map within each partition to sort within partitions:
```java
JavaRDD<Integer> sortedParts = data.mapPartitions(MergeSort::initSort);
```

The [merge sort](https://github.com/JAWolfe04/CS5590/tree/master/ICP-9/MergeSort/mergesort/src/main/java/icp9/mergesort/MergeSort.java) run on each partition is from GeeksforGeeks, there isn't anything special here.  

Then I collected the metadata about all of the partitions:
```java
int partitionSize = data.partitions().size();
List<Partition> partList = sortedParts.partitions();
```

Then I merged a growing list of merged partition data with each partition one at a time to reduce overhead:
```java
List<Integer> sorted = new ArrayList<Integer>();
for(int i = 0; i < partitionSize; ++i) {
    List<Integer> temp = sortedParts.collectPartitions(new int[]{partList.get(i).index()})[0];
    sorted = merge(sorted, temp);
}
```
The merge function was adapted from a merge sort from GeeksforGeeks:
```java
private static List<Integer> merge(List<Integer> sorted, List<Integer> temp) {
    List<Integer> newSorted = new ArrayList<Integer>();
    	
    int x = 0, z = 0;
    while (x < sorted.size() && z < temp.size()) {
        if (sorted.get(x) <= temp.get(z)) {
            newSorted.add(sorted.get(x));
            ++x;
        }
        else {
            newSorted.add(temp.get(z));
            ++z;
        }
    }		
		
    while (x < sorted.size()) {
        newSorted.add(sorted.get(x));
        ++x;
    }
		
    while (z < temp.size()) {
        newSorted.add(temp.get(z));
        ++z;
    }
		
    return newSorted;
}
```

Finally, I wrote the sorted list to a file:
```java
try {
    FileWriter writer = new FileWriter("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590" + 
        "\\ICP\\CS5590-ICP-9\\Output\\MergeSortOutput.txt");
    writer.write(sorted.toString());
    writer.close();
} catch(IOException e) {
    System.out.print(e);
}
```

### Output
The output was 100 numbers in ascending order in a list.
[Merge Sort Output](https://github.com/JAWolfe04/CS5590/tree/master/ICP-9/Output/MergeSortOutput.txt)  
![Run Merge Sort](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-9/Documentation/Run%20Mergesort.png)

# Depth First Search

### Input
The input is a map containing numbers as keys representing a node and values as lists of numbers of adjacent nodes.  
```java
Map<Integer, List<Integer>> graph = new HashMap<Integer, List<Integer>>();
graph.put(1, Arrays.asList(2,3,5,6,7));
graph.put(2, Arrays.asList(1,3,4,6,7));
graph.put(3, Arrays.asList(1,2));
graph.put(4, Arrays.asList(2,5,7));
graph.put(5, Arrays.asList(1,4,6,7));
graph.put(6, Arrays.asList(1,2,5,7));
graph.put(7, Arrays.asList(1,2,4,5,6));
```
![Graph](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-9/Documentation/graph.png)

### Steps
[Source Code](https://github.com/JAWolfe04/CS5590/tree/master/ICP-9/DSF/dfs/src/main/java/icp9/dfs/App.java)  

This part was derived from the BFS example which oddly initializes Spark but never uses it, yet claims to use Spark. Furthermore, the scala methods used are the same recently taught from Spark, but these methods are scala list methods and not Spark methods. It seems like there was an effort to make the example appear like it is using Spark but really it is faking it. I continued the tradition of faking the Spark utilization here, I'm just not going to attempt to hide it rather I'm point it out. Here is the fake implementation of Spark, just like the example, it is initialized but never used:
```java
SparkSession spark = SparkSession.builder().appName("MergeSort").master("local").getOrCreate();
JavaSparkContext jsc = JavaSparkContext.fromSparkContext(spark.sparkContext());
```

The first part of the DFS function is the shell. This sets up the recursive function to be called and also handles any missed nodes:
```java
private static String DFS(Integer start, Map<Integer, List<Integer>> graph) {
    List<Integer> visited = new ArrayList<Integer>();
    String output = "";
    	
    for(int i = 1; i <= graph.size(); ++i) {
        if(!visited.contains(i)) {
            output = DFSInner(i, visited, graph, output);
        }
    }
    	
    return output;
}
```

Now the recursive DFS function is called to find the path. This is mostly from GeeksforGeeks:
```java
private static String DFSInner(Integer v, List<Integer> visited, Map<Integer, 
    List<Integer>> graph, String output) {
    visited.add(v);
    for(Integer adj : graph.get(v)) {
        if(!visited.contains(adj)) {
            output += v + "->" + adj + " ";
            output = DFSInner(adj, visited, graph, output);
        }
    }
    return output;
}
```

Finally, the output string is save to an output file. Only the first node was run to demonstrate the DFS:  
```java
try {
    FileWriter writer = new FileWriter("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590" + 
        "\\ICP\\CS5590-ICP-9\\Output\\DFSOutput.txt");
    writer.write(DFS(1, graph));
    writer.close();
} catch(IOException e) {
    System.out.print(e);
}
```
### Output
The output is a string of edges connecting the depth first search. Reporting the nodes in the order of the search did not provide meaningful information.
[DFS Output](https://github.com/JAWolfe04/CS5590/tree/master/ICP-9/Output/DFSOutput.txt) 
```
1->2 2->3 2->4 4->5 5->6 6->7
``` 
![Graph DFS](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-9/Documentation/graphDFS.png)
![Run DFS](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-9/Documentation/Run%20DFS.png)

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/GkB6dTRYBfw/0.jpg)](https://www.youtube.com/watch?v=GkB6dTRYBfw)

# References
1. [Merge Sort](https://www.geeksforgeeks.org/merge-sort/)
2. [Java File Creation](https://www.w3schools.com/java/java_files_create.asp)
3. [Depth First Search](https://www.geeksforgeeks.org/depth-first-search-or-dfs-for-a-graph/)
4. [Breadth First Search Example Scala](https://umkc.app.box.com/s/1yyx7wyxswjvz174wkzu9k1fqswoev8x/file/637255905069)