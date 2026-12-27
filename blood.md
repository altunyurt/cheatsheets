# Blood Cheatsheet

Compact reference for the Blood language (pre-alpha — no backward compatibility before 1.0; verified against 0.0.25).
Sources: https://blood-lang.org/ · https://github.com/anomalyco/blood · offline: `blood guide <topic>`

## Tooling

```sh
blood new app && cd app        # scaffold (--lib, --workspace); needs Clang 16+
blood check                    # typecheck whole checkout (also: blood check FILE)
blood test [TARGET...] [-k TEXT] [--tag A | --skip-tag B] [--all-reaching] [--exact] \
           [--dev|--release] [--guard|--asan|--tsan|--ubsan] \
           [--seed N | --seeds N|START:COUNT | --fuzz N|Ns | --replay TOKEN] \
           [--engine vm|native] [--trace] [--list] [--failed|--last] \
           [--show-output] [--update] [--slowest N] [--timeout SEC]
blood lint [--fix [--dry-run]] [--dead] # lexicon/naming/dead-code lints
blood build [ENTRY] [-o OUT] [--dev|--release] [--opt 0..3|s|z] [--lto off|thin|full] \
            [--pgo off|generate[=DIR]|use=PATH] [--emit exe|dylib|cdylib|staticlib|ir] \
            [--emit-header H] [--target TRIPLE] [--asan|--tsan|--ubsan]
blood run [ENTRY|FILE.blood] [-- ARGS...]
blood guide [topic]            # offline cards: language ownership effects bytes concurrency
                               #   testing ui perf ffi style naming traps packages std upgrading
blood show --sig|--docs SYM    # one definition (e.g. std.sys.Fs.read_text); --callers
blood map --sig 'std.text.*'   # public signatures; --kind fn|type|trait|impl|test
blood pkg add csv | github:owner/repo@v1.0.0   # then: blood pkg lock
blood pkg remove NAME | update [NAME] | fetch | why NAME | info NAME
blood update [--check]         # install latest compiler; blood toolchain use|install|list X.Y.Z
blood rewrite --to X.Y.Z [--from A.B.C] [--apply]  # migrate API/syntax between versions
blood bench / blood profile / blood lsp
```

- Inner loop: `blood test` (checks selected tests + what they reach). Finish gate: `blood check` + `blood lint`.
- Traps: built binaries exit 101 on traps; uncaught failures exit 1; `blood test` exits 2 on zero matched tests.
- A "store" directory (`--db DIR`, `$BLOOD_DB`) backs every project; verdicts sync disk edits.

## Lexical basics

- Comments: `//` line, `///` doc above a definition. `/* … */` is **refused**.
- No semicolons: one statement per line (`;` optional, even after `namespace`).
- Numbers: `16_777_216`, suffixes when untyped (`0u8`, `5u64`, `1.5f32`). Char literals are ASCII typed by slot: `'\n'`, `','` — `let c: u8 = ','` (no `b'x'`).
- Strings: `"…"` with `$name` / `${expr}` interpolation (`${expr}` needs `Show`); `$$` = dollar; `r"…"`/`r#"…"#` raw; `"""…"""` block (strips closing indent, still interpolates). **No `+` on strings** — `s.push(t)`.
- `b"AB\x00"` is a fixed array `[u8; 3]`. `c"…"` is a static C string (`std.ffi.CStr`).
- Dot paths everywhere, never `::`. `@prelude` names resolve bare: `Vec Box Option Result Map Set Ordering NotFound Eq Copy Storable Shared Mutex Atomic`.
- `region`/`recur`/`copy`/`as` are reserved legacy words — escape as identifiers: `r#region`.

```blood
namespace shop.cart

/// A line item.
pub struct Line {
    sku: str
    qty: u64 = 1
}
const MAX_LINES: u64 = 100

let msg = "hi $name (${u.age + 1})"      // $name inserts name; ${..} any expression
let raw = r#"no \n escapes $name"#       // verbatim
let b: [u8; 3] = b":id"                  // byte array literal
```

## Declarations & visibility

```blood
pub fn Line.total(l: Line) -> u64 { l.qty * 3 }   // companion: l.total() is a method
let answer = 42;                                // NO 'let mut': let IS mutable
// (no 'var') — mut is for params & call sites only
const MAX: u64 = 100
type Id = u64
```

- `pub` exports an item/field; `priv` hides it (readable in-package, writable only in its namespace); **bare items are public for now** — the planned rule flips them to private, so write `priv` on new helpers.
- A `T.f` whose first parameter is `T` is a method. Constructors: `T.new`, `T.with_capacity(n)`, `T.from_*`.
- No imports: `namespace a.b` runs to the next `namespace` or end of file. A `priv fn` is visible to sibling files of its namespace/package by bare name; `priv fn T.f` is file-only.
- Refinement types: `type Percent = u64 where self <= 100`. `Percent(n)` traps on violation; `Percent.check(n) -> Option`.

