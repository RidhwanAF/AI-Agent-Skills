---
name: android_architecture
description: "Enforces enterprise Clean Architecture, pure KMP-ready domain layers (zero android.* dependencies), reactive Room/Retrofit data persistence, Dagger Hilt DI, and comprehensive KDocs documentation."
---

# 🏛️ Android & KMP Clean Architecture (/android-architecture)

The **Android Clean Architecture Skill** enforces strict separation of concerns across mobile and multiplatform codebases. It guarantees that business logic remains completely decoupled from platform frameworks, ensuring effortless testing, maintainability, and instant readiness for Kotlin Multiplatform (KMP).

---

## 🧭 Connected Skills & Routing

```mermaid
flowchart LR
    AA(["🏛️ /android-architecture"])
    
    CUI(["🎨 /compose-ui"])
    AT(["🧪 /android-testing"])
    GBH(["🐘 /gradle-build-hygiene"])
    ADR(["📜 /adr-analyze"])
    CR(["📝 /changelog-recorder"])

    AA -->|Supplies Domain/State to| CUI
    AA -->|Provides UseCases to| AT
    AA -->|Dependencies Managed by| GBH
    AA -->|Major Decisions Logged in| ADR
    AA -->|Changes Documented in| CR
```

---

## 🏗️ 1. Layer Boundary Rules (KMP-Ready)

```mermaid
graph TD
    subgraph PresentationLayer ["🎨 Presentation Layer (Android / Desktop / Web)"]
        VM["ViewModel (StateFlow<UiState>)"]
    end

    subgraph DomainLayer ["🧠 Domain Layer (Pure Kotlin / KMP commonMain)"]
        direction TB
        UC["UseCase / Interactor<br/>(operator fun invoke)"]
        Entities["Domain Models / Value Classes"]
        RepoInterface["Repository Interface"]
        UC --> Entities
        UC --> RepoInterface
    end

    subgraph DataLayer ["💾 Data Layer (Platform Specific / Android)"]
        direction TB
        RepoImpl["Repository Implementation"]
        RoomDB[("Room Database (Local Cache)")]
        RetrofitAPI["Retrofit / Ktor API (Remote)"]
        Mappers["Single-Expression Extension Mappers"]
        RepoImpl --> RoomDB
        RepoImpl --> RetrofitAPI
        RepoImpl --> Mappers
    end

    VM -->|Executes| UC
    RepoImpl -.->|Implements| RepoInterface
```

### A. Domain Layer (Pure Kotlin — Zero Framework Leakage)
- **Zero Android Imports**: The domain layer MUST NEVER import `android.*` packages (e.g. no `android.os.Bundle`, no `android.content.Context`, no `android.util.Log`).
- **KMP Ready (`commonMain`)**: All entities, UseCases, and repository interfaces must reside in pure Kotlin source sets capable of compilation to iOS, Desktop, and Web.
- **Single-Expression UseCases**: UseCases must have a single public responsibility exposed via `operator fun invoke`:
  ```kotlin
  /**
   * Retrieves active user subscriptions with offline fallback.
   *
   * @property repository Domain contract for user subscription persistence.
   */
  class GetUserSubscriptionsUseCase @Inject constructor(
      private val repository: SubscriptionRepository,
  ) {
      /**
       * Emits subscription updates reactively.
       *
       * @param userId The unique identifier of the target user.
       * @return A cold [Flow] emitting the current [UserSubscription].
       */
      operator fun invoke(userId: UserId): Flow<UserSubscription> = repository.observeSubscriptions(userId)
  }
  ```
- **Type-Safe Value Classes**: Wrap domain identifiers in `@JvmInline value class` for zero runtime memory overhead:
  ```kotlin
  /** Unique domain identifier for a user entity. */
  @JvmInline
  value class UserId(val value: String)
  ```

### B. Data Layer (Encapsulation & Extension Mappers)
- Implement repository interfaces defined in Domain.
- Keep Room entities, Retrofit DTOs, and serialization annotations (`@Serializable`, `@Entity`) strictly inside the Data layer.
- Transform data to domain using concise, single-expression extension mappers:
  ```kotlin
  /** Maps database entity to pure domain model. */
  fun UserEntity.toDomain(): User = User(id = UserId(id), name = name, email = email)

  /** Maps network DTO to database entity for local caching. */
  fun UserDto.toEntity(): UserEntity = UserEntity(id = id, name = name, email = email)
  ```

### C. Dependency Injection (Dagger Hilt & Compose ViewModel Import)
- Bind repository implementations to domain interfaces via `@Binds` in dedicated Hilt modules (`@InstallIn(SingletonComponent::class)`).
- Scope expensive resources (`@Singleton`) and ViewModel dependencies (`@ViewModelScoped`).
- **Mandatory Non-Deprecated `hiltViewModel` Import in Compose**:
  - When consuming a `@HiltViewModel` in Jetpack Compose, **ALWAYS** import from:
    ```kotlin
    import androidx.hilt.lifecycle.viewmodel.compose.hiltViewModel
    ```
  - **NEVER** use the deprecated import `import androidx.hilt.navigation.compose.hiltViewModel`!
  - Always place `modifier: Modifier = Modifier` at the **very first top parameter (`#1`)** of the Screen Composable declaration before `viewModel: MyViewModel = hiltViewModel()`.

