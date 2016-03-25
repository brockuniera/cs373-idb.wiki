# Models
![The Model](http://yuml.me/40f593da)

Our model has 3 major classes.

## Restaurant
Information about a restaurant, as polled from the Yelp API.
* id: a unique id given by Yelp's internal database
* name: name of this restaurant, a String of 256 chars
* phonenum: phone number of this restaurant, a String of 20 chars
* price: an Integer within [1, 5], giving this restaurant a price rating
* rating: a Float between [1.0, 5.0], customer rating of this restaurant
* reviewcount: an Integer, number of reviews this restaurant has 
* location: a one-to-one relationship with the Location class (FK:id)
* catlist: a many-to-many relationship with the Categories class (FK:id)

ex. Hula Hut, ...

## Location
Information about a restaurant's location such as address, zip code, latitude, longitude and neighborhood.
* id: a unique generated id
* address: unique address to this restaurant, given by a String of 50 chars
* neighborhood: located by neighborhood or area, denoted by a String of 50 chars
* zipcode: the Zipcode of the located restaurant, give by a String of 12 chars
* latitude: a Float for locating location on a map
* longitude: a Float for locating location on a map
* restid: a one-to-one relation to the Restaurant class (FK:id)

ex. 6th Street, Downtown, 78701, ...

## Category
Information such as name, total number of restaurants in this category and average price for this category of restaurants, as derived from Yelp's model
* id: a unique generated id
* name: a type of cuisine or service provided by a restaurant, given by a String of 50 chars
* resttotal: an Integer showing the total amount of restaurants under this category
* reviewtotal: an Integer for demonstrating total review count for all restaurants with this category
* priceavg: a Float for demonstrating the average of all restaurant price ranges 
* ratingavg: a Float for the average of all restaurant ratings for this category
* restids: a many-to-many relation to the Restaurant class (FK:id)

ex. Mexican, 194, 29334, 2.9...
