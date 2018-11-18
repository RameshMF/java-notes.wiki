In this article, we will learn how to create Class in Java with examples. A Class can be defined as a template/blueprint for creating objects which define its state and behavior.

## What is Class?
A class is a group of objects which have common properties. It is a template or blueprint from which objects are created. In short, a class is the specification or template of an object.

Let’s look at an example of a class and analyze its various parts in a below diagram. This example declares the class
Circle, which has the member-variables x, y, and radius of type Integer and the two member-methods, area()
and fillColor().

Diagram here

Let's demonstrate how to create Class in Java with example. Here is a Student class:
```java
package net.javaguides.corejava.oops;

import java.lang.reflect.Constructor;
import java.lang.reflect.InvocationTargetException;

public class Student {
    private String name = "Ramesh";
    private String college = "ABC";

    public Student() {
        super();
    }

    public Student(String name, String college) {
        super();
        this.name = name;
        this.college = college;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getCollege() {
        return college;
    }

    public void setCollege(String college) {
        this.college = college;
    }
}
```
## Declaring Classes
You've seen classes defined in the following way:
```java
class MyClass {
    // field, constructor, and 
    // method declarations
}
```
This is a class declaration. The class body (the area between the braces) contains all the code that provides for the life cycle of the objects created from the class: constructors for initializing new objects, declarations for the fields that provide the state of the class and its objects, and methods to implement the behavior of the class and its objects.

A Class can extend another class or implement an interface like:
```java
class MyClass extends MySuperClass implements YourInterface {
    // field, constructor, and
    // method declarations
}
```
means that MyClass is a subclass of MySuperClass and that it implements the YourInterface interface.

In general, class declarations can include these components, in order:

1. Modifiers such as public, private, and a number of others that you will encounter later.
1. The class name, with the initial letter capitalized by convention.
1. The name of the class's parent (superclass), if any, preceded by the keyword extends. A class can only extend (subclass) one parent.
1. A comma-separated list of interfaces implemented by the class, if any, preceded by the keyword implements. A class can implement more than one interface.
1. The class body, surrounded by braces, {}.


## Declaring Member Variables
There are several kinds of variables:

* Member variables in a class—these are called fields.
* Variables in a method or block of code—these are called local variables.
* Variables in method declarations—these are called parameters.

The Bicycle class uses the following lines of code to define its fields:
```
public class Bicycle {
        
    private int cadence;
    private int gear;
    private int speed;
}
```