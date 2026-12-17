# VerBose-Lang Tutorial

A fast, minimal guide to **VerBose-Lang** (`v0.18.3`) for developers and AI agents.

VerBose-Lang is a **brace-free**, **case-sensitive**, Visual Basic–inspired systems language compiled directly to LLVM IR (zero GC, native C ABI, 100% self-hosted).

---

## 1. Hello World & CLI

Save as `hello.vb`:

```vb
' Comments start with a single quote
Public Function main() As Integer
  Printf("Hello, VerBose!\n")
  Return 0
End Function
```

Run directly (type-checks, emits LLVM IR, compiles via `clang -O2`, and executes):

```bash
./verbose hello.vb                        # compile & run
./verbose hello.vb --no-run -o hello      # compile binary only
./verbose test my_tests.vb                # run Test/Assert blocks
./verbose --ast hello.vb                  # inspect AST
./verbose --ir --emit-only hello.vb       # inspect LLVM IR
./verbose -g hello.vb                     # emit DWARF debug info (clang -O0 -g) for GDB/LLDB
./verbose --target arm-m -c hello.vb      # cross-compile object file
```

Command-line arguments in `main`:

```vb
Public Function main(argc As Integer, argv() As Pointer) As Integer
  For i = 0 To argc - 1 Do
    Printf("arg %d: %s\n", i, argv(i))
  End For
  Return 0
End Function
```

---

## 2. Types, Variables & Operators

### Built-in Types

| Type | Width / Representation | Default Zero Value |
| --- | --- | --- |
| `Byte` / `Short` / `Integer` / `Long` | Signed `i8` / `i16` / `i32` / `i64` | `0` |
| `UByte` / `UShort` / `UInt` / `ULong` | Unsigned `i8` / `i16` / `i32` / `i64` (v0.17.0) | `0` |
| `Single` / `Double` | IEEE `float` / `double` | `0.0` |
| `Boolean` | `i1` (`True` / `False`) | `False` |
| `Pointer` / `String` | Opaque `ptr` (`String` is an alias for `Pointer`) | `null` (`0`) |
| `FuncPtr(params) As Ret` / `SubPtr(params)` | Typed function pointer (opaque, C ABI) | `0` (null) |
| `Arena` | 24-byte bump allocator struct | empty |
| `Task` / `Task(T)` | Async handle (`Sub` / `Function`) | `null` (`0`) |
| `Nothing` | `void` | — |

### Built-in Type Conversions

Explicit scalar & pointer casts use the type keyword as a function call: `Byte(x)`, `Short(x)`, `Integer(x)`, `Long(x)`, `UByte(x)`, `UShort(x)`, `UInt(x)`, `ULong(x)`, `Single(x)`, `Double(x)`, `Boolean(x)`, `Pointer(x)`, `String(x)`:

```vb
Dim w As Integer = 1280, h As Integer = 720
Dim aspect As Single = Single(w) / Single(h)    ' 1.777778
Dim px As Integer = Integer(aspect * 100.0)     ' 177
Dim r As Byte = Byte(255.0)                     ' safe 0xFF byte (via i32 -> trunc i8)
Dim ok As Boolean = Boolean(px)                 ' True (non-zero)
Dim addr As Long = Long(AddressOf(w))
```

### Declarations (`Dim` & `Static`)

All `Dim` variables are automatically zero-initialized if no initializer is given. Declarations can be grouped:

```vb
Dim count As Integer = 10
Dim hex As Integer = 0xFF
Dim pi As Double = 3.14159
Dim a, b, c As Integer = 0            ' shared type & initializer
Dim x = 1, y = 2, z As Integer        ' per-var initializers (z = 0)
Dim id As Integer, ok As Boolean = True

' Integer literals: decimal, hex; values > 2^31 - 1 are automatically Long
Dim big As Long = 9223372036854775807
Dim hexBig As Long = 0x1FFFFFFFFF

' Float literals: scientific notation
Dim e10 As Double = 1.0e-4
Dim e5 As Double = 1e5
Dim maxD As Double = 1.7976931348623157e308

' Persistent function-local or module-level Static (constant initializer only)
Static calls As Integer = 0
```

### Operators

- **Arithmetic**: `+`, `-`, `*`, `/`, `Mod`, unary `-x`
- **Comparison**: `=`, `<>`, `<`, `>`, `<=`, `>=`
  - **IEEE-754 float `<>`** uses `fcmp une`, so `NaN <> NaN` is `True` (a handy NaN check); `NaN = NaN` is `False`.
- **Logic / Bitwise**: `And`, `Or`, `Xor`, `Not`, `Shl`, `Shr`
  - On `Boolean`: `And` / `Or` **short-circuit**.
  - On integers: `And` / `Or` / `Xor` / `Not` / `Shl` / `Shr` are **bitwise** (`Shr` is logical right shift).
- **Precedence tip**: `Not`, `And`, `Or`, `Xor` bind looser than comparisons — parenthesize bitwise ops inside comparisons, e.g. `(flags And 4) = 4`, and compound conditions, e.g. `(x > 0) And (y > 0)`.
- **No implicit int/float mixing** in binary ops: write `1.0 + d` instead of `1 + d`.
- **Operator Overloading over `Structure`/`Union`**: Define `[Public | Private] Operator <op>(params) As RetType ... End Operator` for binary (`+`, `-`, `*`, `/`, `Mod`, `&`, `=`, `<>`, `<`, `>`, `<=`, `>=`, `And`, `Or`, `Xor`, `Shl`, `Shr`) and unary (`-`, `Not`) operators where at least one parameter is a `Structure` or `Union` (supports mixed struct/scalar overloads and contextual numeric literals like `v * 2.0`):

```vb
Public Operator +(a, b As Vec3) As Vec3
  Return Vec3(a.x + b.x, a.y + b.y, a.z + b.z)
End Operator

Public Operator *(v As Vec3, s As Single) As Vec3
  Return Vec3(v.x * s, v.y * s, v.z * s)
End Operator

Public Operator -(v As Vec3) As Vec3
  Return Vec3(-v.x, -v.y, -v.z)
End Operator
```

