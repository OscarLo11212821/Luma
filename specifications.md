# Luma compiler requirements and language spec (practical, complete, buildable)

This document spells out exactly what the Luma compiler must implement: syntax and keywords, semantics, static analyses, error philosophy, IR and backends, tooling, and the standard library contract. It’s meant to be precise enough to build against.

# 1) Goals and non-goals

Goals
- Beginner-friendly surface: minimal ceremony, predictable syntax, strong type inference, last-expression returns.
- Deep control: precise data layout, verified FFI, structured concurrency, zero-cost abstractions, region/arena ownership when needed.
- First-class diagnostics: stable error codes, root-cause explanations, single best fix-it, minimal runnable examples, great parse errors, borrow/effect visualizations.
- Trustworthy safety rails: small effect system (io, alloc, thread, unsafe), capability-gated dangerous ops, safe-by-default subset.
- Practical performance: incremental builds, monomorphization controls, perf-guided hints, LLVM and C-transpile backends with identical semantics.

Non-goals
- No hidden GC. ARC/RC is explicit. Regions/arenas and borrowing are the low-level path.
- No semantic forks by “mode.” Teaching modes change messaging, not codegen or semantics.
- No arbitrary macro chaos. Macros are typed, hygienic, and budgeted unless explicitly gated as unsafe.

# 2) Source language: lexical and syntactic rules

Source encoding
- UTF-8. Files must be UTF-8 without BOM. Newline is \n; \r\n accepted and normalized.

Whitespace and indentation (offside rule)
- Indentation defines blocks (like Python). The lexer emits INDENT/DEDENT tokens whenever the indentation level increases or decreases after a newline.
- Tabs are disallowed in indentation. Indentation is spaces only (configurable formatter can repair).
- Newlines within (), [], {} don’t emit INDENT/DEDENT; they’re line breaks inside expressions.
- Braces are optional. If present, they create a nested block and suppress INDENT/DEDENT inside.

Comments and doc comments
- Line comments: // ...
- Block comments: /* ... */ (nesting allowed)
- Doc comments: /// for items; /** ... */ for multi-line doc. Captured in symbol docs.

Identifiers
- Start: letter or _ (Unicode letters allowed). Continue: letters, digits, _, and some combining marks.
- Case-sensitive. Conventional snake_case for vars/functions, UpperCamelCase for types/traits/enums.

Literals
- Integer: 123, 1_000, 0xFF, 0o755, 0b1010. Suffixes: i8/i16/i32/i64/u8/u16/u32/u64.
- Float: 1.0, .5, 1e-3, 1_000.0. Suffixes: f32/f64.
- Char: 'a', '\n', '\u{1F600}'.
- String: "hello\n", with escapes; multi-line """..."""; raw r"..." (no escapes); bytes b"...".
- Booleans: true, false.
- Unit: (). Nil-like unit value.

Attributes
- Syntax: @attr or @attr(args). Can appear before declarations (types, functions, enums, traits, impls, structs).
- Standard attributes include: repr(...), align(...), pack(...), derive(...), inline, effects(...), enforce(always), test, deprecated(...).

Keywords (reserved)
- Control: if, else, for, while, match, return, break, continue
- Definitions: def, type, enum, trait, impl, newtype, alias, import, as, pub
- Ownership/memory: owned, borrow, region, arena, using, defer, unsafe
- Concurrency: spawn, join, detach, cancel, select, async, await
- Constraints/contracts: where, ensure
- Literals: true, false
- This is the reserved set; some are contextual (e.g., async/await sugar can be disabled project-wide). The compiler rejects use as identifiers.

Operators and precedence (low to high)
- Assignment: =, +=, -=, *=, /=, %=, &=, |=, ^=, <<=, >>=
- Logical OR: ||
- Logical AND: &&
- Coalesce: ?? (Option coalesce; see below)
- Comparisons: ==, !=, <, <=, >, >=
- Bitwise OR: |
- Bitwise XOR: ^
- Bitwise AND: &
- Shifts: <<, >>
- Range: .. (half-open), ..= (closed)
- Addition/subtraction: +, -
- Multiplication/division/mod: *, /, %
- Unary: !, -, ~, & (address-of borrow), * (deref when applicable)
- Pipeline: |> (left-associative; lower precedence than method call)
- Member access/call/index: ., (), [] (highest)
- Operator overloading is only via traits (Add, Sub, etc.), constrained and explicit.

