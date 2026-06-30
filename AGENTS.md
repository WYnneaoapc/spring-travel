# spring-travel

A small Spring Framework learning module. The single deployable is a Java app
(`com.happywynne.spring.travel.TravelStart`); the core functionality being
exercised is Spring dependency injection (loading an `ApplicationContext` from
`src/main/resources/spring-config.xml` and resolving beans).

## Cursor Cloud specific instructions

- Build tool: Gradle via the committed wrapper (`./gradlew`). JDK 21 is required
  and is provided by the environment. Do not run a bare `gradle` (not installed) —
  always use `./gradlew`.
- The original `spring-travel.gradle` is NOT a working build file: it depends on
  local source modules (`:spring-beans`, `:spring-core`, `:spring-context`,
  `:spring-aop`) from a Spring Framework fork that is not part of this repo, and
  uses Gradle configurations (`compile`/`testCompile`) removed in Gradle 7+. The
  active build lives in `build.gradle` + `settings.gradle`, which pull the
  published Spring artifacts from Maven Central instead. Gradle ignores
  `spring-travel.gradle` (non-standard name); it is kept only for reference.
- Common commands (run from repo root):
  - Build + test: `./gradlew build`
  - Tests only: `./gradlew test` (test prints the resolved bean's name `ChenHao`)
  - Run the app: `./gradlew run` (its `main()` is empty, so it starts and exits
    cleanly — Spring DI is demonstrated by the test, not by `main`).
- There is no separate linter; `./gradlew check` runs the test suite, and javac
  warnings surface during `compileJava`.