---

## 3. Strings & Interpolation

`String` is an alias for `Pointer` (null-terminated C string). Escapes: `\n`, `\r`, `\t`, `\"`, `\\`, `\0`, plus `\uXXXX` BMP code-point escapes decoded to UTF-8 at compile time (v0.18.0; e.g. `\u00e9` → 2-byte UTF-8).

```vb
' Concatenation: & (supports multiline) or + on String/Pointer/Byte()
' Literal & literal folds at compile time; runtime concat allocates on heap (HeapFree when done)
Dim banner As String = "VerBose " &
  "v0.18.3"

Dim name As String = "world"
Dim n As Integer = 3
' Interpolation ($"...") formats scalars, Booleans, Enums, and Strings (escape braces with {{ }})
Dim msg As String = $"Hello {name}! n={n} ({{ok}})"
HeapFree(msg)
```

> **Note:** `s1 = s2` compares **pointer addresses**, not string contents. Use `StrEq(s1, s2)` (from `std/strings.vb`) or `Match s With` (which compares string contents safely).

---

## 4. Control Flow & Pattern Matching

No `ElseIf` — use `Match With` for multi-branch conditions. `Break` and `Continue` exit or advance the innermost `While` or `For` loop (`Continue` increments `For` counters properly).

```vb
' If / Else
If n > 0 Then
  Printf("positive\n")
Else
  Printf("non-positive\n")
End If

' While / For — the trailing Do is OPTIONAL since v0.18.0 (both forms parse)
Dim i As Integer = 0
While i < 3
  i = i + 1
End While

' For ... To ... (bounds are inclusive; step is +1; k is auto-declared Integer)
Dim sum As Integer = 0
For k = 1 To 5
  sum = sum + k
End For

' Match expr With — works on integers, Enums, Booleans, floats, Strings (null-safe)
Match cmd With
  Case 0 Then Printf("null\n")
  Case "start", "run" Then Printf("starting\n")
  Case "stop" When force Then
    Printf("force stop\n")
  Case _ Then Printf("unknown\n")
End Match

' Match With (no scrutinee) — clean ElseIf replacement
Match With
  Case score >= 90 Then grade = 1
  Case score >= 75 Then grade = 2
  Case _ Then grade = 3
End Match
```

`Select Case x ... Case 1, 2 ... Case Else ... End Select` is also accepted (lowered to `Match`).

Function-scoped jumps:

```vb
Label retry
If bad Then
  GoTo cleanup
End If
Label cleanup
```

---

## 5. Deterministic `Defer` (v0.10.0)

`Defer` registers a cleanup statement (or block) that runs in **LIFO order** on normal block exit, `Return`, `Break`, `Continue`, and outward `GoTo` — with `Return` expressions evaluated before the deferred cleanup runs:

```vb
Private Sub PushLog(v As Integer)
  ' log v ...
End Sub

Private Sub RunLifoAndBlocks(flag As Boolean)
  PushLog(1)
  Defer PushLog(100)
  Defer
    PushLog(90)
    PushLog(91)
  End Defer
  If flag Then
    Defer PushLog(20)
    Defer PushLog(21)
  Else
    Defer PushLog(30)
  End If
  ' On exit, deferred calls run in reverse order: 30 (or 21, 20), 91, 90, 100
End Sub
```

Compile-time guarantees:

- Escaping `Return` / `Break` / `Continue` / `GoTo` / `Label` inside a `Defer` block is rejected.
- `GoTo` jumping across (out of) a `Defer` is rejected.

---

## 6. Functions, Subs & `ByRef`

- `Function` returns a value; `Sub` returns `Nothing` (`void`).
- Visibility: `Public`, `Private` (module-private), or omitted (internal linkage, visible to includers).
- **Pass-by-value is default** (there is no `ByVal` keyword).
- **`ByRef` binds implicitly at the call site** since v0.18.0: `foo(x)` binds a callee `ByRef x` parameter without repeating `ByRef` (explicit `foo(ByRef x)` stays legal; non-lvalues are rejected). In grouped params, `ByRef` applies to all names before `As`.

```vb
Private Function Add(a, b As Integer) As Integer
  Return a + b
End Function

Private Sub Swap(ByRef a, b As Integer)
  Dim tmp As Integer = a
  a = b
  b = tmp
End Sub

' Call site: ByRef is optional — the callee's ByRef params bind automatically
Dim x = 1, y = 2 As Integer
Swap(x, y)
Swap(ByRef x, ByRef y)   ' explicit form still legal
```

Multi-line call arguments and chained rvalue access work directly:

```vb
Dim px As Single = MakeShip(
  1,
  10.0,
  20.0
).pos.x
```

### Typed Function Pointers (`FuncPtr` / `SubPtr`, v0.10.0)

`AddressOf(fn)` produces a strongly-typed `FuncPtr`/`SubPtr` — first-class, null-checkable, storable in variables, `Static`, struct fields, arrays, and generic call sites:

```vb
Private Function Square(x As Integer) As Integer
  Return x * x
End Function

Private Sub DoPing()
  ' ...
End Sub

Dim f As FuncPtr(x As Integer) As Integer = AddressOf(Square)
Dim s As SubPtr() = AddressOf(DoPing)
Dim v As Integer = f(6)          ' 36 — indirect call
s()                              ' call the Sub
```

- Null checks: `IsNull(f)`, `f = 0`, `f <> 0`, `Boolean(f)`.
- `Static` constant initialization: `Private Static gOp As FuncPtr(Integer) As Integer = AddressOf(Square)`.
- Parameters support named/unnamed, grouped, `ByRef`, array/slice, struct, union, and nested `FuncPtr` types.
- No implicit `Pointer` → `FuncPtr` conversion; `AddressOf(Async)` is rejected (use `Task(FuncPtr(...))` instead).
- Works for generic inference and C FFI: `Declare Sub qsort(base As Pointer, nmemb As Long, size As Long, cmp As FuncPtr(a As Pointer, b As Pointer) As Integer)`.

---

## 7. Structures, Enums & `With`

### Enums

