# Basics

So I learned C-Sharp bluntly back in around 2006 after switching from VB.NET.

Not sure if that is accurate. But I'm picking up here at the end of 2026 because
I decided to write my first mobile game in Unity. So I'm placing notes here
as I level up.

## `readonly` Keyword

When you put `readonly` on a **field** (like `private readonly int[] _counts;`), it locks the **reference** in that field—not the contents of the array object it points to.

* **What IS locked:** After the constructor finishes, you can never reassign `_counts = new int[...];` or `_counts = null;`.
* **What is NOT locked:** The array itself is still a mutable object on the heap. So `this[CandyColor color]` can still execute `_counts[(int)color] = value;` (and callers outside the class can mutate it through your indexer or public API).

Think of it like a `const` pointer/reference slot:

* `readonly` field = "this slot always points to this same array allocation."
* Array elements = "the slots *inside* that allocation can still change."

If you want to prevent outside callers from writing to counts, restrict the **indexer** (e.g., `set => ...` as `private` or `internal`, or expose a read-only getter/method).

---

## `sealed` Keyword

`sealed` on a C# class means **no other class can inherit from it** (`public sealed class CandyAry` cannot be a base class).

* **Why use it:** Prevents accidental subclassing, signals that the class wasn't designed for extension hooks, and can let the JIT/runtime devirtualize certain calls.
* **Is it like Go's `internal`?** **No.** Go doesn't have class inheritance, so it has no exact equivalent to `sealed`.
* Go's `internal` package rule is about **visibility/import boundaries** (which packages can import it).
* In C#, the closer equivalents to Go's visibility scoping are **access modifiers** like `internal` (same assembly/DLL) or `private` (same type).

---

### Quick Side-by-Side

| Concept | C# | Go |
| --- | --- | --- |
| Prevent inheritance | `sealed` class | *(N/A — no inheritance)* |
| Same-module/assembly visibility | `internal` | `internal/` directory convention |
| Lock field reference (not array contents) | `readonly` field | *(No direct equivalent; slice headers can still be reassigned unless wrapped)* |

**Almost—the first half is right, and the second half is a common C# gotcha.**

* **`private set`:** Correct. Only code inside `CandyAry` can write through that setter.
* **`internal set`:** **Not quite.** In C#, `internal` scopes access to the **same assembly** (`.dll` / `.asmdef`), **not** the same namespace.
* Another class in the *same namespace* inside a **different** `.asmdef` (for example, `TheBiggestByte.Tests.EditMode` referencing `TheBiggestByte.Simulation`) **cannot** access an `internal set`.
* Another class in a *different namespace* inside the **same** `.asmdef` (for example, `TheBiggestByte.Simulation` internals) **can** access an `internal set`.

### If You Want Tests to Use It

If you only want `CandyAry` to be writable by `TheBiggestByte.Simulation` and your test assembly (`TheBiggestByte.Tests.EditMode`), you have two clean options:

1. **Keep `private set`** (or a `private` helper) and expose an explicit method like `Increment(CandyColor color)` or `SetCount(...)` if you want to constrain mutations.
2. **Use `InternalsVisibleTo`** on `TheBiggestByte.Simulation` (via assembly attributes or the `.asmdef` Inspector's **Assembly Reference / Internals Visible To** settings) so `TheBiggestByte.Tests.EditMode` can call `internal` members without opening them to unrelated assemblies.

## Arrays

In C#, **array index types** depend on the array shape and the C# / runtime API you’re using:

### 1. Standard Integer Types (`int`, `long`)

* **`int` (default):** Standard array indexing (`arr[i]`) and multidimensional rectangular array indexing (`grid[row, col]`) use `int`.
* **`long`:** Used by APIs for very large arrays (for example `Array.GetLongLength`, `Array.GetValue(params long[])`, or `Array.SetValue(object, params long[])`), rather than `arr[longIndex]` syntax.
* **Unsigned / smaller ints (`uint`, `short`, `byte`):** Implicitly convert to `int` when indexing, so you can pass them to `arr[i]`, though the indexer itself is `int`.

### 2. `System.Index` and the From-End Operator (`^`, C# 8.0+)

* `Index` represents an index either from the start (`0`, `1`, …) or from the end (`^1` is the last element, `^2` is second-to-last).
* Works on **1D arrays** (`T[]`), `Span<T>`, `ReadOnlySpan<T>`, and `ArraySegment<T>` (e.g., `var last = items[^1];`).
* **Limitation:** Does **not** work on multidimensional arrays like `T[,]` (so in a `CandyColor[,]` grid you still use `int` row/column indices).

### 3. `System.Range` and `..` (Slicing, C# 8.0+)

* Not a single-element index, but pairs with `Index` to slice 1D arrays (`items[1..4]`, `items[^2..]`) into a new array.

### 4. Custom Indexers (Non-Array Types)

* Built-in CLR arrays can’t have custom indexers, but classes/structs can define `this[...]` with other types—such as an enum, tuple, or a value struct like `GridCoord` (`board[coord]`)—while delegating internally to `int` array indices.

### Practical Note for Your Current Setup

* In **C# 9.0** (Unity 6.7), `Index` / `^` exist in the language, so `int` remains the most straightforward choice for `MatchBoard`—especially since `_cells` is a `CandyColor[,]`.
* If you ever want bounds-checked or 1D-friendly access on a `T[]`, `Span<T>` / `Index` works cleanly; if you want coordinate-based ergonomics on `MatchBoard`, keep `this[int row, int column]` and optionally add an overload `this[GridCoord coord]`.

## Enum

In C#, you **cannot** directly constrain a built-in array’s type or indexer to an `enum` (e.g., `CandyColor[CandyColor]` isn't valid syntax). Instead, you enforce the enum constraint at the **boundary**—by wrapping the array in a type that exposes an enum indexer, validating values, or indexing by enum count.

### 1. Enum-Indexed Wrapper / Custom Indexer (Best Fit for Your Code)

If you want callers to index using an enum (for example, counts per `CandyColor`), wrap a `T[]` inside a small struct or class:

```csharp
using System;

namespace TheBiggestByte.Simulation
{
    public sealed class CandyColorCounts
    {
        private readonly int[] _counts;

        public CandyColorCounts()
        {
            var values = Enum.GetValues(typeof(CandyColor));
            _counts = new int[values.Length];
        }

        public int this[CandyColor color]
        {
            get => _counts[(int)color];
            set => _counts[(int)color] = value;
        }
    }
}

```

* **Caveat:** If your enum has explicit gaps, negative numbers, or a sentinel like `None = 0` that you don't want stored, map through a helper or `switch` instead of raw `(int)color`.

### 2. Guarding Element Values in a `CandyColor[,]` Board

If your question is about *limiting what values can be stored* inside `MatchBoard`'s `_cells` array rather than the index type:

* Keep `_cells` `private` so external code can't assign arbitrary casts like `(CandyColor)999`.
* Validate inside `this[int row, int column]` (or `TrySet`):

```csharp
private static bool IsValidColor(CandyColor color) =>
    Enum.IsDefined(typeof(CandyColor), color);

```

* Note that `default(CandyColor)` (`0` / `None`) will still exist in newly allocated arrays, so handle `None` explicitly in your simulation rules.

### 3. Dictionary / Read-Only Lookup (When Enum Values Are Sparse)

If your enum isn't a dense `0..N-1` range, a `Dictionary<CandyColor, T>` or `IReadOnlyDictionary<CandyColor, T>` avoids oversized arrays—at the cost of hashing and allocation compared to a flat array.

### 4. Generic Constraint Note (For Helper Methods)

If you write generic helpers, you can constrain a *type parameter* to an enum with `where TEnum : struct, Enum` (in C# 7.3+ / Unity 6.7), though that still doesn't turn an array into an enum-indexed collection.