## Types & the memory model

```
u8 u16 u32 u64 i8 i16 i32 i64 f16 f32 f64 bool str [T] [T; N] buf<T>
Vec<T> Box<T> Option<T> Result<T, E> tuples (A, B) view T simd<T, N>
```

- **Zero-RC**: heap storage has one owner; no hidden refcounts/CoW. `buf<T>` = 24B `{ptr, len, cap}` (`Vec` wraps one); `str` = 24B, ≤23B inline; `Box<T>` = 8B.
- **Ownership classes, declared once per type**: `@derive(Copy)` copies bitwise; `linear struct`/`linear enum` consumed exactly once; everything else **affine** (move or `.clone()`). Never derive `Clone` — `.clone()` is built in and `std.Clone` is structural.
- **Modes**: params are read borrows unless `mut` (exclusive) or `move` (takes ownership); repeat at call sites (`bump(mut n)`); dot receivers supply `mut` automatically (`v.push(x)`).
- **Views** (`view str`, `view T`, `[T]`) borrow storage, don't keep it alive; a returned view carries its origins, checked with **no lifetime syntax**.
- A value is freed after its **last use**, not block end. Recursive structs go through `Vec`/`Box`; recursive enums recurse directly (headerless cells, deep `.clone()`).

```blood
@derive(Copy) struct P { x: i64, y: i64 }
let a = P { x: 1, y: 2 }
let b = a                    // copy, silently
let muts: Vec<i64> = [1, 2, 3]
let c = muts.clone()         // explicit, visible deep copy
```

## Scalars

- Integer arithmetic (`+ - *`, unary `-`) **traps on overflow in dev and release** (`integer_overflow`). `/ 0`, `MIN / -1`, `MIN % -1` trap. Shift count ≥ width traps (`shift_out_of_bounds`).
- `@overflow(wrap)` per function: wraps `+ - *`, unary `-`, masks shift counts (`/` and `%` stay checked). Per-op: `checked_add` (fails), `wrapping_add` (wraps), `rotate_left`, `reverse_bits`, `swap_bytes` (uN only).
- `/` truncates toward zero; `%` takes the **left operand's sign** (`-7 % 3 == -1`).
- **No `as`**: `x.to_u64()`, `x.to_i64()`, `x.to_u8()`. Int→int conversions never trap — out-of-range wraps (`(-4i64).to_u64() == 18446744073709551612`). Float→int saturates: NaN → 0, out-of-range → nearest endpoint.
- Implicit widening exists **only** for unsigned comparisons and shift counts: `i < x` and `x >> i` work for `i: u32`, `x: u64`. Arithmetic and bitwise never widen.
- `>>` is arithmetic on signed, logical on unsigned.
- `== !=` dispatch through `std.Eq`, `< <= > >=` through `std.Ord` — the only operator traits. Arithmetic operators are non-overloadable builtins.
- `len()` is a method (`s.len()`, `v.len()`, `m.len()`); the old field form `s.len` still parses on str/slices.
- `std.u64.MAX`, `std.i64.MIN`; `std.num.min/max/clamp(move a, move b)`; `std.num.parse_u64(str) fails { Malformed, Overflow }`.

```blood
let n: u8 = 200
let wrapped = n + 100          // traps! integer_overflow (checked in every build)
let ok = n.wrapping_add(100)   // 44
let r = -7 % 3                 // -1: sign of the left operand
let x = 300i64.to_u8()         // 44: conversion wraps, never traps
```

## Strings & bytes

- `str` = owned UTF-8 (≤23B inline, else heap); `view str` borrows; `[u8]` auto-borrows from `str`, `Vec<u8>`, `Bytes`, `b"…"`.
- `s[a..b]` slices with optional bounds; on `str` must land on UTF-8 boundaries (`utf8_boundary` trap). `s[a..b]` **may allocate** as an owned `str` — write `let t: view str = s[a..b]` to guarantee a borrow. Use `to_owned()`/`.clone()` to keep one.
- `.trim()` returns an owned copy (exception to the `to_*` rule); `.trim_view()` borrows. `.split(str)->Vec<str>`, `.lines()`, `.replace(a, b)`, `.starts_with/ends_with/contains`, `.find(str)/.find_from(str, u64)->u64 fails { NotFound }`, `.chars()` (iterate `u32`), `.floor_char_boundary(u64)`.
- `std.text.show<T: Show>(T) -> str`; `from_utf8(Vec<u8>) / from_utf8_slice([u8]) -> str fails { Malformed }`; `from_utf8_lossy(d)` (U+FFFD); `push_u64/push_i64(mut s, u64|i64)`, `split_views(s, sep) -> Vec<view str>`.
- `std.bytes.Bytes` = growable byte buffer: `Bytes.new() / with_capacity(n) / zeroed(n)`, `push_byte/push_str/push_bytes/push_u64/push_i64`, `push_u{16,24,32,64}_{le,be}`, `resize(n, fill)`, `clear()`, `view_of() -> [u8]`, `slice_mut(a, b)`, `to_str()? fails { Malformed }`, `to_str_range(a, b)?`, `into_str(move b)?` (zero copy), `into_vec(move b)` (zero copy), `from_vec(move v)`.
- Collect untrusted bytes in `Bytes`, then `to_str()?` — never `push_byte` non-ASCII into a `str`.
- `std.bytes.Reader.new(src)` (zero-alloc over `[u8]`): `u8()`, `u{16,32,64}_{le,be}()`, `take(n)`, `skip(n)`, `pos()`, `remaining()`. `Writer.new()`: matching `push_*` + `push_hex`.
- Framing: `put_u32_be(at, x)` writes within `0..len()`. `b.consume(count)` drops a prefix, O(1).