Enums require explicit integer values (`i32`). Members can be used qualified (`Status.Active`) or unqualified (`Active`, unless ambiguous across two enums).

```vb
Public Enum Status
  Idle = 0
  Active = 1
  Done = 2
End Enum
```

### Structures & Construction

Structures match C ABI layout verbatim. Unspecified fields are zero-initialized.

```vb
Public Structure Vec2
  Dim x, y As Single
End Structure

Public Structure Entity
  Dim id As Integer
  Dim state As Status
  Dim pos As Vec2
  Dim tags(4) As Integer
End Structure

' Positional constructor:
Dim p1 As Vec2 = Vec2(1.0, 2.0)
Dim p2 As Vec2(3.0, 4.0)

' Named With ( ... ) initializer (any order, partial allowed):
Dim hero As Entity With (
  id = 7,
  state = Active,
  pos = Vec2 With ( x = 1.5, y = 4.0 )
)
```

### Zero-Copy `With ... End With` Blocks

Mutate or read fields of a struct lvalue in place with leading `.`:

```vb
With hero
  .pos.x = .pos.x + 2.0
  .tags(0) = 99
  With .pos
    .y = .y - 1.0
  End With
End With
```

---

## 8. Tagged Unions / Sum Types (v0.9.0)

Zero-GC inline tagged algebraic data types, lowered to an alignment-safe `i32` tag + largest payload (no pointers, no GC):

```vb
Union Shape
  Case Point
  Case Circle(radius As Double)
  Case Rect(w, h As Double)
  Case Moved(pos As Vec2, scale As Integer)
End Union
```

Construction — qualified (`Shape.Circle(4.0)`) or unqualified (`Circle(2.0)`, `Point`):

```vb
Dim p As Shape = Shape.Point
Dim c As Shape = Shape.Circle(4.0)
Dim r As Shape = Shape.Rect(3.0, 5.0)
```

Exhaustive `Match` destructuring with scoped payload bindings, `_` wildcards, and `When` guards — **compile-time exhaustiveness checking** (every variant must be covered unless you use `Case _`):

```vb
Function ShapeArea(s As Shape) As Double
  Match s With
    Case Point Then Return 0.0
    Case Circle(r) Then Return 3.0 * r * r
    Case Rect(w, h) Then Return w * h
    Case Moved(pos, sc) Then Return (pos.x + pos.y) * Double(sc)
  End Match
End Function

Function ShapeKindScore(s As Shape) As Integer
  Match s With
    Case Shape.Point Then Return 1
    Case Shape.Circle(_) Then Return 2
    Case Shape.Rect(w, _) When w > 10.0 Then Return 30
    Case Shape.Rect(_, _) Then Return 3
    Case Shape.Moved(_, sc) When sc < 0 Then Return -1
    Case _ Then Return 4
  End Match
End Function
```

`Operator` overloading, `Async`/`Await` return values, and generics all work on `Union` types. The standard library ships two generic unions in `std/result.vb`: `Option(Of T)` (`None` / `Some(v)`) and `Result(Of T, E)` (`Ok(v)` / `Err(e)`) for explicit optionality and error handling without sentinel codes.

---

## 9. Generics (v0.8.0)

Brace-free VB.NET-style `(Of T, ...)` type parameters on `Structure`, `Union`, `Function`/`Sub` (including `Async`), and `Operator` overloads, with zero-overhead compile-time monomorphization (no boxing, no runtime dispatch):

```vb
Public Structure Box(Of T)
  Dim value As T
End Structure

Public Structure Pair(Of A, B)
  Dim first As A
  Dim second As B
End Structure

Public Function Identity(Of T)(x As T) As T
  Return x
End Function

Public Sub Swap(Of T)(ByRef a, b As T)
  Dim tmp As T = a
  a = b
  b = tmp
End Sub
```

```vb
Dim bi As Box(Of Integer) With ( value = 42 )
Dim bs As Box(Of Single) = Box(Of Single)(3.5)
Dim p1 As Pair(Of Integer, Single) = Pair(Of Integer, Single)(10, 2.5)
Dim nested As Pair(Of Pair(Of Integer, Byte), Single) = Pair(Of Pair(Of Integer, Byte), Single)(Pair(Of Integer, Byte)(100, Byte(7)), 1.5)
Assert SizeOf(Box(Of Long)) = 8
```

- **Nested generics** work: `Box(Of Pair(Of A, B))`, `Option(Of Result(Of T, E))`, `Task(Box(Of T))`.
- **Call-site type argument inference** is structural (functions, subs, struct constructors/`With` initializers, and generic operators).
- `T(x)` rewrites to primitive cast/constructor; `SizeOf(T)`, `ArenaAlloc`, `HeapAlloc`, `PtrRead`/`PtrWrite`, and `AddressOf(Fn(Of T))` all work on generic types.
- Recursion and cross-module `Private` isolation are supported.

---

## 10. Arrays & Slices

Arrays use parentheses `()` everywhere (never `[]` or `{}`).

```vb
' Fixed-size array (partial literals zero-fill remaining slots)
Dim fixed(4) As Integer = (10, 20, 30, 40)
Dim inferred() As Integer = (1, 2, 3)         ' fixed size 3 inferred
fixed(0) = fixed(1) + 5
Dim n As Integer = Len(fixed)                 ' Len() works on fixed-size arrays only

' Unsized slice parameter (pointer to elements, pass length separately)
Private Function SumSlice(nums() As Integer, count As Integer) As Integer
  Dim total As Integer = 0
  For i = 0 To count - 1 Do
    total = total + nums(i)
  End For
  Return total
End Function
```

Indexing a `Pointer` or `String` reads/writes `Byte` values (`s(0)`).

### Explicit Bounds-Checked Spans (`std/span.vb`)

Constant out-of-bounds indices on fixed arrays (`fixed(-1)`, `fixed(4)`) are always compile-time errors. For dynamic runtime checks on fixed arrays, pass `--bounds-check` explicitly; for checked length-carried views over `HeapAlloc`, `ArenaAlloc`, or `Static` buffers (zero libc, bare-metal safe), use `std/span.vb`:

```vb
Include "std/span.vb"

Dim buf() As Integer = HeapAlloc(Integer, 4)
Dim sp As IntSpan = IntSpanFrom(buf, 4)
Assert IntSpanSet(sp, 0, 10) And IntSpanSet(sp, 1, 20)
Dim subSp As IntSpan = IntSpanSub(sp, 1, 2)
Dim val As Integer = 0
Assert IntSpanGet(subSp, 0, ByRef val) And (val = 20)
Assert Not IntSpanGet(subSp, 9, ByRef val)   ' OOB returns False cleanly
HeapFree(buf)
```

Generic `Span(Of T)` gives the same checked view over any type (`SpanFrom`, `SpanInBounds`, `SpanGet`, `SpanSet`, `SpanAt`, `SpanSub`).

---

## 11. Memory Management (`Arena`, `Heap`, Raw Pointers & MMIO)

### Deterministic Arena Allocator (Recommended)

Zero-GC, 8-byte aligned, zero-initialized bump allocator. All mutating/query operations take `ByRef arena`.

```vb
Dim a As Arena = ArenaCreate(4096)            ' or ArenaFromBuffer(ByRef staticBuf, 4096)
Dim mark As Long = ArenaMark(ByRef a)

Dim pts() As Vec2 = ArenaAlloc(ByRef a, Vec2, 16) ' count defaults to 1 if omitted
Dim raw As Pointer = ArenaAllocBytes(ByRef a, 64)
If IsNull(raw) Then
  ' Deterministic OOM handling
End If

Dim used As Long = ArenaUsed(ByRef a)         ' also ArenaRemaining, ArenaCapacity
ArenaRewind(ByRef a, mark)                    ' O(1) rollback to mark
ArenaReset(ByRef a)                           ' O(1) reset offset to 0
ArenaDestroy(ByRef a)                         ' frees backing buffer (ArenaCreate only)
```

### Explicit Heap & `SizeOf`

```vb
Dim buf() As Integer = HeapAlloc(Integer, 8)  ' zero-initialized via calloc
buf = HeapRealloc(buf, Integer, 16)
Dim raw As Pointer = HeapAllocBytes(SizeOf(Vec2) * 4)
HeapFree(buf)
HeapFree(raw)
```

### Raw Pointers, Function Pointers & Hardware MMIO

```vb
Dim x As Integer = 42
Dim px As Pointer = AddressOf(x)              ' works on vars, fields, elements, functions
PtrWrite(px, Integer, 99)
Dim v As Integer = PtrRead(px, Integer)
Dim nextP As Pointer = PtrAdd(px, SizeOf(Integer))

' Volatile variables & fixed-address MMIO registers (module-level Static only)
Public Volatile Static GPIOA_ODR As Integer At 0x40020014
Volatile Dim ready As Integer = 1
VolatileStore(AddressOf(ready), Integer, 2)
Dim r As Integer = VolatileLoad(AddressOf(ready), Integer)
```

---

## 12. Modules & C FFI

### Modules (`Include`)

```vb
Include "std/strings.vb"
Include "math_utils.vb"
```

- Search order: directory of current file → `-I <dir>` flags → current working directory `.`.
- Automatically include-once (diamond-safe) with circular-include detection.
- `Private` functions, globals, structs, and enums are inaccessible outside their defining file.

### Native C Interop (`Declare`)

Built-in C functions available without `Declare`: `Printf`, `Malloc`, `Calloc`, `Realloc`, `Free`, `Fopen`, `Getc`, `Putc`, plus the stdio `FILE*` tier `Fclose`, `Fseek`, `Ftell`, `Fread`, `Fwrite`, `Remove`, `StrLen`, `GetEnv` (i64 size/offset slots auto-widen from plain integer literals; hosted targets only).

