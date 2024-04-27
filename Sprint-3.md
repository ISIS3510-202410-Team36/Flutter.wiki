## Eventual Connectivity Strategies

### Search View

#### Scenario: Initializing the view without internet connection.

* When the user goes to the search view without having internet connection, the view inmediatly throws an AlertDialog informing the user that there is not connection. if it is the first time the user acceses this view, nor trending products nor search product are displayed, only images informing the abscence of connection. But if the user has used it before, only the trending products are displayed because they are stored in cache from the previous session. If the connection is restored, the trending products are retrieved from the database and the cache is actualized. The user is informed about the possibility of searching products through an AlertDialog. This strategy is a Network falling back to cache.

#### Scenario: Initializing the view with connection, but then it is suddenly lost.
* When the user goes to the search view having internet connection, the most up-to-date trending products are displayed and saved into cache. The user can search products considering their category and use. If there is a list of products resulting from a search, and the connection is lost, they are still displayed, but no further information can be gathered (information regarding the seller of the product). When the connection is restored, the user is notified through an AlertDialog and each of the cards containing the products are now enabled for further information.
