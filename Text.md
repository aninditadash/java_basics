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

