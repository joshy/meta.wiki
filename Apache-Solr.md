##Setup & Installation

## Creating a core
```
solr create_core -c <core name>
```

## Changing a field type
```
curl -X POST -H 'Content-type:application/json' --data-binary '{
  "replace-field":{
     "name":"AccessionNumber",
     "type":"strings",
     "stored":true }
}' http://localhost:8983/solr/pacs/schema
```

##FAQ  

Q: After update the document is not found  
A: If updating use commitWithin=1000 to ensure that the document is then indexed