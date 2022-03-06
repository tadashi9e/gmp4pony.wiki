# MaxHeap\[A: [Comparable](builtin-Comparable)\[A\] #read\]
<span class="source-link">[[Source]](src/collections/heap.md#L3)</span>
```pony
type MaxHeap[A: Comparable[A] #read] is
  BinaryHeap[A, MaxHeapPriority[A] val] ref
```

#### Type Alias For

* [BinaryHeap](collections-BinaryHeap)\[A, [MaxHeapPriority](collections-MaxHeapPriority)\[A\] val\] ref

---