## Collections

```blood
let v: Vec<u64> = []                       // typed by use; Vec.new<T>() explicit
let z = Vec.filled(8, 0u64)                // n copies
v.push(1)                                  // stores by move
v.append_move(mut more)                    // O(1) steal
let x = v[i]                               // borrow, traps bounds_check
let x = v.get(i)?                          // clones, fails { NotFound }
let x = v.get_view(i)                      // Option<view T>, borrows
let x = v.get_cloned(i)                    // Option<T>, clones
v.retain { x => x % 2 == 0 }               // filter in place (v.filter clones)
for x in mut v { x += 1 }                  // edit in place
for x in move v { use(x) }                 // drain, consumes
let s: [u64] = v.view_of()                 // borrow whole Vec (view_of_mut for mut)
v.truncate(n) v.clear() v.reserve(spare) v.sort() v.sort_by { a, b => a.n.cmp(b.n) }
v.remove(i)? v.swap_remove(i)?             // remove shifts; swap_remove fills with last
v.slice(0, 2) v.slice_mut(0, 2)            // clone slice / borrow mut slice
std.Vec.replace(mut v, i, move x)          // swap a slot (move v[i] is refused)
std.Vec.take(mut v, i)                     // take out, leaves default
```

- `Map<K, V>` / `Set<T>` (prelude; `K: Eq + Hash`; insertion order until `.remove`): `Map.new()`, `mut .insert(move k, move v)`, `mut .remove(K) -> Option<V>`, `mut .shift_remove(K) -> Option<V>` (keeps order), `.contains(K)`, `.len()`, `.get(K) -> V fails { NotFound }` (**clones**), `.lookup(K) -> Option<V>`, `.get_view(K) -> Option<view V>` (`.get_view_str(str)`), `.keys_view() -> [K]`, `.for_each((K, V) -> () fails E) fails E`. `Set`: `Set.new()`, `mut .insert(x) -> bool`, `mut .remove(x)/.shift_remove(x) -> bool`, `.contains(x)`, `.items_view() -> [T]`, `.for_each`.
- `std.OrderedMap<K, V>`: keeps order on `.remove` (`key_view_at(i)`, `value_view_at(i)`).
- **`Map`/`Set`/`OrderedMap` are unseeded → HashDoS-able**: use `std.SecureMap<K, V>` (SipHash-1-3) for untrusted keys.
- `VecDeque`: `pop_front` instead of `Vec.remove(0)` (O(n) shift).
- Byte keys without cloning: `Map<Vec<u8>, V>` + `m.index_of_slice(data[a..b])?`.
- No `Vec.iter()`/`Map.iter()`: `for x in v`, `v.for_each(...)`, `m.for_each(...)`.

## Structs & enums

```blood
pub struct Row { n: u64, tag: str = "" }
let a = Row { n: 5 }               // defaults filled
let b = Row { n: 6, ..a }          // rest from a (moves non-Copy fields)
let c = Row { n }                  // shorthand: local n
let (n1, tag1) = (c.n, c.tag)

@derive(Copy, Eq, Show) pub enum Status { Open, Paid { at: u64 } }
@derive(Copy) pub enum Shape { Pt(u64, u64), Circle { r: u64 }, Empty }
let p = Shape.Pt(3, 4)             // positional variant
let s = .Pt(3, 4)                  // leading dot when type is known
let o: Option<u64> = .Some(42)     // sole named field sits at position 0
let e: Result<u64, TooBig> = .Err(TooBig { n: 9 })   // .Ok(v), .None — same rule
let m = .Note { tag: "ok", score: 1 }  // multi-field keeps braces
```

