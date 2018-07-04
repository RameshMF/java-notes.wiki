<article class="markdown-body entry-content" itemprop="text"><h1><a id="user-content-multithreading" class="anchor" aria-hidden="true" href="#multithreading"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Multithreading</h1>
<p>Multithreading in java is a process of executing multiple threads simultaneously. Thread is basically a lightweight sub-process, a smallest unit of processing. Multiprocessing and multithreading, both are used to achieve multitasking.</p>
<p>But we use multithreading than multiprocessing because threads share a common memory area. They don't allocate separate memory area so saves memory, and context-switching between the threads takes less time than process.</p>
<p>Thread is executed inside the process. There is context-switching between the threads. There can be multiple processes inside the OS and one process can have multiple threads.</p>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/34954754-a19d1652-fa47-11e7-8d36-4ac3858383b2.png"><img src="https://user-images.githubusercontent.com/2780145/34954754-a19d1652-fa47-11e7-8d36-4ac3858383b2.png" alt="java-cpu-thread" style="max-width:100%;"></a></p>
<p><strong>Advantages of Multithreading :</strong></p>
<ul>
<li>It <strong>doesn't block the user</strong> because threads are independent and you can perform multiple operations at same time.</li>
<li>You <strong>can perform many operations simultaneously</strong> so it saves time.</li>
<li>Threads are <strong>independent</strong> so it doesn't affect other threads if exception occur in a single thread.</li>
</ul>
<h2><a id="user-content-multitasking" class="anchor" aria-hidden="true" href="#multitasking"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Multitasking</h2>
<p>Multitasking is a process of executing multiple tasks simultaneously. We use multitasking to utilize the CPU. Multitasking can be achieved by two ways:</p>
<ul>
<li>Process-based Multitasking(Multiprocessing)</li>
<li>Thread-based Multitasking(Multithreading)</li>
</ul>
<table>
<thead>
<tr>
<th>Multiprocessing</th>
<th>Multithreading</th>
</tr>
</thead>
<tbody>
<tr>
<td>Each process have its own address in memory i.e. each process allocates separate memory area.</td>
<td>Threads share the same address space.</td>
</tr>
<tr>
<td>Process is heavyweight.</td>
<td>Thread is lightweight.</td>
</tr>
<tr>
<td>Cost of communication between the process is high.</td>
<td>Cost of communication between the thread is low.</td>
</tr>
<tr>
<td>Context-switching require some time for saving &amp; loading registers, memory maps, updating lists etc.</td>
<td>Context-switching between the threads takes less time than process.</td>
</tr></tbody></table>
<p><strong>NOTE :</strong> Context switching (aka process/task switching) is the switching of the CPU (central processing unit) from one process or thread to another.</p>
<h2><a id="user-content-life-cycle-of-a-thread" class="anchor" aria-hidden="true" href="#life-cycle-of-a-thread"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Life Cycle of a Thread</h2>
<p>The life cycle of the thread in java is controlled by JVM. The java thread states are as follows:</p>
<ol>
<li><strong>New -</strong> The thread is in new state if you create an instance of Thread class but before the invocation of start() method.</li>
<li><strong>Runnable -</strong> The thread is in runnable state after invocation of start() method, but the thread scheduler has not selected it to be the running thread.</li>
<li><strong>Running -</strong> The thread is in running state if the thread scheduler has selected it.</li>
<li><strong>Non-Runnable (Blocked) -</strong> This is the state when the thread is still alive, but is currently not eligible to run.</li>
<li><strong>Terminated -</strong> A thread is in terminated or dead state when its run() method exits.</li>
</ol>
<p><strong>NOTE :</strong> According to sun, there is only 4 states in thread life cycle in java new, runnable, non-runnable and terminated. There is no running state.</p>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/33823420-15edbc42-de81-11e7-9785-79e99b7b3a11.png"><img src="https://user-images.githubusercontent.com/2780145/33823420-15edbc42-de81-11e7-9785-79e99b7b3a11.png" alt="Java Thread Life Cycle" style="max-width:100%;"></a></p>
<h2><a id="user-content-creating-a-thread" class="anchor" aria-hidden="true" href="#creating-a-thread"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Creating a Thread</h2>
<p><strong>There are two ways to create a thread:</strong></p>
<ol>
<li>By extending Thread class</li>
<li>By implementing Runnable interface.</li>
</ol>
<p><strong>Thread class:</strong>
Thread class provide constructors and methods to create and perform operations on a thread.Thread class extends Object class and implements Runnable interface.</p>
<p><strong>Commonly used Constructors of Thread class:</strong></p>
<ul>
<li>Thread()</li>
<li>Thread(String name)</li>
<li>Thread(Runnable r)</li>
<li>Thread(Runnable r,String name)</li>
</ul>
<p><strong>Commonly used methods of Thread class:</strong></p>
<ol>
<li><strong>public void run():  </strong> is used to perform action for a thread.</li>
<li><strong>public void start():  </strong>starts the execution of the thread.JVM calls the run() method on the thread.</li>
<li><strong>public void sleep(long miliseconds):  </strong> Causes the currently executing thread to sleep (temporarily cease execution) for the specified number of milliseconds.</li>
<li><strong>public void join():  </strong>waits for a thread to die.</li>
<li><strong>public void join(long miliseconds):  </strong>waits for a thread to die for the specified miliseconds.</li>
<li><strong>public int getPriority():  </strong>returns the priority of the thread.</li>
<li><strong>public int setPriority(int priority):  </strong>changes the priority of the thread.</li>
<li><strong>public String getName():  </strong>returns the name of the thread.</li>
<li><strong>public void setName(String name):  </strong>changes the name of the thread.</li>
<li><strong>public Thread currentThread():  </strong>returns the reference of currently executing thread.</li>
<li><strong>public int getId():  </strong>returns the id of the thread.</li>
<li><strong>public Thread.State getState():  </strong>returns the state of the thread.</li>
<li><strong>public boolean isAlive():  </strong>tests if the thread is alive.</li>
<li><strong>public void yield():  </strong>causes the currently executing thread object to temporarily pause and allow other threads to execute.</li>
<li><strong>public void suspend():  </strong>is used to suspend the thread(depricated).</li>
<li><strong>public void resume():  </strong>is used to resume the suspended thread(depricated).</li>
<li><strong>public void stop():  </strong>is used to stop the thread(depricated).</li>
<li><strong>public boolean isDaemon():  </strong>tests if the thread is a daemon thread.</li>
<li><strong>public void setDaemon(boolean b):  </strong>marks the thread as daemon or user thread.</li>
<li><strong>public void interrupt():  </strong>interrupts the thread.</li>
<li><strong>public boolean isInterrupted():  </strong>tests if the thread has been interrupted.</li>
<li><strong>public static boolean interrupted():  </strong>tests if the current thread has been interrupted.</li>
</ol>
<p><strong>Runnable interface:</strong>
The Runnable interface should be implemented by any class whose instances are intended to be executed by a thread. Runnable interface have only one method named run(). <strong>public void run():</strong> is used to perform action for a thread.</p>
<p><strong>Starting a thread:</strong>
<strong>start()</strong> method of Thread class is used to start a newly created thread. It performs following tasks:</p>
<ul>
<li>A new thread starts(with new callstack).</li>
<li>The thread moves from New state to the Runnable state.</li>
<li>When the thread gets a chance to execute, its target run() method will run.</li>
</ul>
<h2><a id="user-content-creating-thread-codes-" class="anchor" aria-hidden="true" href="#creating-thread-codes-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Creating Thread Codes :</h2>
<ol>
<li>Thread Example by extending Thread class</li>
</ol>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">Multi</span> <span class="pl-k">extends</span> <span class="pl-e">Thread</span>{  
<span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">run</span>(){  
<span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>thread is running...<span class="pl-pds">"</span></span>);  
}  
<span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-smi">String</span> <span class="pl-v">args</span>[]){  
<span class="pl-smi">Multi</span> t1<span class="pl-k">=</span><span class="pl-k">new</span> <span class="pl-smi">Multi</span>();  
t1<span class="pl-k">.</span>start();  
 }  
}  </pre></div>
<ol start="2">
<li>Thread Example by implementing Runnable interface</li>
</ol>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">Multi3</span> <span class="pl-k">implements</span> <span class="pl-e">Runnable</span>{  
<span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">run</span>(){  
<span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>thread is running...<span class="pl-pds">"</span></span>);  
}  
  