Statements and expressions overview
- Everything is an expression; statements are expressions whose value is discarded by context.
- Blocks: a sequence of statements, last expression is the block value (last-expression return).
- do-blocks: do { ... } are just blocks used as expressions to control scoping/dropping.

# 3) Declarations, modules, and visibility

Modules
- One file = one module. Module name is from file path (package-scoped). Package config maps module paths.
- Import syntax:
  - import std
  - import std.fs
  - import std.net as net
- Import semantics:
  - Names are qualified (std.fs.open). You can alias submodules (as net).
  - No relative imports across packages; relative within a package are allowed via package config.
- Visibility:
  - pub before declarations to make them visible outside the module (pub def, pub type, pub enum, pub trait, pub impl).
  - Non-pub items are private to the module.

Types and type aliases
- Structural record type alias:
  - type Person = { name: String, age: Int }
- Nominal newtype (zero-cost wrapper):
  - newtype Meters(Float64)
- Type alias:
  - alias ID = UInt64
- Enums (sum types):
  - enum Result<T, E> { Ok(T), Err(E) }
  - enum Color { Rgb(Int, Int, Int), Named(String) }
- Traits and impls:
  - trait Eq { eq(self, Self) -> Bool }
  - impl Eq for ID { def eq(self, other) -> Bool: self == other }
- Where-clauses:
  - def sort<T>(xs: Vec<T>) -> Vec<T> where T: Ord

Functions
- Syntax:
  - def name(params) -> ReturnType: body
  - Return type omittable; inferred when unambiguous (tooling can fill).
  - Last-expression return: no need to write return unless early exit.
- Parameters:
  - let/mut applies to bindings, not params. Params are immutable by default; use mut param: Type for pass-by-mut-borrow style.
  - Ownership intent (owned, borrow) can annotate parameters to influence diagnostics and enforce intent. Example: def use(owned buf: Vec<Byte>)

Generic functions and types
- Generics with angle brackets and where:
  - def map<T, U>(xs: [T], f: fn(T) -> U) -> [U]
  - where clauses can appear at the end.

# 4) Expressions, control flow, and patterns

Bindings
- Immutable by default:
  - let x = 42
- Mutable:
  - let mut x = 0; x = x + 1

Blocks and last-expression return
- A block’s last expression is its value. A function returns the value of its final block expression.
- return expr early exits.
- Desugaring rule:
  - { s1; s2; e } => let _ = s1; let _ = s2; (return e) if in function tail position; otherwise the block yields e as an expression.
- Branch consistency:
  - Both branches of if/else must produce unifiable types. Fix-its suggest wrapping in Ok/Some where appropriate.

If, while, for
- if cond: block else: block
- while cond: block
- for pattern in iterable: block
  - Iteration uses IntoIter trait; patterns deconstruct elements.
- break/continue inside loops.

Match
- match expr:
  - Pattern -> expr
  - Pattern if guard -> expr
- Exhaustive by default. The compiler generates missing arms as a fix-it.
- Patterns:
  - Literals, wildcards (_), identifiers, tuples, records ({x, y}), enum variants (Some(x), Err(e)), array/slice patterns ([a, b, ..rest])

Using, defer, ensure
- using binds a resource with RAII drop at scope end:
  - using f = std.fs.open(path, .read)?
- using can also take a block:
  - using f = std.fs.open(path, .read): block
- defer { ... } runs at scope exit (LIFO). Inside a block or after a binding.
- ensure condition, "message" asserts preconditions/contracts (can be compiled out in release unless @enforce(always)).

Pipelines and chaining
- Pipe |> passes the left expression as the first argument to the right function:
  - data |> trim |> parse
- Dot chaining works normally: obj.method().field
- Precedence: |> binds looser than method calls so a |> b().c is (a |> b()).c

