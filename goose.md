# Goose Cheatsheet

Compact reference for the Goose language. Full details: https://aardappel.github.io/goose/docs/reference.html

## Tooling

```sh
goose example.goose   # compile into own process + run (no C compiler)
goose check           # typecheck only
goose build           # make an executable (needed for threads)
goose --debug         # signed overflow checks, checked casts
goose --bce-lines     # report surviving bounds checks per line
```

## Lexical basics

- Comments: `//` line, `/* … */` **nests** (`/* a /* b */ c */` is one comment).
- Ints: decimal/hex (`0xFF`); `'a'` = byte value; `_` digit separators. Above `i64.max` → `u64` constant.
- Floats: need `.` or exponent; hex floats OK (`0x1.8p3` = 12.0). Print shortest round-trip form.
- Strings: `"…"` with `\n \t \r \0 \\ \" \' \xNN`. Raw `"""…"""`: no escapes, closing delimiter's indentation stripped from every line.
- Statements end in `;`; block-ended constructs (`if`, `match`, `block`, loops, `guard … else { }`, nested `fn`, call with trailing block) don't need one.
- Trailing commas allowed in every bracketed list.

```goose
let usage = """
    usage: wc [-l] file
    """;                      // closing delimiter's indentation stripped from every line
let hex = 0xFF_AA;              // 65450
let hexf = 0x1.8p3;             // 12.0
```

## Declarations

```goose
let answer = 42;              // binding: no reassign; contents stay writable
var count: i32 = 0;           // reassignable
const ys = [1, 2, 3];         // let of const T: contents read-only
var s: const u8[:] = "text";  // read-only view that can be re-pointed
type Id = u32;                // alias: same type, not nominal
```

- Named constant = untyped `let`/`const` global with constant initializer: adapts like a literal (any fitting type, array size, fill count, match arm).
- `let n: i64;` with no initializer: assigned exactly once on every path, never read before.
- Every local must be initialized before read; fixed arrays fully (`[v; n]` fill). Inner scopes shadow.
- `const` is shallow: a ref read out of a `const` field is as writable as the field's type says.

## Core memory model

- **Data stacks**: bump-pointer arenas, compiler-assigned. No malloc/GC/RC/destructors.
- **Nothing moves**: growable array elements never relocate → references stay valid after pushes.
- **Copies are visible**: fixed-size values copy silently; non-fixed values copy only via `copy(x)`.
- **Built in place**: constructed non-fixed values land directly at their destination (no temp+copy).
- **Size classes**: `fixed` (compile-time size) → `variable` (size set at construction, frozen) → `resizable` (can grow) → `root` (root struct only).
- **Flat** (no ref/slice/relative-ref at any depth) = the only thing that crosses threads.

```goose
struct Item { id: i32, weight: f32 }
var items: Item[>..] = [];
let first .= items.push(Item { 1, 0.5 });   // reference stays valid across pushes
for i: i32 in 2..1000 { items.push(Item { i, 0.0 }); }
first.weight = 99.5;                        // still valid
var a: i64[>..] = [1, 2, 3];
var b = a;                                  // no copy: b names the same array
var c = copy(a);                            // explicit, visible O(n) copy
```

## Scalars

```
i8 i16 i32 i64 u8 u16 u32 u64 f32 f64 bool varint
```

- Arithmetic at operands' own width. No promotion to int.
- Literals have no type: adapt to any type their value fits; `i64` otherwise.
- `bool`: 1 byte; `if`/`while`/`guard` require it; **no int→bool coercion** — write `if n != 0`.
- Mixing: equal → wider implicit (u8→i64) → int→float. `u32 + i32` = error, cast it.
- Shifts keep the left operand's type; count is masked.
- `%` is **Euclidean**: result ∈ [0, |b|), never negative. `-7 % 3 == 2`. `/` truncates toward zero. Floats use C `fmod`.
- Unsigned wraps. Signed overflow aborts in `--debug`, wraps in release.
- `x as T` range-checked in debug; `x as! T` never checks.
- `u64` vs signed compare: OK only if signed side is syntactically non-negative (literal, `.len`, a `let` of those).
- Arithmetic works memberwise on structs/fixed arrays of all-int or all-float leaves.

```goose
let b: u8 = 200;
let wrapped = b + 100;          // an 8-bit add: 44 (unsigned wraps)
let widened = b as i64 + 100;   // 300: the cast picks the width
let n = 300 as! u8;             // 44, by design: as! never checks
print(-7 % 3, " ", 7 % -3, " ", -7 / 3);    // 2 1 -2: % Euclidean, / truncates
```

