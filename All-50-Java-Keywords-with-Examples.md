<article class="markdown-body entry-content" itemprop="text"><h1><a id="user-content-all-50-java-keywords-with-examples" class="anchor" aria-hidden="true" href="#all-50-java-keywords-with-examples"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>All 50 Java Keywords with Examples</h1>
<p>Table below lists 48 Keywords in Java; excluding the keywords goto and const because they are not used.</p>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/34911899-785e9aa8-f8f9-11e7-8970-87ebd9e02574.jpg"><img src="https://user-images.githubusercontent.com/2780145/34911899-785e9aa8-f8f9-11e7-8970-87ebd9e02574.jpg" alt="keywords-in-java" style="max-width:100%;"></a></p>
<h2><a id="user-content-1-abstract" class="anchor" aria-hidden="true" href="#1-abstract"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1) abstract</h2>
<p>abstract keyword is used to implement the abstraction in java. A method which doesn’t have method definition must be declared as abstract and the class containing it must be declared as abstract. You can’t instantiate abstract classes. Abstract methods must be implemented in the sub classes. You can’t use abstract keyword with variables and constructors. [See more]</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">abstract</span> <span class="pl-k">class</span> <span class="pl-en">AbstractClass</span>
{
    <span class="pl-k">abstract</span> <span class="pl-k">void</span> <span class="pl-en">abstractMethod</span>();
}</pre></div>
<h2><a id="user-content-2-assert" class="anchor" aria-hidden="true" href="#2-assert"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2) assert</h2>
<p>assert keyword is used in the assertion statements. These statements will enable you to test your assumptions about a program. Assertion statements provide the best way to detect and correct the programming errors. Assertion statements take one boolean expression as input and assumes that this will be always true. If the boolean expression returns false, AssertionError will be thrown.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Enter your marks<span class="pl-pds">"</span></span>);
         
        <span class="pl-smi">Scanner</span> sc <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">Scanner</span>(<span class="pl-smi">System</span><span class="pl-k">.</span>in);
         
        <span class="pl-k">int</span> marks <span class="pl-k">=</span> sc<span class="pl-k">.</span>nextInt();
         
        <span class="pl-k">assert</span> marks <span class="pl-k">&gt;</span> <span class="pl-c1">35</span> <span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>FAIL<span class="pl-pds">"</span></span>;
    }
}</pre></div>
<h2><a id="user-content-3-boolean" class="anchor" aria-hidden="true" href="#3-boolean"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>3) boolean</h2>
<p>boolean keyword is used to define boolean type variables. boolean type variables can hold only two values – either true or false.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">boolean</span> isActive <span class="pl-k">=</span> <span class="pl-c1">true</span>;</pre></div>
<h2><a id="user-content-4-break" class="anchor" aria-hidden="true" href="#4-break"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>4) break</h2>
<p>The break keyword is used to stop the execution of a loop(for, while, switch-case) based on some condition.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-k">for</span> (<span class="pl-k">int</span> i <span class="pl-k">=</span> <span class="pl-c1">0</span>; i <span class="pl-k">&lt;</span> <span class="pl-c1">100</span>; i<span class="pl-k">++</span>)
        {
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(i);
             
            <span class="pl-k">if</span>(i <span class="pl-k">==</span> <span class="pl-c1">50</span>)
            {
                <span class="pl-k">break</span>;
            }
        }
    }
}</pre></div>
<h2><a id="user-content-5-byte" class="anchor" aria-hidden="true" href="#5-byte"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>5) byte</h2>
<p>byte keyword is used to declare byte type of variables. A byte variable can hold a numeric value in the range from -128 to 127.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">byte</span> b <span class="pl-k">=</span> <span class="pl-c1">50</span>;</pre></div>
<h2><a id="user-content-6-switch-------7-case" class="anchor" aria-hidden="true" href="#6-switch-------7-case"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>6) switch       7) case</h2>
<p>Both switch and case keywords are used in the switch-case statement.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-smi">Scanner</span> sc <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">Scanner</span>(<span class="pl-smi">System</span><span class="pl-k">.</span>in);
         
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Enter Day :<span class="pl-pds">"</span></span>);
         
        <span class="pl-k">int</span> day <span class="pl-k">=</span> sc<span class="pl-k">.</span>nextInt();
         
        <span class="pl-k">switch</span> (day)
        {
            <span class="pl-k">case</span> <span class="pl-c1">1</span> <span class="pl-k">:</span> <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>SUNDAY<span class="pl-pds">"</span></span>);
            <span class="pl-k">break</span>;
             
            <span class="pl-k">case</span> <span class="pl-c1">2</span> <span class="pl-k">:</span> <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>MONDAY<span class="pl-pds">"</span></span>);
            <span class="pl-k">break</span>;
 
            <span class="pl-k">case</span> <span class="pl-c1">3</span> <span class="pl-k">:</span> <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>TUESDAY<span class="pl-pds">"</span></span>);
            <span class="pl-k">break</span>;
             
            <span class="pl-k">case</span> <span class="pl-c1">4</span> <span class="pl-k">:</span> <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>WEDNESDAY<span class="pl-pds">"</span></span>);
            <span class="pl-k">break</span>;
             
            <span class="pl-k">case</span> <span class="pl-c1">5</span> <span class="pl-k">:</span> <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>THURSDAY<span class="pl-pds">"</span></span>);
            <span class="pl-k">break</span>;
             
            <span class="pl-k">case</span> <span class="pl-c1">6</span> <span class="pl-k">:</span> <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>FRIDAY<span class="pl-pds">"</span></span>);
            <span class="pl-k">break</span>;
             
            <span class="pl-k">case</span> <span class="pl-c1">7</span> <span class="pl-k">:</span> <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>SATURDAY<span class="pl-pds">"</span></span>);
            <span class="pl-k">break</span>;
             
            <span class="pl-k">default</span><span class="pl-k">:</span> <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Invalid<span class="pl-pds">"</span></span>);
            <span class="pl-k">break</span>;
        }
    }
}</pre></div>
<h2><a id="user-content-8-try-----9-catch-----10-finally" class="anchor" aria-hidden="true" href="#8-try-----9-catch-----10-finally"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>8) try     9) catch     10) finally</h2>
<p>try, catch and finally keywords are used to handle the exceptions in java. The statements which are to be monitored for exceptions are kept in the try block. The exceptions thrown by the try block are caught in the catch block. finally block is always executed. [See more]</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-k">try</span>
        {
            <span class="pl-k">int</span> i <span class="pl-k">=</span> <span class="pl-smi">Integer</span><span class="pl-k">.</span>parseInt(<span class="pl-s"><span class="pl-pds">"</span>abc<span class="pl-pds">"</span></span>);
        }
        <span class="pl-k">catch</span>(<span class="pl-smi">NumberFormatException</span> ex)
        {
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(ex);
        }
        <span class="pl-k">finally</span>
        {
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>This will be always executed<span class="pl-pds">"</span></span>);
        }
    }
}</pre></div>
<h2><a id="user-content-11-char" class="anchor" aria-hidden="true" href="#11-char"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>11) char</h2>
<p>char keyword is used to declare primitive char type variables. char represents the characters in java.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">char</span> a <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span>A<span class="pl-pds">'</span></span>;
         
