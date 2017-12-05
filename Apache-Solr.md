# Setup & Installation

Follow instructions on https://cwiki.apache.org/confluence/display/solr/Installing+Solr

## Creating/deleting a core
Run this on the computer where Solr is installed
```
solr create -c <core name>
solr delete -c <core name>
```

# Schema
Changing Schema
Add all fields
```
curl -X POST -H 'Content-type:application/json' --data-binary '{
  "add-field":[{
     "name":"AccessionNumber",
     "type":"string",
     "docValues":true },
  {
     "name":"BodyPartExamined",
     "type":"string",
     "docValues":true },
  {
     "name":"InstitutionName",
     "type":"string",
     "docValues":true },
  {
     "name":"Modality",
     "type":"string",
     "docValues":true },
{
     "name":"PatientBirthDate",
     "type":"plongs",
     "multiValued":"false" },
{
     "name":"PatientID",
     "type":"string",
     "docValues":true },
{
     "name":"PatientName",
     "type":"string",
     "docValues":true },
{
     "name":"PatientSex",
     "type":"string",
     "docValues":true },
{
     "name":"ReferringPhysicianName",
     "type":"string",
     "docValues":true },
{
     "name":"SeriesDescription",
     "type":"string",
     "docValues":true },
{
     "name":"SeriesInstanceUID",
     "type":"string",
     "docValues":true,
     "mapUniqueKeyOnly"=True },
{
     "name":"StudyDate",
     "type":"plongs",
     "multiValued":"false"
     },
{
     "name":"StudyDescription",
     "type":"string",
     "docValues":true },
{
     "name":"StudyID",
     "type":"string",
     "docValues":true },
{ 
     "name":"InstanceAvailability",
     "type":"string",
     "docValues":true },
{
     "name":"SeriesNumber",
     "type":"string",
     "docValues":true },
{
     "name":"StudyInstanceUID",
     "type":"string",
     "docValues":true },
{
     "name":"SeriesDate",
     "type":"plongs",
     "multiValued":"false",
     "docValues":true },
{
     "name":"SeriesTime",
     "type":"plongs",
     "multiValued":"false",
     "docValues":true }
     ]
}' http://localhost:8983/solr/<core>/schema
```


## Uploading JSON to Solr
In order to use curl, remote streaming needs to be enabled. Alternative is to use solr post tool.

To enable streaming, run the following command:
```
curl -d '
{
  "set-property" : {"requestDispatcher.requestParsers.enableRemoteStreaming":true}
}
' http://localhost:8983/solr/<core>/config -H 'Content-type:application/json'
```

To upload a single file run the following command:
```
curl "http://localhost:8983/solr/<core>/update/json"\
"?stream.file=<path/data.json>"\
"&charset=utf-8"\
"&commitWithin=1000"
```
# Purging the  Data

To remove all the data from the core, use the following two commands:
```
curl http://localhost:8983/solr/<core>/update -H "Content-type: text/xml" --data-binary '<delete><query>*:*</query></delete>'
curl http://localhost:8983/solr/<core>/update -H "Content-type: text/xml" --data-binary '<commit />'  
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