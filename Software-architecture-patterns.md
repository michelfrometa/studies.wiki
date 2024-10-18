Following the principles of **loose coupling** and **attempt to minimize moving parts** can help you design applications with **MODULARITY**, **SCALABILITY** and **TESTABILITY**. 

Hexagonal, Clean, Onion, and Traditional Layered Architectures are examples of architectural styles that apply to the internal structure of a software application. They are based on the principle of separation of concerns, which means dividing the application into distinct layers or modules that have different responsibilities and dependencies.

**The main difference between these architectures is how they define the boundaries and interactions between the layers or modules.**

# Clean Arquitecture

Clean Architecture is a software architectural approach that seeks to separate system responsibilities into distinct, independent layers. These layers are organized in concentric circles, with the inner layers containing the business rules and the outer layers dealing with the user interfaces and infrastructure.

* Separate the UI from the business rules by passing simple data structures between the two. (DTO)
* You don’t let your controllers know anything about the business rules
* Controllers unpack the HttpRequest object into a simple vanilla data structure, and then pass that data structure to an interactor object that implements the use case by invoking business objects
* The interactor then gathers the response data into another vanilla data structure and passes it back to the UI.
* The views do not know about the business objects, they just look in that data structure and present the response

## The idea is build systems that are:

1. **Independent of Frameworks**. The architecture does not depend on the existence of some library of feature laden software. This allows you to use such frameworks as tools, rather than having to cram your system into their limited constraints.

2. **Testable**. The business rules can be tested without the UI, Database, Web Server, or any other external element.

3. **Independent of UI**. The UI can change easily, without changing the rest of the system. A Web UI could be replaced with a console UI, for example, without changing the business rules.

4. **Independent of Database**. You can swap out Oracle or SQL Server, for Mongo, BigTable, CouchDB, or something else. Your business rules are not bound to the database.

5. **Independent of any external agency**. In fact your business rules simply don’t know anything at all about the outside world.

## The Dependency Rule

**Source code dependencies can only point inwards**

 Nothing in an inner circle can know anything at all about something in an outer circle. In particular, the name of something declared in an outer circle must not be mentioned by the code in the an inner circle. That includes, functions, classes. variables, or any other named software entity.

## Describing the arquitecture

![image](https://github.com/user-attachments/assets/83180813-ecea-45cc-b3f4-21ec2a2cb644)

### **Entities**

Entities encapsulate Enterprise wide business rules. An entity can be an object with methods, or it can be a set of data structures and functions. It doesn’t matter so long as the entities could be used by many different applications in the enterprise.

If you don’t have an enterprise, and are just writing a single application, then these entities are the **business objects of the application**. They encapsulate the most general and high-level rules. They are the least likely to change when something external changes. For example, you would not expect these objects to be affected by a change to page navigation, or security. No operational change to any particular application should affect the entity layer.

### **Use Cases**
The software in this layer contains application specific business rules. It **encapsulates and implements all of the use cases of the system**. These use cases **orchestrate the flow of data to and from the entities, and direct those entities to use their enterprise wide business rules to achieve the goals of the use cas**e.

We do not expect changes in this layer to affect the entities. We also do not expect this layer to be affected by changes to externalities such as the database, the UI, or any of the common frameworks. This layer is isolated from such concerns.

We do, however, expect that **changes to the operation of the application will affect the use-cases and therefore the software in this layer**. If the details of a use-case change, then some code in this layer will certainly be affected.

### **Interface Adapters**
The software in this layer is a set of adapters that convert data from the format most convenient for the use cases and entities, to the format most convenient for some external agency such as the Database or the Web. It is this layer, for example, that will wholly contain the MVC architecture of a GUI. The **Presenters, Views, and Controllers all belong in here**. The models are likely just data structures that are passed from the controllers to the use cases, and then back from the use cases to the presenters and views.

Similarly, data is converted, in this layer, from the form most convenient for entities and use cases, into the form most convenient for whatever persistence framework is being used. i.e. The Database. No code inward of this circle should know anything at all about the database. If the database is a SQL database, then all the SQL should be restricted to this layer, and in particular to the parts of this layer that have to do with the database.

Also in this layer is any other adapter necessary to convert data from some external form, such as an external service, to the internal form used by the use cases and entities.

### **Frameworks and Drivers**
The outermost layer is generally composed of frameworks and tools such as the Database, the Web Framework, etc. Generally you don’t write much code in this layer other than glue code that communicates to the next circle inwards.

This layer is where all the details go. The Web is a detail. The database is a detail. We keep these things on the outside where they can do little harm.

## Validating the arquitecture

### ArchUnit(Java)

# Hexagonal Architecture(Ports & Adapters)



# Onion Architecture




Sources:

[Understanding Hexagonal, Clean, Onion, and Traditional Layered Architectures: A Deep Dive](https://romanglushach.medium.com/understanding-hexagonal-clean-onion-and-traditional-layered-architectures-a-deep-dive-c0f93b8a1b96#:~:text=Conclusion,your%20project's%20requirements%20and%20constraints.)

[Demystifying software architecture patterns](https://www.thoughtworks.com/insights/blog/architecture/demystify-software-architecture-patterns)

[Clean Architecture](https://blog.cleancoder.com/uncle-bob/2011/11/22/Clean-Architecture.html)

[The Clean Arquitecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

[Hexagonal architecture](https://alistair.cockburn.us/hexagonal-architecture/)