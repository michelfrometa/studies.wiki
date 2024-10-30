# Searching algorithms
![image](https://github.com/user-attachments/assets/454b2cce-8052-4265-b839-0e20b3546054)


## Binary Search

Also known as half interval search, logarithmic search or binary chop. It tries to find a target value within a **sorted list** by repeatedly dividing the search interval in half. 

` List<Integer> list = Arrays.sort(Arrays.asList(1, 3, 5, 7, 9, 11, 13, 15));`

 `int target = 7;`

 `int index = **java.util.Arrays**.binarySearch(list, target)`

***
`List<Integer> list = Collections.sort(Arrays.asList(1, 3, 5, 7, 9, 11, 13, 15));`

`int target = 7;`

`int index = **java.util.Collections**.binarySearch(list, target);`

Also Guava and Apache.commons

Steps:
1. Find the middle element of the list.
2. Compare the middle element with the target.
   * If it matches, return the position of the middle element.
   * If the target is smaller, search in the left half.
   * If the target is larger, search in the right half.
3. Repeat until the target is found or the list is empty.

## Linear Search

## Jump Search

A stepwise search that jumps ahead by a fixed number of steps and performs linear searches within the intervals. Requires sorted data

## Interpolation Search

Like binary search but calculates the probable position of the target using the value of the element. Works best when elements are uniformly distributed.

## Exponential Search

First, find the range where the element is present using exponential steps, and then apply binary search within that range.

## Fibonacci Search

## Hashing (Direct Access)

# Sorting algorithms:

![image](https://github.com/user-attachments/assets/001f8786-e7e8-4123-b9e5-c673b9128aed)

Stability: A **stable sorting algorithm** preserves the relative order of elements with equal values. For example, if two employees with the same age appear in a certain order before sorting, they will appear in the same order after sorting.

In-Place: An in-place algorithm sorts the array without requiring additional significant space (O(1) extra space). This makes them memory-efficient.


## Merge Sort

Best for scenarios where stability is important and space isn't an issue, such as when sorting large linked lists.

## Bubble Sort, Selection Sort

Educational tools or useful only for very small datasets due to inefficiency.

## Quick Sort

 Often the fastest in practice, especially for large datasets, but not stable. Good for general-purpose sorting.

## Heap Sort

Provides guaranteed O(n log n) time and is in-place, but it's not stable. Useful when memory is tight.

## Counting Sort, Radix Sort:

Excellent for sorting integers within a known range.

## TimSort:

A hybrid sorting algorithm used in practice by Java (Arrays.sort()) and Python (sorted()), great for real-world data that tends to have patterns of partial order.

# Complexity analysis

 is the process of determining how efficient an algorithm is. It helps us **understand how** the algorithm's **resource usage grows as the size of the input increases**. There are two main types of complexity to consider:

## Time Complexity:
 Measures the **amount of time** an algorithm takes to complete.

Describes the **relationship between the size of the input and the number of operations** the algorithm performs. This is often expressed using **Big O Notation**, which **classifies algorithms based on their worst-case scenario**, although best-case and average-case scenarios may also be analyzed.

* ### O(1)
 **Constant Time**. Same amount of time, regardless of input size. Example: accessing an element in an array by index.

* ### O(log n)
 **Logarithmic time**. Reduces the problem size by a factor with each step. Example: [Binary Search](https://github.com/michelfrometa/studies/wiki/Algorithms#binary-search), where the input size is halved at each step
 of input size. Example: accessing an element in an array by index.

* ### O(n)
 **Linear time**. Takes time directly proportional to the size of the input. Example: Traversing an array or list.

* ### O(n lon g)
 **Linearithmic time**. Common in algorithms that involve sorting or merging. Example: [Merge Sort](https://github.com/michelfrometa/studies/wiki/Algorithms#merge-sort)

* ### O(n²)
** Quadratic Time**. Common in algorithms involving nested loops, where each element is compared with others. Example: [Bubble Sort](https://github.com/michelfrometa/studies/wiki/Algorithms#bubble-sort), [Selection Sort](https://github.com/michelfrometa/studies/wiki/Algorithms#selection-sort)

* ### O(2ⁿ)
**Exponential Time**. Time doubles with each additional input size. Example: Recursive algorithms for the Traveling Salesman Problem.

* ### O(n!)
**Factorial Time**. The time complexity grows factorially. Is common in combinatorial problems where all possible arrangements, combinations, or permutations must be explored. While these algorithms are conceptually simple, they **become computationally intractable as n grows**, leading to the need for optimization techniques like **dynamic programming, greedy algorithms, or approximation algorithms** to handle larger inputs more efficiently., Example: Brute force approach on TSP/N-Queens problem or Recursive approach on on permutations of a Collection.

* ### O(√n)

## Space Complexity

 Measures the **amount of memory or storage** an algorithm uses while running.

### O(1)

 The algorithm uses a constant amount of space, regardless of input size. Example: An iterative algorithm with no extra data structures.

### O(n)

 The algorithm uses space proportional to the input size. Example: Storing data in a new array or recursive function calls. Merge Sort uses O(n) space because it requires additional memory to store the merged arrays.

# Why is Complexity Analysis Important?
* Scalability: Helps predict how the algorithm will behave as input size increases, allowing you to choose algorithms that scale well.
* Optimization: Understanding time and space complexity allows for optimizing algorithms, making them more efficient.
* Comparisons: Provides a basis for comparing multiple algorithms and choosing the most appropriate one for a given problem.