<span class="pl-k">char</span> b <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span>B<span class="pl-pds">'</span></span>;
         
<span class="pl-k">char</span> c <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span>C<span class="pl-pds">'</span></span>;</pre></div>
<h2><a id="user-content-12-class" class="anchor" aria-hidden="true" href="#12-class"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>12) class</h2>
<p>class keyword is used to define the classes in java.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">MyClass</span>
{
    <span class="pl-k">class</span> <span class="pl-en">MyInnerClass</span>
    {
        <span class="pl-c"><span class="pl-c">//</span>Inner Class</span>
    }
}</pre></div>
<h2><a id="user-content-13-continue" class="anchor" aria-hidden="true" href="#13-continue"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>13) continue</h2>
<p>continue keyword is used to stop the execution of current iteration and start the execution of next iteration in a loop.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-k">for</span> (<span class="pl-k">int</span> i <span class="pl-k">=</span> <span class="pl-c1">0</span>; i <span class="pl-k">&lt;=</span> <span class="pl-c1">100</span>; i<span class="pl-k">++</span>)
        {
            <span class="pl-k">if</span>(i <span class="pl-k">%</span> <span class="pl-c1">5</span> <span class="pl-k">!=</span> <span class="pl-c1">0</span>)
            {
                <span class="pl-k">continue</span>;
            }
             
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(i);
        }
    }
}</pre></div>
<h2><a id="user-content-14-default" class="anchor" aria-hidden="true" href="#14-default"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>14) default</h2>
<p>default keyword is used to define the default methods in an interface (From Java 8). default keyword is also used in the switch-case statements.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">interface</span> <span class="pl-en">MyInterface</span> 
{
    <span class="pl-k">public</span> default <span class="pl-k">void</span> <span class="pl-en">myDefaultMethod</span>() 
    {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Default Method<span class="pl-pds">"</span></span>);
    }
}</pre></div>
<h2><a id="user-content-15-do" class="anchor" aria-hidden="true" href="#15-do"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>15) do</h2>
<p>do keyword is used in a do–while loop. do-while loop is used to execute one or more statements repetitively until a condition returns false.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-k">int</span> a <span class="pl-k">=</span> <span class="pl-c1">10</span>;
         
        <span class="pl-k">int</span> b <span class="pl-k">=</span> <span class="pl-c1">20</span>;
         
        <span class="pl-k">do</span>
        {
            a <span class="pl-k">=</span> a <span class="pl-k">+</span> b;
             
            b <span class="pl-k">=</span> b <span class="pl-k">+</span> <span class="pl-c1">10</span>;
             
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>a = <span class="pl-pds">"</span></span><span class="pl-k">+</span>a);
             
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>b = <span class="pl-pds">"</span></span><span class="pl-k">+</span>b);
             
        } <span class="pl-k">while</span> (a <span class="pl-k">&lt;=</span> <span class="pl-c1">100</span>);
    }
}</pre></div>
<h2><a id="user-content-16-double" class="anchor" aria-hidden="true" href="#16-double"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>16) double</h2>
<p>double keyword is used to declare primitive double type of variables.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-k">double</span> d1 <span class="pl-k">=</span> <span class="pl-c1">23.56</span>;
         
        <span class="pl-k">double</span> d2 <span class="pl-k">=</span> <span class="pl-c1">56.23</span>;
         
        <span class="pl-k">double</span> d3 <span class="pl-k">=</span> d1 <span class="pl-k">+</span> d2;
         
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(d3);
    }
}</pre></div>
<h2><a id="user-content-17-if---------18-else" class="anchor" aria-hidden="true" href="#17-if---------18-else"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>17) if         18) else</h2>
<p>if and else keywords are used in if-else block.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-smi">Scanner</span> sc <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">Scanner</span>(<span class="pl-smi">System</span><span class="pl-k">.</span>in);
         
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Enter a string :<span class="pl-pds">"</span></span>);
         
        <span class="pl-smi">String</span> input <span class="pl-k">=</span> sc<span class="pl-k">.</span>next();
         
        <span class="pl-k">if</span>(input<span class="pl-k">.</span>equalsIgnoreCase(<span class="pl-s"><span class="pl-pds">"</span>JAVA<span class="pl-pds">"</span></span>))
        {
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>It's JAVA<span class="pl-pds">"</span></span>);
        }
        <span class="pl-k">else</span>
        {
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>It's not JAVA<span class="pl-pds">"</span></span>);
        }
    }
}</pre></div>
<h2><a id="user-content-19-enum" class="anchor" aria-hidden="true" href="#19-enum"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>19) enum</h2>
<p>enum keyword is used to define enum types.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">enum</span> <span class="pl-en">MyEnums</span>
{
    <span class="pl-c1">A</span>, <span class="pl-c1">B</span>, <span class="pl-c1">C</span>, <span class="pl-c1">D</span>;
}</pre></div>
<h2><a id="user-content-20-extends" class="anchor" aria-hidden="true" href="#20-extends"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>20) extends</h2>
<p>extends keyword is used in inheritance. It is used when a class extends another class.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">SuperClass</span>
{
    <span class="pl-c"><span class="pl-c">//</span>Super Class</span>
}
 
