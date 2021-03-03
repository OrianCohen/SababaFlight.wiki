# Welcome to the Flight Management program wiki!

***

This project help to flight agency to manage better flights and orders from customers 
Each agent can search for flight, book a flight, modify or delete flights.

***

I used a different Design Pattern to implement this project:
> [Design Pattern models](SababaFlight/src/model/)
***

_**MVC**_
> VIEW -> MODEL -> CONTROLLER -< DATA (JSON/DB)


_**Adapter**_
> Connecting between teo incompatible interfaces that otherwise cannot be connected directly.
An adapter wraps an existing class with a new inteface so that it becomes compatible with the client's interface.
-> Class FlightCurrencyAdapterImpl implements FlightCurrencyAdapter - will take the flight price and convert it from USD to ILS.
-> Class OrderCurrencyAdapterImpl implements OrderCurrencyAdapter - will take the total costs and convert it from USD to ILS


_**Singeltons**_
> Singelton restricts the instantiation of a class and ensures that only one instance of the class exists.
Useful when excatly one object is needed to coordinate actions across the system.
[Singelton Implementation](https://github.com/OrianCohen/SababaFlight/blob/master/src/model/singletons/Singleton.java)