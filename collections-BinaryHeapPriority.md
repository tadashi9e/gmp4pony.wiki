# BinaryHeapPriority\[A: [Comparable](builtin-Comparable)\[A\] #read\]
<span class="source-link">[[Source]](src/collections/heap.md#L131)</span>
```pony
type BinaryHeapPriority[A: Comparable[A] #read] is
  (_BinaryHeapPriority[A] val & (MinHeapPriority[A] val | MaxHeapPriority[A] val))
```

#### Type Alias For

* (_BinaryHeapPriority[A] val & ([MinHeapPriority](collections-MinHeapPriority)\[A\] val | [MaxHeapPriority](collections-MaxHeapPriority)\[A\] val))

---

