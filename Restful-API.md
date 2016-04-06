#The Restful API

##Design
Our API is simple and easy to use, as one would want any API to be. It directly interfaces with our three models; restaurant, location and category. Our API is designed to only be used for information retrieval purposes (read GET requests only). This design decision was made because we don't want to misrepresent official restaurants by allowing any user to modify the data. Our data is pulled directly from the Yelp API which, for the most part, has been vetted by their internal system and its large amount of users.

##Apiary 
The full documentation of our API can be found [here](http://docs.austinfoodidb.apiary.io/).

##RESTful Listing Calls
Each model has a two different listing calls for retrieving information through the API. Each model can be accessed in a similar way.

    austinfoodfor.me/api/{model name}/ 

Where model name is either restaurant, location, or category. If nothing is provided to the API call after model name, the results will list all of the respective model's information.
For example:

    austinfoodfor.me/api/restaurant

Will return all of the restaurants in our database and their associated attributes. The results would look something similar to the JSON response below. 

      {
            "1": {
                "category": [
                    "Italian"
                ],
                "id": 1,
                "location_id": 12,
                "name": "Olive Garden",
                "phonenum": "5125551234",
                "price": 3,
                "rating": 3.2,
                "reviewcount": 127
            },
            "2": {
                "category": [
                    "Mexican",
                    "Hawaiian",
                ],
                "id": 2,
                "location_id": 12,
                "name": "Hula Hut",
                "phonenum": "5125556789",
                "price": 3,
                "rating": 4.1,
                "reviewcount": 68
            },
            ...

Each model also has an option to return information based on a specified ID of that model.

    austinfoodfor.me/api/{model name}/{id}

This will return one JSON result based on the unique ID of an entry in the given model. 