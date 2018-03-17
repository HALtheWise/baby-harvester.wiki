You can develop and test the Baby Harvester Gateway locally as well!

Start out by cloning the [gateway repository](https://github.com/jaredbriskman/BabyHarvesterGateway), then follow these instructions.

## Setup
#### Python
Use `pipenv` for dependency resolution. Installation instructions [here](http://docs.python-guide.org/en/latest/dev/virtualenvs/#installing-pipenv).

Then resolve python dependencies with: 
```shell
$ pipenv install
``` 

You can enter a pipenv virtual environment by running `pipenv shell`, or execute individual commands with `pipenv run <command>`.

#### Postgres
##### Install
For development, a local postgresql db is recommended. 
Install postgres:
```shell
$ sudo apt install postgresql
```
On Ubuntu, this installs authorized to a dedicated unix account 'postgres'.

##### Config
To create a separate account with a password:
```shell
$ sudo -i -u postgres
$ createuser <username>
$ createdb <dbname>
$ psql
# ALTER USER <username> WITH ENCRYPTED PASSWORD '<password>';
# GRANT ALL PRIVILEGES ON DATABASE <dbname> TO <username> ;
# \q 
```
You may also need to modify your `pg_hba.conf` to change local authentication from `peer` or `ident` to `md5`.
More information found [here](http://suite.opengeo.org/docs/latest/dataadmin/pgGettingStarted/firstconnect.html) and [here](https://medium.com/coding-blocks/creating-user-database-and-adding-access-on-postgresql-8bfcd2f4a91e).

### Environment Variables
Copy `env.template` to `env.local` and edit the variables inside to match your configuration. 
To set the environment, simply `$ source env.local`. 

### Database Migrations

To change database schema, modify the models.py file, then commit the migration:
```shell
$ pipenv run flask db migrate -m "Changelog goes here"
```
Check the migration script, and apply with:
```shell
$ pipenv run flask db upgrade
```

## Running
Upon initial setup, you will need to upgrade the local db prior to use.
Make sure all secrets are set in `env.local`.

To start a local webserver, run:
```shell
$ pipenv run gunicorn app:app
```