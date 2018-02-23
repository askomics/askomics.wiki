# Installation

Follow the [installation instruction](https://github.com/askomics/askomics/wiki/Deployment#manual-installation)

Launch AskOmics with the `-d dev` option. This option will install the development dependencies, and display more python logging. This will also rebuild the Python and Javascript when a file is modified.

# Contributing

## Issues

If you have an idea for a feature to add or an approach for a bugfix, it is best to communicate with developers early. The most common venues for this are [GitHub issues](https://github.com/askomics/askomics/issues/).

## Pull requests

All changes to AskOmics should be made through pull requests to this repository.

For the [askomics repository](https://github.com/askomics/askomics) to your account. To keep your copy up to date, you need to frequently [sync your fork](https://help.github.com/articles/syncing-a-fork/):

```bash
git remote add upstream https://github.com/askomics/askomics
git fetch upstream
git checkout master
git merge upstream/master
```

Then, create a new branch for your new feature

```bash
git checkout -b my_new_feature
```

Commit and push your modification to your [fork](https://help.github.com/articles/pushing-to-a-remote/). If your changes modify code, please ensure that is conform to [AskOmics style](#coding-style-guidlines)

Write tests for your changes, and make sure that they [passes](#tests).

```bash
cd askomics
source venv/bin/activate
nosetests
```

Open a pull request against the master branch of askomics. The message of your pull request should describe your modifications (why and how).

The pull request should pass all the continuous integration tests which are automatically run by Github using Travis CI. The coverage must be at least remain the same (but it's better if it increases)

# API
[devdoc](https://github.com/askomics/askomics/wiki/devdoc)
## Tests

AskOmics use nosetests for Python tests. To run the tests, activate the Python virtual environment and run nosetests.

```bash
source venv/bin/activate
nosetests
```

Tests needs a Virtuoso instance and a Galaxy instance. You can use docker images.

```bash
# Virtuoso
docker pull askomics/virtuoso
docker run -d -p :8890:8890 -e DBA_PASSWORD=dba -e SPARQL_UPDATE=true -e DEFAULT_GRAPH=http://localhost:8890/DAV --net="host" -t tenforce/virtuoso
# Galaxy
docker pull bgruening/galaxy-stable
docker run -d -p 8080:80 bgruening/galaxy-stable
```

The testing configuration is set in the `askomics/config/test.virtuoso.ini` INI file. You can see that the Galaxy account API key is `admin`. The docker image `bgruening/galaxy-stable` have a default admin account with this API key. If you use another galaxy instance, change the url and API key.

## Coding style guidelines

### General

Ensure all user-enterable strings are unicode capable. Use only English language for everything (code, documentation, logs, comments, ...)

### Python

We follow [PEP-8](https://www.python.org/dev/peps/pep-0008/), with particular emphasis on the parts about knowing when to be inconsistent, and readability being the ultimate goal.

- Whitespace around operators and inside parentheses
- 4 spaces per indent, spaces, not tabs
- Include docstrings on your modules, class and methods
- Avoid from module import \*. It can cause name collisions that are tedious to track down.
- Class should be in `CamelCase`, methods and variables in `lowercase_with_underscore`

# Versioning

## askomics repository

The [askomics](https://github.com/askomics/askomics) repository is organised with ...

- master: development branch
- YY.MM: stable version, YY for the year and MM for the month. For example 17.09.

So when you develop a new functionality, make a pull request on the master branch.

When you want to draft a new release, you have two things to do:

- create a new branch named YY.MM (with the year and month, like 17.09)
- create a release ([Draft a new release](https://github.com/askomics/askomics/releases/new) button) with this infos:
    - Tag version: YY.MM
    - Target: the YY.MM branch
    - Release title: AskOmics version YY.MM
    - Description: List of new features or bugfixes bring by this version

## docker-askomics repository

The [docker-askomics](https://github.com/askomics/docker-askomics) have two branch:

- master: get the latest version of AskOmics.
- nightly: get the master

You have 2 things to do when the new version is ready:

- Change the `ASKOMICS_VERSION="YY.MM"` of the dockerFile to fetch the new YY.MM branch
- Create a release ([Draft a new release](https://github.com/askomics/docker-askomics/releases/new) button) with:
    - Tag version: YY.MM
    - Target: master branch
    - Title and description: same as the askomics release

## docker-askomics-ie repository

The [docker-askomics-ie](https://github.com/askomics/docker-askomics-ie) repository is a docker askomics with a triplestore used for the galaxy interactive environment. Change the `ASKOMICS_VERSION="YY.MM"` line to fetch the new version.

## Dockerhub

On [Dockerhub](https://dockerhub.com), the build is automatically triggered when a new tag is created on the docker-askomics repository. So you have nothing to do.

When the build are finished, users can push the docker image with this commands:


- `docker pull askomics/askomics`: pull the latest image, corresponding to the latest version
- `docker pull askomics/askomics:17.09`: pull a specific version of AskOmics
- `docker pull askomics/askomics:nightly`: pull the development version, with latest functionalities, but potentially unstable.


## docker-compose

All the docker-compose file fetch the askomics/askomics image, so you don't need to update them.

## AskOmics Website

Update the AskOmics website by writing a new post to say that a new version is available (See the older post).

## Warn users

When all the previously step are done, warn the users of AskOmics that a new version is available. They have to update it by doing:

- `git checkout YY.MM` if user have installed AskOmics with git
- `docker pull askomics/askomics` if it's installed using docker
- `docker-compose pull` if user use docker-compose