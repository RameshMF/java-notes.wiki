<article class="markdown-body entry-content" itemprop="text"><h1><a id="user-content-synchronization-in-java" class="anchor" aria-hidden="true" href="#synchronization-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Synchronization in Java</h1>
<p>Synchronization in java is the capability to control the access of multiple threads to any shared resource. Java Synchronization is better option where we want to allow only one thread to access the shared resource.</p>
<p><strong>The synchronization is mainly used to :</strong></p>
<ul>
<li>To <strong>prevent Thread Interference</strong> (Thread interference is a condition which occurs when more than one threads, executing simultaneously, access same piece of data.).</li>
<li>To <strong>prevent Consistency Problem</strong> (Memory consistency errors occur when different threads have inconsistent views of what should be the same data.).</li>
</ul>
<h2><a id="user-content-types-of-synchronization-" class="anchor" aria-hidden="true" href="#types-of-synchronization-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Types of Synchronization :</h2>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/35073887-214be2f0-fc11-11e7-9a84-604feca9bbb4.png"><img src="https://user-images.githubusercontent.com/2780145/35073887-214be2f0-fc11-11e7-9a84-604feca9bbb4.png" alt="synchronization-types" style="max-width:100%;"></a></p>
<h2><a id="user-content-thread-synchronization" class="anchor" aria-hidden="true" href="#thread-synchronization"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Thread Synchronization</h2>
<p>There are two types of thread synchronization mutual exclusive and inter-thread communication.</p>
<ol>
<li>Mutual Exclusive</li>
<li>Cooperation (Inter-thread communication in java)</li>
</ol>
<p><strong>Mutual Exclusive :</strong>
Mutual Exclusive helps keep threads from interfering with one another while sharing data.
This can be done by three ways in java :</p>
<ol>
<li>by synchronized method</li>
<li>by synchronized block</li>
<li>by static synchronization</li>
</ol>
<p><strong>Concept of Lock in Java :</strong>
Synchronization is built around an internal entity known as the lock or monitor. Every object has an lock associated with it. By convention, a thread that needs consistent access to an object's fields has to acquire the object's lock before accessing them, and then release the lock when it's done with them. The package java.util.concurrent.locks contains several lock implementations.</p>
<h2><a id="user-content-synchronized-method-in-java-" class="anchor" aria-hidden="true" href="#synchronized-method-in-java-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Synchronized Method in Java :**</h2>
<p>If you declare any method as synchronized, it is known as synchronized method. Synchronized method is used to lock an object for any shared resource. When a thread invokes a synchronized method, it automatically acquires the lock for that object and releases it when the thread completes its task.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">synchronized</span> <span class="pl-k">void</span> printTable(<span class="pl-k">int</span> n){  <span class="pl-c"><span class="pl-c">//</span>synchronized method  </span>
   <span class="pl-k">for</span>(<span class="pl-k">int</span> i<span class="pl-k">=</span><span class="pl-c1">1</span>;i<span class="pl-k">&lt;=</span><span class="pl-c1">5</span>;i<span class="pl-k">++</span>){  
     <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(n<span class="pl-k">*</span>i);  
     <span class="pl-k">try</span>{  <span class="pl-smi">Thread</span><span class="pl-k">.</span>sleep(<span class="pl-c1">200</span>);  
     }<span class="pl-k">catch</span>(<span class="pl-smi">Exception</span> e){<span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(e);}  
   } }  </pre></div>
