# Clean Architecture Guidelines (KMP-Ready)

## 1. Domain Layer Rules (Pure Kotlin)
1. **Zero Framework Dependencies**:
   - Strictly prohibit any import starting with `android.*`.
   - Never import `android.content.Context`, `android.os.Bundle`, or `android.util.Log`.
   - Never use Android lifecycle annotations or view models in the domain layer.
2. **KMP Compatibility**:
   - All domain entities, UseCases, and repository interfaces must compile under Kotlin Multiplatform `commonMain`.
   - Use standard Kotlin libraries only: `kotlinx.coroutines`, `kotlinx.datetime`, `kotlin.time.Duration`.
3. **Single-Expression UseCases**:
   - Model UseCases as single-purpose interactors with `operator fun invoke(...)`.
   - Prefer single-expression bodies: `operator fun invoke(id: UserId): Flow<User> = repository.observeUser(id)`.

## 2. Data Layer Rules (Encapsulation & Persistence)
1. **Information Hiding**:
   - Room `@Entity`, `@Dao`, and Retrofit API services must remain `internal` to the data layer.
   - Domain layer must only see the clean repository interface.
2. **One-Liner Extension Mappers**:
   - Never pass raw API DTOs or database entities to the domain layer.
   - Use extension functions: `fun UserDto.toDomain(): User = User(...)`.
3. **Jetpack DataStore**:
   - Use `PreferencesDataStore` or `ProtoDataStore` for preferences. `SharedPreferences` is deprecated.

## 3. Dependency Injection (Dagger Hilt)
1. Bind repository implementations using `@Binds` in abstract Hilt modules.
2. Use `@Singleton` for repositories and Room database instances.
3. Use `@ViewModelScoped` for presentation-specific state holders.
4. **Hilt Compose ViewModel Import Rule**:
   - Strictly use `import androidx.hilt.lifecycle.viewmodel.compose.hiltViewModel`.
   - Never use the deprecated `import androidx.hilt.navigation.compose.hiltViewModel`.

## 4. KTX, `kotlin.time.Duration`, KotlinX & Lint Hygiene Standard
1. **Android KTX Extensions (`UseKtx` — STRICT)**:
   - Always use `string.toUri()` (`import androidx.core.net.toUri`) instead of `Uri.parse(string)`.
   - Always use `hex.toColorInt()` (`import androidx.core.graphics.toColorInt`) instead of `Color.parseColor(hex)`.
   - Always use `bitmap.scale(w, h)` (`import androidx.core.graphics.scale`) instead of `Bitmap.createScaledBitmap(bitmap, w, h, true)`.
2. **Strict `kotlin.time.Duration` & `kotlinx.*` Standard**:
   - **NEVER** pass raw `Long` milliseconds to `delay(...)`, `withTimeout(...)`, or `SharingStarted.WhileSubscribed(...)`.
   - **ALWAYS** use typed `Duration` (`500.milliseconds`, `5.seconds`) via `kotlin.time.Duration.Companion.*` and `kotlinx.coroutines.flow.WhileSubscribed(5.seconds)`.
   - Store coroutine interval constants as `Duration` (e.g., `private val POLL_INTERVAL = 500.milliseconds`), not raw `Long`.
   - Use `kotlinx.collections.immutable` (`ImmutableList`, `ImmutableMap`) in Compose state models and `kotlinx.coroutines` structured concurrency.
3. **Reusable Library vs Host App Separation**:
   - Keep showcase screens, Navigation graphs (`NavHost` / Navigation 3), host `ViewModel`s, host `Theme`, and app strings inside `:app` — never inside a reusable library module.
   - Never declare or instantiate repositories inside `@Composable` functions; wire repositories in `ViewModel` / DI / `Activity`.
4. **No Inline Fully-Qualified Calls**:
   - Never write `kotlin.math.abs(x)`, `kotlin.math.max(a, b)`, or `java.util.UUID.randomUUID()` inline in code. Always import the symbol at the top of the file (`import kotlin.math.abs`) and call `abs(x)`.
5. **Functional Iteration Over Imperative Loops**:
   - Use `.forEach { ... }`, `.forEachIndexed { index, item -> ... }`, `.map { ... }`, `.filter { ... }` instead of imperative `for (item in list)` loops.
6. **Zero Compiler & Lint Warnings**:
   - Remove all unused imports, unused parameters (use `_` in lambdas), and unnecessary `@OptIn(Experimental...)` annotations.
   - Always run `./gradlew lintDebug` (or target module lint) and fix all warnings before finishing.

## 5. KDocs Documentation Standard
- Document every public interface, class, and method.
- Explain parameter requirements, invariants, and threading context.
