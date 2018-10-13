In this quick article, we will look into Switch case statement, which is used when we have a number of options (or choices) and we may need to perform a different task for each choice.

## Java Switch Case Statement with Examples
The switch statement is Java’s multiway branch statement. It provides an easy way to dispatch execution to different parts of your code based on the value of an expression. As such, it often provides a better alternative than a large series of if-else-if statements. 

### Syntex
Here is the general form of a switch statement:
```java
switch (expression) {
    case value1:
        // statement sequence
        break;
    case value2:
        // statement sequence
        break;
        .
        .
        .
        case valueN:
            // statement sequence
            break;
    default:
        // default statement sequence
}
```
For versions of Java prior to JDK 7, expression must be of type byte, short, int, char, or an enumeration.
Beginning with JDK 7, expression can also be of type String. Each value specified in the case statements must be a unique
constant expression (such as a literal value). Duplicate case values are not allowed. The type of each value must be compatible with the type of expression.

The switch statement works like this: The value of the expression is compared with each of the values in the case statements. If a match is found, the code sequence following that case statement is executed. If none of the constants matches the value of the expression, then the default statement is executed. However, the default statement is optional. If no case matches and no default is present, then no further action is taken.

The break statement is used inside the switch to terminate a statement sequence. When a break statement is encountered, execution branches to the first line of code that follows the entire switch statement. This has the effect of “jumping out” of the switch.

### Switch Case Simple Example
```java
package net.javaguides.corejava.controlstatements.switchcluase;

public class SampleSwitch {
    public static void main(String args[]) {
        for (int i = 0; i < 6; i++)
            switch (i) {
                case 0:
                    System.out.println(i + " is zero.");
                    break;
                case 1:
                    System.out.println(i + " is one.");
                    break;
                case 2:
                    System.out.println(i + " is two.");
                    break;
                case 3:
                    System.out.println(i + " is three.");
                    break;
                default:
                    System.out.println(i + " greater than 3.");
            }
    }
}
```
Output:
```
0 is zero.
1 is one.
2 is two.
3 is three.
4 greater than 3.
5 greater than 3.
```
As you can see, each time through the loop, the statements associated with the case constant that matches i are executed. All others are bypassed. After i is greater than 3, no case statements match, so the default statement is executed.

### Switch Case Statement with Break (break statements are optional)
The break statement is optional. If you omit the break, execution will continue on into the next case. It is sometimes desirable to have multiple cases without break statements between them.
```java
package net.javaguides.corejava.controlstatements.switchcluase;

public class MissingBreak {
    public static void main(String args[]) {
        for (int i = 0; i < 12; i++)
            switch (i) {
                case 0:
                case 1:
                case 2:
                case 3:
                case 4:
                    System.out.println("i is less than 5");
                    break;
                case 5:
                case 6:
                case 7:
                case 8:
                case 9:
                    System.out.println("i is less than 10");
                    break;
                default:
                    System.out.println("i is 10 or more");
            }
    }
}
```
Output:
```
i is less than 5
i is less than 5
i is less than 5
i is less than 5
i is less than 5
i is less than 10
i is less than 10
i is less than 10
i is less than 10
i is less than 10
i is 10 or more
i is 10 or more
```
As you can see, execution falls through each case until a break statement (or the end of the switch) is reached.
### Java Switch Statement with String
Beginning with JDK 7, we can use a string to control a switch statement.
Below example demonstrates use a string to control a switch statement.
```java
package net.javaguides.corejava.controlstatements.switchcluase;

public class StringsSwitch {
    public static void main(String args[]) {
        String str = "two";
        switch (str) {
            case "one":
                System.out.println("one");
                break;
            case "two":
                System.out.println("two");
                break;
            case "three":
                System.out.println("three");
                break;
            default:
                System.out.println("no match");
                break;
        }
    }
}
```
Output:
```
two
```
### Java Switch Statement with Enum
In real-time projects, enums are frequently used with switch case statement. For example:
```java
package net.javaguides.corejava.controlstatements.switchcluase;

public class EnumInSwitchStatement {

    public static void main(String[] args) {
        System.out.println(enumInSwitch(Days.SUNDAY));
    }

    enum Days {
        SUNDAY,
        MONDAY,
        TUESDAY,
        WEDNESDAY,
        THURSDAY,
        FRIDAY,
        SATURDAY;
    }

    public static String enumInSwitch(Days day) {
        switch (day) {
            case SUNDAY:
                return "Its Sunday!!";
            case MONDAY:
                return "Its Monday";
            case TUESDAY:
                return "Its Tuesday";
            case WEDNESDAY:
                return "Its Wednesday";
            default:
                return "Rest of the week....";
        }
    }
}
```
Output:
```
Its Sunday!!
```

