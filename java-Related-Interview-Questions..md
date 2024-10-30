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



