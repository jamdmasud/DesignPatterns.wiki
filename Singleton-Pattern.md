
## Definition:
 * A pattern that ensure that a class has only one instance and has access throughout  the application. 

## Description:
* A singleton (e.g. Database) class has  following property and method to design singleton.
    * Has a default constructor is encapsulated with private keyword.
    * A private property is responsible for creating and maintaining uniqueness. 
    * A public property defines an Instance operation that lets clients access its unique instance. Instance is a class   operation. 
    
## Advantages of singleton pattern
* It can be also inherit from other classes.
* It can be lazy loaded.
* It has Static Initialization.
* It can be extended into a factory pattern.
* It help to It hide dependencies.
* It provides a single point if access to a particular instance, so it is easy to maintain.

## Disadvantages of singleton pattern:
* More to difficult to unit test as it has global access.
* Implementation in parallel programming as it has limitation to access in multi-threaded system.  
 
