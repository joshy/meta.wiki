# Setup & Installation

Follow instructions on https://cwiki.apache.org/confluence/display/solr/Installing+Solr

## Creating/deleting a core
Run this on the computer where Solr is installed
```
solr create -c <core name>
solr delete -c <core name>
```

# Schema
Follow section in the README


## Uploading JSON to Solr
```
curl "http://localhost:8983/solr/pacs/update/json?stream.file=/Users/pacs/pacs_crawler/data/data-2017-01.json&charset=utf-8&commitWithin=1000"
```

# FAQ  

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