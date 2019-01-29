To read a string from the console, invoke the next() method on a Scanner object. For example, the following code reads three strings from the keyboard:
```java
import java.util.Scanner;

/**
 * @author Ramesh Fadatare
 *
 */
public class JavaDemo {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter three words separated by spaces: ");
        String s1 = input.next();
        String s2 = input.next();
        String s3 = input.next();
        System.out.println("s1 is " + s1);
        System.out.println("s2 is " + s2);
        System.out.println("s3 is " + s3);
        input.close();
    }
}
```
Output:
```
Enter three words separated by spaces: Java programming language
s1 is Java
s2 is programming
s3 is language
```
The next() method reads a string that ends with a whitespace character. You can use the nextLine() method to read an entire line of text. The nextLine() method reads a string that ends with the Enter key pressed. For example, the following statements read a line of text:
```java
import java.util.Scanner;

/**
 * @author Ramesh Fadatare
 *
 */
public class JavaDemo {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.println("Enter a line: ");
        String s = input.nextLine();
        System.out.println("The line entered is " + s);
        input.close();
    }
}
```
Output:
```
Enter a line: 
Java programming language
The line entered is Java programming language
```
