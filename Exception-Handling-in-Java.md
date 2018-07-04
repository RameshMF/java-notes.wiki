<article class="markdown-body entry-content" itemprop="text"><h1><a id="user-content-exception-handling-in-java" class="anchor" aria-hidden="true" href="#exception-handling-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Exception Handling in Java</h1>
<p>Exception is an event that disrupts the normal flow of the program. It is an object which is thrown at runtime. The exception handling in java is one of the powerful mechanism to handle the runtime errors so that normal flow of the application can be maintained.</p>
<ul>
<li>An Error "indicates serious problems that a reasonable application should not try to catch."</li>
<li>An Exception "indicates conditions that a reasonable application might want to catch."</li>
</ul>
<h2><a id="user-content-hierarchy-of-the-throwable-class-" class="anchor" aria-hidden="true" href="#hierarchy-of-the-throwable-class-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Hierarchy of the Throwable Class :</h2>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/34899994-64c3ea52-f822-11e7-866e-71d232a40546.png"><img src="https://user-images.githubusercontent.com/2780145/34899994-64c3ea52-f822-11e7-866e-71d232a40546.png" alt="Throwable Hierarchy" style="max-width:100%;"></a></p>
<h2><a id="user-content-types-of-exceptions-" class="anchor" aria-hidden="true" href="#types-of-exceptions-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Types of Exceptions :</h2>
<p><strong>1. Checked Exception -</strong> A checked exception is an exception that occurs at the compile time, these are also called as compile time exceptions. These exceptions cannot simply be ignored at the time of compilation, the programmer should take care of (handle) these exceptions. e.g. IOException, SQLException, ClassNotFoundException, CloneNotSupported, etc. Checked exceptions are checked at compile-time.</p>
<p><strong>2. Unchecked Exception -</strong> An unchecked exception is an exception that occurs at the time of execution. These are also called as Runtime Exceptions. These include programming bugs, such as logic errors or improper use of an API. e.g. ArithmeticException, NullPointerException, ArrayIndexOutOfBoundsException etc. Unchecked exceptions are not checked at compile-time rather they are checked at runtime.</p>
<p><strong>3. Error -</strong> These are not exceptions at all, but problems that arise beyond the control of the user or the programmer. Errors are typically ignored in your code because you can rarely do anything about an error. Suppose, if a stack overflow occurs, an error will arise. e.g. OutOfMemoryError, VirtualMachineError, AssertionError etc.</p>
<h2><a id="user-content-exception-example-situations-" class="anchor" aria-hidden="true" href="#exception-example-situations-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Exception Example Situations :</h2>
<p><strong>ArithmeticException</strong></p>
<pre><code>int a=50/0;//ArithmeticException```

