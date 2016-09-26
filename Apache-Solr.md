##Setup & Installation

## Creating a core
```
solr create_core -c <core name>
```

##FAQ  

Q: After update the document is not found  
A: If updating use commitWithin=1000 to ensure that the document is then indexed