<span class="pl-k">class</span> <span class="pl-en">SubClass</span> <span class="pl-k">extends</span> <span class="pl-e">SuperClass</span>
{
    <span class="pl-c"><span class="pl-c">//</span>Sub Class</span>
}</pre></div>
<h2><a id="user-content-21-final" class="anchor" aria-hidden="true" href="#21-final"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>21) final</h2>
<p>final keyword is used when a class or a method or a field doesn’t need further modifications. final class can’t be extended, final method can’t be overridden and the value of a final field can’t be changed. [See more]</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">final</span> <span class="pl-k">class</span> <span class="pl-en">FinalClass</span>
{
    <span class="pl-k">final</span> <span class="pl-k">int</span> finalVariable <span class="pl-k">=</span> <span class="pl-c1">10</span>;
     
    <span class="pl-k">final</span> <span class="pl-k">void</span> <span class="pl-en">finalMethod</span>()
    {
        <span class="pl-c"><span class="pl-c">//</span>final method</span>
    }
}</pre></div>
<h2><a id="user-content-22-float" class="anchor" aria-hidden="true" href="#22-float"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>22) float</h2>
<p>float keyword indicates primitive float type of variables.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-k">float</span> f1 <span class="pl-k">=</span> <span class="pl-c1">45.26f</span>;
         
        <span class="pl-k">float</span> f2 <span class="pl-k">=</span> <span class="pl-c1">84.25f</span>;
         
        <span class="pl-k">float</span> f3 <span class="pl-k">=</span> f2 <span class="pl-k">-</span> f1;
         
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(f3);
    }
}</pre></div>
<h2><a id="user-content-23-for" class="anchor" aria-hidden="true" href="#23-for"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>23) for</h2>
<p>for loop is used to execute the set of statements until a condition is true.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-k">for</span> (<span class="pl-k">int</span> i <span class="pl-k">=</span> <span class="pl-c1">0</span>; i <span class="pl-k">&lt;=</span> <span class="pl-c1">10</span>; i<span class="pl-k">++</span>)
        {
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(i);
        }
    }
}</pre></div>
<h2><a id="user-content-24-implements" class="anchor" aria-hidden="true" href="#24-implements"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>24) implements</h2>
<p>implements keyword is used while implementing an interface.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">interface</span> <span class="pl-en">MyInterface</span>
{
    <span class="pl-k">void</span> <span class="pl-en">myMethod</span>();
}
 