**NullPointerException**
```String s=null;  
System.out.println(s.length());//NullPointerException
</code></pre>
<p><strong>NumberFormatException</strong></p>
<pre lang="String"><code>int i=Integer.parseInt(s);//NumberFormatException  
</code></pre>
<p><strong>ArrayIndexOutOfBoundsException</strong></p>
<pre lang="int"><code>a[10]=50; //ArrayIndexOutOfBoundsException  
</code></pre>
<h2><a id="user-content-java-exception-handling-keywords-" class="anchor" aria-hidden="true" href="#java-exception-handling-keywords-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Java Exception Handling Keywords :</h2>
<p><strong>1. try -</strong> Java try block is used to enclose the code that might throw an exception. It must be used within the method. Java try block must be followed by either catch or finally block.</p>
<p><strong>2. catch -</strong> Java catch block is used to handle the Exception. It must be used after the try block only. You can use multiple catch block with a single try.</p>
<p><strong>3. finally -</strong> Java finally block is a block that is used to execute important code such as closing connection, stream etc. Java finally block is always executed whether exception is handled or not. Java finally block follows try or catch block.</p>
<p><strong>4. throw -</strong> Java throw keyword is used to explicitly throw an exception. We can throw either checked or uncheked exception in java by throw keyword. The throw keyword is mainly used to throw custom exception.</p>
<p><strong>5. throws -</strong> Java throws keyword is used to declare an exception. It gives an information to the programmer that there may occur an exception so it is better for the programmer to provide the exception handling code.</p>
<p><strong>NOTE :</strong> Exception Handling is mainly used to handle the checked exceptions. If there occurs any unchecked exception such as NullPointerException, it is programmers fault that he is not performing check up before the code being used.</p>
<h2><a id="user-content-jvms-default-exception-handler" class="anchor" aria-hidden="true" href="#jvms-default-exception-handler"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>JVM's Default Exception Handler</h2>
<p>The JVM firstly checks whether the exception is handled or not. If exception is not handled, JVM provides a default exception handler that performs the following tasks:</p>
<ul>
<li>Prints out exception description.</li>
<li>Prints the stack trace (Hierarchy of methods where the exception occurred).</li>
<li>Causes the program to terminate.</li>
</ul>
<p>But if exception is handled by the application programmer, normal flow of the application is maintained i.e. rest of the code is executed.</p>
<h2><a id="user-content-using-multiple-catch-blocks" class="anchor" aria-hidden="true" href="#using-multiple-catch-blocks"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Using Multiple catch blocks</h2>
<ul>
<li>
<p>If the superclass method declares an exception, subclass overridden method can declare same, subclass exception or no exception but cannot declare parent exception.</p>
</li>
<li>
<p>All catch blocks must be ordered from most specific to most general i.e. catch for ArithmeticException must come before catch for Exception.</p>
</li>
</ul>
<h2><a id="user-content-using-finally-block" class="anchor" aria-hidden="true" href="#using-finally-block"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Using finally block</h2>
<ul>
<li>
<p>If you don't handle exception, before terminating the program, JVM executes finally block(if any).</p>
</li>
<li>
<p>For each try block there can be zero or more catch blocks, but only one finally block.</p>
</li>
<li>
<p>The finally block will not be executed if program exits(either by calling System.exit() or by causing a fatal error that causes the process to abort).</p>
</li>
</ul>
<h2><a id="user-content-execution-propagation" class="anchor" aria-hidden="true" href="#execution-propagation"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Execution Propagation</h2>
<p>An exception is first thrown from the top of the stack and if it is not caught, it drops down the call stack to the previous method,If not caught there, the exception again drops down to the previous method, and so on until they are caught or until they reach the very bottom of the call stack.This is called exception propagation.</p>
<ul>
<li>
<p>By default Unchecked Exceptions are forwarded in calling chain (propagated).</p>
</li>
<li>
<p>By default, Checked Exceptions are not forwarded in calling chain (propagated).</p>
</li>
</ul>
<h2><a id="user-content-using-throws-keyword" class="anchor" aria-hidden="true" href="#using-throws-keyword"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Using throws keyword</h2>
<p><em>Only <strong>Checked exception</strong> should be declared</em>, because <strong>Unchecked Exception</strong> are under your control (so correct your code) And <strong>Errors</strong> are beyond your control.</p>
<p><strong>Advantage :</strong> By using throws keyword Checked Exception can be propagated (forwarded in call stack). It provides information to the caller of the method about the exception.</p>
<p>If you are calling a method that declares an exception, you must either caught or declare the exception.</p>
<ol>
<li>You caught the exception i.e. handle the exception using try/catch.</li>
</ol>
<ul>
<li>the code will be executed fine whether exception occurs during the program or not.</li>
</ul>
<ol start="2">
<li>You declare the exception i.e. specifying throws with the method.</li>
</ol>
<ul>
<li>if exception does not occur, the code will be executed fine.</li>
<li>if exception occures, an exception will be thrown at runtime because throws does not handle the exception.</li>
</ul>
<p>You can rethrow and exception by throwing same exception in catch block.</p>
<h2><a id="user-content-java-throw-vs-throws-keywords" class="anchor" aria-hidden="true" href="#java-throw-vs-throws-keywords"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Java throw vs throws Keywords</h2>
<table>
<tbody><tr><th>No.</th><th>throw</th><th>throws</th></tr>
<tr><td>1)</td><td>Java throw keyword is used to explicitly throw an exception.</td><td>Java throws keyword is used to declare an exception.</td></tr>
<tr><td>2)</td><td>Checked exception cannot be propagated using throw only.</td><td>Checked exception can be propagated with throws.</td></tr>
<tr><td>3)</td><td>Throw is followed by an instance.</td><td>Throws is followed by class.</td></tr>
<tr><td>4)</td><td>Throw is used within the method.</td><td>Throws is used with the method signature.</td></tr>
<tr><td>5)</td><td>You cannot throw multiple exceptions.</td><td>You can declare multiple exceptions e.g.<br> public void method()throws IOException,SQLException.</td></tr>
</tbody></table>
<h2><a id="user-content-java-final-vs-finally-vs-finalize" class="anchor" aria-hidden="true" href="#java-final-vs-finally-vs-finalize"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Java final vs finally vs finalize</h2>
<table>
<tbody><tr><th>No.</th><th>final</th><th>finally</th><th>finalize</th></tr>
<tr><td>1)</td><td>Final is used to apply restrictions on class, method and variable. Final class can't be inherited, final method can't be overridden and final variable value can't be changed.</td><td>Finally is used to place important code, it will be executed whether exception is handled or not.</td><td>Finalize is used to perform clean up processing just before object is garbage collected. </td></tr>
<tr><td>2)</td><td>Final is a keyword.</td><td>Finally is a block.</td><td>Finalize is a method.</td></tr>
</tbody></table>
<h2><a id="user-content-exception-handling-with-method-overriding-" class="anchor" aria-hidden="true" href="#exception-handling-with-method-overriding-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Exception Handling with Method Overriding :</h2>
<ul>
<li>
<p>If the superclass method does not declare an exception, subclass overridden method cannot declare the checked exception but it can declare unchecked exception.</p>
</li>
<li>
<p>If the superclass method declares an exception, subclass overridden method can declare same, subclass exception or no exception but cannot declare parent exception.</p>
</li>
</ul>
<h2><a id="user-content-java-custom-exception-" class="anchor" aria-hidden="true" href="#java-custom-exception-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Java Custom Exception :</h2>
<p>If you are creating your own Exception that is known as custom exception or user-defined exception. Java custom exceptions are used to customize the exception according to user need.</p>
<p>By the help of custom exception, you can have your own exception and message.</p>
</article>