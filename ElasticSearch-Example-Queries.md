Query that searches by place name (double boost), title and description, sorting by number of gazetteers that hold the place. (Our future standard search query?)

```json
{
    "size" : 5,
    "query" : {
        "nested" : {
            "path" : "is_conflation_of",
            "query" : {
              "bool": {
                "should": [
                  { "match" : { "is_conflation_of.title": "athenae" } },
                  {
                    "nested" : {
                      "path": "is_conflation_of.names",
                      "query": {
                        "match" : { "is_conflation_of.names.name": { "boost": 2, "query": "athenae" } }
                      }
                    }
                  },
                  {
                    "nested" : {
                      "path": "is_conflation_of.descriptions",
                      "query":  {
                        "match" : { "is_conflation_of.descriptions.description": "athenae" }
                      }
                    }
                  }
                ]
              }
            }
        }
    },
    "sort": {
      "_script": {
        "script": "_source.is_conflation_of.size()",
        "order": "desc",
        "type": "number"
      }
    }
}
