# Software Architecture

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
| askomics.prefix |        |  |  http://www.semanticweb.org/irisa/ontologies/2016/1/igepp-ontology# |
| askomics.display_setting |        |  | http://www.irisa.fr/dyliss/rdfVisualization/display  |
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


# Front-end
## Dependencies

# Test> 1. * `_****_`