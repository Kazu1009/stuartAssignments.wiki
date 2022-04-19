Welcome to the stuartAssignments wiki!

First of all I thank you for your time reviewing my code. To run this application please read [Readme.MD](https://github.com/Kazu1009/stuartAssignments/blob/main/Readme.md) file.

Coding this API I remebered why TDD is a big YES as even a small project like this has it's bugs that can be avoided if we write tests before coding :^)

One thing I wish I had more time for is all the DB related stuff, instead of directly quering my local database I should have used Sequelize, same time adding constrains to the initdb.sql file. Another important point is to better validate data coming from the user with mappers instead of directly using it to call my services.

A different approach I could have taken is to use an Event driven architecture where REST calls only trigger some event producers and the different app modules (in this case Couriers and Packages) consumes them to update the affected courier/package. This could help if we need to switch to a microservice architecture easier to scale when processing multiple calls.  

The last main improves I could add to the tool is an authentication middleware to avoid processing calls coming from unauthorized Clients, and add a /info endpoint to list the available calls of the API. Regarding the comments I tried to use self explanatory Classes, attributes and methods but some comments to inrease SonarQube comment density :^P

Regarding the output schema for this API I whould suggest to add an "expand" flag to indicate if we want to retrieve nested objects as an Id or the full JSON object, here's an example:

  - We call GET /packages with no expand flags. Result is:
```json{
    "id": 1,
    "size": 10,
    "assignedcourier": 911,
    "origin": "abc",
    "destination": "xyz"
}
```

  - We call GET /packages with expand flags = [assignedCourier]. Result should be:
```json{
    "id": 1,
    "size": 10,
    "assignedcourier": {
                       "id": 911,
                       "max_capacity": 20
                        },
    "origin": "abc",
    "destination": "xyz"
}
```
This will allow us to have multiple level of granularity in our responces so we always send the data the client requests instead of static responses.


One question I have is why in the part 2 of the main goal the Dispatcher is expected to use -X **GET** http://localhost:3000/couriers/lookup instead of a **POST** call as we are sending **"capacity_required"** as payload.

Thank you again for your time,

Abdel


