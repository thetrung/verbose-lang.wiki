# VerBose-Lang Tutorial

A fast, minimal guide to **VerBose-Lang** (`v0.7.1`) for developers and AI agents.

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
| `Single` / `Double` | IEEE `float` / `double` | `0.0` |
| `Boolean` | `i1` (`True` / `False`) | `False` |
| `Pointer` / `String` | Opaque `ptr` (`String` is an alias for `Pointer`) | `null` (`0`) |
| `Arena` | 24-byte bump allocator struct | empty |
| `Task` / `Task(T)` | Async handle (`Sub` / `Function`) | `null` (`0`) |
| `Nothing` | `void` | — |

### Built-in Type Conversions

Explicit scalar & pointer casts use the type keyword as a function call: `Byte(x)`, `Short(x)`, `Integer(x)`, `Long(x)`, `Single(x)`, `Double(x)`, `Boolean(x)`, `Pointer(x)`, `String(x)`:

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

' Persistent function-local or module-level Static (constant initializer only)
Static calls As Integer = 0
```

### Operators

- **Arithmetic**: `+`, `-`, `*`, `/`, `Mod`, unary `-x`
- **Comparison**: `=`, `<>`, `<`, `>`, `<=`, `>=`
- **Logic / Bitwise**: `And`, `Or`, `Xor`, `Not`, `Shl`, `Shr`
  - On `Boolean`: `And` / `Or` **short-circuit**.
  - On integers: `And` / `Or` / `Xor` / `Not` / `Shl` / `Shr` are **bitwise** (`Shr` is logical right shift).
- **Precedence tip**: `Not`, `And`, `Or`, `Xor` bind looser than comparisons — parenthesize bitwise ops inside comparisons, e.g. `(flags And 4) = 4`, and compound conditions, e.g. `(x > 0) And (y > 0)`.
- **No implicit int/float mixing** in binary ops: write `1.0 + d` instead of `1 + d`.
- **Operator Overloading over `Structure`**: Define `[Public | Private] Operator <op>(params) As RetType ... End Operator` for binary (`+`, `-`, `*`, `/`, `Mod`, `&`, `=`, `<>`, `<`, `>`, `<=`, `>=`, `And`, `Or`, `Xor`, `Shl`, `Shr`) and unary (`-`, `Not`) operators where at least one parameter is a `Structure` (supports mixed struct/scalar overloads and contextual numeric literals like `v * 2.0`):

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

`String` is an alias for `Pointer` (null-terminated C string). Escapes: `\n`, `\r`, `\t`, `\"`, `\\`, `\0`.

```vb
' Concatenation: & (supports multiline) or + on String/Pointer/Byte()
' Literal & literal folds at compile time; runtime concat allocates on heap (HeapFree when done)
Dim banner As String = "VerBose " &
  "v0.7.1"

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

' While ... Do (Do is required)
Dim i As Integer = 0
While i < 3 Do
  i = i + 1
End While

' For ... To ... Do (Do is required; bounds are inclusive; step is +1; k is auto-declared Integer)
Dim sum As Integer = 0
For k = 1 To 5 Do
  sum = sum + k
End For

' Match expr With — works on integers, Enums, Booleans, floats, and Strings (null-safe)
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

## 5. Functions, Subs & `ByRef`

- `Function` returns a value; `Sub` returns `Nothing` (`void`).
- Visibility: `Public`, `Private` (module-private), or omitted (internal linkage, visible to includers).
- **Pass-by-value is default** (there is no `ByVal` keyword).
- **`ByRef` is explicit at both declaration and call site.** In grouped params, `ByRef` applies to all names before `As`.

```vb
Private Function Add(a, b As Integer) As Integer
  Return a + b
End Function

Private Sub Swap(ByRef a, b As Integer)
  Dim tmp As Integer = a
  a = b
  b = tmp
End Sub

' Call site must write ByRef explicitly:
Dim x = 1, y = 2 As Integer
Swap(ByRef x, ByRef y)
```

Multi-line call arguments and chained rvalue access work directly:

```vb
Dim px As Single = MakeShip(
  1,
  10.0,
  20.0
).pos.x
```

---

## 6. Structures, Enums & `With`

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

## 7. Arrays & Slices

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

---

## 8. Memory Management (`Arena`, `Heap`, Raw Pointers & MMIO)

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

## 9. Modules & C FFI

### Modules (`Include`)

```vb
Include "std/strings.vb"
Include "math_utils.vb"
```

- Search order: directory of current file → `-I <dir>` flags → current working directory `.`.
- Automatically include-once (diamond-safe) with circular-include detection.
- `Private` functions, globals, structs, and enums are inaccessible outside their defining file.

### Native C Interop (`Declare`)

Built-in C functions available without `Declare`: `Printf`, `Malloc`, `Calloc`, `Realloc`, `Free`, `Fopen`, `Getc`, `Putc`.

Declare any other C function directly (variadic `...`, `ByRef` out-pointers, and ByVal C structs are lowered using the target's native C ABI):

```vb
Declare Function sqrt(x As Double) As Double
Declare Function snprintf(buf As Pointer, sz As Long, fmt As Pointer, ...) As Integer
Declare Sub qsort(base As Pointer, nmemb, size As Long, compar As Pointer)
```

Pass C files and libraries directly on the CLI:

```bash
./verbose app.vb helper.c -lm -L/usr/local/lib -lraylib
```

---

## 10. Structured Concurrency (`Async` / `Await`)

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

## 11. Built-in Testing (`Test` / `Assert`)

Test files do not need `main()`. Run with `./verbose test file.vb` or `./verbose test` (discovers `tests/test_*.vb` and `*_test.vb`).

```vb
Include "std/math.vb"

