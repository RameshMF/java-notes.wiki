In this article, we will discuss the for-each version of the for loop with examples.

Beginning with JDK 5, the second form of for was defined that implements a “for-each” style loop. Enhanced for loop is useful when you want to iterate Array/Collections, it is easy to write and understand.
## Syntax
```java
for(type itr-var : collection) statement-block
```
Here, type specifies the type and itr-var specifies the name of an iteration variable that will receive the elements from a collection, one at a time, from beginning to end.

Here is an entire program that demonstrates the for-each version:
```java
package net.javaguides.corejava.controlstatements.loops;

public class ForEachExample {
    public static void main(String args[]) {
        int nums[] = {
            1,
            2,
            3,
            4,
            5,
            6,
            7,
            8,
            9,
            10
        };
        int sum = 0;
        // use for-each style for to display and sum the values
        for (int x: nums) {
            System.out.println("Value is: " + x);
            sum += x;
        }
        System.out.println("Summation: " + sum);
    }
}
```
Output:
```
Value is: 1
Value is: 2
Value is: 3
Value is: 4
Value is: 5
Value is: 6
Value is: 7
Value is: 8
Value is: 9
Value is: 10
Summation: 55
```
## for-each Loop with Break
It is possible to terminate the loop early by using a break statement.For example, this program sums only the first five elements of nums:
```java
package net.javaguides.corejava.controlstatements.loops;

public class ForEachWithBreak {
    public static void main(String args[]) {
        int sum = 0;
        int nums[] = {
            1,
            2,
            3,
            4,
            5,
            6,
            7,
            8,
            9,
            10
        };
        // use for to display and sum the values
        for (int x: nums) {
            System.out.println("Value is: " + x);
            sum += x;
            if (x == 5)
                break; // stop the loop when 5 is obtained
        }
        System.out.println("Summation of first 5 elements: " + sum);
    }
}
```
Output:
```
Value is: 1
Value is: 2
Value is: 3
Value is: 4
Value is: 5
Summation of first 5 elements: 15
```
## for-each Loop is Essentially Read-Only
There is one important point to understand about the for-each style loop. Its iteration variable is “read-only” as it relates to the underlying array. An assignment to the iteration variable has no effect on the underlying array. In other words, we can’t change the contents of the array by assigning the iteration variable a new value. 

For example, consider this program:
```java
package net.javaguides.corejava.controlstatements.loops;

public class ForEachNoChange {
    public static void main(String args[]) {
        int nums[] = {
            1,
            2,
            3,
            4,
            5,
            6,
            7,
            8,
            9,
            10
        };
        for (int x: nums) {
            System.out.print(x + " ");
            x = x * 10; // no effect on nums
        }
        System.out.println();
        for (int x: nums)
            System.out.print(x + " ");
        System.out.println();
    }
}
```
Note that the first for loop increases the value of the iteration variable by a factor of 10. However, this assignment has no effect on the underlying array nums, as the second for loop illustrates.
## for-each - Iterating Over Multidimensional Arrays
The enhanced version of the for also works on multidimensional arrays. The following program uses the for-each style for a two-dimensional array:
```java
package net.javaguides.corejava.controlstatements.loops;

public class ForEachMultidimensionalArrays {
    public static void main(String args[]) {
        int sum = 0;
        int nums[][] = new int[3][5];
        // give nums some values
        for (int i = 0; i < 3; i++)
            for (int j = 0; j < 5; j++)
                nums[i][j] = (i + 1) * (j + 1);
        // use for-each for to display and sum the values
        for (int x[]: nums) {
            for (int y: x) {
                System.out.println("Value is: " + y);
                sum += y;
            }
        }
        System.out.println("Summation: " + sum);
    }
}
```
Output:
```
Value is: 1
Value is: 2
Value is: 3
Value is: 4
Value is: 5
Value is: 2
Value is: 4
Value is: 6
Value is: 8
Value is: 10
Value is: 3
Value is: 6
Value is: 9
Value is: 12
Value is: 15
Summation: 90
```
## Search an Array Using for-each Style Example
The following program uses a for loop to search an unsorted array for a value. It stops if the value is found.
```java
package net.javaguides.corejava.controlstatements.loops;

public class ForEachSearchArray {
    public static void main(String args[]) {
        int nums[] = {
            6,
            8,
            3,
            7,
            5,
            6,
            1,
            4
        };
        int val = 5;
        boolean found = false;
        // use for-each style for to search nums for val
        for (int x: nums) {
            if (x == val) {
                found = true;
                break;
            }
        }
        if (found)
            System.out.println("Value found!");
    }
}
```
Output:
```
Value found!
```
The for-each style for is an excellent choice in this application because searching an unsorted array involves examining each element in a sequence.