- `..old` copies the rest; variant fields may have defaults too. Struct can't contain itself inline: break cycles with `Vec`/`Box` (an enum may recurse).
- In a call, trailing labels fill one struct param: `list("ab", offset: 5)` = `list("ab", .{ offset: 5 })`. A label never names a parameter.
- `@derive(Copy, Eq, Ord, Hash, Show, Default, std.Draw, bind.Pack, cli.Command, abi.C, abi.Metal, std.SoA)` — never `Clone`. `@derive(Eq, Ord)` compares tags first. `std.SoA` emits `{T}.SoA` with per-field columns.
- `@repr(C|transparent|uN|iN)` for FFI layout; `@align(N)`; `size_of<T>()`, `align_of<T>()`.
- `Box<T>`: `Box.new(x)`, `.get()` (copies), `.view()`, `.set(x)`, `.take()`.
- Tuples: `(a, b)`, fields `.0`/`.1`, `match p { (a, b) => .. }`.

## Pattern matching

```blood
if x is .Some(v) { use(v) }             // is: binds payload for the true branch
if k is .A | .B { .. }                  // alternatives
let .Some(v) = x else { return }        // let-else must diverge (fail/break/continue/return)
match x {
    .Some(v) if v > 0 => v,             // guards: pure & read-only only
    .Some(_) => 0,
    .None => 0,                         // exhaustive; _ covers the rest
}
match (a, b) { (.Some(x), .Some(y)) => x + y, _ => 0 }   // match takes tuples, is doesn't
match move x { .Some(v) => use(v) }     // consume the payload
```

- No range/slice patterns. `..` rest works in braced patterns (`.Note { score, .. }`), not positional (`Pt(a, _)`).
- `is` binds tighter than `??`: `(a ?? .None) is .Some(_)`.
- `if x is .Some(v) && cond` binds `v` in `cond` too. Negated `||` patterns that bind are refused.
- On an owned local, `let .Some(v) = x else` **consumes** x; `if x is .Some(v)` borrows (write `if move x is .Some(v)`).
- `@derive(Eq, Ord)` types: `match` compares tags first.

## Control flow

```blood
let k = if c { x } else { 0 }          // if is an expression
let evens = [x for x in 0..n if x % 2 == 0]  // comprehension -> Vec; x: T binder optional; no map comprehensions
for i in 0..n { .. }                   // half-open; 1..=n inclusive
for x in xs { .. }                     // borrow
for x in mut xs { .. }                 // edit in place (no aliasing xs in body)
for x in move xs { .. }                // consume Vec, FIFO
for i in 0..n { .. } else { .. }       // for-else: runs when nothing matched
while cond { .. }
while step() is .Some(v) { .. }

loop (i: u64 = 0, acc: u64 = 0) {      // stateful loop = recursion without stack
    if i > n { break acc }             // break value is the loop's value
    continue(i + 1, acc + i)           // pass ALL state, in order (loop_arity_mismatch)
}
defer std.sys.Fs.close_quiet(move fd)  // runs on every structured exit, LIFO
errdefer cleanup()                     // only on failure; cannot fail itself
```

- Every loop path must end in `continue(..)`/`break`/`return` (`loop_fallthrough`); a loop with only `continue` is refused.
- Bare `break`/`return` yield `()`. `return` works inside `for`.
- `defer` body: no jumps out (`jump_out_of_defer`); traps **skip** defers. `defer close(move fd)?` propagates cleanup errors.
- **No guaranteed tail calls** — use `loop` + `continue(..)` for constant stack.

## Functions

```blood
fn f(x: T) -> U needs { S } fails { E } { .. }     // return type BEFORE needs/fails
fn scaled(a: i64, b: i64 = 0, c: f32 = 1.0) -> f32  // trailing defaults
fn contract(n: u64) -> u64 requires n > 0 ensures { r => r > 0 } { n * 2 }
pub fn main() -> u8 { 0 }                 // exit status; std.os.args()[0] = first arg (needs std.sys.Env)
```

- `needs { .. }`: services/bundles the body uses (never a layer/value/fn). `fails { .. }`: error types.
- `requires cond` / `ensures { r => cond }` are runtime contracts on free functions: `requires_violation` blames the caller, `ensures_violation` blames the callee. Feed the optimizer too.
- Untyped params/`<T>` = generics, monomorphized; type args infer from arguments and expected type; write explicit `<Line>` only when unconstrained.
- UFCS: `x.f(a)` resolves to any companion `f(x, a)` of `x`'s type. No trait methods on generics — bound them: `fn biggest<T: std.Ord + std.Copy>(move a: T, move b: T) -> T`.
- `plain <T>` on fn/impl/trait requires `Discard`; write `?Discard` to accept linear values. Struct/enum headers have **no** implicit `Discard`.
- Multiple results = tuples or `Result<T, E>`; no exceptions.

## Closures & function types

```blood
xs.filter { x => x.ok }                   // braces, not |x|
v.sort_by { a, b => b.n.cmp(a.n) }        // trailing block
v.sort_by { (a: Row, b: Row) -> Ordering => b.n.cmp(a.n) }
retry() { refresh() }                     // 0-arg trailing (write retry() {}, not retry {})
schedule({ => refresh() })                // 0-arg in argument position
let f: fn(u64) -> u64 = { x => x + 1 }    // stored closures can't capture
```