<span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-smi">String</span> <span class="pl-v">args</span>[]){  
<span class="pl-smi">Multi3</span> m1<span class="pl-k">=</span><span class="pl-k">new</span> <span class="pl-smi">Multi3</span>();  
<span class="pl-smi">Thread</span> t1 <span class="pl-k">=</span><span class="pl-k">new</span> <span class="pl-smi">Thread</span>(m1);  
t1<span class="pl-k">.</span>start();  
 }  
} </pre></div>
<h2><a id="user-content-thread-scheduler-in-java" class="anchor" aria-hidden="true" href="#thread-scheduler-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Thread Scheduler in Java</h2>
<p>Thread scheduler in java is the part of the JVM that decides which thread should run. There is no guarantee that which runnable thread will be chosen to run by the thread scheduler. Only one thread at a time can run in a single process. The thread scheduler mainly uses preemptive or time slicing scheduling to schedule the threads.</p>
<p><strong>Difference between preemptive scheduling and time slicing</strong>
Under preemptive scheduling, the highest priority task executes until it enters the waiting or dead states or a higher priority task comes into existence. Under time slicing, a task executes for a predefined slice of time and then reenters the pool of ready tasks. The scheduler then determines which task should execute next, based on priority and other factors.</p>
<p><strong>NOTE :</strong>
We cannot start a thread twice. After starting a thread, it can never be started again. If you does so, an IllegalThreadStateException is thrown the moment it is started for the second time.</p>
<h2><a id="user-content-sleep-method-in-java" class="anchor" aria-hidden="true" href="#sleep-method-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>sleep() method in Java</h2>
<p>The sleep() method of Thread class is used to sleep a thread for the specified amount of time.</p>
<p><strong>The Thread class provides two methods for sleep :</strong></p>
<ol>
<li>public static void sleep(long miliseconds)throws InterruptedException</li>
<li>public static void sleep(long miliseconds, int nanos)throws InterruptedException</li>
</ol>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">Thread</span><span class="pl-k">.</span>sleep(<span class="pl-c1">500</span>)</pre></div>
<p>At a time only one thread is executed. If you sleep a thread for the specified time,the thread shedular picks up another thread and so on.</p>
<h2><a id="user-content-run-method-in-java" class="anchor" aria-hidden="true" href="#run-method-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>run() method in Java</h2>
<p>In Java, Each thread starts in a separate call stack. Invoking the run() method from main thread, the run() method goes onto the current call stack rather than at the beginning of a new call stack.</p>
<p><strong>Problem if you use run() directly instead of start() "</strong>
There is no context-switching in the below program because here t1 and t2 will be treated as normal object not thread object.
Output will be : 1 2 3 4 5 1 2 3 4 5         (One object will finish before starting next)</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">TestCallRun</span> <span class="pl-k">extends</span> <span class="pl-e">Thread</span>{  
 <span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">run</span>(){  
  <span class="pl-k">for</span>(<span class="pl-k">int</span> i<span class="pl-k">=</span><span class="pl-c1">1</span>;i<span class="pl-k">&lt;</span><span class="pl-c1">5</span>;i<span class="pl-k">++</span>){  
    <span class="pl-k">try</span>{<span class="pl-smi">Thread</span><span class="pl-k">.</span>sleep(<span class="pl-c1">500</span>);}<span class="pl-k">catch</span>(<span class="pl-smi">InterruptedException</span> e){<span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(e);}  
    <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(i);  
  }  
 }  
 <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-smi">String</span> <span class="pl-v">args</span>[]){  
  <span class="pl-smi">TestCallRun2</span> t1<span class="pl-k">=</span><span class="pl-k">new</span> <span class="pl-smi">TestCallRun2</span>();  
  <span class="pl-smi">TestCallRun2</span> t2<span class="pl-k">=</span><span class="pl-k">new</span> <span class="pl-smi">TestCallRun2</span>();  
   
  t1<span class="pl-k">.</span>run();  
  t2<span class="pl-k">.</span>run();  
 }  
} } }  </pre></div>
<h2><a id="user-content-join-method-in-java" class="anchor" aria-hidden="true" href="#join-method-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>join() method in Java</h2>
<p>Java Thread <strong>join()</strong> method can be used to pause the current thread execution, until the specified thread is dead.</p>
<p><strong>There are three join methods :</strong></p>
<ol>
<li>public void join()</li>
<li>public void join(long millis)</li>
<li>public void join(long millis, int nanos)</li>
</ol>
<p><strong>Examples :</strong></p>
<div class="highlight highlight-source-java"><pre>t1<span class="pl-k">.</span>join();   \\<span class="pl-smi">Current</span> thread will be paused, until t1 is dead. (t1 will start executing)</pre></div>
<div class="highlight highlight-source-java"><pre>t1<span class="pl-k">.</span>join(<span class="pl-c1">1500</span>);  \\<span class="pl-smi">Current</span> thread will be paused, t1 will execute <span class="pl-k">for</span> <span class="pl-c1">1500</span> milliseconds.</pre></div>
<h2><a id="user-content-naming-thread" class="anchor" aria-hidden="true" href="#naming-thread"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Naming Thread</h2>
<p>The Thread class provides methods to change and get the name of a thread. By default, each thread has a name i.e. thread-0, thread-1 and so on. But, we can change the name of the thread by using setName() method.</p>
<ul>
<li><strong>public String getName():</strong> is used to get the name of a thread.</li>
</ul>
<div class="highlight highlight-source-java"><pre>t1<span class="pl-k">.</span>getName()</pre></div>
<ul>
<li><strong>public void setName(String name):</strong> is used to change the name of a thread.</li>
</ul>
<div class="highlight highlight-source-java"><pre>t1<span class="pl-k">.</span>setName(<span class="pl-s"><span class="pl-pds">"</span>My sweet thread<span class="pl-pds">"</span></span>); </pre></div>
<p>Getting the Current Thread
<strong>public static Thread currentThread():</strong>
The currentThread() method returns a reference of currently executing thread.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">void</span> run(){ 
 <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-smi">Thread</span><span class="pl-k">.</span>currentThread()<span class="pl-k">.</span>getName());
}  </pre></div>
<h2><a id="user-content-priority-of-a-thread" class="anchor" aria-hidden="true" href="#priority-of-a-thread"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Priority of a Thread</h2>
<p>Each thread have a priority. Priorities are represented by a number between 1 and 10. In most cases, thread schedular schedules the threads according to their priority (known as preemptive scheduling). But it is not guaranteed because it depends on JVM specification that which scheduling it chooses.</p>
<p>The 3 constants defined in Thread class:</p>
<ul>
<li>public static int MIN_PRIORITY</li>
<li>public static int NORM_PRIORITY</li>
<li>public static int MAX_PRIORITY</li>
</ul>
<p>Default priority of a thread is 5 (NORM_PRIORITY). The value of MIN_PRIORITY is 1 and the value of MAX_PRIORITY is 10.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>thread priority is:<span class="pl-pds">"</span></span><span class="pl-k">+</span>t1<span class="pl-k">.</span>getPriority()); </pre></div>
<div class="highlight highlight-source-java"><pre>t1<span class="pl-k">.</span>setPriority(<span class="pl-smi">Thread</span><span class="pl-c1"><span class="pl-k">.</span>MIN_PRIORITY</span>);  </pre></div>
<h2><a id="user-content-daemon-thread" class="anchor" aria-hidden="true" href="#daemon-thread"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Daemon Thread</h2>
<p>Daemon thread in java is a service provider thread that provides services to the user thread. It has no role in life than to serve user threads. Its life depends on user threads i.e. when all the user threads dies, JVM terminates this thread automatically. It is a low priority thread.</p>
<p>There are many java daemon threads running automatically e.g. gc, finalizer etc.</p>
<p><strong>NOTE :</strong> You can see all the detail by typing the jconsole in the command prompt. The jconsole tool provides information about the loaded classes, memory usage, running threads etc.</p>
<p><strong>Methods for Daemon Thread:</strong></p>
<ul>
<li><strong>public void setDaemon(boolean status):</strong> is used to mark the current thread as daemon thread or user thread.</li>
</ul>
<div class="highlight highlight-source-java"><pre>t1<span class="pl-k">.</span>setDaemon(<span class="pl-c1">true</span>);   <span class="pl-c"><span class="pl-c">//</span>Now, t1 is a daemon thread  </span>
t1<span class="pl-k">.</span>start()</pre></div>
<ul>
<li><strong>public boolean isDaemon():</strong> is used to check that current is daemon.</li>
</ul>
<div class="highlight highlight-source-java"><pre><span class="pl-k">if</span>(t1<span class="pl-k">.</span>isDaemon()) {
 <span class="pl-c1">...</span>
}</pre></div>
<p>If you want to make a user thread as Daemon, it must not be started otherwise it will throw IllegalThreadStateException.</p>
<div class="highlight highlight-source-java"><pre>t1<span class="pl-k">.</span>start();  
t1<span class="pl-k">.</span>setDaemon(<span class="pl-c1">true</span>);     <span class="pl-c"><span class="pl-c">//</span>will Throw Exception Here  </span></pre></div>
<h2><a id="user-content-java-thread-pool" class="anchor" aria-hidden="true" href="#java-thread-pool"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Java Thread Pool</h2>
<p>Java Thread pool represents a group of worker threads that are waiting for the job and reuse many times.
In case of thread pool, a group of fixed size threads are created. A thread from the thread pool is pulled out and assigned a job by the service provider. After completion of the job, thread is contained in the thread pool again.</p>
<p><strong>Advantage of Java Thread Pool is Better performance.</strong> It saves time because there is no need to create new thread.</p>
<p><strong>Real time usage:</strong> It is used in Servlet and JSP where container creates a thread pool to process the request.</p>
<p><strong>Example Syntax:</strong></p>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">ExecutorService</span> executor <span class="pl-k">=</span> <span class="pl-smi">Executors</span><span class="pl-k">.</span>newFixedThreadPool(<span class="pl-c1">5</span>);  <span class="pl-c"><span class="pl-c">//</span>creating a pool of 5 threads </span></pre></div>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">Runnable</span> worker <span class="pl-k">=</span> <span class="pl-k">new</span> ...
executor.execute(worker);   <span class="pl-c"><span class="pl-c">//</span>calling execute method of ExecutorService  </span></pre></div>
<h2><a id="user-content-threadgroup-class-in-java" class="anchor" aria-hidden="true" href="#threadgroup-class-in-java"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>ThreadGroup Class in Java</h2>
<p>Java provides a convenient way to group multiple threads in a single object. In such way, we can suspend, resume or interrupt group of threads by a single method call. Java thread group is implemented by java.lang.ThreadGroup class.</p>
<p><strong>NOTE :</strong> Now suspend(), resume() and stop() methods are <strong>deprecated</strong>.</p>
<p><strong>Constructors of ThreadGroup class :</strong></p>
<table>
<tbody><tr><th>No.</th><th>Constructor</th><th>Description</th></tr>
<tr><td>1)</td><td>ThreadGroup(String name)</td><td>creates a thread group with given name.</td></tr>
<tr><td>2)</td><td>ThreadGroup(ThreadGroup parent, String name)</td><td>creates a thread group with given parent group and name.</td></tr>
</tbody></table>
<p><strong>Important methods of ThreadGroup class :</strong></p>
<table>
<tbody><tr><th>No.</th><th>Method</th><th>Description</th></tr>
<tr><td>1)</td><td>int activeCount()</td><td>returns no. of threads running in current group.</td></tr>
<tr><td>2)</td><td>int activeGroupCount()</td><td>returns a no. of active group in this thread group.</td></tr>
<tr><td>3)</td><td>void destroy()</td><td>destroys this thread group and all its sub groups.</td></tr>
<tr><td>4)</td><td>String getName()</td><td>returns the name of this group.</td></tr>
<tr><td>5)</td><td>ThreadGroup getParent()</td><td>returns the parent of this group.</td></tr>
<tr><td>6)</td><td>void interrupt()</td><td>interrupts all threads of this group.</td></tr>
<tr><td>7)</td><td>void list()</td><td>prints information of this group to standard console.</td></tr>
</tbody></table>
<p><strong>Creating group of threads :</strong></p>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">ThreadGroup</span> tg1 <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">ThreadGroup</span>(<span class="pl-s"><span class="pl-pds">"</span>Group A<span class="pl-pds">"</span></span>);   
<span class="pl-smi">Thread</span> t1 <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">Thread</span>(tg1,<span class="pl-k">new</span> <span class="pl-smi">MyRunnable</span>(),<span class="pl-s"><span class="pl-pds">"</span>one<span class="pl-pds">"</span></span>);     
<span class="pl-smi">Thread</span> t2 <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">Thread</span>(tg1,<span class="pl-k">new</span> <span class="pl-smi">MyRunnable</span>(),<span class="pl-s"><span class="pl-pds">"</span>two<span class="pl-pds">"</span></span>);     
<span class="pl-smi">Thread</span> t3 <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">Thread</span>(tg1,<span class="pl-k">new</span> <span class="pl-smi">MyRunnable</span>(),<span class="pl-s"><span class="pl-pds">"</span>three<span class="pl-pds">"</span></span>);    </pre></div>
<p>Now all 3 threads belong to one group. Here, tg1 is the thread group name, MyRunnable is the class that implements Runnable interface and "one", "two" and "three" are the thread names.</p>
<p>Now we can interrupt all threads by a single line of code only.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">Thread</span><span class="pl-k">.</span>currentThread()<span class="pl-k">.</span>getThreadGroup()<span class="pl-k">.</span>interrupt();  </pre></div>
<h2><a id="user-content-java-shutdown-hook" class="anchor" aria-hidden="true" href="#java-shutdown-hook"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Java Shutdown Hook</h2>
<p>The shutdown hook can be used to perform cleanup resource or save the state when JVM shuts down normally or abruptly. Performing clean resource means closing log file, sending some alerts or something else. So if you want to execute some code before JVM shuts down, use shutdown hook.</p>
<p><strong>The JVM shuts down when:</strong>
user presses ctrl+c on the command prompt, System.exit(int) method is invoked, user logoff, shutdown, etc.</p>
<p>The <strong>addShutdownHook()</strong> method of Runtime class is used to register the thread with the Virtual Machine.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">void</span> addShutdownHook(<span class="pl-smi">Thread</span> hook){}  </pre></div>
<p>The object of Runtime class can be obtained by calling the static factory method getRuntime()</p>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">Runtime</span> r <span class="pl-k">=</span> <span class="pl-smi">Runtime</span><span class="pl-k">.</span>getRuntime();</pre></div>
<p><strong>Factory method:</strong> The method that returns the instance of a class is known as factory method.</p>
<p><strong>NOTE:</strong> The shutdown sequence can be stopped by invoking the halt(int) method of Runtime class.</p>
<h2><a id="user-content-multitask" class="anchor" aria-hidden="true" href="#multitask"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Multitask</h2>
<p>Each thread run in a separate <strong>callstack</strong>.</p>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/35023526-11302878-fb61-11e7-942a-da830e4cd714.JPG"><img src="https://user-images.githubusercontent.com/2780145/35023526-11302878-fb61-11e7-942a-da830e4cd714.JPG" alt="callstack" style="max-width:100%;"></a></p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">TestMultitasking1</span> <span class="pl-k">extends</span> <span class="pl-e">Thread</span>{  
 <span class="pl-k">public</span> <span class="pl-k">void</span> <span class="pl-en">run</span>(){  
   <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>task one<span class="pl-pds">"</span></span>);  
 }  
 <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-smi">String</span> <span class="pl-v">args</span>[]){  
  <span class="pl-smi">TestMultitasking1</span> t1<span class="pl-k">=</span><span class="pl-k">new</span> <span class="pl-smi">TestMultitasking1</span>();  
  <span class="pl-smi">TestMultitasking1</span> t2<span class="pl-k">=</span><span class="pl-k">new</span> <span class="pl-smi">TestMultitasking1</span>();    
  t1<span class="pl-k">.</span>start();  
  t2<span class="pl-k">.</span>start();    
 }  } </pre></div>
