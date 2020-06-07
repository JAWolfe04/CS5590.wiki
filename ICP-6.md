* [Introduction](#Introduction)
* [Part 1: Film Dataset](#Part-1:-Film-Dataset)
* [Part 2: Books Dataset](#Part-2:-Books-Dataset)
* [References](#References)

# Introduction
Solris highly reliable, scalable and fault tolerant, providing distributed indexing, replication and load-balanced querying, automated failover and recovery, centralized configuration and more. Solr powers the search and navigation features of many of the world's largest internet sites.

* Execute any 5 queries on the film dataset
* Execute any 5 queries on the books dataset

# Part 1: Film Dataset
This part uses the [Films Dataset](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/films.csv.txt)
In this part, we will generate a film collection, edit the schema to reflect the dataset that we will import, create the collection, import the dataset into the collection and perform 5 queries on the collection.

#### Part 1 - Features
* Query the film dataset for all films with the initial release date of 2005
* Query the film dataset for all films with the initial release date of 2005 and the name containing a '2'
* Query the film dataset for all films with the name containing the words 'the' and 'of' within 20 words of each other
* Query the film dataset for all films with the initial release date containing 75% of the numbers 2005
* Query the film dataset for all films with the name containing a '2' and the initial release date containing 75% of the numbers 2005 with films having an initial release date of 2005 being the top results

#### Part 1 - Input
The first step is to open the terminal and generate the instance and edit the schema with the following commands:
```
solrctl instancedir --generate /tmp/films
gedit /tmp/films/conf/schema.xml
```
![Create Films Collection](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Create%20Flims%20Collection.png)

The schema.xml already contains many schema definitions, we only need to add the ones we are missing:
```
<field name="genre" type="text_general" indexed="true" stored="true" />
<field name="directed_by" type="text_general" indexed="true" stored="true" />
<field name="type" type="text_general" indexed="true" stored="true" />
<field name="initial_release_date" type="text_general" indexed="true" stored="true" />
```
![Edited schema](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Films%20schema.png)

Once the schema has been updated, the collection can be created from the instance with the following commands:
```
solrctl instancedir --create films /tmp/films
solrctl collection --create films
```

Now in the solr browser, find the films collection from the dropdown, select the Documents tab from the left panel, change the Document Type to 'CSV', paste the copied films dataset text into the Document text field and press Submit Document to import the dataset.
![Import Films Dataset](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Films%20Import.png)

To find all films with the initial release date of 2005, we select the Query Tab from the left panel; set wt to 'json'; start, rows to 0 and 20 respectively; and change q to the following:
```
initial_release_date:2005
```
![Films Single Query](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Films%20single%20search.png)

To find all films with the initial release date of 2005 and the name containing a '2', change q to the following:
```
name:2 AND initial_release_date:2005
```
![Films Multiple Query](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Films%20multiple%20search.png)
To find all films with the name containing the words 'the' and 'of' within 20 words of each other, change q to the following:
```
name:"the of"~20
``` 
![Films Proximity Query](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Films%20proximity%20search.png)
To find all films with the initial release date containing 75% of the numbers 2005, change q to the following:
```
initial_release_date:2005~0.75
``` 
![Films Fuzzy Query](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Films%20fuzzy%20search.png)
To find all films with the name containing a '2' and the initial release date containing 75% of the numbers 2005 with films having an initial release date of 2005 being the top results, change q to the following:
```
name:2 AND (initial_release_date:2005~0.75 OR initial_release_date:2005^1.5)
``` 
![Films Boost Query](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Films%20boost%20search.png)

#### Part 1 - Output
The following are the log for the creation of the collection and schema for the film collection:
* [Films Log](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Films%20Log.txt)
* [Films schema.xml](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Filmsschema.xml)

The following are the results of the queries for the films collection:
* [Query 1 Result](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Films%20Single%20Result.json)
* [Query 2 Result](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Films%20Multiple%20Result.json)
* [Query 3 Result](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Films%20Proximity%20Result.json)
* [Query 4 Result](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Films%20Fuzzy%20Result.json)
* [Query 5 Result](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Films%20Boost%20Result.json)

# Part 2: Books Dataset
This part uses the [Books Dataset](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/books.csv.txt)
In this part, we will generate a books collection, edit the schema to reflect the dataset that we will import, create the collection, import the dataset into the collection and perform 5 queries on the collection.

#### Part 2 - Features
* Query the books dataset for all books with the author name Lloyd Alexander
* Query the books dataset for all books with the price being between 5 and 7 dollars
* Query the books dataset for all books with the price less than 7 dollars and in-stock
* Query the books dataset for all books with the book series having the word 'of' and 'the' within 2 words of each other
* Query the books dataset for all books being inStock listed first

#### Part 2 - Input
The first step is to open the terminal and generate the instance and edit the schema with the following commands:
```
solrctl instancedir --generate /tmp/books
gedit /tmp/books/conf/schema.xml
```
![Create Books Collection](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Create%20Books%20Collection.png)

The schema.xml already contains many schema definitions, we only need to add the ones we are missing:
```
<field name="series_t" type="text_general" indexed="true" stored="true" />
<field name="int" type="text_general" indexed="true" stored="true" />
<field name="genre_s" type="text_general" indexed="true" stored="true" />
```
![Edited Books schema](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Books%20schema.png)

Once the schema has been updated, the collection can be created from the instance with the following commands:
```
solrctl instancedir --create books /tmp/books
solrctl collection --create books
```

Now in the solr browser, find the books collection from the dropdown, select the Documents tab from the left panel, change the Document Type to 'CSV', paste the copied books dataset text into the Document text field and press Submit Document to import the dataset.
![Import Books Dataset](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Books%20Import.png)

To find all books with the author name Lloyd Alexander, change q to the following:
```
author:"Lloyd Alexander"
```
![Books Single Query](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Books%20single%20search.png)
To find all books with the price being between 5 and 7 dollars, change q to the following:
```
price:[5 TO 7]
```
![Books Range Query](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Books%20Range%20search.png)
To find all books with the price less than 7 dollars and in-stock, change q to the following:
```
inStock:true AND price:[* TO 7]
```
![Books Multiple Query](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Books%20multiple%20search.png)
To find all books with the book series having the word 'of' and 'the' within 2 words of each other, change q to the following:
```
series_t:"the of"~2
```
![Books Proximity Query](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Books%20proximity%20search.png)
To find all books being inStock listed first, change q to the following:
```
inStock:true^5 OR inStock:false^1
```
![Books Boost Query](https://raw.githubusercontent.com/JAWolfe04/CS5590/master/ICP-6/Documentation/Books%20Boost%20search.png)
#### Part 2 - Output
The following are the log for the creation of the collection and schema for the books collection:
* [Books Log](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Books%20Log.txt)
* [Books schema.xml](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Booksschema.xml)

The following are the results of the queries for the books collection:
* [Query 1 Result](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Books%20Single%20Result.json)
* [Query 2 Result](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Books%20Range%20Result.json)
* [Query 3 Result](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Books%20Multiple%20Result.json)
* [Query 4 Result](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Books%20Proximity%20Result.json)
* [Query 5 Result](https://github.com/JAWolfe04/CS5590/tree/master/ICP-6/Source/Books%20Boost%20Result.json)

# References
The only references used in this ICP is the [lecture presentation](https://umkc.app.box.com/s/1jti66iilgt1xoawp4jzjvb4ks0k2p91).