- Types: `A -> B` (read borrow, **right-associative**), `() -> R`, `(A, B) -> R`, `((A, B)) -> R`, `(mut T) -> R`, `(move T) -> R`, optional `from { x }` then `fails E`.
- A `T -> R` parameter is **second-class**: call it or pass it on; to store/return it declare `fn(T) -> R`.
- Capturing closures go straight into calls; they may not name failure sets (only `fails E` forwarding). Inline `Shared.with_mutex` callbacks may use `fail`/`?`.
- In `if`/`while`/`for`/`match` headers, parenthesize closures/calls: `if xs.any({ x => x > 0 }) { .. }`.
- `move` must be explicit in binders; unannotated params inherit `mut` from the expected slot.

## Errors

```blood
struct TooBig { n: u64 }

fn checked(n: u64) -> u64 fails { TooBig } {
    if n > 100 { fail TooBig { n } } else { n }
}
fn use(x: u64) -> u64 {
    let a = try { checked(x)? } catch { TooBig { .. } => 100 }
    a + (checked(x) ?? 100)
}
```

- `fail .NotFound`, `fail .Bad { code: 42 }`, `fail .Bad(42)` — type inferred from the unique `fails` variant.
- `?` propagates a failure; on `Option`/`Result` values returns `.None`/`.Err(e)` (same `E`). `??` defaults a failure or `.None` (**right-associative**).
- `try f()` turns one error type into `Result<T, E>`. `try { .. } catch { .. }`: arms are patterns (`E { .. } => v`, `|` joins, guards pure); cover everything or end `_ => ?`. A last arm `e => ..` catches the rest: one error type → `"$e"` prints it; several → `e` can only be re-raised (`fail e`).
- `main` may declare `fails { .. }`; uncaught failures print `blood failure:` and exit 1 — catch them to say more.
- Tests infer their `fails` rows. `catch` guards must be pure/read-only (`invalid_pattern_guard`).

## Services & effects

```blood
pub service Greeter default Greeter.Plain { fn greet(name: str) -> str; }
pub layer Greeter.Plain: Greeter { fn greet(name: str) -> str { "hi $name" } }
pub bundle Quiet = { std.sys.Clock.Fixed, Greeter.Plain }

test "clock" {
    provide { std.sys.Clock.Fixed } { assert std.sys.Clock.now() == 0 }
}
pub fn main() -> u8 needs { std.sys.Stdio } {
    try { let _ = checked(200)?; 0 } catch { e => { std.sys.Stdio.eprintln("app: $e"); 1 } }
}
```

- Anything outside the program is a service named in `needs`; `provide { L } { .. }` supplies the layer at a root (`main`, test). Helpers declare `needs` to get authority (`service_wiring`).
- Wrapping layers chain: `layer S.Wrap: S needs { S } { .. }`; `provide { S.Live, S.Auth, S.Log }` puts `S.Log` closest to the body; trailing `..` delegates omitted ops.
- Stateful layers: `view`/`move` params (`mut` refused), `fails { .. }`, `let` steps, `defer`/`errdefer` cleanup.
- `provide { std.sys.Host }` is roots-only (Fs, Clock, Process, Net, Env, Stdio, Random…). Prefer the narrowest service.
- Common layers: `std.sys.Clock.{Fixed, Test}`, `Stdio.{Null, Capture}`, `std.sys.{MemFs, SimNet}`, `Random.Fixed`.

## Ownership rules (no lifetime syntax)

| Param | Meaning |
|---|---|
| `x: T` | read borrow |
| `mut x: T` | exclusive borrow; may write |
| `move x: T` | takes ownership (sinks like `Vec.push` store by `move`) |

- **Loan ends at last use.** A live view blocks writes to its place; sibling fields stay writable.
- `let r = rows[i]` **views** (no copy); `rows[i].n = ..` writes in place. Copy out of an element, never move (`move v[i]` refused — use `std.Vec.take`).
- `let .Some(v) = x else { .. }` consumes `x`; `if x is .Some(v)` borrows.
- Returned views must come from params/globals (`from { a, b }` sets the ceiling); locals can't escape (`view_escapes`). Arena slices live only inside `provide { std.mem.Arena } { .. }`.
- Views don't keep buffers alive. Slices: keep `let t: view str = s[a..b]` annotations.
- **Clone ladder**: (1) borrow (`view`, `get_view`, `view_of`/`view_of_mut`, `v[i]`) → (2) `move` into a sink → (3) `.to_owned()`/`.to_vec()` (own a view) → (4) `.clone()` (duplicate an owner). `as_*` borrows, `to_*` copies, `into_*` consumes, `from_*` constructs.
- Taking an owning/linear part from a borrowed value needs `.clone()`; a returned read-only slice can't be written through — use `.view_of_mut()`/`slice_mut`.
- **Linear types** consumed exactly once: `std.os.Fd`, `std.os.DirFd`, `Shared<T>`, `Task<T, E>`, channels, `kv.KvDb`. Release via `defer`/`errdefer`, `close(move x)`. Swap slots: `std.mem.take(mut x)`, `std.mem.replace(mut x, move v)`.
- No hidden clones: `Vec.get`/`Map.get`/`json.Value.get` **clone** — use `get_view`. `append_cloned` → `append_move`/`append_copy`. Reuse with `.clear()` (keeps capacity).
- `?Discard` accepts linear values: `Vec.new_linear<T>()`, `push_linear`/`pop_linear`, `drain_with`.

