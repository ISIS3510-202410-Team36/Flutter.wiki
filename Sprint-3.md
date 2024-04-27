## Eventual Connectivity Strategies

### Search View (Santiago)

#### Scenario: Initializing the view without internet connection.

* When the user goes to the search view without having internet connection, the view inmediatly throws an AlertDialog informing the user that there is not connection. if it is the first time the user acceses this view, nor trending products nor search product are displayed, only images informing the abscence of connection. But if the user has used it before, only the trending products are displayed because they are stored in cache from the previous session. If the connection is restored, the trending products are retrieved from the database and the cache is actualized. The user is informed about the possibility of searching products through an AlertDialog. This strategy is a Network falling back to cache.

#### Scenario: Initializing the view with connection, but then it is suddenly lost.
* When the user goes to the search view having internet connection, the most up-to-date trending products are displayed and saved into cache. The user can search products considering their category and use. If there is a list of products resulting from a search, and the connection is lost, they are still displayed, but no further information can be gathered (information regarding the seller of the product). When the connection is restored, the user is notified through an AlertDialog and each of the cards containing the products are now enabled for further information.


### Publish View (Santiago)

#### Scenario: Initializing the view without internet connection.
*When the user goes to the publish view without having internet connection, the view inmediatly throws an AlertDialog informing the user that there is not connection. The user will be able to insert all the information regarding the product (its name, price) and also either to take the photo of it or pick it from the gallery. However, the publish button is disabled until the connection is restored. The information regarding the product is saved, so that the user doesn't need to rewrite it.

#### Scenario: Initializing the view with connection, but then it is suddenly lost.
* When the user goes to the Publish View having internet connection, all the functionalities are available. However, if the connection is lost, an AlertDialog is displayed and the only effect is that the publish button is disabled. If the user had already registered data, it isn't lost, even if he goes to another view and then returns, because it is stored in the cache.


### Home View (Santiago)
#### Scenario: Initializing the view without internet connection.
* When the user goes to the Home View without having internet connection, the view inmediatly throws an AlertDialog informing the user that there is not connection. The information regarding the number of users and products is retrieved from the cache, if in the previous session it was stored. But if the first time the user access the app, no information is displayed. This is a network falling back to cache strategy. On the other hand, the user can still choose a category, and its redirected to the search view, but no search can be done.

#### Scenario: Initializing the view with connection, but then it is suddenly lost.
* When the user access the Home View with connection, the values for the number of user and products are actualized in cache, so that they are up-to-date. If the connection is lost, these values are still displayed because they are  already stored in cache. 


## List of Functionalities Implemented:
### During Sprint 2
#### Santiago
* Navigation between screens.
* Product Detail View.
* Home View.
* Search View.
* Publish View.
* BQ type 2: To show the most trending products.
* Detection of phone shake and then go to the publish view.

### During Sprint 3
#### Santiago
* BQ type 2: To show the user the recomended products.
* To implement the light sensor for changing the application theme.
* To store the theme preferences using the shared_preferences plugin.
* To publish a new product, choosing the image either from the gallery or the camera.
* Image cahing using picasso.
* Eventual connectivity protection for the search, home and publish view.

## Group Competences
### Ethics Video:
* The video can be found in the following link: https://youtu.be/Mz1pjfbivRM
### Considerations:
* Because of the separation of the group, all the Milestones, Issues, and Pull Requests are in the ISIS3510-202310-Team35 (https://github.com/ISIS3510-202410-Team5/Flutter) organization, in the flutter repository.