# AskOmics - Visual SPARQL query builder for an Biological RDF database

##  Installation

### Linux users

Prerequisite : [Docker](https://docs.docker.com/engine/installation/#platform-support-matrix), [Docker-compose](https://docs.docker.com/compose/install/) 

* download the [askomics-docker-compose](https://github.com/askomics/askomics-docker-compose/archive/master.zip) archive
* unzip askomics-docker-compose-master.zip 
* cd askomics-docker-compose/virtuoso

#### Update local images
``` 
docker-compose pull
```

#### Run services
``` 
docker-compose up -d 
```
#### Stop services
``` 
docker-compose down
```  
to stop services

####

http://localhost/askomics

http://localhost/virtuoso

Askomics is available on http://localhost/askomics, virtuoso http://localhost/virtuoso
You can change settings of theses url with env var defined inside the docker-compose.yml file.

### Genostack Genouest Account

* create an instance on https://genostack.genouest.org with Debian and Docker (or install it).
* executes theses commands on this instance :
<pre>

# update /etc/hosts file to reach theses urls:
# => http://openstack-192-168-XXX-XXX.genouest.org/askomics
# => http://openstack-192-168-XXX-XXX.genouest.org/virtuoso

export MYIP=$(ifconfig | awk ' $0 ~ "192.168" {split($2,a,":");print a[2]}')
export MYIP2=$(ifconfig | awk ' $0 ~ "192.168" {split($2,a,":");gsub("\\.","-",a[2]);print a[2]}')
echo "${MYIP} openstack-${MYIP2}.genouest.org" >> /etc/hosts

# Get URL
echo "http://openstack-${MYIP2}.genouest.org/askomics"

apt-get update && apt-get install git
git clone https://github.com/askomics/askomics-docker-compose
cd askomics-docker-compose/virtuoso
docker-compose up -d
</pre>
### Windows users (old AskOmics version)
Prerequisite : [Oracle VM VirtualBox](https://www.virtualbox.org/)

Download the lastest askomics version on http://bipaa.genouest.org/data/public/askomics/, import it on VirtualBox.
and just run the VM. 

Go to http://localhost:6543/ with your preferred browser to start an AskOmics session.
Your local triplestore (Tenforce Virtuoso) can be reach on http://localhost:8890/sparql

##  Configuration
### Login in VM
```
>login:askomics
>password:askomics
```

### Useful commands

French keyboard using VirtualBox interface
```
sudo loadkeys fr

```

ssh connexion using terminal
```
ssh -p3022 -Y askomics@127.0.0.1 
```

### Docker services

```
cd /askomics-docker-compose-master/virtuoso
```


## Using AskOmics with Galaxy

An AskOmics user can conect to his account a Galaxy account in order to get his Galaxy history, and send the result of his queries into the Galaxy History.

For this, you need a Galaxy account on any Galaxy server. Get your Galaxy API key (in Galaxy: user > preferences > manage API key) and enter it with the URL of the galaxy server in AskOmics (account managment > Galaxy account).

If you wan't to deploy you own Galaxy instance, see the following links

- [Manual installation](https://www.galaxyproject.org/admin/get-galaxy/)
- [Installation with Docker](https://github.com/bgruening/docker-galaxy-stable)

