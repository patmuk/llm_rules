# kotlin.md — Kotlin idioms and forbidden constructs

The Kotlin constructs that realise the functional-first rules R1–R10 of
`LLM_GENERAL/LLM_CODING_STYLE.md` §1 (§1.K), the constructs forbidden
in production Kotlin (§2.K, the Kotlin list of that file's §2) and the
form of Kotlin doc comments. Read it in full whenever you generate
Kotlin code, after `LLM_GENERAL/LLM_CODING_STYLE.md`. For Jetpack
Compose conventions see the project's `LLM/LLM_AREA_PATTERNS.md`. Type
names in the examples are illustrative.

---

## §1.K — Kotlin constructs

Listed in order of frequency, keyed to the rules.

### Collection operations (R1, R3, R4)

- `mapNotNull` — filter + transform when the two are *one operation*
  (a `when` that picks one variant's payload, a lookup that builds).
  Keep `.filter { … }.map { … }` when the predicate and the transform
  are independent stages.
- `partition` for a two-way split; `groupBy`, `associateBy`,
  `associateWith` for keyed ones.
- `firstOrNull { … }` for single-element search;
  `firstNotNullOfOrNull(f)` for search-and-transform.
- `fold` for reductions — the two-stage `.map(build).fold(…)` by
  default (R4); `runningFold` when every step is wanted.
- `any`, `all`, `none`, `count { … }` for boolean and counting
  reductions.
- `flatMap`, `zip`, `withIndex()` when the shape demands.
- Eager chains build a list per stage: add `.asSequence()` when the
  collection is large or the chain ends in an early exit, not by
  default.

### Nullable values and `Result` (R10)

- `?:` for defaults; its right-hand side is evaluated only when needed.
- `x?.let { … } ?: default` — absent ⇒ default, present ⇒ map.
- `x?.let(predicate) == true` for "present and matches"; `takeIf { … }`
  to turn a failed check into `null`.
- `Result.map`, `getOrNull`, `getOrElse { … }`, `fold(onSuccess, onFailure)`
  for chaining. `runCatching` belongs at a boundary (a bridge call, a
  platform API), never around a `suspend` call without rethrowing
  `CancellationException`: it would swallow the coroutine's
  cancellation.

### Control-flow shapes

- **`?: return` / `?: throw`** (R7) for early-return unwrapping —
  preferred over an `if (x == null)` block that only returns.
- **`is` checks and `==` on an `object`** (R5) for state-only checks
  over a sealed type. When the same check appears in several places,
  give the type a property (`val isShipped: Boolean`).
- **`x?.let { … }`** or `if (x != null)` (R6) for one-sided
  conditionals where the absent branch is a no-op; smart casts make the
  second read as plain code.
- **`when` vs `?: return`** (R9) — the value-construction test. Keep
  `when` when its branches are visually parallel; lift to early returns
  when the happy path dwarfs them or nests another `when`.
- **`when` and `if` as expressions** for value mapping. Over a sealed
  type or an enum, a `when` without `else` is checked for
  exhaustiveness: keep it that way, so a new variant is a compile
  error.

  ```kotlin
  val padding = when (size) {
      Size.Small -> Spacing.sm
      Size.Medium -> Spacing.md
      Size.Large -> Spacing.lg
  }
  ```

### Function references (R8)

`.mapNotNull(String::toIntOrNull)`, `.map(Note::id)`, `.filter(::isDue)`
— don't wrap a named function in `{ f(it) }`.

### Imperative `for` reserved for sequential `suspend` calls (R2)

With `ensureActive()` (or another suspension point) between iterations
when the work may be cancelled. Don't functionalise — launching each
call in its own coroutine loses the ordering.

### Values

`val` over `var`; read-only `List`, `Set`, `Map` in signatures; a
`data class` changes by `copy(…)`. A mutable holder (`MutableStateFlow`,
`mutableStateOf`) stays private to the class that owns the state and is
exposed read-only.

### Bridge records

The records a bridge generator emits (UniFFI data classes such as an
`OrderCard` or an `InvoiceView`) are used as they come, no wrapping
`ViewModel` mirroring them a second time. A derived display value is an
extension property next to the composable that needs it.

---

## §2.K — Forbidden in production Kotlin

- The not-null assertion `!!` — use `?:`, `?.let`, a smart cast, or a
  returned error.
- `lateinit var` for a value that may be absent at its first read — use
  a constructor parameter, a nullable type or `by lazy`.
- An unchecked cast `as T` — use `as?` and handle `null`. The one
  exception is a generic type the compiler erases while a key proves it
  (a map of holders keyed by their kind): `@Suppress("UNCHECKED_CAST")`
  on the smallest scope, with a comment naming the key.
- `error(…)`, `TODO()`, `check`, `require`, `checkNotNull`,
  `requireNotNull` or a thrown `IllegalStateException` as error
  handling.
- Throwing accessors: `xs[i]`, `first()`, `last()`, `single()`,
  `Map.getValue`, `substring` with unchecked indices — use
  `getOrNull(i)`, `firstOrNull()`, `lastOrNull()`, `singleOrNull()`,
  `map[key]` with a default.
- `catch (e: Throwable)` or `catch (e: Exception)` around a `suspend`
  call without rethrowing `CancellationException`.

Tests may assert freely (`!!`, `first()`); a failed assertion fails the
test, not the app.

Where a linter is in use, enable the matching rules (e.g. detekt
`UnsafeCallOnNullableType`, `UnsafeCast`, `LateinitUsage`); whether one
is, the project's `LLM/LLM_PROJECT.md` says. Why it matters: an uncaught
exception on Android ends the process, and every unsaved change with it.

---

## Doc comments

KDoc `/** … */` on public types and functions is **expected**
(`LLM_GENERAL/LLM_CODING_STYLE.md` §3); Android Studio shows it on
hover, and the doc comments written in Rust reach the generated Kotlin
through UniFFI. Keep them short: one or two sentences, `[Name]` links
to the types named, `@throws` only when the caller must handle it.
