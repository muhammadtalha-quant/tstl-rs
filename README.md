# Toy Standard Template Library in Rust (tstl-rs)

<!--toc:start-->
- [Toy Standard Template Library in Rust (tstl-rs)](#toy-standard-template-library-in-rust-tstl-rs)
  - [Purpose & Scope](#purpose--scope)
    - [Mental Models & Locality](#mental-models--locality)
  - [Storage & Lifetime Model](#storage--lifetime-model)
  - [Target Crate Subset](#target-crate-subset)
    - [1. Collections & Indexed Structures](#1-collections--indexed-structures)
    - [2. Slice & Iterator Algorithms](#2-slice--iterator-algorithms)
    - [3. Traits, Iterators & Lifecycle Primitives](#3-traits-iterators--lifecycle-primitives)
  - [Concurrency & Thread-Safety](#concurrency--thread-safety)
  - [Rust Pillars in Practice](#rust-pillars-in-practice)
  - [Testing & Benchmarking](#testing--benchmarking)
  - [Companion Reading](#companion-reading)
    - [Why This Reading List Fits](#why-this-reading-list-fits)
  - [Solo Maintainer Policy](#solo-maintainer-policy)
  - [License](#license)
<!--toc:end-->

A multi-phase deep dive into idiomatic Rust, hand-building a practical
subset of standard-library-style collections, iterator adapters, and
slice algorithms to understand their internals, memory layout, and
design trade-offs. Safe Rust is the default; `unsafe` appears only where
safe Rust cannot express the design.

> [!NOTE]
> **Personal Study Laboratory:** `tstl-rs` is an individual project built
> strictly for **educational and self-study purposes**. Rather than trying
> to replicate every corner of `std` or `core`, it implements a practical,
> idiomatic subset of Rust data structures and algorithms.

---

## Purpose & Scope

Industrial standard libraries are engineering marvels, but their source
carries years of stability guarantees, compiler intrinsics,
specialization hooks, and internal module boundaries (`core`, `alloc`,
`std`). That makes them hard to learn from directly.

`tstl-rs` is a personal laboratory that rebuilds a focused subset from
the ground up in plain, readable Rust, so the core ideas stay visible.

### Mental Models & Locality

By building each piece by hand, the project aims to develop intuition for:

- How data sits in memory: cache lines, contiguous buffers, alignment,
  and padding.
- How core algorithmic patterns operate on slices and iterators.
- How to write fast, expressive, idiomatic Rust without hidden
  performance traps or unnecessary `unsafe`.

---

## Storage & Lifetime Model

> [!IMPORTANT]
> **Safe by default, `unsafe` only when necessary:** Every container
> starts as a safe implementation. `unsafe` is allowed only when safe
> Rust cannot express the design, or can only do so with extra cost
> (e.g. an `Option<T>` tag per slot).
>
> **Safe defaults**
> - `Vec`, `Box`, and slice-backed buffers
> - Explicit ownership and borrowing, with index/handle arenas where
>   graphs or linked structures would otherwise fight lifetimes
> - `mem::take` / `mem::replace` / `mem::swap` for moving values out of
>   slots
>
> **Where `unsafe` is justified**
> - Uninitialized spare capacity in `Vec`-style and `RingBuffer`
>   storage (`Box<[MaybeUninit<T>]>`)
> - Moving values in and out of those slots (`ptr::read` / `ptr::write`)
> - Anything else only after a safe version has been tried and the
>   reason it fails is written down
>
> **Rules**
> 1. Crate-wide `#![deny(unsafe_code)]`, with `#[allow(unsafe_code)]`
>    on the few modules that need it.
> 2. Keep each `unsafe` block as small as possible, behind a safe API.
> 3. Every `unsafe` block gets a `// SAFETY:` comment stating the
>    invariant it relies on.
> 4. Test those modules under Miri.
>
> Custom allocators (raw `std::alloc` calls) and hand-rolled lock-free
> primitives stay out of scope. Using `Box<[MaybeUninit<T>]>` keeps
> allocation itself safe.

---

## Target Crate Subset

### 1. Collections & Indexed Structures

Memory access patterns often dominate execution time, so this repository
favors structures with high cache locality:

- **`ArenaList` (index-linked list)**: A linked list built from indices
  or handles into a backing `Vec` instead of pointers. Shows how to get
  stable references, O(1) splicing, and slot reuse without
  `Rc<RefCell<_>>` cycles.
- **`Stack`**: A LIFO wrapper over the contiguous buffer. Shows how a
  restricted API sits on top of a general container.
- **`Queue`**: A FIFO built on the ring buffer for O(1) push and pop at
  opposite ends, avoiding the O(n) shift of a naive `Vec`.
- **`Vec`-style Contiguous Buffer**: The foundational growable array.
  Used for price series, returns, feature vectors, order book depth
  levels, and tick logs. Provides O(1) indexing, amortized O(1) push,
  and cache-friendly sequential scans.
- **`RingBuffer` (`VecDeque`-style)**: Fixed-capacity rolling window for
  streaming market data. Supports efficient rolling-indicator updates
  with no allocation in steady state.
- **`FlatMap` & `FlatSet`**: Sorted contiguous storage with binary
  search. For small and medium sizes, these can outperform tree or
  bucket structures by staying inside L1/L2 cache.
- **`BinaryHeap` (priority queue)**: Backs event-driven simulation,
  matching-engine order queues, timer events, and top-K signal tracking.
- **`FlatHashMap`**: Open-addressed or bucketed hash table for average
  O(1) lookups on symbol metadata, instrument mappings, and factor
  state tables.
- **`FixedArray` (`[T; N]`)**: Fixed-size stack storage for fixed-depth
  order book slices and tick tuples, with zero heap overhead.

### 2. Slice & Iterator Algorithms

Algorithms operate on slices (`&[T]` / `&mut [T]`) and iterator
pipelines, with a focus on data analysis, streaming features, and
cross-sectional modeling:

- **Cross-Sectional Ranking**
  - `sort_by` / `sort_unstable_by`: Order full asset universes by signal
    strength.
  - `select_nth_unstable`: Partition to find percentiles, deciles, and
    medians in linear average time, without a full sort.
  - `partial_sort` (heap- or selection-backed): Pick the top and bottom
    K assets for long/short baskets.
- **Fast Searching & Alignment**
  - `binary_search`, `partition_point`, and range-bound helpers for
    matching timestamps across feeds and locating price levels.
- **Reductions & Transformations**
  - `fold` / `try_fold`, `map`, and dot/inner-product helpers for factor
    weight combinations, portfolio exposures, and covariance matrices.
- **Data Cleansing & Filtering**
  - `partition_in_place`, `dedup` / `dedup_by`, and `retain` for
    removing spikes, filtering outliers, and updating universe filters.

### 3. Traits, Iterators & Lifecycle Primitives

- **Iterators & Traits**: `Iterator`, `DoubleEndedIterator`,
  `ExactSizeIterator`, and `FromIterator`, plus `IntoIterator` for
  owned, `&`, and `&mut` iteration, connecting containers to algorithms.
- **Lifecycle Helpers**: `MaybeUninit`, `mem::replace`, `mem::take`,
  `mem::swap`, and `Drop` semantics for managing uninitialized slots,
  moving state around, and running destructors explicitly.

---

## Concurrency & Thread-Safety

Rust is **not** automatically thread-safe in every design. It is
**data-race-free by default** at compile time. Containers in `tstl-rs`
are single-threaded building blocks, not concurrent primitives.

- **Traits vs. Guarantees:** `Send` (safe to move across threads) and
  `Sync` (safe to share `&T` across threads) are auto-derived from
  fields. Storage built on `Box<[MaybeUninit<T>]>` keeps this
  automatic, so manual `unsafe impl Send/Sync` is out of scope.
- **External Synchronization Only:** When a caller needs cross-thread
  access, wrap the container in `Arc<Mutex<T>>` or `Arc<RwLock<T>>`
  rather than building locks into the data structures.
- **Cycle & Leak Discipline:** Treat `Rc`/`Arc` reference cycles as a
  memory-leak hazard, to be broken with `Weak` or avoided with indices.

---

## Rust Pillars in Practice

Implementing this repository builds competence in the Rust concepts that
matter most:

1. **Ownership, Moves & Borrowing:** Transferring buffers by value and
   using scoped borrows (`&T`, `&mut T`) to prevent aliasing bugs and
   iterator invalidation at compile time.
2. **Allocation Discipline:** Avoiding unexpected heap allocations in hot
   paths via pre-sizing (`with_capacity`), `clear()` reuse, and
   fixed-size buffers.
3. **Zero-Cost Traits & Monomorphization:** Using generics, trait bounds,
   and `#[inline]` deliberately to get static dispatch without dynamic
   overhead or code-bloat surprises.
4. **Contained `unsafe`:** Wrapping the few unavoidable `unsafe` blocks
   behind safe APIs, with documented invariants.

---

## Testing & Benchmarking

- **Correctness:** Unit tests for each container, plus property-based
  tests (e.g. `proptest`) that compare behavior against the matching
  `std` type on random operation sequences.
- **Performance:** `criterion` benchmarks against `std` equivalents to
  see where the toy version wins, loses, and why.
- **Hygiene:** `cargo clippy` and `cargo fmt` on every change, and
  `cargo miri test` on every module that contains `unsafe`.

---

## Companion Reading

This repository pairs with Rust-native systems and algorithms
references:

- **The Rustonomicon**: for `MaybeUninit`, aliasing, and drop-safety
  rules. Read it before writing any `unsafe` module.
- **Rust for Rustaceans** by Jon Gjengset: idiomatic API design,
  traits, lifetimes, and memory/ergonomics trade-offs.
- **Algorithms, 4th Edition** by Robert Sedgewick and Kevin Wayne (or
  **CLRS** for asymptotic proofs): language-neutral data structure
  invariants and complexity analysis, translated into Rust.

### Why This Reading List Fits

- **Language-Native Depth:** Covers ownership, borrowing, and `unsafe`
  invariants directly rather than translating C++ pointer idioms.
- **Theoretical Rigor:** Keeps Big-O analysis, recurrences, and
  correctness proofs separate from implementation details.
- **Direct Parallels:** Read the invariants first, then implement the
  trait-backed containers and slice algorithms here to build durable
  mental models.

---

## Solo Maintainer Policy

> [!IMPORTANT]
> **No Contributions Needed:** This repository is an individual,
> personal learning project created solely for study and educational
> practice. External pull requests, issues, and feature contributions
> are **not** needed or accepted.

---

## License

This project is open-source and available under the [MIT License](LICENSE).