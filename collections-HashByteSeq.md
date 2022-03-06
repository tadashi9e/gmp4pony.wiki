# HashByteSeq
<span class="source-link">[[Source]](src/collections/hashable.md#L107)</span>

Hash and equality functions for arbitrary ByteSeq.


```pony
primitive val HashByteSeq is
  HashFunction[(String box | Array[U8 val] box)] val,
  HashFunction64[(String box | Array[U8 val] box)] val
```

#### Implements

* [HashFunction](collections-HashFunction)\[([String](builtin-String) box | [Array](builtin-Array)\[[U8](builtin-U8) val\] box)\] val
* [HashFunction64](collections-HashFunction64)\[([String](builtin-String) box | [Array](builtin-Array)\[[U8](builtin-U8) val\] box)\] val

---

## Constructors

### create
<span class="source-link">[[Source]](src/collections/hashable.md#L107)</span>


```pony
new val create()
: HashByteSeq val^
```

#### Returns

* [HashByteSeq](collections-HashByteSeq) val^

---

## Public Functions

### hash
<span class="source-link">[[Source]](src/collections/hashable.md#L112)</span>


```pony
fun box hash(
  x: (String box | Array[U8 val] box))
: USize val
```
#### Parameters

*   x: ([String](builtin-String) box | [Array](builtin-Array)\[[U8](builtin-U8) val\] box)

#### Returns

* [USize](builtin-USize) val

---

### hash64
<span class="source-link">[[Source]](src/collections/hashable.md#L115)</span>


```pony
fun box hash64(
  x: (String box | Array[U8 val] box))
: U64 val
```
#### Parameters

*   x: ([String](builtin-String) box | [Array](builtin-Array)\[[U8](builtin-U8) val\] box)

#### Returns

* [U64](builtin-U64) val

---

### eq
<span class="source-link">[[Source]](src/collections/hashable.md#L118)</span>


```pony
fun box eq(
  x: (String box | Array[U8 val] box),
  y: (String box | Array[U8 val] box))
: Bool val
```
#### Parameters

*   x: ([String](builtin-String) box | [Array](builtin-Array)\[[U8](builtin-U8) val\] box)
*   y: ([String](builtin-String) box | [Array](builtin-Array)\[[U8](builtin-U8) val\] box)

#### Returns

* [Bool](builtin-Bool) val

---

### ne
<span class="source-link">[[Source]](src/collections/hashable.md#L112)</span>


```pony
fun box ne(
  that: HashByteSeq val)
: Bool val
```
#### Parameters

*   that: [HashByteSeq](collections-HashByteSeq) val

#### Returns

* [Bool](builtin-Bool) val

---

