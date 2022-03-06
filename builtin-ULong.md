# ULong
<span class="source-link">[[Source]](src/builtin/unsigned.md#L337)</span>
```pony
primitive val ULong is
  UnsignedInteger[ULong val] val
```

#### Implements

* [UnsignedInteger](builtin-UnsignedInteger)\[[ULong](builtin-ULong) val\] val

---

## Constructors

### create
<span class="source-link">[[Source]](src/builtin/unsigned.md#L338)</span>


```pony
new val create(
  value: ULong val)
: ULong val^
```
#### Parameters

*   value: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val^

---

### from\[A: (([I8](builtin-I8) val | [I16](builtin-I16) val | [I32](builtin-I32) val | [I64](builtin-I64) val | [I128](builtin-I128) val | [ILong](builtin-ILong) val | [ISize](builtin-ISize) val | [U8](builtin-U8) val | [U16](builtin-U16) val | [U32](builtin-U32) val | [U64](builtin-U64) val | [U128](builtin-U128) val | [ULong](builtin-ULong) val | [USize](builtin-USize) val | [F32](builtin-F32) val | [F64](builtin-F64) val) & [Real](builtin-Real)\[A\] val)\]
<span class="source-link">[[Source]](src/builtin/unsigned.md#L339)</span>


```pony
new val from[A: ((I8 val | I16 val | I32 val | 
    I64 val | I128 val | ILong val | 
    ISize val | U8 val | U16 val | 
    U32 val | U64 val | U128 val | 
    ULong val | USize val | F32 val | 
    F64 val) & Real[A] val)](
  a: A)
: ULong val^
```
#### Parameters

*   a: A

#### Returns

* [ULong](builtin-ULong) val^

---

### min_value
<span class="source-link">[[Source]](src/builtin/unsigned.md#L341)</span>


```pony
new val min_value()
: ULong val^
```

#### Returns

* [ULong](builtin-ULong) val^

---

### max_value
<span class="source-link">[[Source]](src/builtin/unsigned.md#L343)</span>


```pony
new val max_value()
: ULong val^
```

#### Returns

* [ULong](builtin-ULong) val^

---

## Public Functions

### next_pow2
<span class="source-link">[[Source]](src/builtin/unsigned.md#L350)</span>


```pony
fun box next_pow2()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### abs
<span class="source-link">[[Source]](src/builtin/unsigned.md#L354)</span>


```pony
fun box abs()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### bit_reverse
<span class="source-link">[[Source]](src/builtin/unsigned.md#L356)</span>


```pony
fun box bit_reverse()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### bswap
<span class="source-link">[[Source]](src/builtin/unsigned.md#L363)</span>


```pony
fun box bswap()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### popcount
<span class="source-link">[[Source]](src/builtin/unsigned.md#L370)</span>


```pony
fun box popcount()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### clz
<span class="source-link">[[Source]](src/builtin/unsigned.md#L377)</span>


```pony
fun box clz()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### ctz
<span class="source-link">[[Source]](src/builtin/unsigned.md#L384)</span>


```pony
fun box ctz()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### clz_unsafe
<span class="source-link">[[Source]](src/builtin/unsigned.md#L391)</span>


Unsafe operation.
If this is 0, the result is undefined.


```pony
fun box clz_unsafe()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### ctz_unsafe
<span class="source-link">[[Source]](src/builtin/unsigned.md#L402)</span>


Unsafe operation.
If this is 0, the result is undefined.


```pony
fun box ctz_unsafe()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### bitwidth
<span class="source-link">[[Source]](src/builtin/unsigned.md#L413)</span>


```pony
fun box bitwidth()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### bytewidth
<span class="source-link">[[Source]](src/builtin/unsigned.md#L415)</span>


```pony
fun box bytewidth()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### min
<span class="source-link">[[Source]](src/builtin/unsigned.md#L417)</span>


```pony
fun box min(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### max
<span class="source-link">[[Source]](src/builtin/unsigned.md#L418)</span>


```pony
fun box max(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### hash
<span class="source-link">[[Source]](src/builtin/unsigned.md#L420)</span>


```pony
fun box hash()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### addc
<span class="source-link">[[Source]](src/builtin/unsigned.md#L427)</span>


```pony
fun box addc(
  y: ULong val)
: (ULong val , Bool val)
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* ([ULong](builtin-ULong) val , [Bool](builtin-Bool) val)

---

### subc
<span class="source-link">[[Source]](src/builtin/unsigned.md#L438)</span>


```pony
fun box subc(
  y: ULong val)
: (ULong val , Bool val)
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* ([ULong](builtin-ULong) val , [Bool](builtin-Bool) val)

---

### mulc
<span class="source-link">[[Source]](src/builtin/unsigned.md#L449)</span>


```pony
fun box mulc(
  y: ULong val)
: (ULong val , Bool val)
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* ([ULong](builtin-ULong) val , [Bool](builtin-Bool) val)

---

### divc
<span class="source-link">[[Source]](src/builtin/unsigned.md#L460)</span>


```pony
fun box divc(
  y: ULong val)
: (ULong val , Bool val)
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* ([ULong](builtin-ULong) val , [Bool](builtin-Bool) val)

---

### remc
<span class="source-link">[[Source]](src/builtin/unsigned.md#L463)</span>


```pony
fun box remc(
  y: ULong val)
: (ULong val , Bool val)
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* ([ULong](builtin-ULong) val , [Bool](builtin-Bool) val)

---

### add_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L466)</span>


```pony
fun box add_partial(
  y: ULong val)
: ULong val ?
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val ?

---

### sub_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L469)</span>


```pony
fun box sub_partial(
  y: ULong val)
: ULong val ?
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val ?

---

### mul_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L472)</span>


```pony
fun box mul_partial(
  y: ULong val)
: ULong val ?
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val ?

---

### div_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L475)</span>


```pony
fun box div_partial(
  y: ULong val)
: ULong val ?
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val ?

---

### rem_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L478)</span>


```pony
fun box rem_partial(
  y: ULong val)
: ULong val ?
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val ?

---

### divrem_partial
<span class="source-link">[[Source]](src/builtin/unsigned.md#L481)</span>


```pony
fun box divrem_partial(
  y: ULong val)
: (ULong val , ULong val) ?
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* ([ULong](builtin-ULong) val , [ULong](builtin-ULong) val) ?

---

### shl



```pony
fun box shl(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### shr



```pony
fun box shr(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### fld



```pony
fun box fld(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### fldc



```pony
fun box fldc(
  y: ULong val)
: (ULong val , Bool val)
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* ([ULong](builtin-ULong) val , [Bool](builtin-Bool) val)

---

### fld_partial



```pony
fun box fld_partial(
  y: ULong val)
: ULong val ?
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val ?

---

### fld_unsafe



```pony
fun box fld_unsafe(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### mod



```pony
fun box mod(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### modc



```pony
fun box modc(
  y: ULong val)
: (ULong val , Bool val)
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* ([ULong](builtin-ULong) val , [Bool](builtin-Bool) val)

---

### mod_partial



```pony
fun box mod_partial(
  y: ULong val)
: ULong val ?
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val ?

---

### mod_unsafe



```pony
fun box mod_unsafe(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### shl_unsafe



```pony
fun box shl_unsafe(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### shr_unsafe



```pony
fun box shr_unsafe(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### rotl



```pony
fun box rotl(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### rotr



```pony
fun box rotr(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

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
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### sub_unsafe



```pony
fun box sub_unsafe(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### mul_unsafe



```pony
fun box mul_unsafe(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### div_unsafe



```pony
fun box div_unsafe(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### divrem_unsafe



```pony
fun box divrem_unsafe(
  y: ULong val)
: (ULong val , ULong val)
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* ([ULong](builtin-ULong) val , [ULong](builtin-ULong) val)

---

### rem_unsafe



```pony
fun box rem_unsafe(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### neg_unsafe



```pony
fun box neg_unsafe()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### op_and



```pony
fun box op_and(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### op_or



```pony
fun box op_or(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### op_xor



```pony
fun box op_xor(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### op_not



```pony
fun box op_not()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### add



```pony
fun box add(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### sub



```pony
fun box sub(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### mul



```pony
fun box mul(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### div



```pony
fun box div(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### divrem



```pony
fun box divrem(
  y: ULong val)
: (ULong val , ULong val)
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* ([ULong](builtin-ULong) val , [ULong](builtin-ULong) val)

---

### rem



```pony
fun box rem(
  y: ULong val)
: ULong val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [ULong](builtin-ULong) val

---

### neg



```pony
fun box neg()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### eq



```pony
fun box eq(
  y: ULong val)
: Bool val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [Bool](builtin-Bool) val

---

### ne



```pony
fun box ne(
  y: ULong val)
: Bool val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [Bool](builtin-Bool) val

---

### lt



```pony
fun box lt(
  y: ULong val)
: Bool val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [Bool](builtin-Bool) val

---

### le



```pony
fun box le(
  y: ULong val)
: Bool val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [Bool](builtin-Bool) val

---

### ge



```pony
fun box ge(
  y: ULong val)
: Bool val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [Bool](builtin-Bool) val

---

### gt



```pony
fun box gt(
  y: ULong val)
: Bool val
```
#### Parameters

*   y: [ULong](builtin-ULong) val

#### Returns

* [Bool](builtin-Bool) val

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
  that: ULong val)
: (Less val | Equal val | Greater val)
```
#### Parameters

*   that: [ULong](builtin-ULong) val

#### Returns

* ([Less](builtin-Less) val | [Equal](builtin-Equal) val | [Greater](builtin-Greater) val)

---

