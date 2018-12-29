The package keyword specifies the Java package in which the classes declared in a Java source file reside


A package is a namespace that organizes a set of related classes and interfaces. Conceptually you can think of packages as being similar to different folders on your computer. 

The package statement defines a namespace in which classes are stored. If you omit the package statement, the class names are put into the default package, which has no name.

This is the general form of the package statement:
```java
package pkg;
```
Here, pkg is the name of the package. For example, the following statement creates a package called MyPackage:
```java
package MyPackage;
```
We can create a hierarchy of packages. To do so, simply separate each package name from the one above it by use of a period. The general form of a multileveled package statement is shown here:
```java
package pkg1[.pkg2[.pkg3]];
```
## package Java Keyword Examples
In below example, we are using package keyword to refer different packages inside Demo class.
```java
package java.lang;
package java.util;

public class Demo {
 // code goes here
}
```

Recommended reading: http://www.javaguides.net/2018/09/packages-in-java-with-examples.html