<span class="pl-k">class</span> <span class="pl-en">MyClass</span> <span class="pl-k">implements</span> <span class="pl-e">MyInterface</span>
{
    <span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">myMethod</span>()
    {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>My Method<span class="pl-pds">"</span></span>);
    }
}</pre></div>
<h2><a id="user-content-25-import" class="anchor" aria-hidden="true" href="#25-import"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>25) import</h2>
<p>import keyword is used to import the members of a particular package into current java file. [See more]</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">import</span> <span class="pl-smi">java.sql.*</span>;
<span class="pl-k">import</span> <span class="pl-smi">java.util.Arrays</span>;
<span class="pl-k">import</span> <span class="pl-smi">java.util.Scanner</span>;</pre></div>
<h2><a id="user-content-26-instanceof" class="anchor" aria-hidden="true" href="#26-instanceof"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>26) instanceOf</h2>
<p>instanceOf is used to check whether an object is of specified type. The syntax for using instanceOf keyword is “Object_Reference instanceOf Type“.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">A</span>
{
     
}
 
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-smi">A</span> a <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">A</span>();
         
        <span class="pl-k">if</span>(a <span class="pl-k">instanceof</span> <span class="pl-smi">A</span>)
        {
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>a is of type A<span class="pl-pds">"</span></span>);
        }
    }
}</pre></div>
<h2><a id="user-content-27-int" class="anchor" aria-hidden="true" href="#27-int"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>27) int</h2>
<p>int keyword is used to declare primitive integer type of variables.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-k">int</span> i1 <span class="pl-k">=</span> <span class="pl-c1">10</span>;
         
        <span class="pl-k">int</span> i2 <span class="pl-k">=</span> <span class="pl-c1">20</span>;
         
        <span class="pl-k">int</span> i3 <span class="pl-k">=</span> i1 <span class="pl-k">*</span>  i2;
         
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(i3);
    }
}</pre></div>
<h2><a id="user-content-28-interface" class="anchor" aria-hidden="true" href="#28-interface"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>28) interface</h2>
<p>interface keyword is used to define the interfaces in java.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">interface</span> <span class="pl-en">MyInterface</span>
{
    <span class="pl-k">void</span> <span class="pl-en">myMethod</span>();
}</pre></div>
<h2><a id="user-content-29-long" class="anchor" aria-hidden="true" href="#29-long"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>29) long</h2>
<p>long is used to define the primitive long type variables.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-k">long</span> l1 <span class="pl-k">=</span> <span class="pl-c1">101</span>;
         
        <span class="pl-k">long</span> l2 <span class="pl-k">=</span> <span class="pl-c1">202</span>;
         
        <span class="pl-k">long</span> l3 <span class="pl-k">=</span> l1 <span class="pl-k">+</span>  l2;
         
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(l3);
    }
}</pre></div>
<h2><a id="user-content-30-native" class="anchor" aria-hidden="true" href="#30-native"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>30) native</h2>
<p>native keyword is used with a method to indicate that a particular method is implemented in native code using Java Native Interfaces(JNI).</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">AnyClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">native</span> <span class="pl-k">void</span> <span class="pl-en">anyMethod</span>(<span class="pl-k">int</span> <span class="pl-v">i</span>, <span class="pl-k">double</span> <span class="pl-v">d</span>);
}</pre></div>
<h2><a id="user-content-31-new" class="anchor" aria-hidden="true" href="#31-new"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>31) new</h2>
<p>new keyword is used while creating the instances of a class.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">A</span>
{
     
}
 
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-smi">A</span> a <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">A</span>();
    }
}</pre></div>
<h2><a id="user-content-32-package" class="anchor" aria-hidden="true" href="#32-package"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>32) package</h2>
<p>package keyword is used to specify a package to which the current file belongs to.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">package</span> <span class="pl-smi">pack1</span>;
 
