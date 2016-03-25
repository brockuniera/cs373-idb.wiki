#Database

##SQLAlchemy
![](http://www.sqlalchemy.org/img/sqla_logo.png)

The database was designed with the Python SQL toolkit, SQLAlchemy. This toolkit provides the full capabilities of SQL in an easy to use Pythonic syntax. We made use of SQLAlchemy's object-relational mappter (ORM) to build classes that are mapped to the database in through various relationships. The largest hurdle of setting up the database using SQLAlchemy was orchestrating the many to many relationship for our category and restaurant relationship, but the ORM provided a smooth way to do so using an association table (more info about the many-to-many [here](http://docs.sqlalchemy.org/en/rel_1_0/orm/basic_relationships.html#many-to-many)).

