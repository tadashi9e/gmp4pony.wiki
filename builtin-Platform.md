# Platform
<span class="source-link">[[Source]](src/builtin/platform.md#L1)</span>
```pony
primitive val Platform
```

## Constructors

### create
<span class="source-link">[[Source]](src/builtin/platform.md#L1)</span>


```pony
new val create()
: Platform val^
```

#### Returns

* [Platform](builtin-Platform) val^

---

## Public Functions

### bsd
<span class="source-link">[[Source]](src/builtin/platform.md#L2)</span>


```pony
fun box bsd()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### freebsd
<span class="source-link">[[Source]](src/builtin/platform.md#L3)</span>


```pony
fun box freebsd()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### dragonfly
<span class="source-link">[[Source]](src/builtin/platform.md#L4)</span>


```pony
fun box dragonfly()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### openbsd
<span class="source-link">[[Source]](src/builtin/platform.md#L5)</span>


```pony
fun box openbsd()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### linux
<span class="source-link">[[Source]](src/builtin/platform.md#L6)</span>


```pony
fun box linux()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### osx
<span class="source-link">[[Source]](src/builtin/platform.md#L7)</span>


```pony
fun box osx()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### posix
<span class="source-link">[[Source]](src/builtin/platform.md#L8)</span>


```pony
fun box posix()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### windows
<span class="source-link">[[Source]](src/builtin/platform.md#L9)</span>


```pony
fun box windows()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### x86
<span class="source-link">[[Source]](src/builtin/platform.md#L11)</span>


```pony
fun box x86()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### arm
<span class="source-link">[[Source]](src/builtin/platform.md#L12)</span>


```pony
fun box arm()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### lp64
<span class="source-link">[[Source]](src/builtin/platform.md#L14)</span>


```pony
fun box lp64()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### llp64
<span class="source-link">[[Source]](src/builtin/platform.md#L15)</span>


```pony
fun box llp64()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### ilp32
<span class="source-link">[[Source]](src/builtin/platform.md#L16)</span>


```pony
fun box ilp32()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### bigendian
<span class="source-link">[[Source]](src/builtin/platform.md#L18)</span>


```pony
fun box bigendian()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### littleendian
<span class="source-link">[[Source]](src/builtin/platform.md#L19)</span>


```pony
fun box littleendian()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### native128
<span class="source-link">[[Source]](src/builtin/platform.md#L21)</span>


```pony
fun box native128()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### debug
<span class="source-link">[[Source]](src/builtin/platform.md#L22)</span>


```pony
fun box debug()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### eq
<span class="source-link">[[Source]](src/builtin/platform.md#L2)</span>


```pony
fun box eq(
  that: Platform val)
: Bool val
```
#### Parameters

*   that: [Platform](builtin-Platform) val

#### Returns

* [Bool](builtin-Bool) val

---

### ne
<span class="source-link">[[Source]](src/builtin/platform.md#L2)</span>


```pony
fun box ne(
  that: Platform val)
: Bool val
```
#### Parameters

*   that: [Platform](builtin-Platform) val

#### Returns

* [Bool](builtin-Bool) val

---

