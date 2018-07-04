<article class="markdown-body entry-content" itemprop="text"><h1><a id="user-content-few-things-to-remember" class="anchor" aria-hidden="true" href="#few-things-to-remember"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Few Things to Remember</h1>
<h2><a id="user-content-definitions-tips--rules-related-to-java-oops" class="anchor" aria-hidden="true" href="#definitions-tips--rules-related-to-java-oops"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Definitions, Tips &amp; Rules related to Java OOPS</h2>
<h3><a id="user-content-class--constructor" class="anchor" aria-hidden="true" href="#class--constructor"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Class &amp; Constructor</h3>
<ul>
<li><em>A class in Java can contain: fields, methods, constructors, blocks, nested class and interface.</em></li>
<li><em>Object is an instance of a class.</em></li>
<li><em>Constructor in java is a special type of method that is used to initialize the object.</em></li>
<li><em>If there is no constructor in a class, compiler automatically creates a default constructor.</em></li>
<li><em>There is no copy constructor in java. But, we can copy the values of one object to another like copy constructor in C++.</em></li>
<li><em>A constructor can perform other tasks instead of initialization like object creation, starting a thread, calling method etc.</em></li>
<li><em>You can perform any operation in the constructor as you perform in the method.</em></li>
</ul>
<h3><a id="user-content-static-keyword" class="anchor" aria-hidden="true" href="#static-keyword"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>static Keyword</h3>
<ul>
<li><em>The static can be: variable (class variable), method (class method), block &amp; nested class.</em></li>
<li><em>Java static property is shared to all objects.</em></li>
<li><em>A static method belongs to the class rather than object of a class.</em></li>
<li><em>A static method can be invoked without the need for creating an instance of a class.</em>*</li>
<li><em>A static method can access static data member and can change the value of it.</em></li>
<li><em>The static method can not use non static data member or call non-static method directly.</em></li>
<li><em>this and super cannot be used in static context.</em></li>
<li><em>The main method is static because object is not required to call static method if it were non-static method, jvm create object first then call main() method that will lead the problem of extra memory allocation.</em></li>
<li><em>A static block is used to initialize the static data member. It is executed before main method at the time of classloading.</em></li>
</ul>
<h3><a id="user-content-this-keyword" class="anchor" aria-hidden="true" href="#this-keyword"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>this Keyword</h3>
<ul>
<li><em>In Java, this is a reference variable that refers to the current object.</em></li>
<li><em>Call to this() must be the first statement in constructor.</em></li>
<li><em>this can be used to: refer current class instance variable, invoke current class method and constructor.</em></li>
<li><em>this canpassed as an argument in the method and constructor call.</em></li>
<li><em>this can be used to return the current class instance from the method.</em></li>
<li><em>It is better approach to use meaningful names for variables. So we use same name for instance variables and parameters in real time, and always use this keyword.</em></li>
</ul>
<h3><a id="user-content-inheritance" class="anchor" aria-hidden="true" href="#inheritance"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Inheritance</h3>
<ul>
<li><em>Inheritance (IS-A) is a mechanism in which one object acquires all the properties and behaviors of parent object.</em></li>
<li><em>The extends keyword indicates that you are making a new class that derives from an existing class.</em></li>
<li><em>Multiple inheritance is not supported in Java through class. We can use Interface to perform it.</em></li>
<li><em>To reduce the complexity and simplify the language, multiple inheritance is not supported in java.</em></li>
<li><em>If a class have an entity reference, it is known as Aggregation (HAS-A relationship).</em></li>
<li><em>Inheritance should be used only if the relationship is-a is maintained throughout the lifetime of the objects involved; otherwise, aggregation is the best choice.</em></li>
</ul>
<h3><a id="user-content-method-overloading" class="anchor" aria-hidden="true" href="#method-overloading"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Method Overloading</h3>
<ul>
<li><em>If a class has multiple methods having same name but different in parameters, it is known as Method Overloading.</em></li>
<li><em>There are two ways to overload the method in java : by changing number of arguments, by changing the data type.</em></li>
<li><em>In Java, Method Overloading is not possible by changing the return type of the method only because of ambiguity.</em></li>
<li><em>Compile Time Error is better than Run Time Error. So, java compiler renders compiler time error if you declare the same method having same parameters.</em></li>
<li><em>We can also overload Java main() method, but JVM calls main() method which receives string array as arguments only.</em></li>
<li><em>One type is promoted to another implicitly if no matching datatype is found. eg. byte can be promoted to short, int, etc.</em></li>
<li><em>If there are no matching type arguments method, and each method promotes similar number of arguments, there will be ambiguity.</em></li>
<li><em>One type is not de-promoted implicitly for example double cannot be depromoted to any type implicitly.</em></li>
</ul>
<h3><a id="user-content-method-overriding" class="anchor" aria-hidden="true" href="#method-overriding"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Method Overriding</h3>
<ul>
<li><em>If subclass (child class) has the same method as declared in the parent class, it is known as method overriding.</em></li>
<li><em>Method must have same name and parameters as in the parent class for overriding.</em></li>
<li><em>Method overriding is used to provide specific implementation of a method that is already provided by its super class. Also used for runtime polymorphism.</em></li>
<li><em>We cannot override static method (not also main method) because static method is bound with class whereas instance method is bound with object. Static belongs to class area and instance belongs to heap area.</em></li>
<li><em>Method Overriding with Access Modifier: if you are overriding a method, overridden method (i.e. declared in subclass) must not be more restrictive.</em></li>
<li><em>Covariant Return Type: It is possible to override method by changing the return type if subclass overrides any method whose return type is Non-Primitive but it changes its return type to subclass type.</em></li>
</ul>
<h3><a id="user-content-super-keyword" class="anchor" aria-hidden="true" href="#super-keyword"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>super Keyword</h3>
<ul>
<li><em>The super keyword is a reference variable which is used to refer immediate parent class object.</em></li>
<li><em>super can be used to refer immediate parent class instance variable or invoke immediate parent class method and constructor.</em></li>
<li><em>super() is added in each class constructor automatically by compiler if there is no super() or this().</em></li>
</ul>
<h3><a id="user-content-instance-initializer-block" class="anchor" aria-hidden="true" href="#instance-initializer-block"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Instance initializer block</h3>
<ul>
<li><em>Instance Initializer block is used to initialize the instance data member.</em></li>
<li><em>It is created when instance of the class is created.</em></li>
<li><em>It runs each time when object of the class is created.</em></li>
<li><em>It is invoked after the parent class constructor is invoked (i.e. after super() constructor call).</em></li>
<li><em>The instance Initializer block comes in the order in which they appear.</em></li>
</ul>
<h3><a id="user-content-final-keyword" class="anchor" aria-hidden="true" href="#final-keyword"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>final Keyword</h3>
<ul>
<li><em>The final keyword in java is used to restrict the user.</em></li>
<li><em>You cannot change the value of final variable(It will be constant).</em></li>
<li><em>If you make any  as , You cannot override a final method.</em></li>
<li><em>If you make any class as final, you cannot extend it.</em></li>
<li><em>Final method is inherited but you cannot override it.</em></li>
<li><em>A final variable that is not initialized at the time of declaration is known as blank final variable.</em></li>
<li><em>We can initialize a blank final variable only in constructor.</em></li>
<li><em>A static final variable that is not initialized at the time of declaration is known as static blank final variable. It can be initialized only in static block.</em></li>
<li><em>If you declare any parameter as final, you cannot change the value of it.</em></li>
<li><em>A constructor cannot be declared final because it is never inherited.</em></li>
</ul>
<h3><a id="user-content-runtime-polymorphism" class="anchor" aria-hidden="true" href="#runtime-polymorphism"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Runtime Polymorphism</h3>
<ul>
<li><em>Polymorphism is a concept by which we can perform a single action by different ways.</em></li>
<li><em>There are two types of polymorphism in java: compile time polymorphism and runtime polymorphism.</em></li>
<li><em>We can perform polymorphism in java by method overloading and method overriding.</em></li>
<li><em>If you overload static method in java, it is the example of compile time polymorphism.</em></li>
<li><em>In Runtime polymorphism (Dynamic Method Dispatch), an overridden method is resolved at runtime rather than compile-time.</em></li>
<li><em>When reference variable of Parent class refers to the object of Child class, it is known as upcasting.</em></li>
<li><em>Method is overridden not the datamembers, so runtime polymorphism can't be achieved by data members.</em></li>
<li><em>Connecting a method call to the method body is known as binding.</em></li>
<li><em>There are two types of binding : Static binding (early binding) and Dynamic binding (late binding).</em></li>
</ul>
<h3><a id="user-content-instanceof-keyword" class="anchor" aria-hidden="true" href="#instanceof-keyword"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>instanceof Keyword</h3>
<ul>
<li><em>instanceof operator is used to test whether the object is an instance of the specified type (class/subclass/interface).</em></li>
<li><em>When Subclass type refers to the object of Parent class, it is known as downcasting.</em></li>
<li><em>If we perform downcasting directly, there is compile error.</em></li>
<li><em>If we perform downcasting by typecasting, ClassCastException is thrown at runtime.</em></li>
<li><em>If we use instanceof operator, downcasting is possible!</em></li>
</ul>
<h3><a id="user-content-abstract-class" class="anchor" aria-hidden="true" href="#abstract-class"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Abstract Class</h3>
<ul>
<li><em>A class that is declared as abstract (keyword) is abstract class. It can have abstract and non-abstract methods.</em></li>
<li><em>Abstraction is a process of hiding the implementation details and showing only functionality to the user.</em></li>
<li><em>There are two ways to achieve abstraction in java : Abstract class (0 to 100%) and Interface (100%).</em></li>
<li><em>A method that is declared as abstract and does not have implementation is abstract method.</em></li>
<li><em>Any method with a body is non-abstract method.</em></li>
<li><em>An abstract class can have data member, abstract method, method body, constructor and even main() method.</em></li>
<li><em>If there is any abstract method in a class, that class must be abstract.</em></li>
<li><em>If extending any abstract class that have abstract method, we must either provide the implementation of the method or make this class abstract.</em></li>
<li><em>Abstract class can also be used to provide some implementation of an interface. Then, the end user extending thtis abstract class is free to skip implementing that method while overriding all the methods of the interface.</em></li>
</ul>
<h3><a id="user-content-interface" class="anchor" aria-hidden="true" href="#interface"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Interface</h3>
<ul>
<li><em>An interface in java is a blueprint of a class. It has static constants and abstract methods.</em></li>
<li><em>Since Java 8, we can have method body in interface. But we need to make it default or static method.</em></li>
<li><em>The interface is a mechanism to achieve abstraction. It represents IS-A relationship.</em></li>
<li><em>By using interface, we can support multiple inheritance.</em></li>
<li><em>It can be also used to achieve loose coupling (coupling is degree of direct knowledge that one element has of another).</em></li>
<li><em>The Java compiler adds public &amp; abstract before the interface method. Adds public, static &amp; final before data members.</em></li>
<li><em>A class extends another class, an interface extends another interface but a class implements an interface.</em></li>
<li><em>Multiple inheritance is not supported by class because of ambiguity. But, supported by interface because there is no ambiguity as implementation is provided by the implementation class.</em></li>
<li><em>An interface with no member is called marker/tagged interface. For example: Serializable, Cloneable, Remote etc.</em></li>
<li><em>Marker interface are used to provide essential information to JVM, so that JVM may perform some useful operation.</em></li>
<li><em>An interface can have another interface i.e. known as nested interface.</em></li>
</ul>
<h3><a id="user-content-package" class="anchor" aria-hidden="true" href="#package"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Package</h3>
<ul>
<li><em>A java package is a group of similar types of classes, interfaces and sub-packages.</em></li>
<li><em>Java package is used to categorize the classes and interfaces, provides access protection and removes naming collision.</em></li>
<li><em>The package keyword is used to create a package. Package inside the package is called the subpackage.</em></li>
<li><em>If you import a package (package.</em> ), subpackages will not be imported.*</li>
<li><em>To import subpackage, use import package.classname.</em></li>
<li><em>Use fully qualified name to access only the declared class of a package.</em></li>
<li><em>Sequence of the program must be package then import then class.</em></li>
<li><em>The standard of defining package is domain.company.package. eg - com.oracle.database</em></li>
<li><em>There can be only one public class in a java source file and it must be saved by the public class name.</em></li>
</ul>
<h3><a id="user-content-access-modifiers" class="anchor" aria-hidden="true" href="#access-modifiers"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Access Modifiers</h3>
<ul>
<li><em>There are two types of modifiers in java: access modifiers and non-access modifiers.</em></li>
<li><em>There are 4 types of java access modifiers: private, default, protected &amp; public.</em></li>
<li><em>There are many non-access modifiers such as static, abstract, synchronized, native, volatile, transient etc.</em></li>
<li><em>The private access modifier is accessible only within class.</em></li>
<li><em>If you make any class constructor private, you cannot create the instance of that class from outside the class.</em></li>
<li><em>If we don't use any modifier, it is treated as default. Default modifier is accessible only within package.</em></li>
<li><em>A Class cannot be private or protected except nested class.</em></li>
<li><em>The protected access modifier is accessible within package and outside the package but through inheritance only.</em></li>
<li><em>The public access modifier is accessible everywhere. It has the widest scope among all other modifiers.</em></li>
<li><em>If you are overriding any method, overridden method (i.e. declared in subclass) must not be more restrictive.</em></li>
</ul>
<h3><a id="user-content-encapsulation" class="anchor" aria-hidden="true" href="#encapsulation"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Encapsulation</h3>
<ul>
<li><em>Encapsulation is a process of wrapping code and data together into a single unit.</em></li>
<li><em>To create a fully encapsulated class, make all data members of the class private, &amp; use setter/getter methods to access data.</em></li>
<li><em>By providing only setter or getter method, you can make the class read-only or write-only.</em></li>
</ul>
<h3><a id="user-content-miscellaneous" class="anchor" aria-hidden="true" href="#miscellaneous"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Miscellaneous</h3>
<ul>
<li><em>The Object class is the parent class of all the classes in java by default.</em></li>
<li><em>The Cloneable interface must be implemented by the class if we want to create a clone of an object.</em></li>
<li><em>Wrapper class is used to convert primitive into object and object into primitive.</em></li>
<li><em>Autoboxing and unboxing feature converts primitive into object and object into primitive automatically.</em></li>
<li><em>There is only call by value in java, not call by reference.</em></li>
<li><em>A method in java that calls itself is called recursive method.</em></li>
</ul>
</article>