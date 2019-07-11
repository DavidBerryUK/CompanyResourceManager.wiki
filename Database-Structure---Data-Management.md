# Database Structure / Data Management

# initial dumping ground for ideas.

## Introduction

The requirement of the Migration tool is to provide the ability to manage the structure of the database in a reliable and predictable way. The database should be able to be created via automation from any state from its initial creation to the latest release.

All database structure creation and amendments are managed with the Migration Application via SQL Scripts. These scripts will also create any initial reference data required by the application.

The sql scripts are grouped into releases, and will contain the full history of the project. 

Each batch, or group of scripts should be re-runnable without any additional input or management, allowing the process to recover from failures, check to determine if a script has already been run, and only insert data if it does not already exist.

This process does not provide the ability to rollback, as often the data has been destroyed by release scripts and thus data could never be recovered. This is what database backups are for.