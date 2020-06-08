# Intro
In this project, we utilize map reduce to multiply matrices in the Hadoop distributed file system. This is done by taking in two input text files each with a matrix and outputs a text file of the resulting multiplied matrix. 

The input for this lab are two matrices consisting of the following:
```
M,0,0,1
M,0,1,2
M,0,2,3
M,1,0,4
M,1,1,5
M,1,2,6
```
for the M matrix, and 
```
N,0,0,1  
N,0,1,2
N,1,0,3
N,1,1,4
N,2,0,5
N,2,1,6
```
for the N matrix.

In the mapping stage, each line of the input is separated into elements to identify the matrix, its row and column and the value. The first element of each line should be an identifier, M or N, of the matrix. The input from the M matrix will produce key-value pairs for each column in the N matrix for each cell in the M matrix and the N matrix will produce key-value pairs for each row in the M matrix. Resulting in the following pairings:
```
(0,0),(M,0,1)  (0,0)(N,0,1)
(0,1),(M,0,1)  (1,0)(N,0,1)
(0,0),(M,1,2)  (0,1)(N,0,2)
(0,1),(M,1,2)  (1,1)(N,0,2)
(0,0),(M,2,3)  (0,0)(N,1,3)
(0,1),(M,2,3)  (1,0)(N,1,3)
(1,0),(M,0,4)  (0,1)(N,1,4)
(1,1),(M,0,4)  (1,1)(N,1,4)
(1,0),(M,1,5)  (0,0)(N,2,5)
(1,1),(M,1,5)  (1,0)(N,2,5)
(1,0),(M,2,6)  (0,1)(N,2,6)
(1,1),(M,2,6)  (1,1)(N,2,6)
```
The following code implements the map stage of the matrix multiplier:
```javascript
int m = Integer.parseInt(conf.get("m"));
int p = Integer.parseInt(conf.get("p"));
String line = value.toString();
// (M, i, j, Mij);
String[] indicesAndValue = line.split(",");
Text outputKey = new Text();
Text outputValue = new Text();
if (indicesAndValue[0].equals("M")) {
	for (int k = 0; k < p; k++) {
		outputKey.set(indicesAndValue[1] + "," + k);
		// outputKey.set(i,k);
		outputValue.set(indicesAndValue[0] + "," + indicesAndValue[2]
				+ "," + indicesAndValue[3]);
		// outputValue.set(M,j,Mij);
		context.write(outputKey, outputValue);
	}
}
else {
	// (N, j, k, Njk);
	for (int i = 0; i < m; i++) {
		outputKey.set(i + "," + indicesAndValue[2]);
		outputValue.set("N," + indicesAndValue[1] + ","
				+ indicesAndValue[3]);
		context.write(outputKey, outputValue);
	}
}
```

Following mapping, the shuffle and group stages combine like keys into keys with lists of values:
```
(0,0),[(M,0,1),(N,0,1),(M,1,2),(N,1,3),(N,2,5),(M,2,3)]
(0,1),[(M,0,1),(N,0,2),(M,1,2),(M,2,3),(N,1,4),(N,2,6)]
(1,0),[(N,0,1),(N,1,3),(M,0,4),(M,1,5),(N,2,5),(M,2,6)]
(1,1),[(N,0,2),(M,0,4),(N,1,4),(M,1,5),(M,2,6),(N,2,6)]
```

Following grouping, the reduce stage separates each list into M and N groups then multiplies values with the same column or row number then sums the products of the grouped list as shown in the following:

```
(0,0)[(M,0,1),(M,1,2),(M,2,3)]
     [(N,0,1),(N,1,3),(N,2,5)]
     [(1*1)+(2*3)+(3*5)] = 22
(0,1)[(M,0,1),(M,1,2),(M,2,3)]
     [(N,0,2),(N,1,4),(N,2,6)]
	 [(1*2)+(2*4)+(3*6)]=28
(1,0)[(M,0,4),(M,1,5),(M,2,6)]
     [(N,0,1),(N,1,3),(N,2,5)]
	 [(4*1)+(5*3)+(6*5)]=49
(1,1)[(M,0,4),(M,1,5),(M,2,6)]
     [(N,0,2),(N,1,4),(N,2,6)]
	 [(4*2)+(5*4)+(6*6)]=64
```

The following code implements the reduce stage of the matrix multiplier:
```javascript
HashMap<Integer, Float> hashA = new HashMap<Integer, Float>();
HashMap<Integer, Float> hashB = new HashMap<Integer, Float>();
for (Text val : values) {
	value = val.toString().split(",");
	if (value[0].equals("M")) {
		hashA.put(Integer.parseInt(value[1]), Float.parseFloat(value[2]));
	} else {
		hashB.put(Integer.parseInt(value[1]), Float.parseFloat(value[2]));
	}
}
int n = Integer.parseInt(context.getConfiguration().get("n"));
float result = 0.0f;
float m_ij;
float n_jk;
for (int j = 0; j < n; j++) {
	m_ij = hashA.containsKey(j) ? hashA.get(j) : 0.0f;
	n_jk = hashB.containsKey(j) ? hashB.get(j) : 0.0f;
	result += m_ij * n_jk;
}
if (result != 0.0f) {
	context.write(null,
			new Text(key.toString() + "," + Float.toString(result)));
}
```
The hardest part of this project was the construction of the program to run on Hadoop. Since the program was provided to us, all that remained was running the program and understanding how it works.

The first step was to import the required program and create the input matrices. 
![Import files](https://github.com/JAWolfe04/CS5590/blob/master/ICP-3/Documentation/Import%20java%20file.png)

Next, the matrices needed to be added to the Hadoop file system. 
![Place input into haddop](https://github.com/JAWolfe04/CS5590/blob/master/ICP-3/Documentation/Put%20matricies%20in%20hadoop.png)

Since the program was a .java file, it needed to be compiled into a jar file.
![Compile jar](https://github.com/JAWolfe04/CS5590/blob/master/ICP-3/Documentation/Compile%20jar.png)

Finally, the program was run on the Hadoop system and the output was exported to the local system.
![Run MatrixManip.jar](https://github.com/JAWolfe04/CS5590/blob/master/ICP-3/Documentation/Run%20MatrixManip.png)

# Output
After the program has summed each product in the reduce stage, the result is saved in the output with the format of row,col,value format.
```
0,0,22.0
0,1,28.0
1,0,49.0
1,1,64.0
```
This represents the following matrix:
```
22  28
49  64
```
The following shows the results in Hue.
![Hue Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-3/Documentation/Hue%20Output.png)

# Limitations
* There cannot be an output file in hadoop to run this program

# Features
* Multiplies two matricies together and returns the resulting matrix
* Accepts each matrix as a txt file
* Outputs a matrix of the multiplied input matricies

# References
1. [Matrix Multiply Github](https://github.com/marufaytekin/MatrixMultiply)