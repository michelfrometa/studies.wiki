# Clean Arquitecture

Separate the UI from the business rules by passing simple data structures between the two. (DTO)
You don’t let your controllers know anything about the business rules
Controllers unpack the HttpRequest object into a simple vanilla data structure, and then pass that data structure to an interactor object that implements the use case by invoking business objects
The interactor then gathers the response data into another vanilla data structure and passes it back to the UI.
The views do not know about the business objects, they just look in that data structure and present the response

![image](https://github.com/user-attachments/assets/83180813-ecea-45cc-b3f4-21ec2a2cb644)

## The idea is build systems that are:

1. **Independent of Frameworks**. The architecture does not depend on the existence of some library of feature laden software. This allows you to use such frameworks as tools, rather than having to cram your system into their limited constraints.

2. **Testable**. The business rules can be tested without the UI, Database, Web Server, or any other external element.

3. **Independent of UI**. The UI can change easily, without changing the rest of the system. A Web UI could be replaced with a console UI, for example, without changing the business rules.

4. **Independent of Database**. You can swap out Oracle or SQL Server, for Mongo, BigTable, CouchDB, or something else. Your business rules are not bound to the database.

5. **Independent of any external agency**. In fact your business rules simply don’t know anything at all about the outside world.

## The Dependency Rule

**Source code dependencies can only point inwards**

 Nothing in an inner circle can know anything at all about something in an outer circle. In particular, the name of something declared in an outer circle must not be mentioned by the code in the an inner circle. That includes, functions, classes. variables, or any other named software entity.

# Hexagonal Architecture

# Onion Architecture

Sources:

 [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2011/11/22/Clean-Architecture.html)

 [The Clean Arquitecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)