Options and coalescing
- Option<T> with Some/None. Coalesce operator ?? returns right side when left is None:
  - maybe ?? default_value
- try on Option via ? returns early with None if used in an Option-returning context.

Error handling with Result and try
- Result<T, E> with Ok/Err.
- f()? desugars to match f() { Ok(x) -> x; Err(e) -> return Err(e) }
- Beginner sugar: throw e is equivalent to return Err(e).

# 5) Ownership, borrowing, memory models

Ownership and moves
- Values move by default on assignment and parameter passing (owned intent).
- Copy types (small scalars) implement Copy; otherwise explicit clone().
- Borrowing:
  - &T immutable borrow; &mut T mutable borrow. Borrowing is a view; the owner must outlive the borrow.
- Intent in parameters:
  - def f(owned v: Vec<T>) consumes v.
  - def g(borrow xs: [T]) borrows a slice view.
  - def h(mut borrow xs: [T]) borrows a mutable slice.

Drop and RAII
- Types can implement Drop { def drop(self): ... }.
- Drop is deterministic at end of scope/region.
- using enforces Drop at block end; defer arranges explicit cleanup sequences.

Regions and arenas
- region Name: block introduces a lexical region. Borrows cannot escape the region.
- arena A binds an arena allocator in scope:
  - region R:
      let buf = Vec<Int, R>::with_capacity(n)
- Arena-allocated containers free en masse at region end.
- The borrow checker enforces:
  - No use-after-move.
  - No use-after-free (borrows cannot outlive owners/regions).
  - No mutable aliasing (one &mut or many &).

RC/ARC
- Rc<T> and Arc<T> smart pointers with reference counting.
- Rc containers (RcVec<T>, RcString) provide easy sharing in single-threaded contexts.
- Arc is thread-safe; sharing across threads requires Arc and trait bounds (Send/Sync equivalents).

Unsafe and capabilities
- unsafe blocks and unsafe functions require an Unsafe capability token in scope (type Unsafe).
- Unsafe code adds the unsafe effect and cannot be type-inferred away or hidden via subtyping.
- Memory intrinsics (std.mem.read_unchecked, write_unchecked, transmute) are unsafe and capability-gated.

# 6) Effects system

Core effects
- io, alloc, thread, unsafe. Inferred per function. Functions without effects are pure.
- Effect alias mapping:
  - fs -> io
  - net -> io + thread
  - time -> io
  - ffi -> unsafe (plus io/alloc depending on call)
- Effect rows are polymorphic; a generic function may be effect-agnostic with a row variable.

Effect enforcement and budgets
- Pure functions can’t call effectful functions unless the effect is in the row.
- Annotate optional budgets:
  - @effects(io) or @budget(alloc: per_iter <= 0)
- Lints when a loop allocates each iteration; suggests moving allocation out or using arenas.

Suspend/drop boundaries
- Values with non-deferable Drop (OS resources, !Send mutexes) cannot be held across suspension (await/join).
- Compiler enforces drop-before-suspend; suggests do { ... } or using to enforce scope.

# 7) Concurrency

Tasks and structured concurrency
- spawn f(args) returns Task<T>. Task is scoped to the current block unless detached.
- join waits for completion and returns T or Result<T,E> depending on the function.
- cancel propagates to child tasks by default.
- detach explicitly creates a DetachedTask; lints require explicit management.

Select and channels
- select { case v <- ch1: ...; case _ = timeout(100.ms): ...; case else: ... }
- Channel<T> types with send/recv operations. Cross-thread passing requires T: Send.

Async/await sugar
- async def f(...): ... declares a function returning Task<T>.
- await expr is sugar for expr.join() in async contexts.
- Same drop-before-await rules apply.

Typestate-light protocols
- Traits can encode state transitions:
  - File<Open> -> read -> File<Open>; close -> File<Closed>
- Methods may consume self to move between states. The compiler checks type-level protocol order.

# 8) Data layout and FFI

