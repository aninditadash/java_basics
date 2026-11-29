JAVA
====

1.What Is an Immutable Class, Immutable Collections, Java Record, Sealed Classes, Wrapper Classes, Anonymous classes and Lambda expressions
-------------------------------------------------------------------------------------------------------------------------------------------
Immutable class is one whose state cannot be changed after it's created and they are thread-safe. Private and final fields. No setters or other methods can
mutate the values of the fields. Parameterized constructor will initialize all fields and in case of mutable fields, perform a deep copy and then assign
them to respective fields, to prevent external modifications to the internal state. Getter methods for mutable fields should return a deep copy of the 
objects, not the direct references.

Java 9 introduced factory methods to easily create immutable collections, namely List.of(), Set.of(), and Map.of(). Any attempt to add, remove, or modify
elements in these collections after their creation will result in UnsupportedOperationException. Since their state cannot change, are thread-safe.
Arrays.asList() returns a fixed-size List that is backed by the original array. Cannot add or remove elements from the list, but can modify the 
elements which updates the original array. Allows null elements. List.of() returns an immutable List and does not allow null elements.
During the creation of a Set using a factory method, if duplicate elements are passed as parameters, then IllegalArgumentException is thrown at runtime. 
Same for Map if duplicate key is passed.

Java Records introduced in Java 14, are immutable and are used to store data. Often used as DTOs in Java applications. Can contain static fields & methods.

Sealed classes (Java 17), helps to restrict the number of classes that can inherit from a particular class/interface.
- To seal an interface/class, add sealed modifier to its declaration. Sealed classes work with records.
- permits clause specifies the classes that are permitted to either implement the sealed interface or extend the sealed class.
- A permitted subclass must define a modifier, final, sealed or non-sealed. If it is non-sealed, then it’s open for extension.
- All permitted subclasses must belong to the same module as the sealed class and they must explicitly extend the sealed class.
- Sealed classes are also supported by the Reflection API, where two public methods been added to the java.lang.Class: isSealed(),getPermittedSubclasses().

Reflection API is used to examine or modify the behavior of methods, classes, and interfaces at runtime. Required classes provided under java.lang.reflect
package. Reflection gives us information about the class to which an object belongs and also the methods that can be executed by using that object.
Through reflection, we can invoke methods at runtime irrespective of the access specifier used with them. Debugging and testing tools use the property of 
reflection to examine private members of classes.

For each of the eight primitive types in Java, there is a wrapper class that can be used to wrap a primitive value and use it like an object. These wrappers
are useful when we need to put a primitive value into a generic collection, which only accepts reference objects. Autoboxing is the automatic conversion of
primitive datatype to its corresponding wrapper class object, while unboxing is the reverse process, converting a wrapper object back to its primitive type.

Anonymous class is defined and instantiated in the same place. Before Java 8, anonymous classes were used to provide the implementation of a single abstract
method interfaces, like Runnable, now lambdas are used instead (Java 8). Typically used for implementing interfaces or abstract classes on the fly, since
we cannot directly instantiate an interface/abstract class using new keyword.

Lambda expression is a function that we can reference and pass around as an object. Introduces functional style programming in Java. They can use variables
defined in outer scope, such lambdas are called capturing lambdas. They can capture static, instance, and local variables, but only local variables must be
final or effectively final. Method reference is Java 8 construct, used for referencing a method by its name without invoking it. Used for treating methods
as Lambda Expressions.

Functional interface is with a single abstract method (default methods do not count). Instance of it is created using Lambda Expressions instead of using
anonymous class. Traditionally, it was only possible to pass functions in Java using constructs such as functional interfaces or anonymous inner classes.
Java 8 features eased this process, using lambda expressions, method references and predefined functional interfaces.


2.Key differences between == and .equals() in Java, Difference between an Inner Class and a Static Nested Class
---------------------------------------------------------------------------------------------------------------
For primitive data types, == compares the actual values, for object types, == compares the references or memory addresses of the objects. equals() method 
is designed for comparing the content or state of two objects.

Nested class is a class defined inside another class. Fall into two categories: Inner class is one that cant be instantiated without instantiating the
enclosing class first, so an instance of inner class is implicitly bound to outer class instance. Static nested class is one with static modifier.
Can be instantiated as any other class, without binding it to outer class instance.

Final keyword when applied to a class, method, field or a local variable -> Final class cannot be subclassed, final method cannot be overridden in
subclasses, final field has to be initialized in the constructor or initializer block and cannot be modified after that. final variable can be assigned a
value only once and cannot be modified after that.

Can you override a Static Method -> No, we cannot override a static method. We can only override a method if its implementation is determined at runtime
based on the actual instance type (a process known as the dynamic method lookup). Static method implementation is determined at compile time based on the
reference type, so overriding would not make much sense anyway. Although we can add to subclass a static method with the exact same signature as in 
superclass, not technically overriding.


3.Object Type Casting in Java
-----------------------------
Casting from a subclass to a superclass is called Upcasting (implicitly performed by compiler). Casting from a superclass to a subclass (Downcasting, should
be explicitly performed) -> if we want to use the reference variable of type Superclass to invoke a method available only to Subclass (happens at Runtime).

ParentClass parentObj = new ChildClass(); // Upcasting
ChildClass childObj = (ChildClass) parentObj; // Downcasting (can throw ClassCastException at runtime)

If the object being downcasted is not actually an instance of the target subclass, then ClassCastException will be thrown at runtime. instanceof pattern 
matching enhances type safety by integrating type checking and type casting into single expression. Reduces ClassCastException errors and improves code 
clarity.

if (parentObj instanceof ChildClass childObj) { // Pattern matching
    childObj.childMethod(); 
}


4.What is Optional? How can it be used
--------------------------------------
Optional is a new class in Java 8 that encapsulates an optional value, i.e. a value that is either there or not. Main purpose of Optional is to be a 
return type of methods that previously would return null. Helps to handle NullPointerException efficiently. Methods provided by Optional:

isPresent() method -> to check if there is a value inside the Optional object. isEmpty() method -> used to check if no value is present. 
orElseGet() -> if the Optional is empty, Supplier function generates the default value.
orElse() -> Optional is empty, the default value provided as an argument.
ifPresent() method reference -> enables us to run some code on the wrapped value if it’s found to be non-null.


5.Marker interface in java and transient keyword
------------------------------------------------
Built-in marker interfaces are empty interfaces, meaning they declare no methods or constants. Purpose to provide metadata to the Java runtime or compilers 
indicating that a class implementing them possesses certain properties or behaviors. 

Serializable (java.io) -> Indicates that objects of the implementing class can be serialized (converted to bytestream) and deserialized (reconstructed 
from bytestream). Crucial for storing objects in files, transmitting them over networks, etc. Serialization widely used in JPA.

Cloneable (java.lang) -> Indicates that objects of the implementing class can be cloned using the Object.clone() method. If a class does not implement 
Cloneable and its clone() method is called, a CloneNotSupportedException is thrown. 

Remote (java.rmi) -> Identifies an interface whose methods can be invoked from a remote Java Virtual Machine (JVM). This is fundamental for Java Remote 
Method Invocation (RMI), allowing objects in one JVM to call methods on objects in another JVM.

transient keyword: When we mark any variable as transient, then that variable is not serialized. Since transient fields aren't present in the serialized
object, de-serialization process would assign them default values (which are null or 0). Used for derived fields that do not represent the object state
or when we want to store sensitive information and don't want to send it through the network.


6.Describe the Collections Type Hierarchy and sorting collections using Comparable/Comparator
---------------------------------------------------------------------------------------------
Iterable interface represents any collection that can be iterated using the for-each loop. Collection interface inherits from Iterable and adds generic 
methods -> checking if an element is present in a collection, adding/removing elements from collection, determining its size etc.

List, Set, and Queue interfaces inherit from Collection interface.
List -> ordered collection, elements accessed by their index. Set -> unordered collection with distinct elements.
Queue -> collection with additional methods for adding, removing and examining elements, useful for holding elements prior to processing.
Map interface part of collection framework, but does not extend Collection, because collections and mappings are hard to gather under a common abstraction.
Map interface represents a key-value data structure with unique keys and value for each key.

Difference between Linkedlist and Arraylist:
Arraylist -> Element Access -> O(1). Insert/Remove: O(n). Search element: O(n). Faster read, but slower insert/delete.
Linkedlist -> Single elements are put into Node objects that have references to previous and next Node. Large memory overhead, due to creation of Node
objects. Insert/Delete at head/tail: O(1), other position is O(n). Access element / search element: O(n). Fast for insert/delete, slower for read.

Comparable defines natural ordering of objects within the class using compareTo() method and modifies original class, whereas Comparator defines external 
or custom sorting logic using compare() method and does not modify original class.

Both HashSet and TreeSet classes implement the Set interface. Additionally, TreeSet implements the NavigableSet interface. NavigableSet extends SortedSet
interface which helps maintain elements in a sorted order and also ensure uniqueness. HashSet internally based on a HashMap, TreeSet by a TreeMap instance.
TreeSet uses a self-balancing binary search tree. HashSet does not guarantee specific order of elements, whereas TreeSet stores elements in a sorted 
order, either the natural ordering of the elements (if they implement Comparable) or based on a custom Comparator provided during TreeSet creation.
HashSet allows one null element, treeSet does not allow null elements.

Add, remove, and contains -> O(1), assuming a good hash function (HashSet). TreeSet offers logarithmic-time complexity O(log n) -> basic operations. 
HashSet uses the hashCode() and equals() methods for object comparison and determining uniqueness. TreeSet uses the compareTo() method (for Comparable 
objects) or the compare() method of a Comparator for object ordering and determining uniqueness.


7.What is a Stream? How does it differ from a Collection
--------------------------------------------------------
A Collection is an in-memory data structure that stores elements, where we can perform operations like search, sort, insert, update or delete. On the 
other hand, A Stream (introduced in Java 8) is used to process collections of objects. It represents a sequence of elements and allows you to chain methods
to produce results without changing the original collection. Designed to make collection processing simple and concise. Streams are  lazily loaded and 
processed.

Stream operations can be combined into pipelines to process streams, they are either intermediate or terminal. Intermediate operations return the Stream 
itself, allowing for further operations on it. These operations are always lazy, i.e. they do not process the stream until terminal is called. Terminal 
operations terminate the pipeline and initiate stream processing. The stream is passed through all intermediate operations during terminal operation call.
e.g. peek() primarily intended for debugging or logging purposes is an intermediate operation, whereas forEach() is a terminal operation, used to perform 
an action on each element of the stream. filter() used to evaluate each element in a stream using a predicate. If predicate evaluates to true, the element
is included in the resulting stream. Terminal operations include operations like forEach, reduce, collect, sum. collect method transforms the elements of
a stream into a different kind of result (List, Map, Integer, etc.)

Difference Between Map and flatMap stream operation -> map: It transforms each element in the stream using the given function. It is a one-to-one mapping.
flatMap: It helps in converting one type of stream element into another type and flattens the Stream of Streams into a Stream.

How does the Stream API handle parallelism in Java 8 -> https://www.geeksforgeeks.org/java/what-is-java-parallel-streams/


8.Describe various implementations of the Map Interface and their usecases
--------------------------------------------------------------------------
HashMap: Does not guarantee any specific order of elements. Offers O(1) for basic operations like get(), put(), remove(), containsKey() in the average 
case. In worst case, if hash collisions are frequent, performance can degrade to O(n). Allows one null key and multiple null values. Based on hash table.

