* [Introduction](#Introduction)
* [Features](#Features)
* [Input](#Input)
* [Output](#Output)
* [References](#References)

# Introduction
Cassandra is an open source database management system distributed over servers with replication to provide a service with no failure points. The purpose of this ICP is learn about Cassandra by importing a dataset and performing queries on the dataset with Cassandra. The logs for this ICP are: [Cassandra Log](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Sources/Cassandra%20Log.txt) and [Shell Log](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Sources/Shell%20Log.txt). 

# Features
* List the employee ID, last name, job title and hire date of employees.
* List the last name and salary of the employees who are clerks.
* List the last name, job title and salary of every employee joined on February 18, 2000.
* List name and salary of all the employees.
* Display last name, salary and manager ID of those employees whose salary is 45000.

Bonus:
* Write a query that displays last names with first letter capitalized whose lastnames start with G.

# Input
The dataset that will be used is [Employees dataset](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Sources/employee/employee_entries.csv) that consists of 8 rows of data and a header with 8 columns: employee ID, department name, employee last name, years with the company in years, hire date, job title, employee salary and manager ID.

# Output
The first step is to start Cassandra and leave it running to be utilized from the shell with the following command:
```
cd C:\Users\Jonathan\Desktop\UMKC\CS 5590\apache-cassandra-3.11.6\bin
cassandra.bat -f
```
![Start Cassandra](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Documentation/Start%20Cassandra.png)

Start the Cassandra shell with the following command:
```
cd C:\Users\Jonathan\Desktop\UMKC\CS 5590\apache-cassandra-3.11.6\bin
C:\Python27\python cqlsh.py
```
![Start Cassandra Shell](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Documentation/Start%20Shell.png)

Create the test keyspace and use this created keyspace with the following commands:
```
create keyspace test with replication={'class':'SimpleStrategy', 'replication_factor':1};
```
![Create Keyspace](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Documentation/Create%20Keyspace.png)

Next, create the employee table and copy the data into it with the following commands:
```
CREATE TABLE employee(employee_id  int PRIMARY KEY, department text, lastname text, years_with_company int, hiredate date, jobtitle text, salary varint, managerid int);
```
![Employee table creation](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Documentation/Create%20Employee%20Table.png)

Import the employee data into the employee table:
```
copy employee(employee_id, department, lastname, years_with_company, hiredate, jobtitle, salary, managerid) from 'C:\Users\Jonathan\Desktop\UMKC\CS 5590\ICP\CS5590-ICP-7\Sources\employee\employee_entries.csv' WITH DELIMITER='|' AND Header=TRUE;
```
![Import employee data](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Documentation/Import%20Employee%20Table.png)

For the first query we are to list the employee ID, employee last name, job title and hire date of employees which is implemented using the following command:
```
Select employee_id, lastname, jobtitle, hiredate from employee;
```
![1st Query](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Documentation/Query%201.png)

The next query requires listing the last name and salary of the employees who are clerks with the following command:
```
Select lastname, salary from employee where jobtitle='clerk' ALLOW FILTERING;
```
![2nd Query](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Documentation/Query%202.png)

This query asks to list the last name, job title and salary of every employee who joined on February 18, 2000:
```
Select lastname, jobtitle, salary from employee where hiredate='2000-02-18' ALLOW FILTERING;
```
![3rd Query](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Documentation/Query%203.png)

This query requests a list of the last name and salary of all the employees:
```
Select lastname, salary from employee;
```
![4th Query](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Documentation/Query%204.png)

The last query wants a list of the last name, salary and manager ID of those employees whose salary is 45000:
```
Select lastname, salary, managerid from employee where salary=45000 ALLOW FILTERING;
```
![5th Query](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Documentation/Query%205.png)

For the bonus query, display the last names with the first letter capitalized whose last names start with G. This query requires an operation similar to the LIKE operator from SQL; however, CQL does not possess such an operator. The functionality can be replicated with a custom index using the org.apache.cassandra.index.sasi.SASIIndex:
```
CREATE CUSTOM INDEX  fn_prefix ON employee (lastname) USING 'org.apache.cassandra.index.sasi.SASIIndex';
SELECT lastname FROM employee WHERE lastname LIKE 'G%';
```
![Bonus Query](https://github.com/JAWolfe04/CS5590/blob/master/ICP-7/Documentation/Bonus.png)

# References
1. [Simple Way to Install Cassandra In Windows 10](https://medium.com/@sushantgautam_930/simple-way-to-install-cassandra-in-windows-10-6497e93989e6)
2. [Is there any query for Cassandra as same as SQL:LIKE Condition?](https://stackoverflow.com/questions/9905795/is-there-any-query-for-cassandra-as-same-as-sqllike-condition)