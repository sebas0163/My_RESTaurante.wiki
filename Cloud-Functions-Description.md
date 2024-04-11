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

## Time Recommendation Cloud Function