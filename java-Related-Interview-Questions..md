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

# 




















