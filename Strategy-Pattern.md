Names: Strategy, Policy

What it is Why we need it When to use it

# Problem

Your service class can be implemented in many ways , using 
special algorithm that can be implemented differently 
regarding to input policies, strategies.

In the **Service** class or **Driver** class that encapsulate the algorithm is called the Context.
Maybe you can choose to implement the **Service** class to receive the context in the constructor.
Maybe you can implement the **Service** class to have a fix, unchangeable Context,
or you can implement a **setContext** function.
