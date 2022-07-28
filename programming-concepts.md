## When to throw runTime Exception and when to throw CheckedException
https://stackoverflow.com/questions/27538706/when-to-throw-runtime-exception
they signal programming problems that can be fixed only by changing code, as opposed to changing the environment in which the program runs.
hen you detect an error with the way your class or method is used, throw a runtime exception.

Generally, there are two categories of situations when you need to throw a runtime exception:

Passing invalid parameter values - This is the most common cause of runtime 
exceptions. Most parameter validation exceptions should be runtime exceptions. Java provides several subclasses to signal these specific problems.
Calling methods in a wrong sequence - This is another common cause. When certain methods cannot be called until a class finishes initialisation or some other preparatory steps, calls at the wrong time should cause runtime exceptions.

## Concurrency
##### How volatile keyword works 
https://www.baeldung.com/java-volatile
#### How internally atomicInteger is implemented
#### How internally synchronised keyword works
#### Explain Semaphore and Mutex usecase with example
https://www.baeldung.com/java-mutex
## Functional Programming
#### What is functional programming and what are benefits of it ?

## Kafka 
#### How to handle message ordering and duplicate message in Kafka