Representation attributes
- @repr(C), @repr(transparent) on types.
- @align(N) on types and fields.
- @pack(N) for packed layout. The compiler warns on misaligned accesses/platform pitfalls.

Pod and Blittable traits
- std.mem.Pod: type is plain-old-data (no Drop, no pointers requiring tracing).
- std.mem.Blittable: safe to memcpy and zero-init.
- Low-level APIs and FFI require these traits where appropriate.

FFI verification
- std.ffi.bindgen parses C headers:
  - Generates @repr(C) types, checked against platform ABI.
  - Emits compile-time tests to assert size/align/field offsets.
  - Wraps lifetimes and ownership in Owned<T>/Borrowed<T>.
- FFI capability:
  - Unsafe foreign calls require ffi capability values; types show where FFI is used.
- Wasm/JS/Python facades provided under std facets (std.wasm, std.js, std.py) with effect annotations (e.g., Python GIL introduces a thread/unsafe effect).

# 9) Macros and compile-time

Recipe macros (safe)
- Typed, hygienic templates declared via @derive(Trait) or @recipe(name, args).
- Must declare an expansion budget (# of AST nodes). Surpassing budget warns or fails under strict CI.
- Expansion type-checks in a macro-IR sandbox before integration.

Unsafe macros (full power, gated)
- @macro(unsafe) items have AST access and can perform arbitrary rewrites.
- Require Unsafe capability and project policy opt-in. Tooling must store expansion diffs for review.

Const-eval
- const fn executes at compile time in a pure sandbox. No effects allowed.
- Results can initialize static data, precompute tables, validate invariants.

# 10) Standard library contract (what the compiler expects/assumes)

Unified std facets (single package, namespaced)
- std.io, std.fs, std.net, std.time, std.concurrent, std.async, std.mem, std.ffi, std.math, std.collections, std.contracts, std.log, std.perf
- Prelude (auto-imported): Option, Result, traits for Eq/Ord/Hash/Show/From/Into, basic collections, iterators.

Capabilities
- Importing a facet that touches the outside world yields a capability token (e.g., Fs, Net, Ffi).
- Capability tokens can be implicitly threaded within a module; crossing module boundaries requires explicit threading (configurable policy).

Container families
- Owned-family: Vec<T>, String, Map<K,V>, etc.
- Rc-family: Rc<T>, RcVec<T>, RcString
- Arena-family: Vec<T, Arena>, Buf<T, Arena>
- APIs are uniform; migration is largely type substitution + ownership annotations.

# 11) Diagnostics: philosophy and mechanics

Error code scheme
- Stable, structured codes: LUMA-[AREA]-[ID], e.g., LUMA-OWN-001, LUMA-PARSE-010, LUMA-ASY-014, LUMA-FFI-003.
- Area taxonomy: PARSE, TYPE, TRAIT, OWN, EFFECT, ASY, LAYOUT, FFI, MACRO, CONST, LINT.

Message structure
- One-line summary
- Why (cause chain)
- One best fix-it (edits with ranges)
- Optional alternatives (collapsed)
- Minimal runnable example (deterministic, using your types)
- Links to versioned offline docs

Parse errors with AST preview
- Show how the parser grouped tokens, e.g., “parsed as (if (...) else (...))” and the most likely intended tree. Offer a fix-it (insert comma, add braces, adjust indent).

Borrow/effect visualizations
- For OWN/EFFECT errors, render a compact graph of lifetimes/effect propagation. Clicking the fix-it applies code edits and re-runs analysis.

Perf lens hints
- Allocation hotspots, inlining/monomorphization bloat, cache-antipatterns discovered in safe passes. Suggestions have estimated impact and references to code.

# 12) Compiler architecture and pipeline

Front-end
- Lexer:
  - Converts source to tokens; implements offside rule by emitting INDENT/DEDENT tokens at newline boundaries outside of (), [], {}.
  - Tokenizes attributes, keywords, identifiers, literals, operators.
- Parser:
  - Precedence-climbing or Pratt parser for expressions.
  - Grammar supports optional braces normalized by formatter.
  - Error recovery produces best-effort AST, capturing parse ambiguities for better diagnostics.
- Formatter:
  - Canonical code style; runs automatically in the toolchain. Removes style disputes and avoids ambiguous parsing constructs.

Name resolution and modules
- Two-pass resolution (imports/types, then values).
- Shadowing is allowed with warnings in strict mode.
- Glob imports are disallowed; import must be explicit (with alias allowed).

Type inference and trait resolution
- Constraint-based Hindley–Milner style with row-polymorphic effects.
- Type holes (_) allowed and filled; if ambiguous, error points to minimal annotation site.
- Trait resolution:
  - Coherence: no overlapping impls in the same coherence set; orphan rules (you can impl either trait or type locally).
  - Specificity: pick the most specific impl deterministically; conflicts => error with tie-breaker explanation.
  - Typeclass dictionary passing at IR level.

Borrow and region analysis
- Affine ownership enforced: no double consumes, no aliasing mutable borrows, borrows don’t outlive owners/regions.
- Region inference for arena/region blocks; borrows tied to lexical scopes.
- ND (non-deferable) values flagged across suspension; enforce drop-before-suspend.

Effects analysis
- Compute effect row per function body; unify at call sites; alias mapping presented in messages/docs.
- Budgets check simple patterns (alloc per iter) with suggestions.

Contracts analysis
- ensure conditions are checked for const-evaluable properties at compile time; otherwise lower to runtime checks (elided in release unless enforced).

Macro expansion
- Recipe macros expand in a typed, hygienic macro-IR; verify budgets; then inject into AST.
- Unsafe macros expand in a sandboxed mode and must pass type checks.

Core IR
- Typed SSA-like IR with:
  - Values, blocks, phi nodes, calls, tail calls
  - Explicit ownership and borrow annotations
  - Effect labels on call sites
  - Attributes for inlining/hints
  - Distinct ops for Task spawn/join/select
- Separate layout metadata for types (repr, align, pack).

Optimization passes
- Early: constant folding, DCE, inlining (budgeted), monomorphization planning
- Alias/escape analysis; stack vs heap placement decisions (within safety rules)
- Loop optimizations (fusion proposals via macros or safe transforms), vectorization hints (delegated to backend)
- Effect-aware motion: don’t hoist IO or allocations across effect boundaries unless proven safe
- ARC/Ref-count combining (eliminate redundant inc/dec pairs)

Monomorphization and generic sharing
- Default: per-type specialization.
- extern "generic" and @generic-share on functions/types produce fat-pointer/vtable-based shared code.
- De-duplication across crates with hashing of monomorphized bodies.

Backends
- LLVM: primary optimized backend.
- C-transpile: secondary backend for portability and debugging (exact semantics, stable mapping).
- Both emit accurate source maps and debug info.

Build system and incremental compilation
- Single-command build; module graph from imports.
- Lockfile records exact versions; vendoring built-in.
- Incremental:
  - Track fine-grained fingerprints (AST hash, type layout hash, IR hash).
  - Reuse previous IR/codegen where safe.
  - Error recovery lets the rest of the project keep compiling.

Testing and PGO
- Built-in test runner for @test and doc-tests.
- Property tests via std.contracts/quickcheck.
- PGO workflow: build with profiling, run, rebuild; compiler surfaces impact locations.

# 13) Whitespace and formatting: exact rules

Offside rule tokenization
- After a newline outside (), [], {}, the lexer measures indentation:
  - If indentation > current indent: emit INDENT; push level.
  - If indentation < current indent: emit N DEDENTs to match; pop levels.
  - If equal: continue.
- Inside (), [], {}: newlines don’t affect block structure.
- A statement continues onto the next line if operator or comma is at the end of the line, or inside open delimiter.

Optional braces
- Braces create explicit blocks; the formatter can insert them in long or nested control structures to aid readability.
- Mixed styles are tolerated, but output is canonical.

Formatter contract
- Idempotent, stable, and authoritative.
- Prevents ambiguous constructs (e.g., a single-line if with nested blocks gets formatted to a canonical multi-line form).
- Enforces spaces in indentation and standardizes trailing commas in multi-line literals.

# 14) Language server and developer UX

LSP features
- Type hovers (including effects and capabilities)
- “Explain this error” shows cause chain, borrow/effect graphs, and fix-it.
- “Why is this effect here?” traces effect sources.
- “Freeze types” writes inferred types into code where requested.
- “Migrate ownership” refactors from Rc to Owned/Arena families with previews.
- Macro expansion preview (safe macros); unsafe macro diff review.

Playground and REPL
- Run snippets, view Core IR/ASM side-by-side.
- Toggle desugarings: last-expression return, try, async/await.

# 15) Concrete spec examples (sanity)

Functions and last-expression return
```
def greet(name: String) -> String:
  "hello, " + name   // returns String implicitly
```

Errors as values
```
def read_all(path: Path) -> Result[String, std.fs.Error]:
  using f = std.fs.open(path, .read)?
  std.io.read_all(f)              // Result
```

Match with guards
```
match token:
  Number(n) if n < 0 -> Err(Negative)
  Number(n)          -> Ok(n)
  _                  -> Err(NotANumber)
```

Borrow and region
```
def sum(xs: [Int]) -> Int:
  let mut acc = 0
  for x in xs: acc += x
  acc

def build(n: Int) -> Int:
  region R:
    let v = Vec<Int, R>::with_capacity(n)
    // v drops here
  0
```

Structured concurrency
```
def fetch_all(urls: [Url]) -> Result[[Bytes], std.net.Error]:
  using client = std.net.Client()?
  let tasks = urls.map(fn(u) spawn client.get(u))
  tasks.map(fn(t) t.join()?)      // no detach; safe and scoped
```

FFI verified
```
@repr(C)
type CPoint = { x: Float64, y: Float64 }

import std.ffi.some_c as c

def distance(p: CPoint) -> Float64:
  c.len(p)    // requires ffi capability; checked layout
```

# 16) Appendices

A) Full keyword list (reserved)
- as, alias, arena, async, await, break, borrow, cancel, continue, defer, def, detach, else, enum, ensure, for, if, impl, import, join, match, mut, newtype, owned, pub, region, return, select, spawn, trait, true, false, type, unsafe, where, while

