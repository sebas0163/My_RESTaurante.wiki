# Context Diagram
 In the system, a potential client seeks to explore the offerings of a restaurant. The client accesses the service MyRESTaurant via a web browser interface. The software system facilitates the provision of creating and authenticating accounts, menu information, offers dish recommendations corresponding to the selected meal, suggests possible visitation time slots based on the day and location, and enables user feedback submission. 
![contexto](https://github.com/sebas0163/My_RESTaurante/assets/49073236/cc796cfe-b437-45c3-b435-176f6f072ebf)

# Container Diagram
The system comprises several distinct containers. The WebApp container serves as the frontend web application responsible for presenting the menu, facilitating feedback submission, providing time and food recommendations based on locations and account managing . It is developed using Angular and is served by apache in a container managed by minikube.
Interfacing with the WebApp container, the Backend Core container manages various incoming requests. Developed with NodeJS, it is hosted within minikube. Additionally, the system includes separate containers for Food Recommendation, Time Recommendation, User Management and Reservations all implemented using NodeJS and served by containers running in kubernetes. These containers communicate with the Backend Core container via HTTP APIs and access a Firebase database storing menu information and schedules.
![Diagramas Proyecto2 SOA - Container Diagram](https://github.com/sebas0163/My_RESTaurante/assets/20309231/e6762bcc-ee21-4581-848f-760441524b47)

# BackendCore Component Diagram
![backenddia](https://github.com/sebas0163/My_RESTaurante/assets/49073236/cbdfce56-026e-461b-a411-41f59a589f28)

# Time Recommendation Component Diagram
![Time_controller](https://github.com/sebas0163/My_RESTaurante/assets/49073236/d37156f3-d626-4e17-ba1d-54cf3f07f709)

# Dish Recommendation Component Diagram
![dishcontroller](https://github.com/sebas0163/My_RESTaurante/assets/49073236/c25ff26a-013e-44aa-8449-23d27fa2a748)

# User Core Component Diagram
![Diagramas Proyecto2 SOA - Time Recommendation Container](https://github.com/sebas0163/My_RESTaurante/assets/20309231/137859ce-9a2d-4b71-bc84-3899e76dbadc)


# Reservation Core Component Diagram
![Diagramas Proyecto2 SOA](https://github.com/sebas0163/My_RESTaurante/assets/20309231/e09cfe3e-709c-40ea-8350-a5ff3dc0c104)








