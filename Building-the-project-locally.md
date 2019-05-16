There are two build scripts to build the environment on your local machine. They do the following: 

### `build/buildVM.sh`

1. `brew install pipenv` - install pipenv to then manage the other installs

2. `pipenv --three` - sets up virtual environment - if you haven't done this previously

3. `pipenv shell` - takes you into the virtual environment

### `build/buildEnv.sh`

1. `pipenv install` - will install all dependencies from the pipfile

2. Run these commands to setup environment variables
  - `export APP_SETTINGS="development` - this is set to production in our Heroku app
  - `export DATABASE_URL="postgresql://localhost/magnetism"` - this is set to the live database in the Heroku app

3. Create the database `psql -c 'create database magnetism;'`

4. Run the database migration scripts:
  - python src/manage.py db init;
  - python src/manage.py db migrate;
  - python src/manage.py db upgrade;