---

## ✍️ 2. Clean Code, KTX Extensions, Lint Hygiene & Anti-Slop Discipline

1. **Android KTX Extensions Over Java/Static Calls (`androidx.core.*` — STRICT)**:
   - **NEVER** use `Uri.parse(urlString)` — **ALWAYS** import `androidx.core.net.toUri` and call `urlString.toUri()`.
   - **NEVER** use `Color.parseColor(hex)` — **ALWAYS** import `androidx.core.graphics.toColorInt` and call `hex.toColorInt()`.
   - **NEVER** use `Bitmap.createScaledBitmap(bmp, w, h, true)` — **ALWAYS** import `androidx.core.graphics.scale` and call `bmp.scale(w, h)`.
   - **NEVER** use manual `sharedPreferences.edit().putString(...).apply()` — **ALWAYS** use `sharedPreferences.edit { putString(...) }` (or migrate to DataStore).
   - **NEVER** use `View.VISIBLE` / `View.GONE` assignments in legacy views — **ALWAYS** use `view.isVisible = true` from `androidx.core.view.isVisible`.
2. **Clean Top-Level Imports (Zero Inline Fully-Qualified Package Calls)**:
   - **NEVER** write inline fully-qualified package calls inside functions or expressions (e.g., `kotlin.math.abs(x)`, `kotlin.math.max(a, b)`, `kotlin.math.roundToInt()`, `java.util.UUID.randomUUID()`).
   - **ALWAYS** add the explicit top-level `import` statement at the top of the file (`import kotlin.math.abs`, `import kotlin.math.max`, `import kotlin.math.roundToInt`, `import java.util.UUID`) and invoke the short function name (`abs(x)`, `max(a, b)`, `UUID.randomUUID()`).
3. **Functional Collection Operations Over Imperative Loops**:
   - Prefer idiomatic functional operators (`forEach`, `forEachIndexed`, `map`, `filter`, `firstOrNull`, `any`, `all`, `associateBy`, `sumOf`) over verbose imperative `for (item in list)` or index loops `for (i in 0 until list.size)`.
   - Only use a `for` loop when `suspend` calls inside a non-inline boundary or early non-local `break`/`continue` labels genuinely require it.
4. **Zero Unused Imports, Unused Parameters & Redundant `@OptIn`**:
   - **Unused Imports**: Audit every file's import block before finishing. Remove every single unused import and never use wildcard imports (`import foo.*`).
   - **Unused Parameters**: Never leave unused parameters in functions, constructors, or lambdas. If a lambda parameter is unused, replace it with `_` (e.g., `{ _, item -> ... }`). If a function parameter is unused, remove it from the signature.
   - **No Redundant `@OptIn(Experimental...)`**: Never slap `@OptIn(ExperimentalMaterial3Api::class)`, `@OptIn(ExperimentalCoroutinesApi::class)`, or `@OptIn(ExperimentalFoundationApi::class)` on a file, class, or function unless an experimental symbol is *actually* invoked inside that scope. If a previously experimental API has stabilized or was removed, immediately delete the redundant `@OptIn` annotation and its import.
5. **Mandatory Automated Lint & Compiler Verification (Strict Zero-Suppression)**:
   - Whenever creating or modifying Android/Kotlin code, you **MUST** run the project's lint/compiler verification (`./gradlew lintDebug` or `./gradlew :module:lintDebug` and `./gradlew compileDebugKotlin`) and fix all reported warnings (`UseKtx`, `UnusedImport`, `UnusedParameter`, `RedundantOptIn`, `ObsoleteSdkInt`, etc.) before completing the task.
   - **NEVER** hide lint/compiler errors with `@Suppress`, `@SuppressLint`, `@SuppressWarnings`, or Gradle `lint { disable += ...; abortOnError = false; ignoreWarnings = true }` unless there is genuinely no other way to fix it or the user explicitly asks to suppress it.
