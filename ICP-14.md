* [Introduction](#Introduction)
* [Classification](#Classification)
* [Clustering](#Clustering)
* [Regression](#Regression)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
In this ICP, we learned about the Spark machine learning library and utilized it to perform various analytics:
* Naïve Bayes
* Decision Tree
* Random Forest
* KMeans
* Linear Regression
* Logistic Regression

# Classification
## Input
[diagnosis.csv Dataset](https://github.com/JAWolfe04/CS5590/blob/master/ICP-14/Input/diagnosis.csv)  
The data set of medical info collected about patients diagnosed with urinary tract infections(UTI) or nephritis has 8 features spanning 120 rows:
1. temperature - Temperature of patient { 35C-42C }
2. nausea - Occurrence of nausea { yes, no }
3. lumbar_pain - Lumbar pain { yes, no }
4. urine_pushing - Urine pushing (continuous need for urination) { yes, no }
5. micturition_pains - Micturition pains { yes, no }
6. urethral_burning - Burning of urethra, itch, swelling of urethra outlet { yes, no }
7. uti_dx - decision: Inflammation of urinary bladder { yes, no }
8. nephritis_dx - decision: Nephritis of renal pelvis origin { yes, no }

The independent variables are temperature, nausea, lumbar_pain, urine_pushing, urine_pushing, micturition_pains and  urethral_burning with the dependent variable of nephritis_dx.  

The data set was cleaned by converting the set to UTF-8 then replacing ',' in the temperature column to '.' and replacing ' ' with ','. 

## Steps
[Source Code](https://github.com/JAWolfe04/CS5590/blob/master/ICP-14/Source%20Code/classifyml/src/main/java/icp14/classifyml/App.java)  
The first step was to create Spark session, then create the schema and import the data:  
```java
SparkSession spark = SparkSession.builder().appName("ml").master("local[*]").getOrCreate();
    	
StructType dataSchema = new StructType(new StructField[] {
    new StructField("temperature", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("nausea", DataTypes.StringType, true, Metadata.empty()),
    new StructField("lumbar_pain", DataTypes.StringType, true, Metadata.empty()),
    new StructField("urine_pushing", DataTypes.StringType, true, Metadata.empty()),
    new StructField("micturition_pains", DataTypes.StringType, true, Metadata.empty()),
    new StructField("urethral_burning", DataTypes.StringType, true, Metadata.empty()),
    new StructField("uti_dx", DataTypes.StringType, true, Metadata.empty()),
    new StructField("nephritis_dx", DataTypes.StringType, true, Metadata.empty())
});
    	
Dataset<Row> data = spark.read().option("header", "false").schema(dataSchema)
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-14\\Input\\diagnosis.csv");
```
Next the features were selected and aggregated into a features column:
```java
FeatureHasher hasher = new FeatureHasher()
    .setInputCols(new String[]{"temperature", "nausea", "lumbar_pain", "urine_pushing", "urine_pushing", "micturition_pains", "urethral_burning"})
    .setOutputCol("features");

Dataset<Row> featurized = hasher.transform(data);
```
Then the label for the dependent variable was set:
```java
StringIndexer labelIndexer = new StringIndexer().setInputCol("nephritis_dx").setOutputCol("label");
Dataset<Row> labeledData = labelIndexer.fit(featurized).transform(featurized);
```
Then the data was split into training and testing sets:  
```java
Dataset<Row>[] splits = labeledData.randomSplit(new double[] {0.7, 0.3});
Dataset<Row> trainingData = splits[0];
Dataset<Row> testData = splits[1];
```
At this point the modeling algorithm could use this data to produce a models.

## Naïve Bayes
```java
NaiveBayesModel nbModel = new NaiveBayes().fit(trainingData);

Dataset<Row> nbPredictions = nbModel.transform(testData);
```

## Decision Tree
```java
DecisionTreeClassificationModel dtModel = new DecisionTreeClassifier()
    .setLabelCol("label")
    .setFeaturesCol("features")
    .fit(trainingData);

Dataset<Row> dtPredictions = dtModel.transform(testData);
```

## Random Forest
```java
RandomForestClassificationModel rfModel = new RandomForestClassifier()
    .setLabelCol("label")
    .setFeaturesCol("features")
    .setNumTrees(1)
    .fit(trainingData);

Dataset<Row> rfPredictions = rfModel.transform(testData);
```

## Model Evaluations
At this point the models could be evaluated:  
```java
BinaryClassificationEvaluator AUCEvaluator = new BinaryClassificationEvaluator()
    .setLabelCol("label")
    .setRawPredictionCol("prediction")
    .setMetricName("areaUnderROC");
        
System.out.println("\nNaive Bayes Model:");
System.out.println("AUC = " + AUCEvaluator.evaluate(nbPredictions));
        
System.out.println("\nDecision Tree Model:");
System.out.println("AUC = " + AUCEvaluator.evaluate(dtPredictions));
        
System.out.println("\nRandom Forest Model:");
System.out.println("AUC = " + AUCEvaluator.evaluate(rfPredictions));
```

## Limitations
* Not being able to visualize the data to easily to see trends
* Lack of knowledge of Spark's library to be able to extract more info about the data

## Output
These results show that while Naïve Bayes is a bad predictor, Decision Tree and Random Forest are great predictors.  
```
Naive Bayes Model:
AUC = 0.5

Decision Tree Model:
AUC = 1.0

Random Forest Model:
AUC = 1.0
```
![Classification Results](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-14/Documentation/Classification_Results.png)

## Conclusion
The ability for the Decision Tree model and Random Forest Tree model to correctly predict the diagnosis of nephritis is not surprising because the diagnosis is made via a decision tree of these symptoms.

# Clustering
## Input
[diabetic_data.csv Dataset](https://github.com/JAWolfe04/CS5590/blob/master/ICP-14/Input/diabetic_data.csv)
This data set consists of 55 features spanning 100000 rows. The features I selected from the data set were:
1. readmitted - whether the patient returned to the hospital and if it was within 30 days {NO, <30, >30}
2. time_in_hospital - the time the patient was in the hospital {continuous}
3. num_medications - the number of medications the patient uses {continuous}

This dataset was not cleaned.  

## Steps
[Source Code](https://github.com/JAWolfe04/CS5590/blob/master/ICP-14/Source%20Code/kmeans/src/main/java/icp14/kmeans/App.java)  
The first step was to create a Spark session:
```java
SparkSession spark = SparkSession.builder().appName("ml").master("local[*]").getOrCreate();
```
Then I imported the csv data: 
```java
Dataset<Row> data = spark.read().option("header", "true")
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-14\\Input\\diabetic_data.csv");
```
Then the label for the dependent variable was set: 
```java
StringIndexer labelIndexer = new StringIndexer().setInputCol("readmitted").setOutputCol("readmittedIdx");
    data = labelIndexer.fit(data).transform(data);
```
Next, the imported columns I am using needed to be converted from strings to integers:   
```java
data = data.withColumn("time_in_hospital_int", data.col("time_in_hospital").cast(DataTypes.IntegerType))
    .withColumn("num_medications_int", data.col("num_medications").cast(DataTypes.IntegerType));
```
Next the features were selected and aggregated into a features column:
```java
VectorAssembler assembler = new VectorAssembler().setInputCols(
    new String[]{"readmittedIdx", "time_in_hospital_int", "num_medications_int"})
    .setOutputCol("features")
    .setHandleInvalid("skip");
Dataset<Row> featurized = assembler.transform(data);
```
At this point the modeling algorithm could use this data to produce a model: 
```java
KMeansModel kmModel = new KMeans().setK(2).fit(featurized);
```
Then model could then be evaluated:
```java
Dataset<Row> predictions = kmModel.transform(featurized);
    	
ClusteringEvaluator evaluator = new ClusteringEvaluator();

double silhouette = evaluator.evaluate(predictions);
System.out.println("Silhouette with squared euclidean distance = " + silhouette);

Vector[] centers = kmModel.clusterCenters();
System.out.println("Cluster Centers: ");
for (Vector center: centers) {
   System.out.println(center);
}
```

## Limitations
* Not being able to visualize the data to easily to see trends
* Lack of knowledge of Spark's library to be able to extract more info about the data

## Output
The model does provides a decent grouping.
```
Silhouette with squared squared euclidean distance = 0.68
Cluster Center:
[0.62, 6.31, 25.37]
[0.55, 3.53, 11.8]
```
![K Means Results](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-14/Documentation/K_Means_Results.png)

## Conclusion
The model does provides a decent grouping, thus there is a good relationship between readmitted, time_in_hospital and num_medications.

# Regression
## Input
[imports-85.csv Dataset](https://github.com/JAWolfe04/CS5590/blob/master/ICP-14/Input/imports-85.csv)  
This dataset consists of 26 features spanning 205 rows:
1. symboling:                -3, -2, -1, 0, 1, 2, 3.
2. normalized-losses:        continuous from 65 to 256.
3. make:                     alfa-romero, audi, bmw, chevrolet, dodge, honda,
                               isuzu, jaguar, mazda, mercedes-benz, mercury,
                               mitsubishi, nissan, peugot, plymouth, porsche,
                               renault, saab, subaru, toyota, volkswagen, volvo
4. fuel-type:                diesel, gas.
5. aspiration:               std, turbo.
6. num-of-doors:             four, two.
7. body-style:               hardtop, wagon, sedan, hatchback, convertible.
8. drive-wheels:             4wd, fwd, rwd.
9. engine-location:          front, rear.
10. wheel-base:               continuous from 86.6 120.9.
11. length:                   continuous from 141.1 to 208.1.
12. width:                    continuous from 60.3 to 72.3.
13. height:                   continuous from 47.8 to 59.8.
14. curb-weight:              continuous from 1488 to 4066.
15. engine-type:              dohc, dohcv, l, ohc, ohcf, ohcv, rotor.
16. num-of-cylinders:         eight, five, four, six, three, twelve, two.
17. engine-size:              continuous from 61 to 326.
18. fuel-system:              1bbl, 2bbl, 4bbl, idi, mfi, mpfi, spdi, spfi.
19. bore:                     continuous from 2.54 to 3.94.
20. stroke:                   continuous from 2.07 to 4.17.
21. compression-ratio:        continuous from 7 to 23.
22. horsepower:               continuous from 48 to 288.
23. peak-rpm:                 continuous from 4150 to 6600.
24. city-mpg:                 continuous from 13 to 49.
25. highway-mpg:              continuous from 16 to 54.
26. price:                    continuous from 5118 to 45400.  

The independent variables for linear regression were make, fuel_type, aspiration, num_of_doors, body_style, drive_wheels, engine_location, wheel_base, length, width, height, curb_weight, engine_type, num_of_cylinders, engine_size, fuel_system, bore, stroke, compression_ratio, horsepower, peak_rpm, city_mpg and highway_mpg with the dependent variable being price.  

The independent variables for logistic regression were make, fuel_type, aspiration, num_of_doors, body_style, drive_wheels, engine_location, wheel_base, length, width, height, curb_weight, engine_type, num_of_cylinders, engine_size, fuel_system, bore, stroke, compression_ratio, horsepower, peak_rpm, city_mpg, highway_mpg and price with the dependent variable being symboling.  

The dataset was cleaned by converting it to UTF-8 and the '?' entries were replaced with '' to represent null values correctly.  

## Linear Regression 
### Steps
[Source Code](https://github.com/JAWolfe04/CS5590/blob/master/ICP-14/Source%20Code/linearreg/src/main/java/icp14/linearreg/App.java)  
The first step was to create a Spark session:
```java
SparkSession spark = SparkSession.builder().appName("ml").master("local[*]").getOrCreate();
```
Then I created the schema and imported the csv data:  
```java
StructType dataSchema = new StructType(new StructField[] {
    new StructField("symboling", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("normalized_losses", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("make", DataTypes.StringType, true, Metadata.empty()),
    new StructField("fuel_type", DataTypes.StringType, true, Metadata.empty()),
    new StructField("aspiration", DataTypes.StringType, true, Metadata.empty()),
    new StructField("num_of_doors", DataTypes.StringType, true, Metadata.empty()),
    new StructField("body_style", DataTypes.StringType, true, Metadata.empty()),
    new StructField("drive_wheels", DataTypes.StringType, true, Metadata.empty()),
    new StructField("engine_location", DataTypes.StringType, true, Metadata.empty()),
    new StructField("wheel_base", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("length", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("width", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("height", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("curb_weight", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("engine_type", DataTypes.StringType, true, Metadata.empty()),
    new StructField("num_of_cylinders", DataTypes.StringType, true, Metadata.empty()),
    new StructField("engine_size", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("fuel_system", DataTypes.StringType, true, Metadata.empty()),
    new StructField("bore", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("stroke", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("compression_ratio", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("horsepower", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("peak_rpm", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("city_mpg", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("highway_mpg", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("price", DataTypes.IntegerType, true, Metadata.empty()),
});

Dataset<Row> data = spark.read().option("header", "false").schema(dataSchema)
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-14\\Input\\imports-85.csv");
```
Next the features were selected and aggregated into a features column:
```java
FeatureHasher hasher = new FeatureHasher()
    .setInputCols(new String[]{"make", "fuel_type", "aspiration", "num_of_doors", "body_style", 
        "drive_wheels", "engine_location", "wheel_base", "length", "width", "height", 
        "curb_weight", "engine_type", "num_of_cylinders", "engine_size", "fuel_system", 
    	"bore", "stroke", "compression_ratio", "horsepower", "peak_rpm", "city_mpg", 
    	"highway_mpg"})
    .setOutputCol("features");
    	
Dataset<Row> featurized = hasher.transform(data);
```
Then the label for the dependent variable was set:  
```java
StringIndexer labelIndexer = new StringIndexer().setInputCol("price").setOutputCol("label").setHandleInvalid("skip");
Dataset<Row> labeledData = labelIndexer.fit(featurized).transform(featurized);
```
At this point the modeling algorithm could use this data to produce a model:  
```java
LinearRegressionModel lrModel = new LinearRegression().fit(labeledData); 
```
Then model could then be evaluated:
```java
System.out.println("Coefficients: " + lrModel.coefficients() + " Intercept: " + lrModel.intercept());

// Summarize the model over the training set and print out some metrics.
LinearRegressionTrainingSummary trainingSummary = lrModel.summary();
System.out.println("numIterations: " + trainingSummary.totalIterations());
System.out.println("objectiveHistory: " + Vectors.dense(trainingSummary.objectiveHistory()));
trainingSummary.residuals().show();
System.out.println("RMSE: " + trainingSummary.rootMeanSquaredError());
System.out.println("r2: " + trainingSummary.r2());
```

### Limitations
* Not being able to visualize the data to easily to see trends
* Lack of knowledge of Spark's library to be able to extract more info about the data

### Output
The RSME and Adjusted R-squared show that this is not a good model for predicting price.  
```
RSME: 43.26
R2: 0.41
```
![Linear Regression Results](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-14/Documentation/Linear_Regression_Results.png)

### Conclusion
This model poorly explains the price of a car showing there is more to the price than these statistics alone.  

## Logistic Regression
### Steps
[Source Code](https://github.com/JAWolfe04/CS5590/blob/master/ICP-14/Source%20Code/logreg/src/main/java/icp14/logreg/App.java)  
The first step was to create a Spark session:
```java
SparkSession spark = SparkSession.builder().appName("ml").master("local[*]").getOrCreate();
```
Then I created the schema and imported the csv data:  
```java
StructType dataSchema = new StructType(new StructField[] {
    new StructField("symboling", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("normalized_losses", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("make", DataTypes.StringType, true, Metadata.empty()),
    new StructField("fuel_type", DataTypes.StringType, true, Metadata.empty()),
    new StructField("aspiration", DataTypes.StringType, true, Metadata.empty()),
    new StructField("num_of_doors", DataTypes.StringType, true, Metadata.empty()),
    new StructField("body_style", DataTypes.StringType, true, Metadata.empty()),
    new StructField("drive_wheels", DataTypes.StringType, true, Metadata.empty()),
    new StructField("engine_location", DataTypes.StringType, true, Metadata.empty()),
    new StructField("wheel_base", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("length", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("width", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("height", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("curb_weight", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("engine_type", DataTypes.StringType, true, Metadata.empty()),
    new StructField("num_of_cylinders", DataTypes.StringType, true, Metadata.empty()),
    new StructField("engine_size", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("fuel_system", DataTypes.StringType, true, Metadata.empty()),
    new StructField("bore", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("stroke", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("compression_ratio", DataTypes.DoubleType, true, Metadata.empty()),
    new StructField("horsepower", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("peak_rpm", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("city_mpg", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("highway_mpg", DataTypes.IntegerType, true, Metadata.empty()),
    new StructField("price", DataTypes.IntegerType, true, Metadata.empty()),
});
    	
// Load and parse data
Dataset<Row> data = spark.read().option("header", "false").schema(dataSchema)
    .csv("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590\\ICP\\CS5590-ICP-14\\Input\\imports-85.csv");
```
Next the features were selected and aggregated into a features column:  
```java
FeatureHasher hasher = new FeatureHasher()
    .setInputCols(new String[]{"make", "fuel_type", "aspiration", "num_of_doors", "body_style", 
    	"drive_wheels", "engine_location", "wheel_base", "length", "width", "height", 
    	"curb_weight", "engine_type", "num_of_cylinders", "engine_size", "fuel_system", 
    	"bore", "stroke", "compression_ratio", "horsepower", "peak_rpm", "city_mpg", 
    	"highway_mpg", "price"})
    .setOutputCol("features");
    	
Dataset<Row> featurized = hasher.transform(data);
```
Then the label for the dependent variable was set:  
```java
StringIndexer labelIndexer = new StringIndexer().setInputCol("symboling").setOutputCol("label");
Dataset<Row> labeledData = labelIndexer.fit(featurized).transform(featurized);
```
Then the data was split into training and testing sets:  
```java
Dataset<Row>[] splits = labeledData.randomSplit(new double[] {0.7, 0.3});
Dataset<Row> trainingData = splits[0];
Dataset<Row> testData = splits[1];
```
At this point the modeling algorithm could use this data to produce a model:  
```java
LogisticRegressionModel lrModel = new LogisticRegression().fit(trainingData); 
```
Then model could then be evaluated:
```java
Dataset<Row> predictions = lrModel.transform(testData);
      	
MulticlassClassificationEvaluator accEvaluator = new MulticlassClassificationEvaluator()
    .setLabelCol("label")
    .setPredictionCol("prediction")
    .setMetricName("accuracy");
      	
MulticlassClassificationEvaluator f1Evaluator = new MulticlassClassificationEvaluator()
    .setLabelCol("label")
    .setPredictionCol("prediction")
    .setMetricName("f1");
      	
MulticlassClassificationEvaluator precEvaluator = new MulticlassClassificationEvaluator()
    .setLabelCol("label")
    .setPredictionCol("prediction")
    .setMetricName("weightedPrecision");
      	
MulticlassClassificationEvaluator recallEvaluator = new MulticlassClassificationEvaluator()
    .setLabelCol("label")
    .setPredictionCol("prediction")
    .setMetricName("weightedRecall");
      	
System.out.println("Accuracy = " + accEvaluator.evaluate(predictions));
System.out.println("F1 = " + f1Evaluator.evaluate(predictions));
System.out.println("Precision = " + precEvaluator.evaluate(predictions));
System.out.println("Recall = " + recallEvaluator.evaluate(predictions));
```

### Limitations
* Not being able to visualize the data to easily to see trends
* Lack of knowledge of Spark's library to be able to extract more info about the data

### Output
This shows that the model is a little better than random chance at correctly identifying the symboling:  
```
Accuracy: 0.53
F1: 0.54
Precision: 0.61
Recall: 0.53
```
![Logistic Regression Results](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-14/Documentation/Log_Regression_Results.png)

### Conclusion
This is not a good model for predicting symboling.

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/up8DQuZbInA/0.jpg)](https://www.youtube.com/watch?v=up8DQuZbInA)

# References
1. [MLlib: RDD-based API](https://spark.apache.org/docs/latest/mllib-guide.html)