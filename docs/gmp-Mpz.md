# Mpz
<span class="source-link">[[Source]](src/gmp/mpz.md#L23)</span>

mpz_t wrapper class


```pony
class ref Mpz
```

## Constructors

### create
<span class="source-link">[[Source]](src/gmp/mpz.md#L29)</span>


Initialize to 0 (mpz_init).


```pony
new ref create()
: Mpz ref^
```

#### Returns

* [Mpz](gmp-Mpz.md) ref^

---

### from_u64
<span class="source-link">[[Source]](src/gmp/mpz.md#L35)</span>


Initialize and set the value from u (mpz_init_set_ui).


```pony
new ref from_u64(
  u: U64 val)
: Mpz ref^
```
#### Parameters

*   u: [U64](builtin-U64.md) val

#### Returns

* [Mpz](gmp-Mpz.md) ref^

---

### from_i64
<span class="source-link">[[Source]](src/gmp/mpz.md#L41)</span>


Initialize and set the value from i (mpz_init_set_si).


```pony
new ref from_i64(
  i: I64 val)
: Mpz ref^
```
#### Parameters

*   i: [I64](builtin-I64.md) val

#### Returns

* [Mpz](gmp-Mpz.md) ref^

---

### from_f64
<span class="source-link">[[Source]](src/gmp/mpz.md#L47)</span>


Initialize and set the value from double (mpz_init_set_d).


```pony
new ref from_f64(
  double: F64 val)
: Mpz ref^
```
#### Parameters

*   double: [F64](builtin-F64.md) val

#### Returns

* [Mpz](gmp-Mpz.md) ref^

---

### from_mpf
<span class="source-link">[[Source]](src/gmp/mpz.md#L53)</span>


Initialize and set the value from mpf (mpz_init & mpz_set_f).


```pony
new ref from_mpf(
  mpf: Mpf ref)
: Mpz ref^
```
#### Parameters

*   mpf: [Mpf](gmp-Mpf.md) ref

#### Returns

* [Mpz](gmp-Mpz.md) ref^

---

### from_string
<span class="source-link">[[Source]](src/gmp/mpz.md#L59)</span>


Initialize and set the value from s (mpz_init_set_str).


```pony
new ref from_string(
  s: String val,
  base: I32 val = 10)
: Mpz ref^
```
#### Parameters

*   s: [String](builtin-String.md) val
*   base: [I32](builtin-I32.md) val = 10

#### Returns

* [Mpz](gmp-Mpz.md) ref^

---

## Public Functions

### cpointer
<span class="source-link">[[Source]](src/gmp/mpz.md#L71)</span>


Get mpz_t pointer.


```pony
fun box cpointer()
: Pointer[None val] tag
```

#### Returns

* [Pointer](builtin-Pointer.md)\[[None](builtin-None.md) val\] tag

---

### i64
<span class="source-link">[[Source]](src/gmp/mpz.md#L77)</span>


Convert value to I64 (mpz_get_si).


```pony
fun box i64()
: I64 val
```

#### Returns

* [I64](builtin-I64.md) val

---

### u64
<span class="source-link">[[Source]](src/gmp/mpz.md#L83)</span>


Convert value to U64 (mpz_get_ui).


```pony
fun box u64()
: U64 val
```

#### Returns

* [U64](builtin-U64.md) val

---

### f64
<span class="source-link">[[Source]](src/gmp/mpz.md#L89)</span>


Convert value to F64 (mpz_get_d).


```pony
fun box f64()
: F64 val
```

#### Returns

* [F64](builtin-F64.md) val

---

### format
<span class="source-link">[[Source]](src/gmp/mpz.md#L95)</span>


Format value to string ref (gmp_snprintf).


```pony
fun box format(
  bufSize: USize val = 100,
  pattern: String val = "%Zd",
  base: I32 val = 10)
: String ref
```
#### Parameters

*   bufSize: [USize](builtin-USize.md) val = 100
*   pattern: [String](builtin-String.md) val = "%Zd"
*   base: [I32](builtin-I32.md) val = 10

#### Returns

* [String](builtin-String.md) ref

---

### string
<span class="source-link">[[Source]](src/gmp/mpz.md#L104)</span>


Format value to string val (gmp_snprintf).


```pony
fun box string(
  bufSize: USize val = 0,
  pattern: String val = "%Zd",
  base: I32 val = 10)
: String val
```
#### Parameters

*   bufSize: [USize](builtin-USize.md) val = 0
*   pattern: [String](builtin-String.md) val = "%Zd"
*   base: [I32](builtin-I32.md) val = 10

#### Returns

* [String](builtin-String.md) val

---

### neg
<span class="source-link">[[Source]](src/gmp/mpz.md#L127)</span>


Convert value to negative.


```pony
fun box neg()
: Mpz ref
```

#### Returns

* [Mpz](gmp-Mpz.md) ref

---

### add
<span class="source-link">[[Source]](src/gmp/mpz.md#L136)</span>


add operattor (mpz_add).


```pony
fun box add(
  other: Mpz ref)
: Mpz ref
```
#### Parameters

*   other: [Mpz](gmp-Mpz.md) ref

#### Returns

* [Mpz](gmp-Mpz.md) ref

---

### sub
<span class="source-link">[[Source]](src/gmp/mpz.md#L144)</span>


sub operattor (mpz_sub).


```pony
fun box sub(
  other: Mpz ref)
: Mpz ref
```
#### Parameters

*   other: [Mpz](gmp-Mpz.md) ref

#### Returns

* [Mpz](gmp-Mpz.md) ref

---

### mul
<span class="source-link">[[Source]](src/gmp/mpz.md#L152)</span>


mul operattor (mpz_mul).


```pony
fun box mul(
  other: Mpz ref)
: Mpz ref
```
#### Parameters

*   other: [Mpz](gmp-Mpz.md) ref

#### Returns

* [Mpz](gmp-Mpz.md) ref

---

### div
<span class="source-link">[[Source]](src/gmp/mpz.md#L160)</span>


div operattor (mpz_div).


```pony
fun box div(
  other: Mpz ref)
: Mpz ref
```
#### Parameters

*   other: [Mpz](gmp-Mpz.md) ref

#### Returns

* [Mpz](gmp-Mpz.md) ref

---

### eq
<span class="source-link">[[Source]](src/gmp/mpz.md#L168)</span>


eq operator (mpz_cmp).


```pony
fun box eq(
  other: Mpz ref)
: Bool val
```
#### Parameters

*   other: [Mpz](gmp-Mpz.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

### ne
<span class="source-link">[[Source]](src/gmp/mpz.md#L178)</span>


ne operator (mpz_cmp).


```pony
fun box ne(
  other: Mpz ref)
: Bool val
```
#### Parameters

*   other: [Mpz](gmp-Mpz.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

### lt
<span class="source-link">[[Source]](src/gmp/mpz.md#L188)</span>


lt operator (mpz_cmp).


```pony
fun box lt(
  other: Mpz ref)
: Bool val
```
#### Parameters

*   other: [Mpz](gmp-Mpz.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

### le
<span class="source-link">[[Source]](src/gmp/mpz.md#L198)</span>


le operator (mpz_cmp).


```pony
fun box le(
  other: Mpz ref)
: Bool val
```
#### Parameters

*   other: [Mpz](gmp-Mpz.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

### gt
<span class="source-link">[[Source]](src/gmp/mpz.md#L208)</span>


gt operator (mpz_cmp).


```pony
fun box gt(
  other: Mpz ref)
: Bool val
```
#### Parameters

*   other: [Mpz](gmp-Mpz.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

### ge
<span class="source-link">[[Source]](src/gmp/mpz.md#L218)</span>


ge operator (mpz_cmp).


```pony
fun box ge(
  other: Mpz ref)
: Bool val
```
#### Parameters

*   other: [Mpz](gmp-Mpz.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

