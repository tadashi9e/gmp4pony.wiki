# Mpf
<span class="source-link">[[Source]](src/gmp/mpf.md#L24)</span>

mpf_t wrapper class


```pony
class ref Mpf
```

## Constructors

### create
<span class="source-link">[[Source]](src/gmp/mpf.md#L30)</span>


Initialize to 0 (mpf_init).


```pony
new ref create()
: Mpf ref^
```

#### Returns

* [Mpf](gmp-Mpf.md) ref^

---

### from_u64
<span class="source-link">[[Source]](src/gmp/mpf.md#L36)</span>


Initialize and set the value from u (mpf_init_set_ui).


```pony
new ref from_u64(
  u: U64 val)
: Mpf ref^
```
#### Parameters

*   u: [U64](builtin-U64.md) val

#### Returns

* [Mpf](gmp-Mpf.md) ref^

---

### from_i64
<span class="source-link">[[Source]](src/gmp/mpf.md#L42)</span>


Initialize and set the value from i (mpf_init_set_si).


```pony
new ref from_i64(
  i: I64 val)
: Mpf ref^
```
#### Parameters

*   i: [I64](builtin-I64.md) val

#### Returns

* [Mpf](gmp-Mpf.md) ref^

---

### from_f64
<span class="source-link">[[Source]](src/gmp/mpf.md#L48)</span>


Initialize and set the value from double (mpf_init_set_d).


```pony
new ref from_f64(
  double: F64 val)
: Mpf ref^
```
#### Parameters

*   double: [F64](builtin-F64.md) val

#### Returns

* [Mpf](gmp-Mpf.md) ref^

---

### from_mpz
<span class="source-link">[[Source]](src/gmp/mpf.md#L54)</span>


Initialize and set the value from mpz (mpf_init & mpf_set_z).


```pony
new ref from_mpz(
  mpz: Mpz ref)
: Mpf ref^
```
#### Parameters

*   mpz: [Mpz](gmp-Mpz.md) ref

#### Returns

* [Mpf](gmp-Mpf.md) ref^

---

### from_string
<span class="source-link">[[Source]](src/gmp/mpf.md#L60)</span>


Initialize and set the value from s (mpf_init_set_str).


```pony
new ref from_string(
  s: String val,
  base: I32 val = 10)
: Mpf ref^
```
#### Parameters

*   s: [String](builtin-String.md) val
*   base: [I32](builtin-I32.md) val = 10

#### Returns

* [Mpf](gmp-Mpf.md) ref^

---

## Public Functions

### cpointer
<span class="source-link">[[Source]](src/gmp/mpf.md#L72)</span>


Get mpf_t pointer.


```pony
fun box cpointer()
: Pointer[None val] tag
```

#### Returns

* [Pointer](builtin-Pointer.md)\[[None](builtin-None.md) val\] tag

---

### i64
<span class="source-link">[[Source]](src/gmp/mpf.md#L78)</span>


Convert value to I64 (mpf_get_si).


```pony
fun box i64()
: I64 val
```

#### Returns

* [I64](builtin-I64.md) val

---

### u64
<span class="source-link">[[Source]](src/gmp/mpf.md#L84)</span>


Convert value to U64 (mpf_get_ui).


```pony
fun box u64()
: U64 val
```

#### Returns

* [U64](builtin-U64.md) val

---

### f64
<span class="source-link">[[Source]](src/gmp/mpf.md#L90)</span>


Convert value to F64 (mpf_get_d).


```pony
fun box f64()
: F64 val
```

#### Returns

* [F64](builtin-F64.md) val

---

### format
<span class="source-link">[[Source]](src/gmp/mpf.md#L96)</span>


Format value to string ref (gmp_snprintf).


```pony
fun box format(
  bufSize: USize val = 100,
  pattern: String val = "%Ff",
  base: I32 val = 10)
: String ref
```
#### Parameters

*   bufSize: [USize](builtin-USize.md) val = 100
*   pattern: [String](builtin-String.md) val = "%Ff"
*   base: [I32](builtin-I32.md) val = 10

#### Returns

* [String](builtin-String.md) ref

---

### string
<span class="source-link">[[Source]](src/gmp/mpf.md#L105)</span>


Format value to string val (gmp_snprintf).


```pony
fun box string(
  bufSize: USize val = 100,
  pattern: String val = "%Ff",
  base: I32 val = 10)
: String val
```
#### Parameters

*   bufSize: [USize](builtin-USize.md) val = 100
*   pattern: [String](builtin-String.md) val = "%Ff"
*   base: [I32](builtin-I32.md) val = 10

#### Returns

* [String](builtin-String.md) val

---

### neg
<span class="source-link">[[Source]](src/gmp/mpf.md#L121)</span>


Convert value to negative.


```pony
fun box neg()
: Mpf ref
```

#### Returns

* [Mpf](gmp-Mpf.md) ref

---

### add
<span class="source-link">[[Source]](src/gmp/mpf.md#L130)</span>


add operattor (mpf_add).


```pony
fun box add(
  other: Mpf ref)
: Mpf ref
```
#### Parameters

*   other: [Mpf](gmp-Mpf.md) ref

#### Returns

* [Mpf](gmp-Mpf.md) ref

---

### sub
<span class="source-link">[[Source]](src/gmp/mpf.md#L138)</span>


sub operattor (mpf_sub).


```pony
fun box sub(
  other: Mpf ref)
: Mpf ref
```
#### Parameters

*   other: [Mpf](gmp-Mpf.md) ref

#### Returns

* [Mpf](gmp-Mpf.md) ref

---

### mul
<span class="source-link">[[Source]](src/gmp/mpf.md#L146)</span>


mul operattor (mpf_mul).


```pony
fun box mul(
  other: Mpf ref)
: Mpf ref
```
#### Parameters

*   other: [Mpf](gmp-Mpf.md) ref

#### Returns

* [Mpf](gmp-Mpf.md) ref

---

### div
<span class="source-link">[[Source]](src/gmp/mpf.md#L154)</span>


div operattor (mpf_div).


```pony
fun box div(
  other: Mpf ref)
: Mpf ref
```
#### Parameters

*   other: [Mpf](gmp-Mpf.md) ref

#### Returns

* [Mpf](gmp-Mpf.md) ref

---

### sqrt
<span class="source-link">[[Source]](src/gmp/mpf.md#L162)</span>


Returns square root of value (mpf_sqrt).


```pony
fun box sqrt()
: Mpf ref
```

#### Returns

* [Mpf](gmp-Mpf.md) ref

---

### eq
<span class="source-link">[[Source]](src/gmp/mpf.md#L170)</span>


eq operator (mpf_cmp).


```pony
fun box eq(
  other: Mpf ref)
: Bool val
```
#### Parameters

*   other: [Mpf](gmp-Mpf.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

### ne
<span class="source-link">[[Source]](src/gmp/mpf.md#L180)</span>


ne operator (mpf_cmp).


```pony
fun box ne(
  other: Mpf ref)
: Bool val
```
#### Parameters

*   other: [Mpf](gmp-Mpf.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

### lt
<span class="source-link">[[Source]](src/gmp/mpf.md#L190)</span>


lt operator (mpf_cmp).


```pony
fun box lt(
  other: Mpf ref)
: Bool val
```
#### Parameters

*   other: [Mpf](gmp-Mpf.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

### le
<span class="source-link">[[Source]](src/gmp/mpf.md#L200)</span>


le operator (mpf_cmp).


```pony
fun box le(
  other: Mpf ref)
: Bool val
```
#### Parameters

*   other: [Mpf](gmp-Mpf.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

### gt
<span class="source-link">[[Source]](src/gmp/mpf.md#L210)</span>


gt operator (mpf_cmp).


```pony
fun box gt(
  other: Mpf ref)
: Bool val
```
#### Parameters

*   other: [Mpf](gmp-Mpf.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

### ge
<span class="source-link">[[Source]](src/gmp/mpf.md#L220)</span>


Ge operator (mpf_cmp).


```pony
fun box ge(
  other: Mpf ref)
: Bool val
```
#### Parameters

*   other: [Mpf](gmp-Mpf.md) ref

#### Returns

* [Bool](builtin-Bool.md) val

---