<span class="pl-k">class</span> <span class="pl-en">A</span>
{
     
}</pre></div>
<h2><a id="user-content-33-private" class="anchor" aria-hidden="true" href="#33-private"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>33) private</h2>
<p>private keyword is used to declare a member of a class as private. private methods and fields are visible within the class in which they are defined.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">A</span>
{
    <span class="pl-k">private</span> <span class="pl-k">int</span> i <span class="pl-k">=</span> <span class="pl-c1">111</span>;   <span class="pl-c"><span class="pl-c">//</span>private field</span>
     
    <span class="pl-k">private</span> <span class="pl-k">void</span> <span class="pl-en">method</span>()
    {
        <span class="pl-c"><span class="pl-c">//</span>private method</span>
    }
}</pre></div>
<h2><a id="user-content-34-protected" class="anchor" aria-hidden="true" href="#34-protected"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>34) protected</h2>
<p>protected keyword is used to declare a member of a class as protected. protected members of a class are visible within the package only, but they can be inherited to any sub classes.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">A</span>
{
    <span class="pl-k">protected</span> <span class="pl-k">int</span> i <span class="pl-k">=</span> <span class="pl-c1">111</span>;   <span class="pl-c"><span class="pl-c">//</span>protected field</span>
     
    <span class="pl-k">protected</span> <span class="pl-k">void</span> <span class="pl-en">method</span>()
    {
        <span class="pl-c"><span class="pl-c">//</span>protected method</span>
    }
}</pre></div>
<h2><a id="user-content-35-public" class="anchor" aria-hidden="true" href="#35-public"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>35) public</h2>
<p>public keyword is used to declare the members of a class or class itself as public. public members of a class are visible from anywhere and they can be inherited to any sub classes.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">A</span>
{
    <span class="pl-k">public</span> <span class="pl-k">int</span> i <span class="pl-k">=</span> <span class="pl-c1">222</span>;   <span class="pl-c"><span class="pl-c">//</span>public field</span>
     
    <span class="pl-k">public</span> <span class="pl-en">A</span>()
    {
        <span class="pl-c"><span class="pl-c">//</span>public constructor</span>
    }
     
    <span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">method</span>()
    {
        <span class="pl-c"><span class="pl-c">//</span>public method</span>
    }
}</pre></div>
<h2><a id="user-content-36-return" class="anchor" aria-hidden="true" href="#36-return"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>36) return</h2>
<p>return keyword is used to return the control back to the caller from the method.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">A</span>
{
    <span class="pl-k">int</span> <span class="pl-en">method</span>(<span class="pl-k">int</span> <span class="pl-v">i</span>)
    {
        <span class="pl-k">return</span> i<span class="pl-k">*</span>i;     <span class="pl-c"><span class="pl-c">//</span>method returning a value</span>
    }
}</pre></div>
<h2><a id="user-content-37-short" class="anchor" aria-hidden="true" href="#37-short"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>37) short</h2>
<p>short keyword is used to declare primitive short type variables.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">short</span> s1 <span class="pl-k">=</span> <span class="pl-c1">11</span>;
         
