# SCAN Type System

*Draft Version*

The SCAN Type System is a protocol description language and related tools created for SCAN.
Other than supporting some peculiar features maybe not found in other protocol description languages,
it is a generic system, independent of the SCAN protocol itself.

## Components

This type system consist of following parts:
* A human-readable textual representation
* A binary representation of values
* An algorithm to determine if a value is a member of a type
* A human-readable transformation language to transform values to other values
* A binary representation of a transformation

## Type System Textual Language

A type definition has the form:

```
<name>(parameters) = <constructor 1> | ... | <constructor N>
```

A constructor is one of:

* a **bare identifier** carrying no data (e.g. `None`), or
* a **named structure** — a sequence of name/type pairs (e.g. `Some { value: T }`).

A type may list any number of constructors separated by `|`. If a type has exactly one constructor, the `<name> =` prefix may be omitted; the type then takes the constructor's name. For example:

```
LogLine {
   severity: Severity,
   time: Timestamp,
   line: String(MaxInclusive(256))
}
```

is shorthand for `LogLine = LogLine { severity: Severity, time: Timestamp, line: String(MaxInclusive(256)) }`.

Types and constructors live in separate namespaces. A constructor name is a tag used to discriminate within its type and cannot be used on its own as a type elsewhere.

### Built-in "Primitive" Types

This type system defines these built-in types:

* Unit
* FloatingPoint(sizeInBytes)
* UnsignedInteger(sizeInBytes)
* SignedInteger(sizeInBytes)
* VariableLengthInteger(maxSizeInBytes)

`Unit` is a type with exactly one value and carries no other data.

The `FloatingPoint` type has a size parameter, which is either 4 or 8, corresponding to the standard IEEE float and double.

The `UnsignedInteger` and `SignedInteger` numbers may have sizes of 1, 2, 4 or 8, corresponding to the usual number types:
byte, word, int, long.

The `VariableLengthInteger` is a number stored as a variable number of bytes. On each byte except the last the highest bit indicates that a byte still follows, which means the last byte may use the high bit for representing the value itself — it does not have to be 0. This is useful when lower numbers are much more likely, resulting in more efficient packing. The `maxSizeInBytes` parameter bounds the wire size (1 to 8 inclusive); the actual number of bytes used varies by value. With `maxSizeInBytes=n` the largest value is 2^(7n+1) − 1, so `VariableLengthInteger(8)` holds 57 bits, not 64. A VLI with `maxSizeInBytes=1` is just a normal unsigned byte.

All values are stored in big-endian ordering.

### Built-In "Aggregate" Types

The type system defines following built-in aggregate types:
* Array
* Set

An `Array` is an ordered aggregation of multiple values of the given type. The number of items is bounded by a `Constraint` passed as the `size` parameter; an integer literal is sugar for a fixed count. When the constraint admits only a single length the count is fixed by the type and is not written on the wire; otherwise the count is written alongside the value.

`size` has no default, and it must have a **largest admitted length** (see *Array Sizes Must Be Bounded* below). There are no unbounded arrays.

```
HourlyTemperatures = Array(Temperature, size = 24)      // exactly 24, no count on the wire
Events             = Array(Event, size = MaxInclusive(50)) // 0..50, count on the wire
Handshake          = Array(Byte, size = MaxInclusive(128)) // 0..128, count on the wire
```

A `Set` is an **unordered** collection of **distinct** flag values. Its element type must be a sum of **bare-identifier constructors only** — i.e. a fixed value space whose every member can be represented by a single bit. A `Set` is encoded as a bitmask of `⌈K / 8⌉` bytes, where `K` is the number of constructors of the element type. Collections whose elements carry data are expressed as `Array(T)` (with deduplication enforced at the application layer if needed); the type system intentionally provides only the bitmask form here.

```
Flags = IPv4 | IPv6

EnabledProtocols = Set(Flags)
```

Every value is finite, and there is no type for an endless sequence. A feed that never ends, such as a log, is sent as separate values, one for each item.

The number of items is written before the items themselves. A sender must therefore know the length of an array before it starts to send it, even if the array is too large to be held in memory.

Bulk byte content — file content, firmware images, UTF-8 strings — is expressed as `Array(T, size)` where *T* is a 1-byte primitive (`UnsignedInteger(1)`, `SignedInteger(1)`, `VariableLengthInteger(1)`). On the wire, each element is one byte interpreted per *T*; how a decoder delivers those bytes to its consumer is implementation-defined, but is expected to be in batches rather than one element at a time (see *Incremental Consumption*).

```
Firmware = Array(Byte, size = MaxInclusive(1048576))
```

### Parameter-Only Types

Some types in this system exist only to type *type-language parameters*. They classify what may be passed to a parametric type at definition time, are consumed and erased by the compiler before any value is encoded, and have **no value encoding format** — they cannot appear as a field type in a runtime value, and there is no entry for them in *Values Binary Representation*. Two such types are defined: `Constraint` and `Type`.

#### Constraint

A `Constraint` narrows the set of legal values admitted by a type. It is a built-in ADT over numeric literals:

```
Constraint = All
           | MinInclusive  { bound: Number }
           | MinExclusive  { bound: Number }
           | MaxInclusive  { bound: Number }
           | MaxExclusive  { bound: Number }
           | Range         { min: Number,   max: Number   }
           | Values        { allowed: Array(Number)       }
           | MultipleOf    { divisor: Number              }
           | Union         { a: Constraint, b: Constraint }
           | Intersection  { a: Constraint, b: Constraint }
           | Not           { inner: Constraint            }
```

`Number` stands for any numeric literal. It exists only inside `Constraint`, at compile time, and is not a type a value can have. Because a `Constraint` is never encoded, `allowed` needs no `size`; it is written as a list literal, e.g. `Values([1, 2, 4])`, also for a single value. `Constraint` is not generic: at each use site the compiler validates that the literals inside fit the target numeric type (e.g. `0.5` is rejected where an integer type is expected).

`Range(min, max)` is equivalent to `Intersection(MinInclusive(min), MaxInclusive(max))`; the compiler treats it as sugar for that form, so it needs no separate evaluation rule.

A constraint that admits no value at all, such as `Range(min = 5, max = 1)`, is a compile-time error.

**Constraints are just parameter values.** A `Constraint` is passed to a type parameter like any other argument; nothing in the surface syntax marks it as special. The only thing that makes constraints useful is that certain **built-in** types accept `Constraint`-typed parameters and hardcode their effect on the value set. The compiler evaluates these parameters at compile time and erases them — no `Constraint` value exists at runtime. User-defined types do not interpret constraints themselves; if a user type wants its values constrainable, it declares a `Constraint`-typed parameter and threads it into a built-in that does.

Consequently there is no way to "constrain an arbitrary user type" from outside. If you want a narrower version of a user-defined sum type, define a narrower sum type — *Type Membership* recognises a value as belonging to any sum type whose constructors cover its shape, so membership consults no type-to-type relation.

##### Where constraints are interpreted

