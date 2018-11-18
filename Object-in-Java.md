## How to Declare, Create and Initialize an Object in Java
A class is a blueprint for Object, you can create an object from a class. Let's take Demo class and try to create Java object for it.

Let's create a simple Student Class which has name and college fields. Let's write a program to create declare, create and initialize a Student object in Java.
```java
package net.javaguides.corejava.oops;

public class Student {
    private String name;
    private String college;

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

    public static void main(String[] args) {

        Student student = new Student("Ramesh", "BVB");
        Student student2 = new Student("Prakash", "GEC");
        Student student3 = new Student("Pramod", "IIT");
    }
}
```
From above program,
```java
Student student = new Student("Ramesh", "BVB");
Student student2 = new Student("Prakash", "GEC");
Student student3 = new Student("Pramod", "IIT");
```
Each of these statements has three parts (discussed in detail below):

Declaration: The code Student student declarations that associate a variable name with an object type.
Instantiation: The new keyword is a Java operator that creates the object.
Initialization: The new operator is followed by a call to a constructor, which initializes the new object.

### Declaring a Variable to Refer to an Object
General syntax:
```java
type name;
```
This notifies the compiler that you will use a name to refer to data whose type is a type. With a primitive variable, this declaration also reserves the proper amount of memory for the variable.

From the above program, we can declare variables to refer to an object as:
```java
Student student;
Student student2;
Student student3;
```

### Instantiating a Class
The new operator instantiates a class by allocating memory for a new object and returning a reference to that memory. The new operator also invokes the object constructor.

For example:
```java
Student student = new Student("Ramesh", "BVB");
Student student2 = new Student("Prakash", "GEC");
Student student3 = new Student("Pramod", "IIT");
```
Note that we have used new keyword to create Student objects.

### Initializing an Object
The new keyword is followed by a call to a constructor, which initializes the new object.
For example:
```java
Student student = new Student("Ramesh", "BVB");
Student student2 = new Student("Prakash", "GEC");
Student student3 = new Student("Pramod", "IIT");
```
From above code will call below constructor in Student class.
```java
public class Student {
	private String name;
	private String college;

	public Student(String name, String college) {
		super();
		this.name = name;
		this.college = college;
	}
}
```
## Different Ways to Create an Object in Java ?

## 1. Using a new keyword
This is the most popular way of creating an object in java which we have discussed above, almost every Java Developer knows this methodology.
```java
package net.javaguides.corejava.oops;

public class Student {
    private String name;
    private String college;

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

    public static void main(String[] args) {

        Student student = new Student("Ramesh", "BVB");
        Student student2 = new Student("Prakash", "GEC");
        Student student3 = new Student("Pramod", "IIT");
    }
}
```
From above code, we are creating Student object using new keyword:
```java
Student student = new Student("Ramesh", "BVB");
Student student2 = new Student("Prakash", "GEC");
Student student3 = new Student("Pramod", "IIT");
```
## 2. Using class.forName()
Class.forName() will load the class dynamically and it indirectly will give you  “Class class” object. Once the class is loaded we will be using newInstance() method to create the object dynamically.

Let's create a Java object for the Student class here:
```java
package net.javaguides.corejava.oops;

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

    public static void main(String[] args) {
        try {

            String className = "net.javaguides.corejava.oops.Student";
            Class clasz = Class.forName(className);
            Student student = (Student) clasz.newInstance();
            System.out.println(student.getName());
            System.out.println(student.getCollege());

        } catch (InstantiationException | IllegalAccessException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
```
Output:
```
Ramesh
ABC
```
The forName() method returns the Class object associated with the class or interface with the given string name.
```java
Class clasz = Class.forName(className);
```
newInstance() method creates a new instance of the class represented by this Class object.
```java
Student student = (Student) clasz.newInstance();
System.out.println(student);
```
## 3. Using ClassLoader and newInstance() Method
This is almost similar to that of the above one (class.forName) which load a class dynamically, here we will be using ClassLoader to load the class dynamically.

```java
package net.javaguides.corejava.oops;

public class Student {
    private String name;
    private String college;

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

    private static Student getInstance() {
        try {

            ClassLoader classLoader = Student.class.getClassLoader();
            Student student = (Student) classLoader.loadClass("net.javaguides.corejava.oops.Student").newInstance();
            System.out.println(student);
            return student;
        } catch (InstantiationException | IllegalAccessException | ClassNotFoundException e) {
            e.printStackTrace();
        }
        return null;
    }

    public static void main(String[] args) {
        System.out.println(getInstance());
    }
}
```
The below line get the ClassLoader type of object of Test class.
```java
ClassLoader classLoader = Student.class.getClassLoader();
```
The ClassLoader class has a method loadClass() which loads the class and on top of it we will call the newInstance() method which creates and return the object of an Object type, hence it is typecasted to Test type

```java
Student student = (Student)classLoader.loadClass("net.javaguides.corejava.oops.Student").newInstance();
```
## 4. Using Object Deserialization
In this approach, we will be using Serializable interface in java which is a marker interface(method with no body) for serializing a Java Student Object s1 into a text file (sample.txt) and using object deserialization we will be reading and assigning it to a new Student object s2.

```java
package net.javaguides.corejava.oops;

import java.io.Serializable;

public class Student implements Serializable{
	private String name;
	private String college;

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
```java
package net.javaguides.corejava.oops;

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;

public class StudentDemo {
    public static void main(String[] args) {
        // Path to store the Serialized object
        String filePath = "sample.txt";
        Student s1 = new Student("Ramesh", "ABC");
        try {
            FileOutputStream fileOutputStream = new FileOutputStream(filePath);
            ObjectOutputStream outputStream = new ObjectOutputStream(fileOutputStream);
            outputStream.writeObject(s1);
            outputStream.flush();
            outputStream.close();

            FileInputStream fileInputStream = new FileInputStream(filePath);
            ObjectInputStream inputStream = new ObjectInputStream(fileInputStream);
            Student s2 = (Student) inputStream.readObject();

            inputStream.close();

            System.out.println(s2.getName());
            System.out.println(s2.getCollege());
        } catch (Exception ee) {
            ee.printStackTrace();
        }
    }
}
```
Output:
```
Ramesh
ABC
```
## 5. Using Object Cloning – clone() method
The clone() method is used to create a copy of an existing object, in order to the clone() method the corresponding class should have implemented a Cloneable interface which is again a Marker Interface. In this approach we will be creating an object for Student class “student” and using clone() method we will be cloning it to “student2” object

```java
package net.javaguides.corejava.oops;

import java.io.Serializable;

public class Student implements Cloneable {
    private String name;
    private String college;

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

    public static void main(String args[]) {
        Student student1 = new Student("Ramesh", "ABC");
        try {
            Student student2 = (Student) student1.clone();
            System.out.println(student2.getName());
            System.out.println(student2.getCollege());
        } catch (CloneNotSupportedException e) {
            e.printStackTrace();
        }
    }
}
```
Output:
```
Ramesh
ABC
```