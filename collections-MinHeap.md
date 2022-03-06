# MinHeap\[A: [Comparable](builtin-Comparable)\[A\] #read\]
<span class="source-link">[[Source]](src/collections/heap.md#L2)</span>
```pony
type MinHeap[A: Comparable[A] #read] is
  BinaryHeap[A, MinHeapPriority[A] val] ref
```

#### Type Alias For

* [BinaryHeap](collections-BinaryHeap)\[A, [MinHeapPriority](collections-MinHeapPriority)\[A\] val\] ref

---

