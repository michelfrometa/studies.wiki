# Theoretical Questions

## What are the two types of Exceptions in Java? Which are the differences between them?

1. **Unchecked Exceptions**: Occur at runtime and are not checked by the compiler. Do not need to be declared in a method or a constructor's throws clause. Runtime Exceptions. It is a good practice to handle them when necessary to make a more robust code.
2. **Checked exceptions**. Must be declared. Checked at compile-time. Code does not compile if you not handle them.

## What is JVM? Why is Java called the Plattform Independent Programming Language?
 
A Java virtual machine(**JVM**) is a process virtual machine that can execute Java bytecode. Each Java source file is compiled into a bytecode file, which is executed by the JVM. Java was designed to allow application programs to be built tat could be run on any plattform without having to be rewritten or recompiled by the pogrammer for each separate plattform. A Java virtual machine makes this possible, because it is aware oh the specific instruction lengths and other particularities of the underlying hardware plattform.

## What is the difference between JDK and JRE?

 1. **The Java Runtime Environment(JRE)** is basically the **JVM** where your Java programs are being executed. It also includes browser plugins for applet execution.
 2. **The Java Development Kit(JDK)** is the **full featured Software Development Kit for Java**, including the **JRE**, the **compilers** and tools (like **Javadoc**, and **Java Debugger**), in order for an user to develop , compile and execure

## What is an applet. What is the difference between an applet and a Java Application

