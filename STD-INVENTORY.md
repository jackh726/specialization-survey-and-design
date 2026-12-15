# Specialization in the Rust standard library

**Performance accounts for 68 of 72 specialization families.** The other four [customize output](#opt-in-behavior--different-but-not-required-2),
[keep `Zip` safe to debug](#correctness--the-right-answer-differs-by-type-1) or
[work around a missing bound](#workaround--faking-a-feature-the-language-lacks-1).
None primarily serves pseudo-inheritance or richer-libs.

This companion to [USE-CASE-INDEX.md](USE-CASE-INDEX.md) covers `core`, `alloc` and `std`
at [`c7fe5e9d1eb0`](https://github.com/rust-lang/rust/tree/c7fe5e9d1eb0ef8cc033961956d60f8e2e91e741/library)
(`656197c8c2b~1`). Each row links to [one family of overlapping impls](if-impls-rewrites/README.md)
and its source locations. All use `min_specialization` with `default fn` and same-crate overrides.

- **Overlap** identifies what selects the override. `Sized` counts as a trait.
  An array `[T; N]` with arbitrary `N` counts as a concrete type.
- **Lifetimes** are [`limiting`](#overlap-and-lifetimes) when excluding lifetime-dependent
  impls could narrow coverage and `irrelevant` otherwise. No use requires distinguishing lifetimes.
- **Flags** mark [`non-local`](#when-calls-must-agree) uses that rely on state from earlier calls
  and `pseudo-reflection` helpers that test type identity.

## Performance — same result, faster (68)

[Cloning](#cloning-and-filling) · [Repeated elements](#repeated-elements) ·
[Collections](#extending-and-collecting) · [Comparisons](#equality-ordering-and-search) ·
[Sorting](#sorting) · [Iterators](#iterator-adapters-and-ranges) ·
[`Sized`](#forwarding-with-sized) · [Strings](#strings-and-formatting) · [I/O](#io)

Fast paths preserve the intended result. Allocation, capacity and calls to user code can still vary.

### Cloning and filling

All these families use `TrivialClone`, which guarantees that a bitwise copy has the same
effect as cloning.

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`SpecArrayClone`](if-impls-rewrites/specarrayclone-for-t.md) | trait | limiting | | Copies the array with one `ptr::read`. |
| [`CopySpec`](if-impls-rewrites/copyspec-for-t.md) | trait | limiting | | Copies a value or slice into uninitialized storage without a cleanup guard. |
| [`CloneFromSpec`](if-impls-rewrites/clonefromspec-for-t.md) | trait | limiting | | Replaces per-element `clone_from` calls with a slice copy. |
| [`SpecFill` for `[T]`](if-impls-rewrites/specfill-for-t.md) | trait, concrete type | limiting | | Copies the value into each slot. Integers with repeating bytes can use `write_bytes`. |
| [`SpecFill` for `[MaybeUninit<T>]`](if-impls-rewrites/specfill-for-maybeuninit.md) | trait | limiting | | Fills uninitialized slots without tracking partial progress. |
| [`ConvertVec`](if-impls-rewrites/convertvec-for-t.md) | trait | limiting | | `to_vec_in` copies the slice into a new vector. |
| [`SpecCloneIntoVec`](if-impls-rewrites/speccloneintovec-for-t.md) | trait | limiting | | Clears the target vector and refills it with `extend_from_slice`. |
| [`ExtendFromWithinSpec` for `Vec`](if-impls-rewrites/extendfromwithinspec-for-vec.md) | trait | limiting | | Copies a range into spare capacity. |
| [`SpecExtendFromWithin` for `VecDeque`](if-impls-rewrites/specextendfromwithin-for-vecdeque.md) | trait | limiting | | Copies a range to either end, handling wraparound. |
| [`RcFromSlice`](if-impls-rewrites/rcfromslice-for-rc.md) | trait | limiting | | Copies directly into the `Rc<[T]>` allocation. |
| [`ArcFromSlice`](if-impls-rewrites/arcfromslice-for-arc.md) | trait | limiting | | Copies directly into the `Arc<[T]>` allocation. |

### Repeated elements

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`SpecFromElem`](if-impls-rewrites/specfromelem-for-t.md) | trait, concrete type | irrelevant | | `vec![elem; n]` uses `IsZero` for zeroed allocation, byte fills for `u8` and `i8`, and a length update for `()`. |
| [`IsZero` for `[T; N]`](if-impls-rewrites/iszero-for-t-n.md) | trait | irrelevant | | The default recognizes empty arrays. `T: IsZero` adds short arrays and arrays of zero-sized elements. |

### Extending and collecting

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`SpecExtend` in `default_extend`](if-impls-rewrites/specextend-for-extendt.md) | trait | limiting | | With an exact `TrustedLen` size hint, reserves once and calls `extend_one_unchecked`. |
| [`SpecExtend` for `Vec`](if-impls-rewrites/specextend-for-vec.md) | trait, concrete type | limiting | | Reserves once for `TrustedLen`. Moves `vec::IntoIter` items or copies `TrivialClone` slice items in bulk. |
| [`SpecExtend` for `VecDeque`](if-impls-rewrites/specextend-for-vecdeque.md) | trait, concrete type | limiting | | Reserves once for `TrustedLen`. Copies `vec::IntoIter` or `slice::Iter` data across the wrap point. |
| [`SpecExtendFront` for `VecDeque`](if-impls-rewrites/specextendfront-for-vecdeque.md) | concrete type | irrelevant | | Prepends in bulk from vector iterators, copied slice iterators, deque drains and their reversed forms. |
| [`SpecExtend` for `LinkedList`](if-impls-rewrites/specextend-for-linkedlist.md) | concrete type | irrelevant | | Splices in another list with `append`, reusing its nodes. |
| [`SpecFromIter` for `Vec`](if-impls-rewrites/specfromiter-for-vec.md) | trait, concrete type | irrelevant | | Can reuse the `vec::IntoIter` allocation or collect a compatible `InPlaceCollect` pipeline into its source buffer. |
| [`SpecFromIterNested` for `Vec`](if-impls-rewrites/specfromiternested-for-vec.md) | trait | limiting | | Uses the exact size hint from `TrustedLen` to allocate once. |
| [`SpecInPlaceCollect`](if-impls-rewrites/specinplacecollect-for-i.md) | trait | limiting | | `TrustedRandomAccessNoCoerce` enables indexed writes into the source buffer. |
| [`SpecFromIter` for `VecDeque`](if-impls-rewrites/specfromiter-for-vecdeque.md) | concrete type | irrelevant | | Reuses the buffer from `vec::IntoIter` or `vec_deque::IntoIter`. |
| [`ToRcSlice`](if-impls-rewrites/torcslice-for-i.md) | trait | limiting | | `TrustedLen` lets `collect` fill `Rc<[T]>` without a temporary `Vec`. |
| [`ToArcSlice`](if-impls-rewrites/toarcslice-for-i.md) | trait | limiting | | `TrustedLen` lets `collect` fill `Arc<[T]>` without a temporary `Vec`. |

### Equality, ordering and search

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`SpecArrayEq`](if-impls-rewrites/specarrayeq-for-t.md) | trait | irrelevant | | `BytewiseEq` enables `raw_eq` on the whole array. |
| [`SlicePartialEq`](if-impls-rewrites/slicepartialeq-for-a.md) | trait | irrelevant | | `BytewiseEq` enables `compare_bytes` on equal-length slices. |
| [`SlicePartialOrd`](if-impls-rewrites/slicepartialord-for-a.md) | trait | limiting | | Delegates to `SliceOrd` for the subset of `Ord` covered by `AlwaysApplicableOrd`. |
| [`SliceOrd`](if-impls-rewrites/sliceord-for-a.md) | trait | irrelevant | | For `UnsignedBytewiseOrd`, compares the common prefix as bytes and breaks ties by length. |
| [`SliceChain`](if-impls-rewrites/slicechain-for-a.md) | trait | irrelevant | | For `UnsignedBytewiseOrd`, derives `<`, `<=`, `>` and `>=` from a single comparison. |
| [`SliceContains`](if-impls-rewrites/slicecontains-for-t.md) | concrete type | irrelevant | | Uses `memchr` for `u8` and `i8`, chunked scans for wider integers, floats and `char`. |
| [`RcEqIdent`](if-impls-rewrites/rceqident-for-rc.md) | trait | limiting | | [`MarkerEq`](if-impls-rewrites/WORKAROUNDS.md#marker-eq) exposes `Eq`, so `Rc::ptr_eq` can short-circuit equality. |
| [`ArcEqIdent`](if-impls-rewrites/arceqident-for-arc.md) | trait | limiting | | `MarkerEq` enables the same `Arc::ptr_eq` shortcut. `PartialEq` alone allows `x != x`. |
| [`SpecIterEq`](if-impls-rewrites/specitereq-for-a.md) | trait | limiting | | Two `TrustedLen` inputs with provably different lengths compare unequal immediately. |

### Sorting

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`IsFreeze`](if-impls-rewrites/isfreeze-for-t.md) | trait | limiting | | Stable quicksort uses `FreezeMarker` to check whether comparisons can mutate elements. |
| [`StableSmallSortTypeImpl`](if-impls-rewrites/stablesmallsorttypeimpl-for-t.md) | trait | limiting | | `FreezeMarker` enables a scratch-buffer sort with a higher cutoff than insertion sort. |
| [`UnstableSmallSortTypeImpl`](if-impls-rewrites/unstablesmallsorttypeimpl-for-t.md) | trait | limiting | | For `FreezeMarker` types, delegates the algorithm and cutoff to the helper below. |
| [`UnstableSmallSortFreezeTypeImpl`](if-impls-rewrites/unstablesmallsortfreezetypeimpl-for-t.md) | trait | limiting | | For `FreezeMarker` types with `CopyMarker`, uses a sorting network if swaps are cheap and scratch space fits. |

### Iterator adapters and ranges

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`FuseImpl`](if-impls-rewrites/fuseimpl-for-fuse.md) | trait | limiting | | Keeps the inner `FusedIterator` after exhaustion. |
| [`Iterator` for `FlattenCompat`](if-impls-rewrites/iterator-for-flattencompat.md) | trait | irrelevant | non-local | `OneShot` inner iterators yield at most one item, so `next` can ignore saved inner iterators. |
| [`DoubleEndedIterator` for `FlattenCompat`](if-impls-rewrites/doubleendediterator-for-flattencompat.md) | trait | irrelevant | non-local | Applies the `OneShot` shortcut to backward iteration and reverse folds. |
| [`ConstSizeIntoIterator`](if-impls-rewrites/constsizeintoiterator-for-t.md) | concrete type | irrelevant | | Arrays and array references supply `N` for a tighter `Flatten::size_hint`. |
| [`SpecAssumeCount`](if-impls-rewrites/specassumecount-for-i.md) | trait | limiting | | `Filter::count` tells the optimizer the `TrustedLen` upper bound still holds. |
| [`SpecNextChunk` in `array`](if-impls-rewrites/specnextchunk-array-for-i.md) | trait | limiting | | `TrustedLen` gives the number of slots to fill, even for a partial chunk. |
| [`SpecNextChunk` in `Copied`](if-impls-rewrites/specnextchunk-copied-for-i.md) | concrete type | irrelevant | | Copies consecutive `slice::Iter` elements into an array in bulk. |
| [`SpecFold` for `ArrayChunks`](if-impls-rewrites/specfold-for-arraychunks.md) | trait | limiting | | `TrustedRandomAccessNoCoerce` lets `fold` index complete chunks and skip the remainder. |
| [`SpecFold` for `Zip`](if-impls-rewrites/specfold-for-zip.md) | trait | limiting | | Two `TrustedLen` inputs let `fold` read pairs without checking each `Option`. |
| [`ZipImpl`](if-impls-rewrites/zipimpl-for-zip.md) | trait | limiting | non-local | `TrustedRandomAccessNoCoerce` enables indexed folds. `TrustedRandomAccess` adds indexed iteration in both directions. |
| [`SpecTake`](if-impls-rewrites/spectake-for-take.md) | trait | irrelevant | | `TrustedRandomAccess` lets `fold` and `for_each` index up to `min(limit, len)`. |
| [`RangeIteratorImpl`](if-impls-rewrites/rangeiteratorimpl-for-ops-range.md) | trait | irrelevant | | `TrustedStep` allows unchecked steps within a half-open range. |
| [`RangeInclusiveIteratorImpl`](if-impls-rewrites/rangeinclusiveiteratorimpl-for-ops-rangeinclusive.md) | trait | irrelevant | | `TrustedStep` allows unchecked steps up to the final item, handled separately. |
| [`SpecRangeSetup`](if-impls-rewrites/specrangesetup-for-t.md) | concrete type | irrelevant | non-local | For supported unsigned ranges, `StepBy::new` stores the yield count in `end`. |
| [`StepByImpl`](if-impls-rewrites/stepbyimpl-for-stepby.md) | concrete type | irrelevant | non-local | Uses the count to avoid overflow checks when stepping forward. |
| [`StepByBackImpl`](if-impls-rewrites/stepbybackimpl-for-stepby.md) | concrete type | irrelevant | non-local | Uses the count when stepping backward on `ExactSizeIterator` ranges. |

### Forwarding with `Sized`

These overrides add `Sized` to a `?Sized` iterator or writer.

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`SpecAdvanceBy`](if-impls-rewrites/specadvanceby-for-i.md) | trait | irrelevant | | `advance_by` uses `try_fold`. |
| [`IteratorRefSpec`](if-impls-rewrites/iteratorrefspec-for-mut-i.md) | trait | irrelevant | | Folds on `&mut I` use `I::try_fold`. |
| [`DoubleEndedIteratorRefSpec`](if-impls-rewrites/doubleendediteratorrefspec-for-mut-i.md) | trait | irrelevant | | Reverse folds on `&mut I` use `I::try_rfold`. |
| [`BoxIter`](if-impls-rewrites/boxiter-for-box.md) | trait | irrelevant | | `Box<I>` moves out the iterator and calls `I::last`. |
| [`SpecWriteFmt`](if-impls-rewrites/specwritefmt-for-mut-w.md) | trait | irrelevant | | `write_fmt` passes the writer directly to `fmt::write`, saving one indirection. |

### Strings and formatting

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`SpecToString`](if-impls-rewrites/spectostring-for-t.md) | concrete type | irrelevant | | Formats integers directly, copies string bytes and passes `fmt::Arguments` to `format`. |
| [`SpecExtendStr`](if-impls-rewrites/specextendstr-for-t.md) | concrete type | irrelevant | | Reserves once for a slice or array of `&str`. |
| [`SpecNewImpl`](if-impls-rewrites/specnewimpl-for-t.md) | concrete type | irrelevant | | `CString::new` reserves space for the NUL terminator when copying byte slices or `&str`. |
| [`SpecPushTo`](if-impls-rewrites/specpushto-for-t.md) | concrete type | irrelevant | | `OsString::push` appends `str` and `String` as known UTF-8. |
| [`SpecToOsString`](if-impls-rewrites/spectoosstring-for-t.md) | concrete type | irrelevant | | `OsString::from` preserves known UTF-8 for `str` and `String`. |

### I/O

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`SpecReadByte`](if-impls-rewrites/specreadbyte-for-r.md) | concrete type | irrelevant | | `Read::bytes` reads directly from a `BufReader` or `StdinLock` buffer. |
| [`SizeHint`](if-impls-rewrites/sizehint-for-t.md) | concrete type | irrelevant | | Known readers give `Read::bytes` tighter bounds. `Chain` combines them and `Take` caps them. |
| [`BufferedReaderSpec`](if-impls-rewrites/bufferedreaderspec-for-t.md) | concrete type | irrelevant | | `io::copy` writes directly from a byte slice, `VecDeque<u8>` or `BufReader` buffer. |
| [`BufferedWriterSpec`](if-impls-rewrites/bufferedwriterspec-for-w.md) | concrete type | irrelevant | | `io::copy` reuses a `BufWriter` buffer or calls `read_to_end` for `Vec<u8>`. |
| [`SpecCopy`](if-impls-rewrites/speccopy-for-copier.md) | trait | irrelevant | | On Linux, `CopyRead` and `CopyWrite` let `io::copy` try kernel offload first. |

Private [`CopyRead` and `CopyWrite`](if-impls-rewrites/WORKAROUNDS.md#kernel-copy-std-owned-only)
restrict offload to standard-library types so it cannot bypass custom I/O methods.

## Opt-in behavior — different, but not required (2)

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`IsSetVal`](if-impls-rewrites/issetval-for-v.md) | concrete type | irrelevant | pseudo-reflection | `SetValZST` selects `BTreeSet` over `BTreeMap` in range panic messages without requiring `'static`. |
| [`IsUnit`](if-impls-rewrites/isunit-for-t.md) | concrete type | irrelevant | pseudo-reflection | `Pointer::fmt` prints the address alone for `()` metadata and includes the metadata otherwise. |

## Correctness — the right answer differs by type (1)

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`ZipFmt`](if-impls-rewrites/zipfmt-for-zip.md) | trait | limiting | non-local | With two `TrustedRandomAccessNoCoerce` inputs, `Debug` omits both iterators. Formatting them after unchecked access can be unsafe. |

## Workaround — faking a feature the language lacks (1)

| Family | Overlap | Lifetimes | Flags | Note |
|---|---|---|---|---|
| [`SpecTrustedRandomAccess`](if-impls-rewrites/spectrustedrandomaccess-for-i.md) | trait | limiting | | Lets `I: Iterator` callers reach `__iterator_get_unchecked` through a `TrustedRandomAccessNoCoerce` override. The default panics. |

## When calls must agree

- **[`StepBy`](USE-CASES.md#stepby-soundness-from-consistent-specialization)** rewrites `Range::end`.
  For `(2u32..10).step_by(3)`, setup stores `3` for the three items `2`, `5`, `8`.
  Treating `3` as the range endpoint would lose `5` and `8`.
- **`FlattenCompat`** can save an unconsumed item during `advance_by(0)` or
  `advance_back_by(0)`. The `OneShot` methods ignore that state, so both zero-step
  calls need overrides (`core/iter/adapters/flatten.rs:836–847`).
- **`Zip`** tracks its own indices after unchecked access. Subsequent calls must respect
  that state, including `Debug`. The default `ZipImpl::get_unchecked` is `unreachable!`
  (`core/iter/adapters/zip.rs:236–241, 506–514, 533–550`).
- **`io::copy`** checks `buffer_size` and calls `copy_to` in the same function.
  If the reader reports enough space to select that path, `copy_to` must use its
  override. The default is `unreachable!` (`std/io/copy.rs:82–113`).

## Overlap and lifetimes

All 34 families where [lifetimes limit coverage](USE-CASES.md#core-axes) specialize
on a trait. The trait’s contract explains why other families avoid this restriction.

| Overlap | Limiting | Irrelevant | Total |
|---|---:|---:|---:|
| Trait only | 31 | 16 | 47 |
| Concrete type only | 0 | 20 | 20 |
| Both | 3 | 2 | 5 |
| **Total** | **34** | **38** | **72** |

For example, `SpecTake` uses `TrustedRandomAccess`, which requires subtypes and
supertypes to implement it too. `ArrayChunks` uses `TrustedRandomAccessNoCoerce`,
which relaxes that rule. That lets array and vector `IntoIter` types qualify through
[`NonDrop`](if-impls-rewrites/WORKAROUNDS.md#non-drop), whose `T: Copy` bound can
hold for only some lifetimes.
