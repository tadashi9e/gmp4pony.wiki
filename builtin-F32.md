# F32
<span class="source-link">[[Source]](src/builtin/float.md#L63)</span>
```pony
primitive val F32 is
  FloatingPoint[F32 val] val
```

#### Implements

* [FloatingPoint](builtin-FloatingPoint)\[[F32](builtin-F32) val\] val

---

## Constructors

### create
<span class="source-link">[[Source]](src/builtin/float.md#L64)</span>


```pony
new val create(
  value: F32 val = 0)
: F32 val^
```
#### Parameters

*   value: [F32](builtin-F32) val = 0

#### Returns

* [F32](builtin-F32) val^

---

### pi
<span class="source-link">[[Source]](src/builtin/float.md#L65)</span>


```pony
new val pi()
: F32 val^
```

#### Returns

* [F32](builtin-F32) val^

---

### e
<span class="source-link">[[Source]](src/builtin/float.md#L66)</span>


```pony
new val e()
: F32 val^
```

#### Returns

* [F32](builtin-F32) val^

---

### from_bits
<span class="source-link">[[Source]](src/builtin/float.md#L71)</span>


```pony
new val from_bits(
  i: U32 val)
: F32 val^
```
#### Parameters

*   i: [U32](builtin-U32) val

#### Returns

* [F32](builtin-F32) val^

---

### from\[B: (([I8](builtin-I8) val | [I16](builtin-I16) val | [I32](builtin-I32) val | [I64](builtin-I64) val | [I128](builtin-I128) val | [ILong](builtin-ILong) val | [ISize](builtin-ISize) val | [U8](builtin-U8) val | [U16](builtin-U16) val | [U32](builtin-U32) val | [U64](builtin-U64) val | [U128](builtin-U128) val | [ULong](builtin-ULong) val | [USize](builtin-USize) val | [F32](builtin-F32) val | [F64](builtin-F64) val) & [Real](builtin-Real)\[B\] val)\]
<span class="source-link">[[Source]](src/builtin/float.md#L73)</span>


```pony
new val from[B: ((I8 val | I16 val | I32 val | 
    I64 val | I128 val | ILong val | 
    ISize val | U8 val | U16 val | 
    U32 val | U64 val | U128 val | 
    ULong val | USize val | F32 val | 
    F64 val) & Real[B] val)](
  a: B)
: F32 val^
```
#### Parameters

*   a: B

#### Returns

* [F32](builtin-F32) val^

---

### min_value
<span class="source-link">[[Source]](src/builtin/float.md#L75)</span>


Minimum negative value representable.


```pony
new val min_value()
: F32 val^
```

#### Returns

* [F32](builtin-F32) val^

---

### max_value
<span class="source-link">[[Source]](src/builtin/float.md#L81)</span>


Maximum positive value representable.


```pony
new val max_value()
: F32 val^
```

#### Returns

* [F32](builtin-F32) val^

---

### min_normalised
<span class="source-link">[[Source]](src/builtin/float.md#L87)</span>


Minimum positive value representable at full precision (ie a normalised
number).


```pony
new val min_normalised()
: F32 val^
```

#### Returns

* [F32](builtin-F32) val^

---

### epsilon
<span class="source-link">[[Source]](src/builtin/float.md#L94)</span>


Minimum positive value such that (1 + epsilon) != 1.


```pony
new val epsilon()
: F32 val^
```

#### Returns

* [F32](builtin-F32) val^

---

## Public Functions

### bits
<span class="source-link">[[Source]](src/builtin/float.md#L72)</span>


```pony
fun box bits()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### radix
<span class="source-link">[[Source]](src/builtin/float.md#L100)</span>


Exponent radix.


```pony
fun tag radix()
: U8 val
```

#### Returns

* [U8](builtin-U8) val

---

### precision2
<span class="source-link">[[Source]](src/builtin/float.md#L106)</span>


Mantissa precision in bits.


```pony
fun tag precision2()
: U8 val
```

#### Returns

* [U8](builtin-U8) val

---

### precision10
<span class="source-link">[[Source]](src/builtin/float.md#L112)</span>


Mantissa precision in decimal digits.


```pony
fun tag precision10()
: U8 val
```

#### Returns

* [U8](builtin-U8) val

---

### min_exp2
<span class="source-link">[[Source]](src/builtin/float.md#L118)</span>


Minimum exponent value such that (2^exponent) - 1 is representable at full
precision (ie a normalised number).


```pony
fun tag min_exp2()
: I16 val
```

#### Returns

* [I16](builtin-I16) val

---

### min_exp10
<span class="source-link">[[Source]](src/builtin/float.md#L125)</span>


Minimum exponent value such that (10^exponent) - 1 is representable at full
precision (ie a normalised number).


```pony
fun tag min_exp10()
: I16 val
```

#### Returns

* [I16](builtin-I16) val

---

### max_exp2
<span class="source-link">[[Source]](src/builtin/float.md#L132)</span>


Maximum exponent value such that (2^exponent) - 1 is representable.


```pony
fun tag max_exp2()
: I16 val
```

#### Returns

* [I16](builtin-I16) val

---

### max_exp10
<span class="source-link">[[Source]](src/builtin/float.md#L138)</span>


Maximum exponent value such that (10^exponent) - 1 is representable.


```pony
fun tag max_exp10()
: I16 val
```

#### Returns

* [I16](builtin-I16) val

---

### abs
<span class="source-link">[[Source]](src/builtin/float.md#L144)</span>


```pony
fun box abs()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### ceil
<span class="source-link">[[Source]](src/builtin/float.md#L145)</span>


```pony
fun box ceil()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### floor
<span class="source-link">[[Source]](src/builtin/float.md#L146)</span>


```pony
fun box floor()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### round
<span class="source-link">[[Source]](src/builtin/float.md#L147)</span>


```pony
fun box round()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### trunc
<span class="source-link">[[Source]](src/builtin/float.md#L148)</span>


```pony
fun box trunc()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### min
<span class="source-link">[[Source]](src/builtin/float.md#L150)</span>


```pony
fun box min(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### max
<span class="source-link">[[Source]](src/builtin/float.md#L151)</span>


```pony
fun box max(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### fld
<span class="source-link">[[Source]](src/builtin/float.md#L153)</span>


```pony
fun box fld(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### fld_unsafe
<span class="source-link">[[Source]](src/builtin/float.md#L156)</span>


```pony
fun box fld_unsafe(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### mod
<span class="source-link">[[Source]](src/builtin/float.md#L159)</span>


```pony
fun box mod(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### mod_unsafe
<span class="source-link">[[Source]](src/builtin/float.md#L169)</span>


```pony
fun box mod_unsafe(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### finite
<span class="source-link">[[Source]](src/builtin/float.md#L179)</span>


Check whether this number is finite, ie not +/-infinity and not NaN.


```pony
fun box finite()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### infinite
<span class="source-link">[[Source]](src/builtin/float.md#L186)</span>


Check whether this number is +/-infinity


```pony
fun box infinite()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### nan
<span class="source-link">[[Source]](src/builtin/float.md#L194)</span>


Check whether this number is NaN.


```pony
fun box nan()
: Bool val
```

#### Returns

* [Bool](builtin-Bool) val

---

### ldexp
<span class="source-link">[[Source]](src/builtin/float.md#L202)</span>


```pony
fun box ldexp(
  x: F32 val,
  exponent: I32 val)
: F32 val
```
#### Parameters

*   x: [F32](builtin-F32) val
*   exponent: [I32](builtin-I32) val

#### Returns

* [F32](builtin-F32) val

---

### frexp
<span class="source-link">[[Source]](src/builtin/float.md#L205)</span>


```pony
fun box frexp()
: (F32 val , U32 val)
```

#### Returns

* ([F32](builtin-F32) val , [U32](builtin-U32) val)

---

### log
<span class="source-link">[[Source]](src/builtin/float.md#L210)</span>


```pony
fun box log()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### log2
<span class="source-link">[[Source]](src/builtin/float.md#L211)</span>


```pony
fun box log2()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### log10
<span class="source-link">[[Source]](src/builtin/float.md#L212)</span>


```pony
fun box log10()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### logb
<span class="source-link">[[Source]](src/builtin/float.md#L213)</span>


```pony
fun box logb()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### pow
<span class="source-link">[[Source]](src/builtin/float.md#L215)</span>


```pony
fun box pow(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### powi
<span class="source-link">[[Source]](src/builtin/float.md#L216)</span>


```pony
fun box powi(
  y: I32 val)
: F32 val
```
#### Parameters

*   y: [I32](builtin-I32) val

#### Returns

* [F32](builtin-F32) val

---

### sqrt
<span class="source-link">[[Source]](src/builtin/float.md#L223)</span>


```pony
fun box sqrt()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### sqrt_unsafe
<span class="source-link">[[Source]](src/builtin/float.md#L230)</span>


Unsafe operation.
If this is negative, the result is undefined.


```pony
fun box sqrt_unsafe()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### cbrt
<span class="source-link">[[Source]](src/builtin/float.md#L237)</span>


```pony
fun box cbrt()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### exp
<span class="source-link">[[Source]](src/builtin/float.md#L238)</span>


```pony
fun box exp()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### exp2
<span class="source-link">[[Source]](src/builtin/float.md#L239)</span>


```pony
fun box exp2()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### cos
<span class="source-link">[[Source]](src/builtin/float.md#L241)</span>


```pony
fun box cos()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### sin
<span class="source-link">[[Source]](src/builtin/float.md#L242)</span>


```pony
fun box sin()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### tan
<span class="source-link">[[Source]](src/builtin/float.md#L243)</span>


```pony
fun box tan()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### cosh
<span class="source-link">[[Source]](src/builtin/float.md#L245)</span>


```pony
fun box cosh()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### sinh
<span class="source-link">[[Source]](src/builtin/float.md#L246)</span>


```pony
fun box sinh()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### tanh
<span class="source-link">[[Source]](src/builtin/float.md#L247)</span>


```pony
fun box tanh()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### acos
<span class="source-link">[[Source]](src/builtin/float.md#L249)</span>


```pony
fun box acos()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### asin
<span class="source-link">[[Source]](src/builtin/float.md#L250)</span>


```pony
fun box asin()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### atan
<span class="source-link">[[Source]](src/builtin/float.md#L251)</span>


```pony
fun box atan()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### atan2
<span class="source-link">[[Source]](src/builtin/float.md#L252)</span>


```pony
fun box atan2(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### acosh
<span class="source-link">[[Source]](src/builtin/float.md#L254)</span>


```pony
fun box acosh()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### asinh
<span class="source-link">[[Source]](src/builtin/float.md#L255)</span>


```pony
fun box asinh()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### atanh
<span class="source-link">[[Source]](src/builtin/float.md#L256)</span>


```pony
fun box atanh()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### copysign
<span class="source-link">[[Source]](src/builtin/float.md#L258)</span>


```pony
fun box copysign(
  sign: F32 val)
: F32 val
```
#### Parameters

*   sign: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### hash
<span class="source-link">[[Source]](src/builtin/float.md#L260)</span>


```pony
fun box hash()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### hash64
<span class="source-link">[[Source]](src/builtin/float.md#L261)</span>


```pony
fun box hash64()
: U64 val
```

#### Returns

* [U64](builtin-U64) val

---

### i128
<span class="source-link">[[Source]](src/builtin/float.md#L263)</span>


```pony
fun box i128()
: I128 val
```

#### Returns

* [I128](builtin-I128) val

---

### u128
<span class="source-link">[[Source]](src/builtin/float.md#L264)</span>


```pony
fun box u128()
: U128 val
```

#### Returns

* [U128](builtin-U128) val

---

### i128_unsafe
<span class="source-link">[[Source]](src/builtin/float.md#L266)</span>


Unsafe operation.
If the value doesn't fit in the destination type, the result is undefined.


```pony
fun box i128_unsafe()
: I128 val
```

#### Returns

* [I128](builtin-I128) val

---

### u128_unsafe
<span class="source-link">[[Source]](src/builtin/float.md#L273)</span>


Unsafe operation.
If the value doesn't fit in the destination type, the result is undefined.


```pony
fun box u128_unsafe()
: U128 val
```

#### Returns

* [U128](builtin-U128) val

---

### add_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L527)</span>


```pony
fun box add_unsafe(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### sub_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L536)</span>


```pony
fun box sub_unsafe(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### mul_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L545)</span>


```pony
fun box mul_unsafe(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### div_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L554)</span>


```pony
fun box div_unsafe(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### divrem_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L571)</span>


```pony
fun box divrem_unsafe(
  y: F32 val)
: (F32 val , F32 val)
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* ([F32](builtin-F32) val , [F32](builtin-F32) val)

---

### rem_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L580)</span>


```pony
fun box rem_unsafe(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### neg_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L597)</span>


```pony
fun box neg_unsafe()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### eq_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L606)</span>


```pony
fun box eq_unsafe(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### ne_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L615)</span>


```pony
fun box ne_unsafe(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### lt_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L624)</span>


```pony
fun box lt_unsafe(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### le_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L633)</span>


```pony
fun box le_unsafe(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### ge_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L642)</span>


```pony
fun box ge_unsafe(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### gt_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L651)</span>


```pony
fun box gt_unsafe(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### string
<span class="source-link">[[Source]](src/builtin/real.md#L711)</span>


```pony
fun box string()
: String iso^
```

#### Returns

* [String](builtin-String) iso^

---

### add
<span class="source-link">[[Source]](src/builtin/real.md#L141)</span>


```pony
fun box add(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### sub
<span class="source-link">[[Source]](src/builtin/real.md#L142)</span>


```pony
fun box sub(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### mul
<span class="source-link">[[Source]](src/builtin/real.md#L143)</span>


```pony
fun box mul(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### div
<span class="source-link">[[Source]](src/builtin/real.md#L144)</span>


```pony
fun box div(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### divrem
<span class="source-link">[[Source]](src/builtin/real.md#L150)</span>


```pony
fun box divrem(
  y: F32 val)
: (F32 val , F32 val)
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* ([F32](builtin-F32) val , [F32](builtin-F32) val)

---

### rem
<span class="source-link">[[Source]](src/builtin/real.md#L151)</span>


```pony
fun box rem(
  y: F32 val)
: F32 val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [F32](builtin-F32) val

---

### neg
<span class="source-link">[[Source]](src/builtin/real.md#L159)</span>


```pony
fun box neg()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### eq
<span class="source-link">[[Source]](src/builtin/real.md#L172)</span>


```pony
fun box eq(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### ne
<span class="source-link">[[Source]](src/builtin/real.md#L173)</span>


```pony
fun box ne(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### lt
<span class="source-link">[[Source]](src/builtin/real.md#L174)</span>


```pony
fun box lt(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### le
<span class="source-link">[[Source]](src/builtin/real.md#L175)</span>


```pony
fun box le(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### ge
<span class="source-link">[[Source]](src/builtin/real.md#L176)</span>


```pony
fun box ge(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### gt
<span class="source-link">[[Source]](src/builtin/real.md#L177)</span>


```pony
fun box gt(
  y: F32 val)
: Bool val
```
#### Parameters

*   y: [F32](builtin-F32) val

#### Returns

* [Bool](builtin-Bool) val

---

### i8
<span class="source-link">[[Source]](src/builtin/real.md#L2)</span>


```pony
fun box i8()
: I8 val
```

#### Returns

* [I8](builtin-I8) val

---

### i16
<span class="source-link">[[Source]](src/builtin/real.md#L3)</span>


```pony
fun box i16()
: I16 val
```

#### Returns

* [I16](builtin-I16) val

---

### i32
<span class="source-link">[[Source]](src/builtin/real.md#L4)</span>


```pony
fun box i32()
: I32 val
```

#### Returns

* [I32](builtin-I32) val

---

### i64
<span class="source-link">[[Source]](src/builtin/real.md#L5)</span>


```pony
fun box i64()
: I64 val
```

#### Returns

* [I64](builtin-I64) val

---

### ilong
<span class="source-link">[[Source]](src/builtin/real.md#L7)</span>


```pony
fun box ilong()
: ILong val
```

#### Returns

* [ILong](builtin-ILong) val

---

### isize
<span class="source-link">[[Source]](src/builtin/real.md#L8)</span>


```pony
fun box isize()
: ISize val
```

#### Returns

* [ISize](builtin-ISize) val

---

### u8
<span class="source-link">[[Source]](src/builtin/real.md#L10)</span>


```pony
fun box u8()
: U8 val
```

#### Returns

* [U8](builtin-U8) val

---

### u16
<span class="source-link">[[Source]](src/builtin/real.md#L11)</span>


```pony
fun box u16()
: U16 val
```

#### Returns

* [U16](builtin-U16) val

---

### u32
<span class="source-link">[[Source]](src/builtin/real.md#L12)</span>


```pony
fun box u32()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### u64
<span class="source-link">[[Source]](src/builtin/real.md#L13)</span>


```pony
fun box u64()
: U64 val
```

#### Returns

* [U64](builtin-U64) val

---

### ulong
<span class="source-link">[[Source]](src/builtin/real.md#L15)</span>


```pony
fun box ulong()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### usize
<span class="source-link">[[Source]](src/builtin/real.md#L16)</span>


```pony
fun box usize()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### f32
<span class="source-link">[[Source]](src/builtin/real.md#L18)</span>


```pony
fun box f32()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### f64
<span class="source-link">[[Source]](src/builtin/real.md#L19)</span>


```pony
fun box f64()
: F64 val
```

#### Returns

* [F64](builtin-F64) val

---

### i8_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L21)</span>


```pony
fun box i8_unsafe()
: I8 val
```

#### Returns

* [I8](builtin-I8) val

---

### i16_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L28)</span>


```pony
fun box i16_unsafe()
: I16 val
```

#### Returns

* [I16](builtin-I16) val

---

### i32_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L35)</span>


```pony
fun box i32_unsafe()
: I32 val
```

#### Returns

* [I32](builtin-I32) val

---

### i64_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L42)</span>


```pony
fun box i64_unsafe()
: I64 val
```

#### Returns

* [I64](builtin-I64) val

---

### ilong_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L56)</span>


```pony
fun box ilong_unsafe()
: ILong val
```

#### Returns

* [ILong](builtin-ILong) val

---

### isize_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L63)</span>


```pony
fun box isize_unsafe()
: ISize val
```

#### Returns

* [ISize](builtin-ISize) val

---

### u8_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L70)</span>


```pony
fun box u8_unsafe()
: U8 val
```

#### Returns

* [U8](builtin-U8) val

---

### u16_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L77)</span>


```pony
fun box u16_unsafe()
: U16 val
```

#### Returns

* [U16](builtin-U16) val

---

### u32_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L84)</span>


```pony
fun box u32_unsafe()
: U32 val
```

#### Returns

* [U32](builtin-U32) val

---

### u64_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L91)</span>


```pony
fun box u64_unsafe()
: U64 val
```

#### Returns

* [U64](builtin-U64) val

---

### ulong_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L105)</span>


```pony
fun box ulong_unsafe()
: ULong val
```

#### Returns

* [ULong](builtin-ULong) val

---

### usize_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L112)</span>


```pony
fun box usize_unsafe()
: USize val
```

#### Returns

* [USize](builtin-USize) val

---

### f32_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L119)</span>


```pony
fun box f32_unsafe()
: F32 val
```

#### Returns

* [F32](builtin-F32) val

---

### f64_unsafe
<span class="source-link">[[Source]](src/builtin/real.md#L126)</span>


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
  that: F32 val)
: (Less val | Equal val | Greater val)
```
#### Parameters

*   that: [F32](builtin-F32) val

#### Returns

* ([Less](builtin-Less) val | [Equal](builtin-Equal) val | [Greater](builtin-Greater) val)

---

