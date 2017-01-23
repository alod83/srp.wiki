# Welcome to the OSIRIS wiki!

This repository contains the code related to project OSIRIS. The repository is divided in the following folders:

* **cleaners**: it contains scripts used to clean the database
* **crawlers**: it contains scripts used to crawl information from the Web (e.g. Vessel Finder)
* **api**: it contains the API to access the database
* **knn**: it implements a Ship Route Prediction algorithm based on K-Nearest Neighbor
* **dump**: it contains the structure of employed SQL tables

Note: the database is not included in the repository.

## Prerequisites
* PHP >= 5.5
* Python 2.7
* [Python FP-Growth](https://github.com/enaeseth/python-fp-growth)
* [Python MySQL connector](https://dev.mysql.com/downloads/connector/python/)
* [scikit-learn](http://scikit-learn.org/stable/)
* [Python GeoJson](https://pypi.python.org/pypi/geojson)
* Postgres with Postgis
* Current version of the OSIRIS database

## License
[Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.html)

## Getting the source
Get the code by forking the GitHub repository and cloning your fork, or directly clone the main repository:

`git clone git@github.com:alod83/osiris.git`