LinkedHashMap: similar to HashMap, maintains the insertion order of elements. O(1) for basic operations, but has a slight overhead due to maintaining a
doubly-linked list for order preservation.

TreeMap: Stores elements in a red-black tree structure in a sorted order based on the natural ordering of keys or by a custom Comparator provided during 
creation. O(log n) or basic operations like get(), put(), and remove(). Does not allow null keys but permits multiple null values.

Hashtable class has been in Java since version 1.0. It is not deprecated but is mostly considered obsolete. It is a thread-safe HashMap, but unlike 
ConcurrentHashMap, all its methods are simply synchronized. Does not allow null values.


9.Class Loaders in Java
-----------------------
The Java ClassLoader is an integral part of the JRE that dynamically loads Java classes into the JVM. The Java run time system does not need to know about 
files and file systems because of classloaders. Java classes aren’t loaded into memory all at once, but when required by an application.
Bootstrap ClassLoader -> responsible for initiating the JVM's operations.
Platform Class Loader -> responsible for loading platform-specific extensions from the JDK's module system.
System/Application ClassLoader -> responsible for loading classes from the application's classpath.


10.JVM Garbage Collectors
-------------------------
Garbage Collection tracks each and every object available in the JVM heap space, and removes the unused ones. Works in two steps, Mark and Sweep:
Mark phase –> this is where the garbage collector identifies which pieces of memory are in use and which aren’t.
Sweep phase –> this step removes objects identified during the “mark” phase.

JVM has four types of GC implementations: Serial Garbage Collector, Parallel Garbage Collector, G1 Garbage Collector, Z Garbage Collector.

Serial Garbage Collector -> simplest GC implementation, works with a single thread. It freezes all application threads when it runs. Not suitable for 
multi-threaded applications, like server environments.

Parallel Garbage Collector -> default JVM GC from Java 5 until Java 8. Unlike Serial GC, it uses multiple threads for managing heap space, but it also 
freezes other application threads when it runs.

G1 Garbage Collector -> G1 (Garbage First) Garbage Collector is designed for applications running on multi-processor machines with large memory space.
G1 collector partitions the heap into a set of equal-sized heap regions, each a contiguous range of virtual memory. G1 has a global marking phase to
determine the liveness of objects throughout the heap. After the mark phase, G1 knows which regions are mostly empty. It collects in these areas first,
which usually yields a significant amount of free space (Sweeping). That's why it is called Garbage-First.

Z Garbage Collector -> ZGC is a scalable low-latency garbage collector (Java 15). ZGC performs all expensive work concurrently, without stopping the 
execution of application threads for more than 10 ms. Similar to G1, ZGC also partitions the heap into heap regions, but they can have different sizes.


11.Describe the JVM memory structure (Heap, Stack, Metaspace)
-------------------------------------------------------------
The memory area created by JVM is destroyed only when the JVM exits. Data areas of thread are created during thread instantiation and destroyed when the 
thread exits. JVM Memory Structure is divided into heap area, stack area, method area, PC Registers etc.

Stack Memory used for static memory allocation and thread execution. It contains primitive values specific to methods and object references. Access to this
memory is in LIFO order. Call a new method -> creates a new block on top of stack (containing method variables) -> when this method finishes execution
-> corresponding stack frame is flushed -> flow goes back to the calling method. java.lang.StackOverFlowError. Access to this memory is fast when 
compared to heap memory. This memory is threadsafe, as each thread operates in its own stack.

Heap space is used for the dynamic memory allocation of Java objects and JRE classes at runtime. New objects created in heap space, their references stored 
in stack memory  The heap is created when the JVM starts. The heap is generally divided into two parts.

Young Generation: All new objects are allocated in this memory. Minor Garbage Collection performed when this memory gets filled.
Old or Tenured Generation: All long lived objects which have survived many rounds of minor garbage collection is stored in this area. Major Garbage 
Collection is performed when this memory gets filled.

Apart from the heap memory, JVM also contains another type of memory which is called as Permanent Generation or "PermGen". It is a special space in java 
heap which is separated from the main memory. This memory also stores the application metadata required by the JVM. Here, garbage collection also happens
like any other part of the memory. String pool was also part of this memory before Java 7. Disadvantage of PermGen is its limited size which often leads 
to OutOfMemoryError. the garbage collector is not efficient enough to clean the memory here. Due to these problems, PermGen has been completely removed in 
Java 8. Meta Space has been introduced, it grows automatically by default. Here, garbage collection is automatically triggered when the class metadata 
usage reaches its maximum metaspace size.  


12.What are memory leaks in Java? How can you detect and prevent them
---------------------------------------------------------------------
Memory Leak is a situation where there are objects present in the heap that are no longer used, but the garbage collector is unable to remove them. 
Two types of objects reside in Heap memory, referenced, still have active references within the application and unreferenced, that don’t have any active
references. GC only removes unreferenced objects periodically. This is where memory leaks can occur. Types of Memory Leaks in Java:

Memory Leak Through static Fields -> static fields have a life that matches the entire lifetime of the running application. Minimize the use of static 
variables. When using singletons, rely upon an implementation that lazily loads the object.
Through Unclosed Resources -> open connections left from the resources consumes memory. Always use finally block to close resources or make use of the 
try-with-resources block.
Inner Classes That Reference Outer Classes -> Every non-static Inner Class has an implicit reference to its containing class. If we use inner class object
in application, and outer object goes out of scope, it won’t be garbage collected, because inner class object holds a reference outer class object.
same happens in the case of anonymous classes. However, modern GCs like ZGC use root references to find unreachable objects. Since the references are found
from the root, this helps solve the problem of the cyclic references where object A references object B and object B references Object A.


13.HashMap performance
----------------------
Performance of a hash map is affected by two parameters: Initial Capacity and Load Factor. Capacity is the number of buckets or the underlying array length
and the initial capacity is capacity during creation (16 default). Load factor or LF, is a measure of how full the hash map should be after adding some 
values before it is resized. Default 0.75. When the number of hash map entries exceeds the product of LF and capacity, then rehashing occurs i.e. another 
internal array is created with twice the size of the initial one and all entries are moved over to new bucket locations in the new array.


14.hashCode() and equals() in Java
----------------------------------
The `hashCode()` and equals() contract ensures that if two objects are equal by equals(), they must have the same hashCode(). This consistency is vital 
for hash-based collections like HashMap and HashSet to function correctly. hashCode() returns an integer value, generated by a hashing algorithm. 
Objects that are equal (according to their equals()) must return the same hash code. However, different objects do not need to return different hash codes. 
The general contract of hashCode() states:

- Whenever it is invoked on the same object more than once during an execution of a Java application, hashCode() must consistently return the same 
value, provided no information used in equals() is modified. 
- If two objects are equal according to the equals() method, calling hashCode() method on each of the two objects must produce the same value.
- If two objects are unequal according to the equals() method, calling hashCode() method on each of the two objects may produce same value.

Even with an efficient hashing algorithm, two or more unequal objects might have the same hash code. So, their hash codes would point to the same bucket
location or array index even though they would have different hashtable keys. This is known as a hash collision. Hash based collections use separate
chaining method for handling collisions:
When two or more objects point to the same bucket location/array index, they’re simply stored in a linked list and values are retrieved by looping 
over all elements in the linked list using equals(), hence O(n) time complexity. As of Java 8, linked list is changed to a balanced tree in case more
objects are present at the same bucket location, hence O(log n) time complexity.


15.equals() method contract
---------------------------
- equals() must be reflexive: an object must be equal to itself (obj.equals(obj) must be true). 
- equals() must be symmetric: if obj1.equals(obj2) is true, then obj2.equals(obj1) must also be true. 
- equals() must be transitive: if obj1.equals(obj2) and obj2.equals(obj3) are both true, then obj1.equals(obj3) must also be true. 
- equals() must be consistent: multiple calls to obj1.equals(obj2) must consistently return the same result, provided objects' relevant data hasn't changed. 
- equals() must handle null: an object's equals() method must return false when compared with null. 


16.How does Just-In-Time (JIT) compilation work
-----------------------------------------------
JIT compilation is a dynamic compilation technique employed by the JVM to enhance the execution performance of Java programs. It operates by converting 
frequently executed portions of Java bytecode into native machine code during runtime, rather than relying solely on bytecode interpretation. Java source 
code is compiled by the javac compiler into platform-independent bytecode. This bytecode is then loaded into JVM. When a Java program begins execution, 
the JVM interprets the bytecode line by line.


17.Exception Hierarchy
----------------------
Exceptions and Errors extend from Throwable. Three main categories: Checked exceptions, Unchecked / Runtime exceptions, Errors.

Checked exceptions that Java compiler requires us to handle. We should declaratively throw the exception up the call stack or handle them. IOException, 
ServletException. Verified at compile-time. throws keyword used to declare a checked exception and it is used in the function signature. 
Exception class is the superclass of checked exceptions. We can create a custom checked exception by extending Exception class.

Logical error in a program is handled through unchecked exceptions. Not required by Java compiler to handle. RuntimeException is superclass of unchecked
exceptions. Not verified at compile-time. throw keyword used to throw an unchecked exception from within a function. NullPointerException, 
ClassCastException, IllegalArgumentException.

Errors represent severe issues that are beyond the control of the application and indicate a problem with the JVM or the system environment. Generally they 
should not be caught or handled by application code. They are also unchecked. StackOverflowError, OutOfMemoryError, NoClassDefFoundError.

Exception Chaining -> Occurs when an exception is thrown in response to another exception, helps discover the complete history of the raised problem.

When using standard functional interface, we can only throw unchecked exceptions, and not checked exceptions because they dont have a throws clause.
Custom functional interface  can throw checked exceptions.

Rules to follow when overriding a method that throws an exception -> When the parent class method doesn’t throw any exceptions, the child class method can't
throw any checked exception, but it may throw any unchecked exception. When the parent class method throws one or more checked exceptions, the child class
method can throw any unchecked exception, but if it wants to throw checked exception, it should either be the same exception or a subclass of the declared
exception. If its throws one with a broader scope, compilation error.


18.Describe the execution flow inside a try-catch-finally construct and what happens if finally block has return statement
--------------------------------------------------------------------------------------------------------------------------
When a program has entered the try block, and an exception is thrown inside it, the execution of the try block is interrupted, and the flow of control 
continues with a catch block that can handle the exception being thrown. If no such block exists then the current method execution stops, and the exception 
is thrown to the previous method on the call stack. If no exception occurs, all catch blocks are ignored, and program execution continues normally.
A finally block is always executed whether an exception was thrown or not. However, if the JVM is terminated while executing the try or catch blocks, for
instance, by calling System.exit() or when the executing thread is interrupted or killed, then finally block is not executed.

If a finally block contains a return statement, it will override any return statements or exceptions that occurred in the try or catch blocks. Similarly, 
if an exception is thrown in the try block and the finally block contains a return statement, the exception will be suppressed, and the method will return 
the value specified by the finally block. 


19.How does try-with-resources work
-----------------------------------
The try-with-resources statement declares and initializes one or more resources before executing the try block and closes them automatically at the end 
of the statement regardless of whether the try block completed normally or abruptly. Any object implementing AutoCloseable or Closeable interfaces can be 
used as a resource.


20.What is the difference between a process and a thread
--------------------------------------------------------
Both processes and threads are units of concurrency, processes do not share a common memory, while threads share a common memory. Process is an independent 
piece of software that runs in its own virtual memory space, usually isolated and they cooperate by means of inter-process communication defined by the OS.
Thread is part of an application that shares a common memory with other threads of the same application. It is a lightweight subprocess that runs 
independently but shares same memory space of the process, allowing multiple tasks to execute concurrently.


