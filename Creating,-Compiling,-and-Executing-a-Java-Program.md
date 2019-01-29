In this article, we will learn how to create a simple Java program and then we will compile it and finally, we will execute the compiled program.

Basically, we save a Java program in a .java file and compile it into a .class file. The .class file is executed by the Java Virtual Machine.

You can use any text editor or IDE to create and edit a Java source-code file. In this article, I demonstrate how to create, compile, and run Java programs from a command window.

Let's use command window and open a text editor such as Notepad to create the Java source-code file Welcome.java.

## Welcome.java
```java
public class Welcome {
    public static void main(String[] args) {
        System.out.println("Welcome to Java!");
   }
}
```
A Java compiler translates a Java source file into a Java bytecode file. The following command compiles Welcome.java:
```
javac Welcome.java
```
If there aren’t any syntax errors, the compiler generates a bytecode file with a .class extension. Thus, this command generates a file named Welcome.class.

To execute a Java program is to run the program’s bytecode. You can execute the bytecode on any platform with a JVM, which is an interpreter. It translates the individual instructions in the bytecode into the target machine language code one at a time rather than the whole program as a single unit. Each step is executed immediately after it is translated.

The following command runs the bytecode:
```java
java Welcome
```

The output of the above program displays the message “Welcome to Java!”

## Java program-development process
The Java program-development process consists of repeatedly creating/modifying the source code, compiling, and executing programs.

diagram here

## Summary

Step1: Java source code is translated into bytecode. 

Step 2: Java bytecode can be executed on any computer with a Java Virtual Machine.