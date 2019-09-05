**What it is**

Till now the best definition I found is in the book: [Java  Design Patterns ](https://www.amazon.com/Java¿-Design-Patterns-James-Cooper/dp/0201485397)

"The Visitor pattern turns the tables on our object-oriented model and
creates an external class to act on data in other classes."

But do not bother further with that book since the example it has is not really useful
and fuzzy. 

**Why we need it**

Therefore see the linked [wikipedia](https://en.wikipedia.org/wiki/Visitor_pattern#Uses).


**When to use it**

A favorable problem description is in [refactoring.guru](https://refactoring.guru/design-patterns/visitor)

I do not cite them here, but instead I say it is far no trivial to see in the first time.
Yes, you are right. You must modify the visited class to prepare them for visiting.
Than why the functionality cannot be implemented in the visited classes? 

So you need to carefully consider how to implement the functionality. 
Is there any alternative? Check this conversation: [in stackoverflow](https://stackoverflow.com/questions/985960/alternative-to-the-visitor-pattern)

# Structure
[Visitor Pattern UML Structure in wikipedia](https://en.wikipedia.org/wiki/Visitor_pattern#Structure)