21.How to create a thread Instance and run it
---------------------------------------------
Thread class is used to create and control threads in Java. Each object of this class represents a single thread of execution.

- Create a Runnable instance and pass it to Thread constructor as a lambda expression (since Runnable is a functional interface).
- Create a class that implements Runnable, override the run() method, create an instance of this class and pass it into Thread constructor.
- Create a class that extends Thread class, override the run() method, then create an instance of this custom thread class.
- Then call start() on the thread object.
- Calling start() on a Thread object initiates creation of a new thread within OS. Once the new thread is successfully created and scheduled by JVM, its 
run() is automatically invoked.


22.Describe the different states of a thread and when do the state transitions occur
------------------------------------------------------------------------------------
NEW —> new Thread instance that is not yet started via Thread.start(). Thread state is checked using Thread.getState() method.
RUNNABLE —> a running thread. A NEW thread enters the RUNNABLE state when we call Thread.start() on it.
BLOCKED —> a running thread becomes blocked if it needs to enter a synchronized section but cannot do that due to another thread holding the monitor of 
this section.
WAITING —> a thread enters this state if it waits for another thread to perform a particular action. For instance, a thread enters this state upon calling 
the Object.wait() method on a monitor it holds, or the Thread.join() method on another thread.
TIMED_WAITING —> similar to WAITING state, but a thread enters this state after calling timed versions of Thread.sleep(), Object.wait(), Thread.join(), etc.
TERMINATED —> A thread is in TERMINATED state after it has completed the execution of its Runnable.run() method.


23.Difference between Runnable and Callable interfaces
------------------------------------------------------
Callable and Runnable interfaces are used to encapsulate tasks supposed to be executed by another thread. Runnable instances can be run by Thread class and
ExecutorService but Callable instances can only be executed via ExecutorService. Runnable -> java.lang, Callable -> java.util.concurrent.

Runnable interface has a single run method and it represents a unit of computation that has to be run in a separate thread. It does not allow run method to
return value or to throw checked exceptions. Callable interface has a single call method and represents a task that has a value. call method returns a value
and can also throw checked exceptions. Callable is generally used in ExecutorService instances to start an asynchronous task and then call the returned
Future instance to get its value. ExecutorService framework manages a pool of threads, which decouples task submission from task execution.

TheadLocal construct allows us to store data that will be accessible only by a specific thread. Data is stored inside of a map with the thread as the key.
Provides thread safety for the stored variables because each thread operates on its own copy, eliminating the need for explicit synchronization.


24.Thread Pools in Java
-----------------------
In Java, threads are mapped to system-level threads, which are operating system’s resources. If we create threads uncontrollably, we may run out of these
resources quickly. OS does context switching between threads to emulate parallelism. When using thread pool, concurrent code in the form of parallel tasks
are submitted to a thread pool instance, which controls several re-used threads for executing these tasks. Executors class contains methods for creation
of preconfigured thread pool instances. Executor interface has a single execute() method to submit Runnable instances for execution. ExecutorService 
interface contains methods like submit() to submit Callable tasks for execution and control their execution using the returned Future instance. shutdown(),
shutdownNow(), and awaitTermination() from ExecutorService Interface allow for graceful or immediate termination of the executor and its associated threads.

Worker Threads are the threads within the pool that execute the submitted tasks. When all worker threads are busy, new tasks are placed in a queue, 
typically a BlockingQueue, to await an available thread.

ThreadPoolExecutor has configuration parameters corePoolSize -> number of core threads, that will be instantiated and kept in the pool, maximumPoolSize ->
When a new task comes in, if all core threads are busy and the internal queue is full, the pool is allowed to grow up to maximumPoolSize, keepAliveTime ->
time interval for which the excessive threads are allowed to to exist in the idle state.Types of Thread Pools (provided by Executors factory methods):

newSingleThreadExecutor() -> A thread pool with a single worker thread, ensuring sequential task execution.
newFixedThreadPool(int nThreads) -> Creates a thread pool with a fixed number of threads. Tasks are queued if all threads are busy. 
newCachedThreadPool() -> Creates a thread pool that creates new threads as needed, reusing idle threads. Idle threads are terminated after a certain period.
newScheduledThreadPool(int corePoolSize) -> A thread pool designed for scheduling future or periodically executed tasks.


25.Describe the purpose and use-cases of the Fork/Join framework
----------------------------------------------------------------
ForkJoinPool is a specialized ExecutorService introduced in Java 7, allows parallelizing recursive algorithms. Main problem with parallelizing recursion 
using ThreadPoolExecutor is that you may quickly run out of threads because each recursive step would require its own thread, while the threads up the
stack would be idle and waiting. The fork/join framework provides tools to help speed up parallel processing by attempting to use all available processor 
cores. It accomplishes this through a divide and conquer approach. The framework uses a pool of threads called the ForkJoinPool. It implements the 
work-stealing algorithm, where idle threads try to “steal” work from the double-ended queues of other busy worker threads. 


26.Describe the conditions of Deadlock, Livelock, Starvation, Race Condition and Priority Inversion
---------------------------------------------------------------------------------------------------
A deadlock occurs when two or more threads wait forever for a lock or resource held by another thread in a group of threads. Consequently, an application 
may stall or fail as the deadlocked threads cannot progress. How to avoid Deadlock situation (Example) - 
- Use consistent lock ordering, ensure that all threads acquire locks in the same, predetermined order. This prevents the "circular wait" condition.
- Reduce chances of a thread holding one lock while waiting for another by minimizing the scope of synchronized blocks or using ReentrantLock with tryLock()
and timeouts.
- Use Thread.join() with Timeout, so if one thread needs to wait for another, there will be a maximum waiting time to prevent indefinite waiting.

Livelock is a case of multiple threads reacting to conditions, or events, generated by themselves. An event occurs in one thread and has to be processed 
by another thread. During this processing, a new event occurs which has to be processed in the first thread, and so on. Such threads are alive and not 
blocked, but still, do not make any progress because they keep responding to each other in an endless loop.

Starvation is a case of a thread unable to acquire a resource because other thread (or threads) occupy it for too long or have higher priority.
Race Condition occurs when multiple threads access shared data simultaneously, leading to inconsistent results. It happens when the code is not thread-safe.
Priority Inversion occurs when a low-priority thread holds a lock needed by a high-priority thread, blocking its progress.


27.Java Thread Safety and How to Achieve it
-------------------------------------------
Thread Safety means when multiple threads access the same object or piece of code at the same time, the program still behaves correctly, without data 
corruption or unexpected results. How to Achieve Thread Safety in Java -> Using Synchronization, Volatile Keyword, Atomic Variable, Immutable Objects.

synchronized keyword ensures only one thread can access a method or block of code at a time. It helps in preventing race conditions. Any thread entering 
method/block has to acquire the monitor. If monitor is already acquired by another thread, this thread will be in BLOCKED state until monitor is released.
The synchronization process ensures that data read before acquiring the lock is from main memory and that any changes (writes) are flushed back to main 
memory before the lock is released. Using synchronized or locks solves the problem of concurrent access, but performance takes a hit. Because when multiple 
threads attempt to acquire a lock, one of them wins, while the rest of the threads are either blocked or suspended. Process of suspending and then resuming
a thread is very expensive and affects the overall efficiency of the system. Lock is a more flexible and sophisticated thread synchronization mechanism 
than synchronized block, part of Java 1.5 (java.util.concurrent.lock)

Volatile Keyword ensures visibility of variable changes across threads. It does not guarantee atomicity, but ensures every thread reads the latest value 
from main memory, not thread cache. When a variable is declared volatile, it guarantees that any changes made to that variable by one thread are 
immediately visible to all other threads. This is achieved by forcing reads and writes of the variable to occur directly in main memory, bypassing 
thread-local caches. Can be applied only to variables, not to classes or methods.

Atomic Variable is a variable whose operations (like read, write, update) are performed atomically (as an indivisible unit) without needing explicit 
synchronization. Java provides atomic classes such as AtomicInteger, AtomicLong, AtomicBoolean and AtomicReference. Operations performed on atomic 
variables are indivisible and appear to occur instantaneously. Unlike traditional synchronization, atomic variables achieve thread safety using low-level
hardware instructions like Compare-And-Swap (CAS). This often leads to better performance in highly concurrent scenarios by avoiding the overhead associated 
with locking. Changes made to an atomic variable by one thread are immediately visible to other threads.

volatile guarantees visibility, not atomicity, synchronized guarantees both. Use volatile for flags; use synchronized/locks for compound actions (e.g., ++).


28.If two threads call a synchronized method on different object instances simultaneously, could one of these threads block? What if the method is static
---------------------------------------------------------------------------------------------------------------------------------------------------------
If the method is an instance method, then the instance acts as a monitor for the method. Two threads calling the method on different instances acquire 
different monitors, so none of them gets blocked. If the method is static, then the monitor is the Class object. For both threads, the monitor is the same,
so one of them will probably block and wait for another to exit the synchronized method.


29.What is a daemon thread, what are its use cases
--------------------------------------------------
Daemon threads are background threads that support tasks, like system garbage collection, logging, system monitoring, etc. They run with lower priority and
JVM terminates them after all user threads finish. Many JVM threads are daemon threads by default. Java offers two types of platform threads: user threads
and daemon threads. While user threads are high-priority threads, daemon threads are low-priority whose only role is to provide services to user threads.


30.Explain the difference between synchronized, Lock, ReentrantLock, and ReadWriteLock
--------------------------------------------------------------------------------------
synchronized block is fully contained within a method, whereas Lock APIs, lock() and unlock() operation can be in separate methods. synchronized block ->
any thread can acquire the lock once released, and no preference can be specified, can achieve fairness within the Lock APIs by specifying the fairness
property -> i.e. longest waiting thread is given access to the lock. A thread gets blocked if it can't get access to the synchronized block, Lock API 
provides tryLock() method -> thread acquires lock only if its available and not held by any other thread, reduces blocking time of thread waiting for the
lock. A thread that is in “waiting” state to acquire the access to synchronized block can’t be interrupted. Lock API provides lockInterruptibly() that can
be used to interrupt the thread when it’s waiting for the lock. (Lock API Example)

lock() –> Acquire lock if available, else if lock is'nt available, thread gets blocked until lock is released. unlock() -> unlocks the Lock instance.
tryLock() –> nonblocking version of lock() method. attempts to acquire the lock immediately, return true if locking succeeds.
A locked instance should always be unlocked to avoid deadlock condition.

ReadWriteLock interface maintains a pair of locks, one for read-only operations and one for write operation. read lock may be simultaneously held by
multiple threads as long as there is no write. readLock() returns the lock that's used for reading. writeLock() returns the lock that's used for writing.

ReentrantLock class implements the Lock interface, more flexible synchronization mechanism than the synchronized keyword, allowing a thread to enter a lock
multiple times (reentrant behavior) without causing deadlock on itself. Unlike synchronized, Reentrant Lock requires manual locking and unlocking using
lock() and unlock() (Same as Lock API). (Example)


31.wait(), notify(), join(), interrupt() and sleep() Methods in Java
--------------------------------------------------------------------
wait() and notify() are methods of the Object class that enable inter-thread communication and synchronization for shared resources. A thread calls wait() 
to pause its execution, release the monitor lock, and enter a waiting state until another thread invokes notify() on the same object to signal its 
availability. Both methods must be called from within a synchronized block/method. These methods are essential for avoiding "busy waiting," where a 
thread repeatedly checks a condition, which wastes CPU resources. 

