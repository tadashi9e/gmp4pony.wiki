# Builtin package

The builtin package is home to the following standard library members:

1. Types the compiler needs to know exist, such as None.
2. Types with "magic" internal workings that must be supplied directly by the
compiler, such as U32.
3. Any types needed by others in builtin.

The public types that are defined in this package will always be in scope for
every Pony source file. For details on specific packages, see their individual
entity entries.


## Public Types

* [primitive U8](builtin-U8)
* [primitive U16](builtin-U16)
* [primitive U32](builtin-U32)
* [primitive U64](builtin-U64)
* [primitive ULong](builtin-ULong)
* [primitive USize](builtin-USize)
* [primitive U128](builtin-U128)
* [type Unsigned](builtin-Unsigned)
* [interface Stringable](builtin-Stringable)
* [class String](builtin-String)
* [class StringBytes](builtin-StringBytes)
* [class StringRunes](builtin-StringRunes)
* [interface InputNotify](builtin-InputNotify)
* [interface InputStream](builtin-InputStream)
* [actor Stdin](builtin-Stdin)
* [type ByteSeq](builtin-ByteSeq)
* [interface ByteSeqIter](builtin-ByteSeqIter)
* [interface OutStream](builtin-OutStream)
* [actor StdStream](builtin-StdStream)
* [interface SourceLoc](builtin-SourceLoc)
* [primitive I8](builtin-I8)
* [primitive I16](builtin-I16)
* [primitive I32](builtin-I32)
* [primitive I64](builtin-I64)
* [primitive ILong](builtin-ILong)
* [primitive ISize](builtin-ISize)
* [primitive I128](builtin-I128)
* [type Signed](builtin-Signed)
* [interface Seq](builtin-Seq)
* [struct RuntimeOptions](builtin-RuntimeOptions)
* [trait Real](builtin-Real)
* [trait Integer](builtin-Integer)
* [trait SignedInteger](builtin-SignedInteger)
* [trait UnsignedInteger](builtin-UnsignedInteger)
* [trait FloatingPoint](builtin-FloatingPoint)
* [type Number](builtin-Number)
* [type Int](builtin-Int)
* [interface ReadSeq](builtin-ReadSeq)
* [interface ReadElement](builtin-ReadElement)
* [struct Pointer](builtin-Pointer)
* [primitive Platform](builtin-Platform)
* [struct NullablePointer](builtin-NullablePointer)
* [primitive None](builtin-None)
* [interface Iterator](builtin-Iterator)
* [primitive F32](builtin-F32)
* [primitive F64](builtin-F64)
* [type Float](builtin-Float)
* [class Env](builtin-Env)
* [primitive DoNotOptimise](builtin-DoNotOptimise)
* [interface DisposableActor](builtin-DisposableActor)
* [primitive Less](builtin-Less)
* [primitive Equal](builtin-Equal)
* [primitive Greater](builtin-Greater)
* [type Compare](builtin-Compare)
* [interface HasEq](builtin-HasEq)
* [interface Equatable](builtin-Equatable)
* [interface Comparable](builtin-Comparable)
* [primitive Bool](builtin-Bool)
* [type AsioEventID](builtin-AsioEventID)
* [trait AsioEventNotify](builtin-AsioEventNotify)
* [primitive AsioEvent](builtin-AsioEvent)
* [class Array](builtin-Array)
* [class ArrayKeys](builtin-ArrayKeys)
* [class ArrayValues](builtin-ArrayValues)
* [class ArrayPairs](builtin-ArrayPairs)
* [interface Any](builtin-Any)
* [primitive AmbientAuth](builtin-AmbientAuth)