## Concurrency

```blood
scope(max_concurrency = N) {   // joins on exit; waiting forks may run queued work
    let t = fork { work() }    // -> linear Task<T, E>
    let r = all { a(), b() }   // failure cancels + joins siblings, then propagates
    let r = race { a(), b() }  // first result wins; race_ok = first success
    let r = with_timeout(ms) { slow() }   // fails std.tasks.Timeout
    let ok = t.join(move t)?   // Result<T, E>; join_ok; cancel(move t)
}
std.tasks.par_map(items, f)    // order kept; par_for; par_map_dynamic(items, chunk_len, f); par_for_chunks_mut(items, chunk_len, f)
```

- Task code `needs { std.tasks.Tasks }`; `main` provides `std.tasks.PoolTasks` (OS threads; inline on wasm32). Tests on `--engine vm` run fibers with `SimClock` (virtual time, `--replay` tokens).
- Workers reach only `shareable` services/state: `Mutex`, `Atomic`, channels, most `std.sys` I/O — not `std.os`/C.
- `std.sync.Mutex<T>` (inline, linear): `Mutex.new(move v)`, `m.with { mut v => .. }`, `into_inner(move m)`. Re-entry/poison traps; failure unlocks.
- `std.sync.Atomic<T>`: `load/store/fetch_add/compare_exchange` + `std.sync.Ordering.{Relaxed,Acquire,Release,AcqRel,SeqCst}`; `Shared.new_atomic<u64>(0)` escapes scopes.
- `std.sync.Shared<T>` (linear atomic-RC): `new(v)`, `x.share()` inside `fork { .. }`, `with(f)`, `new_mutex(v)`/`with_mutex`/`try_with_mutex`, `release`/`release_mutex`/`release_atomic`/`release_with(move x) { move v => .. }`.
- `std.sync.Channel<T>` (linear MPMC FIFO): `Channel.new(cap)` (0 = unbounded), `ch.try_send(move item)` gives `.Ok(())` / `.Err(.Full { item } | .Closed { item })`; `ch.try_recv()` gives `.Ok(item)` / `.Err(.Empty | .Closed)`; `ch.send/recv` block, `recv() fails { ChannelClosed }`, `Channel.close(ch)` borrows handle and wakes waiters, consume via `Channel.release(move ch)`/`close_drain(move ch) { move item => .. }`/`into_vec(move ch)`. Sinks: `ch.sink()`, `Sink.share(s)`, `Sink.close(s)`, `Sink.release(move s)` (last sink closes).
- Cancel: `scope_token() -> CancelToken`, `CancelSource { new, token, share, cancel, close }`.

## Testing

```blood
test "greets" { assert greet("blood") == "hello, blood" }
test "rt" (seed: u64) { provide { std.sys.MemFs } { assert round_trip()? == "hi" } }
test "fuzz me" (seed: u64, mut t: std.Tape) {
    let n = t.pick(100)        // input drawn from the tape; runs only on --engine vm
    assert double(n) == n + n  // failures print a --replay token; VM shrinks asserts
}
```

- `(seed: u64)` runs seeds 0–7. Attributes: `@tag("slow")`, `@skip("why")`, `@timeout(ms: 500)`, `@target(os: "macos"|"linux"|"windows"|"wasm")`.
- `assert` traps without `std.test.Asserts`; in tests it shows both values. `dbg(expr)` returns the value, prints to stderr (stripped in release).
- `std.r#test.TempDir` (linear): `with_prefix("t")?`, `.path()`, `.join(rel)`, `close(move t)`. `provide { std.sys.MemFs }` keeps `std.sys.Fs` in memory; `Clock.TestControl`/`Env.TestControl`/`Stdio.CaptureControl` steer test layers.
- `pkg/verify` property testing: `verify.property(seed: 494, trials: 200) { mut t => assert prop(t.draw<u64>()) }`; model-based: `verify.spec<M, S, A>(model)` + drivers `explore`, `liveness`, `conform`, `linearizable` (`proof.assert_ok()`).
- Flags: `-k TEXT`, `--exact`, `--tag A`/`--skip-tag A`, `--all-reaching`, `--list`, `--failed`, `--last`, `--seed N`, `--seeds N|START:COUNT`, `--fuzz N|Ns`, `--replay TOKEN`, `--engine vm|native`, `--trace` (switch; pass TEST or TOKEN positionally), `--guard`, `--asan|--tsan|--ubsan`, `--timeout SEC`, `--show-output`, `--update`, `--slowest N`.