B) Minimal grammar sketch (informal)
- module := { item }
- item := attr* (pub)? (def | type | alias | newtype | enum | trait | impl)
- def := "def" ident "(" params? ")" ("->" type)? ":" block
- params := param { "," param }
- param := (mut)? (owned | borrow)? ident ":" type
- type := ident | type "[" type_list "]" | "(" type_list? ")" | "{" fields "}" | "&" mut? type | type "<" type_list ">" | type "|" type
- block := NL INDENT { stmt NL } DEDENT | "{" { stmt ";" } "}"
- stmt := let | expr | match | if | while | for | using | defer | ensure
- let := "let" (mut)? pattern "=" expr
- expr := literals | ident | expr binop expr | unop expr | expr "." ident | ident "(" args? ")" | "match" expr ":" cases | "if" expr ":" block ("else" ":" block)? | "while" expr ":" block | "for" pattern "in" expr ":" block | "select" ":" cases | "spawn" expr | "await" expr | "return" expr?
- cases := NL INDENT { pattern ("if" expr)? "->" expr NL } DEDENT

C) Desugarings (normative)
- Try: e? => match e { Ok(v) -> v; Err(e) -> return Err(e) }
- Last-expression return: function tail block last-expr => return last-expr
- async def f(args): body => def f(args) -> Task<T>: spawn { body } (return Task)
- await e => e.join()
- using b = e: block => let tmp = e; defer { drop(tmp) }; block
- ensure c, "m" => if !c: panic_contract("m") (elided in release unless @enforce(always))

D) Safety guarantees (safe subset)
- No use-after-free, double-free, or data races in safe code (enforced by affine ownership, borrow rules, and Send/Sync traits).
- Unsafe capability marks code that escapes guarantees; cannot be hidden by effects or subtyping.

E) Error examples (format)
- See Diagnostics section. Compiler ships with a catalog of top errors and their explanations.