## The array family

| Type | Class | Use |
|---|---|---|
| `T[k]` | fixed | fixed shape: matrix, table |
| `T[]` / `T[varint]` | variable | finished data, frozen after construction |
| `T[..k]` | fixed | inline capacity (small string in a struct) |
| `T[..]` | variable | capacity chosen at construction, grow/shrink within |
| `T[>..]` | resizable | **default growable**: arenas, pools, builders |
| `T[>..<]` | resizable | stacks/queues/heaps (pops) |

- `[v; n]` fill literal; `[..cap]` sized array; `var out = [];` = `T[>..]`, T fixed by first push.
- Literals with no destination are `T[k]`.
- Elements: `T[>..<]`/`T[..k]`/`T[..]` need fixed-size elements. `T[]`/`T[>..]` allow variable-size → array becomes **sequential** (iterate, don't index, no pop).

```goose
var grow: i64[>..] = [];        // the default growable
grow.push(1);
grow.append([2, 3]);
var stack: i64[>..<] = [];      // the one that pops
stack.push(1); stack.push(2); stack.pop();
let fixed: i32[4] = [1, 2, 3, 4];
let frozen: i64[] = [7, 8, 9];  // sized once, never changes
let small: u8[..8] = "hi";      // inline capacity 8
var out = [];                   // a T[>..]; T fixed by the first push
out.push(2.5);
var words: u8[][>..] = ["w0", "w1"];  // variable-size elements: sequential
for w in words { print(w); }    // iterate, never index
```

- `u8[>..]` = string builder; `u8[:]` = string view; no string type; UTF-8 is convention.
- Rendering: `print`/`str`/`format` take any number of args of any type, no separators. Custom form: `fn format(out: u8[>..]&, v: T)` — looked up in `T`'s namespace, so the type decides how it prints.
- stdlib string ops (on `u8[:]`): `find` `trim` `split` `words` `join` `parse_int` `parse_flt` `format_int` `compare` `to_lower` `each_utf8` …
- Members: `.len` `.cap` `.push(v) -> T&` `.append(src)` `.move_from(src)` `.pop() -> T` `.pop_n(n)` `.resize(n, v)` `.clear()` `.index_of(r, msg?)` `.range_index(s, msg?)` `.check_length(n, msg?)`
- `==`/`!=` compare arrays structurally.

### Placement: what may contain what

- Fixed → anywhere: locals, globals, fields, elements, payloads, params, results.
- Variable → locals/globals, params/results, payloads, elements (makes the array sequential), struct fields.
- Resizable → locals/globals, by-value params, results, **last field** of a struct. Never an element.
- Root owners → local/global declarations only. Never inside a struct/array/payload, never by value.
- Zero-size (`T[0]`, `T[..0]`, no-field variants) → standalone values only, never a field/element.
- No type contains itself by value — recursion goes through a ref/slice.

## Slices

- `T[:]` = pointer + count; universal range parameter; every array coerces to it, no copy.
- `a[x..y]`, bounds optional; `a[^2..]` = last two. Re-slicing never grows.
- Slice carries a **static root** (the bounding variable); can't outlive it, can't survive a freeing shrink. Checked by **liveness**, not scope.
- `const T[:]` = read-only view (documenting reads).
- Sequential slice: prefix `s[..n]` free; suffix only via `log[i..]` where `i` is the loop cursor of a `for` over that same sequence.

```goose
fn total(xs: i64[:]) -> i64 { var t = 0; for x in xs { t += x; } return t; }
var grow: i64[>..] = [10, 20, 30, 40, 50];
let s = grow[1..3];             // [20, 30]: a view, no copy
grow.push(60);                  // s stays valid; new elements not included
print(total(s), " ", total(grow[^2..]), " ", s == [20, 30]);   // 50 110 true
var line: u8[>..] = [];
line.append("hello world");
let w = line[..5];              // "hello"
print(w, " ", line[6..], " ", line[^2..]);     // hello world ld
```

## References & optionals

```goose
var r .= xs[0];      // r references the element (never a copy)
let e .= pool.push(v); // bind a reference-returning call
r .= xs[2];          // rebind reference
r .== s              // identity (address) comparison
r == s               // compares targets (transparent)
```

- `T&` transparent: no deref operator, no `->`, no null, no pointer arithmetic.
- `&x` makes a ref of an lvalue. At a `T&` destination, lvalue binds without `&`.
- Inferred `let x = r;` where r refers to fixed-size value → **copy** (decays). Use `let x .= r;` for a ref.
- `T?` optional = nullable reference (0 address = null). Must **narrow** before use: `if big { … }`, `guard p else { … }`, `while`, `assert(o)`. Inside, it's a `T&`.
- A ref may point to anything except a fixed-mode enum payload.

## Relative references

```goose
Node&<u32>?          // self-relative: offset from field to target, 0 = null
Node&<u32 in pool>?  // pool-relative: offset from global pool base (+1)
```

- Narrow links: 4 bytes incl. null vs 8 for `T&`. Position-independent blobs serialize (§23).
- Values holding self-relative links **cannot be copied** — build in place, bind with `.=`, match with `&`-binders.
- `self` in a literal = the value being constructed (circular-list sentinel).
- `in pool` needs a global (or global-root field) grow-only array; part of the type's identity.

## Structs

```goose
struct Unit { kind: i32, hp: i32 = 100, x: f32, y: f32, name: u8[] }
Unit { kind: 1, x: 1.5, y: 2.5, name: "scout" }   // named, defaults filled
Unit { 2, 50, 0, 0, "" }                          // positional, all
Unit { kind: 3, .. }                              // rest = type defaults
```

- Packed layout, no padding (use `pad n` / bare `pad` for C layouts). Nominal types.
- Field qualifiers: `let f: T` (no reassign), `const f: T` (read-only contents).
- `varint` = LEB128 field, written only at construction, reads as `i64`.
- Last field may be resizable → struct becomes resizable.
- `root struct` = fields have independent storage, several growables; owner only in a local/global; passed by reference.
- `==` memberwise (ref/slice fields compare by identity).
- Generics: `struct Pair<T> { a: T, b: T }`; monomorphized, must be finite.

## Enums

```goose
enum Shape { Circle { r: f64 }, Rect { w: f64, h: f64 }, Dot }
Shape.Circle { r: 1.0 }   // variant literal
```

- **Fixed mode** (`Shape`): tag + room for largest payload. Indexable, overwrite variant in place. No refs into payload.
- **Variable mode** (`Shape..`): exactly variant's size, packed, sequential array. Refs into payload OK; variant never changes.
- `match` is exhaustive; `Circle c =>` copies, `Circle &c =>` binds by reference (variable-mode only). Arms: `Circle, Dot =>`; `_` for rest.
- Integer match: literals, named constants, ranges `SHALLOW..DEEP`, lists; `_` required.
- **Case functions**: one overload per variant type; dispatch = jump table, exhaustiveness checked.
- Self-reference: `enum List { Nil, Cons { v: i64, next: List? } }` is fine.

## Control flow

```goose
let k = if c { x } else { 0 };       // if as expression; needs else as a value
let v = block { guard p else { break "gone"; } "standing" };  // break with value
guard n % 2 == 0 else { return -1; };  // early-out; narrows optionals after
defer depth--;                       // runs at every exit of the block, LIFO
for i in 3 {}                        // 0,1,2
for i in 10..13 {}                   // half-open
for &x in xs { x *= 2; }             // by reference
for x, i in xs {}                    // with i64 index
loop { if done { break; } }
```

- `defer` body: no `return`/`break`/`continue` targeting outside, no long-distance returns, no shrinking what an exit carries out.
- Loops: bounds evaluated once; `for i in n` = `0..n`; empty/reversed range does nothing; pushing during a by-value `for` extends the walk; no labels.
- `if` as a value joins its branches: literals adapt to the other branch's type; array branches join as a slice; an all-literal `if` stays literal-like.
- Expression statements need `;`; block-ended constructs don't.
- Evaluation order: always left to right.
- A reference or slice taken before a push stays valid but sees old elements.

## const for / const if (compile-time)

```goose
const for <N, A> in fields<T> { print(N, " = ", v.A); }   // per struct field
const for <N, V> in variants<T> { ... }                   // per enum variant
const for <U> in types<i8, u16, f32> { ... }              // per type
const for <C> in [1, 2, 4] { ... }                        // per constant
const if same<T, i64> { ... } else const if C > 1 { ... } else { ... }
const assert !holds_linear<T>, "msg";
```

- Queries: `has_default<A>`, `same<T1, T2>`, `holds_linear<T>`.
- Not-chosen branch is parsed but **never checked**.

## Functions

```goose
fn name(a: i64, var b: f64, xs: i32[:]) -> i64 { … }
fn scaled(a: i32, b: i32 = 0, c: f32 = 1.0) -> f32 { … }  // trailing defaults
fn divide(a: i64, b: i64) -> i64, bool { … }              // multiple results
let q, ok = divide(7, 2);                                  // bind all
x, xs[i] = f();                                            // assign to places
```

- **UFCS**: `x.f(a)` = `f(x, a)` for any function. Resolution: fields/builtins, then functions in the namespace of `x`'s type.
- Untyped parameter = generic; `<T>` forces agreement or names an unmentioned type. Monomorphized; checked only at instantiation; no trait bounds.
- Type inference: typed args bind first, literals then adapt; float literal binds before int; `[]` and `null` bind nothing. Explicit: `f<i64>(x)`.
- Literal-only type variable = **literal parameter**: adapts where used (`push_n(flags, 300, n)` errors if 300 doesn't fit u8).
- `.=` on a generic location moves the value where `T` is a reference type (the library's `swap_at` idiom).
- Floating context: an `f32` destination may refine an unconstrained float computation inside a generic call.
- Overloading: exact > generic-exact > coercion. Int→float conversion ranks last.
- Nested functions capture enclosing locals; never escape; compile-time.
- Qualifiers (in order): `deprecated "msg"` `export`/`extern` `checkfree` `simd` `inline` `recursive` `fn`/`thread_fn`; `coro fn`.
- `checkfree fn`: compile error if any bounds check remains. `assert` preconditions once outside loops.
- Result type inferred from first return; across recursive cycles, write everything.
- Returning a non-fixed local: moved, not copied (`return xs`).

## Function values & trailing blocks

```goose
fn foo<F: fn(i64)>(a: i64) { F(a); }
foo(1) { print(it) }          // trailing block, implicit it
foo(1) { x => print(x) }      // named parameter
foo(1, h)                     // named function (overloads all pass)
```

- Function values are compile-time, never stored/returned. Every call direct/inlinable.
- `return` inside a block returns from the lexically enclosing named function.
- Block value is received after block ends → can't view the block's own locals.

## Coroutines (experimental)

```goose
coro fn squares(n: i64) yield i64 { for i in n { yield i * i; } }
var g = squares { 4 };                 // frame literal, runs nothing
let v, more = resume(g);               // next yield + bool (false when returned)
result(t)                              // return value once finished
```

- Frame = fixed-size struct-like value; fields = parameters; copyable.
- `-> R` results, `yield Y` what resumes get, `resume X` what resumes pass in.
- Nothing non-fixed kept across a yield; no pending defer/linear across one.

## Recursion

- Entry of every cycle: `recursive fn`; every function in the cycle: fully explicit signature.
- **The rule**: no call back into the cycle while a non-fixed local is in scope. Own scratch in a block that ends before the call, or share one grow-shrink array by reference with `mark`/`resize(mark)` (**balanced call**).
- No by-value non-fixed parameters in a cycle. Refs rooted at cycle locals may be passed down, never stored/returned.

```goose
struct Node { key: i32, left: Node&<u32>?, right: Node&<u32>? }

recursive fn count(n: Node?) -> i64 {
    guard n else { return 0; }
    return 1 + count(n.left) + count(n.right);
}

recursive fn walk(scratch: i64[>..<]&, depth: i64) -> i64 {
    let mark = scratch.len;     // share one grow-shrink array (balanced call)
    scratch.push(depth);
    var total = 0;
    if depth < 3 { total = walk(scratch, depth + 1); }
    scratch.resize(mark);
    return total;
}
```

## Errors & long-distance return

```goose
guard comma >= 0 else { return [], str("line ", lineno, ": expected name,age") from load; }
```

- No exceptions, no Result type. Idioms: trailing `bool`, `T?`, or `return E from f`.
- `return E from f` unwinds to the innermost active call of `f`; statically checked (every call of the returning function must be inside a call of `f`); hidden discriminant, not an unwinder; defers run.
- `assert(c)` aborts + narrows; `abort(msg)`; `exit(code)` — none catchable.

## Lifetimes (the whole borrow checker)

1. **Store**: a ref may be stored only where its root outlives the location's owner.
2. **Return**: a returned ref's root must be caller-visible (argument, global, in-place result).
3. **Branches**: value of `if`/`match`/`block` can't be rooted at a branch-local.
4. **Temporaries**: `let s = f()[..];` is an error — view of a temporary. Bind first, then slice.
5. **Rebinding**: a ref variable commits to its first binding's root.
6. **Holders**: structs with ref fields / arrays of slices record every store into them.
7. **Writability**: `const T` read-only; inferred per instantiation; `const` shallow; never dropped implicitly.

```goose
fn make() -> u8[>..] { str("made") }
let t = make();
let s = t[..];                  // fine: t lasts
// let u = make()[..];          // error: a view of a temporary
```

## Shrinking rules

- `T[>..]` shrinks (`pop`, `pop_n`, `resize`, `clear`, whole assignment) only where no live ref/slice/holder points into it. Liveness-based.
- `T[>..<]`: interior refs live in **variables only** (never fields/elements/globals). Shrink illegal while any such var still used after.
- `T[..k]`/`T[..]`: shrink freely; refs survive pops and read the slot's current value.
- Whole-array assignment = clear, then construct. RHS may not use the array (`x = f(x)` is an error).
- Variable-class values (`T[]` fields, variable-mode enums, varints) are frozen: rebuild the container.
- Can't grow an array while a value is being built inside it.

```goose
var line: u8[>..] = [];
line.append("hi");
let w = line[..];
print(w);
line.clear();                   // fine: w's last use is above (liveness, not scope)
var holder: u8[:][>..] = [];
holder.push(line[..]);
// line.clear();                // error: holder may hold a reference into line
```

## Index types & bounds checks

```goose
var nodes: Node[>..] = [];
type NodeId = u32 in nodes;        // always < nodes.len where observable
var edges: NodeId[>..] = [];
let i = 3 as NodeId;               // checked here, aborts in every build
nodes[edges[k]]                    // no bounds check needed
```

- `uN in a` (index), `uN upto a` (bound). `a` must be a global grow-only array (or root field); never shrunk; part of the type.
- `checkfree fn` rejects any surviving check. `--bce-lines` shows them.
- Checks removed: `% n` into `T[n]`, loop indices, `assert(len == k)` patterns, index types, repeats.

## Pools (stdlib)

```goose
import slot_pool;
var pool = slot_pool<Item> {};
pool.alloc_index(v)      // freed slot or fresh push -> i64
pool.alloc_ref(v)        // -> T&
pool.alloc_with() { ... }  // build in chosen slot (self-relative OK)
pool.free(i)
```

- `slice_pool<T>`: `alloc_slice(n)`, `free_slice(s)`, `realloc_slice(s, n)` — contiguous runs for n-ary trees.
- `reusable` / `reusable[]` builtins: deprecated.
- **Linear handles** (`linear T&`, `linear T?`, `linear T[:]`): consumed exactly once — `take(place)`, `replace(place, v)`, `pool.take(v)` / `pool.release(h)`, `defer` for every exit. `trusted fn` for the boundary. Not copied, not threaded, not serialized.
- Stale slot reads are logic bugs only — never memory corruption.

## Threads

- **No shared mutable memory.** `thread_fn` compiles to a separate program with copied globals (snapshot at spawn).
- Queue = the only channel: `qput(v)`, `qget<T>()`, `qpoll<T>()`, `qlimit<T>(n)`. One queue per type. Messages must be **flat**. `qput` returns `false` at once when full — use `qlimit` to bound memory.
- `thread_spawn(worker, args…) -> i64`, `thread_wait(id)`, `hardware_threads()`. A worker's return releases everything it owned, waited or not.
- `thread_spawn_contained`: aborts end only the worker; message goes to first `thread_wait(id, msg)`.
- Workers running when `main` returns are killed. Needs `goose build` (real C compiler).

```goose
struct Job { n: i32 }

thread_fn worker() {
    loop {
        let job = qget<Job>();               // blocks on the queue for Job
        guard job.n >= 0 else { break; }     // -1 means stop
        qput(Job { n: job.n * 2 });
    }
}
fn main() {
    qput(Job { n: 21 });
    qput(Job { n: -1 });
    thread_wait(thread_spawn(worker));
    print(qget<Job>().n);                    // 42
}
```

## Serialization

```goose
var image: u8[>..] = pool.to_bytes();      // framed: varint length + elements
var loaded, ok = from_bytes<T[>..]>(image); // verified; false + empty on bad input
let view: const u8[:] = bytes_of(pool);     // element region, no copy, read-only
```

- Self-relative offsets serialize; `in pool` links don't. `from_bytes` verifies framing, tags, lengths, canonical varints, link alignment — hostile input gives `false`, never a wild ref.
- Checks safety, not integrity — add your own checksum.

## FFI

```goose
extern fn cbrt(x: f64) -> f64 = "cbrt";          // C symbol override
extern "SDL2" {
    fn SDL_Init(flags: u32) -> i32;              // bound at startup, no linking
    fn delay(ms: u32) = "SDL_Delay";
}
export fn hello() -> const u8[:] { "hi" }        // callable from C
export "c_add" fn add(a: i32, b: i32) -> i32 { a + b }
```

- Crosses: scalars, flat fixed-size values (packed C layout), `T&`, `T[:]` as `{data, len}`, `T[>..]&` as builder. Opaque handles/owned C memory = `u64`; copy out with `ffi::cstr(p)` / `ffi::bytes(p, n)`.
- `pad` for C padding; structs with pads cross by reference only. Callbacks + variadics need a C adapter.
- `--standalone --header` makes embeddable C; `goose build --shared` makes a lib.

## Builtins

`print` `str` `format(out, …)` `assert` `abort` `exit` `copy(x)` `default<T>()` `take` `replace` `resume` `result` `hardware_threads` `thread_spawn` `thread_spawn_contained` `thread_wait` `qput` `qget` `qpoll` `qlimit` `to_bytes` `bytes_of` `from_bytes` `embed_file` `embed_shader` `src_file` `src_line`

## Programs

- `import a.b.c;` = file `a/b/c.goose`, once. `import .a.b;` relative. Stdlib by name: `import std;`.
- Packages: `import name from "owner/repo@v1";` only in the root file.
- `namespace geo;` — `geo::Pt`, UFCS + format hooks follow the type's namespace. Alias: `namespace g = goose_gfx2d;` (file-local). `::name` names a global declaration a namespaced one shadows (`fn ::main()` inside a namespaced file).
- Globals init before `main`, imported files first, declaration order.
- `fn main() {}` in root file's global namespace. A `main` in an imported file is ignored.
- `embed_file("path")` → `const u8[:]` read at compile time.
- `src_file()` / `src_line()` — caller's location via defaults.

```goose
import std;
namespace geo;
struct Pt { x: i64, y: i64 }
fn norm1(p: Pt) -> i64 { abs(p.x) + abs(p.y) }
fn ::main() {                   // main lives in the global namespace
    let p = geo::Pt { -3, 4 };
    print(p, " ", p.norm1());   // UFCS + format hook follow the type's namespace
}
```

## Operator precedence (tightest first)

```
postfix        f() a[i] a[x..y] .field  x as T  x as! T
unary          - ! ~ &
* / %
+ -
<< >>
&
^
|
< <= > >=
== != .== .!=
&&
||
```

Assignments are statements: `=`, `.=`, compounds (`+=`, `&=`, …), `++`, `--`.

## Keywords

`import namespace struct enum type fn thread_fn export simd recursive let var extern const pad reusable if else while for in loop block guard defer match return break continue as true false null self bool varint i8 i16 i32 i64 u8 u16 u32 u64 f32 f64`

Contextual: `from` (return-from), `upto`, `inline`, `checkfree`, `trusted`, `deprecated`, `linear`, `fields`, `variants`, `types`, `has_default`, `same`, `holds_linear`, `assert` (after `const`), `coro`, `yield`, `resume`.

## Top gotchas

1. `let x = r;` copies a fixed-size target; use `let x .= r;` to get a reference.
2. `let s = f()[..];` — view of a temporary, compile error. Bind `f()` first.
3. Variable-class locals/fields are frozen — assign fields, rebuild containers.
4. `%` is Euclidean, `/` truncates; use std `rem`/`div_euclid` to pair them.
5. Copying a value with self-relative links anywhere is an error — build in place.
6. Recursion needs `recursive fn` + no non-fixed locals live across recursive calls.
7. Fixed-mode enums: no refs into payloads. Variable mode: never change variant.
8. `u32 + i32` won't compile — no silent promotion. Cast the one you mean.
9. A growable shrinks only where the compiler sees nothing pointing in (liveness, not scope).
10. Threads can't share globals — copies + typed queues only.
