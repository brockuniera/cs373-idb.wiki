# Models
![](http://yuml.me/7805eb64)
Our model has 3 major classes:
Restaurant - Information about the restaurants include:
* name: name of this restaurant, String(256)
* phonenum: phone number of this restaurant, String(20)
* price: an Integer within [1, 5], giving this restaurant a price rating
* rating: customer rating of this restaurant, a Float between [1, 5]
* reviewcount: number of reviews this restaurant has, Integer
* location: a one-to-one relationship with the Location class
* catlist: a many-to-many relationship with the Categories class

ex. Hula Hut, ...


Location - Information about restaurant locations such as address, zip code, latitude, longitude and neighborhood.

ex. 6th Street, 78701, ...
Category - Information such as name, total number of restaurants in this category and average price for this category of restaurants.

ex. Mexican, ...
