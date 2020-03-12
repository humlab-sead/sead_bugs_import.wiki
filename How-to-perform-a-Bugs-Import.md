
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

### Preparation

- [ ] Create a new SEAD staging database. Note this will overwrite current staging!

```bash
./copydb.sh --source sead_production --target sead_staging --force --sync-sequences
```
