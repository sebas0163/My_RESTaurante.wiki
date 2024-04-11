# Context Diagram
 In the system, a potentialclient seeks to explore the offerings of a restaurant. The client accesses the service MyRESTaurant via a web browser interface. The software system facilitates the provision of menu information, offers dish recommendations corresponding to the selected meal, suggests possible visitation time slots based on the day, and enables user feedback submission. Utilizing the Google Cloud Natural Language API, the system conducts sentiment analysis on the user's feedback and subsequently formulates responses.
![contexto](https://github.com/sebas0163/My_RESTaurante/assets/49073236/cc796cfe-b437-45c3-b435-176f6f072ebf)

# Container Diagram
The system comprises several distinct containers. The WebApp container serves as the frontend web application responsible for presenting the menu, facilitating feedback submission, and providing time and food recommendations. It is developed using Angular and is stored within a storage bucket.
Interfacing with the WebApp container, the Backend Core container manages various incoming requests. Developed with NodeJS, it is hosted within a Google Cloud Function. Additionally, the system includes separate containers for Food Recommendation and Time Recommendation, both implemented using NodeJS and stored within individual Google Cloud Functions. These containers communicate with the Backend Core container via the PubSub interface and access a Firebase database storing menu information and schedules.
![contenedor](https://github.com/sebas0163/My_RESTaurante/assets/49073236/df84bc98-9866-402d-8e60-8de95b93c532)

# Time Recommendation Component Diagram
![Time_controller](https://github.com/sebas0163/My_RESTaurante/assets/49073236/d37156f3-d626-4e17-ba1d-54cf3f07f709)
## Time Recommendation Class Diagram
![timeclass](https://github.com/sebas0163/My_RESTaurante/assets/49073236/d8f2191c-24af-43da-99c2-5db593da8fcc)

# Dish Recommendation Component Diagram
![dishcontroller](https://github.com/sebas0163/My_RESTaurante/assets/49073236/c25ff26a-013e-44aa-8449-23d27fa2a748)
## Time Recommendation Class Diagram
![foodclass](https://github.com/sebas0163/My_RESTaurante/assets/49073236/6fa328db-c551-4fc6-b714-98eb8fb7cdd8)

# BackendCore Component Diagram
![backenddia](https://github.com/sebas0163/My_RESTaurante/assets/49073236/cbdfce56-026e-461b-a411-41f59a589f28)
## BackendCore Class Diagram
![backend_class](https://github.com/sebas0163/My_RESTaurante/assets/49073236/79ce30b2-a11a-463a-8b86-871070ada9f1)







