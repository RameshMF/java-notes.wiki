## Key points about native Java Keyword
1. The native keyword may be applied to a method to indicate that the method is implemented in a language other than Java.
2. The native keyword is used to declare a method which is implemented in platform-dependent code such as C or C++. When a method is marked as native, it cannot have a body and must ends with a semicolon instead.
3. The Java Native Interface (JNI)specification governs rules and guidelines for implementing native methods, such as data type conversion between Java and the native application.

## native Java Keyword Example
The following example shows a class with a method declared as native:

```java
public class NativeExample {
    public native void fastCopyFile(String sourceFile, String destFile);
}
```