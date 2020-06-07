<h1>Objectives</h1>
<p>In this ICP, we are instructed to:</p>
<ul>
<li>Load the dataset, "shakespeare.txt", into hadoop hdfs</li>
<li>Using the dataset, "word_list.txt", append it to the "shakespeare.txt" using hadoop</li>
<li>Visualize the resulting appended file with Hue</li>
<li>View the first and last lines of the resulting file using hdfs commands</li>
<li>Create a new text file and append all 3 previous files into it</li>
</ul>
<h1>Steps</h1>
<h2>Load the dataset, "shakespeare.txt", into hadoop hdfs</h2>
<p>First the datasets must be downloaded into the virtual machine. Then the "shakespeare.txt" file is copied into hdfs</p>
<img src="https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-1/Documentation/Downloaded%20Sets.png" alt="Downloaded Datasets in Cloudera">
<h2>Using the dataset, "word_list.txt", append it to the "shakespeare.txt" using hadoop</h2>
<p>"word_list.txt" is then appended to the "shakespeare.txt" using hadoop</p>
<img src="https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-1/Documentation/Appended%20word_shakespeare.png" alt="Appending word_list to shakespeare in hadoop">
<h2>Visualize the resulting appended file with Hue</h2>
<p>Hue can then visualize the appended file showing that the first page is from shakespeare and the last is Moby Word II</p>
<img src="https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-1/Documentation/Hue%20Capture%20Page%201.png" alt="Shakespeare Example in Hue">
<img src="https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-1/Documentation/Hue%20Capture%20Page%202.png" alt="Moby Word II Example in Hue">
<h2>View the first and last lines of the resulting file using hdfs commands</h2>
<p>Used reference 1, "Get a few lines of HDFS data", to create the command.</p>
<img src="https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-1/Documentation/First%20and%20Last%20Lines.png" alt="First and last lines of the merged file">
<h2>Create a new text file and append all 3 previous files into it</h2>
<p>The merged dataset is copied to the local file system because the append command will only append files from the local file system and not those from hdfs. Attempting to append a file in hdfs to another file in hdfs returns a file not found from the file attempting to be appended.</p>
<img src="https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-1/Documentation/Pull%20from%20hdfs.png" alt="Copying merged dataset into local">
<p>Create a new empty file in hdfs, then append shakespeare.txt, word_list.txt and merged.txt into the newly created file</p>
<img src="https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-1/Documentation/Appended%20mashup.png" alt="Creating new empty file in hdfs and append">
<p>The files are appended as word_list, shakespeare, then merged.txt, which is shakespeare then word_list. Thus the beginning and end of the mashup.txt should start and end with word_list and be double the size of merged.txt of 2738 pages from 1369 pages.</p>
<img src="https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-1/Documentation/Mashup%20Hue%201.png" alt="Mashup.txt Hue Start">
<img src="https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-1/Documentation/Mashup%20Hue%202.png" alt="Mashup.txt Hue End">
<h1>Conclusion</h1>
<p>This ICP introduced the Hadoop environment and basic commands for file manipulation.</p>
<h1>References</h1>
<ol>
<li><a href="https://stackoverflow.com/questions/22090833/get-a-few-lines-of-hdfs-data">Get a few lines of HDFS data</a></li>
</ol>