The case is used to label each branch in a switch statement.

## case Java Keyword Examples

```java
package com.javaguides.corejava.keywords;

public class CaseKeywordExample {
    public static void main(final String[] args) {
        final int i = 3;
        switch (i) {
            case 1:
                System.out.println("The number is 1.");
                break;
            case 2:
                System.out.println("The number is 2.");
                break;
            case 3:
                System.out.println("The number is 3."); // this line will print
                break;
            case 4:
                System.out.println("The number is 4.");
                break;
            case 5:
                System.out.println("The number is 5.");
                break;
            default:
                System.out.println("The number is not 1, 2, 3, 4, or 5.");
        }
    }
}
```
Output:
```
The number is 3.
```