## Packages & manifests

```blood
Package {
    name: "app"
    entry: "app.main"                       // blood run default
    deps: [
        Dep { name: "regex", source: .Blood }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    test_deps: [Dep { name: "verify", source: .Blood }]
    grants: [Grant { via: ["http", "schedule"], caps: [.Clock] }]
}
```

- Only `name` is required. Sources: `.Blood` (release tag), `.Path { path: "../shared" }`, `.Git { url, tag|branch|rev, path? }`. `package.lock` pins contents.
- `caps` limits host access (`[]` = none; omitted = all): `.Fs .Net .Process .Env .Stdio .Tty .Clock .Random .Db .Scheduler`; tests use separate `test_caps`. `caps` can't stop caller-passed `needs { std.sys.Env }`.
- Transitive deps needing access get a `Grant` whose `via` starts at your direct dep. Fetched `grants` are ignored. C code needs `ffi`/`allow_ffi`/`allow_callbacks`.
- `Workspace { members: ["app", "pkg/*"] }`; `toolchain: "X.Y.Z"` pins the compiler (`blood toolchain use X.Y.Z`).
- Tests live in `*_tests.blood` siblings (`Batch "tests"` marks). No central registry: push to Git, tag it, depend as `github:owner/repo@v1.0.0`.

## FFI

```blood
ffi: Ffi { symbols: ["*"] }                 // extern needs exact or trailing-* symbols
extern service SDL { fn delay(ms: u32) = "SDL_Delay"; }
@export("c_add") pub fn add(a: i32, b: i32) -> i32 { a + b }
@repr(C) @derive(Copy) pub struct Rect { x: f32, y: f32 }
```

- `x: [T]` → `(ptr, size_t)`; `@ptr x: [T]` / `@ptr x: Option<[T]>` → flat `T *` (`.None` = NULL).
- Flat `@repr(C)` structs: `s: S` = `const S *`, `mut s: S` = `S *`, `move s: S` by value. `std.ffi.CStr` for NUL-terminated strings (`c"..."` static; `from_str` needs an `std.mem.Arena`).
- Handles: `@repr(transparent) struct H { priv raw: u64 }`; C NULL traps — wrap in `Option<H>`.
- `fails { std.os.Errno }` maps negative C returns. `std.ffi.Ptr`/`MutPtr` read/write/arithmetic need `std.Unsafe`.
- `@export("f")`: no `fails`, non-generic; `--emit-header` declares the C side. `@derive(abi.C)` prints C11 (`c_decl`, `c_header`); `@derive(bind.Pack)` = `v.pack(mut out)`, `bind.reader(b)?`, `bind.Pack.unpack(b, mut r)?` (canonical varints, ZigZag for signed).
- A C-held buffer is freed after its last use: `defer keep(v)` with `priv fn keep<T>(_v: T) {}`.
- `blood build --target wasm32-wasip1 -o app.wasm` (WASI: `std.sys.Stdio` only); SIMD128 on by default.

## Everyday std (condensed)

