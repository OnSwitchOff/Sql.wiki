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

# Insertion Sort

Insertion Sort is a simple sorting algorithm that builds the final sorted array one item at a time. It works by iterating through the array and continuously inserting each element into its correct position in the already sorted portion of the array.

Here's the implementation of the Insertion Sort algorithm in C#:
```C#
public static void InsertionSort(int[] array)
{
    int n = array.Length;

    for (int i = 1; i < n; i++)
    {
        int key = array[i];
        int j = i - 1;

        // Move elements greater than the key to the right
        while (j >= 0 && array[j] > key)
        {
            array[j + 1] = array[j];
            j--;
        }

        // Insert the key in its correct position
        array[j + 1] = key;
    }
}
```
In this implementation, we start from the second element (i = 1) and assume it is the first element of the sorted portion. We store it in the key variable.

We then iterate backwards (j) from the current element and compare it with the elements in the sorted portion of the array. If we find an element greater than the key, we shift it to the right to make room for the key.

After finding the correct position for the key, we insert it at j + 1.

The outer loop continues until all elements have been inserted into their correct positions, resulting in a fully sorted array.

You can call the InsertionSort method by passing in your array, and it will sort the elements in-place.

Insertion Sort has a time complexity of O(n^2) in the worst case, but it performs efficiently for small arrays or partially sorted arrays. It is also an online algorithm, meaning it can sort data as it receives it.

# **Merge Sort**

Merge Sort is a popular and efficient sorting algorithm that follows the divide-and-conquer approach. It works by recursively dividing the array into smaller subarrays, sorting them individually, and then merging them back together to produce a sorted array.

Here's the implementation of the Merge Sort algorithm in C#:
```C#
public static void MergeSort(int[] array)
{
    int n = array.Length;

    // Base case: if the array has one or zero elements, it is already sorted
    if (n <= 1)
    {
        return;
    }

    // Divide the array into two halves
    int mid = n / 2;
    int[] leftArray = new int[mid];
    int[] rightArray = new int[n - mid];

    Array.Copy(array, 0, leftArray, 0, mid);
    Array.Copy(array, mid, rightArray, 0, n - mid);

    // Recursively sort the two halves
    MergeSort(leftArray);
    MergeSort(rightArray);

    // Merge the sorted halves
    Merge(leftArray, rightArray, array);
}

private static void Merge(int[] leftArray, int[] rightArray, int[] resultArray)
{
    int leftLength = leftArray.Length;
    int rightLength = rightArray.Length;
    int i = 0; // index for leftArray
    int j = 0; // index for rightArray
    int k = 0; // index for resultArray

    // Compare elements from both arrays and place them in the result array in sorted order
    while (i < leftLength && j < rightLength)
    {
        if (leftArray[i] <= rightArray[j])
        {
            resultArray[k] = leftArray[i];
            i++;
        }
        else
        {
            resultArray[k] = rightArray[j];
            j++;
        }
        k++;
    }

    // Copy any remaining elements from the left array
    while (i < leftLength)
    {
        resultArray[k] = leftArray[i];
        i++;
        k++;
    }

    // Copy any remaining elements from the right array
    while (j < rightLength)
    {
        resultArray[k] = rightArray[j];
        j++;
        k++;
    }
}
```

In this implementation, the MergeSort method is the entry point for the Merge Sort algorithm. It takes the input array as a parameter.

The base case is when the array has one or zero elements, as they are already considered sorted.

In the recursive step, the array is divided into two halves by finding the mid-point. The left and right halves are then recursively sorted using the MergeSort method.

After sorting the two halves, the Merge method is called to merge the sorted halves back into the original array. This method compares the elements from the left and right arrays and places them in the result array (array) in sorted order.

The Merge Sort algorithm has a time complexity of O(n log n) in all cases (average, best, and worst), making it efficient for large arrays. It is a stable sorting algorithm, meaning it preserves the relative order of equal elements.

You can call the MergeSort method by passing in your array, and it will sort the elements in-place.

# **Quick Sort**

Quick Sort is a widely used sorting algorithm that follows the divide-and-conquer approach. It works by selecting a pivot element from the array, partitioning the other elements into two subarrays based on whether they are less than or greater than the pivot, and recursively sorting the subarrays.

