 Java Collections Framework

![image](https://github.com/user-attachments/assets/3f8a52c8-abe8-47cd-bcfb-5452519455f6)

![image](https://github.com/user-attachments/assets/be29b21d-b6e2-4904-93cf-438335caaf53)

# Java Collections Interface


## Set

 Cannot store duplicate/redundant elements in it

## List

 Ordered collection of elements with the help of indexing methods and can perform data manipulation operations such as insert, update, delete, and many more.

## Queue

The Queue is a linear Collection that offers data manipulation operations on the collection elements, and follows the FIFO(First In First Out) principle.

## Deque 

Double-Ended Queue

## Map

inherited from Java Collection Interface. The Map cannot store duplicate elements. A Map stores data using the key-value pair format. The manipulation operations are taken care of through accessing the key-value pairs.

## SortedSet 

Sorted set interface maintains mapping in ascending order. They are used for naturally ordered collection. 

## SortedMap 

 Maintains the mappings of elements in ascending critical order. SortedMap is the Map analog of SortedSet.

# Java Collection Classes

## HashSet

Stores the elements using a Hash table.HashSet allows null elements and does not follow any order to store the elements.

## TreeSet

TreeSet Class is a NavigableSet implementation based on TreeMap. Here, the **elements are ordered **using comparators. 

## ArrayList

ArrayList in java is a resizable array that is an implementation of ListInterface that allows null elements. The ArrayList has three different types of Arrays, as shown below.

One Dimensional Array
Two Dimensional Array
Multidimensional Array

 ## LinkedList

LinkedList class is an implementation of a list and deque interfaces. Linked List is similar to an array, but it does not store data in sequential data addresses, but connects the memory blocks in the sequential order and allows null elements.

There are three different types of linked lists.

 * Singly Linked List

stores elements in different memory locations and then connects them in one direction to represent them sequential

![image](https://github.com/user-attachments/assets/bc6ebd80-75ee-4c78-bda1-7856e6c3cd07)


 * Doubly Linked List
Is a Singly linked list, but a doubly linked list offers traversal in two directions.

![image](https://github.com/user-attachments/assets/831c5ff5-1e0d-45f5-972d-5590796f5455)


 * Circular Linked List

 Is a typical singly linked list. The only change is that the Circular linked List's end/tail points back to the linked List's head node. The Head and Tail Connection at the end makes the circular linked List to offer circular traversal

![image](https://github.com/user-attachments/assets/19001905-04d7-48d3-94b6-31cadb6c2d66)

## HashMap

 Is derived from the Map interface. HashMap stores data using the key-value pair method. HashMap does not allow duplicate elements.

## TreeMap
Is derived from the AbstractMap Class. TreeMap stores elements in the form of key-value pairs. TreeMap does not allow null and duplicate values in the collection.

#































































































































































































