<h2><a id="user-content-synchronized-block-in-java" class="anchor" aria-hidden="true" href="#synchronized-block-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Synchronized Block in Java</h2>
<p>Synchronized block can be used to perform synchronization on any specific resource of the method. Suppose you have 50 lines of code in your method, but you want to synchronize only 5 lines, you can use synchronized block. Scope of synchronized block is smaller than the method. If you put all the codes of the method in the synchronized block, it will work same as the synchronized method. Syntax - synchronized (object reference expression) { ... }</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">void</span> printTable(<span class="pl-k">int</span> n){  
   <span class="pl-k">synchronized</span>(<span class="pl-c1">this</span>){      <span class="pl-c"><span class="pl-c">//</span>synchronized block  </span>
     <span class="pl-k">for</span>(<span class="pl-k">int</span> i<span class="pl-k">=</span><span class="pl-c1">1</span>;i<span class="pl-k">&lt;=</span><span class="pl-c1">5</span>;i<span class="pl-k">++</span>){  
      <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(n<span class="pl-k">*</span>i);  
      <span class="pl-k">try</span>{  <span class="pl-smi">Thread</span><span class="pl-k">.</span>sleep(<span class="pl-c1">200</span>);  
      }<span class="pl-k">catch</span>(<span class="pl-smi">Exception</span> e){<span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(e);}  
     } } }</pre></div>
<h2><a id="user-content-static-synchronization-in-java" class="anchor" aria-hidden="true" href="#static-synchronization-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Static Synchronization in Java</h2>
<p>If you make any static method as synchronized, the lock will be on the class not on object.</p>
<p><strong>Problem without static synchronization :</strong></p>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/35074524-596ce5f0-fc14-11e7-8fd9-e7defb2de0ae.png"><img src="https://user-images.githubusercontent.com/2780145/35074524-596ce5f0-fc14-11e7-8fd9-e7defb2de0ae.png" alt="static synchronization" style="max-width:100%;"></a></p>
<p>Suppose there are two objects of a shared class(e.g. Table) named object1 and object2.In case of synchronized method and synchronized block there cannot be interference between t1 and t2 or t3 and t4 because t1 and t2 both refers to a common object that have a single lock.But there can be interference between t1 and t3 or t2 and t4 because t1 acquires another lock and t3 acquires another lock.I want no interference between t1 and t3 or t2 and t4.Static synchronization solves this problem.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">synchronized</span> <span class="pl-k">static</span> <span class="pl-k">void</span> printTable(<span class="pl-k">int</span> n){  
   <span class="pl-k">for</span>(<span class="pl-k">int</span> i<span class="pl-k">=</span><span class="pl-c1">1</span>;i<span class="pl-k">&lt;=</span><span class="pl-c1">10</span>;i<span class="pl-k">++</span>){  
     <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(n<span class="pl-k">*</span>i);  
     <span class="pl-k">try</span>{  <span class="pl-smi">Thread</span><span class="pl-k">.</span>sleep(<span class="pl-c1">200</span>);  
     }<span class="pl-k">catch</span>(<span class="pl-smi">Exception</span> e){<span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(e);}  
   }  }  </pre></div>
