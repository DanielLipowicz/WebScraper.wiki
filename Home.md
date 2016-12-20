# Welcome to the WebScraper wiki!


## How to configure:

### To configure this project you need to have:

* Python 3.5

* imported all used in project external packages as pymongo, Selenium, sklearn.

* configured mongodb on local machine or remote
https://docs.mongodb.com/manual/installation/#tutorials

### After that you need to configure:

* src/databases/mogodbConfig.py

mongodb configuration (set MongoClient ip and port number in 4 line)
In line 8 set database and collection name. This names would be use to writing all scraped data into database.

* src/databases/mongo_operations.py

In line 6 (database constructor) you are able to change default configuration and point on different database connection. This class are use to reading operation.  
To start web scraping from configured page start main.py script.

### Database

To execute script on already downloaded database you need to import data from .bson file.
https://docs.mongodb.com/manual/reference/program/mongoimport/

## How to use

### Web scraper configuration
In file main.py you could define `keywords` which will be use for Web Scraping.
Then execute `scraping_data_operations.scrap_data(keywords)`for download all keywords data. 
Also when you would like to change searching criteria you need to modify `scrap_page` method in line `page.search_by_keyword(keyword)`. Change method for different from `MainSearchPage` object.

### Computing scripts (tmp folder)

Computing scripts are use for ad hoc implementation data mining algorithm. This part of code really need some refactor. First script compute Naive bayesian classifier for predefined data. 
Second one implement k-means graph.   

## Enjoy!

###Project side https://github.com/DanielLipowicz/WebScraper


Feel free to ask me about project :+1: 