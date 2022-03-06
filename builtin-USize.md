# USize
<span class="source-link">[[Source]](src/builtin/unsigned.md#L484)</span>
```pony
primitive val USize is
  UnsignedInteger[USize val] val
```

#### Implements

* [UnsignedInteger](builtin-UnsignedInteger)\[[USize](builtin-USize) val\] val

---

## Constructors

### create
<span class="source-link">[[Source]](src/builtin/unsigned.md#L485)</span>


```pony
new val create(
  value: USize val)
: USize val^
```
#### Parameters

*   value: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val^

---

### from\[A: (([I8](builtin-I8) val | [I16](builtin-I16) val | [I32](builtin-I32) val | [I64](builtin-I64) val | [I128](builtin-I128) val | [ILong](builtin-ILong) val | [ISize](builtin-ISize) val | [U8](builtin-U8) val | [U16](builtin-U16) val | [U32](builtin-U32) val | [U64](builtin-U64) val | [U128](builtin-U128) val | [ULong](builtin-ULong) val | [USize](builtin-USize) val | [F32](builtin-F32) val | [F64](builtin-F64) val) & [Real](builtin-Real)\[A\] val)\]
<span class="source-link">[[Source]](src/builtin/unsigned.md#L486)</span>


```pony
new val from[A: ((I8 val | I16 val | I32 val | 
    I64 val | I128 val | ILong val | 
    ISize val | U8 val | U16 val | 
    U32 val | U64 val | U128 val | 
    ULong val | USize val | F32 val | 
    F64 val) & Real[A] val)](
  a: A)
: USize val^
```
#### Parameters

*   a: A

#### Returns

* [USize](builtin-USize) val^

---

### min_value
<span class="source-link">[[Source]](src/builtin/unsigned.md#L488)</span>


```pony
new val min_value()
: USize val^
```

#### Returns

* [USize](builtin-USize) val^

---

### max_value
<span class="source-link">[[Source]](src/builtin/unsigned.md#L490)</span>


```pony
new val max_value()
: USize val^
```

#### Returns

* [USize](builtin-USize) val^

---

## Public Functions

### next_pow2
<span class="source-link">[[Source]](src/builtin/unsigned.md#L497)</span>


```pony
fun box next_pow2()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### abs
<span class="source-link">[[Source]](src/builtin/unsigned.md#L501)</span>


```pony
fun box abs()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### bit_reverse
<span class="source-link">[[Source]](src/builtin/unsigned.md#L503)</span>


```pony
fun box bit_reverse()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### bswap
<span class="source-link">[[Source]](src/builtin/unsigned.md#L510)</span>


```pony
fun box bswap()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### popcount
<span class="source-link">[[Source]](src/builtin/unsigned.md#L517)</span>


```pony
fun box popcount()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### clz
<span class="source-link">[[Source]](src/builtin/unsigned.md#L524)</span>


```pony
fun box clz()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### ctz
<span class="source-link">[[Source]](src/builtin/unsigned.md#L531)</span>


```pony
fun box ctz()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### clz_unsafe
<span class="source-link">[[Source]](src/builtin/unsigned.md#L538)</span>


Unsafe operation.
If this is 0, the result is undefined.


```pony
fun box clz_unsafe()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### ctz_unsafe
<span class="source-link">[[Source]](src/builtin/unsigned.md#L549)</span>


Unsafe operation.
If this is 0, the result is undefined.


```pony
fun box ctz_unsafe()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### bitwidth
<span class="source-link">[[Source]](src/builtin/unsigned.md#L560)</span>


```pony
fun box bitwidth()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### bytewidth
<span class="source-link">[[Source]](src/builtin/unsigned.md#L562)</span>


```pony
fun box bytewidth()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### min
<span class="source-link">[[Source]](src/builtin/unsigned.md#L564)</span>


```pony
fun box min(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### max
<span class="source-link">[[Source]](src/builtin/unsigned.md#L565)</span>


```pony
fun box max(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### addc
<span class="source-link">[[Source]](src/builtin/unsigned.md#L567)</span>


```pony
fun box addc(
  y: USize val)
: (USize val , Bool val)
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* ([USize](builtin-USize) val , [Bool](builtin-Bool) val)

---

### subc
<span class="source-link">[[Source]](src/builtin/unsigned.md#L578)</span>


```pony
fun box subc(
  y: USize val)
: (USize val , Bool val)
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* ([USize](builtin-USize) val , [Bool](builtin-Bool) val)

---

### mulc
<span class="source-link">[[Source]](src/builtin/unsigned.md#L589)</span>


```pony
fun box mulc(
  y: USize val)
: (USize val , Bool val)
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* ([USize](builtin-USize) val , [Bool](builtin-Bool) val)

---

### divc
<span class="source-link">[[Source]](src/builtin/unsigned.md#L600)</span>


```pony
fun box divc(
  y: USize val)
: (USize val , Bool val)
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* ([USize](builtin-USize) val , [Bool](builtin-Bool) val)

---

### remc
<span class="source-link">[[Source]](src/builtin/unsigned.md#L603)</span>


```pony
fun box remc(
  y: USize val)
: (USize val , Bool val)
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* ([USize](builtin-USize) val , [Bool](builtin-Bool) val)

---

### add_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L606)</span>


```pony
fun box add_partial(
  y: USize val)
: USize val ?
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val ?

---

### sub_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L609)</span>


```pony
fun box sub_partial(
  y: USize val)
: USize val ?
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val ?

---

### mul_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L612)</span>


```pony
fun box mul_partial(
  y: USize val)
: USize val ?
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val ?

---

### div_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L615)</span>


```pony
fun box div_partial(
  y: USize val)
: USize val ?
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val ?

---

### rem_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L618)</span>


```pony
fun box rem_partial(
  y: USize val)
: USize val ?
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val ?

---

### divrem_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L621)</span>


```pony
fun box divrem_partial(
  y: USize val)
: (USize val , USize val) ?
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* ([USize](builtin-USize) val , [USize](builtin-USize) val) ?

---

### shl



```pony
fun box shl(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### shr



```pony
fun box shr(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### fld



```pony
fun box fld(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### fldc



```pony
fun box fldc(
  y: USize val)
: (USize val , Bool val)
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* ([USize](builtin-USize) val , [Bool](builtin-Bool) val)

---

### fld_partial



```pony
fun box fld_partial(
  y: USize val)
: USize val ?
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val ?

---

### fld_unsafe



```pony
fun box fld_unsafe(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### mod



```pony
fun box mod(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### modc



```pony
fun box modc(
  y: USize val)
: (USize val , Bool val)
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* ([USize](builtin-USize) val , [Bool](builtin-Bool) val)

---

### mod_partial



```pony
fun box mod_partial(
  y: USize val)
: USize val ?
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val ?

---

### mod_unsafe



```pony
fun box mod_unsafe(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### shl_unsafe



```pony
fun box shl_unsafe(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### shr_unsafe



```pony
fun box shr_unsafe(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### rotl



```pony
fun box rotl(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### rotr



```pony
fun box rotr(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### string



```pony
fun box string()
: String iso^
```

#### Returns

* [String](builtin-String) iso^

---

### add_unsafe



```pony
fun box add_unsafe(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### sub_unsafe



```pony
fun box sub_unsafe(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### mul_unsafe



```pony
fun box mul_unsafe(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### div_unsafe



```pony
fun box div_unsafe(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### divrem_unsafe



```pony
fun box divrem_unsafe(
  y: USize val)
: (USize val , USize val)
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* ([USize](builtin-USize) val , [USize](builtin-USize) val)

---

### rem_unsafe



```pony
fun box rem_unsafe(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### neg_unsafe



```pony
fun box neg_unsafe()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### op_and



```pony
fun box op_and(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### op_or



```pony
fun box op_or(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### op_xor



```pony
fun box op_xor(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### op_not



```pony
fun box op_not()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### add



```pony
fun box add(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### sub



```pony
fun box sub(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### mul



```pony
fun box mul(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### div



```pony
fun box div(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### divrem



```pony
fun box divrem(
  y: USize val)
: (USize val , USize val)
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* ([USize](builtin-USize) val , [USize](builtin-USize) val)

---

### rem



```pony
fun box rem(
  y: USize val)
: USize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [USize](builtin-USize) val

---

### neg



```pony
fun box neg()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### eq



```pony
fun box eq(
  y: USize val)
: Bool val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [Bool](builtin-Bool) val

---

### ne



```pony
fun box ne(
  y: USize val)
: Bool val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [Bool](builtin-Bool) val

---

### lt



```pony
fun box lt(
  y: USize val)
: Bool val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [Bool](builtin-Bool) val

---

### le



```pony
fun box le(
  y: USize val)
: Bool val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [Bool](builtin-Bool) val

---

### ge



```pony
fun box ge(
  y: USize val)
: Bool val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [Bool](builtin-Bool) val

---

### gt



```pony
fun box gt(
  y: USize val)
: Bool val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [Bool](builtin-Bool) val

---

### hash



```pony
fun box hash()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### hash64



```pony
fun box hash64()
: U64 val
```

#### Returns

* [U64](builtin-U64) val

---

### i8



```pony
fun box i8()
: I8 val
```

#### Returns

* [I8](builtin-I8) val

---

### i16



```pony
fun box i16()
: I16 val
```

#### Returns

* [I16](builtin-I16) val

---

### i32



```pony
fun box i32()
: I32 val
```

#### Returns

* [I32](builtin-I32) val

---

### i64



```pony
fun box i64()
: I64 val
```

#### Returns

* [I64](builtin-I64) val

---

### i128



```pony
fun box i128()
: I128 val
```

#### Returns

* [I128](builtin-I128) val

---

### ilong



```pony
fun box ilong()
: ILong val
```

#### Returns

* [ILong](builtin-ILong) val

---

### isize



```pony
fun box isize()
: ISize val
```

#### Returns

* [ISize](builtin-ISize) val

---

### u8



```pony
fun box u8()
: U8 val
```

#### Returns

* [U8](builtin-U8) val

---

### u16



```pony
fun box u16()
: U16 val
```

#### Returns

* [U16](builtin-U16) val

---

### u32



```pony
fun box u32()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### u64



```pony
fun box u64()
: U64 val
```

#### Returns

* [U64](builtin-U64) val

---

### u128



```pony
fun box u128()
: U128 val
```

#### Returns

* [U128](builtin-U128) val

---

### ulong



```pony
fun box ulong()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### usize



```pony
fun box usize()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### f32



```pony
fun box f32()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### f64



```pony
fun box f64()
: F64 val
```

#### Returns

* [F64](builtin-F64) val

---

### i8_unsafe



```pony
fun box i8_unsafe()
: I8 val
```

#### Returns

* [I8](builtin-I8) val

---

### i16_unsafe



```pony
fun box i16_unsafe()
: I16 val
```

#### Returns

* [I16](builtin-I16) val

---

### i32_unsafe



```pony
fun box i32_unsafe()
: I32 val
```

#### Returns

* [I32](builtin-I32) val

---

### i64_unsafe



```pony
fun box i64_unsafe()
: I64 val
```

#### Returns

* [I64](builtin-I64) val

---

### i128_unsafe



```pony
fun box i128_unsafe()
: I128 val
```

#### Returns

* [I128](builtin-I128) val

---

### ilong_unsafe



```pony
fun box ilong_unsafe()
: ILong val
```

#### Returns

* [ILong](builtin-ILong) val

---

### isize_unsafe



```pony
fun box isize_unsafe()
: ISize val
```

#### Returns

* [ISize](builtin-ISize) val

---

### u8_unsafe



```pony
fun box u8_unsafe()
: U8 val
```

#### Returns

* [U8](builtin-U8) val

---

### u16_unsafe



```pony
fun box u16_unsafe()
: U16 val
```

#### Returns

* [U16](builtin-U16) val

---

### u32_unsafe



```pony
fun box u32_unsafe()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### u64_unsafe



```pony
fun box u64_unsafe()
: U64 val
```

#### Returns

* [U64](builtin-U64) val

---

### u128_unsafe



```pony
fun box u128_unsafe()
: U128 val
```

#### Returns

* [U128](builtin-U128) val

---

### ulong_unsafe



```pony
fun box ulong_unsafe()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### usize_unsafe



```pony
fun box usize_unsafe()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### f32_unsafe



```pony
fun box f32_unsafe()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### f64_unsafe



```pony
fun box f64_unsafe()
: F64 val
```

#### Returns

* [F64](builtin-F64) val

---

### compare



```pony
fun box compare(
  that: USize val)
: (Less val | Equal val | Greater val)
```
#### Parameters

*   that: [USize](builtin-USize) val

#### Returns

* ([Less](builtin-Less) val | [Equal](builtin-Equal) val | [Greater](builtin-Greater) val)

---