Test "math basics"
  Assert MathGcd(12, 18) = 6
  Assert MathClampI(15, 0, 10) = 10, "clamp upper bound"
End Test
```

In normal (non-test) executables, a failing `Assert` prints the line/message and exits with status `1`.

---

## 12. Standard Library (`std/`)

All modules are pure VerBose, zero-GC, and Arena-backed:

- **`std/strings.vb`**: `StrLen`, `StrCmp`, `StrEq`, `StrStartsWith`, `StrEndsWith`, `StrIndexOf`, `StrFind`, `StrCopy`, `StrSubstr`, `StrConcat`, `StrTrim`, `StrToUpper`, `StrToLower`, `StrToInt`, `IntToStr`, `StrView` (`StrViewFrom`, `StrViewEq`), `StrBuilder` (`SbNew`, `SbAppend`, `SbAppendChar`, `SbAppendInt`, `SbFinish`).
- **`std/math.vb`** (zero `-lm`): `MATH_PI`, `MATH_TAU`, `MATH_E`, `MATH_HALF_PI`, `MATH_EPS`; `MathAbsI/L/D`, `MathMinI/L/D`, `MathMaxI/L/D`, `MathClampI/L/D`, `MathSignI`, `MathGcd`, `MathLcm`, `MathPowI`, `MathIsqrt`, `MathFloor`, `MathCeil`, `MathRound`, `MathSqrt`, `MathSin`, `MathCos`, `MathTan`, `MathExp`, `MathLn`, `MathPow`, `MathLerp`, `MathNearlyEq`, `MathDegToRad`, `MathRadToDeg`.
- **`std/collections.vb`**: `IntVec` (`IntVecNew/Push/Pop/Get/Set/Clear/Contains/Sort`), `PtrVec` (`PtrVecNew/Push/Pop/Get/Set/Clear`), `IntRing` (`IntRingNew/Push/Pop/Len/IsEmpty/IsFull`), `IntMap` (`IntMapNew/Put/Get/Has/Remove/Len`).
- **`std/io.vb`**: `IoBuf`, `IoReadFile`, `IoWriteFile`, `IoWriteText`, `IoAppendText`, `IoFileExists`, `IoFileSize`, `IoRemoveFile`, `IoPrint`, `IoPrintLn`, `IoReadLine`.
- **`std/span.vb`** (zero libc): `ByteSpan`, `IntSpan`, `LongSpan`, `SingleSpan`, `PtrSpan` (`*SpanFrom`, `*SpanInBounds`, `*SpanGet`, `*SpanSet`, `*SpanAt`, `*SpanSub`) for explicit length-carried bounds-checked views over `HeapAlloc`/`ArenaAlloc`/`Static` buffers.

---

## 13. Quick Gotchas Checklist (for Devs & Agents)

1. **Case-sensitive keywords**: Write `Dim`, `Integer`, `End If`, `True`, `False` — not lowercase.
2. **Strict stack-frame limit (`--max-stack`)**: `Dim` locals live strictly on the stack (never silently spilled to `malloc`); exceeding **`64 KB`** per function on hosted targets (or **`4 KB`** on `arm-m`) is a hard compile error — use `HeapAlloc`, `ArenaAlloc`, or `Static` for large buffers.
3. **Array bounds safety (`--bounds-check` & `std/span.vb`)**: Constant OOB indices on fixed arrays (`a(-1)`, `a(N)`) are always compile-time errors; runtime bounds checks on fixed arrays are explicit opt-in via `--bounds-check` (zero hidden overhead by default); use `std/span.vb` for checked views over heap/arena memory.
4. **No `ByVal` keyword**: Pass-by-value is the default; `ByVal` is a parse error.
5. **`ByRef` on both sides**: Both callee (`Sub F(ByRef x As Integer)`) and caller (`F(ByRef v)`) require `ByRef` (including `Arena*` builtins!).
6. **`Do` is mandatory** on both `While cond Do` and `For i = a To b Do`.
7. **No `{}` or `[]`**: Use `()` for array types, indexing, literals, and `With ( ... )`.
8. **String equality**: Never use `s1 = s2` for text equality (that compares pointers); use `StrEq(s1, s2)` or `Match s With`.
9. **Memory ownership**: Runtime `&`/`+` string concat and `$"..."` interpolation allocate via `calloc` — prefer `std/strings.vb` + `Arena` in hot loops, or call `HeapFree`.
10. **No `ElseIf`**: Use `Match With` as an `ElseIf` ladder (`Break` and `Continue` are supported inside `While` and `For` loops).
11. **Explicit `Enum` values**: Every `Enum` member must specify `= <int>` (no auto-numbering).
12. **Strict numeric ops**: Don't mix `Integer` and `Double` in one expression (`1 + 2.0` fails type-checking; use explicit casts like `Double(1) + 2.0` or `Single(i)`).
