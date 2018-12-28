The Java instanceof keyword is used to test whether the object is an instance of the specified type (class or subclass or interface).

Syntex:
```java
obj instanceOf Object 
```
The left side is the instance and right side is the Class name. Java instanceof operator returns a boolean result.

The instanceof in Java is also known as type comparison operator because it compares the instance with type. It returns either true or false. If we apply the instanceof operator with any variable that has a null value, it returns false.

## instanceof Java Keyword Example
```java
package com.javaguides.corejava.keywords.instanceofkeyword;

import java.util.Arrays;
import java.util.Collection;
import java.util.List;

public class InstanceOfKeyword {

    public static void main(String[] args) {
        Operations addOperation = new AddOperation();
        Operations subOperation = new SubOperation();
        Operations mulOperation = new MultiplyOperation();
        Operations divOperation = new AddOperation();

        System.out.println(addOperation instanceof Operations);
        System.out.println(subOperation instanceof Operations);
        System.out.println(mulOperation instanceof Operations);
        System.out.println(divOperation instanceof Operations);

        System.out.println(addOperation instanceof Object);

        System.out.println(new AddOperation() instanceof Operations);

    }
}


interface Operations {
    public int doOperation(int num1, int num2);
}

class AddOperation implements Operations {

    @Override
    public int doOperation(int num1, int num2) {
        return (num1 + num2);
    }
}

class SubOperation implements Operations {

    @Override
    public int doOperation(int num1, int num2) {
        return (num1 - num2);
    }
}

class MultiplyOperation implements Operations {

    @Override
    public int doOperation(int num1, int num2) {
        return (num1 * num2);
    }
}

class DivisionOperation implements Operations {

    @Override
    public int doOperation(int num1, int num2) {
        return (num1 / num2);
    }
}
```
Note that instanceof keyword with above class objects, we will see following results:
```
System.out.println(addOperation instanceof Operations); // true
System.out.println(subOperation instanceof Operations); // true
System.out.println(mulOperation instanceof Operations); // true
System.out.println(divOperation instanceof Operations); // true

System.out.println(addOperation instanceof Object); // true

System.out.println(new AddOperation() instanceof Operations); // true
```
## Java instanceof with array
Java array are also Object, but instanceof operator works differently when it’s used with an array. For example:
```java
// Java instanceof with array

        int[] intArray = {
            1,
            2,
            3,
            4,
            5
        };
        System.out.println(intArray instanceof Object);
```
Output:
```
true
```
But if we try something like below:

```java

        String[] strArray = {
            "ABC",
            "XYZ"
        };
        System.out.println(strArray instanceof String);
```
Then we get a compile-time error as Incompatible conditional operand types String[] and String. However, below the use of instanceof operator works fine.

```java

        String[] strArray = {
            "ABC",
            "XYZ"
        };
        System.out.println(strArray instanceof String[]);
```
## Java instanceof keyword with Collection example
```java
 // Java instanceof with array
 List < String > list = Arrays.asList("ABC", "XYZ");
 System.out.println(list instanceof Collection);
```
Output:
```
true
```


https://www.javatpoint.com/downcasting-with-instanceof-operator