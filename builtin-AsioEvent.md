# AsioEvent
<span class="source-link">[[Source]](src/builtin/asio_event.md#L6)</span>

Functions for asynchronous event notification.


```pony
primitive val AsioEvent
```

## Constructors

### create
<span class="source-link">[[Source]](src/builtin/asio_event.md#L6)</span>


```pony
new val create()
: AsioEvent val^
```

#### Returns

* [AsioEvent](builtin-AsioEvent) val^

---

## Public Functions

### none
<span class="source-link">[[Source]](src/builtin/asio_event.md#L10)</span>


An empty event.


```pony
fun box none()
: Pointer[AsioEvent val] tag
```

#### Returns

* [Pointer](builtin-Pointer)\[[AsioEvent](builtin-AsioEvent) val\] tag

---

### readable
<span class="source-link">[[Source]](src/builtin/asio_event.md#L16)</span>


Returns true if the flags contain the readable flag.


```pony
fun box readable(
  flags: U32 val)
: Bool val
```
#### Parameters

*   flags: [U32](builtin-U32) val

#### Returns

* [Bool](builtin-Bool) val

---

### writeable
<span class="source-link">[[Source]](src/builtin/asio_event.md#L22)</span>


Returns true if the flags contain the writeable flag.


```pony
fun box writeable(
  flags: U32 val)
: Bool val
```
#### Parameters

*   flags: [U32](builtin-U32) val

#### Returns

* [Bool](builtin-Bool) val

---

### disposable
<span class="source-link">[[Source]](src/builtin/asio_event.md#L28)</span>


Returns true if the event should be disposed of.


```pony
fun box disposable(
  flags: U32 val)
: Bool val
```
#### Parameters

*   flags: [U32](builtin-U32) val

#### Returns

* [Bool](builtin-Bool) val

---

### oneshotable
<span class="source-link">[[Source]](src/builtin/asio_event.md#L34)</span>


Returns true if the flags contain the oneshot flag.


```pony
fun box oneshotable(
  flags: U32 val)
: Bool val
```
#### Parameters

*   flags: [U32](builtin-U32) val

#### Returns

* [Bool](builtin-Bool) val

---

### dispose
<span class="source-link">[[Source]](src/builtin/asio_event.md#L40)</span>


```pony
fun box dispose()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### read
<span class="source-link">[[Source]](src/builtin/asio_event.md#L42)</span>


```pony
fun box read()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### write
<span class="source-link">[[Source]](src/builtin/asio_event.md#L44)</span>


```pony
fun box write()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### timer
<span class="source-link">[[Source]](src/builtin/asio_event.md#L46)</span>


```pony
fun box timer()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### signal
<span class="source-link">[[Source]](src/builtin/asio_event.md#L48)</span>


```pony
fun box signal()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### read_write
<span class="source-link">[[Source]](src/builtin/asio_event.md#L50)</span>


```pony
fun box read_write()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### oneshot
<span class="source-link">[[Source]](src/builtin/asio_event.md#L52)</span>


```pony
fun box oneshot()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### read_write_oneshot
<span class="source-link">[[Source]](src/builtin/asio_event.md#L54)</span>


```pony
fun box read_write_oneshot()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### eq
<span class="source-link">[[Source]](src/builtin/asio_event.md#L10)</span>


```pony
fun box eq(
  that: AsioEvent val)
: Bool val
```
#### Parameters

*   that: [AsioEvent](builtin-AsioEvent) val

#### Returns

* [Bool](builtin-Bool) val

---

### ne
<span class="source-link">[[Source]](src/builtin/asio_event.md#L10)</span>


```pony
fun box ne(
  that: AsioEvent val)
: Bool val
```
#### Parameters

*   that: [AsioEvent](builtin-AsioEvent) val

#### Returns

* [Bool](builtin-Bool) val

---