Each built-in below declares the `Constraint`-typed parameters it accepts and fixes what they mean:

* `UnsignedInteger(sizeInBytes, constraint: Constraint = All)`, `SignedInteger(sizeInBytes, constraint: Constraint = All)`, `VariableLengthInteger(maxSizeInBytes, constraint: Constraint = All)` — `constraint` narrows the integer value. All `Constraint` forms are accepted; literals must be integers fitting the declared size.
* `FloatingPoint(sizeInBytes, constraint: Constraint = All)` — `constraint` narrows the float value. All forms accepted **except** `Values` and `MultipleOf`: both rest on value equality, which is unreliable for floating-point representations.
* `Array(elementType, size: Constraint)` — `size` narrows the number of elements. All forms accepted, provided there is a largest admitted length; literals must be non-negative integers. An integer literal `n` is shorthand for `Values([n])` (exactly `n` elements).
* `Set(elementType)` — declares no `Constraint` parameters. The element type is itself the constraint: it must be a sum of bare-identifier constructors, and every value of that type either is or is not in the set.
* `Unit` — declares no `Constraint` parameters, because it has exactly one value.

##### Array Sizes Must Be Bounded

The `size` of every `Array`, and therefore of every `String`, must have a largest admitted length, which may be at most 2^57 − 1. How the constraint is written does not matter: `MaxInclusive(16)` and `Union(Values([4]), Values([16]))` are both bounded. `All`, `MinInclusive(1)` and `Not(Values([0]))` are not, and are compile-time errors on their own.

This makes the memory needed to store any value known in advance. The type system sets no maximum itself: whoever defines the type chooses one.

A specification may publish a definition that leaves the maximum to the implementer, by omitting `size` or by giving only a minimum. Such a definition is incomplete. The implementer must supply the maximum before the type can be used, and must keep the minimum if one is given.

##### Worked examples

A percentage and a table leg index, using the `Range` sugar:

```
Percentage     = UnsignedInteger(1, constraint = Range(min = 0, max = 100))
TableLegNumber = UnsignedInteger(1, constraint = Range(min = 1, max = 4))
```

"1 to 100, excluding 50" — composition with `Not`:

```
OddPercent = UnsignedInteger(1, constraint =
    Intersection(Range(min = 1, max = 100), Not(Values([50]))))
```

A thermostat setpoint in 0.5° increments, between 15° and 30° inclusive — combining a range with `MultipleOf`, where the target type must be integer since `MultipleOf` is not accepted on `FloatingPoint`. One way is to represent the setpoint as tenths of a degree:

```
Setpoint = UnsignedInteger(2, constraint =
    Intersection(Range(min = 150, max = 300), MultipleOf(5)))
```

A user-defined type that wants one of its values constrainable declares a `Constraint` parameter and threads it into the field. Exclusive upper bound here:

```
Sample(valueConstraint: Constraint = All) {
    time:  Timestamp,
    value: FloatingPoint(8, constraint = valueConstraint)
}

LowVoltageSample = Sample(Intersection(MinInclusive(0.0), MaxExclusive(48.0)))
```

Note that `Sample` does not interpret `valueConstraint` — it only forwards the value to `FloatingPoint`, which does.

A length-bounded byte string:

```
Handshake = Array(UnsignedInteger(1), size = Range(min = 0, max = 128))
```

Narrowing a sum type is done by defining a smaller sum type; no constraint is involved. This also handles cases like "a set of only some Severity constructors" — use the narrower type as the element type:

```
Severity          = Error | Warning | Info | Debug
DisplaySeverity   = Error | Warning                  // DisplaySeverity ⊆ Severity structurally
DisplaySeverities = Set(DisplaySeverity)
```

#### Type

`Type` is the kind of all types — every built-in (`UnsignedInteger`, `Array`, `Set`, …) and every user-defined type is an inhabitant. It exists so that parametric types can abstract over a type argument:

```
Option(contentType: Type) = None | Some { value: contentType }

Array(elementType: Type, size: Constraint)
```

`Type` has no wire form, so a value can not contain a `Type`. If a type has to be sent, it is sent as text (see *Publishing Types as Text*). The compiler resolves every use of `Type` while assembling a concrete type definition: parametric type arguments are substituted, type aliases are dereferenced, surface-level conveniences (type names, field names, constructor names, parameter defaults, `Constraint` expressions on numeric primitives) are evaluated and erased, and the resulting structural shape is what *Values Binary Representation* walks. Concretely:

* A surface type like `Option(Double)` materialises to a single-discriminator union with two constructors (an empty one and one carrying an 8-byte float). The constructor names `None` and `Some` are erased; only their position and field types remain.
* `Array(Byte, size = MaxInclusive(128))` materialises to an array with its count on the wire. The limit itself is erased: it does not influence the encoding. The numeric `Constraint` parameters on `UnsignedInteger`/`SignedInteger`/`VariableLengthInteger`/`FloatingPoint` are checked at compile time and erased.
* `Set(T)` materialises to a fixed-width bit run whose length is the number of bare-identifier constructors of `T`; the element type itself does not appear on the wire.
* Type aliases (`Byte = UnsignedInteger(1)`, `String = Array(Byte, ...)`, etc.) are dereferenced.

The textual surface still distinguishes named types and named constructors for human readability and for *Type Membership* (which matches union variants by name and field signature). Membership therefore operates on a value paired with the surface-level type description, not on a value paired with a `Type` value.

This erasure concerns the encoding only. Names, parameters and constraints remain part of the type, and *Assignability* is decided before anything is erased.

### Type Parameters

Types can take parameters, which may be values or other types. Parameters are declared by name with a type, and may have defaults:

```
Measurement(unit: String, valueType: Type) { value: valueType }

Option(contentType: Type) = None | Some { value: contentType }

Buffer(size: UnsignedInteger = 256) { data: Array(Byte, size) }
```

At the call site, arguments may be passed positionally or by name:

```
HourlyTemperatures = Array(Temperature, size=24)
```

When defaults are present, positional arguments bind left-to-right; to override a later default without restating the earlier ones, switch to the named form.

A parameter whose value is bound at definition time (e.g. `unit` in `Measurement`) is a compile-time constant and is **not** encoded with the value on the wire. It is still part of the type: `Measurement("V", Double)` and `Measurement("A", Double)` are two different types, although their values are encoded in the same way.

### Type Aliases

An alias gives a new name to an existing type without introducing a new constructor:

```
<name> = <type reference>
```

An alias is transparent: it stands for its right-hand side, and two aliases of the same type are the same type. To create a type that is different from others, define a new one, or use a parameter as `Measurement` does.

The right-hand side is a single type reference. Examples:

```
Word     = UnsignedInteger(2)
Address  = Array(Byte, size = 4)
PortNumber = UnsignedInteger(2, constraint = Range(min = 1, max = 65535))
```

(The `Byte`, `Long`, `Double`, and `String` aliases used elsewhere in this document are defined once and for all in *Library Types* below.)