<h2><a id="user-content-java-garbage-collection" class="anchor" aria-hidden="true" href="#java-garbage-collection"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Java Garbage Collection</h2>
<p>In Java, garbage means unreferenced objects. Garbage Collection is process of reclaiming the runtime unused memory automatically. In other words, it is a way to destroy the unused objects. To do so, we were using free() function in C language and delete() in C++. But, in java it is performed automatically. So, java provides better memory management.</p>
<p><strong>Advantage of Garbage Collection:</strong></p>
<ul>
<li>It makes java <strong>memory efficient</strong> because garbage collector removes the unreferenced objects from heap memory.</li>
<li>It is <strong>automatically done</strong> by the garbage collector(a part of JVM) so we don't need to make extra efforts.</li>
</ul>
<p><strong>How an object is unreferenced:</strong></p>
<ul>
<li>By nulling the reference</li>
</ul>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">Employee</span> e<span class="pl-k">=</span><span class="pl-k">new</span> <span class="pl-smi">Employee</span>();  
e<span class="pl-k">=</span><span class="pl-c1">null</span>;  </pre></div>
<ul>
<li>By assigning a reference to another</li>
</ul>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">Employee</span> e1<span class="pl-k">=</span><span class="pl-k">new</span> <span class="pl-smi">Employee</span>();  
<span class="pl-smi">Employee</span> e2<span class="pl-k">=</span><span class="pl-k">new</span> <span class="pl-smi">Employee</span>();  
e1<span class="pl-k">=</span>e2;    <span class="pl-c"><span class="pl-c">//</span>now, the first object referred by e1 is available for garbage collection</span></pre></div>
<ul>
<li>By annonymous object</li>
</ul>
<div class="highlight highlight-source-java"><pre><span class="pl-k">new</span> <span class="pl-smi">Employee</span>();  </pre></div>
<ul>
<li>etc.</li>
</ul>
<p><strong>finalize() method</strong>
The finalize() method is invoked each time before the object is garbage collected. This method can be used to perform cleanup processing. This method is defined in Object class as:</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">protected</span> <span class="pl-k">void</span> finalize(){}  </pre></div>
<p><strong>NOTE :</strong> The Garbage collector of JVM collects only those objects that are created by new keyword. So if you have created any object without new, you can use finalize method to perform cleanup processing (destroying remaining objects).</p>
<p><strong>gc() method</strong>
The gc() method is used to invoke the garbage collector to perform cleanup processing. The gc() is found in System and Runtime classes. This method is defined in System class as:</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> gc(){}  </pre></div>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">System</span><span class="pl-k">.</span>gc();    <span class="pl-c"><span class="pl-c">//</span> explicitely invoking the garbage collector</span></pre></div>
<p><strong>NOTE :</strong> Garbage collection is performed by a daemon thread called Garbage Collector(GC). This thread calls the finalize() method before object is garbage collected.</p>
<p><strong>NOTE :</strong>  Neither finalization nor garbage collection is guaranteed.</p>
<h2><a id="user-content-java-runtime-class" class="anchor" aria-hidden="true" href="#java-runtime-class"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Java Runtime Class</h2>
<p><strong>Java Runtime class is used to interact with java runtime environment</strong>. Java Runtime class provides methods to execute a process, invoke GC, get total and free memory etc. There is only one instance of java.lang.Runtime class is available for one java application. The <strong>Runtime.getRuntime()</strong> method returns the singleton instance of Runtime class.</p>
<p><strong>Important methods of Java Runtime class :</strong></p>
<table>
<tbody><tr><th>No.</th><th>Method</th><th>Description</th></tr>
<tr><td>1)</td><td>public static Runtime getRuntime()</td><td>returns the instance of Runtime class.</td></tr>
<tr><td>2)</td><td>public void exit(int status)</td><td>terminates the current virtual machine.</td></tr>
<tr><td>3)</td><td>public void addShutdownHook(Thread hook)</td><td>registers new hook thread.</td></tr>
<tr><td>4)</td><td>public Process exec(String command)throws IOException</td><td>executes given command in a separate process.</td></tr>
<tr><td>5)</td><td>public int availableProcessors()</td><td>returns no. of available processors.</td></tr>
<tr><td>6)</td><td>public long freeMemory()</td><td>returns amount of free memory in JVM.</td></tr>
<tr><td>7)</td><td>public long totalMemory()</td><td>returns amount of total memory in JVM.</td></tr>
</tbody></table>
<h2><a id="user-content-java-runtime-exec-method" class="anchor" aria-hidden="true" href="#java-runtime-exec-method"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Java Runtime exec() method</h2>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">Runtime1</span>{  
 <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-smi">String</span> <span class="pl-v">args</span>[])<span class="pl-k">throws</span> <span class="pl-smi">Exception</span>{  
  <span class="pl-smi">Runtime</span><span class="pl-k">.</span>getRuntime()<span class="pl-k">.</span>exec(<span class="pl-s"><span class="pl-pds">"</span>notepad<span class="pl-pds">"</span></span>);  <span class="pl-c"><span class="pl-c">//</span> Will open a new notepad  </span>
 }  
}  </pre></div>
<p><strong>Shutdown system in Java :</strong></p>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">Runtime</span><span class="pl-k">.</span>getRuntime()<span class="pl-k">.</span>exec(<span class="pl-s"><span class="pl-pds">"</span>shutdown -s -t 0<span class="pl-pds">"</span></span>);  <span class="pl-c"><span class="pl-c">//</span> Shutdown</span></pre></div>
<p>You can use shutdown -s command to shutdown system. For windows OS, you need to provide full path of shutdown command e.g. c:\Windows\System32\shutdown. Here you can use -s switch to shutdown system, -r switch to restart system and -t switch to specify time delay.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">Runtime</span><span class="pl-k">.</span>getRuntime()<span class="pl-k">.</span>exec(<span class="pl-s"><span class="pl-pds">"</span>c:<span class="pl-cce">\\</span>Windows<span class="pl-cce">\\</span>System32<span class="pl-cce">\\</span>shutdown -s -t 0<span class="pl-pds">"</span></span>);  <span class="pl-c"><span class="pl-c">//</span> Windows Shutdown</span></pre></div>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">Runtime</span><span class="pl-k">.</span>getRuntime()<span class="pl-k">.</span>exec(<span class="pl-s"><span class="pl-pds">"</span>shutdown -r -t 0<span class="pl-pds">"</span></span>);  <span class="pl-c"><span class="pl-c">//</span> Restart</span></pre></div>
<p><strong>Runtime availableProcessors() method :</strong></p>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-smi">Runtime</span><span class="pl-k">.</span>getRuntime()<span class="pl-k">.</span>availableProcessors());</pre></div>
<p><strong>Runtime freeMemory() and totalMemory() method :</strong></p>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Total Memory: <span class="pl-pds">"</span></span><span class="pl-k">+</span><span class="pl-smi">Runtime</span><span class="pl-k">.</span>totalMemory());  
<span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Free Memory: <span class="pl-pds">"</span></span><span class="pl-k">+</span><span class="pl-smi">Runtime</span><span class="pl-k">.</span>freeMemory());  </pre></div>
</article>