# A modern look at specialization

## History and relevant links

| when | what |
|---|---|
| 2015-16 | [RFC 1210] merged, [tracking issue #31844][31844] |
| Feb 2017 | aturon, [*Specialization, coherence, and API evolution*][aturon-2017] |
| Feb 2018 | nikomatsakis, [*Maximally minimal specialization*][mms], [#48538] |
| Apr 2018 | aturon, [*Sound and ergonomic specialization*][aturon-2018] |
| 2020 | [PR #68970][68970], `min_specialization` |
| Apr 2025 | [Specialization implemented in next-solver][140306] |
| Jul 2025 | [`try_as_dyn` tracking issue][144361] |
| Dec 2025 | [`try_as_dyn` and `try_as_dyn_mut` land unstable][150033] |
| Mar 2026 | lcnr [*On always-applicable trait impls*][lcnr-2026] |
| May 2026 | [project goal] |
| Jul 2026 | [oli experiments with replaced std specialization with `try_as_dyn`][`dont-specialize-and-ship`] |
| Jul 2026 | [use-case survey published][use-case-survey] |
| Aug 2026 | [Issue triage published][issue-triage] |


## RFC 1210, *impl specialization*

RFC 1210 proposed the following design:

### Opt-in overriding with `default fn` and `default type`

Traits must opt-in to specialization with `default` on either an associated fn or type.

```rust
trait Example {
    type Output;
    fn generate(self) -> Self::Output;
}

impl<T> Example for T {
    default type Output = Box<T>;
    default fn generate(self) -> Box<T> { Box::new(self) }
}

impl Example for bool {
    type Output = bool;
    fn generate(self) -> bool { self }
}
```

This is primarly because the following can't compile with specialization on associated types:

```rust
fn trouble<T>(t: T) -> Box<T> {
    Example::generate(t)
}
```

### Overlapping impls via the subset rule

Impl specialization doesn't allow *any* impl to override another; rather, the specializing impl must applicable in a strict subset of cases:

```rust
trait TraitA {}
trait TraitB where Self: TraitA {}
trait TraitC {}
impl TraitA for () {}

trait Specializing {}

// Base impl
impl<T: TraitA> Specializing for T {}

// ---

// OK: All types that impl `TraitB` also impl `TraitA` (but not vice-versa)
impl<T: TraitB> Specializing for T {}

// ERROR: Some type may impl both `TraitA` and `TraitC`; we wouldn't know which impl to use
impl<T: TraitC> Specializing for T {}

// OK: `(): TraitA` holds, so could always pick the base case
impl Specializing for () {}
```

### "Abstract base classes" with `default impl`

Today you can write the following, which provides a "default" body for `size_hint`:

```rust
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;

    fn size_hint(&self) -> (usize, Option<usize>) {
        (0, None)
    }
}
```

Under RFC 1210, this is sugar for:

```rust
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
    fn size_hint(&self) -> (usize, Option<usize>);
}

default impl<T> Iterator for T {
    fn size_hint(&self) -> (usize, Option<usize>) {
        (0, None)
    }
    // ...
}
```

However, this *also* means that you could write the default bodies for some other impl header:

```rust
default impl<T: TrustedLen> Iterator for T {
    fn size_hint(&self) -> (usize, Option<usize>) {
        (0, Some(self.trusted_len()))
    }
    // ...
}
```

These impls aren't selectable on their own, but their items can be used if an ordinary impl doesn't supply them.

## Lifetime dependent impls

Lifetime constraints can be tricky. For example, looking at the `PartialEq` impl of `Vec` and `Box`:

```rust
impl<T: PartialEq<U>, U> PartialEq<Vec<U>> for Vec<T> {}   // Two parameters, can be different lifetiems
impl<T: PartialEq> PartialEq for Box<T> {}                 // One parameter, must be the same lifetime
```

This results in a difference in what can be proven:

- `Vec<&'a u32>: PartialEq<Vec<&'b u32>>`: holds for any two lifetimes
- `Box<&'a u32>: PartialEq<Box<&'b u32>>`: holds only when `'a` and `'b` are equal

Specialization relies on knowing the *monomorphized type at during codegen*. Importantly though, lifetime information is "erased" by then. So, when deciding whether an impl can be used, any lifetime constraints are ignored.

This ultimately means that impls that *shouldn't* apply during normal type-checking can apply during specialization:

```rust
trait SpecPartialEq<Rhs> { fn which() -> &'static str; }
impl<T, Rhs> SpecPartialEq<Rhs> for T { default fn which() -> &'static str { "default" } }
impl<T: PartialEq<Rhs>, Rhs> SpecPartialEq<Rhs> for T { fn which() -> &'static str { "specialized" } }

<Vec<&'a u32> as SpecPartialEq<Vec<&'b u32>>>::which() == "specialized" // This is fine
<Box<&'a u32> as SpecPartialEq<Box<&'b u32>>>::which() == "specialized" // This is not
```

Not only is this confusing, but correctness here matters. Selecting an impl typically registers region contraints. Failure to prove those constraints can result in unsoundness:

```rust
trait FromRef<'a> { fn from_ref(r: &'a str) -> Self; }

impl<'a, R> FromRef<'a> for R       { default fn from_ref(_: &'a str) -> Self { unreachable!() } }
impl<'a>    FromRef<'a> for &'a str {         fn from_ref(r: &'a str) -> Self { r } }

// During codegen, `R = &'erased str`.
// If this was done typeck, we would have required that lifetime outlive `'static`, which isn't provable.
fn launder<R>(s: &str) -> R { R::from_ref(s) }

fn main() {
    let s = String::from("hello");
    let leaked: &'static str = launder(&s);
    drop(s);
    println!("{leaked}");
}
```

There are a few options that could be taken.

1) Forbid any specialized impls that could register any region constraints
2) Ignore specialized impls that register region constraints
3) Check region constraints at codegen time
4) Require enough information during typeck to decide whether specialization can apply


### Forbidding specialized impls that can register any region constraints (the always-applicable rule)

The premise here is that an impl is "always-applicable" (and thus cannot register any new region constraints) if:

- it relies only on implied or always-applicable bounds
- it is fully generic with respect to lifetimes
- it doesn’t repeat generic type parameters

Under these rules, the following specializing impls are allowed:

```rust
impl<'a, T> SomeTrait for &'a T {}
impl<'a, 'b, T> SomeTrait for &'a &'b T {} // We can rely on `'b: 'a`

#[rustc_specialization_trait] // Requires this to be always-applicable
trait OtherTrait {}
impl<T: OtherTrait> SomeTrait for T {}
```

and the following are disallowed

```rust
impl<'a, T> SomeTrait for &'a &'a T {} // Repeats the lifetime
impl<T> SomeTrait for (T, T) {} // Repeats the type parameter
```

While these rules are *generally* thought to be sound (although the current *implementation* is not, more on that later), there is a significant limitation to this approach: no specialization can be done using bounds with *existing* traits (because requiring them to be always-applicable is backwards-incompatible). And, even besides that, not allowing lifetime-dependence is pretty limiting on its own.

### Ignoring specialized impls that register region constraints

The above rules are limiting, *largely because of always-applicable bounds*. There was previously [a proposed alternative][aturon-2018] to introduce a `specializes(T: Trait)` bound on an impl to effectively only use the *always-applicable* impls for a specialized impl:

```rust
trait SomeTrait {}
impl SomeTrait for i32 {}
impl SomeTrait for &'static str {}

trait Foo {
    fn foo(&self);
}

impl<T> Foo for T {
    default fn foo(&self) {
        println!("generic");
    }
}

// Not allowed: `SomeTrait` is not always-applicable
impl<T: SomeTrait> Foo for T {
    fn foo(&self) {
        println!("specialized");
    }
}

// Allowed: this will apply for `i32` but not for `&'x str`
impl<T> Foo for T
    where specialize(T: SomeTrait)
{
    fn foo(&self) {
        println!("specialized");
    }
}
```

Importantly, `specialize(T: SomeTrait)` can be detected at codegen time what impls are always-applicable.

(You could also imagine a slight variant here where rather than just falling back to the base impl, an error or warning is produced; this would make it easy to know when a specialization isn't being applied.)

### Checking region constraints at codegen time

In theory, it *could* be possible to check region constraints after monomorphization occurs. This could actually *allow* lifetime-dependent impls to be used. Aside from the significant implementation work to change how we do monomorphization (i.e. no longer erasing lifetimes), there is a major caveat:

Assuming that you want to verify that a region constraint holds at codegen, what region constraints do you verify against? Borrowck happens prior to monomorphization: in theory we could store the constraints that exist when borrowck finishes, but there may be constraints that weren't registered but could have been*. As an example, because of subtyping, you may get unique regions that *could* be considered equal.  Here, specialization will *always* fire for the `generic` call. If we use *only* constraints registered at borrowck, then specialization *won't* fire for `concrete` (although, it easily *could*):

```rust
fn concrete<'a>(x: Box<&u32>) {
    let sub_1: &Box<&/*'?0*/ u32> = &x;
    let sub_2: &Box<&/*'?1*/ u32> = &x;
    can_spec(sub_1, sub_2);
}

fn generic(x: Box<&u32>) {
    generic_inner(x)
}
fn generic_inner<T>(x: T) {
    can_spec(&x, &x)
}

fn can_spec<T, U>(x: &T, &U) {
    // Call specialization relying on these lifetimes with `Box` to be equal
}
```

Aside from that, there are also implementation questions around how constraints are propagated and around generated code duplication because of extra lifetime information being included for monomorphizations. These aren't necessarily insolvable, but would require experimentation.

### Requiring information at typeck to decide specialization

This solution is based on three assumptions:

- we want to be able to use lifetime-dependent impls
- we need to know region constraints prior to borrowck
- we have a set of known bounds that we are specializing on

The first is a want: although we definitely could *just ignore* lifetime-dependent impls, examples like the `Box`/`Vec` `PartialEq` impls demonstrate how easy it is to *accidentally* rely on lifetime-dependence, and there are cases where lifetime-dependence is necessary (e.g. `Any`).

The second is a hard constraint: verifying region constraints after borrowck is hard to implement, and even harder to implement in a predictible manner. If we want lifetime-dependent impls, then we need to verify the region constraints prior to or during borrowck.

The third is a restriction through observations: typically, the crate of *base impl* knows what bounds may be specialized on. These do not necessarily need to be "explicit" bounds; for example, if we could enumerate a complete set of applicable specialized impls, then we could inline the required bounds into call sites. This *does* give away the ability to create a specialized impl *downstream* of the base impl. In practice, this is not very common.

For now, we'll call a *known bound that we are specializing on* `may_spec(T: SomeTrait)` (to avoid bikeshedding and confusion with actual proposed features).

Now, where could we allow these bounds to be found? Note: there is a mix of *implicit* and *explicit* bounds here. And this is not saying that we could/should allow them in all these places. But, in theory, these are places that we could gather these bounds in a way that allows us to check lifetime-dependent specialization.

```rust
// If we can enumerate all specialized impls,
// then we could gather all potential bounds:
impl<T> Foo for T /* where `may_spec(T: maybe SomeTrait)`, `may_spec(T: OtherTrait)` */ {}
impl<T: SomeTrait> Foo for T {}
impl<T: SomeTrait + OtherTrait> Foo for T {}

// We could require an explicit set of bounds on the base impl
impl<T> Foo for T where may_spec(T: SomeTrait) {}
impl<T: SomeTrait> Foo for T {}

// We could elaborate implied bounds in scope
trait MyTrait where may_spec(Self: SomeTrait) {}
impl<T: MyTrait> Foo for T {}
impl<T: MyTrait + SomeTrait> Foo for T {}


// We could implicitly gather bounds from a function body
fn spec<T>() /* where may_spec(T: SomeTrait) */ {
    if impls T: SomeTrait {}
}

// We could require that the user be explicit about what they want to specialize on
fn spec<T>() where may_spec(T: SomeTrait) {
    if impls T: SomeTrait {}
}

// Similar to on a function, we could elaborate implied bounds in scope
trait MyTrait where may_spec(Self: SomeTrait) {}
fn spec<T: MyTrait>() /* where may_spec(T: SomeTrait) */ {
    if impls T: SomeTrait {}
}
```

A few points:

1) This is not necessarily an exhaustive list; there may be other places that we could allow these bounds.

2) All of these are trait bounds; there is no specialization on different types. This keeps the bounds that we need to be able to write simple. We don't need some complicated `for<U> (T = Vec<U>) => (U: Trait)` if we had a set of impls like

```rust
impl<T> Foo for T {}
impl<U: Trait> Foo for Vec<U> {}
```

3) Downstream crates can participate in the specialization (if desired). In the above examples, a downstream crate can impl `SomeTrait` for their own types.

4) Because of the chain rule of specialization today, it is (very likely) possible to convert uses of specialization today to a series of increasingly-specific trait bounds (these traits may be implemented by one a single type).

So, what does `may_spec(T: Trait)` do? Well, it *effectively* is the same as saying "give me a proof on wether or not `T: Trait` holds". The idea is that if the caller can't prove it, then *their* caller must: all the way up the stack until there is sufficient lifetime information to know if the bound holds or not, in much the same way as a `T: Trait` bound would. Unlike a regular trait bound, it is not an *error* for it to not hold.

### Mixing and matching?

These solutions are not necessarily mutually exclusive. It is *sound* (for example) to always allow always-applicable impls, but then allow users to *opt-in* to lifetime-dependent impls with `may_spec` bounds in some form or to *ignore* lifetime-dependent bounds.

## Capability-safety

Specialization without opt-in bounds has one major caveat: the lost of capability-safety. In short, users may write library code expecting that *consumers* of the library can't access methods that invalidate their code. For example, closures automatically implement the *most permissive* `Fn` trait, but a user may pass that to another function that one asks for a `FnOnce`, and that can be problematic:

```rust
trait Callback {
    fn invoke(self);
}

// These two impls are valid; neither is really an issue
impl<F: FnOnce()> Callback for F {
    default fn invoke(self) {
        self()
    }
}
impl<F: Fn()> Callback for F {
    fn invoke(self) {
        self();
        self();
    }
}

fn main() {
    let owned = Box::new(String::from("only freed once"));
    let raw = Box::into_raw(owned);

    let free_it = move || unsafe {
        println!("freeing {:p}", raw);
        drop(Box::from_raw(raw));
    };

    fn call_it<F: FnOnce()>(f: F) {
        // Nothing wrong here
        f.invoke();
    }

    // This is fine, right? `call_it` only is asking for a `FnOnce`
    call_it(free_it);
}
```

We have a few options:
1) Just say that you can't rely parametricity
2) Non-parametricity opt-in
3) Make opt-out

(A more in depth overview can be found in the [appendix](#additional-thoughts-on-capability-safety).)

## Implementation status

There are currently three specialization-related features available:

- `specialization`
- `min_specialization`
- `try_as_dyn`

A general triage of open issues covering these three can be found at https://github.com/jackh726/specialization-survey-and-design/blob/main/ISSUES.md

In general, both the `specialization` and `min_specialization` features are implemented to the descriptions of the RFC and of the always-applicable subset, respectively. `min_specialization` also has unsafe always-applicable opt-out with `#[unsafe(rustc_allow_lifetime_dependent_specialization)]`.

`min_specialization` also has two additional restrictions over `specialization` as laid out in RFC 1210: no `default impl` and no `default type`.

Specialization is known-unsound because lifetime-dependent impls are allowed and regions constraints are not checked.

Both specialization and min_specialization currently influence inference in the old solver [#36262][36262], but this is fixed with the next-solver.

Min_specialization is *generally* known to be sound, but has a few issues that would block stabilization on implementation:

- [#149257](https://github.com/rust-lang/rust/issues/149257): the always-applicable bounds check needs to be extended to include trivial bounds
- [#147507](https://github.com/rust-lang/rust/issues/147507): an inductive cycle during codegen of a specialized impl results in an ICE
- [#103708](https://github.com/rust-lang/rust/issues/103708) / [#157731](https://github.com/rust-lang/rust/issues/157731): an ICE related to unconstrained lifetime variables
- [#150387](https://github.com/rust-lang/rust/issues/150387): specializing a `Drop` impl ICEs

The `try_as_dyn` feature *essentially* implements a form similar to "Ignoring specialized impls that register region constraints", where if region constraints are found the impl is ignored. It mostly just works though.

## Where to go from here?

There a few key decision axes to discuss; and doing so will ultimately shape the form of whatever feature ends up getting stabilized (first, and maybe forever only).

### Do we allow specialization on *types*, or on *bounds* only?

You can currently write specializing impls that specialize on a type:

```rust
impl<T> Foo for T {}
impl    Foo for bool {}
```

You could write this equivalently like:

```rust
trait IsBool {}
impl IsBool for bool {}

impl<T> Foo for T {}
impl<T: IsBool> for T {}
```

On first glance, it looks like additional boilerplate; and, on its own it generally likely will be. However, restricting to only specializing on *bounds* makes reasoning about the applicability of specialization much easier within the trait system: we only need to answer if `T: Bound` holds (which the trait solver can do easily) vs asking about type equality.

**Recommendation:** It's probably better to just disallow specialization on types for now. Given that specialization on types can be rewritten as specialization on  bounds, but the former has unclear type system implications, it makes sense for an MVP to be more restrictive.

### Do we want to allow specialization on lifetime-dependent impls?

This is really two questions:

1) Are lifetime-dependent impls used in specialization *allowed*?
2) Are lifetime-dependent impls used in specialization *used*?

`feature(specialization)` says yes and yes (unsoundly); `feature(min_specialization)` says no and no; `feature(try_as_dyn)` says yes and no.

Restricting the *presence* of lifetime-dependent impls in specialization is hard, and likely too restrictive: much of std opts-out via the `rustc_allow_lifetime_dependent_specialization` marker. `try_as_dyn` uses a special typing mode that bails out of specialization when region constraints are registered; but that restricts what it applies to. This is likely fine for std, because std uses specialization basically exclusively for performance (although there is user-visible behavior from this). However, other users of specialization may want or need lifetime-dependent specialization.

No feature yet implements sound lifetime-dependent specialization, but the expectation is that some restriction and/or feature that allows region constraints to be available at typeck could allow it. This is *very* hard to do without restricting specialization to *bounds only* (and possibly even `try_as_dyn` only works as it does because it is so).

**Recommendation:** We probably want to allow lifetime-dependent impls to exist and be used. Specialization on `Copy` alone is really valuable.

### What *guarantees* do we want to make on specialization applicability?

Std basically exclusively wants specialization for *performance*, whichs that not picking a specialized impl should ultimately not result in incorrect code. However, *much* of the [ecosystem users of specialization][use-case-survey] want it for *correctness*, not just performance.

Do we want to guarantee that *if a specialization can apply, it will*? If so, then we *likely* also want to accept lifetime-dependent impls; otherwise, it can be difficult to judge when a specialization may or may not apply.

**Recommendation:** Many crates rely on specialization *for correctness* (e.g. picking the right serialization impl). Further, std uses specialization in ways that need to be self-consistent across a program (e.g. Zip impls). If specialization *can* apply (for some definition of *can*), we should guarantee that it *will* apply.

### Do we allow *implicit* specialization within a body, or do we require that it lives in the fn signature?

This ultimately comes down to:

```rust
// We could implicitly gather bounds from a function body
fn spec<T>() /* where may_spec(T: SomeTrait) */ {
    if impls T: SomeTrait {}
}

// We could require that the user be explicit about what they want to specialize on
fn spec<T>() where may_spec(T: SomeTrait) {
    if impls T: SomeTrait {}
}
```

Though, instead of `if impls` here, you could use `try_as_dyn` or even `impl specialization` (with implicit or explicit bounds).

The key question though: do we want specializatoin to be something that users must publicly declare?

**Recommendation:** No recommendation here. Both decisions come with valid tradeoffs. Requiring some explicit bound now but allowing it to be relaxed later is backwards-compatible, but introduces extra syntax. Allowing implicit bounds is backwards-incompatible.

### How do you "query" specialization? Impls or branches?

Both the specialization and min_specialization features lean on *impls* to define specialization. The `try_as_dyn` and a lang-primitive `if impls` (or similar) lean on *branches* to define specialization.

```rust
impl<T> Foo for T { fn run() { /* base */ } }
impl<T: SomeTrait> Foo for T { fn run() { /* specialized */ } }

fn spec<T>() {
    if impls T: SomeTrait { /* specialized */ }
    else { /* base */ }
}

fn spec<T>() {
    if let Some(t) = try_as_dyn::<T, &dyn SomeTrait>(&t) { /* specialized */ }
    else { /* base */ }
}
```

**Recommendation:** We should just allow both. Branch specialization should always be desugarable to impl specialization, but can be more ergonomic in some cases.

### Do we need (and want) `default type`?

Surprisingly few cases of specialization [in the ecosystem][use-case-index] use `default type`. When used, it's *often* where the type-level machinery is the product itself, rather than as a means to an end.

There are some cases in std where assocaited type specialization would allow tracking specialization state in fields present on if specialization is used. (`iter::Zip` currently uses fields that are always there, but doesn't need the field in specialization is not used.)

**Recommendation:** Very few uses of specialization today use associated type specialization; but they do exist. It's something we should revisit later, but should exclude for now.

### Do we need (and want) `default impl`?

Supporting `default impl` likely doesn't need broader impl specialization support - it's sort of a different thing. It's likely possible to split it out into a separate feature if desired.

**Recommendation:** We should pursue this separately.

### How decisions affect use cases

The rows are representative uses from the [use-case survey][use-case-survey]. Each column applies one restriction independently and asks whether the **use** can be preserved after a rewrite. Rejection of the current impl pair is not, by itself, a fundamental limitation. The examples are scoped to `msica`'s shipped `CustomActionResult` and `option_trait`'s `MaybeFilter`, rather than every desired extension or helper in those crates.

| column               | restriction                                               |
|----------------------|-----------------------------------------------------------|
| always applicable    | the specializing impl may not register region constraints |
| opportunistic        | specialized impls *may not* be used, even if applicable   |
| explicit bound       | specializable bounds must appear in the API               |
| branches only        | only allow specialization in a branch, no impls           |
| no `default type`    | associated types may not be overridden                    |
| parametricity opt-in | the queried trait must permit being specialized on        |

- **✔** no effect, or only extra declarations
- **⚠** possible but limited: part of the use, or the same answer with a weaker guarantee
- **❌** the use cannot be expressed

| use case                                             | always applicable | opportunistic | explicit bound | branches only | no `default type` | parametricity opt-in |
|------------------------------------------------------|-------------------|---------------|----------------|---------------|-------------------|----------------------|
| concrete-type fast path (`ahash`)                    | ✔                 | ⚠             | ⚠              | ✔             | ✔                 | ✔                    |
| marker-trait fast path (`SpecExtend` + `TrustedLen`) | ⚠                 | ⚠             | ⚠              | ✔             | ✔                 | ✔                    |
| trait + concrete mixed (`SpecFromElem`)              | ✔                 | ⚠             | ✔              | ✔             | ✔                 | ✔                    |
| consistency-dependent (`StepBy`)                     | ✔                 | ❌            | ⚠              | ✔             | ✔                 | ✔                    |
| `Debug`/`Display` fallback (`debugit`)               | ⚠                | ⚠             | ✔              | ✔             | ✔                 | ⚠                    |
| error-propagation injection (`msica`)                | ✔                 | ❌            | ✔              | ✔             | ✔                 | ✔                    |
| type-dependent codec (`oasis-cbor`)                  | ✔                 | ❌            | ✔              | ✔             | ✔                 | ✔                    |
| in-place deserialization (`amadeus-parquet`)         | ✔                 | ❌            | ✔              | ⚠             | ⚠                 | ✔                    |
| `AbiExample` (`frozen-abi`)                          | ⚠                 | ❌            | ✔              | ⚠             | ✔                 | ⚠                    |
| bounds on `Drop` (`linux-support`)                   | ⚠                 | ❌            | ⚠              | ✔             | ✔                 | ✔                    |
| type-level `Option` (`MaybeFilter`)                  | ⚠                 | ⚠             | ✔              | ⚠             | ⚠                 | ✔                    |
| type equality as the answer (`scrapmetal`)           | ❌                | ❌            | ✔              | ✔             | ✔                 | ✔                    |
| pseudo-inheritance (`rucene`)                        | ⚠                 | ⚠             | ✔              | ⚠             | ✔                 | ✔                    |

(**Note**: this table is *approximate*. It's somewhere between "the code as-written would not work given a particular restriction" and "the *idea* of the code would not work given a particular restriction".)

## Appendix

### Branch specialization

Say you have some branch specialization:

```rust
trait ItemTrait {
    fn process() {}
}
trait SomeTrait {
    type Item: ItemTrait;
    fn get_item(&self) -> Self::Item;
    fn do_something(&self) {}
}
fn spec<T>(t: &T) {
    if impls T: SomeTrait {
        t.do_something();
        process_item(<<T as SomeTrait>::Item as ItemTrait>::process());
    }
}
```

In the above, within the `if impls` block, we must add `T: SomeTrait` as an extra where clause. This is *relatively* not bad. But, if `SomeTrait` has generics, what do we do?

```rust
if impls for<'a> T: SomeTrait<'a>
if impls for<U: OtherTrait> T: SomeTrait<U>
if impls T: SomeTrait<MyType>

fn spec<T, U: OtherTrait>(t: &T) {
    if impls T: SomeTrait<U> {}
}
```

Ultimately, it's a question of if we want these to either be *simple* trait bounds (like `T: SomeTrait` or `for<'a> T: SomeTrait`), or whether we want to allow any ordinary where clause (which may allow non-lifetime binders at some point).

There's also some syntax questions here. Here are some alternatives:

```rust
if impls T: Trait {}

if impl T: Trait {}

if T: Trait {}

where T: Trait {}
```

The current `try_as_dyn` feature also works:

```rust
match try_as_dyn::<T, dyn SomeTrait>(&t) {
    Some(t) => t.do_something(),
    _ => {}
}
```
*However*, if `SomeTrait` is not dyn compatible, then this doesn't work. *Even if/when* we allow `dyn SomeTrait` to be WF even if `SomeTrait` isn't dyn compatible, `dyn SomeTrait: SomeTrait` would not hold - making `t.do_something()` not compile.

### Additional thoughts on capability-safety

#### Benefits of not having capability safety

##### Can always specialize to get more performance, even downstream

Example:

Imagine the `itertools` crate added a trait `FastAdvance` that it implemented for a bunch of types, including potentially some std types.

```rust
trait IterExt: Iterator {
    fn fast_advance(&mut self, n: usize) {
        if impls Self: FastAdvance { FastAdvance::fast_advance(self, n) } else { self.advance_by(n) }
    }
}
impl<I: Iterator> IterExt for I {}
```

If you had a some `I: Iterator`, calling `fast_advance` would *not* be able to use the `FastAdvance` specialization with capability safety.

##### Don't need to thread through (or add to trait) extra bounds

With capability safety, you need have the bound around *somewhere*. The most obvious place is in a function signature: `fn foo<I: Iterator + maybe ExactSizeIterator>(i: I) {}`. This of course, *works* But has some downsides:

- It doesn't work for something like `impl Iterator` (you would need to write `impl Iterator + maybe ExactSizeIterator`)
- Forgetting a bound "silently" falls back to worse performance (or is "loud" and must be *explicitly* threaded through - which is backwards incompatible)
- It ultimately is a lot of extra syntax

You can get around this with a super trait bound: `trait Iterator: maybe ExactSizeIterator`, but that only works when the crate defining the trait can name the trait to be specialized.

##### Concrete type specialization is not barred

Without restrictions, concrete type specialization breaks capability safety:

```rust
// crate 1: `secrecy`
pub struct Secret(String);
pub trait Log { ... }
impl AsRef<[u8]> for Secret { /* ... */ }
impl Log for Secret { fn log(&self) -> String { "<redacted>".into() } }

// crate 2: `telemetry`
pub fn do_log<T: Log>(v: &T) { println!("{}", Spec(v).render()) }

struct Spec<'a, T>(&'a T);
trait Render { fn render(&self) -> String }
impl<T: Log> Render for Spec<'_, T> {
    default fn render(&self) -> String { self.0.log() }
}
impl Render for Spec<'_, Secret> {
    fn render(&self) -> String { format!("{:?}", self.0.as_ref()) }
}

// crate 3: the app
do_log(&secret);
```

Here, crate 2 only publicly exposes `do_log`, which only asks for `T: Log`. So, if we want concrete type specialization but also capability-safety, we need to be careful. (This is not to say that concrete type specialization is not otherwise hard, nor that there isn't a way to get concrete type specialization in capability-safe way.)

#### Benefits of capability safety

##### Clear API boundaries - "if it isn't declared you can't use it"

If a library knows that a given bit of data can't be used by another consumer at a given time, then it may allow for more powerful implementations. And, even if the implementation is *no more powerful* simply having unexpected access to data could result in incorrect logic being implemented.

The above `Secret` example shows a clear case where making it clear what a consumer may do can help to prevent unexpected behavior.

#### Capability-safety in lifetime-dependent specialization

Lifetime-dependent specialization requires us to be able to know that a specialized bound will definitely either hold or not hold at codegen. This means we need to know the bound that would possibly be specialized on. This on its own prevents specializing on downstream traits, which overlaps with some of the restriction of capability-safety. 

*However*, it's also possible that this decision can be *implicit*. Therefore, it might still be useful to consider the question of "is there sufficient information available for the compiler to resolve lifetime-dependent specialization soundly" separately from the question of "do we want the set of possible specialization bounds to be visible in the API".

#### Further reading

Previous discussion on this can be found at the following:

- https://hackmd.io/qw_RCn5DQ3muFo2RDA-z2Q
- https://rust-lang.zulipchat.com/#narrow/channel/213817-t-lang/topic/try_as_dyn.20potential.20problematic.20implications/with/642257675


[RFC 1210]: https://rust-lang.github.io/rfcs/1210-impl-specialization.html
[31844]: https://github.com/rust-lang/rust/issues/31844
[aturon-2017]: http://aturon.github.io/tech/2017/02/06/specialization-and-coherence/
[mms]: https://smallcultfollowing.com/babysteps/blog/2018/02/09/maximally-minimal-specialization-always-applicable-impls/
[#48538]: https://github.com/rust-lang/rust/issues/48538
[aturon-2018]: http://aturon.github.io/tech/2018/04/05/sound-specialization/
[68970]: https://github.com/rust-lang/rust/pull/68970
[lcnr-2026]: https://lcnr.de/blog/2026/03/06/always-applicable.html
[project goal]: https://goals.rust-lang.org/2026/specialization.html
[140306]: https://github.com/rust-lang/rust/pull/140306
[144361]: https://github.com/rust-lang/rust/issues/144361
[150033]: https://github.com/rust-lang/rust/pull/150033
[`dont-specialize-and-ship`]: https://github.com/oli-obk/rust/tree/dont-specialize-and-ship
[36262]: https://github.com/rust-lang/rust/issues/36262
[use-case-survey]: https://github.com/jackh726/specialization-survey-and-design/blob/main/USE-CASES.md
[use-case-index]: https://github.com/jackh726/specialization-survey-and-design/blob/main/USE-CASE-INDEX.md
[issue-triage]: https://github.com/jackh726/specialization-survey-and-design/blob/main/ISSUES.md