Here's the implementation of the Quick Sort algorithm in C#:
```C#
public static void QuickSort(int[] array)
{
    QuickSort(array, 0, array.Length - 1);
}

private static void QuickSort(int[] array, int low, int high)
{
    if (low < high)
    {
        // Partition the array, and get the index of the pivot
        int pivotIndex = Partition(array, low, high);

        // Recursively sort the subarrays before and after the pivot
        QuickSort(array, low, pivotIndex - 1);
        QuickSort(array, pivotIndex + 1, high);
    }
}

private static int Partition(int[] array, int low, int high)
{
    // Choose the rightmost element as the pivot
    int pivot = array[high];
    int i = low - 1;

    for (int j = low; j < high; j++)
    {
        // If the current element is smaller than or equal to the pivot, swap it with the element at index i
        if (array[j] <= pivot)
        {
            i++;
            Swap(array, i, j);
        }
    }

    // Swap the pivot (which is currently at the end) with the element at index i + 1
    Swap(array, i + 1, high);

    // Return the index of the pivot
    return i + 1;
}

private static void Swap(int[] array, int i, int j)
{
    int temp = array[i];
    array[i] = array[j];
    array[j] = temp;
}
```

In this implementation, the QuickSort method serves as the entry point for the Quick Sort algorithm. It takes the input array as a parameter and calls the overloaded QuickSort method with additional parameters low and high.

The QuickSort method uses recursion to divide the array into subarrays and sort them. The base case occurs when low becomes greater than or equal to high, indicating a subarray of one element or an empty subarray.

The Partition method is responsible for selecting a pivot element and rearranging the elements in the array such that all elements less than the pivot are placed to its left and all elements greater than the pivot are placed to its right. It returns the index of the pivot after the partitioning process.

The Swap method is a helper method used to swap elements in the array.

By recursively applying the partitioning and sorting steps, Quick Sort efficiently sorts the array in-place. It has an average and best-case time complexity of O(n log n) and a worst-case time complexity of O(n^2). However, the worst-case scenario is unlikely to occur in practice due to the random selection of the pivot.

You can call the QuickSort method by passing in your array, and it will sort the elements in-place.

# **Heap Sort**

Heap Sort is a comparison-based sorting algorithm that leverages the properties of a binary heap data structure. It first builds a max heap or min heap from the input array and then repeatedly extracts the root element (maximum or minimum) from the heap, resulting in a sorted array.

Here's the implementation of the Heap Sort algorithm in C#:
```C#
public static void HeapSort(int[] array)
{
    int n = array.Length;

    // Build max heap
    BuildMaxHeap(array, n);

    // Extract elements from the heap one by one
    for (int i = n - 1; i > 0; i--)
    {
        // Swap the root (maximum) element with the last element
        Swap(array, 0, i);

        // Heapify the reduced heap
        Heapify(array, i, 0);
    }
}

private static void BuildMaxHeap(int[] array, int n)
{
    // Start from the last non-leaf node and heapify all nodes in reverse order
    for (int i = (n / 2) - 1; i >= 0; i--)
    {
        Heapify(array, n, i);
    }
}

private static void Heapify(int[] array, int n, int i)
{
    int largest = i;  // Initialize the largest as the root
    int left = 2 * i + 1;  // Left child
    int right = 2 * i + 2;  // Right child

    // If the left child is larger than the root
    if (left < n && array[left] > array[largest])
    {
        largest = left;
    }

    // If the right child is larger than the current largest
    if (right < n && array[right] > array[largest])
    {
        largest = right;
    }

    // If the largest is not the root, swap the root with the largest and recursively heapify the affected sub-tree
    if (largest != i)
    {
        Swap(array, i, largest);
        Heapify(array, n, largest);
    }
}

private static void Swap(int[] array, int i, int j)
{
    int temp = array[i];
    array[i] = array[j];
    array[j] = temp;
}
```

In this implementation, the HeapSort method serves as the entry point for the Heap Sort algorithm. It takes the input array as a parameter and calls the BuildMaxHeap method to create a max heap from the array.

The BuildMaxHeap method starts from the last non-leaf node and heapifies each node in reverse order to ensure that the max heap property is maintained.

The Heapify method is responsible for heapifying a subtree rooted at the given index. It compares the current node with its left and right child (if they exist) to find the largest element among them. If the largest element is not the current node, it swaps the elements and recursively calls Heapify on the affected sub-tree.

After building the max heap, the HeapSort method repeatedly extracts the maximum element from the root of the heap by swapping it with the last element and reducing the heap size. It then restores the max heap property by calling Heapify on the reduced heap.

Heap Sort has a time complexity of O(n log n) in all cases (average, best, and worst), making it efficient for sorting large arrays. However, it is not a stable sorting algorithm.