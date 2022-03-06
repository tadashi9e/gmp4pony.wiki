# Collections package

The Collections package provides a variety of collection classes, 
including map, set, range, heap, ring buffer, list, and flags.

`Map` - Hashmap by strutural equality (use `MapIs` for identity equality).

`Set` - A set built on top of `Map` using structural equility (use `SetIs` for identity equality).

`Range` - Iterate over a range of numbers with optional step size.

`BinaryHeap` - A priority queue implemented as a binary heap -- use a `BinaryHeapPriority` parameter to determine priority.

`RingBuffer` - A ring buffer with fixed size.

`List` - A doubly linked list.

`Flags` - A set of single bit flags (size determined upon creation).


## Public Types

* [primitive Sort](collections-Sort)
* [type Set](collections-Set)
* [type SetIs](collections-SetIs)
* [class HashSet](collections-HashSet)
* [class SetValues](collections-SetValues)
* [class RingBuffer](collections-RingBuffer)
* [class Reverse](collections-Reverse)
* [class Range](collections-Range)
* [type Map](collections-Map)
* [type MapIs](collections-MapIs)
* [class HashMap](collections-HashMap)
* [class MapKeys](collections-MapKeys)
* [class MapValues](collections-MapValues)
* [class MapPairs](collections-MapPairs)
* [class ListNode](collections-ListNode)
* [class List](collections-List)
* [class ListNodes](collections-ListNodes)
* [class ListValues](collections-ListValues)
* [type MinHeap](collections-MinHeap)
* [type MaxHeap](collections-MaxHeap)
* [class BinaryHeap](collections-BinaryHeap)
* [type BinaryHeapPriority](collections-BinaryHeapPriority)
* [primitive MinHeapPriority](collections-MinHeapPriority)
* [primitive MaxHeapPriority](collections-MaxHeapPriority)
* [interface Hashable](collections-Hashable)
* [interface Hashable64](collections-Hashable64)
* [interface HashFunction](collections-HashFunction)
* [interface HashFunction64](collections-HashFunction64)
* [primitive HashEq](collections-HashEq)
* [primitive HashEq64](collections-HashEq64)
* [primitive HashIs](collections-HashIs)
* [primitive HashByteSeq](collections-HashByteSeq)
* [interface Flag](collections-Flag)
* [class Flags](collections-Flags)
