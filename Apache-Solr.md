#Setup & Installation

Follow instructions on https://cwiki.apache.org/confluence/display/solr/Installing+Solr

## Creating a core
Run this on the computer where Solr is installed
```
solr create_core -c <core name>
```

# Schema
## Get field information
```
http://localhost:8983/solr/pacs/schema/fields/StudyDate
```

## Changing field types
### Change AcccessionNumber
```
curl -X POST -H 'Content-type:application/json' --data-binary '{
  "replace-field":{
     "name":"AccessionNumber",
     "type":"strings",
     "stored":true }
}' http://localhost:8983/solr/pacs/schema
```
### Change StudyID
```
curl -X POST -H 'Content-type:application/json' --data-binary '{
  "replace-field":{
     "name":"StudyID",
     "type":"strings"}
}' http://localhost:8983/solr/pacs/schema
```

## Uploading CSV to Solr
```
curl "http://localhost:8983/solr/pacs/update/csv?stream.file=/Users/pacs/pacs_crawler_test_data/query2010.csv&separator=;&stream.contentType=text/plain;charset=utf-8"
```
#FAQ  

Q: After update the document is not found  
A: If updating use commitWithin=1000 to ensure that the document is then indexed

Example:
```
curl "http://localhost:8983/solr/update/extract?literal.id=123&commitWithin=10000"
       -H "Content-Type: application/pdf" --data-binary @file.pdf
```

Q: Delete all documents in a core
A: Run this command in the browser
```
http://localhost:8983/solr/<core name>/update?stream.body=<delete><query>*:*</query></delete>
```