# **IEnumerator**

`IEnumerator` is the base interface for all non-generic enumerators. Its generic equivalent is the `System.Collections.Generic.IEnumerator<T>` interface.

The foreach statement of the C# language hides the complexity of the enumerators. Therefore, using foreach is recommended instead of directly manipulating the enumerator.

Enumerators can be used to read the data in the collection, but they cannot be used to modify the underlying collection.

The `Reset` method is provided for COM interoperability and does not need to be fully implemented; instead, the implementer can throw a NotSupportedException.

Initially, the enumerator is positioned before the first element in the collection. You must call the `MoveNext` method to advance the enumerator to the first element of the collection before reading the value of `Current`; otherwise, `Current` is undefined.

`Current` returns the same object until either `MoveNext` or `Reset` is called. `MoveNext` sets `Current` to the next element.

If `MoveNext` passes the end of the collection, the enumerator is positioned after the last element in the collection and `MoveNext` returns false. When the enumerator is at this position, subsequent calls to `MoveNext` also return false. If the last call to `MoveNext` returned false, `Current` is `undefined`.

To set `Current` to the first element of the collection again, you can call `Reset`, if it's implemented, followed by `MoveNext`. If `Reset` is not implemented, you must create a new enumerator instance to return to the first element of the collection.

_If changes are made to the collection, such as adding, modifying, or deleting elements, the behavior of the enumerator is undefined._

The enumerator does not have exclusive access to the collection; therefore, enumerating through a collection is intrinsically not a thread-safe procedure. Even when a collection is synchronized, other threads can still modify the collection, which causes the enumerator to throw an exception. To guarantee thread safety during enumeration, you can either lock the collection during the entire enumeration or catch the exceptions resulting from changes made by other threads.

# **IEnumerable**

`IEnumerable` is the base interface for all non-generic collections that can be enumerated. For the generic version of this interface see `System.Collections.Generic.IEnumerable<T>`. `IEnumerable` contains a single method, `GetEnumerator`, which returns an `IEnumerator`. `IEnumerator`provides the ability to iterate through the collection by exposing a `Current` property and `MoveNext` and `Reset` methods.

It is a best practice to implement `IEnumerable` and `IEnumerator` on your collection classes to enable the foreach syntax, however implementing `IEnumerable` is not required. If your collection does not implement `IEnumerable`, you must still follow the iterator pattern to support this syntax by providing a `GetEnumerator` method that returns an interface, class or struct. When developing with C# you must provide a class that contains a `Current` property, and `MoveNext` and `Reset` methods as described by IEnumerator, but the class does not have to implement `IEnumerator`.

# **ICollection**

The `ICollection` interface is the base interface for classes in the `System.Collections` namespace. Its generic equivalent is the `System.Collections.Generic.ICollection<T>` interface.

The `ICollection` interface extends `IEnumerable`; `IDictionary` and `IList` are more specialized interfaces that extend `ICollection`. An `IDictionary` implementation is a collection of key/value pairs, like the `Hashtable` class. An `IList` implementation is a collection of values and its members can be accessed by index, like the `ArrayList` class.

Some collections that limit access to their elements, such as the `Queue` class and the `Stack` class, directly implement the `ICollection` interface.

If neither the `IDictionary` interface nor the `IList` interface meet the requirements of the required collection, derive the new collection class from the `ICollection` interface instead for more flexibility.

# **IComparer**

Exposes a method that compares two objects.
```C#
public int Compare (object? x, object? y);
```
A signed integer that indicates the relative values of x and y:
- If less than 0, x is less than y.
- If 0, x equals y.
- If greater than 0, x is greater than y

This interface is used in conjunction with the `Array.Sort` and `Array.BinarySearch` methods. It provides a way to customize the sort order of a collection. See the Compare method for notes on parameters and return value. Its generic equivalent is the `System.Collections.Generic.IComparer<T>` interface.

The default implementation of this interface is the `Comparer` class. For the generic version of this interface, see `System.Collections.Generic.IComparer<T>`.

# **Array Class**

* Namespace: System
* Assembly: System.Runtime.dll

Provides methods for creating, manipulating, searching, and sorting arrays, thereby serving as the base class for all arrays in the common language runtime.

The **Array** class is **not** part of the **System.Collections** namespaces. However, it is still considered a collection because it is based on the **IList** interface.

The Array class is the base class for language implementations that support arrays. However, only the system and compilers can derive explicitly from the Array class. Users should employ the array constructs provided by the language.

An element is a value in an Array. The length of an Array is the total number of elements it can contain. The lower bound of an Array is the index of its first element. An Array can have any lower bound, but it has a lower bound of zero by default. A different lower bound can be defined when creating an instance of the Array class using CreateInstance. A multidimensional Array can have different bounds for each dimension. An array can have a maximum of 32 dimensions.

Unlike the classes in the System.Collections namespaces, Array has a fixed capacity. To increase the capacity, you must create a new Array object with the required capacity, copy the elements from the old Array object to the new one, and delete the old Array.

The array size is limited to a total of 4 billion elements, and to a maximum index of 0X7FEFFFFF in any given dimension (0X7FFFFFC7 for byte arrays and arrays of single-byte structures).

.NET Framework only: By default, the maximum size of an Array is 2 gigabytes (GB). In a 64-bit environment, you can avoid the size restriction by setting the enabled attribute of the gcAllowVeryLargeObjects configuration element to true in the run-time environment.

Single-dimensional arrays implement the System.Collections.Generic.IList<T>, System.Collections.Generic.ICollection<T>, System.Collections.Generic.IEnumerable<T>, System.Collections.Generic.IReadOnlyList<T> and System.Collections.Generic.IReadOnlyCollection<T> generic interfaces. The implementations are provided to arrays at run time, and as a result, the generic interfaces do not appear in the declaration syntax for the Array class. In addition, there are no reference topics for interface members that are accessible only by casting an array to the generic interface type (explicit interface implementations). The key thing to be aware of when you cast an array to one of these interfaces is that members which add, insert, or remove elements throw NotSupportedException.

Type objects provide information about array type declarations. Array objects with the same array type share the same Type object.

Type.IsArray and Type.GetElementType might not return the expected results with Array because if an array is cast to the type Array, the result is an object, not an array. That is, typeof(System.Array).IsArray returns false, and typeof(System.Array).GetElementType returns null.

The Array.Copy method copies elements not only between arrays of the same type but also between standard arrays of different types; it handles type casting automatically.

Some methods, such as CreateInstance, Copy, CopyTo, GetValue, and SetValue, provide overloads that accept 64-bit integers as parameters to accommodate large capacity arrays. LongLength and GetLongLength return 64-bit integers indicating the length of the array.

The Array is not guaranteed to be sorted. You must sort the Array prior to performing operations (such as BinarySearch) that require the Array to be sorted.

Using an Array object of pointers in native code is not supported and will throw a NotSupportedException for several methods.

```C#
int[] myIntArray = new int[5] { 1, 2, 3, 4, 5 };
```