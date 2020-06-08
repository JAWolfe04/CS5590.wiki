* [Introduction](#Introduction)
* [Input](#Input)
* [Part 1](#Part-1)
* [Part 2](#Part-2)
* [Part 3](#Part-3)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
Spark Streaming is an extension of the core Spark API that enables scalable, high-throughput, fault-tolerant stream processing of live data streams. Spark Streaming provides a high-level abstraction called discretized stream or DStream, which represents a continuous stream of data.  
This ICP consists of three parts:
* Spark Streaming using Log File Generator
    * Use Spark streaming on a file directory with files being added by a file generator you created.
* Spark Streamingfor TCP Socket
    * Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket using the Netcat utility
* Spark Streaming for Character Frequency using TCP Socket
    * Write a spark character frequency program receiving data from a data server listening on a TCP socket using the Netcat utility

# Input
The first part randomly generates files from a file called [lorum.txt](). The rest of the input is entered by hand and is just words in lowercase of equal length to demonstrate the functioning of the application.

# Part 1
[File Generator Source Code](https://github.com/JAWolfe04/CS5590/blob/master/ICP-11/Source%20Code/FileGenerator/src/icp11/filegen/App.java)  
The first part of this part is the creation of a file generator that selects a random amount of the last rows from the file [lorum.txt]() and generates a new file to a specified directory every 5 seconds.
```java
public static void main(String[] args) throws InterruptedException, IOException {
    int fileNum = 1;
    Random rand = new Random();
    List<String> lines = readIntoList("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-11\\Input\\lorem.txt");
    while(fileNum <= 30) {
        System.out.print("creating file log" + fileNum + ".txt\n");
        FileWriter writer = new FileWriter("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-11\\Input\\Logs\\log" 
            + fileNum + ".txt");
        int linenumber = rand.nextInt(lines.size() - 10);
        for(String line : lines.subList(linenumber, lines.size())) {
            writer.write(line + " ");
        }
        writer.close();
        ++fileNum;
        Thread.sleep(5000);
    }
}

private static List<String> readIntoList(String fileName) {
    List<String> lines = Collections.emptyList();
    try {
        lines = Files.readAllLines(Paths.get(fileName), StandardCharsets.UTF_8);
    } catch (IOException e) {
        e.printStackTrace();
    }
    return lines;
}
```
[Spark Streaming Source Code](https://github.com/JAWolfe04/CS5590/blob/master/ICP-11/Source%20Code/streaming/src/main/java/icp11/streaming/App.java)  
The next step was to create a spark streaming application streaming on a specified directory and perform a word count on the incoming data.
```java
SparkSession spark = SparkSession.builder().appName("streaming").master("local[*]").getOrCreate();
JavaSparkContext jsc = JavaSparkContext.fromSparkContext(spark.sparkContext());
JavaStreamingContext ssc = new JavaStreamingContext(jsc, Durations.seconds(1));
Logger.getRootLogger().setLevel(Level.ERROR);
    	
JavaDStream<String> lines = ssc.textFileStream("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-11\\Input\\Logs");
JavaPairDStream<String, Integer> counts = lines.flatMap(l -> Arrays.asList(l.split(" ")).iterator())
    .mapToPair(word -> new Tuple2<>(word, 1))
    .reduceByKey((a, b) -> a + b);
counts.print();
ssc.start();
ssc.awaitTermination();
```
![Run file generator](https://github.com/JAWolfe04/CS5590/blob/master/ICP-11/Documentation/Run%20file%20gen.png)
![Run file streaming word count](https://github.com/JAWolfe04/CS5590/blob/master/ICP-11/Documentation/Run%20streaming.png)

# Part 2
[Port Streaming Source Code](https://github.com/JAWolfe04/CS5590/blob/master/ICP-11/Source%20Code/portstreaming/src/main/java/icp11/portstreaming/App.java)  
For this part, an application like the Spark Streaming app in Part 1 was created except instead of streaming from a directory, the app streams through the localhost on port 9999 then performed a word count on the incoming data.  
```java
SparkSession spark = SparkSession.builder().appName("portstreaming").master("local[*]").getOrCreate();
JavaSparkContext jsc = JavaSparkContext.fromSparkContext(spark.sparkContext());
JavaStreamingContext ssc = new JavaStreamingContext(jsc, Durations.seconds(5));
Logger.getRootLogger().setLevel(Level.ERROR);
    	
JavaReceiverInputDStream<String> data = ssc.socketTextStream("localhost",9999);
JavaPairDStream<String, Integer> counts = data.flatMap(l -> Arrays.asList(l.split(" ")).iterator())
    .mapToPair(word -> new Tuple2<>(word, 1))
    .reduceByKey((a, b) -> a + b);
counts.print();
ssc.start();
ssc.awaitTermination();
```
The next part was to utilize Netcat to post data to the localhost port 9999 using the following command and feeding it data:  
```
nc -l -p 9999
Many desktop publishing packages and web page editors now use Lorem Ipsum as
their default model text, and a search for 'lorem ipsum' will uncover many
web sites still in their infancy. Various versions have evolved over the years,
```
![Run Netcat for word count](https://github.com/JAWolfe04/CS5590/blob/master/ICP-11/Documentation/Run%20Netcat%20word%20count.png)
![Run port streaming word count](https://github.com/JAWolfe04/CS5590/blob/master/ICP-11/Documentation/Run%20port%20streaming.png)

# Part 3
[Character Frequency Source Code](https://github.com/JAWolfe04/CS5590/blob/master/ICP-11/Source%20Code/charactercount/src/main/java/icp11/charactercount/App.java)  
This final part requires making an application like the one made in part 2 but instead of performing a word count on the streamed data, the app will give the character frequency and list of distinct words from the data. To do the character frequency, the words are separated out, counted and a list distinct word was recorded. Then each word was separated by character then the number of characters were counted then the character count was divided by the word count to get the character frequency.  
```java
public static void main( String[] args ) throws InterruptedException
{
    SparkSession spark = SparkSession.builder().appName("charactercount").master("local[*]").getOrCreate();
    JavaSparkContext jsc = JavaSparkContext.fromSparkContext(spark.sparkContext());
    JavaStreamingContext ssc = new JavaStreamingContext(jsc, Durations.seconds(5));
    Logger.getRootLogger().setLevel(Level.ERROR);
    	
    JavaReceiverInputDStream<String> data = ssc.socketTextStream("localhost",9999);
    JavaDStream<String> words = data.flatMap(l -> Arrays.asList(l.split(" ")).iterator());
    System.out.print("Character Count\t=> List of Words (Distinct)\n");
    words.foreachRDD(App::showWordLength);
    ssc.start();
    ssc.awaitTermination();
}
    
private static void showWordLength(JavaRDD<String> word) {
    List<String> distinctWords = word.distinct().collect();
    Long chrCount = word.flatMap(l -> Arrays.asList(l.split("")).iterator()).count();
    Long count = word.count();
    	
    if(chrCount > 0)// tin ten too cat dog // to in an be me by of it to be or be be
        System.out.print(chrCount / count + "\t\t=> " + distinctWords + "\n");
}
```
Then Netcat was run with manually entered test phrases:  
```
nc -l -p 9999
tin ten too cat dog
to in an be me by of it to be or be be
```
![Run Netcat for character frequency](https://github.com/JAWolfe04/CS5590/blob/master/ICP-11/Documentation/Run%20Netcat%20chr%20count.png)
![Run port streaming character frequency](https://github.com/JAWolfe04/CS5590/blob/master/ICP-11/Documentation/Run%20port%20streaming%20chr%20freq.png)

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/ZxUcMvYHA24/0.jpg)](https://www.youtube.com/watch?v=ZxUcMvYHA24)

# References
1. [Spark Streaming](https://spark.apache.org/docs/latest/streaming-programming-guide.html#initializing-streamingcontext)
2. [Different ways of Reading a text file in Java](https://www.geeksforgeeks.org/different-ways-reading-text-file-java/)
3. [How to write an ArrayList of Strings into a text file?](https://stackoverflow.com/questions/6548157/how-to-write-an-arraylist-of-strings-into-a-text-file)