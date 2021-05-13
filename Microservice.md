## Design
![Diagram](https://user-images.githubusercontent.com/78502763/118081546-8ea4f980-b389-11eb-91c3-237b77ed8cb2.png)

**Description of the design**: above diagram shows the design logic behind our login system. The forum in the login page has responsibility to read user input and send them to the database for checking the user’s credential. The home page accession will only be given to the users whose credential are matched. 
## Instructions

**Background of our Microservice:**
The microservice that we have created is a login authentication system for Activafy. Activafy is the name of our application. This login authentication system is implemented independently which means that it will not affect other services in our application. It is built by using node.js for server site code. It is using react for the frontend and mongoDB for the database. 

**Dependencies:**
[Bcryptjs, express, is-empty, jsonwebtoken, cors, mongoose, passport, body-parser, dotENV, validator, Serverless Offline plugin]

**How to communicate with the microservice:**
Users can enter the curl: https://main.d2af9rskufe0yo.amplifyapp.com in any browser of their choice. The url will lead users to our login authentication system page. The page will require the users to enter their Email address and password. The system will read the users input and temporary stores the user input data, and then waiting for the next action from the users. Once the users click on the Login button, the onSubmit event will be triggered. The users’ input data will be POST to https://z742iylyt5.execute-api.us-east-1.amazonaws.com/dev/users/login.

## Implementation
- How the microservice implements the characteristics of microservices.

**Self-contained**: Our microservice dosn't have external dependencies.

**Lightweight**: Use of MongoDB database and AWS Lambda make our microservice relatively small.

**Implementation-independent**: Our microservice uses ReactJS. It has its own database.

**Independently deployable**: Our microservice is independent from other services.

**Business-oriented**: Users can use our microservice to login/signup Activafy.
- Whether any data consistency mechanisms were needed and how they were implemented.

No data consistency mechanisms were needed for our microservice.
- How the service is called from Activafy, e.g. synchronously, asynchronously.

The service interaction of our microservice is asynchronous.