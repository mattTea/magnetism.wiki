### Background

ORM is a programming technique for converting data between incompatible type systems in object-oriented programming languages. Instead of writing tedious database interfacing code yourself, an ORM takes care of these issues for you while you can focus on programming the logics of the system. 

### Why SQLAlchemy?:

From what we read it looks like SQLAlchemy is the best option for an ORM when using Flask as a web-framework. It's also noted as being easier to work with that Django's ORM and it's documentation appears extensive.

### How it works:

There are three most important components in writing SQLAlchemy code:

*  A Table that represents a table in a database.
*  A mapper that maps a Python class to a table in a database.
*  A class object that defines how a database record maps to a normal Python object.

Instead of having to write code for Table, mapper and the class object at different places, SQLAlchemy's declarative allows a Table, a mapper and a class object to be defined at once in one class definition.

### First steps:

We started by setting up only one table in the DB: Topics which is a very simple table with a serialised id, and topic name as fields.

All tables are created in the same file using sqlAlchemy, this file is called `sqlalchemy_declarative.py`

For our purposes this file will contain this code:

```
import os
import sys
from sqlalchemy import Column, ForeignKey, Integer, String
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import relationship
from sqlalchemy import create_engine
 
Base = declarative_base()
 
class Topic(Base):
    __tablename__ = 'topic'
    # Here we define columns for the topic person
    # Notice that each column is also a normal Python instance attribute.
    id = Column(Integer, primary_key=True)
    name = Column(String(250), nullable=False)

# Create an engine that stores data in the local directory's
# sqlalchemy_example.db file.
engine = create_engine('sqlite:///sqlalchemy_example.db')
 
# Create all tables in the engine. This is equivalent to "Create Table"
# statements in raw SQL.
Base.metadata.create_all(engine)
```

Once the file has been saved run it with `$ python sqlalchemy_declarative.py`. This will create a local file called `sqlalchemy_example.db`


