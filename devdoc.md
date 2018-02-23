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

| Key  | Description           | Sample value   |
| ------------- |:----------------:| -----:|
| askomics.endpoint| URL SPARQL endpoint to access to the Local RDF store  | http://localhost:8890/sparql |
| askomics.updatepoint| URL Update protocole endpoint           |   http://localhost:8890/sparql |
| askomics.fdendpoint |          |    http://localhost:4040/fedx |
| askomics.fdendpoint |          |    http://localhost:4040/fedx |
| askomics.fdendpoint |          |    http://localhost:4040/fedx |

# Back-end
## Dependencies

### Job Manager 


## Package

## Ontology and RDF vocabulary AskOmics using by the front-end 


# Front-end
## Dependencies

# Test> 1. * `_****_`