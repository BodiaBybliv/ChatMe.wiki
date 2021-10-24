## Architecture
This application consists of three levels:

**Data Access Layer**

* entities classes
* data context

**Business Logic Layer**

* business logic classes for every entity
* generic repository to work with entities

**Presentation Layer**

* user-friendly interface
* login/register pages
* profile page
* chat page

![](https://github.com/BodiaBybliv/ChatMe/blob/development/docs/images/structure-3levels.png)
## Technologies

The main role of the presentation layer is to display the UI and to respond to user interactions. We are going to use **Angular Framework** for it.

**MS SQL** is used as a main source of data to store. To access database, we will use **Entity Framework Core** with code first approach. Code first approach offers most control over the final appearance of the application code and the resulting database.

Authentication will be done using **JWT tokens**. We are going to have refresh token as well in order to secure user data in case the token is stolen.

To send messages we will use **SignalR**. It is an open-source library that enables server-side code to push content to clients instantly.

## Roles use case diagram
![](https://github.com/BodiaBybliv/ChatMe/blob/development/docs/images/structure-roles-use-case.png)