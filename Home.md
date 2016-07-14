# Welcome to the OSIRIS wiki!

This repository contains the code related to project OSIRIS. The repository is divided in the following folders:

* **cleaners**: it contains scripts used to clean the database
* **crawlers**: it contains scripts used to crawl information from the Web (e.g. Vessel Finder)
* **api**: it contains the API to access the database

Note: the database is not included in the repository.

## API
APIs must be invoked with the following mandatory parameters:
* `type`: specify which information must be retrieved. It can be one of the following: `speed`, `course`, `flag`, `type`
* `locality`: specify the area which extract information from. It can be one of the following: `bosforo`, `malta`.

The APIs return a `JSON` which contains for each type the total number of records, divided by category. For example, for the type `speed`, APIs return the following `JSON`:

`[
  {
     "Speed": "Exception",
     "Total": 25812
  },
  {
     "Speed": "High",
     "Total": 2539
  },
  {
     "Speed": "Medium",
     "Total": 13751
  },
  {
     "Speed": "Slow",
     "Total": 90475
  },
  {
     "Speed": "Very High",
     "Total": 56609
  }
]` 