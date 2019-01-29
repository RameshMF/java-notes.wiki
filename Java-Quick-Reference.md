## Console Input
```java
Scanner input = new Scanner(System.in);
int intValue = input.nextInt();
long longValue = input.nextLong();
double doubleValue = input.nextDouble();
float floatValue = input.nextFloat();
String string = input.next();
String line = input.nextLine();
```
## Console Output
```java
System.out.println(anyValue);
```
## Conditional Expression
```java
boolean-expression ? expression1 : expression2
y = (x > 0) ? 1 : -1
System.out.println(number % 2 == 0 ?  "number is even" : "number is odd");
```
## Primitive Data Types
```java
byte 8 bits
short 16 bits
int 32 bits
long 64 bits
float 32 bits
double 64 bits
char 16 bits
boolean true/false
```
## Arithmetic Operators
```
+ addition
- subtraction
* multiplication
/ division
% remainder
++var preincrement
--var predecrement
var++ postincrement
var-- postdecrement
```

## Assignment Operators
```
= assignment
+= addition assignment
-= subtraction assignment
*= multiplication assignment
/= division assignment
%= remainder assignment 
```
## Relational Operators
```
< less than
<= less than or equal to
> greater than
>= greater than or equal to
== equal to
!= not equal
```
## Logical Operators
```
&& short circuit AND
|| short circuit OR
! NOT
^ exclusive OR 
```

## if Statements
```java
if (condition) {
 statements;
}
```
```java
if (condition) {
 statements;
}
else {
 statements;
}
```
```java
if (condition1) {
 statements;
}
else if (condition2) {
 statements;
}
else {
 statements;
}
```
## switch Statements
```
switch (intExpression) {
    case value1:
        statements;
        break;
        ...
    case valuen:
        statements;
        break;
    default:
        statements;
}
```
## loop Statements
```java
while (condition) {
    statements;
}

do {
    statements;
} while (condition);

for (init; condition; adjustment) {
    statements;
}
```
## Frequently Used Static Constants/Methods
```java
Math.PI
Math.random()
Math.pow(a, b)
Math.abs(a)
Math.max(a, b)
Math.min(a, b)
Math.sqrt(a)
Math.sin(radians)
Math.asin(a)
Math.toRadians(degrees)
Math.toDegress(radians)
System.currentTimeMillis()
Integer.parseInt(string)
Integer.parseInt(string, radix)
Double.parseDouble(string)
Arrays.sort(type[] list)
Arrays.binarySearch(type[] list, type key)
```
## Arrays
### Array/Length/Initializer
```java
 int[] list = new int[10];
 list.length;
 int[] list = {1, 2, 3, 4};
```
### Multidimensional Array/Length/Initializer
```java
 int[][] list = new int[10][10];
 list.length;
 list[0].length;
 int[][] list = {{1, 2}, {3, 4}};
```
### Ragged Array
```java
 int[][] m = {{1, 2, 3, 4},{1, 2, 3}, {1, 2}, {1}};
```
## Text File Output
```java
 PrintWriter output =
     new PrintWriter(filename);
 output.print(...);
 output.println(...);
 output.printf(...);
```
## Text File Input
```java
 Scanner input = new Scanner(new File(filename));
```
## File Class
```java
File file = new File(filename);
file.exists()
file.renameTo(File)
file.delete()
```
## Object Class
```java
Object o = new Object();
o.toString();
o.equals(o1);
```

33 Comparable Interface
```
c.compareTo(Comparable)
c is a Comparable object
```

## String Class
```java
String s = "Welcome";
String s = new String(char[]);
int length = s.length();
char ch = s.charAt(index);
int d = s.compareTo(s1);
boolean b = s.equals(s1);
boolean b = s.startsWith(s1);
boolean b = s.endsWith(s1);
boolean b = s.contains(s1);
String s1 = s.trim();
String s1 = s.toUpperCase();
String s1 = s.toLowerCase();
int index = s.indexOf(ch);
int index = s.lastIndexOf(ch);
String s1 = s.substring(ch);
String s1 = s.substring(i,j);
char[] chs = s.toCharArray();
boolean b = s.matches(regex);
String s1 = s.replaceAll(regex,repl);
String[] tokens = s.split(regex);
```
## ArrayList Class
```
ArrayList<E> list = new ArrayList<>();
list.add(object);
list.add(index, object);
list.clear();
Object o = list.get(index);
boolean b = list.isEmpty();
boolean b = list.contains(object);
int i = list.size();
list.remove(index);
list.set(index, object);
int i = list.indexOf(object);
int i = list.lastIndexOf(object);
```
## printf Method
```java
System.out.printf("%b %c %d %f %e %s", true, 'A', 45, 45.5, 45.5, "Welcome");
System.out.printf("%-5d %10.2f %10.2e %8s",45, 45.5, 45.5, "Welcome");
```