<h2><a id="user-content-deadlock-in-java" class="anchor" aria-hidden="true" href="#deadlock-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Deadlock in Java</h2>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/35073886-2122bc2c-fc11-11e7-97a0-a04938a49227.png"><img src="https://user-images.githubusercontent.com/2780145/35073886-2122bc2c-fc11-11e7-97a0-a04938a49227.png" alt="deadlock of threads" style="max-width:100%;"></a></p>
<p>Deadlock can occur in a situation when a thread is waiting for an object lock, that is acquired by another thread and second thread is waiting for an object lock that is acquired by first thread. Since, both threads are waiting for each other to release the lock, the condition is called deadlock.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">TestDeadlockExample1</span> {  
  <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) {  
    <span class="pl-k">final</span> <span class="pl-smi">String</span> resource1 <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">"</span>John<span class="pl-pds">"</span></span>;  
    <span class="pl-k">final</span> <span class="pl-smi">String</span> resource2 <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">"</span>Tom<span class="pl-pds">"</span></span>;  
    
    <span class="pl-c"><span class="pl-c">//</span> t1 tries to lock resource1 then resource2  </span>
    <span class="pl-smi">Thread</span> t1 <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">Thread</span>() {  
      <span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">run</span>() {  
          <span class="pl-k">synchronized</span> (resource1) {  
           <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Thread 1: locked resource 1<span class="pl-pds">"</span></span>);  
           <span class="pl-k">try</span> { <span class="pl-smi">Thread</span><span class="pl-k">.</span>sleep(<span class="pl-c1">100</span>);} <span class="pl-k">catch</span> (<span class="pl-smi">Exception</span> e) {}  
           <span class="pl-k">synchronized</span> (resource2) {  
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Thread 1: locked resource 2<span class="pl-pds">"</span></span>);  
           } } } };  
  
    <span class="pl-c"><span class="pl-c">//</span> t2 tries to lock resource2 then resource1  </span>
    <span class="pl-smi">Thread</span> t2 <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">Thread</span>() {  
      <span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">run</span>() {  
        <span class="pl-k">synchronized</span> (resource2) {  
          <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Thread 2: locked resource 2<span class="pl-pds">"</span></span>);  
          <span class="pl-k">try</span> { <span class="pl-smi">Thread</span><span class="pl-k">.</span>sleep(<span class="pl-c1">100</span>);} <span class="pl-k">catch</span> (<span class="pl-smi">Exception</span> e) {}  
          <span class="pl-k">synchronized</span> (resource1) {  
            <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Thread 2: locked resource 1<span class="pl-pds">"</span></span>);  
          } } } };  
      
    t1<span class="pl-k">.</span>start();  
    t2<span class="pl-k">.</span>start();  
  } } </pre></div>
