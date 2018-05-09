# USDA
The [United States Department of Agriculture (USDA)](https://en.wikipedia.org/wiki/United_States_Department_of_Agriculture) offers a database of nutritional information for raw ingredients and products. Searches over existing items can be performed on its [website](https://ndb.nal.usda.gov/ndb/search/list), but there is no programmatic way to access this information. 

### Data availability
USDA data can be downloaded [here](https://www.ars.usda.gov/ARSUserFiles/80400525/Data/SR/SR28/dnload/sr28asc.zip) in CSV format. It is possible to use [usda-sqlite](https://github.com/alyssaq/usda-sqlite) to import raw CSV files into SQLite. 

### USDA Search components
This poject includes:
- A way to import raw USDA data
- Tasks for indexing USDA data
- A GraphQL interface to access such indexed data 

![USDA Search components](https://github.com/ricardocorral/usdasearch/blob/wiki/wiki/usdasearchoverall.png)

### GraphQL queries
The most important searching endpoint is for looking a USDA item by name. Corresponding USDA entry and required nutritional info should be returned. 
