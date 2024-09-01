# Documentation for Using Built-in Searching Functions in C

***

### Overview
This documentation provides an overview of two searching algorithms implemented in C: **Linear Search** and **Binary Search**. These algorithms are used to find a specific element in an array.

### Functions

### `l_search` 
Purpose : Performs a linear search through an array.

> Parameters:
* array: Pointer to the array to search.
* target: Pointer to the value to search for.
* size: Number of elements in the array.
* elementSize: Size of each element in the array.

> Returns:
* The index of the target value if found.
* -1 if the target value is not found in the array.

`int ans1 = l_search(arr, &target, sizeof(arr)/sizeof(arr[0]), sizeof(arr[0]));`

### `b_search`
Purpose: Performs a binary search on a sorted array.

> Parameters: 
* array: Pointer to the sorted array to search.
* target: Pointer to the value to search for.
* size: Number of elements in the array.
* elementSize: Size of each element in the array.

> Returns:
* The index of the target value if found.
* -1 if the target value is not found in the array.

`int ans2 = b_search(arr, &target, sizeof(arr)/sizeof(arr[0]), sizeof(arr[0]));`
