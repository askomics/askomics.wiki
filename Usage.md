# User management

## Roles and RDF Graph management

Askomics deals with two kinds of users.

- Administratator
- Classical user

The Administrator integrate data inside public or private graph. 

* Public graphs can be reached by any kind of user.
* Private graphs are only available for the owner.

**Warning about graph management: Graph access rights only apply through the AskOmics interface. All the graphs (private or public) are accessible if you directly query the SPARQL ENDPOINT**

## Create an account

The first sign up of an AskOmics instance is the administrator AskOmics website. All other account registrations must be validated by the administrator (this one is notified by email).
All users can become administrators (action available in an administrator account).

### Sign up

Click on the right icone on the top menu and on the "Sign up" link.

![Sign Up AskOmics account](https://raw.githubusercontent.com/askomics/askomics/federation/static/Create_account_1.png)


![Fill field AskOmics account](https://raw.githubusercontent.com/askomics/askomics/federation/static/Create_account_2.png)

# Upload your data

![Menu Upload of AskOmics](https://raw.githubusercontent.com/askomics/askomics/federation/static/menu_upload.png)

## File type

### TSV/CSV Files


### GFF Files

### BED Format

### Special Case with GO (Gene Ontology)

Askomics manage by a specific way the Gene Ontology information. 
1. check on the dataset view if the Module Gene Ontology is loaded ! (go.ttl or go_local.ttl).
2. build your tsv file as this example

| Gene       |     Annotation     |
| :------------ | :-------------: |
| gene1       |     GO:0000016     | 
| gene2     |   GO:0000017    | 


An "Annotation" relation will be created. You can change name of each column.

## Module Management (remote sparql endpoint)

### Modules available

[Modules available on the repository](https://github.com/askomics/askomics/tree/federation/askomics/static/modules)

Import the TTL file as classical TTL file on Askomics.

### Import a local Gene Ontology 

To import the Gene ontology into Askomics (http://purl.obolibrary.org/obo/go.owl)

1) go into your virtuoso docker process 
```
docker exec -ti <idprocess virtuoso docker> /bin/bash
```
2) check curl install
on alpine
```
apk update && apk upgrade && apk add curl
```
3) import in virtuoso the owl geneontology file
```
curl -i --data-urlencode query="LOAD <http://purl.obolibrary.org/obo/go.owl> INTO GRAPH <urn:sparql:askomics:admin:go_ontology>" -H "Content-Type: application/sparql-query" -G http://localhost:8890/sparql
```
3) import the go_local.ttl file on askomics as a classic TTL file

[go_local.ttl](https://raw.githubusercontent.com/askomics/askomics/federation/askomics/static/modules/go_local.ttl) 

# Query your data

# Connect with a Galaxy account

## Use AskOmics with Galaxy

Connecting a Galaxy account to AskOmics allow you to get your Galaxy datasets, and send the result of your queries into your Galaxy history.

### Enter your Galaxy API key

To use AskOmics with Galaxy, get your Galaxy API key (User > Preferences > Manage API key) and enter it into AskOmics (User managment > Galaxy account) with the Galaxy URL.

### Upload data from Galaxy

On AskOmics, go to the uplaod page and click on the `Upload from Galaxy` button. Then, choose wich history you want to use, and the datasets. The datasets are uploaded to AskOmics and can be used as an AskOmics dataset.

### Send a result to Galaxy

On the job pages, you have a button to send a dataset into the most recently used history.

### Send a json query to Galaxy

On the query graph page, use the file dropdown button to send the json query into the most recently used history

### Get a json query from Galaxy

From the start point page, click on the `Load query from galaxy` button to get a json query from Galaxy
