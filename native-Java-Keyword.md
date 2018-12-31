## Key points about native Java Keyword
1. The native keyword may be applied to a method to indicate that the method is implemented in a language other than Java.
2. The native keyword is used to declare a method which is implemented in platform-dependent code such as C or C++. When a method is marked as native, it cannot have a body and must ends with a semicolon instead.
3. The Java Native Interface (JNI)specification governs rules and guidelines for implementing native methods, such as data type conversion between Java and the native application.

## native Java Keyword Example
The following example shows a class with a method declared as native:

### 1. Main.java
Let's create a Java Main.java class:
```java
public class Main {
    public native int square(int i);
    public static void main(String[] args) {
        System.loadLibrary("Main");
        System.out.println(new Main().square(2));
    }
}
```
### 2. Main.c:
Let's create sample code in C languange.
```
#include <jni.h>
#include "Main.h"

JNIEXPORT jint JNICALL Java_Main_square(
    JNIEnv *env, jobject obj, jint i) {
  return i * i;
}
```
### 3. Compile and run:
```
sudo apt-get install build-essential openjdk-7-jdk
export JAVA_HOME='/usr/lib/jvm/java-7-openjdk-amd64'
javac Main.java
javah -jni Main
gcc -shared -fpic -o libMain.so -I${JAVA_HOME}/include \
  -I${JAVA_HOME}/include/linux Main.c
java -Djava.library.path=. Main
```
Output:
```
4
```
## References
https://stackoverflow.com/questions/6101311/what-is-the-native-keyword-in-java-for