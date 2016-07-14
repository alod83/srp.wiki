# API

APIs allow a user to extract statistical information about data contained in the OSIRIS database.
APIs must be invoked in the following way:
`http://<myserver>/api/getStatistics.php?<parameters>`

Parameters are:
* `type` (mandatory): specify which information must be retrieved. It can be one of the following: `speed`, `course`, `flag`, `type`
* `locality`(mandatory): specify the area which extract information from. It can be one of the following: `bosforo`, `malta`.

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