In this quick article, we will discuss how to create, compile and run a Java hello world program.

In this article, we write our first application! The following instructions are for users of Windows Vista, Windows 7, and Windows 8. Instructions.

## Prerequisites

To write your first program, you'll need:

* The Java SE Development Kit 8 (JDK 8)

You can download the Windows version now. (Make sure you download the JDK, not the JRE.) Consult the installation instructions.

* A text editor

In this example, we'll use Notepad, a simple editor included with the Windows platforms. You can easily adapt these instructions if you use a different text editor.

These two items are all you'll need to write your first application.

## Creating Your First Application
Your first application, HelloWorldApp, will simply display the greeting "Hello world!". Let's follow below three steps to create, compile and run this HelloWorldApp program: 

1. Create a source file

A source file contains code, written in the Java programming language, that you and other programmers can understand. You can use any text editor to create and edit source files.

2. Compile the source file into a .class file

The Java programming language compiler (javac) takes your source file and translates its text into instructions that the Java virtual machine can understand. The instructions contained within this file are known as bytecodes.

3. Run the program

The Java application launcher tool (java) uses the Java virtual machine to run your application.

### 1. Create a Source File
Let's first, start editor. You can launch the Notepad editor from the Start menu by selecting Programs > Accessories > Notepad. In a new document, type in the following code:
```java
/**
 * The HelloWorldApp class implements an application that
 * simply prints "Hello World!" to standard output.
 */
class HelloWorldApp {
    public static void main(String[] args) {
        System.out.println("Hello World!"); // Display the string.
    }
}
```
diagram here

Before saving file, let's create a directory named myapplication C drive. Now save the code in a file with the name HelloWorldApp.java. To do this in Notepad, first choose the File > Save As menu item. Then, in the Save As dialog box:

diagram here

Let's see what is the meaning of class, public, static, void, main, String[], System.out.println().

* class keyword is used to declare a class in java.
* public keyword is an access modifier which represents visibility. It means it is visible to all.
* static is a keyword. If we declare any method as static, it is known as the static method. The core advantage of the static method is that there is no need to create an object to invoke the static method. The main method is executed by the JVM, so it doesn't require to create an object to invoke the main method. So it saves memory.
* void is the return type of the method. It means it doesn't return any value.
* main represents the starting point of the program.
* String[] args is used for command line argument. We will learn it later.
* System.out.println() is used print statement. We will learn about the internal working of System.out.println statement later.

## 2. Compile the Source File into a .class File
To compile your source file, change your current directory to the directory where your file is located. For example, if your source directory is myapplication on the C drive, type the following command at the prompt and press Enter:
```
cd C:\myapplication
```
Now the prompt should change to C:\myapplication>.

Now you are ready to compile. At the prompt, type the following command and press Enter.
```
javac HelloWorldApp.java
```
Now that you have a HelloWorldApp.class file, you can run your program.

### 3. Run the Program
In the same directory, enter the following command at the prompt:
```
java HelloWorldApp
```
You should see the following on your screen:
```
C:\myapplication>java -cp . HelloWorldApp
Hello World!
```
C:\myapplication>

Congratulations! Your program works!