```
str:   .len() .byte(u64) .is_empty() .starts_with/ends_with/contains(str) .find(str)/.find_from(str,u64)->u64 fails{NotFound}
       mut .push(str) .trim()->str (owned!) .trim_view()->view str .split(str)->Vec<str> .lines() .replace(a,b)->str .chars()
std.text: show<T:Show>(T)->str join(Vec<str>,str)->str push_u64/push_i64(mut s,u64|i64) split_views(s,sep)->Vec<view str> from_utf8(_slice)->str fails{Malformed}
Bytes:  Bytes.new()/with_capacity(n)/zeroed(n) .push_byte(u8) .push_str(str) .push_bytes([u8]) .push_u64(u64) .push_u{16,32,64}_{le,be}
       .resize(n,fill) .clear() .view_of()->[u8] .to_str()->str fails{Malformed} .to_str_range(a,b)? .into_str(move)->str? (zero copy) .into_vec(move)->Vec<u8> Bytes.from_vec(move v)
Vec:    [] Vec.new<T>()/with_capacity(n)/filled(n,x) .len() .push(move x) .pop()->T fails{NotFound} .contains(T)
       .get(i)->T fails{NotFound} (clones) .get_view(i)->Option<view T> .get_cloned(i)->Option<T>
       .view_of()->[T] .view_of_mut()->[T] .slice_mut(a,b)->[T] .slice(a,b)->Vec<T> .remove(i)? .swap_remove(i)? .sort_by((T,T)->Ordering fails E) fails E .retain(f) .clear()
Map:    Map.new<K,V>() mut .insert(move k,move v) mut .remove(K)/.shift_remove(K)->Option<V> .contains(K) .len()
       .get(K)->V fails{NotFound} (clones) .lookup(K)->Option<V> .get_view(K)->Option<view V> .get_view_str(str) .for_each(f)
Set:    Set.new<T>() mut .insert(move x)->bool mut .remove(x)->bool .contains(x) .items_view()->[T] .for_each(f)
num:    parse_u64(str)->u64 / parse_i64(str)->i64 fails{Malformed,Overflow} parse_f64(str)->f64 fails{Malformed}
       min/max/clamp(move a,move b) .to_u64()/.to_i64()/.to_u8()/.to_f64() .checked_add .wrapping_add
Option: .Some(v) .None .is_some() .is_none() o??fb | move: .unwrap_or(move fb) .map(f)
Result: ? propagates .is_ok() .is_err() | move: .ok()->Option<T> .err()->Option<E>
Fs:     read_text(str)->str fails{IoError,Malformed} read(str)->Vec<u8> write(str,Vec<u8>) write_text(str,str)
        list(str)->Vec<DirEntry> exists(str)->bool make_dir_all(str) open(str,OpenHow)->os.Fd close_quiet(move fd)
Stdio:  eprintln(str) write_out([u8]) read_in(mut Bytes)->u64 fails{IoError} read_all_bytes(cap)->Bytes | os: args()->Vec<str> (needs Env) print(str) (needs Libc)
json:   encode<T:std.Json>(T)->str decode<T:std.Json>(str)->T fails{json.Bad} Cursor.new([u8]) .field(str) .as_u64()
path:   join(str,str)->str parent(str)->str fails{NotFound} normalize(str)->str relative(base,p)->str OsPath.from_str(str)->OsPath
test:   std.r#test.TempDir.with_prefix(str)->TempDir needs{Env,Fs} fails{IoError} .close(move t) | provide{MemFs}
```

Full list: `blood guide std` / `blood map --sig 'std.*'`.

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

Left-associative, except `??` and `=`. Compound assignments: `+= -= *= /= %= |= &= ^= <<= >>=` on locals and `mut` places. `|x|`/`-x` at a line start open a new statement — space them (`- x`) to continue.

## Keywords

Hard: `namespace priv fn struct enum const test requires ensures view mut move let if else match loop for continue while return break self Self true false _` (+ reserved legacy: `recur region copy as`)

Head words: `assert fail try provide scope fork all race race_ok with_timeout quote` · `dyn buf simd String Substring`

Contextual: `is in where from needs fails catch extern service layer bundle default trait impl type linear defer errdefer shareable pub prop`

## Top gotchas

1. `let` is mutable — `let mut` is refused (`old_syntax`). `mut`/`move` belong on params and call sites.
2. Integer overflow traps **even in release**. `@overflow(wrap)` or `wrapping_add` to opt out.
3. No `as`: `x.to_u8()` silently wraps (`300i64.to_u8() == 44`); floats saturate, NaN → 0.
4. `%` takes the **left** operand's sign (`-7 % 3 == -1`); `/` truncates toward zero.
5. `Vec.get`/`Map.get`/`json.Value.get` **clone** on a hit — use `get_view`/`v[i]` to borrow.
6. `let t = s[a..b]` may allocate; write `let t: view str = s[a..b]`. `s.trim()` returns an owned copy.
7. `move v[i]` is refused — use `std.Vec.take(mut v, i)` / `std.Vec.replace(mut v, i, move x)`.
8. `let .Some(v) = x else { .. }` **consumes** x; `if x is .Some(v)` borrows (write `if move x is .Some(v)`).
9. `/* … */` comments and bare `Some(x)`/`Ok(x)` expressions are refused — write `//` and `.Some(x)`.
10. No tail calls: recursion needs `loop` + `continue(..)`.
11. Closures/calls in `if`/`while`/`for`/`match` headers must be parenthesized; stored closures (`fn(T) -> R`) can't capture.
12. `"$user.name"` interpolates `user` then prints `.name` — write `"${user.name}"`.
13. `Map`/`Set`/`OrderedMap` are unseeded → HashDoS. `std.SecureMap` for untrusted keys.
14. Traps skip `defer`/`errdefer`; `defer` actions can't jump out (no early `return`/`?`).
15. Never derive or impl `Clone` — `.clone()` is built in and structural. `region`/`recur`/`copy`/`as` are reserved: `r#region` as an identifier.
16. Taking an owning/linear part from a borrowed value needs `.clone()`; writing through a returned read-only slice is refused — use `.view_of_mut()`/`.slice_mut()`.