An alias is distinguished from a type definition by its right-hand side. If the RHS contains `|`, or ends in a `{ ... }` struct body, it defines a new type; otherwise it is an alias. The collision case — an RHS that is a bare identifier, which could in principle be read as a type definition with a single no-data constructor — is always read as an alias, since such a type would be isomorphic to `Unit` and carries no information. The collapse form (`Foo { ... }`) still covers the useful struct-definition cases.

An alias may have parameters, as `String(size: Constraint) = Array(Byte, size)` does, but it must use each of them on its right-hand side. An unused one would be lost without notice when the alias is replaced, so it is a compile-time error. A type definition may have parameters it does not use in its body, such as the `unit` of `Measurement`.

### Value Instantiation

The textual language is also used to write values, not just types. A value is constructed by naming a constructor and supplying its fields:

```
<Constructor>(<field> = <value>, ...)
```

Arguments may be passed positionally or by name; named arguments use `=` (distinct from the `:` used in type-definition fields, which annotates a field with a type). For a type with multiple constructors, the constructor name is what selects the variant:

```
Some(value = 42)
None
MinInclusive(bound = 0)
```

For a single-constructor type the constructor name and the type name coincide, so the same syntax constructs values of struct-shaped types directly:

```
Measurement(unit = "V", valueType = Double, value = 12.5)

LogLine(severity = Error, time = now, line = "disk full")
```

If the type has parameters, their arguments are given together with the fields, as `unit` and `valueType` are here.

Bare-identifier constructors carry no fields and are written without parentheses (`None`, `All`, `Error`).

A value of an `Array` type is written as a list in square brackets: `[1, 2, 4]`, or `[]` for an empty one.

### Publishing Types as Text

A device may have to describe its types to others. It does this with the textual language itself, so there is no separate binary form for types. There are two kinds of such texts:

* A **type reference** describes a single type, for example `Array(Temperature, size = 24)`.
* A **list of type definitions** contains any number of type definitions and aliases, one after the other. Their order has no meaning.

The following rules apply to both:

* The text is encoded in UTF-8.
* Spaces and line breaks only separate names and have no other meaning, so a text may be shortened by removing all others.
* A comment starts with `//` and ends at the end of the line. It is not part of the type, but may be shown to the user.
* The names defined in *Built-in "Primitive" Types*, *Built-In "Aggregate" Types*, *Parameter-Only Types* and *Library Types* are always available. They must not be defined again.
* Any other name must be defined in the accompanying list of definitions, exactly once.

For example, this list of definitions could accompany the type reference `Array(Reading, size = MaxInclusive(10))`:

```
Temperature = Measurement("°C", FloatingPoint(4))
Reading { sensor: String(MaxInclusive(32)), value: Temperature }
```

The names of aliases do not influence *Assignability*, but they remain visible in the text. An application can therefore use them as a hint, for example to display a `URI` as a link.

## Library Types

The following types are defined by the type system itself and are available without import in every program that uses TYPES. They are not built-ins in the language sense — they are ordinary user-level types — but every implementation ships them so the rest of the system can rely on them.

### Numeric Aliases

```
Byte   = UnsignedInteger(1)
Long   = UnsignedInteger(8)
Double = FloatingPoint(8)
```

### Boolean

```
Boolean = False | True
```

`False` and `True` are bare-identifier constructors; the type carries one bit of information.

### Option

```
Option(contentType: Type) = None | Some { value: contentType }
```

The standard "value or absence" sum type. Used everywhere a field may be missing.

### String

```
String(size: Constraint) = Array(Byte, size)
```

A length-bounded byte string. The `size` parameter forwards to the underlying `Array`, so the same `Constraint` forms are accepted (e.g. `String(MaxInclusive(128))` for an "at most 128 bytes" string, `String(Range(min = 1, max = 64))` for "between 1 and 64 bytes inclusive"). Like an `Array`, a `String` must have a largest admitted length, and there is no default.

Note, that strings are not bound by characters but by the overall bytes needed. This is specifically for protocol clarity.

### Measurement

```
Measurement(unit: String, valueType: Type) { value: valueType }
```

A number together with its unit. For example:

```
Voltage     = Measurement("V", FloatingPoint(4))
Temperature = Measurement("°C", FloatingPoint(4))
Humidity    = Measurement("%", UnsignedInteger(1, Range(min = 0, max = 100)))
```

The unit is part of the type and is not sent with the value, so a `Measurement` is encoded exactly like its `valueType`. Because the units differ, a `Voltage` cannot be used where a `Temperature` is expected.

The type system does not interpret units. They are plain text, and two units are the same only if their text is the same. Recognising units, different spellings of them, or conversions between them is left to administrative applications.

## Values Binary Representation

Values are sent between devices during runtime. It is what the network is designed for, therefore it is important
to have the most space efficient encoding possible.

The wire form carries only the value — nothing describes the type. Both sides are assumed to hold the same type definition and to walk it in lockstep, the encoder emitting bytes and bits in a fixed order derived from the type and the decoder reading them back by replaying the same walk. Multi-byte numeric primitives are big-endian (as already stated under *Built-in "Primitive" Types*).

### Principles

The encoding is byte-oriented for bulk data and bit-packed for sub-byte fields. Bit state is global to a value — sub-byte writes (union discriminators, `Boolean`s, members of a `Set`) share bytes across struct fields, across union discriminator-and-body, across array/set items, and across aggregate boundaries. There is no byte-alignment forced by any structural boundary; the only forced flushes are the bit byte filling up and a buffer cap (see *Bit-byte buffer cap*) that bounds the encoder/decoder's working state.

### Encoder and Decoder State

Both sides keep:

* a **cursor** — current byte offset into the output or input, and
* an **active bit byte** — either `None`, or a pair (byte position, bits already used, `0..7`).

The state is global to a value — it carries across all fields, items, and aggregate boundaries. Encode and decode terminate when the type walk completes; any bit byte still partially filled at termination is closed in place — its unused slots remain `0`.

### Writing a k-bit Value

Used for union discriminators (`1..8` bits), `Boolean`s, `Set` members, and other sub-byte writes.

If the active bit byte has at least *k* free bits, the *k* bits are written into the next free slots, the most-significant bit of the value into the highest-significance free slot. The used-bit counter is incremented by *k*; when it reaches 8 the byte is finalised and the state returns to `None`. Otherwise, a fresh byte is allocated at the current cursor, the cursor advances by one, and that byte becomes the active bit byte with 0 bits used; the *k* bits are then written into it. For *k* > 8, the value is split into groups from the MSB end and each group is written by this rule.

### Writing Byte-Aligned Data

A byte-aligned value of *n* bytes is written at the current cursor; the cursor advances by *n*. **Byte-aligned writes do not close the active bit byte.** A bit written before and a bit written after such a field may share the same byte — the byte physically sits before the intervening bytes in the stream, but its remaining slots are still open. This is the lever that keeps a `Boolean` sitting between two integers from costing a whole extra byte.

### Bit-byte buffer cap

