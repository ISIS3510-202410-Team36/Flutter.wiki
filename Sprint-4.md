(**Disclaimer:** some issues and pull requests might be in the repository: https://github.com/ISIS3510-202410-Team5/Flutter because our group was split and we changed repository)

## Value Proposition

The value proposition of the UniMarket App can be explained from 4 different points:

### Implemented Features
* We have provided a set of features that are very useful for the user, and that are oriented to improve his experience while using the app. They are described in the following list:


1. There is a home page where all the categories of the products are shown. This is very useful as it helps the user to do a search more efficiently by just clicking one of them. 

![image](https://github.com/ISIS3510-202410-Team36/Flutter/assets/98497136/b8d7e916-0db7-46d3-8c84-e71739dda2dc)

2. There is a search page where the user can apply some filters to make it easier to find what he is looking for. In this view are shown the most trending products and an interactive icon that changes it's color and figure according to the user selection.

![image](https://github.com/ISIS3510-202410-Team36/Flutter/assets/98497136/f5517927-d4a3-4212-8290-95f5a9292d1e)

3. There is a Publish page where the user can publish the products he wants to sell. We have provided the user the option to either select the photo of the product from the gallery or to take it directly in the moment with the camera. In addition, the user can be confident that if there is no internet connection, he can still publish the product, and it will be visible when the connection is restored.

![image](https://github.com/ISIS3510-202410-Team36/Flutter/assets/98497136/975a824a-7585-4d53-b575-bcd7c7d2420b)


4. There is a cart that the user can use as he navigates throug the app. The user can add products to this cart but also remove them. In the end, he can buy all the products existing in the cart, or just remove them all.


5. There is an authentication and registration feature, that allows the user to receive a personalized service from the app, as his preferences and buy patterns are stored. In this way, each time the user registers in the app and logs in, his experience won't be affected by the phone from which he is connecting himself.

![image](https://github.com/ISIS3510-202410-Team36/Flutter/assets/98497136/2ab44d28-34ee-44b6-9aae-e76586d09f5e)


6. The application is a CAS, so that the user experience inside the app matches the user experience outside the app. For this reason, the application addapts to the amount of light in the place where the user is, recommending either a light other dark theme. It also alerts the user when there is too much noise in the environment.

### Implemented Business Questions
* One of our main purposes is that the users feel that they are using a personalized app. For this reason we have implemented mainly business questions type 2. The business question regarding the trending products was implemented to provide the user a set of products that he might like, as the population similar to him have bought those products a lot of time. This also tries to make the user feel that the app is always offering something that he might want. The business question regarding the recommended products to the user is implemented to make the user experience more fluent. For instance, when a user searches a product, in the detailed information view are some other products similar to the one that he has just selected. This makes the search experience better for the user, as he can find the product he wants in less time while going from one detailed product to another.

### Revenue Model
* Many of the free options available in the market use the user's information and sells it to other companies. Many others display constantly advertising which results annoying for the user, who just tries to use the app in a pleasant way. However, UniMarket is different: for us the user experience while using the app is one of the most important things to consider. For this reason, we don't show any advertisement to the user so that he can use all the features in the most confortable way. In addition, the user can use the app with the security that his information won't be shared nor sold. To achieve this goals, our revenue model is oriented to take a commission from each product the users sells in the market place, which is only a 5% from the product price. In this way, the app can be use by anyone (as no payed subscripition is requiered) and having an excellent experience (as there is no advertising and the user's data is protected).

### Collected Data
* Throughout the data we collect, regarding user patterns of consume and patterns of bought products, we enhance the user experience. For instance, as we identify that the new products are prefered by certain population of users, and the used products by other population of users, we recommend products according to this profiling of the users. For doing this, we have developed an interactive search filter on which the products are separed depending on its use and category. If the users select the "old product" option, then the icon turns into grey, but if they select the "new product" option, then the icon turns into yellow. In this way, taking into account the previous selections of the users, we separe them into yellow users and grey users.

## Micro-optimization Strategies
### Strategy 1: Lifecycle of the Widgets (Santiago Bastos)
#### Before the changes
![image](https://github.com/ISIS3510-202410-Team36/Flutter/assets/88841538/3e6f884d-45e9-4119-aa8f-7aa235136dd9)


#### After the changes
![image](https://github.com/ISIS3510-202410-Team36/Flutter/assets/88841538/b55ed5d3-3c23-4190-b064-b41f4bebc24d)

#### Explanation
![image](https://github.com/ISIS3510-202410-Team36/Flutter/assets/88841538/8682862c-1952-4624-a6c1-d4cc011cacc6)

* In the image above is shown the micro-optimization done for the Publish View. This view was allocating innecesary variables (TextEditingControllers) in memory, this is the reason why in the before image the memory size scale was bigger (700M) than the after imagen memory size scale (500M). There were also a lot of garbage colletions because the memory was full in a short time, as there were a lot of instances of the textEditingControllers. By implementing the dispose() function, the amount of TextEditingController intances was reduced significantly, causing a decrease in the number of garbage colletions.

### Strategy 2: Size of the app (Cristian Acuña)

The app size is a very important factor when making micro-optimizations. It is always important to remember that the average person has rather limited resources in general, and storage and memory is one of those resources. Usually when we code we think some lines of code that is commented or dead code is not going to make the difference, but when we take into account that this behaviour repeats itself in many files we might end up with a considerable amount of space that may occupy important storage and memory that could ultimately affect the performance of the application and the user's device itself. We decided to eliminate dirty code, meaning commented code, unused imports, dead code and bad prints for "debugging" to see if it would improve the size usage of the app. In the next page you can see the code snippets that were eliminated. 

[[code snippets of dirty code removed to improve app size]]

We ran a compiling test that checked the size of the code befora and after the optimization (with the following line of code flutter build apk --analyze-size --target-platform=android-arm64 ). The results show us that although is not a huge amount of memory optimized, when we compare the before and after is a huge difference and we conclude that this type of microoptimization is worth to do. We also concluded that the biggest difference was in the space taken by the imports, beacause an import may use hundreds of libraries and other imports that might not even be being used.

![image](https://github.com/ISIS3510-202410-Team36/Flutter/assets/98497136/2debf250-bb03-4290-9edf-2e3d7718f39d)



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

#### Cristian
* Login View and logic.
* Register View and logic.
* Firebase authentication. 
* Cart view and logic.
* Search view logic.
* Repository pattern implentation.

### During Sprint 3
#### Santiago
* BQ type 2: To show the user the recomended products.
* To implement the light sensor for changing the application theme.
* To store the theme preferences using the shared_preferences plugin.
* To publish a new product, choosing the image either from the gallery or the camera.
* Image cahing using picasso.
* Eventual connectivity protection for the search, home and publish view.

#### Cristian
* Eventual connectivity management for login view
* Eventual connectivity management for register view
* Eventual connectivity management for cart view
* Singleton pattern implementation
* Caching using firebase tools

### During Sprint 4
#### Santiago
* To create a new view for a chat feature.
* To send messages between users in an asynchronous way.
* To save into cache the recent messages received by the user.
* Eventual connectivity protection for the chat view.

#### Cristian
* Space microoptimization
* Isolate for constant network state update
* Enhancements of UX in login and register view
* Setting view
* User information view
* Preference storage for users

## Group Competences
### Ethics Video:
* The video can be found in the following link: https://youtu.be/39-o8xFPXl0
