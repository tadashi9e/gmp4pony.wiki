# ISize
<span class="source-link">[[Source]](src/builtin/signed.md#L544)</span>
```pony
primitive val ISize is
  SignedInteger[ISize val, USize val] val
```

#### Implements

* [SignedInteger](builtin-SignedInteger)\[[ISize](builtin-ISize) val, [USize](builtin-USize) val\] val

---

## Constructors

### create
<span class="source-link">[[Source]](src/builtin/signed.md#L545)</span>


```pony
new val create(
  value: ISize val)
: ISize val^
```
#### Parameters

*   value: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val^

---

### from\[A: (([I8](builtin-I8) val | [I16](builtin-I16) val | [I32](builtin-I32) val | [I64](builtin-I64) val | [I128](builtin-I128) val | [ILong](builtin-ILong) val | [ISize](builtin-ISize) val | [U8](builtin-U8) val | [U16](builtin-U16) val | [U32](builtin-U32) val | [U64](builtin-U64) val | [U128](builtin-U128) val | [ULong](builtin-ULong) val | [USize](builtin-USize) val | [F32](builtin-F32) val | [F64](builtin-F64) val) & [Real](builtin-Real)\[A\] val)\]
<span class="source-link">[[Source]](src/builtin/signed.md#L546)</span>


```pony
new val from[A: ((I8 val | I16 val | I32 val | 
    I64 val | I128 val | ILong val | 
    ISize val | U8 val | U16 val | 
    U32 val | U64 val | U128 val | 
    ULong val | USize val | F32 val | 
    F64 val) & Real[A] val)](
  a: A)
: ISize val^
```
#### Parameters

*   a: A

#### Returns

* [ISize](builtin-ISize) val^

---

### min_value
<span class="source-link">[[Source]](src/builtin/signed.md#L548)</span>


```pony
new val min_value()
: ISize val^
```

#### Returns

* [ISize](builtin-ISize) val^

---

### max_value
<span class="source-link">[[Source]](src/builtin/signed.md#L555)</span>


```pony
new val max_value()
: ISize val^
```

#### Returns

* [ISize](builtin-ISize) val^

---

## Public Functions

### abs
<span class="source-link">[[Source]](src/builtin/signed.md#L562)</span>


```pony
fun box abs()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### bit_reverse
<span class="source-link">[[Source]](src/builtin/signed.md#L564)</span>


```pony
fun box bit_reverse()
: ISize val
```

#### Returns

* [ISize](builtin-ISize) val

---

### bswap
<span class="source-link">[[Source]](src/builtin/signed.md#L571)</span>


```pony
fun box bswap()
: ISize val
```

#### Returns

* [ISize](builtin-ISize) val

---

### popcount
<span class="source-link">[[Source]](src/builtin/signed.md#L578)</span>


```pony
fun box popcount()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### clz
<span class="source-link">[[Source]](src/builtin/signed.md#L585)</span>


```pony
fun box clz()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### ctz
<span class="source-link">[[Source]](src/builtin/signed.md#L592)</span>


```pony
fun box ctz()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### clz_unsafe
<span class="source-link">[[Source]](src/builtin/signed.md#L599)</span>


```pony
fun box clz_unsafe()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### ctz_unsafe
<span class="source-link">[[Source]](src/builtin/signed.md#L606)</span>


```pony
fun box ctz_unsafe()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### bitwidth
<span class="source-link">[[Source]](src/builtin/signed.md#L613)</span>


```pony
fun box bitwidth()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### bytewidth
<span class="source-link">[[Source]](src/builtin/signed.md#L615)</span>


```pony
fun box bytewidth()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### min
<span class="source-link">[[Source]](src/builtin/signed.md#L617)</span>


```pony
fun box min(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### max
<span class="source-link">[[Source]](src/builtin/signed.md#L618)</span>


```pony
fun box max(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### fld
<span class="source-link">[[Source]](src/builtin/signed.md#L620)</span>


```pony
fun box fld(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### fld_unsafe
<span class="source-link">[[Source]](src/builtin/signed.md#L623)</span>


```pony
fun box fld_unsafe(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### mod
<span class="source-link">[[Source]](src/builtin/signed.md#L626)</span>


```pony
fun box mod(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### mod_unsafe
<span class="source-link">[[Source]](src/builtin/signed.md#L629)</span>


```pony
fun box mod_unsafe(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### addc
<span class="source-link">[[Source]](src/builtin/signed.md#L632)</span>


```pony
fun box addc(
  y: ISize val)
: (ISize val , Bool val)
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* ([ISize](builtin-ISize) val , [Bool](builtin-Bool) val)

---

### subc
<span class="source-link">[[Source]](src/builtin/signed.md#L643)</span>


```pony
fun box subc(
  y: ISize val)
: (ISize val , Bool val)
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* ([ISize](builtin-ISize) val , [Bool](builtin-Bool) val)

---

### mulc
<span class="source-link">[[Source]](src/builtin/signed.md#L654)</span>


```pony
fun box mulc(
  y: ISize val)
: (ISize val , Bool val)
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* ([ISize](builtin-ISize) val , [Bool](builtin-Bool) val)

---

### divc
<span class="source-link">[[Source]](src/builtin/signed.md#L663)</span>


```pony
fun box divc(
  y: ISize val)
: (ISize val , Bool val)
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* ([ISize](builtin-ISize) val , [Bool](builtin-Bool) val)

---

### remc
<span class="source-link">[[Source]](src/builtin/signed.md#L666)</span>


```pony
fun box remc(
  y: ISize val)
: (ISize val , Bool val)
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* ([ISize](builtin-ISize) val , [Bool](builtin-Bool) val)

---

### fldc
<span class="source-link">[[Source]](src/builtin/signed.md#L669)</span>


```pony
fun box fldc(
  y: ISize val)
: (ISize val , Bool val)
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* ([ISize](builtin-ISize) val , [Bool](builtin-Bool) val)

---

### modc
<span class="source-link">[[Source]](src/builtin/signed.md#L672)</span>


```pony
fun box modc(
  y: ISize val)
: (ISize val , Bool val)
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* ([ISize](builtin-ISize) val , [Bool](builtin-Bool) val)

---

### add_partial
<span class="source-link">[[Source]](src/builtin/signed.md#L675)</span>


```pony
fun box add_partial(
  y: ISize val)
: ISize val ?
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val ?

---

### sub_partial
<span class="source-link">[[Source]](src/builtin/signed.md#L678)</span>


```pony
fun box sub_partial(
  y: ISize val)
: ISize val ?
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val ?

---

### mul_partial
<span class="source-link">[[Source]](src/builtin/signed.md#L681)</span>


```pony
fun box mul_partial(
  y: ISize val)
: ISize val ?
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val ?

---

### div_partial
<span class="source-link">[[Source]](src/builtin/signed.md#L684)</span>


```pony
fun box div_partial(
  y: ISize val)
: ISize val ?
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val ?

---

### rem_partial
<span class="source-link">[[Source]](src/builtin/signed.md#L687)</span>


```pony
fun box rem_partial(
  y: ISize val)
: ISize val ?
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val ?

---

### divrem_partial
<span class="source-link">[[Source]](src/builtin/signed.md#L690)</span>


```pony
fun box divrem_partial(
  y: ISize val)
: (ISize val , ISize val) ?
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* ([ISize](builtin-ISize) val , [ISize](builtin-ISize) val) ?

---

### fld_partial
<span class="source-link">[[Source]](src/builtin/signed.md#L693)</span>


```pony
fun box fld_partial(
  y: ISize val)
: ISize val ?
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val ?

---

### mod_partial
<span class="source-link">[[Source]](src/builtin/signed.md#L696)</span>


```pony
fun box mod_partial(
  y: ISize val)
: ISize val ?
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val ?

---

### shl



```pony
fun box shl(
  y: USize val)
: ISize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [ISize](builtin-ISize) val

---

### shr



```pony
fun box shr(
  y: USize val)
: ISize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [ISize](builtin-ISize) val

---

### shl_unsafe



```pony
fun box shl_unsafe(
  y: USize val)
: ISize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [ISize](builtin-ISize) val

---

### shr_unsafe



```pony
fun box shr_unsafe(
  y: USize val)
: ISize val
```
#### Parameters

*   y: [USize](builtin-USize) val

#### Returns

* [ISize](builtin-ISize) val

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
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### sub_unsafe



```pony
fun box sub_unsafe(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### mul_unsafe



```pony
fun box mul_unsafe(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### div_unsafe



```pony
fun box div_unsafe(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### divrem_unsafe



```pony
fun box divrem_unsafe(
  y: ISize val)
: (ISize val , ISize val)
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* ([ISize](builtin-ISize) val , [ISize](builtin-ISize) val)

---

### rem_unsafe



```pony
fun box rem_unsafe(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### neg_unsafe



```pony
fun box neg_unsafe()
: ISize val
```

#### Returns

* [ISize](builtin-ISize) val

---

### op_and



```pony
fun box op_and(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### op_or



```pony
fun box op_or(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### op_xor



```pony
fun box op_xor(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### op_not



```pony
fun box op_not()
: ISize val
```

#### Returns

* [ISize](builtin-ISize) val

---

### add



```pony
fun box add(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### sub



```pony
fun box sub(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### mul



```pony
fun box mul(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### div



```pony
fun box div(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### divrem



```pony
fun box divrem(
  y: ISize val)
: (ISize val , ISize val)
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* ([ISize](builtin-ISize) val , [ISize](builtin-ISize) val)

---

### rem



```pony
fun box rem(
  y: ISize val)
: ISize val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [ISize](builtin-ISize) val

---

### neg



```pony
fun box neg()
: ISize val
```

#### Returns

* [ISize](builtin-ISize) val

---

### eq



```pony
fun box eq(
  y: ISize val)
: Bool val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [Bool](builtin-Bool) val

---

### ne



```pony
fun box ne(
  y: ISize val)
: Bool val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [Bool](builtin-Bool) val

---

### lt



```pony
fun box lt(
  y: ISize val)
: Bool val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [Bool](builtin-Bool) val

---

### le



```pony
fun box le(
  y: ISize val)
: Bool val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [Bool](builtin-Bool) val

---

### ge



```pony
fun box ge(
  y: ISize val)
: Bool val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

#### Returns

* [Bool](builtin-Bool) val

---

### gt



```pony
fun box gt(
  y: ISize val)
: Bool val
```
#### Parameters

*   y: [ISize](builtin-ISize) val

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
  that: ISize val)
: (Less val | Equal val | Greater val)
```
#### Parameters

*   that: [ISize](builtin-ISize) val

#### Returns

* ([Less](builtin-Less) val | [Equal](builtin-Equal) val | [Greater](builtin-Greater) val)

---

