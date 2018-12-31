The final keyword in java is used to restrict the user. The final keyword can be used with variable, method, and class.

The final keyword may be applied to a variable, indicating the value of the final variable can not be changed (It will be constant).

The final keyword may be applied to a class, indicating the class may not be extended (subclassed).

The final keyword may be applied to a method, indicating the method may not be overridden in any subclass

A final variable that have no value it is called blank final variable or uninitialized final variable. It can be initialized in the constructor only. The blank final variable can be static also which will be initialized in the static block only.

Let's discuss usage of a final keyword with respect to variable, method, and class.

## Java final variable
If you make any variable as final, you cannot change the value of a final variable(It will be constant).

### Example of final variable
The below diagram demonstrates that the final variable name can't be reassigned which will result in compile time error.

diagram here

## Java final method

The final keyword may be applied to a method, indicating the method may not be overridden in any subclass.

### Java final method example
The below diagram demonstrates that the final method can't be overridden which will result in compile time error.

diagram here


## Java final class

The final keyword may be applied to a class, indicating the class may not be extended (subclassed).

### Java final class example
The below diagram demonstrates that the final class can't be extended which will result in compile time error.

diagram here

## What is blank or uninitialized final variable?
A final variable that is not initialized at the time of declaration is known an as a blank final variable.

If you want to create a variable that is initialized at the time of creating an object and once initialized may not be changed, it is useful. For example PAN CARD number of an employee.

It can be initialized only in the constructor.

Example of blank final variable
```java
class Student{  
    int id;  
    String name;  
    final String PAN_CARD_NUMBER;  
...  
}  
```
Note that the final PAN_CARD_NUMBER variable not initialized. We can initlialize blank final variable only in constructor.
