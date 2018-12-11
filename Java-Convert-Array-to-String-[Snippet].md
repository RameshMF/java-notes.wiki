In this quick article, we’re going to look at different ways to convert an array of strings or integers to a string.

## Using Arrays.toString() method
Arrays.toString() returns a string with the content of the input array. The new string created is a comma-delimited list of the array’s elements, surrounded with square brackets (“[]”):
```java
// Using Arrays.toString()
    public static String convertArrayToString(String[] strArray) {
        return Arrays.toString(strArray);
    }
```
Output:
```
[one, two, three]
```
## Using StringBuilder.append() method
Let's use StringBuilder.append() method to convert from Array to String:
```java
 // using StringBuilder.append()
    public static String convertArrayToStringMethod(String[] strArray) {
        StringBuilder stringBuilder = new StringBuilder();
        for (int i = 0; i < strArray.length; i++) {
            stringBuilder.append(strArray[i]);
        }
        return stringBuilder.toString();
    }
```
Output:
```
onetwothree
```
## Using Java Streams API
Java 8 and above offers the String.join() method that produces a new string by joining elements and separating them with the specified delimiter, in our case just empty string:
```java
 // Using Stream API
    public static String convertArrayToStringUsingStreamAPI(String[] strArray) {
        String joinedString = String.join(" ", strArray);
        return joinedString;
    }
```
Output:
```
one two three
```
## Using Collectors.joining() method from the Java Streams AP
```java
 // Using Stream API and Collectors
    public static String convertArrayToStringUsingCollectors(String[] strArray) {
        String joinedString = Arrays.stream(strArray)
            .collect(Collectors.joining());

        return joinedString;
    }
```
Output:
```
onetwothree
```
## Complete Example
```java
package corejava;

import java.util.Arrays;
import java.util.stream.Collectors;

public class ArrayToStringConvertExample {
    public static void main(String[] args) {
        String[] strArray = {
            "one",
            "two",
            "three"
        };
        System.out.println(convertArrayToString(strArray));
        System.out.println(convertArrayToStringMethod(strArray));
        System.out.println(convertArrayToStringUsingStreamAPI(strArray));
        System.out.println(convertArrayToStringUsingCollectors(strArray));

        // convert string to array
        String[] strArray1 = "javaguides".split(" ");
    }

    // Using Arrays.toString()
    public static String convertArrayToString(String[] strArray) {
        return Arrays.toString(strArray);
    }

    // using StringBuilder.append()
    public static String convertArrayToStringMethod(String[] strArray) {
        StringBuilder stringBuilder = new StringBuilder();
        for (int i = 0; i < strArray.length; i++) {
            stringBuilder.append(strArray[i]);
        }
        return stringBuilder.toString();
    }

    // Using Stream API
    public static String convertArrayToStringUsingStreamAPI(String[] strArray) {
        String joinedString = String.join(" ", strArray);
        return joinedString;
    }

    // Using Stream API and Collectors
    public static String convertArrayToStringUsingCollectors(String[] strArray) {
        String joinedString = Arrays.stream(strArray)
            .collect(Collectors.joining());

        return joinedString;
    }
}
```
Output:
```
[one, two, three]
onetwothree
one two three
onetwothree
```