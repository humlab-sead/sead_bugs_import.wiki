
### Introduction

This guide gives instructions on how to perform a complete Bugs import; starting from downloading the BugsCEP database and all the way to committing an incremental data change to the SEAD staging databas via the SEAD change control system.

### Overview of steps

1. xxx

### Prerequisites

You will need the following:
- [ ] A system user on the SEAD production server (seadserv.humlab.umu.se).
- [ ] The system user must be member of the `docker` group.
- [ ] An understanding of the SEAD change control system.
- [ ] A database system user with somewhat elevated privileges (create database).
- [ ] A window of time where the SEAD staging database is frozen.

### Create target database

Create a new Bugs SEAD staging database. Note that this will overwrite the target database. Normally you would want to use current production database as the source. If there are pending change requests that can affect the Bugs import, then it would be better to use the current, soon-to-be-production, staging database where those changes have been deployed.

```bash
~/source/sead_change_control$ ./copydb.sh --source sead_production --target sead_staging_bugs --force --sync-sequences
```
### Update Docker image and the `bugsimport` script

- [ ] Make sure that the Bugs Import docker image is up-to-date. If not you need to compile a new image using instructions in appendix.
- [ ] Download the `bugsimport` script (put it in a separate folder of your chosing).
```bash
wget https://raw.githubusercontent.com/humlab-sead/sead_bugs_import/master/docker/bugsimport
chmod +x bugsimport
```
### Run the Bugs import
Use the `bugsimport`script to run an import:
``´bash
usage: bugsimport [--host HOSTNAME ] [--database NAME] [--port PORT] [--user DATABASE-USER ] [--image IMAGE-NAME ] [--sync-sequences] MDB-FILE
    --host HOSTNAME                Name of target database server
    --database NAME                Name of target database
    --port PORT                    Database port (default 5432)
    --user DATABASE-USER           Database user
    --image IMAGE-NAME             Docker image (default humlab/bugsimport:latest)
    --sync-sequences               If specified, then all databases sequences are reset on target database (default not set) 
      MDB-FILE                     Latest BugsCEP MS Access Database (the data database)
```
The following variables need to be set either as command line options, environment variables or set in a .env file that resides in the same folder as the `bugsimport` script.
```bash
BUGSIMPORT_DBHOST=name-of-sead-production-server
BUGSIMPORT_DBPORT=5432
BUGSIMPORT_DBNAME=target-staging-database
BUGSIMPORT_DBUSER=database-user
BUGSIMPORT_DBPASSWORD=database-password
```
You can download the latest database as follows:
``´bash
wget https://www.bugscep.com/downloads/bugsdata.zip
unzip bugsdata.zip
```
#### Appendix: Compile Docker image from source

The following assumes that you are logged on to the SEAD production server.  Note that these
- [ ] Use `git` fetch the latest versions of `sead_bugs_import`. If you have the code on disk than go to that folder and execute:
```bash
~/source/sead_bugs_import% git pull
```
If you don't have the code on disk you can execute:
```bash
~% mkdir -p ~/source && cd ~/source
~/source% git clone https://github.com/humlab-sead/sead_bugs_import.git
```
- [ ] Go to the `docker` folder and build the Docker image.
```bash
~/source/sead_bugs_import/docker$ make
```
