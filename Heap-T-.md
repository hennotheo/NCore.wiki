# Heap<T>

## Definition

Namespace : Nazio_LT.Tools.Core

Assembly : com.nazio_lt.ncore.dll

The heap is a sorting algorithm.

**In this page :**

```csharp
public class Heap<T>(int size) where T : IHeapableObject<T>
```

### ****Type Parameters****

**T where T**

Type of the object inheriting the singleton

**Inheritance : [IHeapableObject<T>](IHeapableObject%20T%20639f0e2db17549d8a1cff76e80d9a303.md)** 

## Public Properties

| Name | Type | Description |
| --- | --- | --- |
| count | int | Item count |
| IsEmpty | bool |  |

## Public Methods

| Name | Type | Description |
| --- | --- | --- |
| Add | void | Add an item to the heap. |
| RemoveFirst | T | Return the first item of the list. |
| Contains | bool | Return if an item is in the list. |
| UpdateItem | void | SortUp the item. |
| GetItem | T | Return the item at the specific index. |
| GetFirst | T | Return the first item of the list if it exist. |