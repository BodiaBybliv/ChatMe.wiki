## **SOLID** 
SOLID is an acronym for the first five object-oriented design (OOD) principles. These principles establish practices that lend to developing software with considerations for maintaining and extending as the project grows. Adopting these practices can also contribute to avoiding code smells, refactoring code, and Agile or Adaptive software development.

SOLID stands for:

* S - Single-responsiblity Principle
* O - Open-closed Principle
* L - Liskov Substitution Principle
* I - Interface Segregation Principle
* D - Dependency Inversion Principle

**Single-Responsibility Principle** - a class should have one and only one reason to change, meaning that a class should have only one job.

**Open-closed Principle** - objects or entities should be open for extension but closed for modification.

**Liskov Substitution Principle** - let q(x) be a property provable about objects of x of type T. Then q(y) should be provable for objects y of type S where S is a subtype of T.

**Interface Segregation Principle** - a client should never be forced to implement an interface that it doesn’t use, or clients shouldn’t be forced to depend on methods they do not use.

**Dependency Inversion Principle** - entities must depend on abstractions, not on concretions. It states that the high-level module must not depend on the low-level module, but they should depend on abstractions.

## Principles that were implemented in the Chatter project

In our project, we have implemented the **Single-Responsibility Principle** in such a way that we have defined services only for working with a specific entity. These services are only responsible for working with this entity and nothing more, such as:

<img src="https://github.com/BodiaBybliv/ChatMe/blob/development/docs/images/services folder.png" width="250" height="150">

Let's consider on the example of GroupService:
It contains only methods for working with a group such as: create a group, join a group, leave a group, add a new member to the group.

<img src="https://github.com/BodiaBybliv/ChatMe/blob/development/docs/images/GroupService example.png" width="490" height="300">

We have implemented the **Open-closed Principle** on the example of sending a letter to the post office. We have created an interface IEmailSender, which describes only one method of sending a letter. The interface was implemented in the EmailSenderService service.

<img src="https://github.com/BodiaBybliv/ChatMe/blob/development/docs/images/IEmailSender example.png" width="510" height="100">

If you need to change the logic of sending a letter, we will not need to change this service, but only add a new one, which will be inherited from the same interface.

<img src="https://github.com/BodiaBybliv/ChatMe/blob/development/docs/images/EmailSenderHelper example.png" width="580" height="250">

**Interface Segregation Principle** is also implemented. We have created interfaces for each service, which describe only the necessary methods for the operation of these services. All other methods have been rendered in other interfaces.

<img src="https://github.com/BodiaBybliv/ChatMe/blob/development/docs/images/interfaces folder.png" width="280" height="150">

In order to implement **Dependency Inversion Principle**, we used the built-in functionality of ASP.Net Core - Dependency Injection Container. In the startup of the project, we described which interfaces are implemented by which services, and we use only interfaces to work in project components.

<img src="https://github.com/BodiaBybliv/ChatMe/blob/development/docs/images/AddServices example.png" width="500" height="400">

We use them in controllers:

<img src="https://github.com/BodiaBybliv/ChatMe/blob/development/docs/images/ConversationController example.png" width="550" height="330">