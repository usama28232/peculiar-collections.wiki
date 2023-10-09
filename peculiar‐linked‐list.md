[![GoDoc](https://godoc.org/pault.ag/go/piv?status.svg)](https://pkg.go.dev/github.com/usama28232/peculiar-collections/peculiar#LinkedList) 

`Peculiar-Linked-List` is an implementation of Linked-List with some general functions


Here is a quick summary of what peculiar-linked-list offers


| **Function** | **Description**|
|:-: |:-: |
| `Length` | Gets length of underlying collection |
| `AddByValue` | Adds item to linked-list by value |
| `Add` | Adds value in underlying collection |
| `AddBeforeValue` | Adds item to linked-list at before first occurrence of value |
| `AddAfterValue` | Adds item to linked-list at after first occurrence of value |
| `RemoveByValue` | Removes by value from collection |
| `Find` | Finds an item in Linked-List |
| `Head` | Gets first element from the linked-list |
| `Tail` | Gets last element from the linked-list |
| `GetItemsSlice` | Gets slice of items in peculiar-linked-list |


Here is a quick summary of what peculiar-linked-list-item offers

| **Function** | **Description**|
|:-: |:-: |
| `GetValue` | Gets peculiar-linked-list item value |
| `SetValue` | Sets peculiar-linked-list item value |
| `SetNext` | Sets peculiar-linked-list next node |
| `GetNext` | Gets peculiar-linked-list next node |
| `HasNext` | Checks if item has a next value |



## peculiar-linked-list usage

To create a new linked-list instance for int

```
linkedList:= peculiar.NewLinkedList[int]()
```

## Adding Values

To add values into linked-list

```
linkedList.AddByValue(1)
linkedList.AddByValue(2)
linkedList.AddByValue(3)
```

Or create an instance of LinkedListItem with value

```
itm4 := peculiar.NewLinkedListItemWithValue[int](4)
linkedList.Add(itm4)
```

You can also add after or before first occurrence of a value

```
itm2 := peculiar.NewLinkedListItemWithValue[int](2)
itm4 := peculiar.NewLinkedListItemWithValue[int](4)
err1 := linkedList.AddBeforeValue(3, itm2) // adds value before first occurrence of '3'
err2 := linkedList.AddAfterValue(4, itm4) // // adds value after first occurrence of '4'
```

## Removing Values

To remove value from linked-list

```
linkedList.RemoveByValue(3)
```

## Getting Values

To get a value from a linked-list

```
item, err := linkedList.Find(3)
```

Above code returns value not found error if specified value does not exists in linked-list


If you are looking for key value pair collection, here is [Peculiar-Map wiki](https://github.com/usama28232/peculiar-collections/wiki/peculiar%E2%80%90map)

