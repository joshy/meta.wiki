#Setup & Installation

Follow instructions on https://cwiki.apache.org/confluence/display/solr/Installing+Solr

## Creating/deleting a core
Run this on the computer where Solr is installed
```
solr create -c <core name>
solr delete -c <core name>
```

# Schema
## Get field information
```
http://localhost:8983/solr/<core name>/schema/fields/StudyDate
```

## Changing Schema
### Add all fields
```
curl -X POST -H 'Content-type:application/json' --data-binary '{
  "add-field":[{
     "name":"AccessionNumber",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
  {
     "name":"BodyPartExamined",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
  {
     "name":"InstitutionName",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
  {
     "name":"Modality",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
{
     "name":"PatientBirthDate",
     "multiValued":"false",
     "type":"tlongs"},
{
     "name":"PatientID",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
{
     "name":"PatientName",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
{
     "name":"PatientSex",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
{
     "name":"ReferringPhysicianName",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
{
     "name":"SeriesDescription",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
{
     "name":"SeriesInstanceUID",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
{
     "name":"StudyDate",
     "multiValued":"false",
     "type":"tlongs" },
{
     "name":"StudyDescription",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
   {
     "name":"StudyID",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
   { 
     "name":"InstanceAvailability",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
   {
     "name":"SeriesNumber",
     "type":"strings",
     "multiValued":"false",
     "docValues":true },
   {
     "name":"StudyInstanceUID",
     "type":"strings",
     "multiValued":"false",
     "docValues":true }]
}' http://localhost:8983/solr/<schema>/schema
```

## Uploading CSV to Solr
```
curl "http://localhost:8983/solr/pacs/update/csv?stream.file=/Users/pacs/pacs_crawler/data/query2010.csv&separator=;&stream.contentType=text/plain;charset=utf-8"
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