Declare any other C function directly (variadic `...`, `ByRef` out-pointers, and ByVal C structs are lowered using the target's native C ABI):

```vb
Declare Function sqrt(x As Double) As Double
Declare Function snprintf(buf As Pointer, sz As Long, fmt As Pointer, ...) As Integer
Declare Sub qsort(base As Pointer, nmemb, size As Long, cmp As Pointer)
```

`Declare` sugar (v0.18.0): `Alias "c_sym"` after the name binds the VerBose name to any C symbol (emitted verbatim — bypasses Windows `popen`/`pclose` mangling); grouped `Declare Extern ... End Declare` blocks (up to 256 prototypes, mixed `Function`/`Sub`); and per-target C type aliases — `c_int`, `c_uint`, `c_char`, `c_long`, `c_size_t`, `c_ssize_t`, `c_void_ptr` — pure parse-time sugar (`c_long` is i64 on 64-bit Linux/macOS and i32 on Windows/arm-m; `c_size_t`/`c_ssize_t` follow pointer width):

```vb
Declare Function open Alias "open64"(path As Pointer, flags As Integer) As Integer

Declare Extern
  Function strlen(s As Pointer) As Long
  Sub free(p As Pointer)
End Declare
```

v0.18.3 codegen tag: `@not-tail-call` prefixes any prototype (single `Declare` or inside `Declare Extern`). Every call to a tagged prototype gets a volatile store/load round-trip of its result, so clang -O2 cannot fold the call into a tail call — useful when a callee's ABI needs a normal call frame. Related gotcha, verified on arm64 Darwin: variadic libc functions must be declared with `...` — `open()` is `int open(const char*, int, ...)`, and a non-variadic prototype loses the `mode` argument (files come out with the wrong mode, and reopening them fails with EACCES):

```vb
Declare Function open(path As Pointer, flags As Integer, ...) As Integer

Declare Extern
  @not-tail-call Function read(fd As Integer, buf As Pointer, count As Long) As Long
  Function close(fd As Integer) As Integer
End Declare
```

The barrier covers scalar results (void and aggregate returns carry no scalar to round-trip); tagged prototypes are in practice scalar libc calls. `std/io.vb` does NOT tag its fd-level declares — the fdio arm64-Darwin failure turned out to be the non-variadic `open()` prototype, not tail calls.

v0.18.4: duplicate prototypes bound to the same C symbol must agree — two `Declare`s (same name or same `Alias`) that differ in return type, parameter list, or variadic-ness are a hard compile error (`Semantic Type Error: conflicting Declare prototypes ...`). Previously the first declaration silently won, so include order alone decided which signature your calls compiled against. Restating an identical prototype across modules stays legal — that is the normal shared-FFI-header pattern:

```vb
' legal: identical prototypes in two modules
Declare Function open(path As Pointer, flags As Integer, ...) As Integer

' compile error: same C symbol, conflicting signatures
Declare Function strlen(s As Pointer) As Long
Declare Function slen Alias "strlen"(s As Pointer) As Integer
```

Pass C files and libraries directly on the CLI:

```bash
./verbose app.vb helper.c -lm -L/usr/local/lib -lraylib
```

---

## 13. Structured Concurrency (`Async` / `Await`)

`Async Function` returns `Task(T)`; `Async Sub` returns `Task`. Uses OS threads (`pthread`, auto-linked) on Linux/macOS/Windows and zero-dependency deferred thunks on bare-metal `arm-m`. `main` cannot be `Async`.

```vb
Public Async Function SquareAsync(n As Integer) As Integer
  Return n * n
End Function

Public Async Sub BumpAsync(ByRef target As Integer, d As Integer)
  target = target + d
End Sub

Public Function main() As Integer
  Dim t1 As Task(Integer) = SquareAsync(6)
  Dim t2 As Task(Integer) = SquareAsync(7)
  Dim sum As Integer = (Await t1) + (Await t2)

  Dim counter As Integer = 10
  Dim job As Task = BumpAsync(ByRef counter, 5)
  Await job
  Return 0
End Function
```

---

## 14. Hardware Atomics & `std/sync` (v0.11.0)

`AtomicLoad` / `AtomicStore` / `AtomicAdd` / `AtomicSub` / `AtomicExchange` / `AtomicCas` / `AtomicFence` lower to LLVM `seq_cst` atomic operations on all targets, including bare-metal `arm-m`. Add/Sub/Exchange/Cas return the old value:

```vb
Dim n As Integer = 0
AtomicStore(AddressOf(n), Integer, 10)
Assert AtomicLoad(AddressOf(n), Integer) = 10
Assert AtomicAdd(AddressOf(n), Integer, 5) = 10     ' returns old value
AtomicSub(AddressOf(n), Integer, 8)
Assert AtomicExchange(AddressOf(n), Integer, 100) = 10
Assert AtomicCas(AddressOf(n), Integer, 100, 200)
AtomicFence()
```

`std/sync.vb` builds pure-VerBose zero-GC synchronization on top of these builtins:

```vb
Include "std/sync.vb"

Dim ai As AtomicInt = AtomicIntNew(0)
Assert AtomicIntAdd(ByRef ai, 5) = 0               ' returns old value

Dim lk As SpinLock = SpinLockNew()
SpinLockAcquire(ByRef lk)
' ... critical section ...
SpinLockRelease(ByRef lk)

Dim wg As WaitGroup = WgNew()
WgAdd(ByRef wg, 2)
' ... spawn work, WgDone(ByRef wg) per task ...
WgWait(ByRef wg)
```

- Bare-metal safe: `AtomicInt`/`AtomicLong`, `SpinLock`, `RwSpinLock`, `Once` (`SubPtr()`), `WaitGroup`, `SpinBarrier`.
- Hosted only (auto-links `-lpthread`): `Mutex`, `CondVar`.

---

## 15. Built-in Testing (`Test` / `Assert`)

Test files do not need `main()`. Run with `./verbose test file.vb` or `./verbose test` (discovers `tests/test_*.vb` and `*_test.vb`).

```vb
Include "std/math.vb"

Test "math basics"
  Assert MathGcd(12, 18) = 6
  Assert MathClampI(15, 0, 10) = 10, "clamp upper bound"
End Test
```

In normal (non-test) executables, a failing `Assert` prints the line/message and exits with status `1`. The condition must be a `Boolean` expression since v0.18.0 — a bare integer is a compile-time error (write `x <> 0` / `x = 0` explicitly); there is no truthy-zero trap.

---

## 16. Standard Library (`std/`)

All modules are pure VerBose, zero-GC, and Arena-backed:

- **`std/strings.vb`**: `StrLen`, `StrCmp`, `StrEq`, `StrStartsWith`, `StrEndsWith`, `StrIndexOf`, `StrFind`, `StrCopy`, `StrSubstr`, `StrConcat`, `StrConcat3`, `StrConcat4`, `StrJoin`, `StrRepeat`, `StrTrim`, `StrToUpper`, `StrToLower`, `StrToInt`, `StrToDouble`, `IntToStr`, `LongToStr`, `HexToStr`, `DoubleToStr`, `BoolToStr`, `StrView` (`StrViewFrom`, `StrViewEq`), `StrBuilder` (`SbNew`, `SbAppend`, `SbAppendChar`, `SbAppendInt`, `SbAppendLong`, `SbAppendHex`, `SbAppendBool`, `SbAppendDouble`, `SbAppendLine`, `SbAppendSlice`, `SbFinish`, `SbReset`; v0.18.0 growable mode `SbGrowNew`/`SbEnsureCap` — auto-doubling appends over a private arena — plus unsigned appends `SbAppendUByte`/`SbAppendUShort`/`SbAppendUInt`/`SbAppendULong`), and arena-based `{}` template formatting (`StrFmtArgs`, `StrFmt1`, `StrFmt2`, `StrFmt3` — escape literal braces with `{{`/`}}`).
- **`std/math.vb`** (zero `-lm`): `MATH_PI`, `MATH_TAU`, `MATH_E`, `MATH_HALF_PI`, `MATH_EPS`; `MathAbsI/L/D`, `MathMinI/L/D`, `MathMaxI/L/D`, `MathClampI/L/D`, `MathSignI`, `MathGcd`, `MathLcm`, `MathPowI`, `MathIsqrt`, `MathFloor`, `MathCeil`, `MathRound`, `MathSqrt`, `MathSin`, `MathCos`, `MathTan`, `MathExp`, `MathLn`, `MathPow`, `MathLerp`, `MathNearlyEq`, `MathDegToRad`, `MathRadToDeg`.
- **`std/collections.vb`**: `IntVec` (`IntVecNew/Push/Pop/Get/Set/Clear/Contains/Sort`), `PtrVec` (`PtrVecNew/Push/Pop/Get/Set/Clear`), `IntRing` (`IntRingNew/Push/Pop/Len/IsEmpty/IsFull`), `IntMap` (`IntMapNew/Put/Get/Has/Remove/Len`), generic `Vec(Of T)` (`VecNew/Push/Pop/Get/Set/Clear`), and generic `Ring(Of T)` (`RingNew/Push/Pop/Len/IsEmpty/IsFull`).
- **`std/io.vb`**: `IoBuf`, `IoReadFile`, `IoWriteFile`, `IoWriteText`, `IoAppendText`, `IoFileExists`, `IoFileSize`, `IoRemoveFile`, `IoPrint`, `IoPrintLn`, `IoReadLine`.
- **`std/span.vb`** (zero libc): `ByteSpan`, `IntSpan`, `LongSpan`, `SingleSpan`, `PtrSpan` (`*SpanFrom`, `*SpanInBounds`, `*SpanGet`, `*SpanSet`, `*SpanAt`, `*SpanSub`), and generic `Span(Of T)` (`SpanFrom`, `SpanInBounds`, `SpanGet`, `SpanSet`, `SpanAt`, `SpanSub`) for explicit length-carried bounds-checked views over `HeapAlloc`/`ArenaAlloc`/`Static` buffers.
- **`std/result.vb`** (zero libc): `Option(Of T)` (`OptNone`, `OptSome`, `OptIsSome`, `OptIsNone`, `OptUnwrapOr`, `OptUnwrap`) and `Result(Of T, E)` (`ResOk`, `ResErr`, `ResIsOk`, `ResIsErr`, `ResUnwrapOr`, `ResUnwrap`) — explicit optionality and error handling without sentinel codes.
- **`std/json.vb`** (zero libc, RFC 8259): `JsonDoc`/`JsonNode` (`JsonParse`, `JsonParseWithCap`, `JsonIsValid`, `JsonIs*`, `JsonAs*`, `JsonLen`, `JsonFirst`, `JsonNext`, `JsonKey`, `JsonAt`, `JsonGet`, `JsonHas`, `JsonGet*`, `JsonNew*`, `JsonArrayPush`, `JsonObjectSet`, `JsonStringify`) plus `JsonWriter` (`JwNew`, `JwBeginObj`, `JwEndObj`, `JwBeginArr`, `JwEndArr`, `JwKey`, `JwNull`, `JwBool`, `JwInt`, `JwLong`, `JwDouble`, `JwString`, `JwStringBytes`, `JwRaw`, `JwField*`, `JwFinish`).
- **`std/sync.vb`**: `AtomicInt`/`AtomicLong` (`New/Load/Store/Add/Sub/Exchange/Cas`), `SpinLock` (`SpinLockNew/TryAcquire/Acquire/Release`), `RwSpinLock` (`RwSpinNew/ReadLock/ReadUnlock/WriteLock/WriteUnlock`), `Once` (`OnceNew/OnceCall`), `WaitGroup` (`WgNew/WgAdd/WgDone/WgWait`), `SpinBarrier` (`BarrierNew/BarrierWait`), and hosted `Mutex`/`CondVar` (`MutexInit/MutexDestroy/MutexLock/MutexTryLock/MutexUnlock`, `CondInit/CondDestroy/CondWait/CondSignal/CondBroadcast`, auto-links `-lpthread`).
- **`std/bignum.vb`** (zero libc, bare-metal safe): fixed-capacity 512-bit signed `BigNum` (sign-magnitude value struct: 16 × u32 limbs + count + sign, copies by value) — `BnZero`, `BnFromLong`/`BnFromULong`/`BnFromString`, `BnAdd`/`BnSub`/`BnMul`/`BnDiv`/`BnMod` (truncating toward zero, remainder takes the dividend's sign), `BnDivMod`, `BnCmp`, `BnToString` into a caller buffer (`-1` when too small), and full operator overloads (`+`, `-`, unary `-`, `*`, `/`, `Mod`, `=`, `<>`, `<`, `>`, `<=`, `>=`). Documented limits: results wrap at 512 bits, division by zero returns 0.
- **`std/env.vb`** (hosted only): `GetEnv` (Null when absent), `HasEnv`, `SetEnv`, `UnsetEnv` — thin safe layer over libc `getenv`/`setenv`/`unsetenv`.
- **`std/time.vb`** (hosted only): `TimeNow`, `TimeBreakdown`, `StrfTime`, `TimeStamp`, `TimeStampNow`, `TimeMonoMs`, `TimeSleepUs` — thin safe layer over libc `time`/`localtime_r`/`gmtime_r`/`strftime`/`clock_gettime`/`usleep`.
- **`std/process.vb`** (hosted only): `ProcSpawn`, `ProcRun`, `ProcExited`, `ProcExitCode`, `ProcSignaled`, `ProcTermSig`, `ProcAccess`, `ProcChdir`, `ProcGetPid`, `ProcGetCwd` — POSIX `fork`/`execvp`/`waitpid` primitives with wait-status decoding.
- **`std/threads.vb`** (hosted only): `ThreadSpawn`, `ThreadJoin`, `ThreadDetach`, `ThreadSelf`, `ThreadIsSelf` — pthread FFI wrappers (auto-links `-lpthread`).

---

## 17. Quick Gotchas Checklist (for Devs & Agents)

1. **Case-sensitive keywords**: Write `Dim`, `Integer`, `End If`, `True`, `False` — not lowercase.
2. **Strict stack-frame limit (`--max-stack`)**: `Dim` locals live strictly on the stack (never silently spilled to `malloc`); exceeding **`64 KB`** per function on hosted targets (or **`4 KB`** on `arm-m`) is a hard compile error — use `HeapAlloc`, `ArenaAlloc`, or `Static` for large buffers.
3. **Array bounds safety (`--bounds-check` & `std/span.vb`)**: Constant OOB indices on fixed arrays (`a(-1)`, `a(N)`) are always compile-time errors; runtime bounds checks on fixed arrays are explicit opt-in via `--bounds-check` (zero hidden overhead by default); use `std/span.vb` for checked views over heap/arena memory.
4. **No `ByVal` keyword**: Pass-by-value is the default; `ByVal` is a parse error.
5. **`ByRef` binds implicitly at the call site** (v0.18.0): the callee declares `ByRef` (`Sub F(ByRef x As Integer)`); the caller may write `F(v)` or `F(ByRef v)` — non-lvalues are rejected. `Arena*` builtins still require their `ByRef` args to be lvalues.
6. **`Do` is optional** (v0.18.0): `While cond` and `For i = a To b` parse without the trailing `Do` (both forms stay legal).
7. **No `{}` or `[]`**: Use `()` for array types, indexing, literals, and `With ( ... )`.
8. **String equality**: Never use `s1 = s2` for text equality (that compares pointers); use `StrEq(s1, s2)` or `Match s With`.
9. **Memory ownership**: Runtime `&`/`+` string concat and `$"..."` interpolation allocate via `calloc` — prefer `std/strings.vb` + `Arena` in hot loops, or call `HeapFree`.
10. **No `ElseIf`**: Use `Match With` as an `ElseIf` ladder (`Break` and `Continue` are supported inside `While` and `For` loops).
11. **Explicit `Enum` values**: Every `Enum` member must specify `= <int>` (no auto-numbering).
12. **Strict numeric ops**: Don't mix `Integer` and `Double` in one expression (`1 + 2.0` fails type-checking; use explicit casts like `Double(1) + 2.0` or `Single(i)`).
13. **`Defer` is LIFO and escape-proof**: deferred cleanup runs on block exit, `Return`, `Break`, `Continue`, and outward `GoTo`; escaping `Return`/`Break`/`Continue`/`GoTo`/`Label` inside a `Defer` block, or `GoTo` crossing a `Defer`, is a compile error.
14. **Tagged union exhaustiveness**: `Match` over a `Union` must cover every variant (or use `Case _`) — missing cases are compile-time errors. Unions are inline (i32 tag + max payload): no pointers, no GC.
15. **Atomics need an explicit type**: `AtomicLoad(AddressOf(n), Integer)` — the type argument is always required; builtins emit `seq_cst` LLVM atomics (including bare-metal `arm-m`).
16. **`-g` / `--debug` implies `-O0`**: emits DWARF debug metadata (`.vb` filenames & line numbers) and compiles with `clang -O0 -g` for GDB/LLDB — use only when debugging, not for release binaries.
17. **Signed↔unsigned never mixes implicitly** (v0.17.0): `Integer` and `UInt` (or any cross-tier pair) in one binary op is a type error — cast explicitly (`UInt(x)` / `Integer(x)`); only same-tier implicit conversion exists.
18. **`Assert` needs a `Boolean`** (v0.18.0): bare integers are compile-time errors — write `x <> 0` / `x = 0`, never `Assert x`.
19. **Single-line `If` binding**: a same-line trailing `End If` always binds to the single-line `If`; a next-line `End If` binds to it only when no block-form `If` is open — inside a block `If`, it closes that enclosing `If`.

---

## 18. Lesson Learned

Building and dogfooding all 6 ecosystem repositories (`verbose-raylib`, `verbose.nvim`, `verbose-pkg`, `verbose-tui`, `verbose-openSKP`, `verbose-viewSKP`) from scratch revealed how much VerBose-Lang's intentional simplicity — and strict zero-magic discipline — accelerates real-world systems work:

1. **Direct C ABI & Pure-VerBose System FFI**: `Structure` layout matches C verbatim (`12/12` `SizeOf(...) == sizeof(...)` checks matched Raylib 6.2 directly) and `verbose` forwards `.c`/`.a`/`-l`/`-I` flags straight to `clang`. Combined with `v0.7.1` built-in primitive casts (`Single(x)`, `Integer(x)`, `Byte(x)`, `Pointer(x)`), `AddressOf`, and `PtrRead`/`PtrWrite`/`PtrAdd`, we eliminated **every custom C shim** across `verbose-raylib`, `verbose-tui` (direct POSIX `termios`/`ioctl`/`poll`), and `verbose-viewSKP` — keeping C/C++ strictly to vendored third-party engines like OpenSKP.
2. **Explicit, Predictable Memory Beats Hidden Magic**: Fixing real production issues in `verbose-viewSKP` drove `v0.7.2`–`v0.7.4`: hoisting all `alloca`s to LLVM `entry:` blocks eliminated stack growth in long-running loops, while strict compile-time `--max-stack` errors (`64 KB` hosted / `4 KB` `arm-m`, never silently spilling `Dim` to `malloc`), compile-time constant fixed-array OOB errors, opt-in `--bounds-check`, and zero-libc `std/span.vb` keep performance and failure modes 100% transparent.
3. **`Arena` + Value `Structure`s + `With` + `Operator` Overloading**: Deterministic `Arena` allocation and value structs remove borrow-checker ceremony, header/source duplication, and GC-FFI coordination, while `v0.6.0`–`v0.7.x` ergonomics (`Match ... With`, `$"..."`, `With`, grouped `Dim`, `For ... Do`, `Break`/`Continue`, `Structure` `Operator` overloading, `Async`/`Await`) keep math-heavy 3D/raytracing and systems code compact and readable.
4. **Regular, Line-Oriented Syntax & Built-in `Test`**: Unambiguous declarations made it straightforward to build a 100%-parsing Tree-sitter grammar, a zero-dependency in-process Neovim LSP, and a serverless multithreaded package manager (`vpm`), while built-in `Test ... End Test` + sub-second native compiles give native C speed with scripting-level iteration.

Full notes live in [LESSON.md](https://github.com/thetrung/verbose-lang/blob/main/LESSON.md).

---

## 19. Complete Feature Tour (All Current Features)

A single program exercising every current feature — multi-file modules, native C FFI, enums, structs, operator overloading, monomorphized generics, `With`/`Match`, `Async`/`Await`, `Arena`, bounds-checked spans, `Volatile`/MMIO, string interpolation, and built-in asserts. Verified on v0.18.4.

```vb
' Multi-file modules & pure-VerBose stdlib (explicit bounds-checked spans)
Include "std/span.vb"

' Native C FFI (supports variadic ..., ByRef out-pointers, and ByVal C structs)
Declare Function sqrt(x As Double) As Double

Public Enum Status
  Idle = 0
  Active = 1
  Done = 2
End Enum

Public Structure Vec2
  Dim x, y As Single
End Structure

' Operator overloading over Structure (binary, mixed struct/scalar, and unary)
Public Operator +(a, b As Vec2) As Vec2
  Return Vec2(a.x + b.x, a.y + b.y)
End Operator

Public Operator *(v As Vec2, s As Single) As Vec2
  Return Vec2(v.x * s, v.y * s)
End Operator

Public Operator -(v As Vec2) As Vec2
  Return Vec2(-v.x, -v.y)
End Operator

Public Structure Entity
  Dim id As Integer
  Dim state As Status
  Dim pos As Vec2
  Dim tags(3) As Integer
End Structure

' Module-level Static global (Public / Private / Default visibility)
Private Static g_ticks As Long = 0

' Function-local persistent Static + value/ByRef parameters + With + Match
Private Sub StepEntity(ByRef e As Entity, dt As Single)
  Static calls As Integer = 0
  calls = calls + 1
  g_ticks = g_ticks + 1

  With e
    .pos = .pos + Vec2(10.5, -2.25) * dt

    Match .state With
      Case Idle Then .state = Active
      Case Active When calls >= 2 Then .state = Done
      Case _ Then .state = Done
    End Match
  End With
End Sub

Private Function SumSlice(nums() As Integer, count As Integer) As Integer
  Dim total As Integer = 0
  For i = 0 To count - 1 Do
    If nums(i) < 0 Then Continue
    If total > 1000 Then Break
    total = total + nums(i)
  End For
  Return total
End Function

' Structured Concurrency (OS pthread on Linux/macOS/Windows; deferred thunk on arm-m)
Private Async Function SquareAsync(n As Integer) As Integer
  Return n * n
End Function

Public Function main() As Integer
  ' Named With ( ... ) initializer + nested struct + fixed VB () array + unqualified Enum
  Dim hero As Entity With (
    id = 42,
    state = Idle,
    pos = Vec2 With ( x = 1.5, y = 4.0 )
  )
  hero.tags(0) = 7
  StepEntity(ByRef hero, 0.5)
  StepEntity(ByRef hero, 0.5)

  ' Structured Async / Await + rvalue member access & unary struct operator
  Dim job As Task(Integer) = SquareAsync(9)
  Dim negX As Single = (-hero.pos).x

  ' Authentic brace-free VB () array literals (fixed & inferred length) + Len()
  Dim fixed(4) As Integer = (10, 20, 30, 40)
  Dim inferred() As Integer = (1, 2, 3)
  Dim mask As Integer = (1 Shl 4) Or (8 Shr 1) Xor (Not 0)
  Dim root As Double = sqrt(16.0)

  ' Deterministic Arena allocator with Mark / Rewind / Destroy
  Dim scratch As Arena = ArenaCreate(1024)
  Dim mark As Long = ArenaMark(ByRef scratch)
  Dim pts() As Vec2 = ArenaAlloc(ByRef scratch, Vec2, 2)
  pts(0) = Vec2(3.0, 4.0)
  pts(1) = hero.pos

  ' Raw pointer primitives + Volatile & MMIO primitives
  Dim cell As Integer = 10
  PtrWrite(AddressOf(cell), Integer, 99)
  Dim cellVal As Integer = PtrRead(AddressOf(cell), Integer)
  Volatile Dim ready As Integer = 1
  VolatileStore(AddressOf(ready), Integer, 2)

  Dim used As Long = ArenaUsed(ByRef scratch)
  ArenaRewind(ByRef scratch, mark)
  ArenaDestroy(ByRef scratch)
  ' Accessors on a destroyed arena are safe and read back 0 (allocation from a
  ' destroyed arena fails loudly with an arena OOM error — never returns null)
  Dim deadUsed As Long = ArenaUsed(ByRef scratch)

  ' Explicit Heap + std/span.vb bounds-checked views + built-in primitive casts
  Dim buf() As Integer = HeapAlloc(Integer, 3)
  Dim sp As IntSpan = IntSpanFrom(buf, 3)
  Assert IntSpanSet(sp, 0, 5) And IntSpanSet(sp, 1, 15) And IntSpanSet(sp, 2, 25)
  Dim subSp As IntSpan = IntSpanSub(sp, 1, 2)
  Dim oobVal As Integer = 0
  Assert Not IntSpanGet(subSp, 5, ByRef oobVal), "Span rejects out-of-bounds cleanly"
  Dim heapSum As Integer = SumSlice(buf, 3)
  Dim avg As Single = Single(heapSum) / Single(Len(inferred))
  Dim sq As Integer = Await job

  ' String type alias, native concat (&), and VB.NET-style string interpolation ($"...")
  Dim banner As String = "VerBose" & " v0.18.4"
  Dim summary As String = $"{banner}: hero#{hero.id} sq={sq} sub0={IntSpanAt(subSp, 0)} avg={Integer(avg)}"
  Printf("%s\n", summary)
  HeapFree(summary)
  HeapFree(buf)

  Printf("state=%d pos=(%.2f,%.2f) negX=%.2f ticks=%ld\n", hero.state, hero.pos.x, hero.pos.y, negX, g_ticks)
  Printf("fixedLen=%d heapSum=%d cell=%d sqrt=%.1f sizeof(Entity)=%d\n", Len(fixed), heapSum, cellVal, root, SizeOf(Entity))
  Printf("arenaUsed=%ld afterDestroyUsed=%ld mask=%d ready=%d\n", used, deadUsed, mask, VolatileLoad(AddressOf(ready), Integer))
  Return 0
End Function
```
