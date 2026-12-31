# Blood Cheatsheet

Compact reference for the Blood language. Pre-alpha: there is no backward compatibility before 1.0. Checked against 0.0.29.
Sources: https://blood-lang.org/ · https://github.com/anomalyco/blood · offline: `blood guide <topic>`
Each code block stands on its own; blocks marked with a file path show separate files.

## Tooling

```sh
blood new app && cd app        # scaffold (--lib, --workspace); Clang 16+ is needed to build/run
blood check [PATH|SYM...] [--offline]   # typecheck the whole checkout or selected targets
blood test [TARGET...] [-k TEXT] [--exact] [--tag A] [--skip-tag B] [-x|--fail-fast] [--all-reaching] \
           [--dev|--release] [--guard[=underflow]|--asan|--tsan|--ubsan] \
           [--seed N | --seeds N|START:COUNT | --fuzz N|Ns | --replay TOKEN] \
           [--trials N] [--shrink-probes N] [--engine vm|native] [--trace TEST|TOKEN] [--list] [--failed|--last] \
           [--show-output] [--update] [--slowest N] [--timeout SEC|TEST=SEC] [--offline]
blood lint [--fix [--dry-run]] [--dead [--entry NAME]...] [--offline] [NAME|FILE...]
                               # soundness, style, dead-code lints; lexicon: true enables naming/style/API-bloat rules
blood build [ENTRY] [-o OUT] [--dev|--release] [--opt 0..3|s|z] [--lto off|thin|full] \
            [--pgo off|generate[=DIR]|use=PATH] [--emit exe|dylib|cdylib|staticlib|ir] [--export-rt] \
            [--symbols] [--emit-header PATH] [--rt-prefix NAME] [--state-type TYPE] \
            [--target TRIPLE] [--wasm-stack-size BYTES] [--asan|--tsan|--ubsan] [--offline]
blood run [ENTRY|FILE.blood] [--dev|--release] [--symbols] [--target TRIPLE] [-- ARGS...]
blood load [DIR]               # bind/rebuild a checkout's store (blood load .)
blood guide [topic]            # offline cards: overview language ownership effects bytes
                               #   concurrency http resilience telemetry testing ui
                               #   perf ffi style naming traps packages std upgrading
blood show --sig|--docs SYM    # inspect one definition (e.g. std.sys.Fs.read_text); --callers
blood map --sig 'std.text.*'   # public signatures; --kind fn|type|trait|impl|test
blood pkg search [QUERY] [--sig]   # offline first-party catalog
blood pkg add csv | github:owner/repo@v1.0.0   # then: blood pkg lock
blood pkg remove NAME | update [NAME] | fetch | why NAME | info NAME | show NAME | graph
blood update [--check] [--offline]  # install the latest compiler
blood toolchain install|use|default X.Y.Z | list
blood cache prune [--max-gb N] [--dry-run]
blood rewrite --to X.Y.Z [--from A.B.C] [--apply]  # migrate API/syntax between versions
blood rewrite --list | --pass NAME [--apply] | RULES.blood
blood bench / blood profile / blood lsp
```

- Inner loop: `blood test` checks selected tests and what they reach. Finish with `blood check` + `blood lint`.
- Every project has a store directory (`--db DIR` or `$BLOOD_DB`). It caches verdicts and refreshes them when files change; `--read-only-store` disables writes.
- `--read-only-store` still fetches pinned `Ffi.archives` into the shared package cache; `--offline`/`--frozen` block downloads.
- Runtime exits: built binaries exit 101 on a trap and 1 on an uncaught failure; `blood test` exits 2 when no test matches.

## Lexical basics

