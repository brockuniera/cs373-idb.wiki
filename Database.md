#Database
The database was designed with the Python SQL toolkit, SQLAlchemy. This toolkit provides the full capabilities of SQL in an easy to use Pythonic syntax.

##SQLAlchemy
![](http://www.sqlalchemy.org/img/sqla_logo.png)

The database was designed with the Python SQL toolkit, SQLAlchemy. This toolkit provides the full capabilities of SQL in an easy to use Pythonic syntax. We made use of SQLAlchemy's object-relational mappter (ORM) to build classes that are mapped to the database in through various relationships. The largest hurdle of setting up the database using SQLAlchemy was orchestrating the many to many relationship for our category and restaurant relationship, but the ORM provided a smooth way to do so using an association table (more info about the many-to-many [here](http://docs.sqlalchemy.org/en/rel_1_0/orm/basic_relationships.html#many-to-many)).

We made use of SQLAlchemy's object-relational mapper (ORM) to build classes representing SQL tables. Instance of these classes represent rows in the table, with the attributes of these instances representing the columns. SQLAlchemy maps changes to these objects to changes in some underlying SQL database, ultimately allowing us to query and modify the database through familiar operations on classes.

##Relationships
Most basic relationships between tables -- such as one-to-one, one-to-many, and many-to-many -- can be modeled just by adding an attribute or two to the related tables. SQLAlchemy's documentation shows how to implement these kinds of basic relationships [here](http://docs.sqlalchemy.org/en/rel_1_0/orm/basic_relationships.html).

Our data had a one-to-one relationship between Restaurant and Location, interpreted in English as "Restaurants can be in one Location, and each Location can have one Restaurant." To implement this in SQLAlchemy, we added a `location_id` column to hold the corresponding Location `id`, and a `location` relationship using the `relationship` [function from SQLAlchemy](http://docs.sqlalchemy.org/en/latest/orm/relationship_api.html#sqlalchemy.orm.relationship). The function needs either a `backref` OR `back_populates` parameter specified -- using `back_populates` requires the related table to also have a relationship attribute using `back_populates` as well. The argument to `back_populates` is the name of the attribute on the related table. Here's our code with just the parts needed for the one-to-one relationships present. `db` is an object containing SQLAlchemy objects and functions.
```python
class Restaurant(Base):
    __tablename__ = 'restaurants'
    id = db.Column(db.Integer, primary_key=True)
    location_id = db.Column(db.Integer, db.ForeignKey('locations.id'))
    location = db.relationship('Location', back_populates='restaurant')

class Location(Base):
    __tablename__ = 'locations'
    id = db.Column(db.Integer, primary_key=True)
    restaurant = db.relationship('Restaurant', back_populates='location', uselist=False)
```

The many-to-many relationship between Restaurant and Category takes a bit more effort to set up, but its still just following a tutorial. A so called "association table" is needed between the related tables, but will not be used anywhere else in the project and can be safely ignored. The ultimate effect of the relationship is that Restaurant objects will have a Python list of the Categories they're part of, and Categories will also have a Python list of all the Restaurants that are a member of the Category. Again, here's our code with just the parts relevant to the many-to-many relationship.
```python
_assoctable_restcat = db.Table('assoc_restcat', Base.metadata,
    db.Column('left_id', db.Integer, db.ForeignKey('restaurants.id')),
    db.Column('right_id', db.Integer, db.ForeignKey('categories.id'))
)
class Restaurant(Base):
    __tablename__ = 'restaurants'
    id = db.Column(db.Integer, primary_key=True)
    catlist = db.relationship('Category', secondary=_assoctable_restcat, back_populates='restlist')

class Category(Base):
    __tablename__ = 'categories'
    id = db.Column(db.Integer, primary_key=True)
    restlist = db.relationship('Restaurant', secondary=_assoctable_restcat, back_populates='catlist')
```
`_assoctable_restcat` is named with a single underscore in front to show it is not part of the API of the model, as described [here](https://shahriar.svbtle.com/underscores-in-python#single-underscore-before-a-name-eg-code-class_1).

##SQLAlchemy and Flask
An important note about using SQLAlchemy and Flask together is that an integrated version is provided by Flask. Our project uses Flask-SQLAlchemy 2.0, although 2.1 is the current stable release. A quickstart guide is [here](http://flask-sqlalchemy.pocoo.org/2.0/quickstart/). The impact of this is mostly syntactic: instead of `from sqlalchemy import Column`, we have `from mydbmodule import db` and then `db.Column` for the same effect. Aside from this, some session management is handled automatically by Flask, and probably a few other things. This is the recommended way to use the two.