Because byte-aligned writes do not close the active bit byte, the encoder must hold those bytes behind the open bit byte until it closes (so the bit byte can be emitted at its allocated position before the bytes that follow it in time but after it on the wire). To keep the encoder's working buffer bounded, the bit byte is **force-closed after 32 byte-aligned bytes** have been written while it is open: the active byte is emitted in place with its remaining slots `0`, the 32 buffered bytes flush out behind it, and writing resumes with no active bit byte.

The decoder follows the same rule symmetrically: it counts byte-aligned bytes consumed since the current bit byte was opened and, on the 32nd, treats the bit byte as closed (any unread slots are discarded). The cap is wire-visible, not just an implementation choice — both sides must agree.

The cap costs at most 7 wasted bits per 32 bytes (≈ 2.7 %) and only applies in pathological layouts where a sub-byte write is followed by a long run of byte-aligned writes with no further sub-byte writes. There is no marker; encoder and decoder agree by counting alone, and a desynchronisation between them corrupts the rest of the value unrecoverably — but the wire format already has no recovery story for any other corruption either.

### Per-Type Encoding

**Unit** — zero bytes.

**UnsignedInteger(n)**, **SignedInteger(n)** — *n* bytes, big-endian; two's complement for signed.

**FloatingPoint(n)** — *n* bytes, IEEE 754 (binary32 for *n* = 4, binary64 for *n* = 8), big-endian.

**VariableLengthInteger(maxN)** — 1 to *maxN* bytes, most-significant group first. Each non-final byte has its high bit set to 1 and carries 7 value bits. The final byte carries 8 value bits; it is the final byte either because its high bit is 0 or because *maxN* bytes have already been read/written.

**Single-constructor type** `T { ...fields }` — the fields are encoded in declaration order. Bit state carries across them.

**Multi-constructor type** `T = C₀ | ... | Cₙ₋₁` — a `⌈log₂ n⌉`-bit discriminator is written (via the bit-packing rule) carrying the zero-based index of the selected constructor in declaration order, followed by that constructor's fields. Bit state carries across both. If *n* = 1 the discriminator occupies 0 bits and nothing is written for it.

**Array(T, size = C)** — if *C* admits more than one length, the item count is written first as `VariableLengthInteger(8)`. If *C* admits exactly one length, no count is written — the decoder reads that fixed number of items straight from the type. The count (if any) is followed by that many encodings of *T*, with bit state carrying through the count and across items just as it carries across struct fields.

The count is always written in full and in the same way, whatever the limits in *C* are. Two devices that declare different maximums for the same array therefore still encode it identically (see *Assignability*).

**Set(T)** — *T*'s constructors are all bare identifiers, so *T* has a fixed value space of *K* members. The set is encoded as a *K*-bit run in the bit stream: bit *i* (counted MSB-first from the position at which the set begins) is 1 iff constructor *i*, in declaration order, is a member. No count is written and no padding to a byte boundary is added — the run of *K* bits participates in the surrounding bit state like any other sub-byte write.

**Constraint**, **Type** — no encoding. These are parameter-only types (see *Parameter-Only Types*); they are evaluated and erased by the compiler before any value is encoded, and they cannot appear as a field type in a runtime value. A type can only be sent as text (see *Publishing Types as Text*).

### Incremental Consumption

The encoding above is sequential — byte by byte for byte-aligned data, bit by bit within an active bit byte — and the decoder advances through the input cursor by cursor without ever needing to look ahead beyond the bounded primitive currently being read. Memory consumed by the decoder while traversing a value of type *T* is therefore bounded by `max(largest declared primitive in T, transport frame budget)`, independent of the value's size. A value containing a long `Array` or a long `String` can be processed end-to-end by a consumer with only that bounded working memory, by handling each piece of the value as the decoder produces it.

How a decoder presents these pieces to its caller — events, callbacks, an iterator, push or pull — is an implementation choice, not pinned by the protocol. In particular, runs of consecutive bytes within an `Array` whose element type is a 1-byte primitive (`UnsignedInteger(1)`, `SignedInteger(1)`, `VariableLengthInteger(1)`) are expected to be delivered in batches rather than one element at a time; this is the only practical way to relay bulk byte runs at line rate, but it has no effect on the wire form.

## Type Membership

When a transformation produces a value and delivers it into a typed slot — a cluster member's value, a built-in's parameter, a field of a struct under construction — the implementation must decide whether the value belongs to that slot's type. This section defines that relation.

Membership is a purely value-level decision: given a value *v* and a type *T*, answer yes or no. It does not relate one type to another; whether one type can be used where another is expected is a separate question, answered by *Assignability* below. Each decision is a local walk of the value driven by the shape of the type, structurally analogous to decoding.

### Per-Type Rules

**Unit** — the sole value is a member.

**UnsignedInteger(n, constraint)**, **SignedInteger(n, constraint)**, **VariableLengthInteger(maxN, constraint)** — *v* is a member iff *v* fits the declared size and satisfies `constraint` (evaluated per *Constraint Evaluation* below).

**FloatingPoint(n, constraint)** — *v* is a member iff *v* is a finite binary32 (when *n* = 4) or binary64 (when *n* = 8) value and satisfies `constraint`.

**Single-constructor type** `T { f₁: T₁, ..., fₖ: Tₖ }` — *v* is a member iff *v* is built with *T*'s constructor and every field *fᵢ* is a member of *Tᵢ*.

**Multi-constructor type** `T = C₀ | ... | Cₙ₋₁` — *v* is a member iff the constructor used to build *v* appears among *C₀ … Cₙ₋₁* (matched by name and field signature) and, for that constructor's fields, each field value is a member of its declared field type in *T*. This is the mechanism by which a value of a narrower sum type is admitted into a slot typed by a wider sum type: no cross-type relation is consulted, only the value's shape.

**Array(T, size)** — *v* is a member iff its length satisfies `size` (evaluated as a constraint over a non-negative integer) and every element is a member of *T*.

**Set(T)** — *v* is a member iff every element is a member of *T* (with *T* required to be a sum of bare-identifier constructors) and elements are pairwise distinct.

### Constraint Evaluation

These rules describe membership semantics; an implementation's job is to enforce them, not necessarily to interpret a `Constraint` value at runtime. `Constraint` is parameter-only (see *Parameter-Only Types*), so devices do not receive `Constraint` values and do not interpret them at runtime. For transformations, the compiler proves in advance that every output satisfies its constraints (see *Compiler Obligation*).

A `Constraint` is evaluated against a candidate value by structural recursion:

* `All` — always satisfied.
* `MinInclusive(a)` — satisfied iff `v ≥ a`. `MinExclusive(a)` iff `v > a`. `MaxInclusive(a)` iff `v ≤ a`. `MaxExclusive(a)` iff `v < a`.
* `Range(min, max)` — evaluated as `Intersection(MinInclusive(min), MaxInclusive(max))`.
* `Values(S)` — satisfied iff `v ∈ S`.
* `MultipleOf(m)` — satisfied iff `v mod m = 0`.
* `Union(a, b)` — satisfied iff either sub-constraint is.
* `Intersection(a, b)` — satisfied iff both sub-constraints are.
* `Not(inner)` — satisfied iff `inner` is not.