Object.wait() suspends a thread, forces the current thread to wait indefinitely until some other thread invokes notify() or notifyAll() on the same object.
Only one active thread can own an object’s monitor at a time. wait(long timeout) -> specify a timeout after which a thread will be woken up automatically,
before calling notify() or notifyAll(). notify() -> arbitrarily wakes up any thread. notifyAll() -> wakes all threads, which compete in usual manner.

Thread.sleep() pauses the current thread and does not release any locks, here thread gets started after a specified time interval, unless it is interrupted.

join(), defined in Thread class provides inter-thread synchronization. When we invoke the join() method on a thread, the calling thread goes into a waiting
state, until the referenced thread terminates. join() method may also return if the referenced thread is interrupted. specify a timeout if referenced thread
is blocked or takes too long to process to avoid deadlock.

interrupt() allows threads to interrupt tasks (potentially time-consuming ones) in other threads, which throws InterruptedException. Other methods which 
throw this exception are Thread.sleep(), Thread.join(), Object.wait(), put(), take() of BlockingQueue. Check the interrupt status -> Thread.interrupted()
if current thread has been interrupted. myThread.isInterrupted().


32.Explain CopyOnWriteArrayList and its use cases
-------------------------------------------------
CopyOnWriteArrayList is a thread-safe implementation of the List interface and an enhanced version of ArrayList. It achieves thread safety by employing a
"copy-on-write" strategy for modifications, so all modifications are implemented by making a fresh copy. (java.util.concurrent)
When a thread performs a read operation/get(), it operates on the original/immutable array. No locks are required, allowing threads to read concurrently. 

When a thread performs a modification (add,set,remove), a new copy of the underlying array is created and modification is applied to this new copy. Once
modification is complete, internal reference is updated to point to new array. Ensures consistent snapshot of data for reads, even during modifications.

However, it is costly to use because for every update operation a cloned copy will be created. Hence, CopyOnWriteArrayList is the best choice if frequent
operation is read operation. Iterators created on a CopyOnWriteArrayList operate on a snapshot of the list at the time of their creation. This prevents 
ConcurrentModificationException even if the list is modified by another thread during iteration.


33.What is ConcurrentHashMap and how does it achieve thread safety
------------------------------------------------------------------
ConcurrentHashMap is a thread-safe implementation of the Map interface (HashMap). It allows multiple threads to read and write data simultaneously, without 
the need for locking the entire map. ConcurrentHashMap divides the map into smaller, independent segments, each with its own lock. This technique allows 
multiple threads to read and write different to segments simultaneously without blocking each other, significantly improving performance over locking the 
entire map or using synchronized methods. Does not allow NULL values as keys. Each segment has its own lock, which is acquired only when a thread needs to
modify that specific segment. Retrieving data from a segment doesn't require a lock, further enhancing read performance.


34.What is the difference between CompletableFuture and traditional Future in Java
----------------------------------------------------------------------------------
Future (Java 5) and CompletableFuture (Java 8) are used to represent the result of an asynchronous computation. To retrieve result of a Future, get() 
method called, which blocks the calling thread until the computation is complete. Does not provide mechanisms for chaining multiple asynchronous tasks in
a non-blocking manner. CompletableFuture class implements Future interface and CompletionStage interface. Allows to define actions to be performed when a
computation completes, without blocking the calling thread. methods -> thenApply(), thenAccept(), thenRun(), thenCompose(). chains asynchronous tasks. 
Preferred choice for asynchronous programming due to its non-blocking nature.


35.What Is the Difference Between Fail-Fast and Fail-Safe Iterators
-------------------------------------------------------------------
Iterators for different collections are either fail-fast or fail-safe, depending on how they react to concurrent modifications. The concurrent modification
is not only a modification of collection from another thread but also modification from the same thread but using another iterator or modifying the 
collection directly.

Fail-fast iterators iterate over the collection’s internal data structure, and they throw ConcurrentModificationException as soon as they detect a concurrent
modification (those returned by non thread-safe collections HashMap, ArrayList, etc.).
Fail-safe iterators create a copy of the data structure they iterate upon. They guarantee safety from concurrent modifications. Their drawbacks include
excessive memory consumption and iteration over possibly out-of-date data in case the collection was modified (returned by thread-safe collections such
as ConcurrentHashMap, CopyOnWriteArrayList, Collections.synchronizedList() for a LL).


36.Java CyclicBarrier vs CountDownLatch 
---------------------------------------
CountDownLatch and CyclicBarrier are intended to express how a given thread or group of threads should wait. A CountDownLatch is a construct that a thread
waits on while other threads count down on the latch until it reaches zero. A CyclicBarrier is a reusable construct where a group of threads wait together
until all of the threads arrive. At that point, the barrier is broken and an action can optionally be taken.

CountDownLatch is a thread waiting for multiple threads to finish or calling countDown(). When all threads have called countDown(), the awaiting thread 
continues to execute. If the current thread is interrupted, it will throw InterruptedException and not impact other threads. 
CyclicBarrier is when different threads wait for one another and when all have finished execution, the result needs to be combined in the parent thread.
If one thread is interrupted while waiting then all other waiting threads will throw BrokenBarrierException.


37.What is the Java Memory Model, and how it handles atomicity, visibility and ordering of threads
--------------------------------------------------------------------------------------------------
Java Memory Model specifies how multiple threads access common memory in a concurrent Java application, and how data changes by one thread are made visible
to other threads. It handles visibility and ordering by guaranteeing that changes to shared variables by one thread become visible to others under certain
conditions, and by establishing a happens-before relationship that dictates the order in which operations are performed and observed across threads.
Without JMM, performance optimizations by CPUs and Java/JIT compilers could lead to threads seeing stale data or operations being performed in random order
resulting in unpredictable behavior. JMM has volatile keyword and synchronized blocks to control visibility. In terms of thread ordering, JMM establishes a 
happens-before relationship, where operations are performed and observed in a specific order. lock on a monitor happens-before any subsequent unlock on the 
same monitor, write to a volatile variable happens-before any subsequent read of that same volatile variable.

Atomicity refers to an operation or a set of operations that are executed as a single, indivisible unit. This means that either all operations within the
atomic unit complete successfully, or none of them do. There are no intermediate states visible to other threads during an atomic operation. An atomic
operation cannot be partially completed or interrupted by another thread. It appears to happen instantaneously.


55.Queues
---------
Queues work in FIFO order. A Queue can be shared amongst threads, and be used to block progress until space is available.Important Queue methods:
- offer() – Inserts a new element onto the Queue.
- poll() – Removes an element from the front of the Queue.
- peek() – Inspects the element at the front of the Queue, without removing it.
- poll() and remove() methods both serve to remove and return the head of the queue. However, when the queue is empty, poll() method returns null, whereas
remove() method throws a NoSuchElementException.

Types of Queues:
Simple queue -> most basic queue. In this queue, the enqueue operation takes place at the rear, while the dequeue operation takes place at the front.
Circular queue -> permits better memory utilization than a simple queue when the queue has a fixed size
Priority Queues -> Queues in Java follow the FIFO principle. One such exception to this rule is the PriorityQueue. When new elements are inserted into the
PriorityQueue, they are ordered based on their natural ordering, or by a defined Comparator provided when we construct the PriorityQueue.


56.Can you implement a Producer-Consumer model with BlockingQueue. What’s the benefit over wait/notify (Example)
----------------------------------------------------------------------------------------------------------------
The Producer-Consumer problem (bounded-buffer problem) is a synchronization issue involving two processes, producer and the consumer, which share a common,
fixed-size buffer used as a queue. Problem arises when one or more threads generate data, placing it on a buffer, and simultaneously, one or more threads
consume data from the same buffer. Here, race condition can occur where the consumer may try to remove an element even though the buffer is empty or the
the producer may try to add an element when the buffer is full. Practical scenarios -> Message Queues and Event Processing where producers add messages or
events to a queue, and consumers process them asynchronously.

wait() & notify() methods can be used to establish inter-thread communication. Use synchronized blocks to acquire an object's monitor before calling wait()
or notify(). Requires careful implementation to avoid issues like spurious wakeups, missed notifications, or deadlocks, making the code more complex
and prone to errors if not handled correctly.

BlockingQueue is a less-complex thread-safe alternative to wait/notify. It is a higher-level data structure and provides built-in thread-safety and handles
the synchronization logic internally. If a producer thread tries to put an element in a full BlockingQueue, it gets blocked and stays blocked until a
consumer removes an element. Similarly, if a consumer thread tries to take an element from an empty BlockingQueue, it gets blocked and remains blocked until
a producer adds an element. Primary methods -> put() and take().


How do virtual threads (Project Loom) improve concurrency performance
---------------------------------------------------------------------


What are generics. Define Generictype in Java
----------------------------------------------




What Is a Generic Type Parameter
--------------------------------
Type is the name of a class or interface. A generic type parameter is when a type can be used as a parameter in a class, method or interface declaration.
Advantage of using generics is avoiding casts and provide type safety.

public <T> add(T a, T b) {
  return a + b;
}

add(1,2);
add(2.0, 3.0);
add("Hello ", "World");


What Is Type Erasure
--------------------
Type erasure means that generic type information is not available to the JVM at runtime, only available at compile time. Done to preserve backward 
compatibility with older versions of Java. When a generic code is compiled into bytecode, the compilation will:

- Replace generic types with objects.
- Replace bounded types with the first bound class.
- Insert the equivalent of casts when retrieving generic objects.


What Is a Bounded Type Parameter
--------------------------------
When we use bounded parameters, we are restricting the types that can be used as generic type arguments. e.g, if we want to force our generic type to be 
a subclass of animal:
public abstract class Cage<T extends Animal> {
    abstract void addAnimal(T animal)
}
Cage<Cat> catCage;
Cage<Object> objectCage; // Compilation error


JAVA IO STREAMS
===============

A stream can be described as a series of data. Java IO streams are flows of data that a user can either read from or write to.
A stream has no concept of indexing the read or write data. A stream is attached to a data origin or a data target.
Java Streams uses two primary streams to read and write the data. These are:

- InputStream - An input stream is used to read the data from a source in a Java application. 
Data can be a file, an array, a peripheral device, or a socket. java.io.InputStream is the base class for all Java IO input streams.

- OutputStream - An output stream is used to write data (a file, an array, a peripheral device, or a socket) to a destination. 
java.io.OutputStream is the base class for all Java IO output streams.

Types of Streams in Java IO: Byte Streams, Character Streams

- Byte Streams - Java byte streams are the ones that are used to implement the input and output of 8-bit bytes. 
Several classes affiliated with byte streams, commonly used are FileInputStream and FileOutputStream.

- Character Streams - Java Character streams are the ones that are used to implement the input and output for 16-bit Unicode. 
Several classes associated with character streams, commonly used are FileReader and FileWriter. Internally, the FileReader class uses 
FileInputStream and the FileWriter class uses FileOutputStream.

How do you handle large files/streams efficiently in Java
---------------------------------------------------------

Difference between Inheritance and Composition in Java
------------------------------------------------------

Pattern Matching for Switch and Guarded Patterns using when clause (Java 21)
----------------------------------------------------------------------------
Java SE 17 introduced pattern matching for the switch expressions and statements. Java SE 21 made it a permanent feature. We can write less code using 
type patterns in switch:

