In this article, we’ll talk about the default annotations available in the JDK. In this article, we will explore annotations from the java.lang package.

Annotations are Java types that are preceded by an “@” symbol.

Java has had annotations ever since the 1.5 release. Since then, they’ve shaped the way we’ve designed our applications.

Spring and Hibernate are great examples of frameworks that rely heavily on annotations to enable various design techniques.

Basically, an annotation assigns extra metadata to the source code it’s bound to. By adding an annotation to a method, interface, class, or field, we can:

* Inform the compiler about warnings and errors
* Manipulate source code at compilation time
* Modify or examine behavior at runtime

## Java Built-in Annotations from java.lang Package
Now that we’ve reviewed the basics, let’s take a look at some annotations that ship with core Java. First, there are several that inform compilation:

1. Override - Indicates that a method declaration is intended to override a method declaration in a supertype.
1. Deprecated - A program element annotated @Deprecated is one that programmers are discouraged from using, typically because it is dangerous, or because a better alternative exists.
1. FunctionalInterface - An informative annotation type used to indicate that an interface type declaration is intended to be a functional interface as defined by the Java Language Specification.
1. SafeVarargs - A programmer assertion that the body of the annotated method or constructor does not perform potentially unsafe operations on its varargs parameter.
1. SuppressWarnings - Indicates that the named compiler warnings should be suppressed in the annotated element (and in all program elements contained in the annotated element).

These annotations generate or suppress compiler warnings and errors. Applying them consistently is often a good practice since adding them can prevent future programmer error.

## @Override
This annotation indicates that a method declaration is intended to override a method declaration in a supertype. If a method is annotated with this annotation type compilers are required to generate an error message unless at least one of the following conditions hold:
* The method does override or implement a method declared in a supertype.
* The method has a signature that is override-equivalent to that of any public method declared in Object.

Example:

Read more at https://docs.oracle.com/javase/8/docs/api/java/lang/Override.html
## @Deprecated
A program element annotated @Deprecated is one that programmers are discouraged from using, typically because it is dangerous, or because a better alternative exists. Compilers warn when a deprecated program element is used or overridden in non-deprecated code.

Example:

Read more at https://docs.oracle.com/javase/8/docs/api/java/lang/Deprecated.html

## @FunctionalInterface

An informative annotation type used to indicate that an interface type declaration is intended to be a functional interface as defined by the Java Language Specification. 

Conceptually, a functional interface has exactly one abstract method.

Note that instances of functional interfaces can be created with lambda expressions, method references, or constructor references.

Example:


Read more at https://docs.oracle.com/javase/8/docs/api/java/lang/FunctionalInterface.html

## @SafeVarargs
Java 5 introduced the concept of varargs, or a method parameter of variable length, as well as parameterized types.

Combining these can cause problems for us:
```java
public static <T> T[] unsafe(T... elements) {
    return elements; // unsafe! don't ever return a parameterized varargs array
}
 
public static <T> T[] broken(T seed) {
    T[] plant = unsafe(seed, seed, seed); // broken! This will be an Object[] no matter what T is
    return plant;
}
 
public static void plant() {
   String[] plants = broken("seed"); // ClassCastException
}
```
These problems are tricky for a compiler to confirm, and so it gives warnings whenever the two are combined, like in the case of unsafe:

```java
warning: [unchecked] Possible heap pollution from parameterized vararg type T
  public static <T> T[] unsafe(T... elements) {
```
This method, if used incorrectly, like in the case of broken, will pollute an Object[] array into the heap instead of the intended type b.

To squash this warning, we can add the @SafeVarargs annotation on final or static methods and constructors.

@SafeVarargs is like @SupressWarnings in that it allows us to declare that a particular compiler warning is a false positive. Once we ensure our actions are safe, we can add this annotation:

```java
public class Machine<T> {
    private List<T> versions = new ArrayList<>();
 
    @SafeVarargs
    public final List<T> safe(T... toAdd) {
        for (T version : toAdd) {
            versions.add(version);
        }
    }
}
```
Safe use of varargs is a tricky concept in and of itself. For more information, Josh Bloch has a great explanation in his book, Effective Java.

## @SuppressWarnings
Indicates that the named compiler warnings should be suppressed in the annotated element (and in all program elements contained in the annotated element). Note that the set of warnings suppressed in a given element is a superset of the warnings suppressed in all containing elements. For example, if you annotate a class to suppress one warning and annotate a method to suppress another, both warnings will be suppressed in the method.

Read more at https://docs.oracle.com/javase/8/docs/api/java/lang/SuppressWarnings.html

## Reference
https://docs.oracle.com/javase/8/docs/api/java/lang/package-summary.html