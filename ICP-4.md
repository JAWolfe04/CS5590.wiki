# Intro
In this ICP, we used Hive, a warehousing system to store data on the hadoop file system, to perform queries on various structured datasets. The datasets are Petrol, Olympics and Movies each with its own part. The log from the terminal can be found [here](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/Log.txt).

# Part 1 - Petrol
### Part 1 - Features
In this part, we use the Petrol dataset to answer the following questions:
1. In real life what is the total amount  of petrol in volume  sold by every distributor?
2. Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?
3. Find real life 10 distributor name who sold petrol in the least amount.
4. List all distributors who have volumeIN - volumeOUT > 400, along with the year and the difference which they have in that year.

### Part 1 - Input
The Petrol dataset is a text file with values separated by commas and beginning with a header. It consists of 400 rows and 7 columns: District ID as a string, Distributer name as a string, Buy rate in millions as a string, Sell rate in millions as a string, volumeIN in millioncubic litter as an integer, volume OUT in millioncubic litter as an integer and Year as an integer. Dataset: [Petrol.txt](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/petrol.txt)

I used the following queries for each respective question previously mentioned:

Create the petrol table:
```SQL
CREATE TABLE petrol (distributer_id STRING, distributer_name STRING, amt_IN STRING, amy_OUT STRING, vol_IN INT, vol_OUT INT, year INT)  ROW  FORMAT DELIMITED FIELDS TERMINATED BY ',' STORED AS textfile;
ALTER TABLE petrol SET TBLPROPERTIES ("skip.header.line.count"="1");
LOAD DATA LOCAL INPATH './petrol.txt' INTO TABLE petrol;
```
![Create Petrol Table Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/Create%20Petrol%20Table.png)

Question 1:
```SQL
SELECT distributer_name, SUM(vol_OUT) FROM petrol GROUP BY distributer_name;
```
![Petrol Question 1 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/PetrolQ1.png)

Question 2:
```SQL
SELECT distributer_id, vol_OUT FROM petrol ORDER BY vol_OUT DESC LIMIT 10;
```
![Petrol Question 2 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/PetrolQ2.png)

Question 3:
```SQL
SELECT distributer_id, vol_OUT FROM petrol ORDER BY vol_OUT LIMIT 10;
```
![Petrol Question 3 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/PetrolQ3.png)

Question 4:
```SQL
SELECT distributer_name, year, (vol_IN - vol_OUT) FROM petrol WHERE (vol_IN - vol_OUT) > 400;
```
![Petrol Question 4 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/PetrolQ4.png)

### Part 1 - Limitations
* No relevant limitations known 

### Part 1 - Output
[Question 1 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/PetrolQ1.txt)

[Question 2 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/PetrolQ2.txt)

[Question 3 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/PetrolQ3.txt)

[Question 4 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/PetrolQ4.txt)

# Part 2 - Olympics
### Part 2 - Features
In this part, we use the Olympic dataset to answer the following questions:
1. List the total number of medals won by each country in swimming.
2. Display the number of medals India won for each year.
3. Find the total number of medals each country won and display the name along with total medals.
4. Find the number of gold medals won by each country.
5. Which country got medals for Shooting, year wise classification?

### Part 2 - Input
The Olympic dataset is a csv file with no header. It consists of 8618 rows and 10 columns: athlete in first name and last name as a string, age of athlete as an integer, country of origin as a string, year won as a string, closing date as a string, sport in medal won as a string, gold medal count as an integer, silver medal count as an integer, bronze medal count as an integer and total medal count as an integer. Dataset: [olympic_data.csv](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/olympic_data.csv)

I used the following queries for each respective question previously mentioned:

Create the Olympics table:
```SQL
CREATE TABLE olympic(athelete STRING, age INT, country STRING, year STRING, closing STRING, sport STRING, gold INT, silver INT, bronze INT, total INT) ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t' STORED AS textfile;
LOAD DATA LOCAL INPATH './olympic_data.csv' INTO TABLE olympic;
```
![Create Olympics Table Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/Create%20Olympic%20Table.png)

Question 1:
```SQL
SELECT country, SUM(total) FROM olympic WHERE sport = 'Swimming' GROUP BY country;
```
![Olympics Question 1 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/OlympicQ1.png)

Question 2:
```SQL
SELECT year, SUM(total) FROM olympic WHERE country='India' GROUP BY year;
```
![Olympics Question 2 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/OlympicQ2.png)

Question 3:
```SQL
SELECT country, SUM(total) FROM olympic GROUP BY country;
```
![Olympics Question 3 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/OlympicQ3.png)

Question 4:
```SQL
SELECT country, SUM(gold) FROM olympic GROUP BY country;
```
![Olympics Question 4 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/OlympicQ4.png)

Question 5:
```SQL
SELECT country, year, total FROM olympic WHERE sport='Shooting' GROUP BY year, country, total;
```
![Olympics Question 5 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/OlympicQ5.png)

### Part 2 - Limitations
* No relevant limitations known

### Part 2 - Output
[Question 1 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/OlympicQ1.txt)

