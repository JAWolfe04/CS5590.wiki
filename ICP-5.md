# Intro
Sqoop is a transfer tool between Hadoop and SQL or Relational Databases. 

1. Use Sqoop to import and export mySQL Tables to HDFS.
2. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases
3. Perform three queries from databases

# Part 1
#### Part 1 - Features
1. Create table in MySQL and Import into HDFS through Sqoop
2. Export table from HDFS to MySQL

#### Part 1 - Input

First MySql is opened from the terminal:
```
sudo service mysqld start
mysql -uroot -pcloudera
```
![Open MySQL](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Open%20mysql.png)

Then db1 is created and switch to it with:
```
Create database db1;
Use db1;
```
![Switch to db1](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Switch%20to%20db1.png)

The acad table is created, populated and shown with:
```
Create table acad(emp_id INT NOT NULL AUTO_INCREMENT, emp_name VARCHAR(100), emp_sal INT, PRIMARY KEY(emp_id));
Insert into acad values(5, "sam", 50000), (6, "bill", 60000), (7, "sara", 70000);
Select * from acad;
```
![Create acad on MySQL](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Create%20acad%20on%20mysql.png)

Next the acad table is imported into hadoop:
```
sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table acad --m 1
```
![Import acad into hadoop](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Move%20acad%20to%20hadoop.png)

![Show acad in hadoop](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Show%20acad%20in%20hadoop.png)

To import acad from hadoop into MySQL, a new table called newacad is created in the same manner:
```
Create table acad(emp_id INT NOT NULL AUTO_INCREMENT, emp_name VARCHAR(100), emp_sal INT, PRIMARY KEY(emp_id));
```
![Create newacad in MySQL](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Create%20new%20table%20in%20mysql.png)

acad is then exported from hadoop into newacad in MySQL:
```
sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table newacad --export-dir acad/par-m-00000
```
![Export from hadoop to MySQL](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Export%20from%20hadoop%20to%20mysql.png)

newacad data has now been imported from hadoop
![Export into newacad in MySQL](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Show%20exported%20table.png)

#### Part 1 - Output
* [Import into Hadoop from MySQL Log](https://github.com/JAWolfe04/CS5590/blob/master/ICP-5/Sources/ImportIntoHadoop)
* [Export from Hadoop into MySQL Log](https://github.com/JAWolfe04/CS5590/blob/master/ICP-5/Sources/Exportintomysql)
* [MySQL Log](https://github.com/JAWolfe04/CS5590/blob/master/ICP-5/Sources/MysqlSqoop)

# Part 2
#### Part 2 - Features
1. Create Hive Tables Using HQL
2. Exporting Table to MySQL through sqoop

#### Part 2 - Input

First a table was created in Hive:

```
Create table emp(empid INT, emp_name STRING) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' LINES TERMINATED BY '/n' STORED AS TEXTFILE;
```
![Create Hive table](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Create%20HIVE%20table.png)

Then the created table is populated using data in the hadoop system:

```
LOAD DATA INPATH 'acad/' INTO TABLE emp;
```
![Load into Hive table](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Import%20into%20HIVE%20table.png)

After the empnew MySQL table is created the following export command moved data from Hive to MySQL.

```
sqoop export --connect jdbc:mysql://localhost/db1 --username root -password cloudera --table empnew --export-dir /user/hive/warehouse/emp -m 1
```
![Export from hive to sql](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Export%20from%20Hive%20to%20SQL.png)

The following MySQL table was created before the Hive table was extracted into it. After the export, it can been seen that the table is now populated.
```
Create table empnew(empid INT, empname VARCHAR(100));
```
![Create SQL table from Hive](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Create%20SQL%20table%20and%20import%20from%20Hive.png)

#### Part 2 - Output
* [Create Hive Tables](https://github.com/JAWolfe04/CS5590/blob/master/ICP-5/Sources/Hivetables)
* [Export Hive to MySQL](https://github.com/JAWolfe04/CS5590/blob/master/ICP-5/Sources/ExportHiveToSQL)
* [MySQL Import from Hive](https://github.com/JAWolfe04/CS5590/blob/master/ICP-5/Sources/ImportSQLFromHive)

# Part 3
#### Part 3 - Features
1. Choose one of the datasets: Dividends, Employees, Shakespeare, Stocks or Twitter
2. Either create Hive Table and export to MySQL or create SQL Table and import as Hive
3. Form 3 intuitive questions from your data. Convert these questions to queries.
   - Statistics
   - WordCount
   - Identifying pattern

#### Part 3 - Input
Create shakespeare table with each line as a row then import all-shakespeare.txt into shakespeare table with:
```
Create table shakespeare(line VARCHAR(150));
LOAD DATA LOCAL INFILE 'all-shakespeare.txt' INTO TABLE shakespeare LINES TERMINATED BY '\n';
```
![Create and populate Shakespeare table](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/MySQLShakespeare.png)

The data from the MySQL shakespeare table was then imported into Hive with:
```
sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --columns line --table shakespeare --target-dir /user/hive/warehouse/shakespeare --hive-import --create-hive-table --hive-table shakespeare -m 1
```
![Shakespeare into Hive](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/ImportShakespeareIntoHive.png)

The shakespeare table was then analyzed for basic attributes like rows 175,376 and size 733,191.
```
Analyze table shakespeare compute statistics;
```
![Run Statistics on Shakespeare](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Shakespeare%20stats.png)

Then a word count was produced by splitting the lines by spaces, grouping the words and providing a count of them with them ordered by the resulting count in a descending order for only the top 100 words.

```
SELECT w.word, count(1) AS count FROM (SELECT explode(split(line,'\\s')) AS word FROM shakespeare) w GROUP BY w.word ORDER BY count DESC LIMIT 100;
```
![Run word count on Shakespeare](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Shakespeare%20wordCount.png)

The pattern matching used was to determine the amount of lines where the words 'he' and 'she' are both used. This only occurred in 12 lines.

```
Select Count(line) from shakespeare where line like '% she %' and line like '% he %';
```
![Shakespeare Pattern](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-5/Documentation/Shakespeare%20Pattern.png)

#### Part 3 - Output
* [MySQL Shakespeare](https://github.com/JAWolfe04/CS5590/blob/master/ICP-5/Sources/MySQLShakespeare)
* [Hive Import Shakespeare Log](https://github.com/JAWolfe04/CS5590/blob/master/ICP-5/Sources/ShakespeareIntoHive)
* [Hive Shakespeare Analyze](https://github.com/JAWolfe04/CS5590/blob/master/ICP-5/Sources/ShakespeareAnalyze)
* [Hive Shakespeare Word Count](https://github.com/JAWolfe04/CS5590/blob/master/ICP-5/Sources/ShakespeareWordCount)
* [Hive Shakespeare Patterns](https://github.com/JAWolfe04/CS5590/blob/master/ICP-5/Sources/ShakespearePattern)

# References
1. [Sqoop: Import Data From MySQL to Hive](https://dzone.com/articles/sqoop-import-data-from-mysql-to-hive)
2. [Hive ANALYZE TABLE Command – Table Statistics](https://dwgeek.com/hive-analyze-table-command-table-statistics.html/)
3. [Hive wordcount](https://community.cloudera.com/t5/Support-Questions/Hive-wordcount/td-p/160776)