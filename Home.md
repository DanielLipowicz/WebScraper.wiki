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
Then execute `scraping_data_operations.scrap_data(keywords)`

## Enjoy!

Feel free to ask me about project :+1: 