<p><strong>Output:</strong></p>
<pre><code>Thread 1: locked resource 1
Thread 2: locked resource 2
</code></pre>
<h2><a id="user-content-inter-thread-communication-in-java" class="anchor" aria-hidden="true" href="#inter-thread-communication-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Inter-Thread Communication in Java</h2>
<p>Inter-thread communication or Co-operation is all about allowing synchronized threads to communicate with each other. Cooperation (Inter-thread communication) is a mechanism in which a thread is paused running in its critical section and another thread is allowed to enter (or lock) in the same critical section to be executed.</p>
<p>It is implemented by following 3 methods of <strong>Object class:</strong></p>
<ol>
<li>wait()</li>
<li>notify()</li>
<li>notifyAll()</li>
</ol>
<h3><a id="user-content-wait-method" class="anchor" aria-hidden="true" href="#wait-method"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>wait() Method</h3>
<p>Causes current thread to release the lock and wait until either another thread invokes the notify() method or the notifyAll() method for this object, or a specified amount of time has elapsed. The current thread must own this object's monitor, so it must be called from the synchronized method only otherwise it will throw exception.</p>
<ul>
<li>public final void wait()throws InterruptedException</li>
<li>public final void wait(long timeout)throws InterruptedException</li>
</ul>
<h3><a id="user-content-notify-method" class="anchor" aria-hidden="true" href="#notify-method"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>notify() Method</h3>
<p>Wakes up a single thread that is waiting on this object's monitor. If any threads are waiting on this object, one of them is chosen to be awakened. The choice is arbitrary and occurs at the discretion of the implementation.</p>
<ul>
<li>public final void notify()</li>
</ul>
<h3><a id="user-content-notifyall-method" class="anchor" aria-hidden="true" href="#notifyall-method"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>notifyAll() Method</h3>
<p>Wakes up all threads that are waiting on this object's monitor.</p>
<ul>
<li>public final void notifyAll()</li>
</ul>
<h2><a id="user-content-understanding-the-process-of-inter-thread-communication" class="anchor" aria-hidden="true" href="#understanding-the-process-of-inter-thread-communication"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Understanding the process of inter-thread communication</h2>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/35122584-44ef23e8-fcc5-11e7-9caf-581529986ace.png"><img src="https://user-images.githubusercontent.com/2780145/35122584-44ef23e8-fcc5-11e7-9caf-581529986ace.png" alt="inter-thread communication" style="max-width:100%;"></a></p>
<p><strong>Explanation of the above diagram :</strong></p>
<ol>
<li>Threads enter to acquire lock.</li>
<li>Lock is acquired by one thread.</li>
<li>Now thread goes to waiting state if you call wait() method on the object. Otherwise, it releases the lock &amp; exits when done.</li>
<li>If you call notify() or notifyAll() method, thread moves to the notified state (runnable state).</li>
<li>Now thread is available to acquire lock.</li>
<li>After completion of the task, thread releases the lock and exits the monitor state of the object.</li>
</ol>
<p><strong>NOTE :</strong> wait(), notify() and notifyAll() methods are defined in Object class not Thread class because they are related to lock and object has a lock.</p>
<h2><a id="user-content-difference-between-wait-and-sleep" class="anchor" aria-hidden="true" href="#difference-between-wait-and-sleep"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Difference between wait and sleep</h2>
<table>
<tbody><tr><th>wait()</th><th>sleep()</th></tr>
<tr><td>wait() method releases the lock</td><td>sleep() method doesn't release the lock.</td></tr>
<tr><td>is a method of Object class</td><td>is a method of Thread class</td></tr>
<tr><td>is a non-static method</td><td>is a static method</td></tr>
<tr><td>should be notified by notify() or notifyAll() methods</td><td>after the specified amount of time, sleep is completed.</td></tr>
</tbody></table>
<p><strong>Sinple Example :</strong></p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">Customer</span> {
 <span class="pl-k">int</span> amount <span class="pl-k">=</span> <span class="pl-c1">10000</span>;

 <span class="pl-k">synchronized</span> <span class="pl-k">void</span> <span class="pl-en">withdraw</span>(<span class="pl-k">int</span> <span class="pl-v">amount</span>) {
  <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>going to withdraw...<span class="pl-pds">"</span></span>);
  <span class="pl-k">if</span> (<span class="pl-c1">this</span><span class="pl-k">.</span>amount <span class="pl-k">&lt;</span> amount) {
   <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Less balance; waiting for deposit...<span class="pl-pds">"</span></span>);
   <span class="pl-k">try</span> { wait(); } <span class="pl-k">catch</span> (<span class="pl-smi">Exception</span> e) {} 
  }   <span class="pl-c"><span class="pl-c">//</span> Simple Eg. So, doesn't consider if amount is again low after notify()</span>
  <span class="pl-c1">this</span><span class="pl-k">.</span>amount <span class="pl-k">-=</span> amount;
  <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>withdraw completed...<span class="pl-pds">"</span></span>);
 }
 
 <span class="pl-k">synchronized</span> <span class="pl-k">void</span> <span class="pl-en">deposit</span>(<span class="pl-k">int</span> <span class="pl-v">amount</span>) {
  <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>going to deposit...<span class="pl-pds">"</span></span>);
  <span class="pl-c1">this</span><span class="pl-k">.</span>amount <span class="pl-k">+=</span> amount;
  <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>deposit completed... <span class="pl-pds">"</span></span>);
  notify();
 }
}

