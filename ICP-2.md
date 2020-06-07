# Introduction
In this lesson, we are going to discuss about Hadoop MapReduce and Hadoop Distributed File System (HDFS)

# Objectives
1. Counting the frequency of words in the given input with MapReduce algorithm
   * Use https://umkc.box.com/s/r4jtmjnoip7g0q8tzyqb2naa78u50t3c, to count the frequency of words.
2. Counting the frequency of words in given text file that starts with letter ‘a’
   * Use https://umkc.box.com/s/r4jtmjnoip7g0q8tzyqb2naa78u50t3c, to count the frequency of words.

# Methods
## Counting the frequency of words in the given input with MapReduce algorithm
First, add required sample.txt and WordCount.java to the /home/cloudera directory
![Add required files](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-2/documentation/Add%20required%20files.png)
***
Create a directory named "wordcount" in the hadoop file system with another directory in it called "input"
and add the sample.txt file to the input directory
![Create wordcount and input directories in hadoop](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-2/documentation/Wordcount%20and%20input.png)
***
Create a build repository and compile the WordCount.java file
![Compile wordcount](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-2/documentation/Compile%20wordcount.png)
***
Run the compiled jar file on hadoop with the input file and use the /user/cloudera/wordcount/output
![Run jar](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-2/documentation/Run%20wordcount.png)
***
Check the output file
![Output File](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-2/documentation/wordcountOutput.png)

## Counting the frequency of words in given text file that starts with letter ‘a’

Add a line to the reduce function to only add keys beginning with either 'A' or 'a'so that only words beginning with 'A' or 'a' are added to the output
![Line to add to wordcount](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-2/documentation/AddLetterCheck.png)
***
Create a directory named "wordcountas" in the hadoop file system with another directory in it called "input"
and add the sample.txt file to the input directory
![Create wordcount and input directories in hadoop](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-2/documentation/SampleWordcountas.png)
***
Create a build repository and compile the WordCountAs.java file
![Compile wordcountas](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-2/documentation/CompiledWordcountas.png)
![Compile wordcountas](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-2/documentation/SampleWordcountasConsole.png)
***
Run the compiled jar file on hadoop with the input file and use the /user/cloudera/wordcountas/output and check the output file
![Run jar and check output](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-2/documentation/runWordCountAs.png)

# References
1. [Hadoop with Cloudera VM (the Word Count Example)](https://github.com/chenmiao/Big_Data_Analytics_Web_Text/wiki/Hadoop-with-Cloudera-VM-(the-Word-Count-Example))
2. [Example: WordCount v1.0](https://docs.cloudera.com/documentation/other/tutorial/CDH5/topics/ht_wordcount1.html)
3. [Example: WordCount v2.0](https://docs.cloudera.com/documentation/other/tutorial/CDH5/topics/ht_wordcount2.html)
4. [Example: WordCount v3.0](https://docs.cloudera.com/documentation/other/tutorial/CDH5/topics/ht_wordcount3.html)