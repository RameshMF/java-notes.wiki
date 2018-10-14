In this article, we will discuss Java access modifiers - public, private, protected & default, which are used to control the visibility of a field, method, class, and constructor.

Access modifiers determine the level of visibility (and therefore access) for a Java entity (a class, method, or field).
Access modifiers enable us to enforce effective encapsulation. If all member variables of a class can be accessed from anywhere, then there is no point putting these variables in a class and no purpose in encapsulating data and methods together in a class.

Java supports four types of access modifiers:
1. Private
2. Default (no access modifier specified)
3. Protected
4. public
## 1. Private
A private class member cannot be accessed from outside the class; only members of the same class can access these private members.

* Class cannot be a private except inner classes because inner classes are nothing but again members of outer class. So members of a class (field, method, constructor and inner class) can be private but not the class itself.

* We can’t create subclasses to that class which has only private constructors.

Below diagram demonstrates the usage of private access modifier and it's visibility:

diagram here

## 2. Default (no access modifier specified)
When we do not mention any access modifier, it is called default access modifier. The scope of this modifier is limited to the package only. This means that if we have a class with the default access modifier in a package, only those classes that are in this package can access this class. No other class outside this package can access this class. Similarly, if we have a default method or data member in a class, it would not be visible in the class of another package.

Below diagram demonstrates the example of default access modifier and it's visibility:

diagram here

## 3. Protected
If a class or its members are declared as protected are only accessible by the classes of the same package and the subclasses present in any package. You can also say that the protected access modifier is similar to default access modifier with one exception that it has visibility in subclasses.

Classes cannot be declared protected. This access modifier is generally used in a parent-child relationship.

Below diagram demonstrates the example of protected access modifier and it's visibility:

diagram here

## 4. Public 
If a class or its members are declared as public, they can be accessed from any other class regardless of the package boundary. It is comparable to a public place in the real world, such as a company cafeteria that all employees can use irrespective of their department.

Below example demonstrates the usage of public access modifier and it's visibility. Please refer the comments are self-descriptive:

```java
class ClassA {
    public String clazzName;

    public ClassA() {

    }

    public ClassA(String clazzName) {
        this.clazzName = clazzName;
    }

    public String getName() {

        System.out.println(clazzName); // public field can be used anywhere
        InnerClass innerClass = new InnerClass(); //public Inner Class can be used anywhere.
        return this.clazzName;
    }

    public class InnerClass {

    }
}

class ClassB extends ClassA {
    void test() {

        System.out.println(clazzName); //public field can be inherited to any sub class

        ClassA classA = new ClassA();

        System.out.println(classA.clazzName); //public field can be used anywhere

        classA.getName(); //public method can be used anywhere

        ClassA.InnerClass b = new ClassA.InnerClass(); //public Inner Class can be used anywhere.
    }
}

// below class is a different package
class ClassD extends ClassA {
    void methodOfClassD() {
        System.out.println(clazzName); // public field can be inherited to any sub class

        ClassA a = new ClassA();
        System.out.println(a.clazzName); // Public field can be used anywhere
        a.getName(); // Public method can be used anywhere
        ClassA.InnerClass innerClass = new ClassA.InnerClass(); // Public inner class can be used anywhere
    }
}
```
The below diagram shows summarization of above concepts:

diagram here