# Software Architecture

[[https://github.com/askomics/askomics/blob/federation/doc/img/asko_archi.png|alt=software architecture]]

# Code Organization
  * ./askomics : back end/front end
  * ./configs  : configuration directory

## The configuration directory

The directory ./configs contains configuration pyramid .ini file to execute askomics with a specific RDF Store. All configuration are available with two mode 'development' and 'production'.
For instance executing AskOmics with with virtuoso are defining in the two file : 
* development.virtuoso.ini
* production.virtuoso.ini  

### Executing the configuration file with start *startAskomics.sh*
* option -t <name>     : the name of the RDF store.
* option -d <dev|prod> : the deployment mode.   

The command line `startAskomics.sh -t virtuoso -d dev` use the `development.virtuoso.ini` configuration file.

### Key defining in the ini file

| Key  | Description           | Type | Sample value   |
| ----------- |:----------------:| ----------:|-------------:|
| askomics.endpoint| URL SPARQL endpoint to access to the Local RDF store  | *url* | http://localhost:8890/sparql |
| askomics.updatepoint| URL Update protocole endpoint           |  *url* | http://localhost:8890/sparql |
| askomics.fdendpoint | URL to reach federation engine        |  *url* | http://localhost:4040/fedx |
| askomics.hack_virtuoso |   attribut for SPARQLwrapper     |  *true or flase* | true |
| askomics.upload_user_data_method |  data loading method. see [SPARQL 1.1 Update](https://www.w3.org/TR/sparql11-update/ )      | *insert or load*  |  load |
| askomics.max_content_size_to_update_database |        |  |   4000 |
| askomics.graph |        |  |  urn:sparql:askomics |
| askomics.users_graph  |        |  | urn:sparql:askomics:users  |
| askomics.prefix |        |  | http://www.semanticweb.org/user/ontologies/2018/1# |
| askomics.namespace |        |  | http://www.semanticweb.org/askomics/ontologies/2018/1#  |
| askomics.delete_method |        | *POST or DELETE* | DELETE  |
| askomics.overview_lines_limit |        |  |  200 |
| askomics.allowed_file_types |        |  [Type MIME](https://fr.wikipedia.org/wiki/Type_MIME) |  'application/octet-stream','text/turtle','text/plain','text/csv','text/tab-separated-values','text/fasta' |
| askomics.upload_min_size  |        |  |  1 |
| askomics.upload_max_size |        |  |  200000000 |
| askomics.files_dir |        |  |  /tmp/askomics |
| askomics.salt | Authentifiation       |  | AskOmics  |
| askomics.proxy |        | *auto, custom, noproxy* | auto  |
| askomics.proxy_http |   askomics.proxy with custom case    |  | http://www.example.com:3128/  |
| askomics.proxy_https |        |  | https://www.example.com:3129/  |
| askomics.proxy_username |        |  | username  |
| askomics.proxy_password |        |  |  password |
| askomics.smtp_host |        |  |   |
| askomics.smtp_port |        |  |   |
| askomics.smtp_login |        |  |   |
| askomics.smtp_password |        |  |   |
| askomics.smtp_starttls |        |  |   |

# Back-end
## Dependencies

### Job Manager 


## Package

## Ontology and RDF vocabulary AskOmics using by the front-end 

Askomics use a namespace which can be defined in the configuration ini file to defined :

* relation and attribute for each entity
* link each object with a view in the GUI

Eah entity prefix can be personalized in the integration view (by default, the *askomics.prefix* is used).

We list all possibilities and Turtle transformation in this section 

### Generic header 

```turtle
@prefix : <http://www.semanticweb.org/user/ontologies/2018/1#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix rdfg: <http://www.w3.org/2004/03/trix/rdfg-1/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix askomics: <http://www.semanticweb.org/askomics/ontologies/2018/1#> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix faldo: <http://biohackathon.org/resource/faldo#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@base <http://www.semanticweb.org/user/ontologies/2018/1#> .

<http://www.semanticweb.org/user/ontologies/2018/1#> rdf:type owl:Ontology .
```

The base definition is conditioned by the askomics.prefix value. This uri is defined in RDF as an OWL ontology.


### TSV/CSV file with an entity definition and his attributes

| MyEntity  | StringAtt | NumericAtt | CategoryAtt   | DateAtt   |
| --------- |:---------:| -------:|-------:|-------:|
| A | myNameIsA  | 23.4 | CAT1 | 23-02-2018 |
| B | myNameIsB	 |      | CAT1 | 21-03-2013 |
| C | myNameIsC  | 5    | CAT1 | 03-07-2011 |
| D | myNameIsD  | 2.2  | CAT1 | 28-08-2010 |

* The first column is the entity
* Possibility to define xsd:string, xsd:numeric, xsd:DateTime and user category values
* Manage missing values 

#### Abstraction generation

The abstraction is generated with the user header file.

* The first Column is defined as OWL class
* Attribute are defined as a OWL DatatypeProperty
  * The domain is Entity uri

```turtle
#################
#  Abstraction  #
#################

<http://www.semanticweb.org/user/ontologies/2018/1#MyEntity> rdf:type owl:Class ;
                                                             askomics:entity "true"^^xsd:boolean ;
                                                             rdfs:label "MyEntity"^^xsd:string .

<http://www.semanticweb.org/user/ontologies/2018/1#MyEntity> askomics:prefixUri "http://www.semanticweb.org/user/ontologies/2018/1#"^^xsd:string .

askomics:StringAtt askomics:attribute "true"^^xsd:boolean .
askomics:StringAtt askomics:attributeOrder "1"^^xsd:decimal .
askomics:StringAtt rdf:type owl:DatatypeProperty ;
                   rdfs:label "StringAtt"^^xsd:string ;
                   rdfs:domain <http://www.semanticweb.org/user/ontologies/2018/1#MyEntity> ;
                   rdfs:range xsd:string .

askomics:NumericAtt askomics:attribute "true"^^xsd:boolean .
askomics:NumericAtt askomics:attributeOrder "2"^^xsd:decimal .
askomics:NumericAtt rdf:type owl:DatatypeProperty ;
                    rdfs:label "NumericAtt"^^xsd:string ;
                    rdfs:domain <http://www.semanticweb.org/user/ontologies/2018/1#MyEntity> ;
                    rdfs:range xsd:decimal .

askomics:CategoryAtt askomics:attribute "true"^^xsd:boolean .
askomics:CategoryAtt askomics:attributeOrder "3"^^xsd:decimal .
askomics:CategoryAtt rdf:type owl:DatatypeProperty ;
                     rdfs:label "CategoryAtt"^^xsd:string ;
                     rdfs:domain <http://www.semanticweb.org/user/ontologies/2018/1#MyEntity> ;
                     rdfs:range askomics:CategoryAttCategory .

askomics:DateAtt askomics:attribute "true"^^xsd:boolean .
askomics:DateAtt askomics:attributeOrder "4"^^xsd:decimal .
askomics:DateAtt rdf:type owl:DatatypeProperty ;
                 rdfs:label "DateAtt"^^xsd:string ;
                 rdfs:domain <http://www.semanticweb.org/user/ontologies/2018/1#MyEntity> ;
                 rdfs:range xsd:dateTime .

<http://www.semanticweb.org/user/ontologies/2018/1#MyEntity> askomics:startPoint "true"^^xsd:boolean .

askomics:CategoryAttCategory askomics:category askomics:CAT1 .
askomics:CAT1 rdf:type askomics:CategoryAtt ;
      rdfs:label "CAT1"^^xsd:string .
```
#### Data generation

```turtle
<http://www.semanticweb.org/user/ontologies/2018/1#A> rdf:type <http://www.semanticweb.org/user/ontologies/2018/1#MyEntity> ;
   rdfs:label "A"^^xsd:string ;
   askomics:StringAtt "myNameIsA"^^xsd:string ;
   askomics:NumericAtt 23.4 ;
   askomics:CategoryAtt askomics:CAT1 ;
   askomics:DateAtt "23-02-2018"^^xsd:dateTime .
<http://www.semanticweb.org/user/ontologies/2018/1#B> rdf:type <http://www.semanticweb.org/user/ontologies/2018/1#MyEntity> ;
   rdfs:label "B"^^xsd:string ;
   askomics:StringAtt "myNameIsB"^^xsd:string ;
   askomics:CategoryAtt askomics:CAT1 ;
   askomics:DateAtt "21-03-2013"^^xsd:dateTime .
```

### Positionable entity

### Entity with relation

###




  


# Front-end
## Dependencies

# Test> 1. * `_****_`