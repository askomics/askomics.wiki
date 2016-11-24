# AskOmics - Visual SPARQL query builder for an Biological RDF database

# Table of Contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)

##  Installation

### Windows users 
Prerequisite : [Oracle VM VirtualBox](https://www.virtualbox.org/)

Download the lastest askomics version on http://bipaa.genouest.org/data/public/askomics/, import it on VirtualBox.
and just run the VM. 

Go to http://localhost:6543/ with your preferred browser to start an AskOmics session.
Your local triplestore (Tenforce Virtuoso) can be reach on http://localhost:8890/sparql

### Linux users

Prerequisite : Docker 

* Pull and Run a tenforce/virtuoso image  
    * `docker pull tenforce/virtuoso;`
    * `docker run -d --name virtuoso -p 8890:8890 -p 1111:1111
        -e VIRT_Parameters_DirsAllowed="/data,/data/dumps,., /usr/local/virtuoso-opensource/share/virtuoso/vad"
        -e VIRT_Parameters_TN_MAX_memory=4000000000
        -e VIRT_SPARQL_ResultSetMaxRows=100000
        -e VIRT_SPARQL_MaxQueryCostEstimationTime=300
        -e VIRT_SPARQL_MaxQueryExecutionTime=300
        -e VIRT_SPARQL_MaxDataSourceSize=1000000000
        -e VIRT_Flags_TN_MAX_memory=4000000000
        -e DBA_PASSWORD=dba
        -e SPARQL_UPDATE=true
        -e DEFAULT_GRAPH=http://localhost:8890/DAV
        --net="host" -t tenforce/virtuoso `
 
* Pull and Run a askomics/askomics image 
    * `docker pull askomics/askomics;`
    * `docker run -d --net="host" -p 6543:6543 -t askomics/askomics virtuoso prod`

- Askomics Web : http://localhost:6543/
- Tenforce Virtuoso : http://localhost:8890/sparql

##  Configuration