Any new `Constraint` form added later must come with an evaluation rule, or the membership algorithm cannot accept it.

## Assignability

Before two devices are connected, the admin tool must decide whether the values one side sends may be used by the other. They may if the sending type is **assignable** to the receiving type. This is evaluated only in the admin tool; devices never compare types.

First, all aliases are replaced by what they stand for. A sending type *S* is then assignable to a receiving type *R* iff both are the same instantiation of the same type, except that the constraints of *S* may be narrower than those of *R*. In detail:

* **Same type.** Both are the same built-in type, or both are type definitions with the same name and the same content: the same parameters, constructors and fields, with the same names in the same order. The content matters because two devices may define different types under the same name. Each field type of *S* must be assignable to the corresponding field type of *R*.
* **Same arguments.** The arguments for each parameter must match. Defaults count as if they had been written out.
  * A number or a string must be equal.
  * A `Type` argument of *S* must be assignable to that of *R*.
  * A `Constraint` argument of *R* must admit every value that the one of *S* admits.
* **Same array encoding.** Either both arrays have a fixed length or neither has, since only a variable length is written on the wire.

Constraints are compared by the values they admit, not by how they are written: `Range(min = 0, max = 100)` and `Intersection(MinInclusive(0), MaxInclusive(100))` are the same. Every `Constraint` form describes a set for which this can be decided exactly.

| *S* | *R* | Assignable |
|---|---|---|
| `UnsignedInteger(1, Range(0, 50))` | `UnsignedInteger(1, Range(0, 100))` | Yes |
| `UnsignedInteger(1, Range(0, 100))` | `UnsignedInteger(1, Range(0, 50))` | No, 51 to 100 are not admitted |
| `UnsignedInteger(1, Range(0, 100))` | `UnsignedInteger(1, Intersection(Range(0, 100), Not(Values([50]))))` | No, 50 is not admitted |
| `UnsignedInteger(1)` | `UnsignedInteger(2)` | No, the sizes differ |
| `Measurement("V", Double)` | `Measurement("°C", Double)` | No, the units differ |
| `Array(Byte, MaxInclusive(64))` | `Array(Byte, MaxInclusive(128))` | Yes |
| `Array(Byte, 16)` | `Array(Byte, MaxInclusive(16))` | No, only the second writes a count |

If values travel in both directions, each direction must be assignable. If each side also uses one type for both directions, as in a shared state, the constraints on both sides therefore have to admit the same values.

Where a type is not assignable, a transformation is needed. An administrative application may recognise common cases, such as a differently spelled or convertible unit, and suggest a suitable transformation to the user.

## Transformation Language

Since SCAN does not define devices at all, the transformation language's goal is to make devices compatible, by
being able to join current data and transform them into a proper format for modalities. The textual language,
similar to the type textual language, is only designed for interaction at the administrative interface. Devices
do not parse or understand it; they execute only the compiled bytecode the admin tool produces (see
*Transformation Language Binary Representation*).

The split is deliberate: the textual surface is functional, expressive, and convenient to write; the compiled
form is a small sequential program for a tiny VM that fits on a constrained microcontroller. The compiler
sits in the admin tool — running on a large device with no memory constraints — and absorbs all the complexity of
bridging the two.

### Surface Language

The textual language is a pure functional expression language over typed values. There are no statements, no
mutation, no loops, no user-defined recursion, and no side effects of any kind.

A program is a single function for a whole cluster of virtual modalities, from the current values of its members to
their outputs (see *Virtual Modalities* in `README.md`):

* For each member that can be read, there is a variable in scope which contains the current value of this member. Its type is the `inputType` of the member.
* For each member that can be written, the program defines one expression, whose type is the `outputType` of the member.

Members with the type `Nothing` in one direction are left out there. For example, with the members `a`, `b` and `average`:

```
average = (a + b) / 2
```

The expressions may share helper definitions (named expressions, generic functions over types from the SCAN Type System).

The program does not know which value has changed, nor any earlier values. An output always has a value: there is no result that means
"no change". An output which should stay the same in some case therefore needs a valid value for this case, such as an "off" state.

The language admits:

* Primitive literals and structured-value constructors (struct, union, array, set).
* Named bindings (`let x = expr in expr`).
* Function definitions and applications, generic over types.
* Field projection on structured types (`v.f` for struct fields, `v as C` for union cases).
* Conditionals (`if cond then a else b`) and exhaustive match on union constructors.
* A standard library of array operations (see *Streamability Classification* below).

What it does not admit:

* User-defined recursion. All iteration goes through the standard library.
* Operations with no streamable lowering (see below).
* Side effects or state of any kind — there is no `emit`, no memory between two runs, no I/O, and no input other than the
  current values of the members. The transformation's effect on the world is exactly its outputs.
* Reflection, dynamic dispatch on values, or any computation over types at runtime.

The exact concrete syntax is not yet fixed (TODO), but the semantics described here pin down the design space.

### Incremental Evaluation

Every transformation works, ultimately, by reading its input values step by step (as a decoder advances through each of
them) and writing its outputs step by step (which the encoder serializes as it advances). Expressions name stages of the
dataflow; the compiler fuses them into a sequence of reads and writes. An array may therefore be much larger than the memory of the device.

The values of the members are independent of each other. A program may read them in any order, one after the other or
interleaved. Large values that arrive over the same connection can not be interleaved, unless all but one fit in memory, see
*Virtual Modalities* in `README.md`. Within a single value, it can only read forward, but it may start again from the beginning. The outputs are written one after the other.

An expression that can be evaluated in this way with a bounded amount of memory is called *streamable*.

Every input is a single, finite value. A feed, such as a log, delivers each of its items as a separate value.

### Streamability Classification

The standard library is closed under streamability: every primitive operation has a known step-by-step lowering,
every composition of streamable operations is streamable, and each operation's contribution to the enclosing
frame's size is fixed by its lowering. Operations not in this list are not in the library; programs that attempt
to realise them by composition are rejected at compile time.

* **Pointwise** — one input element produces exactly one output element with no cross-element dependency:
  `map(s, f)`, arithmetic (`+`, `-`, `*`, `/`), comparison (`<`, `==`, ...), boolean (`and`, `or`, `not`), type
  coercions. Lowering: per input element, evaluate `f` and emit one output element. Frame contribution: none.

* **Predicated pointwise** — zero or one output per input: `filter(s, p)`, `takeWhile(s, p)`. Lowering: per input
  element, evaluate the predicate; emit if true. Frame contribution: none.

* **Pairwise** — `zip(s1, s2)`, where the arrays belong to the values of different members. Lowering: read one element of each in turn.
  Frame contribution: none, because each value has its own position. If the arrays belong to the same value, one of them has to be
  small enough to be held in memory.