[Question 2 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/OlympicQ2.txt)

[Question 3 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/OlympicQ3.txt)

[Question 4 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/OlympicQ4.txt)

[Question 5 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/OlympicQ5.txt)

# Part 3 - Movies
### Part 3 - Features
In this part, we use the Movies dataset to answer the following questions:
1. Create 3 tables called movies, ratings and users. Load the data into tables.
2. List all movies with genre of movie is “Action” and “Drama”.
3. List movie ids of all movies with rating equal to 5.
4. Find top 11 average rated "Action" movies with descending order of rating.

### Part 3 - Input
The Movies datasets consists of 3 files: movies.csv, ratings.csv and users.txt. The movies.csv has a header and contains 9742 rows with 3 columns: movieId as an integer, title as a string and genres as a list of strings separated by '|'. The ratings.csv has a header and contains 100836 rows with 4 columns: userId as an integer, movieId as an integer, rating as a decimal of 2 digits and a precision of 1 and timestamp as a string. The users.txt has a header and contains 6040 rows and 5 columns: user_id as an integer, gender as a string, occupation1 as an integer, occupation2 as an integer and zip_code as a string.

Datasets: [movies.csv](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/MovieLens/movies.csv), [ratings.csv](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/MovieLens/ratings.csv) and [users.txt](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/MovieLens/users.txt)

I used the following queries for each respective question previously mentioned:

Question 1:
```SQL
CREATE TABLE movies(movieId INT, title STRING, genres ARRAY<STRING>) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' COLLECTION ITEMS TERMINATED BY '|' STORED AS textfile;
ALTER TABLE movies SET TBLPROPERTIES ("skip.header.line.count"="1");
LOAD DATA LOCAL INPATH './MovieLens/movies.csv' INTO TABLE movies;

DROP TABLE IF EXISTS ratings;
CREATE TABLE ratings(userId INT, movieId INT, rating DECIMAL(2,1), timestamp STRING) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' STORED AS textfile;
ALTER TABLE ratings SET TBLPROPERTIES ("skip.header.line.count"="1");
LOAD DATA LOCAL INPATH './MovieLens/ratings.csv' INTO TABLE ratings;

DROP TABLE IF EXISTS users;
CREATE TABLE users(user_id INT, gender STRING, occupation1 INT, occupation2 INT, zip_code STRING) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' STORED AS textfile;
ALTER TABLE users SET TBLPROPERTIES ("skip.header.line.count"="1");
LOAD DATA LOCAL INPATH './MovieLens/users.txt' INTO TABLE users;
```
![Create Movies Table Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/Create%20Movies%20Table.png)
![Create Ratings Table Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/Create%20Ratings%20Table.png)
![Create Users Table Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/Create%20Users%20Table.png)

Question 2:
```SQL
SELECT title, genres FROM movies WHERE array_contains(genres, 'Action') AND array_contains(genres, 'Drama');
```
![Movies Question 2 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/MoviesQ1.png)

Question 3:
```SQL
SELECT movieId, rating FROM ratings WHERE rating = 5.0;
```
![Movies Question 3 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/MoviesQ2.png)

Question 4:
```SQL
SELECT title, rating, genres FROM movies JOIN ratings ON movies.movieId = ratings.movieId WHERE array_contains(genres, 'Action') ORDER BY rating DESC LIMIT 11;
```
![Movies Question 4 Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/MoviesQ3.png)

### Part 3 - Limitations
* No relevant limitations known

### Part 3 - Output
[Question 2 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/MoviesQ1.txt)

[Question 3 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/MoviesQ2.txt)

[Question 4 Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/MoviesQ3.txt)

# Bonus
### Bonus - Features
In this part, we use the Movies dataset, used in the last part, to answer the question:
* List all the movies with its genre where the movie genre is Action or Drama and the average movie rating is in between 4.4 -4.9 and only the male users rate the movie.

### Bonus - Input
The dataset is the Movies dataset used in Part 3. 

I used the following query to answer the bonus question:
```SQL
SELECT title, rating, gender, genres FROM movies JOIN ratings ON movies.movieId = ratings.movieId JOIN users ON ratings.userId = users.user_id WHERE (array_contains(genres, 'Action') OR array_contains(genres, 'Drama')) AND rating >= 4.4 AND rating <= 4.9 AND gender = 'M';
```
![Bonus Question Screenshot](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Documentation/Bonus.png)

### Bonus - Limitations
* No relevant limitations known

### Bonus - Output
[Bonus Question Output](https://github.com/JAWolfe04/CS5590/blob/master/ICP-4/Sources/BonusQ1.txt)

# References
1. [Hadoop Shell Commands](https://hadoop.apache.org/docs/r2.4.1/hadoop-project-dist/hadoop-common/FileSystemShell.html)
2. [Think Big Academy Hive Tutorial]()
3. [Hive Collection Functions](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+UDF#LanguageManualUDF-CollectionFunctions)
4. [Best ways to export hive table to csv file](https://medium.com/analytics-vidhya/best-way-to-export-hive-table-to-csv-file-326063f0f229)