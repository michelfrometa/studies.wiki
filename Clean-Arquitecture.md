# Clean Arquitecture

Separate the UI from the business rules by passing simple data structures between the two. (DTO)
You don’t let your controllers know anything about the business rules
Controllers unpack the HttpRequest object into a simple vanilla data structure, and then pass that data structure to an interactor object that implements the use case by invoking business objects
The interactor then gathers the response data into another vanilla data structure and passes it back to the UI.
The views do not know about the business objects, they just look in that data structure and present the response

![image](https://github.com/user-attachments/assets/83180813-ecea-45cc-b3f4-21ec2a2cb644)


Sources:
 [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2011/11/22/Clean-Architecture.html)
 [The Clean Arquitecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)