* **Folded** — consume the whole array, produce one value: `fold(s, f, z)`, `sum(s)`, `count(s)`, `max(s)`,
  `min(s)`, `any(s, p)`, `all(s, p)`. Lowering: maintain an accumulator in the enclosing aggregate's frame;
  update on each input element; at the end of the array the accumulator is the result, ready to be emitted or fed
  downstream. Frame contribution: one slot of the accumulator's type, in the frame of the aggregate being folded.

* **Field projection** — select a sub-tree of a structured value: struct-field access (`v.f`), union case
  selection (`v as C`). Lowering: forward the traversal steps that fall inside the projected sub-tree to the
  consumer; ignore steps outside it. Frame contribution: none — the structural depth tracking is the decoder's
  own.

* **Concatenation** — `concat(s1, s2)`. Lowering: process s1; on s1 end, switch to s2. Frame contribution: a small phase tag per concat node, in the enclosing frame.

* **Bounded windowing** — operations parameterised by a static integer *n*: `take(s, n)`, `drop(s, n)`,
  `chunkBy(s, n)`. Lowering: maintain a counter (`take`, `drop`) or a buffer of *n* elements (`chunkBy`).
  Frame contribution: one counter slot, or *n* element slots, in the enclosing frame.

Operations explicitly excluded because they have no streamable lowering: `reverse`, `sort` over arbitrary input,
last-element extraction without bound, and arbitrary indexing.

**Length of output arrays.** The number of items is written before the items, so it must be known before the first item of an
output array is written. With `map`, `take`, `drop`, `chunkBy` and `zip` it follows from the length of the input arrays. With `filter`,
`takeWhile`, or a `concat` whose second array comes later in the same value, it does not. The result of such an
expression can be folded without restrictions, but to fill an output array, the program must either hold
the whole result in memory, or read the input twice: first to count the items, and then to write them.

A composition of streamable operations is streamable. Its memory cost is computed structurally from the input
types and the expression — see *Working Memory* below.

### Working Memory

The compiler must prove that a program needs only a bounded amount of memory, and must state how much. Restrictions on the order in
which values can be used exist only where the memory would otherwise be unbounded.

An output is written in the order of its own type, but the values it needs may come in a different order. Everything that is read earlier than it is written has to be held
in memory. The compiler accounts for this with one frame for each structural sub-element (a struct, a
union variant, an array / set item) that is currently being read. A frame for sub-type *T* under expression *E* holds:

* **Captures** — scalars (and bounded sub-aggregates) seen earlier in this frame whose value the
  output needs at a later position.
* **Fold accumulators** — slots for any fold operation consuming an array under this frame. They exist only during a run.
* **Discriminator** — for a union's variant frame, the constructor tag.

The frame's size, written `frame(T, E)`, is computed structurally:

```
frame(Primitive, E)     = bytes needed to capture this scalar at this position (0 if not captured)
frame(Struct fs, E)     = sum of capture slots for fields whose value is needed later
                        + max(frame(f.T, E_f) for f ∈ fs)         -- one child active at a time
                        + any fold-accumulator slot for this struct, if folded
frame(Union cs, E)      = 1 byte discriminator
                        + max(frame(c.T, E_c) for c ∈ cs)
frame(Array T', E)      = any fold-accumulator slot for the array, if folded
                        + size of the result, if it has to be held (see "Length of output arrays")
                        + frame(T', E')                            -- one item active at a time
```

`frame(T_in, E)` is evaluated for each member that is read, with *T_in* as its `inputType`. The sum over all members is an upper bound for the whole program. The
compiler may stay below it, because values that are read one after the other can share memory. The bound is a
static property of the types and the expressions alone.

A program can be compiled iff its memory is bounded in this way:

* **Reordering small parts is allowed.** Scalars (or bounded sub-aggregates) may be used at any later position, by adding capture slots to the
  appropriate frames.
* **Large arrays can not be held.** An output array must be filled while the input array is being read, unless it is small enough to be captured. If
  an output needs parts of the same value in a different order, the program has to read this value again.
* **Folds bridge the gap.** A fold over an array produces a bounded value that may be used anywhere after the array has been read.

Otherwise it is rejected at compile time with a precise diagnostic naming the
output position whose dependency is unsatisfiable, the input position whose data would have had to be held,
and which of the rules above was violated.

### Compiler Obligation

The compiler in the admin tool, given the members of a cluster and the program:

* Type-checks the expressions against the `inputType` of each member that is read, and the `outputType` of each member that is written.
* Proves that every output satisfies the constraints of its type, provided that the inputs satisfy theirs. This
  includes that no integer overflow and no division by zero can occur. All `Constraint` forms have to be considered. Where the compiler can not prove
  this, the author has to say what should happen, for example with `clamp(x, 0, 100)`. The VM therefore needs no instruction to reject a value.
* Verifies streamability of every operation on aggregate-typed sub-expressions by per-operation
  classification against the table in *Streamability Classification*.
* Verifies that the memory is bounded (see *Working Memory* above).
* Lowers the expressions into a single sequential bytecode program that reads the inputs by issuing `Read*`
  instructions, in declaration order within each value, and constructs the outputs by issuing `Emit*` instructions.
* Performs liveness analysis on the source program's variables (let-bindings, fold accumulators, captures, union
  discriminators) and lays them out in a flat memory region, sharing slots between variables with disjoint live
  ranges.
* Rejects programs that fail any of the above: not type-correct, a possibly invalid output, an excluded operation, unbounded memory,
  or attempting effects outside the permitted set.

The device-side VM has no notion of the source language. It executes a flat bytecode program that pulls events
from the decoders, manipulates a flat memory region and an operand stack, and pushes events to the encoder —
nothing more.

## Transformation Language Binary Representation

The transformation program is sent to the devices dynamically and can be updated by the user at any time. All devices must support
a VM to run these transformation programs in memory. The point of the binary representation is therefore to enable a very
small VM implementation. Since these programs are "just" statelessly transforming values, efficiency is less important than
fitting small microcontrollers.

The binary representation reuses this type system: a compiled transformation is a value of type `CompiledTransformation`,
encoded under *Values Binary Representation*. The same decoder a device already needs to consume SCAN values consumes its
bytecode. Opcodes and operands bit-pack across instructions; slot descriptors, jump tables, and scalar widths share the
discriminator-and-bit-packing rules of every other union. There is no separate bytecode format to specify — the compiled
program is just a value.

### Virtual Machine Model

The VM runs a single sequential bytecode program against one decoder for each value it reads, and an encoder
draining output events. It exposes the following state, all statically sized (no heap, no allocation at
runtime):

* A **memory** region of typed slots, addressed by a single zero-based slot index. The compiler lays it out by
  liveness analysis on the source program: each source variable, fold accumulator, capture, and discriminator
  becomes a slot, and slots with disjoint live ranges share storage.
* An **operand stack** of 64-bit slots used for expression evaluation. The operand stack persists across
  suspension points, so its peak depth is computed across the whole program.
* One **input event source** for each member that is read, which contains its current value. Each `Read*` instruction names the
  member it reads from, and consumes one event of its decoder. The positions in the different values are independent of each other. If no more input is available
  but the value has not ended, the VM suspends until more input arrives. Where the input comes from is up to the host (see *Virtual Modalities* in `README.md`).
