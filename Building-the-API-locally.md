The API should be built inside a VM on your local machine. In order to set this up, you need to run the following two commands: 

1. `. apiBuild/buildVM.sh` - this builds the VM and takes you into it
2. `. apiBuild/buildEnv.sh` - this sets up the VM

It is important that you run these as `source` (`.` is a shorthand for `source` rather than executing the file manually otherwise the export commands won't work)


This is what the files do:  

### `. apiBuild/buildVM.sh`

1. `brew install pipenv` - install pipenv to then manage the other installs

2. `pipenv --three` - sets up virtual environment - if you haven't done this previously

3. `pipenv shell` - takes you into the virtual environment

### `. apiBuild/buildEnv.sh`

1. `pipenv install` - will install all dependencies from the pipfile

2. Setup environment variables:
  - `export APP_SETTINGS="development` - this is set to production in our Heroku app
  - `export DATABASE_URL="postgresql://localhost/magnetism"` - this is set to the live database in the Heroku app

3. Create the database `psql -c 'create database magnetism;'`

4. Run the database migration scripts:
  - `python src/manage.py db init;`
  - `python src/manage.py db migrate;`
  - `python src/manage.py db upgrade;`