6. **Mandatory KDocs**: All public classes, interfaces, and functions must feature clear KDocs documenting their intention, parameters, and return types.
7. **No Robotic Comments & No Dead Code**: Remove filler comments (`// Assigning variable`, `// Return result`) and commented-out code blocks.
8. **Strict `kotlin.time.Duration` & `kotlinx.*` Time Safety (ZERO Raw `Long` Milliseconds)**:
   - **NEVER** pass raw `Long` milliseconds to `delay(...)`, `withTimeout(...)`, `debounce(...)`, or `SharingStarted.WhileSubscribed(...)` (e.g., ❌ `delay(500L)`, ❌ `delay(POLL_MS)`, ❌ `WhileSubscribed(5_000L)`).
   - **ALWAYS** import `kotlin.time.Duration.Companion.milliseconds` / `seconds` / `minutes` and pass typed `Duration`:
     - ✅ `delay(500.milliseconds)` / `delay(POLL_INTERVAL)` where `val POLL_INTERVAL = 500.milliseconds`
     - ✅ `withTimeout(5.seconds) { ... }`
     - ✅ `SharingStarted.WhileSubscribed(stopTimeout = 5.seconds)` (`import kotlinx.coroutines.flow.WhileSubscribed`)
   - Prefer modern **KotlinX** libraries (`kotlinx.coroutines`, `kotlinx.collections.immutable`, `kotlinx.serialization`, `kotlinx.datetime`) over legacy Java equivalents (`java.util.Timer`, mutable `List`/`Map` in Compose state, `Gson`, `java.util.Date`).
9. **Reusable Library Module Hygiene (Zero Host App Leakage)**:
   - A reusable Android library module MUST contain **only** reusable SDK layers (`domain/`, `data/`, reusable `presentation/` modifiers/engines/shaders) — **NEVER** put showcase app screens, host `NavHost`/Navigation routes, host app `ViewModel`s, host `Theme`, or host app UI strings inside the library module; keep all of those in `:app`.
   - **NEVER** instantiate or look up data repositories (`SonicDataFactory`, `*Repository`) inside `@Composable` functions; always inject or wire them in `ViewModel` / DI / `Activity` and pass immutable state down.

---

## ✅ 3. Do's & ❌ Don'ts (Latest Stable Kotlin 2.x & AndroidX)

| Topic | ❌ DON'T (Deprecated / Legacy) | ✅ DO (Latest Stable) |
| :--- | :--- | :--- |
| **Enum iteration** | `MyEnum.values()` | `MyEnum.entries` (Kotlin 1.9+/2.x) |
| **State / Singletons** | `object Loading : UiState()` | `data object Loading : UiState` + `sealed interface` |
| **Preferences** | `SharedPreferences` | `DataStore<Preferences>` / Proto DataStore |
| **URI, Color & Bitmap KTX** | `Uri.parse(url)` / `Color.parseColor(hex)` / `Bitmap.createScaledBitmap(...)` | `url.toUri()` (`androidx.core.net.toUri`) / `hex.toColorInt()` / `bmp.scale(w, h)` |
| **Coroutines `delay` & Timeouts** | `delay(500L)` / `WhileSubscribed(5_000L)` | `delay(500.milliseconds)` / `SharingStarted.WhileSubscribed(stopTimeout = 5.seconds)` |
| **Coroutines in ViewModel** | `GlobalScope.launch { ... }` | `viewModelScope.launch { ... }` or `stateIn(..., SharingStarted.WhileSubscribed(5.seconds), ...)` |
| **Notification Listener I/O** | Querying `activeNotifications` or decoding Bitmaps directly on main thread in `onListenerConnected` / `onNotificationPosted` | Sequential `CoroutineScope(SupervisorJob() + Dispatchers.IO.limitedParallelism(1))` cancelled in `onDestroy()` to comply with `@WorkerThread` |

---

## ⚙️ 4. Android Service & Background Worker-Thread Compliance

Framework callbacks on `NotificationListenerService` (`onListenerConnected`, `onNotificationPosted`, `onNotificationRemoved`) and standard `Service` components are triggered on the application's Main Looper. 

### Worker-Thread Rule for Notification Listeners:
Methods like `activeNotifications`, `packageManager.getApplicationIcon()`, `icon.loadDrawable()`, or attachment stream decoding from `contentResolver.openInputStream(uri)` can be annotated with `@WorkerThread` or cause main-thread jank and lint errors (`Call must be from @WorkerThread, but super method NotificationListenerService.onListenerConnected(…) is allowing @{Main,Ui}`).

```kotlin
class MyNotificationListenerService : NotificationListenerService() {

    // Sequential I/O dispatcher prevents race conditions between posted/removed events
    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO.limitedParallelism(1))

    override fun onDestroy() {
        serviceScope.cancel()
        super.onDestroy()
    }

    override fun onListenerConnected() {
        super.onListenerConnected()
        serviceScope.launch {
            refreshActiveNotifications()
        }
    }

    override fun onNotificationPosted(sbn: StatusBarNotification?, rankingMap: RankingMap?) {
        super.onNotificationPosted(sbn, rankingMap)
        val notif = sbn ?: return
        serviceScope.launch {
            processIncomingNotification(notif, rankingMap)
        }
    }
}
```

---

## 📚 5. Official References

- **Guide to App Architecture**: `https://developer.android.com/topic/architecture`
- **Android KTX Extensions**: `https://developer.android.com/kotlin/ktx`
- **Kotlin 2.x What's New**: `https://kotlinlang.org/docs/whatsnew20.html`
- **Coroutines Best Practices**: `https://developer.android.com/kotlin/coroutines/coroutines-best-practices`
