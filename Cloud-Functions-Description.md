## Backend Cloud Function 

The Backend Cloud Function manages requests from the frontend and generates appropriate responses. It integrates the food recommendation and time recommendation functions. The source code includes the following files:

* `index.js`: Initializes the API and necessary dependencies.
* `package.json`: Lists all the packages required for the function.
* `RoutingComponent.js`: Initializes all controllers and sets the HTTP request routes.
* `SentimentController.js`: Manages feedback requests and utilizes the Google Cloud Natural Language API.
* `DishController.js`: Controller for Food Core.
* `TimeController.js`: Controller for Time Core.
* `PubSub.js`: Interface for communicating with other functions.

## Food Recommendation Cloud Function
1. **Importing libraries and Firebase setup**: Necessary libraries are imported, including Express and Firebase client and Firestore libraries. Additionally, Firebase app is configured with credentials and database initialization.

2. **Definition of the DishIface class**: This class manages communication via Pub/Sub for the topic related to dishes. It sets up necessary subscriptions and provides a method to subscribe to messages on the topic.

3. **Definition of the FoodMatcher class**: This class handles food matching. It has a method `findMatchForDish` that searches for dishes that complement the provided input dishes. It uses the database to obtain information about dishes and performs matching based on certain conditions.

4. **Definition of the FoodCore class**: This is the core of the food-related application. It creates instances of `DishIface`, `DatabaseController`, and `FoodMatcher`. It defines a callback named `simple_callback` that processes received messages related to dishes. Depending on the message content, it may return a complete menu or perform food matching and return the results.

This code sets up an Express server to handle requests related to dishes, provides logic for food matching, and communicates with a Firebase Firestore database to obtain information about dishes.


## Time Recommendation Cloud Function

This code consists of three main parts:

1. **Importing libraries and classes**: This section imports the necessary libraries for the code's operation, such as `PubSubIface` and `DatabaseController`. It also imports `moment`, a JavaScript library for date manipulation. Additionally, it defines the `TimeIface` class, which extends `PubSubIface`, and the `TimeCore` class.

2. **Definition of the TimeIface class**: This class manages communication using the Google Cloud Pub/Sub service. It receives a callback as an argument when instantiated, which will be used to process received messages. Upon initialization, it sets up the necessary topics and subscriptions, and defines a method to subscribe to a specific topic. This class is mainly responsible for receiving messages and passing them to the provided callback.

3. **Definition of the TimeCore class**: This class is the core of the application. Upon instantiation, it creates instances of `TimeIface` and `DatabaseController`. It defines a callback named `simple_callback`, which processes messages received from the downstream topic. This callback extracts the date from the message, queries the database to obtain the available schedule for that day, and sends the response back to the upstream topic. Finally, an instance of `TimeCore` is created to start the application.

This code sets up a communication interface using Google Cloud Pub/Sub, where received messages are processed to retrieve schedule information from a database and send the response back via Pub/Sub.