* An **output event sink** the encoder drains. Each `Emit*` instruction produces one output event; if the output
  buffer cannot hold the event, the VM suspends until the encoder makes room.

Execution is sequential. For each run the runtime provides `memoryBytes` of memory, all of it zeroed, and
then runs the bytecode from instruction 0. Control-flow instructions (`Jmp`, `JmpIfZero`,
`JmpTable`) advance the cursor; `Read*` and `Emit*` may suspend the VM to wait for input or output capacity.
The program terminates when the cursor walks off the end of `code`, and the runtime flushes the encoder. Nothing is kept for the next run.

The VM never observes wire bytes — the decoders and the encoder handle bit-packing, VLI encoding, big-endian, etc.,
per *Values Binary Representation*. The RAM needed for the program is `memoryBytes + operandStackSlots × 8 + outputBufferBytes`,
all statically known per program. The host needs additional memory for the decoders and for the values it chooses to keep.

### Top-Level Structure

```
CompiledTransformation {
    memory:     MemoryRequirements,
    layout:     Array(SlotType),
    jumpTables: Array(JumpTable),
    code:       Array(Instruction)
}
```

The arrays state no maximum here because the device sets it: a program is delivered as a byte array whose maximum size the
device declares (see *Virtual Modalities* in `README.md`), and that limits everything inside it.

A device parses `memory` first and decides whether it can accept the program before allocating buffers; only then does it load
the rest. `layout` declares the typed layout of memory. The remaining sections are independent — none cross-references the others
except by zero-based index.

### Memory Requirements

```
MemoryRequirements {
    memoryBytes:       VariableLengthInteger(2),
    operandStackSlots: VariableLengthInteger(1),
    outputBufferBytes: VariableLengthInteger(2)
}
```

* `memoryBytes` — total bytes of the memory region. Equal to the sum of slot sizes declared in `layout`.
  Restated here so the device can decide acceptance from `memory` alone, without parsing the layout.
* `operandStackSlots` — peak operand stack depth in 64-bit slots, taken across all reachable program points
  (including suspension points: when a `Read*` or `Emit*` suspends with *d* slots on the operand stack, those
  *d* slots persist across the suspend).
* `outputBufferBytes` — peak bytes the encoder must absorb between drain opportunities. The encoder is given the
  chance to drain at every `Emit*` boundary, so this is the worst-case wire footprint of one output event plus
  the encoder's bit-packing buffer (≤ 32 bytes from the bit-byte cap).

A device that cannot satisfy these requirements rejects the program at load time and reports the shortfall through
`scan.health`. No instruction has been executed at that point.

### Memory Layout

```
SlotType = SlotI8  | SlotI16 | SlotI32 | SlotI64
        |  SlotU8  | SlotU16 | SlotU32 | SlotU64
        |  SlotF32 | SlotF64
        |  SlotBytes { size: VariableLengthInteger(2) }
```

`layout` is a flat array of slot types in declaration order, byte-packed (no inserted padding). A slot's size follows
its type — 1, 2, 4, or 8 bytes for the integer / float widths and `size` bytes for `SlotBytes`. The sum of slot sizes
is `memoryBytes`.

Slots are addressed by their zero-based index in `layout`. The slot's declared type fixes how `LoadSlot` widens
(sign-extending for signed integer slots, zero-extending for unsigned, no-op for `SlotI64` / `SlotU64` / `SlotF64`)
and how `StoreSlot` narrows (truncating). Float slots permit only float instructions; integer slots permit only
integer instructions. Type mismatch is a compile-time error; devices need not check at runtime.

All slots are zero-initialised for every run.

### Jump Tables

```
JumpTable {
    targets: Array(SignedInteger(2))
}
```

A jump table is a small array of instruction-relative offsets within `code`. The `JmpTable` instruction pops an integer
index off the operand stack and branches to `targets[index]`. The index must be in range; out-of-range indices are a
compile-time error. Tables are referenced by their zero-based index in the program's `jumpTables` array. Multiple
`JmpTable` sites may share the same table when the compiler detects identical dispatch patterns.

### Program Execution

The bytecode is a single sequential program. Execution begins at instruction 0 with `memory` allocated and zeroed. The
cursor advances instruction by instruction; control-flow instructions (`Jmp`, `JmpIfZero`, `JmpTable`) alter it,
and `Read*` / `Emit*` instructions may suspend the VM to wait for input or output capacity.

The program terminates when the cursor walks off the end of `code`. At termination the runtime flushes the
encoder's buffer.

There is no handler dispatch table and no event-position lookup.
The bytecode reads each value by issuing `Read*` instructions in an order consistent with its type; the
decoder advances structurally between them and surfaces only the data the bytecode requests. Symmetrically,
the bytecode constructs each output by issuing `Emit*` instructions in declaration order against its
type; the encoder serializes them per *Values Binary Representation*.

Each output is a separate value with its own encoding, and is sent in a `State` of its own. Outputs are written one after the other: `EmitStart` begins the
output of the given member, and the output ends when its value is structurally complete. If the host does not need an output, it
discards everything the program writes for it.

TODO: The host has to know the `counter` and `writer` of an output before it can send the first byte, and therefore which values it is computed from. The program
does not state this yet.

### Instructions

```
Instruction = ConstI    { value: SignedInteger(8) }
           |  ConstF    { value: FloatingPoint(8) }
           |  Dup | Drop | Swap

           |  LoadSlot   { slot: VariableLengthInteger(2) }
           |  StoreSlot  { slot: VariableLengthInteger(2) }
           |  AddToSlotI { slot: VariableLengthInteger(2) }
           |  AddToSlotF { slot: VariableLengthInteger(2) }

           |  AddI | SubI | MulI | DivI | ModI | NegI
           |  AddF | SubF | MulF | DivF | NegF
           |  And  | Or   | Xor  | Not  | Shl  | Shr  | Sar
           |  EqI  | LtI  | GtI  | LeI  | GeI
           |  EqF  | LtF  | GtF  | LeF  | GeF

           |  Jmp        { offset: SignedInteger(2) }
           |  JmpIfZero  { offset: SignedInteger(2) }
           |  JmpTable   { table:  VariableLengthInteger(1) }

           |  Restart            { input: VariableLengthInteger(1) }
           |  ReadStartField     { input: VariableLengthInteger(1),
                                   index: VariableLengthInteger(2) }
           |  ReadEndField       { input: VariableLengthInteger(1),
                                   index: VariableLengthInteger(2) }
           |  ReadConstructor    { input: VariableLengthInteger(1) }
           |  ReadStartContainer { input: VariableLengthInteger(1),
                                   kind:  ContainerKind }
           |  ReadEndContainer   { input: VariableLengthInteger(1),
                                   kind:  ContainerKind }
           |  ReadStartItem      { input: VariableLengthInteger(1) }
           |  ReadEndItem        { input: VariableLengthInteger(1) }
           |  TryReadItem        { input: VariableLengthInteger(1) }
           |  ReadScalar         { input: VariableLengthInteger(1),
                                   kind:  ScalarType }
           |  ReadChunk          { input: VariableLengthInteger(1),
                                   slot:  VariableLengthInteger(2),
                                   count: VariableLengthInteger(2) }

           |  EmitStart          { output: VariableLengthInteger(1) }
           |  EmitStartField     { index: VariableLengthInteger(2) }
           |  EmitEndField       { index: VariableLengthInteger(2) }
           |  EmitConstructor    { index: VariableLengthInteger(2) }
           |  EmitStartContainer { kind:  ContainerKind }
           |  EmitEndContainer   { kind:  ContainerKind }
           |  EmitStartItem | EmitEndItem
           |  EmitScalar         { kind:  ScalarType }
           |  EmitChunk          { slot:  VariableLengthInteger(2),
                                   count: VariableLengthInteger(2) }

ScalarType = U8 | U16 | U32 | U64
          |  I8 | I16 | I32 | I64
          |  F32 | F64
          |  Vli { maxBytes: VariableLengthInteger(1) }

ContainerKind = ArrayKind | SetKind
```

