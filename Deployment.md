# Manual installation

## Dependencies

AskOmics need the following dependencies to run:

- python3.4 or higher
- python3-venv
- nodejs
- npm

and one of the following triplesore

- [Virtuoso](https://github.com/openlink/virtuoso-opensource)
- Fuseki
- RDF4j
- Corese
- Allegrograph


## Askomics

Download the latest stable version of AskOmics [here](https://github.com/askomics/askomics/releases)

Untar the archive en cd into the directory

```bash
tar -xf xx.xx.tar.gz
cd askomics
```

Or clone the AskOmics repository and checkout the latest version

```bash
git clone https://github.com/askomics/askomics.git
cd askomics
git checkout 17.08 # For 17.08 version
```

Launch the start script

```bash
./startAskomics.sh -d prod -t <triplestore>
```

Replace \<triplestore\> with the triplestore you use.

The script will create a python virtual environment, install the python and npm dependencies locally and launch the AskOmics server.

AskOmics is available at [http://localhost:6543](http://localhost:6543)


# Deployment with docker and docker-compose

## dependencies

To deploy AskOmics on your own computer, you will need docker and docker-compose. See [here](https://docs.docker.com/engine/installation/#platform-support-matrix) for installation instruction.

## On your own computer

Download the [askomics-docker-compose](https://github.com/askomics/askomics-docker-compose/archive/master.tar.gz) archive and untar it

```bash
tar -xf askomics-docker-compose-master.tar.gz
```

Choose which services you want to deploy. for example, for AskOmics + Virtuoso + nginx + postfix, go to the virtuoso directory

```bash
cd askomics-docker-compose/virtuoso
```

Edit the `docker-compose.yml` file with your preferences (the memory allowed to virtuoso for example)

Update local images if needed

```bash
docker-compose pull
```

Launch the services

```bash
docker-compose up -d
```

To stop the services

```bash
docker-compose down
```

AskOmics are available on [http://localhost/askomics](http://localhost/askomics) and virtuoso at [http://localhost/virtuoso](http://localhost/virtuoso)

## On the Genostack cloud (for Genouest user only)

Create a Debian instance and [install docker and docker-compose](https://docs.docker.com/engine/installation/#platform-support-matrix).

Update `/etc/hosts` to reach the URL of your machine

```bash
export MYIP=$(ifconfig | awk ' $0 ~ "192.168" {split($2,a,":");print a[2]}')
export MYIP2=$(ifconfig | awk ' $0 ~ "192.168" {split($2,a,":");gsub("\\.","-",a[2]);print a[2]}')
echo "${MYIP} openstack-${MYIP2}.genouest.org" >> /etc/hosts
```

Install git, clone the askomics-docker-compose repository and start the services.

```bash
apt-get update && apt-get install git
git clone https://github.com/askomics/askomics-docker-compose
cd askomics-docker-compose/virtuoso
docker-compose up -d
```

## On a windows machine

If you want to use AskOmics on windows, the best solution is to get rid of windows and install a Linux distribution. If you can't, you can use a Linux virtual machine with virtual box or use docker for windows.