<span class="pl-k">short</span> s2 <span class="pl-k">=</span> <span class="pl-c1">22</span>;</pre></div>
<h2><a id="user-content-38-static" class="anchor" aria-hidden="true" href="#38-static"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>38) static</h2>
<p>static keyword is used to define the class level members of a class. static members of a class are stored in the class memory and you can access them directly through class name. No need to instantiate a class. [See more]</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">A</span>
{
    <span class="pl-k">static</span> <span class="pl-k">int</span> staticField <span class="pl-k">=</span> <span class="pl-c1">555</span>;    <span class="pl-c"><span class="pl-c">//</span>Static Field</span>
     
    <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">staticMethod</span>()
    {
        <span class="pl-c"><span class="pl-c">//</span>Static method</span>
    }
}
 
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-smi">A</span><span class="pl-k">.</span>staticField);    <span class="pl-c"><span class="pl-c">//</span>Accessing staticField via class name</span>
         
        <span class="pl-smi">A</span><span class="pl-k">.</span>staticMethod();     <span class="pl-c"><span class="pl-c">//</span>Accessing staticMethod via class name</span>
    }
}</pre></div>
<h2><a id="user-content-39-strictfp" class="anchor" aria-hidden="true" href="#39-strictfp"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>39) strictfp</h2>
<p>strictfp keyword is used to implement the strict precision of floating point calculations on different platforms. strictfp can be used with classes, interfaces and methods.</p>
<div class="highlight highlight-source-java"><pre>strictfp <span class="pl-k">interface</span> <span class="pl-en">I</span>
{
    <span class="pl-c"><span class="pl-c">//</span>strictfp applied on interface</span>
}
 