static double getDoubleUsingSwitch(Object o) {
    return switch (o) {
        case Integer i -> i.doubleValue();
        case Float f -> f.doubleValue();
        case String s -> Double.parseDouble(s);
        default -> 0d;
    };
}

Type patterns help us transfer control based on a particular type. However, sometimes, we also need to perform additional checks on the passed value.
Guarded patterns enable us to avoid additional if conditions in switch statements. Guarded patterns use a combination of a pattern and a when clause.

static double getDoubleValueUsingGuardedPatterns(Object o) {
    return switch (o) {
        case String s when s.length() > 0 -> Double.parseDouble(s);
        default -> 0d;
    };
}


Describe some of the Functional Interfaces in the Standard Library
---------------------------------------------------------------------
Function –> takes one argument and returns a result.
Consumer –> takes one argument and returns no result (represents a side effect).
Supplier –> takes no arguments and returns a result
Predicate –> takes one argument and returns a boolean.
BiFunction –> takes two arguments and returns a result
BinaryOperator –> similar to a BiFunction, taking two arguments and returning a result. The two arguments and the result are of the same types.
UnaryOperator – > similar to a Function, taking a single argument and returning a result of the same type.


Garbage Collector tuning and JVM optimization
---------------------------------------------



Association, Composition and Aggregation in Java
------------------------------------------------
https://www.geeksforgeeks.org/java/association-composition-aggregation-java/


What is JDBC
------------
JDBC (Java Database Connectivity) is an API that enables Java programs to execute SQL statements. This allows Java applications to interact with any
SQL-compliant database. Core components of JDBC include DriverManager, Driver, Connection, Statement, ResultSet, and SQLException. 

To connect to a database in Java:
Connection conn = DriverManager.getConnection("jdbc:subprotocol:subname", "user", "password");

Statement -> Used to execute a simple SQL query with no parameters.
PreparedStatement -> Used for executing SQL statements multiple times or when you need to bind parameters to the query.
ResultSet -> is a table of data representing a database result set, which is generated by executing a statement that queries the database.

To execute a query in JDBC:
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("SELECT * FROM myTable");

Batch processing in JDBC -> Batch processing in JDBC is used to execute multiple SQL statements as a single batch, which reduces the number of communication
rounds between the application and the database server.

try {
    // code that may throw SQLException
} catch (SQLException ex) {
    // handle exception
}

Connection pooling -> is a technique used to improve performance in applications that need to make calls to a database by reusing the connections instead
of creating a new one each time.


what is mockito ? .
Unit test vs Integration Test ?
https://www.geeksforgeeks.org/java/how-to-write-test-cases-in-java-application-using-mockito-and-junit/


# Introduction to Java

Java is a high-level, object-oriented programming language used to build web apps, mobile applications, and enterprise software systems. It is platform-independent, which means we can write code once and run it anywhere using the Java Virtual Machine (JVM) (**Write Once, Run Anywhere**). Widely used programming language and platform. A platform is an environment where we can develop and run programs written in any programming language. 

## **Datatypes in Java**

Java is statically typed where variable types are known at compile time, which allows compilers to catch type-related errors early on, potentially preventing runtime crashes and improving code reliability.

**Primitive Data Types:** Stores only single values, have fixed size and are stored in stack memory. Eight primitive data types:

- Integer Types: `byte`: 1 byte (8 bits), `short`: 2 bytes (16 bits), `int`: 4 bytes (32 bits) (default), `long`: 8 bytes (64 bits).
- Floating-Point Types: `float`: 4 bytes (32 bits) - Single-precision, `double`: 8 bytes (64 bits) - Double-precision (default). _Precision refers to the format and amount of space occupied by the relevant type._ Should not be used for precise and accurate calculations. (use BigDecimal)
- Character Type: `char` - single 16-bit Unicode character with the size of 2 bytes (16 bits). Unicode range (0 to 65535).
- Boolean Type: `boolean` - typically 1 byte (actual size can vary depending on JVM). Stores true or false.

**Why Java char size is 2 bytes:** Unlike languages such as C/C++ that use the _ASCII character set_ (7-bit code), Java uses the _Unicode character set to support internationalization_. Unicode requires more than 8 bits to represent a wide range of characters from different languages. As a result, Java uses char size of 2 bytes to represent any Unicode character.

**Overflow and Underflow in Java:** Refers to runtime conditions which occur when result of an arithmetic operation falls outside the permissible boundaries of a primitive data type. Java does not throw exceptions or crash when this happens to primitive numbers since it performs _integer-wraparound_. For Integers, when you exceed the upper limit, the value wraps around to the lowest negative number and vice versa. Floating-point numbers do not wrap around, if value becomes too large (positive or negative), it converts to Infinity or -Infinity and when a number gets too low, it rounds down to 0.0.

**Type casting in Java:** Process of converting a value from one datatype into another. Primitive Casting (for numeric and character types) and Reference/Object Casting (for classes that share an inheritance relationship).

Primitive Type Casting: `byte -> short -> char -> int -> long -> float -> double`. Widening (Implicit casting): Smaller to larger size performed by compiler and no data (int -> double). Narrowing (Explicit casting): Larger to smaller size, done by adding datatype in paranthesis and risk of data loss (double -> int).