An **applet** is a **small Java program** that **runs in a web browser or an applet viewer**. Applet and applet viewers where deprecated in Java 9.
* **Applets are executed within a Java enabled browser**.
* **Java application is a standalone Java program** that can be executed outside of a browser.
* **Java requires a main method** with a specific signature to start
* Applets use a more restrictive security policy than Java. (Won't study cause it was deprecated)
*** Both require a JVM.**

## What is a servlet
 Is a Java programming language class used to process client requests and generate dynamic web content. Are mostly used to process or store data submitted by an HTML form, provide dynamic content and manage state information that does not exist in the stateless HTTP protocol.

### Key Characteristics:
1. Server-side component: Servlets are designed to handle client requests (typically HTTP requests) and generate responses (such as HTML, JSON, or XML) that are sent back to the client.
2. Platform-independent: Since servlets are written in Java, they are platform-independent and can run on any operating system that supports a Java-compatible server (e.g., Apache Tomcat).
3. Lifecycle management: Servlets are managed by a servlet container (like Apache Tomcat), which handles the lifecycle of the servlet, including loading, initialization, execution, and destruction.

### Servlet Containers
* Apache Tomcat
* Jetty
* GlassFish

### Modern Alternatives:
Spring MVC, JavaServer Faces(JSF)

# What is a JSP Page?
Is a text document that contains 2 types of text:
 - static data
 - JSP elements

If it is for frontend I wont use it. Period.

# What is Binary Search
See [Binary Search](https://github.com/michelfrometa/studies/wiki/Algorithms#binary-search)

# How HashMap works in Java?
[A HashMap in Java stores key-value pairs](http://www.javacodegeeks.com/2014/03/how-hashmap-works-in-java.html). The [HashMap](http://docs.oracle.com/javase/7/docs/api/java/util/HashMap.html) requires a hash function and uses hashCode and equals methods, in order to put and retrieve elements to and from the collection respectively. When the put method is invoked, the [HashMap](http://docs.oracle.com/javase/7/docs/api/java/util/HashMap.html) calculates the hash value of the key and stores the pair in the appropriate index inside the collection. If the key exists, its value is updated with the new value. Some important characteristics of a [HashMap](http://docs.oracle.com/javase/7/docs/api/java/util/HashMap.html) are its capacity, its load factor and the threshold resizing.

# What are the data types supported by Java? What is Autoboxing and Unboxing?

* byte
* short
* int
* long
* float
* double
* boolean
* char

**Autoboxing **is the automatic conversion made by the Java compiler between the primitive types and their corresponding object wrapper classes. If the conversion goes the other way, this operation is called **Unboxing**.

# What does System.gc() and Runtime.gc() methods do?

These methods can be used as a hint to the JVM, in order to start a garbage collection. However, this it is up to the Java Virtual Machine (JVM) to start the garbage collection immediately or later in time.

# What is the difference between processes and threads?

The main difference between them is that

 * a Process is a program which is executing some code
 * a Thread is an independent path of execution in the process.

 A **process can have more than one thread for doing independent task** e.g. a thread for reading data from disk, a thread for processing that data and another thread for sending that data over the network.

# What differences exist between Hashmap and Hashtable?

 * **Hashtable is synchronized, whereas HashMap is not**. This makes HashMap better for non-threaded applications, as unsynchronized Objects typically perform better than synchronized ones.

 * Hashtable does not allow null keys or values. HashMap allows one null key and any number of null values.

 * One of HashMap's subclasses is LinkedHashMap, so in the event that you'd want predictable iteration order (which is insertion order by default), you could easily swap out the HashMap for a LinkedHashMap. This wouldn't be as easy if you were using Hashtable.

# What is the difference between Exception and Error in Java?

 * An Error "indicates serious problems that a reasonable application should not try to catch."
 * An Exception "indicates conditions that a reasonable application might want to catch."

# What does the static keyword mean? Can you override private or static method in Java?

The static keyword denotes that a member variable or method can be accessed, without requiring an instantiation of the class to which it belongs.

An user cannot override static methods in Java, because **method overriding is based upon dynamic binding at runtime** and **static methods are statically binded at compile time**. **A static method is not associated with any instance of a class** so the concept is not applicable.

# What are the basic interfaces of Java Collections Framework?

Collection, Set, List and Map

# What is an Iterator?

The Iterator interface provides a number of methods that are able to iterate over any Collection. Each Java Collection contains the Iterator method that returns an Iterator instance. Iterators are capable of removing elements from the underlying collection during the iteration.

# What is the purpose of Garbage Collection in Java, and when is it used?

Identify and discard those objects that are no longer needed by the application, in order for the resources to be reclaimend and reused.

# When does an Object becomes eligible for Garbage Collection in Java?

When it becomes unrecheable to the program in which it is currently used.

# What is the importance of finally block in exception handling?

A finally block will always be executed, whether or not an exception is actually thrown. Even in the case where the catch statement is missing and an exception is thrown, the finally block will still be executed. Last thing to mention is that the finally block is used to release resources like I/O buffers, database connections, etc.

# What are pass by reference and pass by value?

 * When an object is passed by value, this means that a copy of the object is passed. Thus, even if changes are made to that object, it doesn’t affect the original value.
 * When an object is passed by reference, this means that the actual object is not passed, rather a reference of the object is passed. Thus, any changes made by the external method, are also reflected in all places.

# What is a Java Applet?

A Java Applet is program that can be included in a HTML page and be executed in a java enabled client browser. Applets are used for creating dynamic and interactive web applications.

# What will happen to the Exception object after exception habdlin

The Exception object will be garbage collected in the next garbage collection.

# What is the difference between an Interface and an Abstract class?

 * **All methods in an interface are implicitly abstract**. On the other hand, an **abstract class may contain both abstract and non-abstract methods**.

 * **A class** may implement a number of Interfaces, but **can extend only one abstract** class.

 * In order for a class to implement an interface, it must implement all its declared methods. However, **a class may not implement all declared methods of an abstract class**. Though, in this case, the sub-class must also be declared as abstract.

 * **Abstract classes can implement interfaces without even providing the implementation of interface methods.**

 * Variables declared in a Java interface is by default final. An abstract class may contain non-final variables.

 * **Members of a Java interface are public by default**. A member of an abstract class can either be private, protected or public.

 * An interface is absolutely abstract and cannot be instantiated. An abstract class also cannot be instantiated, but can be invoked if it contains a main method.

# What do you know about the Big-O notation and can you give some examples with respect to different data structures?

The Big-O notation simply describes how well an algorithm scales or performs in the worst case scenario as the number of elements in a data structure increases. The Big-O notation can also be used to describe other behavior such as memory consumption. Since the collection classes are actually data structures, we usually use the Big-O notation to chose the best implementation to use, based on time, memory and performance. Big-O notation can give a good indication about performance for large amounts of data.

# What is Function Overriding and Overloading in Java?

* **Method overloading**: Two or more methods in the same class have the **exact same name**, but **different parameters**.
* **Method overriding**: A child class redefined the same method as a parent class.

# What is the purpose of Class.forName method?

This method is used to method is used to load the driver that will establish a connection to the database.

# What is JDBC?

JDBC is an abstraction layer that allows users to choose between databases. JDBC enables developers to write database applications in Java, without having to concern themselves with the underlying details of a particular database.

# What are directives?

Is something related with JSP and it is deprecated. Forget about it.

## Whay Collection does not extend Cloneable and Serializable interfaces?

Java's design leaves the decision of supporting cloning and serialization to the specific collection implementations, providing more flexibility and control to developers.

![image](https://github.com/user-attachments/assets/b337c70a-11e3-4e72-b0e0-b6964c12271f)

 Key Points:

 * Cloneable Support: Most collections that implement Cloneable provide a shallow copy by default.

 * Serializable Support: Many collections are serializable, but the objects contained within the collection must also be serializable for the entire collection to be serialized properly.

 * Better Alternatives: **In modern Java, alternatives like copy constructors or factory methods are often preferred because they provide more control and are less error-prone.**

##  What is a shallow copy?

Fields of the object are copíed, but if a field is a reference to another object, only the reference is copied, not the object itself.

## What is the tradeoff between using an unordered array versus an ordered array?

 * **Unordered Arrays**: They excel in situations where insertion is frequent, and search time isn’t critical. It’s more suited for scenarios where you add elements more than you search or need to preserve any order.

 * **Ordered Arrays**: They are advantageous when frequent searches are required, as the sorted nature allows faster searching via algorithms like binary search. However, the cost of maintaining order during insertion and deletion can make it less efficient when those operations are frequent.

The choice depends on the specific use case, balancing between fast insertion (unordered array) versus efficient searching (ordered array).

## Explain different ways of creating a thread. Which one would you prefer and why?

1. Extending the Thread class

```
class MyThread extends Thread {
    public void run() {
        System.out.println("Thread is running...");
    }
}

public class Main {
    public static void main(String[] args) {
        MyThread thread = new MyThread();
        thread.start();
    }
}
```

2.  Implementing the Runnable interface

```
class MyRunnable implements Runnable {
    public void run() {
        System.out.println("Thread is running...");
    }
}

public class Main {
    public static void main(String[] args) {
        Thread thread = new Thread(new MyRunnable());
        thread.start();
    }
}
```

3. Using a lambda expression (with Java 8 and above)

```
public class Main {
    public static void main(String[] args) {
        Thread thread = new Thread(() -> {
            System.out.println("Thread is running...");
        });
        thread.start();
    }
}
```

4. Using ExecutorService (Thread Pool)

```
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newFixedThreadPool(2);
        executor.execute(() -> System.out.println("Thread 1 is running..."));
        executor.execute(() -> System.out.println("Thread 2 is running..."));
        executor.shutdown();
    }
}
```

5. Using the FutureTask class

```
import java.util.concurrent.Callable;
import java.util.concurrent.FutureTask;

public class Main {
    public static void main(String[] args) throws Exception {
        Callable<String> callable = () -> "Task result";
        FutureTask<String> futureTask = new FutureTask<>(callable);
        Thread thread = new Thread(futureTask);
        thread.start();
        System.out.println("Result: " + futureTask.get());
    }
}
```

**Preferred Approach**
For most scenarios, **implementing the Runnable interface (or using lambda expressions with it) is the preferred approach** because:

 * It allows for better flexibility since your class can extend another class.
 * It separates the task logic from the thread management, promoting better design.
 * It’s easy to read and understand while providing reusability.
 * For complex cases involving multiple threads or thread management, I would prefer using ExecutorService to manage thread pools. It efficiently handles thread lifecycle, reduces the overhead of creating new threads repeatedly, and allows for better scalability in concurrent applications.

## How does finaly block differs from finalize() method?

* finally

```
try {
    // Code that may throw an exception
} catch (Exception e) {
    // Handle exception
} finally {
    // Cleanup code, e.g., close a file or database connection
}
```

* finalize() **Deprecated**. Was intended to allow objects to release resources before being moved from memory

## What is Comparable and Comparator interface? List their differences

* Comparable is used when you want a class to define **its** natural sorting order.

```
public class Person implements Comparable<Person> {
    private String name;
    private int age;
    
    @Override
    public int compareTo(Person other) {
        return this.age - other.age; // Natural ordering by age
    }
}
```

* Comparator is used when you need more flexibility, such as sorting by multiple criteria or when you don’t want to modify the class itself.

```
public class NameComparator implements Comparator<Person> {
    @Override
    public int compare(Person p1, Person p2) {
        return p1.getName().compareTo(p2.getName()); // Comparison by name
    }
}

```

## What is the structure of Java Heap?
```
Heap Memory:
----------------------------------
|      Young Generation          |
|  |------------------------|   |
|  |  Eden  | S0 | S1        |   |
|  |------------------------|   |
|                              |
|       Old Generation          |
----------------------------------
       |      Metaspace        |
----------------------------------
```

1. Young Generation

**Eden Space:**

 This is where new objects are initially allocated. Most objects are short-lived and quickly become eligible for garbage collection, so they often don’t stay in this space for long.
**Survivor Spaces** (S0 and S1):

 When objects survive one or more garbage collection cycles in the Eden space, they are moved to the survivor spaces (S0 and S1). These are two regions, and the objects are moved between them during minor garbage collections.

Garbage Collection Strategy for Young Generation: The young generation uses a garbage collection algorithm called **Minor GC**, which is fast but occurs frequently because objects tend to have short lifetimes.

2. Old Generation

It holds objects that are not subject to frequent garbage collection. The garbage collection for this space is known as **Major GC** (or Full GC) and is slower compared to Minor GC but occurs less frequently.

3. Metaspace

Stores class metadata and other runtime information related to classes and methods. Metaspace **grows dynamically depending on the needs of the application and the underlying native memory**.

4. Additional Memory Areas

* Code Cache:

Just-in-time (JIT) compiled code for faster execution.

* Thread stacks:

Not part of the Heap


## Does Java support multiple inheritance?

Only through interfaces.

## What differences exist between Iterator and ListIterator?

while both Iterator and ListIterator allow for iteration over elements in a collection, **ListIterator provides more functionality**, particularly **for lists**, making it a **better choice when you need to navigate in both directions and modify the list during iteration**.

**ListIterator provides methods to get the current index position(nextIndex(), previousIndex())**

## What is the difference between fail-fast and fail-safe?

* Fail-Fast: Quickly detects and reports errors to prevent the system from running in an invalid state. It's focused on early detection and debugging. 
Use Cases: Scenarios where immediate feedback is essential, such as in **data validation**, **resource management**, or when working with **critical systems where state integrity is paramount**.

* Fail-Safe: Ensures continued operation or transitions to a safe state in the event of a failure, prioritizing system reliability and safety.
Use Cases: Critical systems like safety-critical applications (e.g., **aviation**, **medical devices**) where it's vital to maintain operation or minimize damage even in case of failure.

## What is the difference between Enumeration and Iterator interfaces?
**Enumeration is deprecated**

## What is the difference between throw and throws?

* **throw**: Used to actually throw an exception.
* **throws**: Used to declare that a method might throw exceptions, allowing the caller to handle them.

## Can you access non static variables in static context?

In Java, you **cannot directly access non-static variables (instance variables) from a static context** (such as a static method or static block) because static members belong to the class itself rather than to any specific instance of the class.
However, you **can access non-static variables from a static context by first creating an instance of the class**.

```
public class Example {
    private int instanceVariable = 10;

    public static void staticMethod() {
        // Create an instance of Example
        Example example = new Example();
        // Now access the non-static variable
        System.out.println(example.instanceVariable);
    }

    public static void main(String[] args) {
        staticMethod(); // This will print 10
    }
}
```

## What is the importance of hashCode() and equals() methods?

1. Object Comparison:

 equals() is used to compare two objects for equality. **The default implementation in the Object class compares memory addresses, but overriding equals() allows for meaningful comparisons between objects**. For instance, two different instances of a class might represent the same logical entity (like two Person objects with the same name and age).

2. Hashing:

hashCode() method is used to determine the bucket where the object will be store

## What is the difference between ArrayList and LinkedList?

 * ArrayList: Internally uses a dynamic array. When the array reaches its capacity, it is resized by creating a new array and copying the 
 elements over. Is optimal for random access and sequential adds/removals at the end.
 * LinkedList: Uses a doubly linked list where each element (node) holds references to both the next and previous elements. Is better for frequent insertions/deletions in the middle or beginning.

## If an object reference is set to null, will the Garbage Collector inmediately free the memory held by that object?

No, the memory held by the object will not be immediately freed just because the object reference is set to null. The Java Garbage Collector (GC) will only reclaim memory when it runs, and the timing of that is determined by the JVM's internal algorithms. The object becomes eligible for garbage collection once there are no more live references to it, but the GC may not run immediately. When it does run, it will find and reclaim memory from objects that are no longer reachable.

## What is the difference between Array and ArrayList? When will you use Array over ArrayList?


| **Feature**        | **Array**                                         | **ArrayList**                                      |
|--------------------|---------------------------------------------------|---------------------------------------------------|
| **Size**           | Fixed size, cannot be resized once created        | Dynamic size, can grow or shrink automatically    |
| **Performance**    | Faster, direct access to elements                 | Slightly slower due to resizing and other operations |
| **Data Type**      | Can store both primitives and objects             | Can only store objects (primitives require boxing) |
| **Memory**         | Uses less memory (no resizing overhead)           | Uses more memory due to additional metadata       |
| **Generics**       | Does not support generics                         | Supports generics, providing type safety          |
| **Flexibility**    | Less flexible, size must be known beforehand      | More flexible, size adjusts automatically         |
| **Syntax**         | More straightforward, especially for primitives   | Requires more abstraction, especially with objects|
| **Usage Scenario** | Best for fixed-size, performance-critical data    | Best for dynamic-size collections                 |
| **Primitives**     | Supports primitive types directly                 | Requires boxing/unboxing of primitives            |

 When to Use Array Over ArrayList:

 * When you know the number of elements beforehand and this number won't change.
 * If you need fast access or modification (especially with large data sets), and don't need the dynamic resizing that ArrayList provides.
 * If you need to work with primitives, since ArrayList requires boxing and unboxing to handle primitive data types, which can add overhead.

 **In summary, use Array for efficiency and simplicity when you have a fixed-size,**

## What is a deadlock?

A deadlock is a situation in computing where two or more threads (or processes) are unable to proceed because each is waiting for the other to release a resource. This typically happens in multi-threaded or multi-process environments where multiple entities need access to shared resources, and they end up in a circular dependency.

To explain it more clearly:

 1. Mutual Exclusion:

 At least one resource must be held in a non-shareable mode. Only one thread can use the resource at a time.

2. Hold and Wait: 

A thread is holding at least one resource and is waiting for additional resources that are currently held by other threads.

3. No Preemption:

 Resources cannot be forcibly removed from the threads holding them; they must be released voluntarily.

4. Circular Wait:

 A set of two or more threads forms a circular chain where each thread waits for a resource that the next thread in the chain holds.


**When these conditions are met, a deadlock occurs**, leading to the involved threads being stuck indefinitely unless external intervention occurs (e.g., killing a thread or restarting the process).

## What is the advantage of PreparedStatement over Statement?

![image](https://github.com/user-attachments/assets/6ea52716-68e6-43f3-8e43-ee5d26dc4349)

## Explain the role of Drivewr in JDBC

In JDBC (Java Database Connectivity), the Driver interface plays a crucial role as a connector between the Java application and a specific database. It acts as an intermediary that implements the actual communication with the database based on the database's protocol.

## What are Scriptlets?
DEPRECATED

## What is the role of `stub`in RMI?
OUTDATED

## What is static initilizer?
```
public class MyClass {
    static int staticVar;
    
    // Static initializer block
    static {
        staticVar = 10;
        System.out.println("Static initializer executed");
    }

    public static void main(String[] args) {
        System.out.println(staticVar); // Outputs: 10
    }
}

```

## What is the difference between public, protected, package-private and private in Java?

![image](https://github.com/user-attachments/assets/3717dfd1-0752-4096-a019-0ec851b79a7a)

## What is the difference between == and equals?

 * Use == when you want to check if two references point to the same object.
 * Use equals() when you want to check if two objects are logically equivalent in terms of their values.

## How can I synchronize 2 Java processes?

Message Queues(RabbitMQ, KAfka, etc) Event Driven Architecture
Sockets
Inter Process Communication(IPC) with Files
Database Flags

## What is exactly a JavaBean?

In Resume a POJO that extends Serializable

## Can an enum be extended?

No, they are implicitly final, meaning they can not be subclassed.

## What is the JIT?

Just-In-Time compilation. It is a technique used in runtime environments to improve the performance of application that run on virtual machines.

Compilation: Instead of compiling the entire program ahead of time (as with traditional compilers), the JIT compiler translates bytecode or intermediate code into native machine code during execution.

Execution: The JIT compiler analyzes the code as it runs, optimizing frequently executed paths. This means that it can apply optimizations based on the actual usage patterns of the application, which may not be apparent at compile time.

Caching: Once a section of code has been compiled into native code, it is cached. Future calls to that code can then be executed directly from the cache, improving performance.

Considerations:
Startup Time: There may be an initial delay in performance as the JIT compiler processes the bytecode, which can be an issue for short-running applications.
Memory Usage: The JIT compilation process may require additional memory for storing compiled code.

## Compare the sleep() and wait() methods in Java.

 * Context: sleep() is a static method of the Thread class, while wait() is an instance method of the Object class.

 * Locking: sleep() does not affect locks, while wait() releases the lock on the object and waits for it to be notified.

 * Purpose: sleep() is used for creating delays, whereas wait() is used for synchronization between threads.

 * Synchronized Context: wait() must be called within a synchronized block, while sleep() can be called from any point in the code.

Conclusion
In summary, use sleep() when you want to pause execution for a certain period without caring about thread communication or synchronization, and use wait() when you need to coordinate actions between threads through notifying and waiting.

## Why is Java not a pure object oriented language?

Java is not considered a pure object-oriented language because it supports primitive data types (e.g., int, char, double, etc.) in addition to objects. In a purely object-oriented language, everything should be represented as an object, and there shouldn't be any distinction between primitive types and object types.

## List the features of the Java Programming language?

* Object-Oriented
* Platform-Independent
* Simple and Familiar
* Secure:

Runtime environment, security APIs, bytecode verification, and the absence of explicit pointer usage

* Robust:
 
Strong memory management

* Multithreaded
* Portable
* High Performance
* Distributed:

Java supports distributed computing through its networking capabilities.

* Dynamic:

 can dynamically load classes at runtime, making it adaptable

## What do you get in the Java download file?

JDK,JRE documentation, demo and example codes and source codes.

## What is a ClassLoader?

A ClassLoader in Java is a part of the Java Runtime Environment (JRE) that dynamically loads Java classes into the Java Virtual Machine (JVM) during runtime. It is responsible for loading the bytecode of classes from various sources like the filesystem, network, or other locations, and transforming this bytecode into objects that the JVM can execute.

## What are the Memory Allocations available in Java?

Java memory allocation involves a combination of the heap for object storage, the stack for thread execution, Metaspace for class metadata, and native memory for OS interactions. Each plays a crucial role in the performance and management of Java applications.

1. Heap Memory:

 Where objects and class instances are dynamically allocated during runtime.

2. Stack Memory: 
 Thread execution, where method invocations, local variables, and references to objects in the heap are stored.

3. Metaspace:

Stores class metadata

4. Native Memory: 
This memory is used by the JVM itself, as well as for external libraries and system calls, for operations requiring interaction with the OS, such as file handling, networking, or memory mapped files.

5. PC Registers:

6: Native methos Stacks

## What are the Key differences between HEAP and STACK:

Heap:

 * Stores objects and class instances.
 * Shared among all threads.
 * Garbage collected.

Stack:

 * Stores method calls, local variables, and references to objects.
 * Each thread has its own stack.
 * Automatically cleaned up when a method exits.

#  What are the differences between C++ and Java?

C++: 

 Write once, **COMPILE** everywhere

Java: 

Write once, **RUN** everywhere

## 