strictfp <span class="pl-k">class</span> <span class="pl-en">C</span>
{
    <span class="pl-c"><span class="pl-c">//</span>strictfp applied on class</span>
}
 
<span class="pl-k">class</span> <span class="pl-en">A</span>
{
    strictfp <span class="pl-k">void</span> <span class="pl-en">method</span>()
    {
        <span class="pl-c"><span class="pl-c">//</span>strictfp applied on method</span>
    }
}</pre></div>
<h2><a id="user-content-40-super" class="anchor" aria-hidden="true" href="#40-super"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>40) super</h2>
<p>super keyword is used to access super class members inside a sub class.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">A</span>
{
    <span class="pl-k">int</span> i;
     
    <span class="pl-k">public</span> <span class="pl-en">A</span>(<span class="pl-k">int</span> <span class="pl-v">i</span>) 
    {
        <span class="pl-c1">this</span><span class="pl-k">.</span>i <span class="pl-k">=</span> i;
    }
     
    <span class="pl-k">void</span> <span class="pl-en">methodA</span>()
    {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(i);
    }
}
 
<span class="pl-k">class</span> <span class="pl-en">B</span> <span class="pl-k">extends</span> <span class="pl-e">A</span>
{
    <span class="pl-k">public</span> <span class="pl-en">B</span>()
    {
        <span class="pl-c1">super</span>(<span class="pl-c1">10</span>);    <span class="pl-c"><span class="pl-c">//</span>Calling super class constructor</span>
    }
     
    <span class="pl-k">void</span> <span class="pl-en">methodB</span>()
    {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-c1">super</span><span class="pl-k">.</span>i);    <span class="pl-c"><span class="pl-c">//</span>accessing super class field</span>
         
        <span class="pl-c1">super</span><span class="pl-k">.</span>methodA();    <span class="pl-c"><span class="pl-c">//</span>Calling super class method</span>
    }
}</pre></div>
<h2><a id="user-content-41-synchronized" class="anchor" aria-hidden="true" href="#41-synchronized"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>41) synchronized</h2>
<p>synchronized keyword is used to implement the synchronization in java. only one thread can enter into a method or a block which is declared as synchronized. Any thread which wants to enter synchronized method or block must acquire object lock of those methods or blocks. [See more]</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">AnyClass</span>
{
    <span class="pl-k">synchronized</span> <span class="pl-k">void</span> <span class="pl-en">synchronizedMethod</span>()
    {
        <span class="pl-c"><span class="pl-c">//</span>Synchronized method</span>
    }
     
    <span class="pl-k">void</span> <span class="pl-en">anyMethod</span>()
    {
        <span class="pl-k">synchronized</span> (<span class="pl-c1">this</span>) 
        {
            <span class="pl-c"><span class="pl-c">//</span>Synchronized block</span>
        }
    }
}</pre></div>
<h2><a id="user-content-42-this" class="anchor" aria-hidden="true" href="#42-this"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>42) this</h2>
<p>this keyword is used to access other members of the same class.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">AnyClass</span>
{
    <span class="pl-k">int</span> i;
  
    <span class="pl-en">AnyClass</span>()
    {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>First Constructor<span class="pl-pds">"</span></span>);
    }
  
    <span class="pl-en">AnyClass</span>(<span class="pl-k">int</span> <span class="pl-v">j</span>)
    {
        <span class="pl-c1">this</span>();    <span class="pl-c"><span class="pl-c">//</span>calling statement to First Constructor</span>
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Second Constructor<span class="pl-pds">"</span></span>);
    }
  
    <span class="pl-k">void</span> <span class="pl-en">methodOne</span>()
    {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>From method one<span class="pl-pds">"</span></span>);
    }
  
    <span class="pl-k">void</span> <span class="pl-en">methodTwo</span>()
    {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-c1">this</span><span class="pl-k">.</span>i);  <span class="pl-c"><span class="pl-c">//</span>Accessing same class field</span>
        <span class="pl-c1">this</span><span class="pl-k">.</span>methodOne();      <span class="pl-c"><span class="pl-c">//</span>Accessing same class method</span>
    }
}</pre></div>
<h2><a id="user-content-43-throw" class="anchor" aria-hidden="true" href="#43-throw"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>43) throw</h2>
<p>throw keyword is used to throw the exceptions manually. [See more]</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-k">try</span>
        {
            <span class="pl-c"><span class="pl-c">//</span>throwing NumberFormatException manually </span>
             
            <span class="pl-k">throw</span> <span class="pl-k">new</span> <span class="pl-smi">NumberFormatException</span>();
        }
        <span class="pl-k">catch</span>(<span class="pl-smi">Exception</span> ex)
        {
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(ex);
        }
    }
}</pre></div>
<h2><a id="user-content-44-throws" class="anchor" aria-hidden="true" href="#44-throws"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>44) throws</h2>
<p>throws keyword is used to specify the exceptions which the current method may throw. [See more]</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">A</span>
{
    <span class="pl-k">void</span> <span class="pl-en">method</span>() <span class="pl-k">throws</span> <span class="pl-smi">NumberFormatException</span>
    {
        <span class="pl-k">int</span> i <span class="pl-k">=</span> <span class="pl-smi">Integer</span><span class="pl-k">.</span>parseInt(<span class="pl-s"><span class="pl-pds">"</span>abc<span class="pl-pds">"</span></span>);
    }
}</pre></div>
<h2><a id="user-content-45-transient" class="anchor" aria-hidden="true" href="#45-transient"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>45) transient</h2>
<p>transient keyword is used in serialization. A variable which is declared as transient will not be eligible for serialization.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">MyClass</span> <span class="pl-k">implements</span> <span class="pl-e">Serializable</span>
{
    <span class="pl-k">int</span> a;
     
    <span class="pl-k">transient</span> <span class="pl-smi">String</span> s;   <span class="pl-c"><span class="pl-c">//</span>This will not be serialized</span>
     
    <span class="pl-k">double</span> d;
}</pre></div>
<h2><a id="user-content-46-void" class="anchor" aria-hidden="true" href="#46-void"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>46) void</h2>
<p>void keyword is used to indicate that method returns nothing.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">A</span>
{
    <span class="pl-k">void</span> <span class="pl-en">methodReturnsNothing</span>()
    {
        <span class="pl-c"><span class="pl-c">//</span>Method returns no value</span>
    }
}</pre></div>
<h2><a id="user-content-47-volatile" class="anchor" aria-hidden="true" href="#47-volatile"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>47) volatile</h2>
<p>volatile keyword is used in the concurrent programming. The value of a variable which is declared as volatile will be written into or read from the main memory.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">A</span>
{
    <span class="pl-k">public</span> <span class="pl-k">volatile</span> <span class="pl-k">int</span> counter <span class="pl-k">=</span> <span class="pl-c1">0</span>;
}</pre></div>
<h2><a id="user-content-48-while" class="anchor" aria-hidden="true" href="#48-while"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>48) while</h2>
<p>while keyword is used in the while loop.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">MainClass</span>
{
    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) 
    {
        <span class="pl-k">int</span> i <span class="pl-k">=</span> <span class="pl-c1">10</span>;
         
        <span class="pl-k">while</span> (i <span class="pl-k">&lt;=</span> <span class="pl-c1">100</span>)
        {
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(i);
             
            i <span class="pl-k">=</span> i <span class="pl-k">+</span> <span class="pl-c1">10</span>;
        }
    }
}</pre></div>
<h2><a id="user-content-49-goto--------50-const" class="anchor" aria-hidden="true" href="#49-goto--------50-const"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>49) goto        50) const</h2>
<p>Both goto and const are reserved words in java but they are currently not used.</p>
<p><strong>Note :</strong> true, false and null are not the keywords. They are literals in java.</p>
</article>