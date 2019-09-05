Names: Strategy, Policy

What it is Why we need it When to use it

# Problem

Your service is quite complex, and to make it worst, you have to be prepared
to execute that service in several ways. Depending to a context or policy.
You therefore decide to wrap this changing part. 
You implement an interface for the algorithm, that is used by you **Service** class 

In this way your **Service** class implementation does not have to be changed, 
but you can change the special algorithm, and that can be implemented differently 
even later on regarding to input policies, strategies.

In the **Service** class or **Driver** class that encapsulate the algorithm is called the **Context** or **Strategy**.
Maybe you can choose to implement the **Service** class to receive the context in the constructor.


Maybe you can implement the **Service** class to have a fix, unchangeable Context,
or you can implement a **setContext** function.

# Examples
* export files in different format: xml json html text ...
* compress, encode, check input files with different algorithm ... 
* plot or display a graph with different format (piechart, barchart, ...)

# Structure

[Strategy Pattern UML Structure (in wikipedia)](https://en.wikipedia.org/wiki/Strategy_pattern#Structure)

Patten structure does not include the function that can change policy or strategy of the object.
See the **Context** class in the picture.

***

### todo

I still want to collect real world example how to customize stream methods 
(Example: filter, map, flatMap, distinct, sorted, peek, limit, skip)
in java 8.