Reference (Object) Casting: Allows an object to be an instance of either a parent class (superclass) or a child class (subclass) only if the two classes are connected by inheritance (using `extends` or `implements`). Upcasting (Implicit): Converting a subclass reference to a superclass reference, happens automatically because a child class "is-a" version of the parent. Downcasting (Explicit): Converting a superclass reference back into a subclass reference, done manually. However if the object is not actually an instance of that subclass at runtime, Java throws a `ClassCastException` (always check an object's actual type using the `instanceof` operator before downcasting).

**In Java, a `char` variable can be assigned a value in several ways:** 

- Using a character literal.
- Using an integer literal representing a _Unicode_ value: char takes 2 bytes (16-bit UTF encoding ), while int takes 4 bytes (32-bit). Here, we need to typecast the int to get converted to a char. Every character has its own unique code called a Unicode value, which is represented by a numeric value. Here, we convert the numerical value to its equivalent ASCII representation.
- Using a Unicode escape sequence: we can directly specify the Unicode value using a `\u` escape sequence followed by four hexadecimal digits.

```java
char myChar1 = 'A';
char myChar2 = 65; // 65 is the Unicode value for 'A'
char myChar3 = '\u0041'; // \u0041 is the Unicode escape sequence for 'A'
```

In Java, the **`L` (or l) suffix is required when assigning a literal integer value that exceeds the range of an int to a long variable**. When trying to assign an integer literal larger than Integer.MAX_VALUE to a long variable without the L suffix, the compiler will interpret that literal as an int. Since the value exceeds the int range, it will result in a compile-time error because of an integer overflow.

```java
// 2147483647 -> Integer.MAX_VALUE
long longIntegerNum = 2147483648; // Error: The literal 2147483648 of type int is out of range 
long longIntegerNumL = 2147483648L; // Works fine
```

**Wrapper classes in Java:** provides an object representation for each of the eight primitive data types. These classes are part of the `java.lang` package and allow primitive values to be used in object-only contexts like Java Collections/Serialization (which allow only object data) and provide feature of `autoboxing` (primitive to object) - Java compiler automatically converts a primitive type into its corresponding wrapper class object when assigned directly and `unboxing` (object to primitive) - Java compiler automatically extracts the primitive value from a wrapper object when assigned to a primitive variable. These wrapper classes also include helpful methods like `parseInt()`, `compareTo()`, `equals()`, `toString()`, etc.

---

**Non-Primitive (Reference) Data Types:** These data types do not directly store values but instead store references (memory addresses) to objects. Objects are stored on the heap memory and references to these objects (local variables referencing these objects) are stored in stack memory. 

**`null` in Java:** `null` is a reserved keyword that denotes a variable or attribute that has a type but doesn't reference any object. Essentially, `null` signifies the absence of an instance/object associated with that variable or field.

**Strings in Java:** String is an object that represents a sequence of characters. Two ways to create a string: using string literal and using new keyword (created using constructor). Strings are immutable meaning their values cannot be changed once they are created, so updating the string does not modify the original one, it creates a new string object instead. Java String Pool — the special memory region where Strings are stored by the JVM.

Due to the immutability of Strings, JVM can optimize the amount of memory allocated for them by storing only one copy of each literal String in the pool - process called _interning_. When we create a String variable literal and assign a value to it, the JVM searches the pool for a String of equal value. If found, Java compiler will return a reference to its memory address, without allocating additional memory. If not found, it'll be added to the pool (interned) and its reference will be returned. However, if we create String via constructor, Java compiler will create new object and store it in the heap space reserved for the JVM. We can manually intern a String in the Java String Pool by calling the `intern()` method on the object we want to intern.

- `==` compares object references, while `String.equals()` compares content of strings.
- `String.equals()` performs exact content matching and `String.equalsIgnoreCase()` for case-insensitive matching. `Object.equals()` for null-safe checks, `String.compareTo()` for alphabetical sorting/lexicographical comparison - compare strings alphabetically based on the Unicode value of each character and return an int.
- `isEmpty()` checks if a string contains no characters at all. It returns true only if the string's length is zero. But if the string contains whitespace characters (spaces, tabs, newlines, etc.), it will return false. `isBlank()` method provides a more comprehensive check for "blankness." It returns true if the string is either empty (has a length of zero) or consists of only whitespace characters.

**Garbage Collection for strings:** Before Java 7, JVM placed Java String Pool in PermGen space, which has fixed size and it can't be expanded at runtime and is not eligible for garbage collection. Risk of interning Strings in the PermGen (instead of the Heap) is that we can get an _OutOfMemory_ error from the JVM if we intern too many Strings. From Java 7 onwards, Java String Pool is stored in the Heap space, which is garbage collected by JVM resulting in reduced risk of _OutOfMemory_ error because unreferenced Strings will be removed from the pool, thereby releasing memory. 

**Java 8 Changes (Strings):**
Java 8u20 has introduced one more JVM parameter for reducing the unnecessary use of memory by creating too many instances of the same String. This optimizes the heap memory by removing duplicate String values to a global single char[] array.

We can enable this parameter by adding -XX:+UseStringDeduplication as a JVM parameter.

**Java 9 Strings:** Until Java 8, Strings were internally represented as an array of characters – `char[]`, encoded in UTF-16, so that every character uses two bytes of memory. With Java 9 a new representation is provided, called _Compact Strings_. This new format will choose the appropriate encoding between `char[]` and `byte[]` depending on the stored content. Since the new String representation will use the UTF-16 encoding only when necessary, amount of heap memory will be significantly lower, which in turn causes less Garbage Collector overhead on the JVM.

Strings are frequently used to store sensitive data like passwords, usernames, and file paths, so immutability ensures that once these values are set, they cannot be accidentally or maliciously altered by other parts of the program, enhancing security.

In a multi-threaded environment, mutable objects can lead to race conditions and data corruption if multiple threads try to modify them concurrently without proper synchronization. Since String objects are immutable, they are inherently thread-safe and can be shared across threads without requiring explicit synchronization mechanisms. When a thread tries to "update" the value of a string, the thread does not actually modify the original object; instead, it creates an entirely new String object in memory, and other threads looking at it will see no change at all. Mutable Alternatives are StringBuilder and StringBuffer. StringBuilder used for single-threaded tasks because it is faster and not synchronized. StringBuffer is safe for multi-threaded applications because its methods are synchronized.

## **OOP(Object Oriented Programming) in Java**

Object-Oriented Programming (OOPs) is a programming approach that organizes code into classes and objects and makes it more structured and easy to manage. The core idea of OOPs is to bind data and the functions that operate on it, preventing unauthorized access from other parts of the code. A class is a blueprint that defines properties and behaviors of an entity, while an object is an instance of that class representing the real-world entity. In Java, the `Object` class (`java.lang.Object`), is the root of the entire class hierarchy . 

**Instance Variables:** non-static and are declared in a class outside of any method, constructor, or block. Scope is throughout the class except static contexts. Its lifetime lasts as long as the object stays in memory - these variables are created when the object is created and destroyed when the object is destroyed. Default value is assigned when not initialized (e.g. String/Wrapper classes - null, float - 0.0f, etc). Can be initialised through constructors/instance blocks.

**Static Variables:** class variables declared using static keyword and only one copy of static variable is available for a class. Its lifetime is same as that of the class, its scope is restricted by the access modifier used. When accessing a static variable through an object, compiler will show a warning message, but will replace the object name with the class name automatically. Static variables cannot be declared locally inside an instance method. Static blocks can be used to initialize static variables.

Static variables and static and instance methods are stored in `Method Area`/`Class Area` where as objects are stored in the heap memory. This part of JVM memory is shared across all threads. When a Java program is executed, JVM loads the class into memory and static variables of this class are initialized in the Method area. These variables remain in memory until the program terminates.

**Static/Non-static Methods:** are commonly used for utility functions that perform a specific operation, also can be used for Factory methods that create instances of a class, or methods that perform a global operation that affect all instances of a class. _How to access instance variables/methods from a static method:_ create an instance of the class and call the method/access the variable through the instance. Instance methods can however access the static variables/methods directly without any issues.

**Scope vs Lifetime:** scope defines where in the code a variable can be accessed, while lifetime defines how long that variable exists in memory during program execution. 

**Method Signature and Method Overloading:** In Java, a method signature is uniquely defined by the method's name and its parameter list (specifically the number, data types, and exact order of the parameters). Return Type, access modifiers, parameter names and thrown exceptions are not part of the method signature. Java compiler enforces that every method within a class must have a unique method signature - this forms the basis for `Method Overloading` - creating multiple methods with the same name but different parameters.

- **Compile-time vs. Runtime:** Overloading is 100% static (compile-time) using declared types.
- **Three-Phase Resolution:** Strict (widening) → Loose (boxing) → Varargs.
- **Specificity Rule:** Subtypes beat supertypes; sibling types cause ambiguity errors.
- **Bytecode Erasure:** Generic parameters erase to raw types, causing signature collisions at the JVM level.

```java
void display(int a)          // Signature: display(int)
void display(String b)       // Signature: display(String) -> Valid (different type)
void display(int a, float b) // Signature: display(int, float) -> Valid (different count)
void display(float b, int a) // Signature: display(float, int) -> Valid (different order)
```

- **The null Literal & Most Specific Type Resolution:** Passing null to overloaded methods with unrelated or sibling reference types results in compile-time error. For below example, compiler looks for the most specific `process()` method to be invoked. Since, `Integer` and `String` are both subtypes of `Object` but are not subtypes of each other, then the compiler cannot choose a winner and hence gives error. Now, if we remove the `Integer` method, then `process()` will call the string representation.

```java
public class NullTrap {
    static void process(Object o) { System.out.println("Object"); }
    static void process(String s) { System.out.println("String"); }
    static void process(Integer i) { System.out.println("Integer"); }

    public static void main(String[] args) {
        process(null); // What happens?
    }
}
```

- **Widening vs. Autoboxing vs. Varargs (The 3-Phase Rule):** Calling an overloaded method with a primitive literal when exact matches do not exist. Below example prints Widening. To preserve backward compatibility, compiler resolves overloaded methods in three strict phases: Phase 1 (Strict Invocation): Widening primitive conversions (int → long), without boxing or unboxing. Phase 2 (Loose Invocation): Autoboxing/unboxing (int → Integer), followed by widening reference conversions (Integer → Number → Object). Phase 3 (Variable Arity): Varargs (int...).

```java
public class PrecedenceTrap {
    static void handle(Integer i) { System.out.println("Autoboxing"); }
    static void handle(long l)    { System.out.println("Widening"); }
    static void handle(int... v)  { System.out.println("Varargs"); }

    public static void main(String[] args) {
        handle(5); // Output?
   }
}
```
- However, for above example, compile-time error will come if `static void handle(Long l)` is the sole method available for `handle(5)`: compiler tries all three resolution phases on `handle(Long)` and fails every single one: Phase 1 (Widening only): fails because Long is a reference type, not a primitive. Phase 2 (Boxing + Reference Widening): Boxes 5 (int) into Integer. It then tries to widen Integer to Long, which fails because Integer and Long are sibling classes under Number (not parent-child). Phase 3 (Varargs): Fails because Long is not a varargs parameter.

- **Type Erasure Collisions in Generics:** Overloading methods that differ only by generic type arguments. Result is compile-time error (both methods have same erasure). After type erasure, both methods have the exact same bytecode descriptor. Even though the source code signatures look distinct, the JVM cannot differentiate them at runtime.

```java
public class ErasureTrap {
    public void sort(List<String> list) { }
    public void sort(List<Integer> list) { } // Compile error?
}
```

- **Primitive char Widening vs. Byte/Short:** Passing a char literal to overloaded numeric methods. Prints `int`. `char` is an unsigned 16-bit integer (0 to 65,535), whereas `short` is a signed 16-bit integer (-32,768 to 32,767). Because `short` cannot represent all `char` values, `char` does not widen to `short` — it widens directly to `int`. Now, `byte` is misleading here and has no purpose.

```java
public class CharTrap {
    static void test(byte b)  { System.out.println("byte"); }
    static void test(short s) { System.out.println("short"); }
    static void test(int i)   { System.out.println("int"); }

    public static void main(String[] args) {
        test('a'); // Output?
    }
}
```

**`main` method in Java:** `main()` has `public` and `static` modifiers and acts as the entry point of the application. `public` modifier facilitates access to this method to the JVM. Creating and managing objects is one of JVM's primary functions. Declaring it as `static` lets JVM invoke it directly using `ClassName.main()` without needing to instantiate the class first.

---

**Components of Java classes and objects:**  _Access Modifiers_ are used to control the visibility of the variables, methods and classes within a class or package. A class can only _extend/inherit_ another class using `extends` keyword. A class can _implement_ a list of interfaces using `implements` keyword. _Fields_ are variables defined within a class that hold the data/object state. _Constructor_ is a special method in a class with name same as class name and is automatically invoked by JVM when an object is created. _Objects_ are instances of a class that have their state represented by attributes, behaviour represented by the methods and identity represented by its name which enables it to interact with other objects. We can't create objects of an abstract class or an interface. `new` operator/bytecode instruction instantiates a class by allocating memory for a new object and returning a reference to that memory. It also invokes the constructor method. We also have _instance initializers_ and _static intializers_.

**Constructors in Java:** They help in object creation and are invoked by JVM when an object is created. Purpose is to initialize the object's state by assigning values to the declared properties. Access level of the default constructor (generated by Java Compiler) will be same as the access level of the class and if we don't explicitly provide any constructor, compiler will add a default, no-argument constructor. A constructor in Java can not be abstract, final, static, or Synchronized. Access modifiers can be used in constructor declaration to control its access. Types of constructors: 
_Default Constructor:_ automatically created by Java compiler if no other constructor is defined, its not created if a parameterised/no-arg constructor is defined. _Parameterized Constructor:_ A constructor with parameters. _Copy Constructor:_ used to create objects in other ways e.g., create a new object from an existing one, so we can pass another object to this constructor which will copy the data from the passed object to the newly created object.

**Constructor Chaining:** `this` keyword is used in constructor chaining where we invoke one constructor from another. We must follow 3 rules when calling one constructor from another: the call to another constructor must be the first line in the constructor, a constructor cannot call itself, same constructor cannot be called more than once. To chain a superclass constructor we have to use `super` instead of `this`. `this` or `super` expression should always be the first statement.

**Instance Initialization Block (IIB):** a nameless { ... } block inside a class — to run instance setup code every time an object is created, before the constructor body executes. Primary purpose is to intialize instance variables of an object. Multiple initialisation blocks executed in order as defined in the class definition. Cannot have a return statement.

**Static Initialization Block:** block of code that is associated with a class rather than with instances and executed when the class is loaded by JVM for the first time (executed only once). Primary purpose is to intialize static variables of a class. Defined as a nameless block with static { ... } keyword. Useful when we need to perform one-time intialization for static variables or when the initialization logic is complex and cannot be accomodated within a single line. Multiple static blocks executed in order as defined in the class definition. The java command tries to load the definition of class before it executes `main()`, at this time when class is initialized, its static initializer will be executed, hence static initializer code is executed before `main()` is called. 

__Anonymous Objects in Java:__ are objects that are instantiated without storing their reference in a variable. They are used for one-time operations (e.g., method calls) and are discarded immediately after use.

- No reference variable: Cannot reuse the object.
- Created & used instantly: Saves memory for short-lived tasks.
- Common in event handling (e.g., button clicks).


### **Access Modifiers**

Access modifiers in Java are used to enforce the level of accessibility or visibility of the variables, classes, and methods within a class or package. There are different types of access modifiers that are used to define the accessibility in different ways.

- __public Access Modifier:__ provides the highest access among all the modifiers. We can access it anywhere in the package. The public modifier allows to use the variable, methods and class to access in the same package.
- __protected Access Modifier:__ allows the class, method and variable to be accessible within the same package and subclasses.
- __private Access Modifier:__ used with method, class and variable and it can be only accessible in the class where it is defined.
- __default Access Modifier:__ When the modifier is not defined (variable, method or class) then it is specified as default method or package private, having accessibility within the same package.

The following rules for inherited methods are enforced −

- Methods declared public in a superclass also must be public in all subclasses.
- Methods declared protected in a superclass must either be protected or public in subclasses; they cannot be private.
- Methods declared private are not inherited at all, so there is no rule for them.

<img src="https://usemynotes.com/wp-content/uploads/2021/02/what-are-access-specifiers-in-java.jpg" width=700 />

### **Method Modifiers**

In addition to access modifiers, methods have other modifiers.

- __abstract:__ When you declare a method abstract, a method body is always omitted. An abstract method can only be declared on an abstract class or an interface.
- __static:__ Sometimes called a class method, rather than an instance method, because it's called directly on the Class instance.
- __final:__ A method that is final cannot be overridden by subclasses.
- __default:__ Only applicable to an interface.
- __synchronized:__ This modifier manages how multiple threads will access the code in this method.

## **Encapsulation**

Defined as the wrapping up of data and functionality under a single unit. It is the mechanism of bundling attributes (fields) and behaviour (methods) together within a single object (Class). It involves the practice of hiding certain fields and methods from public access using access modifiers like `private`, `protected`, etc. It also restricts direct access to an object's internal state, allowing interaction only through defined `public` methods (getters and setters).

- __Data Hiding:__ The internal data of an object is hidden from the outside world, preventing direct access.
- __Data Integrity:__ Only validated or safe values can be assigned to an object’s attributes via setter methods.
- __Reusability:__ Encapsulated code is more flexible and reusable for future modifications or requirements.
- __Security:__ Sensitive data is protected as it cannot be accessed directly.

## **Abstraction**

Data Abstraction is the property by virtue of which only the essential details are displayed to the user. It is the process of showing only essential information and hiding the complex implementation details. In Java, abstraction is achieved using abstract classes and interfaces, allowing you to define a common interface without specifying the full implementation. Java provides two ways to implement abstraction: Abstract Classes (Partial Abstraction), Interface (100% Abstraction).

### __Abstract Classes and Abstract Methods__

- An abstract class is a class that is declared with an abstract keyword.
- An abstract method is a method that is declared without implementation.
- An abstract class may have both abstract methods (methods without implementation) and concrete methods (methods with implementation).
- Any class that contains one or more abstract methods must also be declared with an abstract keyword.
- We can have an abstract class without any abstract methods. This allows us to create classes that cannot be instantiated but can only be inherited. 
- There can be no object of an abstract class. That is, an abstract class can not be directly instantiated with the new operator.
- An abstract class can contain constructors, which are called when an instance of an inherited class is created.
- Concrete classes are those that extend the abstract class or implement the interface and should contain the program logic.
- Abstract classes can also have final methods (methods that cannot be overridden).
- An abstract method in an abstract class can not be declared as final, as it will yield an error: "Illegal combination of modifiers: abstract and final".
- If the Child class is unable to provide implementation to all abstract methods of the Parent class then we should declare that Child class as abstract so that the next level Child class should provide implementation to the remaining abstract methods.
- Similar to the interface we can define static methods in an abstract class that can be called independently without an object.
- So, an abstract class can have a main method, as the main method in Java is a static method.

### **Interface**

An Interface is defined as an abstract type used to specify the behaviour of a class. An interface in Java is a blueprint of a behaviour. A Java interface contains static constants and abstract methods. Apart from abstraction, interfaces can also be used to implement multiple inheritance in Java. Its more like a contract between the class and client code which the compiler enforces.

- By default, variables in an interface are public, static, and final.
- It supports loose coupling (classes depend on behavior, not implementation).
- In other words, interfaces primarily define methods that other classes must implement.
- An interface in Java defines a set of behaviours that a class can implement, usually representing an IS-A relationship, but not always in every scenario.
- All interface declarations should have the public or default access modifier; the abstract modifier will be added automatically by the compiler.
- Default methods in interfaces introduced in JDK8 where we can provide a method implementation within the interface itself.
- Static methods were also introduced in JDK8, that can be called independently without an object. These methods are not inherited. 
- We use interfaces to add certain behavioral functionality that can be used by unrelated classes. For instance, Comparable, Comparator, and Cloneable are Java interfaces that can be implemented by unrelated classes, e.g. - Comparator interface is used to compare two instances of a class.
- One interface can inherit another by the use of keyword `extends`. When a class implements an interface that inherits another interface, it must provide an implementation for all methods required by the interface inheritance chain.
- Inside the Interface, constructors are not allowed.
- Java classes support singular inheritance. However, by using interfaces, we’re also able to implement multiple inheritances.

__All methods on an interface are implicitly public:__ If we omit an access modifier on a class member, its implicitly package-private.  If we omit an access modifier on an interface member, its implicitly public. Changing the access modifier of a method to protected on an interface is a compiler error, whether the method is concrete or abstract. Only a concrete method can have private access.

__Private Methods in Interfaces (Java 9):__ Interface can now include private methods.

- Private methods are defined within the interface but it cannot be accessed by the implementing classes.
- Private methods cannot be overridden by implementing classes as they are not inherited.
- Unlike abstract methods, private methods in interfaces must have a method body (implementation).
- Private methods are primarily used to share common code between multiple default or static methods within the interface, preventing code duplication.
- Interfaces can also have private static methods, which can be called from other static methods or default methods within the interface.

__Why default methods added in interfaces:__ Default methods were introduced in Java 8 to address the challenge of evolving interfaces without breaking existing code that implements those interfaces. Backward Compatibility and Interface Evolution: Prior to Java 8, if a new abstract method was added to an interface, all classes that implemented that interface were required to provide an implementation for the new method. This could lead to significant refactoring, especially in large codebases with many implementing classes. Default methods allow new methods to be added to an interface with a default implementation, meaning that existing implementing classes do not need to be modified unless they specifically want to override the default behavior.

## **Inheritance**

Inheritance is an important pillar of OOP. It is the mechanism in Java by which one class is allowed to inherit the features (fields and methods) of another class. We are achieving inheritance by using extends keyword. Inheritance is also known as __is-a__ relationship. It supports the concept of _reusability_.

- Method Overriding is achievable only through Inheritance. It is one of the ways by which Java achieves Run Time Polymorphism.
- The concept of abstraction where we do not have to provide all details, is achieved through inheritance. Abstraction only shows the functionality to the user.


### **Types of Inheritance**


## **Polymorphism**

Polymorphism allows objects to behave differently based on their specific class type. This means one entity can take many forms. In Java, polymorphism allows the same method or object to behave differently based on the context, specially on the object's actual runtime class. 

- __Multiple Behaviors:__ The same method can behave differently depending on the object that calls this method.
- __Method Overriding:__ A child class can redefine a method of its parent class.
- __Method Overloading:__ We can define multiple methods with the same name but different parameters.
- __Runtime Decision:__ At runtime, Java determines which method to call depending on the object's actual class.

In Java Polymorphism is mainly divided into two types: 

- __Compile-Time Polymorphism (Static):__ is also known as static polymorphism or early binding. It is a type of polymorphism that is resolved during the compilation process. Overloading of methods is called through the reference variable of a class. Compile-time polymorphism is achieved by method overloading and operator overloading (not supported by Java).
- __Runtime Polymorphism (Dynamic):__ known as Dynamic Method Dispatch. It is a process in which a function call to the overridden method is resolved at runtime, rather than compile time. This type of polymorphism is achieved by Method Overriding.

### **Method Overloading and Method Overriding**

__Method Overloading:__ where more than one method share the same name with different signature(Parameters) in a class. 

- Difference in parameters may include number of parameters, datatype of parameters and their order.
- The return type of these methods may or may not be same. So, having 2 methods with same name and parameters list but different return type will be illegal with compilation error.
- It reduces duplicate code.
- We can overload static or instance methods. But, we cannot have an instance and a static method with same name with different parameters.
- Methods can be overloaded by subclasses. Its because a subclass inherits one version of the method from the parent class, and then the subclass can have another overloaded version of that method.
- Overloaded methods with same name but different parameter list can use different visibility settings (e.g. one can be public another private).

__Method Overriding:__ where method in the child class has the same name, return-type and parameters as in parent class. 

- The child class provides the implementation for the method already written.
- We cant override static methods.
- Overriden methods must have the same return type or covariant return type in the child class.
- The overriden method cant have a lower access modifier, i.e. it cant have more restrictive access.
- Final methods cannot be overridden.
- When an overridden method is called through a superclass reference, Java determines which version(superclass/subclasses) of that method is to be executed and it depends on the type of the object being referred to and not the type of the reference variable.
- A crucial aspect of dynamic method dispatch is upcasting. A superclass reference variable can refer to a subclass object. This is also known as upcasting. Java uses this fact to resolve calls to overridden methods at run time.

### **Class Type Casting in Java**

__`instanceof` keyword:__ used for check if a reference variable contains a given type of object reference or not. It determines whether an object is an instance of a specified type (class, subclass, or interface) at runtime. It returns true if the object is an instance of the Type or a subclass/implementation of Type. Returns false otherwise, including when the object is null. 

__Pattern Matching for instanceof (Java 14+):__ Java 14 introduced pattern matching for instanceof, which simplifies conditional type checking and casting. It allows you to declare a pattern variable directly within the instanceof check, eliminating the need for an explicit cast.

```java
Movie advMovie = Movie.getMovie("Adventure", "Shawshank Redemption");
advMovie.watchMovie();  // parent class method
if (advMovie instanceof Adventure adv) {
	adv.watchAdventure();  // child class method
}
```

We have seen here that a parent class data member is accessed when a reference of parent type refers to a child object. We can access child data members using typecasting. 


__Covariant Return Type:__ 

Covariant return types in Java refer to the ability of an overriding method in a subclass to return a more specific type than the return type of the method it overrides in the superclass. This feature was introduced in Java 5.0. 
Key principles of covariant return types:
Subtype Relationship:
The return type of the overriding method must be a subtype (or the same type) of the return type of the overridden method in the superclass.
Method Signature:
The method name and parameter types of the overriding method must be identical to the overridden method. Only the return type can differ, provided it adheres to the subtype rule.
Non-Primitive Types:
Covariant return types are applicable only to non-primitive return types (classes, interfaces, arrays, etc.), not to primitive types like int, boolean, char, etc. 

https://www.geeksforgeeks.org/java/serialization-and-deserialization-in-java/
https://www.geeksforgeeks.org/java/clone-method-in-java-2/
https://www.geeksforgeeks.org/java/reflection-in-java/

### **Java Records vs POJOs**

Records are immutable by default. This means that once a record object is created, its values cannot be changed. This can be useful for representing data that should not change once it is created. POJOs, on the other hand, are mutable by default and require additional effort to make them immutable.

https://www.geeksforgeeks.org/java/what-are-java-records-and-how-to-use-them-alongside-constructors-and-methods/


## **Java Development Environment** 

Java Development Environment is required to compile and run Java programs on a system. It involves installing the JDK and configuring environment variables like PATH and JAVA_HOME so the system can access Java tools properly. Important JVM topics - https://www.baeldung.com/jvm-series.

**Java Development Kit (JDK):** JDK provides environment and tools for developing, compiling, debugging, and executing a Java program. Core components of JDK include: JRE, Development Tools/Utilities - javac, java, javadoc, jar, etc.

**Java Runtime Environment (JRE):** JRE is a bundle of software components used to run Java applications. Core components of JRE include: implementation of JVM, Classes required to run  Java programs and Property Files. We will find bootstrap classes under `jre/lib/`. This path is also known as _bootstrap classpath_ and it includes Runtime classes, Internationalization classes, Character conversion classes, etc. Bootstrap ClassLoader loads these classes when the JVM starts up.

### **Java Virtual Machine (JVM)**

JVM is an implementation of a virtual machine which executes a Java program. JVM first interprets the bytecode, then stores class information in the memory area and then finally executes the bytecode generated by java compiler. Components of the JVM are: Class Loaders, Run-Time Data Areas
and Execution Engine. It is an abstract computing machine with its own instruction set and manipulates various memory areas at runtime.

#### **Class Loaders**

Initial tasks of the JVM includes loading, verifying and linking the bytecode. Class loaders handle these tasks. Class loader is an object that is responsible for loading classes dynamically to the JVM during runtime, hence JVM doesn't need to know about the underlying file systems to run Java programs. They're also part of the JRE. Also, class loaders load the Java classes into memory (JVM) only when the application requires them. The Java run-time supports three built-in class loaders: (_How Class Loaders Work:_ https://www.baeldung.com/java-classloaders.)

- __Bootstrap class loader:__ JVM's built-in class loader, represented as null. Instance of `java.lang.ClassLoader` loads Java classes. Bootstrap/Primordial class loader loads the JDK internal classes. Bootstrap class loader serves as the parent of all the other ClassLoader instances. It is part of the core JVM and is written in native code.
- __Platform class loader:__ Loads the platform classes, which include the Java SE platform APIs, their implementation classes, and JDK-specific run-time classes. The platform class loader is the parent of the system class loader.
- __System class loader:__ Also known as application class loader, takes care of loading all the application-level classes into the JVM. It loads files found in the classpath environment variable, -classpath, or -cp command line option.

#### **JVM Run-Time Data Areas**

JVM defines various memory areas to execute a Java program. These are used during runtime and are known as run-time data areas. Some of these areas are created on the JVM start-up and destroyed when the JVM exits while some are created when a thread is created and destroyed when a thread exits. So, JVM is responsible for allocating and deallocating memory for Java programs.

__Heap Area:__ Area of memory where objects are allocated. Each object is allocated on the heap and its memory is reclaimed by GC when it is no longer being used. JVM creates heap area as soon as it starts up. All JVM threads share this area. Memory for heap area does not need to be contiguous. Basically, GC has three phases to reclaim memory from objects viz. two minor GC and one major GC _(Refer Lifecyle of an Object)_.

__Stack Area:__ Area of memory where local variables and method calls are stored. When a method is called, a new stack frame is created on the stack, which contains the method's local variables and parameters. When the method returns, the stack frame is removed from the stack. JVM creates the stack area whenever it creates a new thread, so this area is private for each thread. Memory for JVM stack does not need to be contiguous.

__Method Area:__ Basically, method area is analogous to the storage area for compiled code. It stores structures such as run-time constant pool, field and method data, the code for methods and constructors as well as class definitions. JVM stores these structure for each and every class. This area is also known as permanent generation space (PermGen), is created when the JVM starts up. The memory for this area does not need to be contiguous. All the JVM threads share this memory area.

__PC Registers:__ Each JVM thread has a separate PC Register which stores the address of the currently executing instruction. If the currently executing instruction is a part of the native method then this value is undefined.

__Native method stacks:__ Native methods are those which are written in languages other than Java. Native method stacks are also known as `C stacks`. They store the native method information. Whenever the native methods are compiled into machine codes, they usually use a native method stack to keep track of their state. JVM creates these stacks whenever it creates a new thread. And thus JVM threads don’t share this area.

#### **Execution Engine:**

Execution engine executes the instructions using information present in the memory areas. It has three parts:

__Interpreter:__  Once classloaders load and verify bytecode, the interpreter executes the bytecode line by line. This execution is quite slow. Disadvantage of interpreter is that when one method is called multiple times, every time new interpretation is required. However, JVM uses JIT Compiler to mitigate this disadvantage.

__Just-In-Time (JIT) Compiler:__ JIT compiler compiles the bytecode of the often-called methods into native code at run-time. Hence it is responsible for the optimization of the Java programs. JVM automatically monitors which methods are being executed. Once a method becomes eligible for JIT compilation, it is scheduled for compilation into machine code. This method is then known as a hot method. This compilation into machine code happens on a separate JVM thread. As a result, it does not interrupt the execution of the current program. After compilation into machine code, it runs faster.

__Garbage Collector:__ Java takes care of memory management using Garbage Collection. It's a process of looking at heap memory, identifying which objects are in use and which are not, and finally deleting unused objects. GC is a daemon thread. It can be called explicitly using `System.gc()` method, however, it won't be executed immediately and the JVM decides when to invoke GC.

---

#### **Stack Memory vs Heap Space:**

Stack Memory is used for static memory allocation and the execution of a thread, contains primitive values that are specific to a method and references to objects referred from the method that are in a heap. Access to this memory is in Last-In-First-Out (LIFO) order. Whenever we call a new method, a new block is created on top of the stack which contains values specific to that method, like primitive variables and references to objects. When the method finishes execution, its corresponding stack frame is flushed, the flow goes back to the calling method, and space becomes available for the next method. _Features:_ It grows and shrinks as new methods are called and returned, respectively. If this memory is full, Java throws `java.lang.StackOverFlowError`. Access to this memory is fast when compared to heap memory. This memory is threadsafe, as each thread operates in its own stack.

Heap space is used for the dynamic memory allocation of Java objects and JRE classes at runtime. New objects are always created in heap space, and the references to these objects are stored in stack memory. These objects have global access and we can access them from anywhere in the application.
_Features:_ If heap space is full, Java throws `java.lang.OutOfMemoryError`. Unlike stack, a heap isn’t threadsafe and needs to be guarded by properly synchronizing the code. The heap is split into two main regions: 

- Young Generation holds new objects. It's made of three spaces: Eden plus two Survivor spaces, usually called S0 and S1.
- Old Generation (also called Tenured) holds objects that have lived long enough to be considered long-lived.

**Note:** Metaspace (not part of the heap) - Stores class metadata in native memory. Replaced PermGen in Java 8 (which was part of heap memory till Java 7).

**Lifecycle of an Object in Java:** 

- Allocation: When you write `new Foo()`, the object is created in Eden.
- First minor GC: When Eden fills up, a minor GC runs. Live objects are copied into one Survivor space (say S0), and dead objects are discarded. Eden is then cleared.
- Surviving more minor GCs: On each later minor GC, live objects in Eden and the active Survivor space are copied into the other Survivor space, and their age counter goes up by one. The two Survivor spaces take turns being the destination.
- Promotion to Old Gen: When an object's age reaches the tenuring threshold (default up to 15, adjustable with `-XX:MaxTenuringThreshold`), it's moved to the Old Generation. The JVM can also promote earlier if a Survivor space is too full. Very large objects may go straight to Old Gen.
- Collection in Old Gen: Old Gen is cleaned less often, by a major or full GC, which is more expensive.

This is why the design works. Most objects die young, so the frequent, cheap minor GCs clean up most garbage, and only long-lived objects pay the cost of promotion.

**PermGen vs Metaspace in Java:** Starting with Java 8, Metaspace replaces PermGen (Permanent Generation). PermGen is a special heap space separated from the main memory heap. JVM keeps track of loaded class metadata in the PermGen. Additionally, JVM stores all the static content in this memory section. This includes all the static methods, primitive variables, and references to the static objects. Also contains data about bytecode, names, and JIT information. Before Java 7, String Pool was also part of this memory. However, Oracle completely removed PermGen in the JDK 8 release. 

Metaspace is a new memory space – starting from Java 8 version - has replaced PermGen, significant difference is how it handles memory allocation. Specifically, this native memory region grows automatically by default. New flags to tune the memory: _MetaspaceSize_ and _MaxMetaspaceSize_ are Metaspace upper bounds.  GC now automatically triggers the cleaning of the dead classes once the class metadata usage reaches its maximum metaspace size, helps JVM to reduce `OutOfMemory` error. However, we still need to monitor and tune the metaspace to avoid memory leaks.

---

### **JVM Garbage Collectors**

Java being a garbage-collected language, we are shielded from the burden of manually allocating and deallocating memory to applications. The whole chunk of memory allocated to a JVM process by the OS is called the heap. The JVM then breaks this heap into two groups called generations. This breakdown enables it to apply a variety of techniques for efficient memory management. The collector continuously tracks the fullness of the young generation and triggers minor collections during which live objects are moved to one of the survivor spaces and dead ones removed. If an object has survived a certain number of minor GCs, the collector moves it to the old generation. When the old space is considered full, a major GC happens and dead objects are removed from the old space.

During each of these GCs, there are stop-the-world phases during which nothing else happens — the application can’t service any requests. We call this pause time.

The young (Eden) generation is where newly created objects are allocated. It’s usually small (100-500MB) and also has two survivor spaces. The old generation is where older or aged objects are stored — these are typically long-lived objects. This space is much larger than the young generation.

Garbage Collection tracks each and every object available in the JVM heap space, and removes the unused ones. Basically, GC works in two simple steps, known as **Mark and Sweep:** _Mark_ – this is where the garbage collector identifies which pieces of memory are in use and which aren’t.
_Sweep_ – this step removes objects identified during the "mark" phase. **Advantages:** No manual memory allocation/deallocation handling because unused memory space is automatically handled by GC. No overhead of handling Dangling Pointer. Automatic Memory Leak management. **Disadvantages:** Since JVM has to keep track of object reference creation/deletion, this activity requires more CPU power than the original application. It may affect the performance of requests which require large memory. We have no control over the scheduling of CPU time dedicated to freeing objects that are no longer needed. Automatized memory management won't be as efficient as the proper manual memory allocation/deallocation. JVM has four types of GC implementations (commands provided to enable the specific GC implementation):

- __Serial Garbage Collector:__ simplest GC implementation, works with a single thread. As a result, this GC implementation freezes all application threads when it runs. Not a good idea to use in multi-threaded applications, like server environments. `java -XX:+UseSerialGC -jar Application.java`
- __Parallel Garbage Collector:__ default GC of JVM from Java 5 until Java 8. It uses multiple threads for managing heap space, but it also freezes other application threads while performing GC. `java -XX:+UseParallelGC -jar Application.java`
- __G1 Garbage Collector:__ G1 (Garbage First) GC is designed for applications running on multi-processor machines with large memory space (Java 9). G1 collector partitions the heap into a set of equal-sized heap regions, each a contiguous range of virtual memory. During Marking phase, G1 determines the liveness of objects throughout the heap. After the mark phase is complete, G1 knows which regions are mostly empty. During Sweeping phase, it collects in these areas first, which usually yields a significant amount of free space, hence called Garbage-First. `java -XX:+UseG1GC -jar Application.java` (Default GC).
- __Z Garbage Collector:__ ZGC (Z Garbage Collector) is a scalable low-latency garbage collector (experimental since Java 11 and in production from Java 15). Performs all expensive work concurrently, without stopping execution of application threads for more than 10 ms (suitable for low latency applications). It uses load barriers with colored pointers (Reference coloring) to perform concurrent operations when the threads are running, and they’re used to keep track of heap usage. Similar to G1, Z Garbage Collector partitions the heap, except that heap regions can have different sizes. `java -XX:+UseZGC Application.java`.

**Generational ZGC in Java:** Java 21 introduced Generational ZGC which focuses on optimizing memory management by introducing separate generations for young and old objects. Garbage collection is the process by which programs try to free up allocated memory that is no longer used by objects. An object is considered 'in-use' or 'referenced' if some part of the program still maintains a pointer to it. Conversely, an 'unused' or 'unreferenced' object is no longer accessed by any part of the program, allowing the memory it occupies to be reclaimed.

_Generational Garbage Collection:_ In the context of memory management, a generation refers to a categorization of objects based on the time of their allocation. In Java, memory is partitioned into two main generations: young and old. Newly created objects find their place in the young generation, where frequent garbage collection takes place. Objects that persist beyond multiple garbage collection cycles are promoted to the older generation. This division optimizes efficiency by acknowledging the short lifespan of most of the objects.

_Generational Z Garbage Collector:_ ZGC is a scalable, low-latency garbage collector which became production-ready in Java 15. As a non-generational approach, it stores all objects together, regardless of age, so each cycle collects all objects (_In a non-generational collector, the heap is one pool. Newly created and long-lived objects sit together, so each garbage collection cycle has to scan and process all live objects, even though most young objects are already dead by then. The collector can't focus on the area where garbage is most likely to be found_).

Generational ZGC aims to improve application performance, extending the existing ZGC by maintaining separate generations for young and old objects. _Motivation:_ Weak generational hypothesis states that most objects die young hence, collecting and reclaiming memory from these short-lived young resources requires fewer computational resources and unlocks more memory quickly. On the other hand, collecting older objects, which have survived multiple cycles and have a more extended lifespan, demands more computational resources. However, the amount of memory unlocked by collecting older objects is comparatively less. This generational strategy proves more efficient in quickly freeing up memory, contributing to enhanced overall application performance (Details - https://www.baeldung.com/java-21-generational-z-garbage-collector). `java -XX:+UseZGC -XX:+ZGenerational Application.java`

---

**Important JVM Parameters:** 