- Comments: `//` line comments and `///` doc comments above definitions. `/* … */` is **refused**.
- Statements: one per line; `;` is optional, even after `namespace`.
- Numbers: underscores are allowed (`16_777_216`), and untyped literals take suffixes (`0u8`, `5u64`, `1.5f32`).
- Char literals: single-quoted Unicode scalar values (no surrogates), typed by their integer slot: `'\n'`, `','`, `'\u{e9}'`. Values must fit the slot (`u8`/`i8` reject >127). There is no `b'x'`.
- Strings: `"…"` interpolates `$name` or `${expr}` (the value's type needs `Show`); `$$` writes a literal `$`. `r"…"` and `r#"…"#` are raw with no escapes or interpolation. `"""…"""` block strings need a newline after the opener, strip the closing line's indent and the newline before it, and still interpolate. There is no `+` on strings: use `s.push(t)`.
- Byte/C strings: `b"AB\x00"` is a fixed `[u8; 3]` array. `c"…"` is a static C string (`std.ffi.CStr`).
- Paths and names: use dot paths (`a.b`), never `::`. `@prelude` names resolve without a prefix: `Vec Box Option Result Map Set Ordering NotFound Eq Copy Storable Shared Mutex Atomic`.
- Reserved words: `region`, `recur`, and `test` are reserved keywords; write `r#region`, `r#recur`, or `r#test` for identifiers and field names. `copy` and `as` are retired syntax (and `copy`/`clone` are reserved method names), not reserved identifiers.

```blood
namespace shop.cart

/// A line item.
pub struct Line {
    sku: str
    qty: u64 = 1
}
const MAX_LINES: u64 = 100
pub struct User { age: u64 }

pub fn greeting(name: str, u: User) -> str {
    let msg = "hi $name (${u.age + 1})"      // $name inserts name; ${..} any expression
    let raw = r#"no \n escapes $name"#       // raw: no escapes or interpolation
    let b: [u8; 3] = b":id"                  // fixed byte array
    msg
}
```

## Declarations & visibility

```blood
namespace shop.cart

pub struct Line { qty: u64 }
@sealed
pub struct Token { pub id: u64 }

pub fn Line.total(l: Line) -> u64 { l.qty * 3 }   // companion: l.total() is a method

pub fn example() -> u64 {
    let answer = 42                               // `let` is mutable; there is no `let mut`
    answer
}

const MAX: u64 = 100
type Percent = u64 where self <= 100
```

- `pub` exports an item or field. `priv` hides it: a `priv` item is visible in its file and, by bare name, to sibling files of its namespace/package; a `priv fn T.f` is file-only. A `priv` field can be read in its package but written, constructed, or destructured only in its namespace.
- `@sealed` pins a `trait` (no outside `impl`), non-`extern` `service` (no outside `layer L: S`) or `struct` (no outside literals, `..`, patterns) to its home; `pub` fields stay readable/writable. Rejected on `extern service`, `enum`, and other targets.
- `pub` on `impl` blocks/methods or `layer` operations is rejected; write bare `impl`. `priv impl` is rejected when its head/bounds are all public, and an `impl` that names a `priv` declaration is hidden across packages.
- Bare items are public today. The planned visibility rule makes bare top-level items package-private, so write `priv` on new helpers now.
- There are no imports. A `namespace a.b` runs until the next `namespace` or the end of the file; refer to other namespaces by full path.
- A `T.f` whose first parameter is `T` is a method. Constructors are named `T.new`, `T.with_capacity(n)`, `T.from_*`, and `T.open`.
- Refinement types: `type Percent = u64 where self <= 100`. `Percent(n)` traps on violation; `Percent.check(n)` returns an `Option`.

## Types & the memory model

```
u8 u16 u32 u64   i8 i16 i32 i64   f16 f32 f64   bool   str
[T]   [T; N]   buf<T>   Vec<T>   Box<T>   Option<T>   Result<T, E>
tuples: (A, B)   views: view T   SIMD: simd<T, N>
```

- **Zero-RC**: heap storage has one owner, with no hidden reference counts or copy-on-write. On 64-bit hosts, `buf<T>` is 24 bytes `{ptr, len, cap}` (`Vec` wraps one); `str` is 24 bytes and stores up to 23 bytes inline; `Box<T>` is 8 bytes.
- Float `*` and `+` are never fused (`a * b + c` rounds twice); call `std.f32.fma` or `std.f64.fma` for one rounding.
- **Ownership class is declared once per type**: `@derive(Copy)` copies bitwise; `linear struct`/`linear enum` must be consumed exactly once; everything else is affine (move or `.clone()`). Never derive `Clone` or `impl` structural traits (`std.Clone`, `std.Copy`, `Discard`): `.clone()` is built in and structural.
- **Parameter modes**: parameters are read borrows by default. `mut` makes an exclusive borrow and `move` takes ownership. Repeat the keyword at the call site (`bump(mut n)`); a dot-call receiver supplies `mut` automatically (`v.push(x)`).
- **Views** (`view str`, `view T`, `[T]`) borrow storage and do not keep it alive. A returned view carries its origins and is checked without lifetime syntax.
- A value is freed after its **last use**, not at the end of its block. Recursive structs must go through `Vec` or `Box`; recursive enums can recurse directly (their cells are headerless and deep-copy on `.clone()`).

```blood
@derive(Copy) struct P { x: i64, y: i64 }

fn demo() {
    let a = P { x: 1, y: 2 }
    let b = a                    // Copy: implicit copy
    let muts: Vec<i64> = [1, 2, 3]
    let c = muts.clone()         // explicit, visible deep copy
}
```

## Scalars

- Integer arithmetic (`+ - *`, unary `-`) **traps on overflow in both dev and release** (`integer_overflow`). Division by zero, `MIN / -1`, `MIN % -1`, and shift counts at or above the width (`shift_out_of_bounds`) also trap.
- `@overflow(wrap)` on a function wraps `+ - *` and unary `-`, and masks shift counts; `/` and `%` stay checked.

| Per-op alternative | Behavior |
|---|---|
| `checked_add` / `checked_div` | Return a failure instead of trapping |
| `wrapping_add` | Wraps |
| `rotate_left` / `rotate_right`, `reverse_bits` | Work on signed and unsigned integers |
| `swap_bytes` | Unsigned integers only |

- `/` truncates toward zero; `%` takes the sign of the left operand (`-7 % 3 == -1`).
- There is no `as` cast: write `x.to_u64()`, `x.to_i64()`, `x.to_u8()`. Integer-to-integer conversions never trap: they keep the low bits when narrowing and sign- or zero-extend when widening (`(-4i64).to_u64() == 18446744073709551612`). Float-to-int conversions truncate and saturate: NaN becomes 0, and out-of-range values clamp to the nearest endpoint.
- Implicit widening happens only for unsigned values: comparisons zero-extend the narrower side, and shifts zero-extend a narrower unsigned count when the left operand is unsigned. Thus `i < x` and `x >> i` work for `i: u32`, `x: u64`; arithmetic and bitwise operations do not widen.
- `>>` is arithmetic on signed integers and logical on unsigned integers.
- `== !=` dispatch through `std.Eq`, and `< <= > >=` through `std.Ord`. These are the only operator traits; arithmetic operators are built-in and cannot be overloaded.
- `len()` is a method (`s.len()`, `v.len()`, `m.len()`). The old field form `s.len` still parses on `str` and slices.
- `std.u64.MAX`, `std.i64.MIN`; `std.num.min`, `std.num.max`, and `std.num.clamp(x, lo, hi)`; `std.num.parse_u64(s) fails { Malformed, std.Overflow }`.

```blood
fn scalar_demo() {
    let n: u8 = 200
    let wrapped = n + 100          // traps: integer_overflow (checked in every build)
    let ok = n.wrapping_add(100)   // 44
    let r: i64 = -7 % 3            // -1: sign of the left operand
    let x = 300i64.to_u8()         // 44: conversions wrap, never trap
}
```

## Strings & bytes

- `str` is owned UTF-8 (up to 23 bytes inline, otherwise heap); `view str` borrows. `[u8]` auto-borrows from `str`, `Vec<u8>`, `std.bytes.Bytes`, arrays `[u8; N]`, and `b"…"`.
- `s[a..b]` slices with optional bounds and borrows (a view). On `str`, bounds must land on UTF-8 boundaries (`utf8_boundary` trap). Use `.to_owned()`/`.clone()` to keep an owned `str`.
- `.trim()` returns an owned copy (an exception to the `to_*` rule); `.trim_view()` borrows. Method and free-function signatures are in the [Everyday std](#everyday-std-condensed) tables.
- For untrusted input, collect bytes in the growable `std.bytes.Bytes` buffer and call `to_str()?`. Never call `str.push_byte` with a non-ASCII byte (`requires b < 128`).
- `std.bytes.Reader.new(src)` is a zero-allocation, `Copy` cursor over `[u8]`. Build bytes with `Bytes` or `Vec<u8>` (`Vec.new<u8>()`, `.push(u8)`, `.push_bytes`, `.push_u{16,32,64}_{le,be}`, `.push_hex(x, width, std.enc.Case)`, `.view_of()`, `.resize_u8(n, fill)`); `std.bytes.Writer` is removed.
- Framing: `put_u32_be(at, x)` writes within the current length; out-of-range writes trap. `b.consume(count)` drops a prefix: O(1) when consuming the whole buffer, otherwise it moves the remaining tail to offset 0.

## Collections

```blood
fn collections_demo(move more: Vec<u64>, i: u64, n: u64, spare: u64) -> () fails { std.NotFound } {
    let v: Vec<u64> = []                       // typed by use; Vec.new<T>() is explicit
    let _ = Vec.filled(8, 0u64)                // n copies; requires T: Clone
    v.append_move(move more)                   // steals more's buffer in O(1) when v is empty
    v.push(1)                                  // stores by move
    let _ = v[i]                               // borrow; traps bounds_check
    let _ = v.get(i)?                          // clones; fails { NotFound }
    let _ = v.get_view(i)                      // Option<view T>: borrows
    let _ = v.get_cloned(i)                    // Option<T>: clones
    v.retain { x => x % 2 == 0 }               // filter in place (v.filter clones)
    let _: [u64] = v.view_of()                 // borrow the whole Vec (view_of_mut for mut)
    v.truncate(n)
    v.reserve(spare)
    v.sort()
    v.sort_by { a, b => a.cmp(b) }
    let _ = v.remove(i)?                       // removes and returns item; shifts tail
    let _ = v.swap_remove(i)?                  // removes item; moves last into its place
    let _ = v.slice(0, 2)                      // clones into a new Vec
    let _ = v.slice_mut(0, 2)                  // borrows a mut slice
    let replacement: u64 = 10
    let _ = std.Vec.replace(mut v, i, move replacement)?  // replaces slot; returns old value
    let _ = std.Vec.take(mut v, i)?            // takes item out; leaves Default
    v.clear()
    for x in mut v { x += 1 }                  // edit in place
    for x in move v { let _ = x }              // drains/consumes the Vec (FIFO)
}
```

- `Vec.filled(n, x)` (and other repeat-fill constructors) require `T: Clone`; for non-`Clone` items use `Vec.from_fn(n, f)` or `with_capacity` + `push`.
- `Map<K, V>` and `Set<T>` are prelude types (`K`/`T: Eq + Hash`). `Map` keeps insertion order until `.remove`; `.shift_remove` also preserves it.

| Operation | `Map<K, V>` | `Set<T>` |
|---|---|---|
| construct | `Map.new<K, V>()` | `Set.new<T>()` |
| insert | `mut .insert(move k, move v)` | `mut .insert(move x) -> bool` |
| remove | `mut .remove(K) -> Option<V>` | `mut .remove(x) -> bool` |
| remove, keep order | `mut .shift_remove(K) -> Option<V>` | `mut .shift_remove(x) -> bool` |
| contains / len | `.contains(K)`, `.len()` | `.contains(x)`, `.len()` |
| get (clones) | `.get(K) -> V fails { NotFound }`, `.lookup(K) -> Option<V>` | — |
| borrow | `.get_view(K) -> Option<view V>`, `.get_view_str(str)` | `.items_view() -> [T]` |
| keys / iterate | `.keys_view() -> [K]`, `.for_each((K, V) -> () fails E) fails E` | `.for_each` |

- `std.OrderedMap<K, V>` keeps insertion order even on `.remove`; borrow by index with `key_view_at(i)` / `value_view_at(i)`.
- `Map`, `Set`, and `std.OrderedMap` use an unseeded hash, so hostile keys can cause HashDoS. Use `std.SecureMap<K, V>` (keyed SipHash-1-3) for untrusted keys.
- Use `std.VecDeque` and `pop_front` instead of `Vec.remove(0)` (which shifts the tail).
- Byte keys without cloning: `Map<Vec<u8>, V>` plus `m.index_of_slice(data[a..b])?`.
- There is no `Vec.iter()`/`Map.iter()`: use `for x in v`, `v.for_each(...)`, or `m.for_each(...)`.

## Structs & enums

```blood
pub struct Row { n: u64, tag: str = "" }
@derive(Copy, Eq, Show) pub enum Status { Open, Paid { at: u64 } }
@derive(Copy) pub enum Shape { Pt(u64, u64), Circle { r: u64 }, Empty }
pub enum Event { Note { tag: str, score: u64 } }
pub struct TooBig { n: u64 }

fn demo() {
    let a = Row { n: 5 }               // defaults filled
    let b = Row { n: 6, ..a }          // rest from a (moves non-Copy fields)
    let n: u64 = 7
    let c = Row { n }                  // shorthand for local n
    let (n1, tag1) = (c.n, c.tag)

    let p = Shape.Pt(3, 4)             // positional variant
    let s: Shape = .Pt(3, 4)           // leading dot when the type is known
    let o: Option<u64> = .Some(42)     // a sole named field sits at position 0
    let e: Result<u64, TooBig> = .Err(TooBig { n: 9 })   // .Ok(v), .None work the same way
    let m: Event = .Note { tag: "ok", score: 1 }  // multi-field variants keep braces
}
```

- `..old` takes the remaining fields from `old` (moving fields that are not `Copy`); variant fields may have defaults too. A struct cannot contain itself inline: break cycles with `Vec` or `Box` (an enum may recurse directly).
- In a call, trailing labels fill one struct parameter: `list("ab", offset: 5)` means `list("ab", .{ offset: 5 })`. A label never names a parameter.
- `@derive(Copy, Eq, Ord, Hash, Show, Default, std.Draw, bind.Pack, cli.Command, abi.C, abi.Metal, std.SoA)`. Never derive `Clone` or `impl` structural traits. `@derive(Eq, Ord)` compares enum variants by tag (declaration) order. `std.SoA` emits `{T}.SoA` with per-field columns.
- `@repr(C|transparent|uN|iN)` controls FFI layout; `@align(N)`, `std.mem.size_of<T>()`, and `std.mem.align_of<T>()` are available.
- `Box<T>`: `Box.new(x)`, `.get()` (copies; requires `T: Clone`), `.view()`, `.into_inner()`, `.set(x)`, `.take()`; `new`/`view`/`into_inner` accept `?Discard`.
- Tuples `(a, b)` use `.0`/`.1` fields and match as `match p { (a, b) => .. }`.

## Pattern matching

```blood
@derive(Copy) pub enum K { A, B, C }

fn pattern_demo(x: Option<u64>, k: K, o: Option<u64>, a: Option<u64>, b: Option<u64>, move m: Option<u64>) -> u64 {
    if x is .Some(v) { return v }               // `is` binds the payload in the true branch
    let alt: u64 = if k is .A | .B { 1 } else { 0 }  // alternatives
    let .Some(v) = o else { return alt }        // let-else must diverge (fail/break/continue/return)
    let y = match x {
        .Some(v) if v > 0 => v,                 // guards: pure and read-only only
        .Some(_) => 0,
        .None => 0,                             // exhaustive; _ covers the rest
    }
    let z = match (a, b) { (.Some(a), .Some(b)) => a + b, _ => 0 }   // match accepts tuples; is does not
    let q = match move m { .Some(v) => v, .None => 0 }  // consumes the payload
    v + y + z + q + alt
}
```

- No range or slice patterns. `..` rest works in braced patterns (`.Note { score, .. }`), not positional ones: name every positional field or skip it with `_` (`Pt(a, _)`).
- Bare `{ name }` field patterns always bind a local, even when `name` is a `const` or unit variant; write `{ CONST: CONST }` to match one.
- `is` binds tighter than `??`: write `(a ?? .None) is .Some(_)`.
- `if x is .Some(v) && cond` binds `v` in `cond` too; `!(x is .Some(v)) || rhs` binds `v` only in `rhs`.
- On an owned local, `let .Some(v) = x else` consumes `x`; `if x is .Some(v)` borrows it (write `if move x is .Some(v)` to consume).

## Control flow

```blood
fn cleanup() {}

fn control_flow_demo(c: bool, n: u64, xs: [u64], mut ys: Vec<u64>, move zs: Vec<u64>, step: () -> Option<u64>) -> u64 {
    let k: u64 = if c { 1 } else { 0 }     // if is an expression
    let _evens: Vec<u64> = [x for x in 0..n if x % 2 == 0]  // comprehension -> Vec; no map comprehensions
    for i in 0..n { let _ = i }            // half-open; 1..=n is inclusive
    for x in xs { let _ = x }              // borrow
    for x in mut ys { x += 1 }             // edit in place (body cannot alias ys)
    for x in move zs { let _ = x }         // consume the Vec, FIFO
    for i in 0..n { let _ = i } else { }   // for-else: else value when no break
    while c { break }
    while step() is .Some(v) { let _ = v; break }

    loop (i: u64 = 0, acc: u64 = 0) {      // stateful loop = recursion without stack growth
        if i > n { break acc }             // break value is the loop's value
        continue(i + 1, acc + i)           // pass ALL state, in order
    }
}

fn cleanup_demo(ok: bool) -> () fails { std.Malformed } {
    defer cleanup()                        // runs on every structured exit, LIFO
    errdefer cleanup()                     // only on failure; cannot fail itself
    if !ok { fail std.Malformed { at: 0 } }
}
```

- A stateful loop cannot fall through with unit: step via `continue(..)`, `break`, `return`, or a non-unit tail (`loop_fallthrough`); a loop with only `continue` is refused (`infinite_loop_without_type`).
- Bare `break` and `return` yield `()`. `return` works inside `for`.
- `defer` runs LIFO on fallthrough, `return`, `?`, `fail`, `break`, and `continue`, but traps skip it. `errdefer` runs only on failure and cannot fail.
- A `defer` action cannot jump out with `return`/`break`/`continue` or `Option`/`Result` `?` (`jump_out_of_defer`). A failing call's `?` is allowed: `defer close(move fd)?` propagates a cleanup error on normal exit, and an existing failure wins during unwinding.
- There are no guaranteed tail calls; use `loop` + `continue(...)` for constant stack.

## Functions

```blood
service Counter { fn next() -> u64; }

fn f(x: u64) -> u64 needs { Counter } fails { std.Malformed } { x + Counter.next() }
fn scaled(a: f32, b: f32 = 0.0, c: f32 = 1.0) -> f32 { (a + b) * c }  // trailing defaults
fn contract(n: u64) -> u64 requires n > 0 ensures { r => r > 0 } { n * 2 }
pub fn main() -> u8 { 0 }                 // exit status; std.os.args()[0] is the first user arg (needs std.sys.Env)
```

- `needs { .. }` lists services or composite layers the body uses (never a concrete layer, value, or plain function). `fails { .. }` lists error types (structs/enums satisfying `Discard`).
- `requires cond` and `ensures { r => cond }` are runtime contracts on free functions: a failed `requires` blames the caller (`requires_violation`), and a failed `ensures` blames the callee (`ensures_violation`); `ensures` is skipped when the body exits with `fail`. Contracts also feed the optimizer.
- Untyped parameters or `<T>` are generics and are monomorphized. Type arguments infer from arguments and the expected type; write explicit `<Line>` only when nothing else fixes them.
- UFCS: `x.f(a)` resolves to any companion `f(x, a)` on `x`'s type. Calling trait methods on a generic requires a bound: `fn biggest<T: std.Ord + std.Copy>(move a: T, move b: T) -> T`.
- Traits and `impl` blocks are pure: `needs` is rejected. Capability-bearing operations belong on a `service`, with `needs` on each `layer`. Trait methods may declare `fails { E }`, and every `impl` must match that row.
- Plain `<T>` on `fn`, `impl`, and `trait` requires `Discard`; write `?Discard` to accept linear values. Struct and enum headers have no implicit `Discard`; add `<T: Discard>` to opt in.
- Multiple results use tuples or `Result<T, E>`; there are no exceptions.

## Closures & function types

```blood
fn refresh() {}
fn retry(body: () -> ()) { body() }
fn schedule(job: () -> ()) { job() }

@derive(Copy) pub struct Row { n: u64 }

fn closure_demo(xs: Vec<Row>, mut v: Vec<Row>) {
    let _ = xs.filter { x => x.n > 0 }       // braces, not |x|
    v.sort_by { a, b => b.n.cmp(a.n) }        // trailing block
    v.sort_by { (a: Row, b: Row) -> Ordering => b.n.cmp(a.n) }
    retry() { refresh() }                     // 0-arg trailing (write retry() {}, not retry {})
    schedule({ => refresh() })                // 0-arg in argument position
    let f: fn(u64) -> u64 = { x => x + 1 }    // stored closures cannot capture, need, or fail
    let _ = f(1)
}
```

| Type form | Meaning |
|---|---|
| `A -> B` | Read-borrow callback; right-associative (`A -> B -> C` is `A -> (B -> C)`) |
| `() -> R`, `(A, B) -> R`, `((A, B)) -> R` | Zero-, multi-, and tuple-argument callbacks |
| `(mut T) -> R`, `(move T) -> R` | Mutable or owned parameter |
| `... from { x } fails E` | Optional origin ceiling, then failure set |

- A parameter of type `T -> R` is second-class: call it or pass it on. To store or return it, declare `fn(T) -> R`; only functions or no-capture closures with no `needs`/`fails`/`requires` can be stored that way.
- Capturing closures go straight into calls, and a closure literal cannot name a failure set (it uses the callback's `fails E`). Inline `Shared.with_mutex` callbacks may use `fail`/`?`.
- In `if`/`while`/`for`/`match` headers, parenthesize a trailing-brace closure or its call: `if xs.any({ x => x > 0 }) { .. }`.
- Closure binders default to read borrows; an unannotated binder inherits `mut` from the expected parameter slot, while `move` must be explicit.

## Errors

```blood
@derive(Copy, Show) struct TooBig { n: u64 }

fn checked(n: u64) -> u64 fails { TooBig } {
    if n > 100 { fail TooBig { n } } else { n }
}
fn use_checked(x: u64) -> u64 {
    let a = try { checked(x)? } catch { TooBig { .. } => 100 }
    a + (checked(x) ?? 100)
}
```

- `fail .NotFound`, `fail .Bad { code: 42 }`, and `fail .Bad(42)` infer the error type from the unique matching variant in `fails`.
- `?` propagates a failure. On `Result<T, E>` it returns `.Err(e)` early when the function returns a `Result` with the same `E`; in a `fails` function, a `try`, or a test it raises the failure instead. On `Option` it works only in a function that returns `Option`, and returns `.None`. `??` supplies a default for a failure or `.None` (right-associative).
- `try f()` or `try { .. }` without a `catch` turns one error type into `Result<T, E>`. With an expected `Option<T>`, it maps one or more concrete errors to `.None` (infallible or forwarded `fails E` calls are rejected).
- `try { .. } catch { .. }`: arms are patterns (`E { .. } => v`), `|` joins patterns, and guards must be pure. Cover every possible failure or end with `_ => ?`/`_ => v`. A final arm `e => ..` catches the rest: if that is one error type, `"$e"` prints it; if it is several, `e` can only be re-raised with `fail e`.
- Postfix `expr catch { .. }` on the same line wraps the whole operand like `try`; bind arguments first to catch only the outer call.
- `main` may declare `fails { .. }`; an uncaught failure prints `blood failure:` and exits 1, so catch it to print a better message.
- Tests infer their `fails` row. `catch` guards must be pure and read-only (`invalid_pattern_guard`).

## Services & effects

```blood
pub service Greeter default Greeter.Plain { fn greet(name: str) -> str; }
pub layer Greeter.Plain: Greeter { fn greet(name: str) -> str { "hi $name" } }
pub layer Quiet = { std.sys.Clock.Fixed, Greeter.Plain }   // composite layer

@derive(Copy, Show) struct AppError { n: u64 }
fn limited(n: u64) -> u64 fails { AppError } {
    if n > 100 { fail AppError { n } } else { n }
}

test "clock" {
    provide { std.sys.Clock.Fixed } { assert std.sys.Clock.now() == 0 }
}
pub fn main() -> u8 needs { std.sys.Stdio } {
    try { let _ = limited(200)?; 0 } catch { e => { std.sys.Stdio.eprintln("app: $e"); 1 } }
}
```

- Anything outside the program is a service. Functions name what they use in `needs`; roots (`main`, tests) supply implementations with `provide { L } { .. }`. Helpers must declare `needs` to get authority (`service_wiring`).
- `provide { S.Live, S.Auth, S.Log }` puts `S.Log` closest to the body. A wrapping layer is `layer S.Wrap: S needs { S } { .. }`; a trailing `..` delegates omitted operations to the outer `S`.
- `provide { std.sys.Host }` is roots-only and bundles Fs, Clock, Process, Net, Unix, Dns, Poll, Signals, Env, Stdio, Tty, Random, and TlsRoots — but not `std.os.Libc` or `std.tasks.*`. Prefer the narrowest service you need. A composite `layer` groups layers under one name.
- Stateful layers can take `view`/`move` parameters (`mut` is refused), declare `fails { .. }`, bind `let` steps, and register `defer`/`errdefer` cleanup.
- Common test layers:
  - Clock: `std.sys.Clock.{Fixed, Test}`
  - Stdio: `std.sys.Stdio.{Null, Capture}`
  - Filesystem: `std.sys.MemFs`
  - Random: `std.sys.Random.Fixed`
  - Network + clock + poll tests: `std.sim.NetEnv` (provide after `std.sim.SimTapeStore`, `std.sim.SimClockStore`, and `std.sim.SimNetStore`)
  - Logs: `provide { std.Log.Sim }` captures `std.Log`; inspect `std.sim.Log.{records, events, spans, drain, clear, len}`
- An eligible default layer (non-zero-op, stateless, parameterless, infallible, no `let`/`defer` cleanup) is wired automatically when `main` declares `needs { Service }`; tests still use `provide`.

## Ownership rules (no lifetime syntax)

| Param | Meaning |
|---|---|
| `x: T` | read borrow |
| `mut x: T` | exclusive borrow; may write |
| `move x: T` | takes ownership (sinks like `Vec.push` store by `move`) |

- A borrow ends at the holder's last use. While a view is live, writes to its place are blocked, but sibling fields stay writable.
- `let r = rows[i]` views the element (no copy); `rows[i].n = ..` writes in place. Copy out of an element instead of moving (`move v[i]` is refused — use `std.Vec.take` or `std.Vec.replace`).
- `let .Some(v) = x else { .. }` consumes `x`; `if x is .Some(v)` borrows it. Returned views must come from parameters or globals (`from { a, b }` sets the ceiling); locals cannot escape (`view_escapes`). Arena slices live only inside `provide { std.mem.Arena } { .. }`.
- Slices borrow; use `.to_owned()`/`.clone()` to keep an owned copy. Mutating a local initialized from a literal or constant makes it owned; reassigning an interpolated string onto a local copied from a borrowed `str` needs `let cur = s.clone()` first.
- **Clone ladder**: (1) borrow (`view`, `get_view`, `view_of`/`view_of_mut`, `v[i]`) → (2) `move` into a sink → (3) `.to_owned()`/`.to_vec()` to own a view → (4) `.clone()` to duplicate an owner. `as_*` borrows, `to_*` copies, `into_*` consumes, `from_*` constructs.
- Taking an owning or linear value from a borrowed place needs `.clone()`. A returned read-only slice cannot be written through; use `.view_of_mut()` or `.slice_mut()`.
- `match move` on a recursive enum deep-clones extracted owning fields (repeated pops can be `O(N^2)`); use `Box<T>` (`.take()`) or a `Vec` index arena.
- **Linear types** are consumed exactly once. Examples include `std.os.Fd`, `std.os.DirFd`, `Shared<T>`, `std.tasks.Task<T, E>`, channels, and `kv.KvDb`.
  - Release: `defer`/`errdefer`, or `close(move x)`
  - Swap slots: `std.mem.take(mut x)`, `std.mem.replace(mut x, move v)`
- There are no hidden clones:
  - `Vec.get`, `Map.get`, `Map.lookup`, and `std.json.Value.get` clone on a hit
  - borrow instead with `get_view` or `get_view_str`
  - prefer `append_move`/`append_copy` over `append_cloned`
  - reuse containers with `.clear()` (keeps capacity)
- `?Discard` accepts linear values: `Vec.new_linear<T>()`, `push_linear`/`pop_linear`, and `drain_with`.

## Concurrency

```blood
fn work() -> u64 { 1 }
fn a() -> u64 { 1 }
fn b() -> u64 { 2 }
fn slow() -> u64 { 1 }

fn concurrency_demo(ms: i64, items: [u64]) -> () needs { std.tasks.Tasks } fails { std.tasks.Timeout } {
    scope(max_concurrency = 8) {   // joins on exit; waiting forks may run queued work (N must be a literal)
        let t = fork { work() }    // -> linear std.tasks.Task<u64, NoError>
        let _ = t.join()           // Result<u64, NoError>
        let u = fork { work() }
        let _ = u.join_ok()        // u64
        let v = fork { work() }
        v.cancel()                 // consumes the linear Task
        let _ = all { a(), b() }   // failure cancels and joins siblings, then propagates
        let _ = race { a(), b() }  // first result wins; race_ok = first success
        let _ = with_timeout(std.time.millis(ms)) { slow() }  // fails std.tasks.Timeout
    }
    let _ = std.tasks.par_map(items, { x => x + 1 })  // keeps order; also par_for, par_map_dynamic,
                                                     // and par_for_chunks_mut
}
```

- Task code declares `needs { std.tasks.Tasks }`. At a root (`main` or a test), wire `provide { std.tasks.PoolTasks } { .. }` for OS threads (inline with `width() == 1` on wasm32). `std.tasks.Tasks.Deterministic` runs fibers on `--engine vm` with virtual time (`--replay` tokens).
- `scope(max_concurrency = N)` requires an integer literal `N`; use `std.tasks.for_n_bounded` for a runtime limit.
- `all` joins arms into a tuple; a failure cancels and joins siblings, then propagates. `race` returns the first result and cancels/joins the rest; `race_ok` waits for the first success, or returns the first error.
- `with_timeout(d)` takes a `std.time.Duration` (for example `std.time.millis(ms)`) and fails `std.tasks.Timeout`; cancellation wakes `sleep`, channel operations, waits, and socket waits (not `Semaphore.acquire`, `Latch.wait`, or `Barrier.wait`).
- Workers capture only `Shareable` values and reach only shareable state/services (`Mutex`, `Atomic`, channels, most `std.sys` I/O), not `std.os` or raw C calls (thread-safe C must be `shareable extern service`).
- `std.sync.Mutex<T>` is inline and linear; re-entry or poisoning traps, and a failure unlocks:
  - `Mutex.new(move v)`
  - `m.with { mut v => .. }`
  - `into_inner(move m)`
- `std.sync.Atomic<T>`:
  - `Atomic.new(move v)`
  - `load(order)`
  - `store(value, order)`
  - `fetch_add(value, order)`
  - `compare_exchange(expected, desired, ok_order, fail_order) -> (T, bool)`
  - `into_inner(move a)`
  - Ordering constants: `std.sync.Ordering.{Relaxed, Acquire, Release, AcqRel, SeqCst}`
  - `Shared.new_atomic<u64>(0)` escapes scopes
- `std.sync.Shared<T>` is linear atomic reference counting:
  - construct / share: `Shared.new(v)`, `x.share()` inside `fork { .. }`, `new_mutex(v)`
  - read: `with(f)`, `with_mutex(f)`, `try_with_mutex(f)`
  - release: `release`, `release_mutex`, `release_atomic`, `release_with(move x) { move v => .. }`
- `std.sync.Channel<T>` is a linear MPMC FIFO (`T: ?Discard + std.Portable`):
  - create: `Channel.new(cap)` (`0` = unbounded)
  - `try_send(move item)` -> `.Ok(())` or `.Err(.Full { item } | .Closed { item })`
  - `try_recv()` -> `.Ok(item)` or `.Err(.Empty | .Closed)`
  - `send(move item)` blocks and returns a `Result`; `recv()` blocks and fails `ChannelClosed`
  - `Channel.close(ch)` borrows the handle and wakes waiters
  - consume: `Channel.release(move ch)`, `close_drain(move ch) { move item => .. }`, `into_vec(move ch)`
  - sinks: `ch.sink()`, `Sink.share(s)`, `Sink.close(s)`, `Sink.release(move s)` (the last sink closes)
- Cancellation:
  - `std.tasks.scope_token() -> CancelToken`
  - `CancelSource`: `new`, `token`, `share`, `cancel`, `close`
  - `CancelToken`: `is_cancelled`, `cancel`, `wait`, `wait_timeout`

## Testing

```blood
fn greet(name: str) -> str { "hello, $name" }

test "greets" { assert greet("blood") == "hello, blood" }

fn round_trip() -> str needs { std.sys.Fs } fails { std.sys.IoError, std.Malformed } {
    std.sys.write_text("x", "hi")?
    std.sys.Fs.read_text("x")?
}

test "rt" (seed: u64) { provide { std.sys.MemFs } { assert round_trip()? == "hi" } }

fn double(n: u64) -> u64 { n + n }

test "fuzz me" (seed: u64, mut t: std.Tape) {
    let n = t.pick(100)        // input drawn from the tape; VM default, also native/release
    assert double(n) == n + n  // failures print a --replay token; VM shrinks failed asserts
}
```

- `(seed: u64)` runs seeds 0–7. Attributes: `@tag("slow")`, `@skip("why")`, `@timeout(ms: 500)`, `@target(os: "macos")` (also `linux`, `windows`, `wasm`).
- `assert` shows both values in tests (for `==`) or uses `std.test.Asserts` (`needs`/lexical `provide`); otherwise it traps.
- `dbg(expr)` returns its value and prints to stderr (with file:line when available on native); it is silent in `--release`, on Wasm, with `--emit ir`, and in `blood build` without `--dev`.
- `std.r#test.TempDir` is linear; its method table is in Everyday std. `provide { std.sys.MemFs }` runs `std.sys.Fs` in memory; owned `std.r#test.MemFs.new()` has `write`, `read_text`, `list`, `remove_tree`.
- Test layers: `std.sys.Clock.Test`, `Env.Test`, and `Stdio.Capture` provide fresh state per `provide`; steer them through `Clock.TestControl`, `Env.TestControl`, and `Stdio.CaptureControl`.
- `pkg/verify`:
  - Properties: `verify.property(seed: 494, trials: 200) { mut t => prop(t.draw<u64>()) }` (the body returns a `bool`).
  - Models: `verify.spec<M, S, A>(model)` with drivers `explore`, `liveness`, `conform`, and `linearizable`; inspect results with `proof.assert_ok()`. `verify.ReachTracker.new()` catches vacuous passes.

| Flag group | Flags |
|---|---|
| Filter | `-k TEXT`, `--exact`, `--tag A`, `--skip-tag A`, `-x`/`--fail-fast` |
| Scope / list | `--all-reaching`, `--list` |
| Rerun / report | `--failed`, `--last`, `--slowest N` |
| Seeds / fuzz | `--seed N`; `--seeds N` or `START:COUNT`; `--fuzz N` or `Ns`; `--replay TOKEN` (alone); `--trials N`; `--shrink-probes N` |
| Engine / trace | `--engine vm` or `native`; `--trace TEST|TOKEN` (a switch; pass TEST or TOKEN positionally) |
| Checks | `--guard[=underflow]`, `--asan`/`--tsan`/`--ubsan`, `--timeout SEC|TEST=SEC` |
| Build / output | `--dev`/`--release`, `--show-output`, `--update`, `--offline` |

## Packages & manifests

```blood
// package.blood
Package {
    name: "app"
    entry: "app.main"                       // blood run default
    deps: [
        Dep { name: "regex", source: .Blood }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    test_deps: [Dep { name: "verify", source: .Blood }]
    grants: [Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }]
}
```

- Only `name` is required. Sources: `.Blood` (fetched at the compiler's release tag), `.Path { path: "../shared" }`, `.Git { url, tag|branch|rev, path? }`. `package.lock` pins contents.
- `caps` limits host access (`[]` = none; omitted = all locally, none when fetched): `.Fs .Net .Process .Env .Stdio .Tty .Clock .Random .Db .Scheduler`. Tests use separate `test_caps`. `caps` cannot block access passed by a caller's `needs { std.sys.Env }`.
- Root `Grant` entries require `source` (`.Blood` or `.Git { url, path? }`); transitive access needs a `Grant` whose `via` starts at a direct dependency. Direct deps can't have a `Grant`; fetched `grants` are ignored. Every `via` hop must stay in the target's prod/test scope and own its locked revision; a parent forwarding `allow_ffi` must hold it (the penultimate hop of a matching same-scope root `Grant` is exempt). C code needs `ffi`, `allow_ffi`, or `allow_callbacks`. Search first-party packages with `blood pkg search [QUERY]` and preview with `blood pkg add NAME --dry-run`.
- Direct references to packages not in `deps`/`test_deps` are rejected (`undeclared_dep`).
- `Workspace { members: ["app", "pkg/*"] }`; `toolchain: "X.Y.Z"` pins the compiler in `workspace.blood` or a standalone `package.blood` (`blood toolchain use X.Y.Z`).
- Tests live in sibling `*_tests.blood` files; builds skip them by default. If the manifest declares `batches`, add a `Batch` entry such as `Batch { name: "tests", marks: [.Test, .Leaf], include: [...], exclude: [...] }` to claim them (`*` crosses subfolders; first match wins).
- There is no central registry: push to Git, tag a release, and depend on `github:owner/repo@v1.0.0`.

## FFI

```blood
// package.blood
Package {
    name: "ffi_demo"
    ffi: Ffi { symbols: ["*"] }            // exact or trailing-* symbol forms
}
```

```blood
// src/ffi_demo.blood
namespace ffi_demo

extern service SDL { fn delay(ms: u32) = "SDL_Delay"; }
@export("c_add") pub fn add(a: i32, b: i32) -> i32 { a + b }
@repr(C) @derive(Copy) pub struct Rect { x: f32, y: f32 }
```

- `extern service Name { fn op(p: T) -> R = "c_symbol"; }`; write `shareable extern service` to call from workers (thread-safe C only). External FFI deps need `Dep { allow_ffi: true }` or a root `Grant { via, source, allow_ffi: true }`; callbacks go in `allow_callbacks`.

**C ABI mapping:**

| Declaration | C ABI |
|---|---|
| `x: [T]`, `mut x: [T]` | `(ptr, size_t)` |
| `@ptr x: [T]`, `@ptr mut x: [T]`, `@ptr x: Option<[T]>` | flat `T *` (`.None` = `NULL`) |
| `s: S` (flat `@repr(C)` struct/enum) | `const S *` |
| `mut s: S` | `S *` |
| `move s: S` | by value (`@repr(transparent)` is by value unless `mut`) |
| `mut x: T` (int, float, `bool`, fieldless `@repr` enum) | `T *` out-param (no `std.Unsafe`); `Option<T>` is refused here |

- `std.ffi.CStr` is a NUL-terminated C string: `c"..."` is static; `from_str`/`from_bytes` need an `std.mem.Arena` and reject NUL with `Malformed`.
- Handles: `@repr(transparent) struct H { priv raw: u64 }`. A C NULL traps, so wrap it in `Option<H>`.
- `fails { std.os.Errno }` maps negative C return values to errors. `std.ffi.Ptr`/`MutPtr` reads, writes, and arithmetic need `std.Unsafe`.
- `@export("f")` is non-generic and has no `fails`; use `--emit-header` to declare the C side.
- `@derive(abi.C)` prints C11 (`c_decl`, `c_header`). `@derive(bind.Pack)` provides:
  - `v.pack(mut out)`
  - `bind.reader(b)?`
  - `bind.Pack.unpack(b, mut r)?` (canonical varints; ZigZag for signed)
  - `bind.finished(b, r)?`
- Prebuilt native archives: `Ffi.archives: [Archive { target, url, sha256 }]` (`https://` `.tar.gz`/`.zip`; fetched and verified on demand). Linux musl targets use canonical triples (`x86_64-unknown-linux-musl`, `aarch64-unknown-linux-musl`).
- `Ffi.links` replaces the legacy `Ffi.{common,macos,linux,windows}` sections with per-target `Link` entries (same fields; optional `target`, omitted = all: OS word, Apple, or canonical triple). Legacy keys still parse; migrate with `blood rewrite --pass ffi-links --apply`.
- A C-held buffer is freed after its last use; keep it alive to block end with `defer keep(v)` and `priv fn keep<T>(_v: T) {}`.
- WebAssembly: `blood build app.main --target wasm32-wasip1 -o app.wasm` (WASI supports `std.sys.Stdio` only). SIMD128 is on by default; `--wasm-stack-size BYTES` sets the shadow stack; `--rt-prefix` is native-only (rejected on Wasm). After a trap the instance is retired — discard and recreate it (don't call `blood_free` unconditionally in `finally`).

## Everyday std (condensed)

### `str` and `std.text`

| API | Signature / note |
|---|---|
| `.len()`, `.is_empty()` | `-> u64`, `-> bool` |
| `.byte(i)` | `i: u64 -> u8` |
| `.starts_with(s)`, `.ends_with(s)`, `.contains(s)` | `-> bool` |
| `.find(s)`, `.find_from(s, from)` | `-> u64 fails { NotFound }` |
| `mut .push(s)` | Appends a `str` (no `+` on strings) |
| `.trim()` | Returns an owned `str` (exception to the `to_*` rule) |
| `.trim_view()` | Returns `view str` |
| `.split(s)`, `.lines()` | `-> Vec<str>` |
| `.replace(a, b)` | `-> str` |
| `.chars()` | Iterates `u32` code points |
| `.floor_char_boundary(i)` | `-> u64` |
| `std.text.show<T: Show + ?Discard>(T)` | `-> str` |
| `std.text.join(parts, sep)` | `Vec<str>, str -> str` |
| `std.text.push_u64(mut s, n)`, `std.text.push_i64(mut s, n)` | Append decimal text |
| `std.text.split_views(s, move sep)` | `-> Vec<view str>` |
| `std.text.from_utf8(Vec<u8>)`, `std.text.from_utf8_slice([u8])` | `-> str fails { Malformed }` |
| `std.text.from_utf8_lossy(bytes)` | Invalid bytes become U+FFFD |

### `std.bytes.Bytes`, `Reader`, and `Vec<u8>`

`Bytes` is the growable byte buffer and auto-borrows as `[u8]`.

| API | Signature / note |
|---|---|
| `Bytes.new()`, `Bytes.with_capacity(n)`, `Bytes.zeroed(n)` | Constructors |
| `.push_byte(u8)`, `.push_str(str)`, `.push_bytes([u8])` | Mut append |
| `.push_u64(u64)`, `.push_i64(i64)` | Append decimal text |
| `.push_u{16,24,32,64}_{le,be}` | Append raw bytes |
| `.resize(n, fill)`, `.clear()`, `.truncate(n)` | Mutate length |
| `.view_of()`, `.slice_mut(a, b)` | `-> [u8]`; borrow / mutable slice |
| `.to_str()`, `.to_str_range(a, b)` | Validate UTF-8; fail `Malformed` |
| `.into_str(move b)` | Validates, reuses storage (zero copy); fails `Malformed` |
| `.into_vec(move b)`, `Bytes.from_vec(move v)` | Zero copy |
| `Reader.new(src)` | Zero-allocation `Copy` reader over `[u8]` |
| `.u8()`, `.u{16,32,64}_{le,be}()`, `.take(n)`, `.skip(n)` | Return `Option`; `take -> Option<[u8]>`, `skip -> Option<()>` |
| `.pos()`, `.remaining()` | `-> u64` |
| `Vec.new<u8>()`, `Vec.with_capacity<u8>(cap)` | Write bytes directly into `Vec<u8>` |
| `.push(u8)`, `.push_bytes([u8])`, `.push_u{16,32,64}_{le,be}`, `.put_u{16,32,64}_{le,be}(at, x)`, `.push_hex(x, width, std.enc.Case)` | Append/overwrite bytes (`resize_u8(n, fill)` changes length) |

### `Vec<T>`

| API | Signature / note |
|---|---|
| `[]`, `Vec.new<T>()`, `with_capacity(n)`, `filled(n, x)` | Constructors; `filled` requires `T: Clone` |
| `.len()`, `.is_empty()`, `.contains(x)` | `-> u64`, `-> bool`, `-> bool` |
| `.push(move x)`, `.pop()` | `pop -> T fails { NotFound }` |
| `.get(i)` | `-> T fails { NotFound }`; clones |
| `.get_view(i)`, `.get_cloned(i)` | `Option<view T>`, `Option<T>` |
| `.view_of()`, `.view_of_mut()` | `-> [T]` borrow |
| `.slice(a, b)`, `.slice_mut(a, b)` | `slice -> Vec<T>` (allocates); `slice_mut -> [T]` |
| `.remove(i)?`, `.swap_remove(i)?` | Both `-> T fails { NotFound }`; `swap_remove` moves the last item into place |
| `.sort()`, `.sort_by(cmp)`, `.retain(f)` | In place; fail when the callback fails |
| `.clear()`, `.truncate(n)`, `.reserve(spare)` | Mutate; reuse with `.clear()` keeps capacity |

### `Map<K, V>`, `Set<T>`, `OrderedMap`

Prelude types; `K`/`T: Eq + Hash`. `Map` keeps insertion order until `.remove`; `.shift_remove` preserves it.

| Operation | `Map<K, V>` | `Set<T>` |
|---|---|---|
| construct | `Map.new<K, V>()` | `Set.new<T>()` |
| insert | `mut .insert(move k, move v)` | `mut .insert(move x) -> bool` |
| remove | `mut .remove(K) -> Option<V>` | `mut .remove(x) -> bool` |
| remove, keep order | `mut .shift_remove(K) -> Option<V>` | `mut .shift_remove(x) -> bool` |
| contains / len | `.contains(K)`, `.len()` | `.contains(x)`, `.len()` |
| get (clones) | `.get(K) -> V fails { NotFound }`, `.lookup(K) -> Option<V>` | — |
| borrow | `.get_view(K) -> Option<view V>`, `.get_view_str(str)` | `.items_view() -> [T]` |
| keys / iterate | `.keys_view() -> [K]`, `.for_each((K, V) -> () fails E) fails E` | `.for_each` |

- `std.OrderedMap<K, V>`: like `Map`, but keeps order on `.remove`; borrow with `key_view_at(i)` / `value_view_at(i)`.
- Use `std.SecureMap<K, V>` for untrusted keys.

### `std.num`

| API | Signature / note |
|---|---|
| `parse_u64(s)`, `parse_i64(s)` | `-> integer fails { Malformed, std.Overflow }` |
| `parse_f64(s)` | `-> f64 fails { Malformed }` |
| `min(a, b)`, `max(a, b)`, `clamp(x, lo, hi)` | `-> T` (`T: Ord`) |
| `to_u64()`, `to_i64()`, `to_u8()`, `to_f64()` | Scalar conversion methods |

### `Option<T>` and `Result<T, E>`

| Type | API / behavior |
|---|---|
| `Option<T>` | `.Some(v)`, `.None`; `.is_some()`, `.is_none()`; `o ?? fallback`; with `move o`: `.unwrap_or(move fallback)`, `.map(f)` (fails like `f`) |
| `Result<T, E>` | `?` propagates; `.is_ok()`, `.is_err()`; with `move r`: `.ok() -> Option<T>`, `.err() -> Option<E>` |

### `std.sys.Fs`

Needs `std.sys.Fs`; in `Host`. All operations fail `std.sys.IoError` except `close_quiet` (which drops it); `read_text` also fails `Malformed`.

| Operation | Signature / note |
|---|---|
| `read_text(path)` | `-> str` |
| `read(path)` | `-> Vec<u8>` |
| `read_into(path, mut bytes)` | Appends the file into `Bytes` |
| `write(path, bytes)` | `Vec<u8>` |
| `std.sys.write_text(path, text)` | Free function |
| `list(path)` | `-> Vec<std.sys.DirEntry>` |
| `exists(path)` | `-> bool` |
| `make_dir_all(path)` | Creates directories |
| `open(path, std.sys.OpenHow)` | `-> std.os.Fd` |
| `close_quiet(move fd)` | Drops cleanup error |

### `std.sys.Stdio`, `Env`, `Process` and `std.os`

`Stdio`/`Env`/`Process` are in `Host`; `std.os` needs `std.os.Libc`, which is not in `Host`.

| API | Signature / note |
|---|---|
| `Stdio.eprintln(str)` | Writes stderr; drops errors |
| `Stdio.write_out([u8])` | Fails `std.sys.IoError` |
| `Stdio.read_in(mut Bytes)` | `-> u64` (0 = EOF); fails `IoError` |
| `Stdio.read_all_bytes(cap)` | `-> Bytes`; fails `IoError` |
| `Env.var(str)`, `Env.arg(u64)` | `-> Option<str>` |
| `Process.run(std.sys.command(str))` | `-> std.sys.Output fails { IoError, std.sys.Nonzero }` |
| `Process.spawn_io` | Does not wait |
| `std.os.args()` | `-> Vec<str> needs { Env }`; program name excluded |
| `std.os.print(str)`, `std.os.eprint(str)` | Need `std.os.Libc`; fail `std.os.Errno` |
| `std.os.env(str)` | Needs `std.sys.Env`; fails `NotFound` |

### `std.json`

| API | Signature / note |
|---|---|
| `encode<T: std.Json>(x)` | `-> str` |
| `decode<T: std.Json>(s)` | `-> T fails { std.json.Bad }` |
| `Cursor.new([u8])` | `-> Cursor` |
| `Cursor.field(str)` | `-> Cursor fails { std.json.Bad }` |
| `Cursor.as_u64()` | `-> u64 fails { std.json.Bad }` |

### `std.path`

| API | Signature |
|---|---|
| `join(dir, name)` | `-> str` |
| `parent(p)` | `-> str fails { NotFound }` |
| `normalize(p)` | `-> str` |
| `relative(base, p)` | `-> str` |
| `OsPath.from_str(s)` | `-> OsPath` |

### `std.r#test.TempDir`

| API | Signature / note |
|---|---|
| `new()`, `with_prefix(p)` | `-> TempDir needs { Env, Fs } fails { IoError }` |
| `new_in(base, p)` | `-> TempDir needs { Fs } fails { IoError }` |
| `.path()` | `-> str` |
| `.join(rel)` | `-> str fails { IoError }` |
| `.close(move t)` | Removes tree (needs `Fs`); fails `IoError` |
| `.close_quiet(move t)` | Removes tree; drops error |
| `.keep(move t)` | `-> str`; leaves the tree in place |
| `provide { std.sys.MemFs }` | In-memory `std.sys.Fs` |

Full list: `blood guide std` or `blood map --sig 'std.*'`.

## Operator precedence (tightest first)

```
unary          -x !x ~x
* / %
+ -
<< >>
&
^
|
< <= > >=
== !=
is
&&
||
??              (right-associative)
=               (right-associative)
```

Most operators are left-associative; `??` and `=` are right-associative. Compound assignments (`+= -= *= /= %= |= &= ^= <<= >>=`) work on locals and `mut` places. A line starting with `-x` or `|x|` begins a new statement; add a space (`- x`, `| x`) to continue the previous line.

## Keywords

- Hard keywords: `namespace priv fn struct enum const test requires ensures mut move let if else match loop for continue while return break self Self true false is _`. Reserved keywords: `region`, `recur`, and `test` (escape with `r#`, e.g. `r#region`, `r#test`).
- Contextual keywords (also valid as identifiers): `view in where from needs fails catch extern service layer bundle default trait impl type linear defer errdefer shareable pub prop`.
- Head words (special in head position, usable as ordinary identifiers): expression heads `assert fail try provide scope fork all race race_ok with_timeout quote`; type heads `dyn buf simd String Substring` (there is no `String`/`Substring` type; use `str` or `std.bytes.Bytes`).

## Top gotchas

1. `let` is mutable; `let mut` is refused (`old_syntax`). `mut` and `move` belong on parameters and call sites.
2. Integer overflow traps even in release. Use `@overflow(wrap)` or `wrapping_add` to opt out.
3. There is no `as`: `x.to_u8()` wraps (`300i64.to_u8() == 44`); floats saturate and NaN becomes 0.
4. `%` takes the left operand's sign (`-7 % 3 == -1`); `/` truncates toward zero.
5. `Vec.get`, `Map.get`, and `json.Value.get` clone on a hit — use `get_view` or `v[i]` to borrow.
6. `s[a..b]` borrows (a view); use `.to_owned()`/`.clone()` to keep an owned `str`. `s.trim()` returns an owned copy.
7. `move v[i]` is refused; use `std.Vec.take(mut v, i)` or `std.Vec.replace(mut v, i, move x)`.
8. `let .Some(v) = x else { .. }` consumes `x`; `if x is .Some(v)` borrows it (write `if move x is .Some(v)` to consume).
9. `/* … */` comments and bare `Some(x)`/`Ok(x)` expressions are refused; write `//` and `.Some(x)`.
10. There are no guaranteed tail calls: recursion needs `loop` + `continue(..)`.
11. Trailing-brace closures in `if`/`while`/`for`/`match` headers need parentheses (parenthesize the callback or the call). Stored `fn(T) -> R` values cannot capture or have `needs`/`fails`/`requires`.
12. `"$user.name"` interpolates `user` and then prints the literal `.name`; write `"${user.name}"`.
13. `Map`, `Set`, and `OrderedMap` are unseeded (HashDoS risk); use `std.SecureMap` for untrusted keys.
14. Traps skip `defer`/`errdefer`. A `defer` action cannot jump out (`return`/`break`/`continue` or `Option`/`Result` `?`), but `defer close(move fd)?` can propagate a cleanup error on normal exit.
15. Never derive `Clone` or `impl` structural traits (`std.Clone`, `std.Copy`, `Discard`): `.clone()` is built in and structural. `region`, `recur`, and `test` are reserved (`r#region`, `r#test`); `copy` and `as` are retired syntax, and `copy`/`clone` are reserved method names.
16. Taking an owning or linear value from a borrowed place needs `.clone()`; writing through a returned read-only slice is refused — use `.view_of_mut()`/`.slice_mut()`.
17. Bare `{ name }` field patterns bind a local even if `name` is a `const` or unit variant; write `{ CONST: CONST }` to match one.
