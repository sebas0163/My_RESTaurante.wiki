# Data Flow and Service Requests
 Describir cómo se produce la interacción entre las diferentes Cloud Functions, incluyendo el flujo de datos y las solicitudes entre los servicios.

El diagrama de contenedores se puede apreciar esta interacción entre Cloud Functions, la cual se da principalmente mediante el protocolo PubSub. Lo que se envía a través del protocolo, a manera de petición y respuesta, es un objeto a manera de JSON serializado.

![Captura de pantalla 2024-04-11 a la(s) 17 13 09](https://github.com/sebas0163/My_RESTaurante/assets/20309231/913b13d4-5b73-4441-9a8a-0f49f55a0e44)

# Protocols and Standars
El protocolo utilizado para la interacción de servicios es PubSub. En el siguiente link se encuentra más información respecto al mismo: https://cloud.google.com/pubsub/docs/reference/libraries#client-libraries-usage-nodejs