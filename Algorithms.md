# Searching algorithms

## Binary Search
Also known as half interval search, logarithmic search or binary chop

# Sorting algorithms:

## Merge Sort

## Bubble Sort

## Selection Sort

Preconditions:

* **List is sorted**

# Complexity analysis

 is the process of determining how efficient an algorithm is. It helps us **understand how** the algorithm's **resource usage grows as the size of the input increases**. There are two main types of complexity to consider:

## Time Complexity: Measures the **amount of time** an algorithm takes to complete.

Describes the **relationship between the size of the input and the number of operations** the algorithm performs. This is often expressed using **Big O Notation**, which **classifies algorithms based on their worst-case scenario**, although best-case and average-case scenarios may also be analyzed.

* ### O(1): Constant Time

 Same amount of time, regardless of input size. Example: accessing an element in an array by index.

* ### O(log n): Logarithmic time

 Reduces the problem size by a factor with each step. Example: [Binary Search](https://github.com/michelfrometa/studies/wiki/Algorithms#binary-search), where the input size is halved at each step
 of input size. Example: accessing an element in an array by index.

* ### O(n): Linear time

Takes time directly proportional to the size of the input. Example: Traversing an array or list.

* ### O(n lon g): Linearithmic time

Common in algorithms that involve sorting or merging. Example: [Merge Sort](https://github.com/michelfrometa/studies/wiki/Algorithms#merge-sort)

* ### O(n²): Quadratic Time

Common in algorithms involving nested loops, where each element is compared with others. Example: [Bubble Sort](https://github.com/michelfrometa/studies/wiki/Algorithms#bubble-sort), [Selection Sort](https://github.com/michelfrometa/studies/wiki/Algorithms#selection-sort)

* ### O(2ⁿ): Exponential Time

Time doubles with each additional input size. Example: Recursive algorithms for problems like the [Traveling Salesman Problem **buscar**](buscar).

* ### O(n!): Factorial Time

The time complexity grows factorially, usually seen in [combinatorial problems **buscar**](buscar). Example: [Generating all permutations of a list **buscar**](buscar).




## Space Complexity: Measures the **amount of memory** an algorithm uses while running.