<span class="pl-k">class</span> <span class="pl-en">Test</span> {
 <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-smi">String</span> <span class="pl-v">args</span>[]) {
  <span class="pl-k">final</span> <span class="pl-smi">Customer</span> c <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">Customer</span>();
  <span class="pl-k">new</span> <span class="pl-smi">Thread</span>() { <span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">run</span>() { c<span class="pl-k">.</span>withdraw(<span class="pl-c1">15000</span>); }}<span class="pl-k">.</span>start();
  <span class="pl-k">new</span> <span class="pl-smi">Thread</span>() { <span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">run</span>() { c<span class="pl-k">.</span>deposit(<span class="pl-c1">10000</span>); }}<span class="pl-k">.</span>start();
 }
}</pre></div>
<h2><a id="user-content-interrupting-a-thread" class="anchor" aria-hidden="true" href="#interrupting-a-thread"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Interrupting a Thread</h2>
<p>An interrupt is an indication to a thread that it should stop what it is doing and do something else. It's up to the programmer to decide exactly how a thread responds to an interrupt, but it is very common for the thread to terminate.</p>
<p>The 3 methods provided by the Thread class for interrupting a thread :</p>
<ul>
<li>public void interrupt()
If any thread is in sleeping or waiting state (i.e. sleep() or wait()) is invoked, calling the interrupt() method on the thread, breaks out the sleeping or waiting state throwing InterruptedException. If the thread is not in the sleeping or waiting state, calling the interrupt() method performs normal behaviour and doesn't interrupt the thread but sets the interrupt flag to true.</li>
</ul>
<pre><code>t1.interrupt();  
</code></pre>
<ul>
<li>public static boolean interrupted()
The static interrupted() method returns the interrupted flag afterthat it sets the flag to false if it is true.</li>
</ul>
<pre><code>t1.interrupted()
</code></pre>
<ul>
<li>public boolean isInterrupted()
The isInterrupted() method returns the interrupted flag either true or false.</li>
</ul>
<p><strong>NOTE :</strong> If we interrupt a thread, and propagate the exception, it will stop working. If we don't want to stop the thread, we should handle it where sleep() or wait() method is invoked.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">TestIntrpt</span> <span class="pl-k">extends</span> <span class="pl-e">Thread</span> {
 <span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">run</span>() {
  <span class="pl-k">try</span> { <span class="pl-smi">Thread</span><span class="pl-k">.</span>sleep(<span class="pl-c1">1000</span>);
   <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>task<span class="pl-pds">"</span></span>);
  } <span class="pl-k">catch</span> (<span class="pl-smi">InterruptedException</span> e) {
   <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Exception handled <span class="pl-pds">"</span></span> <span class="pl-k">+</span> e); }
  <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>thread is still running after exception...<span class="pl-pds">"</span></span>);
 }
 <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-smi">String</span> <span class="pl-v">args</span>[]) {
  <span class="pl-smi">TestIntrpt</span> t1 <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">TestIntrpt</span>();
  t1<span class="pl-k">.</span>start();
  t1<span class="pl-k">.</span>interrupt();
 }}</pre></div>
<h2><a id="user-content-reentrant-monitor-in-java" class="anchor" aria-hidden="true" href="#reentrant-monitor-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Reentrant Monitor in Java</h2>
<p>According to Sun Microsystems, <strong>Java monitors are reentrant</strong> means java thread can reuse the same monitor for different synchronized methods if method is called from the method.</p>
<p><strong>Advantage of Reentrant Monitor:</strong> It eliminates the possibility of single thread deadlocking.</p>
<p><strong>Example :</strong></p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">Reentrant</span> {  
    <span class="pl-k">public</span> <span class="pl-k">synchronized</span> <span class="pl-k">void</span> <span class="pl-en">m</span>() {  
    n();  
    <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>this is m() method<span class="pl-pds">"</span></span>); }  
    
    <span class="pl-k">public</span> <span class="pl-k">synchronized</span> <span class="pl-k">void</span> <span class="pl-en">n</span>() {  
    <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>this is n() method<span class="pl-pds">"</span></span>); }  
}  

<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">ReentrantExample</span> {
 <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-smi">String</span> <span class="pl-v">args</span>[]) {
  <span class="pl-k">final</span> <span class="pl-smi">ReentrantExample</span> re <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">ReentrantExample</span>();
  
  <span class="pl-smi">Thread</span> t1 <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">Thread</span>() { <span class="pl-c"><span class="pl-c">//</span>creating thread using annonymous class</span>
   <span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">run</span>() {
    re<span class="pl-k">.</span>m(); }};  <span class="pl-c"><span class="pl-c">//</span>calling m() method of Reentrant class  </span>
   
  t1<span class="pl-k">.</span>start();
 }}

</pre></div>
</article>