The instruction set has 61 variants, a 6-bit discriminator that bit-packs with the next sub-byte operand and with
the discriminator of the following instruction. A `Dup` occupies 6 bits on the wire; a `LoadSlot 3` is roughly two bytes
after VLI encoding.

Behaviour by group:

* **Constants and operand stack.** `ConstI` / `ConstF` push a literal. `Dup`, `Drop`, `Swap` are the standard operand-stack
  primitives. The operand stack is untyped 64-bit slots; the instruction's variant determines whether the value is treated as
  integer or float.

* **Slot access.** `LoadSlot { slot }` pushes the value of slot `slot` from memory, widened to 64 bits according to the
  slot's declared type. `StoreSlot` pops one operand and narrows to the slot's declared type. `AddToSlotI` and `AddToSlotF`
  are read-modify-write shortcuts: pop one operand, add to the slot in place. They exist because fold updates are the
  dominant pattern in compiled programs and would otherwise cost three instructions each.

* **Arithmetic, logic, comparison.** Each pops its operands and pushes the result. Integer / float variants must match the
  type of operands the bytecode placed on the stack. Comparisons push 0 or 1 as integer. Bitwise shifts (`Shl`, `Shr`, `Sar`)
  take a 64-bit shift amount masked to its low 6 bits before shifting.

* **Control flow.** `Jmp { offset }` advances the instruction cursor by `offset` (positive forward, negative backward;
  0 is invalid). `JmpIfZero { offset }` pops one integer and jumps if it is zero. `JmpTable { table }` pops one integer
  index and branches by `jumpTables[table].targets[index]`. The program terminates by the cursor walking off the end of
  `code`; there is no explicit terminator instruction.

* **Event input.** The `input` of each instruction is the zero-based position of a member in the `members` of its cluster. A `Read*`
  instruction consumes the next event of the matching kind from the value of this member. If no more input is
  available but the value has not ended, the VM suspends and resumes when more input arrives. For each value, the compiler emits `Read*`
  instructions in a sequence that matches the declaration order of its type, so the decoder and bytecode walk the
  type tree in lockstep.

  `Restart` returns to the beginning of the value, so that the program can read it again. It is not needed before the first read. A program does not have
  to read a value completely.

  Structural reads (`ReadStartField`, `ReadEndField`, `ReadStartContainer`, `ReadEndContainer`,
  `ReadStartItem`, `ReadEndItem`) consume the corresponding boundary event. The indexed forms (`ReadStartField`,
  `ReadEndField`) carry the field index for compile-time alignment with the input type; mismatch is a compile-time error.

  `ReadConstructor` consumes the discriminator event of a multi-constructor type and pushes the discriminator value (a
  zero-based integer index) onto the operand stack — typically followed by `JmpTable` to dispatch on the variant.

  `TryReadItem` is the iteration primitive for arrays and sets. It peeks at the next event: if it is
  `OnStartItem`, the event is consumed and 1 is pushed; if it is `OnEndContainer`, the event is consumed and
  0 is pushed. The bytecode uses `JmpIfZero` to
  exit the loop.

  `ReadScalar { kind }` consumes a `Scalar` event, widens to 64 bits per `kind`, and pushes. `ReadChunk { slot, count }`
  consumes a `Chunk` event of `count` bytes into memory slot `slot`; the slot must be a `SlotBytes` of size at least
  `count`.

* **Event output.** `EmitStart` begins the output of a member, which is given by its zero-based position in the `members` of the cluster. All
  following `Emit*` instructions belong to this output, until the next `EmitStart`. Each of them produces one output event. If the output buffer cannot hold the event, the VM
  suspends and resumes when the encoder has drained enough room. Structural events (`EmitStartField`, `EmitEndField`,
  `EmitConstructor`, `EmitStartContainer`, `EmitEndContainer`, `EmitStartItem`, `EmitEndItem`) carry
  their own descriptor. `EmitScalar { kind }` pops one operand and emits a `Scalar` event of width `kind`. `EmitChunk` emits
  raw bytes from a slot.

### Worked Example

A cluster has the following members:

| Position | Member | `inputType` | `outputType` |
|---|---|---|---|
| 0 | `samples` | `Samples { tag: Byte, values: Array(Double, size = MaxInclusive(100)) }` | `Nothing` |
| 1 | `offset` | `Double` | `Nothing` |
| 2 | `total` | `Nothing` | `Option(Double)` |

The transformation `total = Some(sum(samples.values) + offset)` compiles to:

```
memory:
    memoryBytes:       8
    operandStackSlots: 2
    outputBufferBytes: 16

layout:    [ SlotF64 ]              -- slot 0: running sum

jumpTables: []

code:                                  -- the first operand of each read is the member
    -- Skip the tag field.
    ReadStartField 0, 0
    ReadScalar 0, U8
    Drop
    ReadEndField 0, 0

    -- Enter the values array. The sum is already 0.
    ReadStartField 0, 1
    ReadStartContainer 0, ArrayKind

    -- Add up items until the array ends.
loop:
    TryReadItem 0                      -- 1 if next item, 0 if array ended
    JmpIfZero done
    ReadScalar 0, F64
    AddToSlotF 0                       -- sum += value
    ReadEndItem 0
    Jmp loop

done:
    -- Add the offset, which is the whole value of member 1.
    LoadSlot 0
    ReadScalar 1, F64
    AddF

    -- Emit Some(<total>) for member 2.
    EmitStart 2
    EmitConstructor 1                  -- Some
    EmitStartField 0                   -- value
    EmitScalar F64
    EmitEndField 0
    -- Falls off end → program terminates.
```

The reader-side and writer-side asymmetry of `ReadStartField` / `EmitStartField` (and friends) is intentional: even though
the encoder and decoder both walk their respective types structurally, the bytecode declares its position explicitly so a
mismatch is caught at compile time rather than producing silent wire corruption.

