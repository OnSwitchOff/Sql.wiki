# **Bubble Sort**

Bubble Sort is a simple sorting algorithm that repeatedly steps through a list, compares adjacent elements, and swaps them if they are in the wrong order. The algorithm gets its name from the way smaller elements "bubble" to the top of the list.

Here's the implementation of the Bubble Sort algorithm in C#:
```C#
public static void BubbleSort(int[] array)
{
    int n = array.Length;
    for (int i = 0; i < n - 1; i++)
    {
        for (int j = 0; j < n - i - 1; j++)
        {
            if (array[j] > array[j + 1])
            {
                // Swap array[j] and array[j+1]
                int temp = array[j];
                array[j] = array[j + 1];
                array[j + 1] = temp;
            }
        }
    }
}
```
In this implementation, we have an outer loop that iterates from the first element to the second-to-last element (n - 1). The inner loop compares each element with its adjacent element and swaps them if they are in the wrong order.

The inner loop runs from the first element to the last unsorted element (n - i - 1). As the algorithm progresses, the largest unsorted element "bubbles" to the end of the array, so there is no need to compare already sorted elements in subsequent iterations.

After the loops complete, the array will be sorted in ascending order.

You can call the BubbleSort method by passing in your array, and it will sort the elements in-place.

Please note that Bubble Sort is not the most efficient sorting algorithm, especially for large arrays, as its average and worst-case time complexity is O(n^2). Other sorting algorithms like Merge Sort or Quick Sort often offer better performance. However, Bubble Sort can still be useful for small arrays or partially sorted arrays.

# **Selection Sort**

Selection Sort is a simple sorting algorithm that works by repeatedly finding the minimum element from the unsorted part of the array and placing it at the beginning. It divides the array into two parts: the sorted part at the beginning and the unsorted part at the end.

Here's the implementation of the Selection Sort algorithm in C#:
```C#
public static void SelectionSort(int[] array)
{
    int n = array.Length;

    for (int i = 0; i < n - 1; i++)
    {
        int minIndex = i;

        // Find the index of the minimum element in the unsorted part of the array
        for (int j = i + 1; j < n; j++)
        {
            if (array[j] < array[minIndex])
            {
                minIndex = j;
            }
        }

        // Swap the minimum element with the first element of the unsorted part
        int temp = array[minIndex];
        array[minIndex] = array[i];
        array[i] = temp;
    }
}
```
In this implementation, we have an outer loop that iterates from the first element to the second-to-last element (n - 1). For each iteration, we assume the element at index i is the minimum element.

Then, we have an inner loop that starts from the next element (i + 1) and searches for a smaller element in the unsorted part of the array. If we find a smaller element, we update the minIndex variable.

After completing the inner loop, we swap the minimum element (at minIndex) with the first element of the unsorted part (at i). This places the minimum element at its correct position in the sorted part of the array.

The outer loop continues until the entire array is sorted.

You can call the SelectionSort method by passing in your array, and it will sort the elements in-place.

Selection Sort has a time complexity of O(n^2) in all cases (average, best, and worst). It is generally not recommended for large arrays but can be useful for small lists or as a building block for more advanced sorting algorithms.

# 