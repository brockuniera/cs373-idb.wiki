#User Stories

##Planning
We created multiple user stories using the agile methodology. Our user stories are based on different objectives we needed to complete for the python web application. To estimate the point/time needed for each story we used the [planITpoker](http://www.planitpoker.com/) website. 

##Stories

**Story #1**: As a user I want the ability to search the information on the austinfoorfor.me website so that I can find specific information.       
  * **Conditions of Satisfaction**
    * Make sure all data from the website is searchable.    
    * Verify search results show the context in which they were found.  
  * **Estimation**:5       


**Story #2**: As a user I want to be able to see the high level information of my search results so that I can choose where to drill down to find more information.      
  * **Conditions of Satisfaction**    
    * After searching, all related results should be displayed in a way that they are clickable to their individual pages.     
  * **Estimation**:2    


**Story #3**: As a user, I'd like to be able to search for things without worrying about capitalization because it's really annoying.
  * **Conditions of Satisfaction**
    * The capitalization of any word or character in a query should have no effect on the results.
    * Queries can match text irrelevant of the text's capitilization.
    * ie: a query for 'mexican' returns results with 'Mexican'
  * **Estimation**:2     


**Story #4**: As a user, I'd like to see results that match the phrase I wrote above the results that just match on some words because phrases are more important!
  * **Conditions of Satisfaction**:   
    * Results matching the TERMS of the query ANDed together should appear above results matching query ORed together.
  * **Estimation**:3   


**Story #5**: As a User I want to be able to sort throughthe information on austinfoodfor.me so that I can find the information I need according my preference. 
  * **Conditions of Satisfaction**:   
     * Make sure that every table in the page is sortable by traits
  * **Estimation**: 2


**Story #6**: As a User I want more relative options when I get into the restaurant page.
  * **Conditions of Satisfaction**:   
     * Implement a clickable relative location table and clickable relative category table in the restaurant page.
  * **Estimation**: 3


**Story #7**: As a user I wish to see a dynamic visualization of the data that the website's API queries, whether it be this website or another student's website.  I hope to see some relative comparisons to the amount of entries with certain attributes.
  * **Conditions of Satisfaction**:
    * Implement some sort of graph visualization which pulls numbers from a particular website by its API.
    * Focus test between certain designs like bar graphs or pie charts
  * **Estimation**: 3 hours, 3 votes


**Story #8**: As a user who wishes to clone the repo for their own project, I wish to be able to use any database with the backend, not just one specific to the specifications of AustinFoodFor.Me and its assets.  I would like to not have to overly modify the html besides for styling and image purposes
  * **Conditions of Satisfaction**:  
    * Refactor our FLASK and app.py such that it can serve pages by a more modular approach
    * Remove any in-line styling
  * **Estimation**: 3 hours, 3 votes


**Story #9**: As a user, I want to be able to see related photos of the restaurants that I'm searching for under a category, so I can have a better idea of what food they have.
  * **Conditions of Satisfaction**: 
    * Make a slideshow to show max of five photo on each result page.
  * **Estimation**: 1


**Story #10**: As a user, I want to be able to view the website on my mobile devices so I can use the website anytime I want when I don't have a laptop with me.
  * **Conditions of Satisfaction**: 
    * Use bootstrap's css along with modified html to display the content differently according to the screen size. 
  * **Estimation**: 2