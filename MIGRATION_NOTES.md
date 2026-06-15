# Migration Notes

Curated analysis of scanner/`apply_migrations.py` hits that were **not** rewritten.
Every entry below was reviewed against the receiver-type ladder and determined to be a
false positive (the property name matched a migrated Gradle accessor, but the actual
receiver at the call site is a non-Gradle type or an unchanged Gradle API). The real
migration sites surfaced by this run (four `CompileOptions.compilerArgs <<` operators and
the `BaseExecSpec.isIgnoreExitValue()` fake override) were rewritten and removed from this
file.

## Category A — `isEnabled(...)` matches (all take an argument; the removed Gradle accessor is the no-arg `isEnabled()`)

### `buildSrc/private/src/main/kotlin/androidx/build/binarycompatibilityvalidator/BinaryCompatibilityValidation.kt`
- line 294 [Cat-A]: `isEnabled` on `org.gradle.caching.configuration.BuildCache.enabled` — receiver `hostManager` is org.jetbrains.kotlin.konan.target.HostManager; `isEnabled(KonanTarget)` is Kotlin/Native, not a Gradle property
  - source: `    return nativeTargets().any { !hostManager.isEnabled(it.konanTarget) }`

### `buildSrc/private/src/main/kotlin/androidx/build/clang/KonanCinteropExt.kt`
- line 77 [Cat-A]: `isEnabled` on `org.gradle.caching.configuration.BuildCache.enabled` — `HostManager().isEnabled(KonanTarget)` is a Kotlin/Native HostManager call, not the no-arg Gradle boolean getter
  - source: `    if (!HostManager().isEnabled(kotlinNativeTarget.konanTarget)) {`

### `buildSrc/private/src/main/kotlin/androidx/build/clang/MultiTargetNativeCompilation.kt`
- line 57 [Cat-A]: `isEnabled` on `org.gradle.caching.configuration.BuildCache.enabled` — `hostManager.isEnabled(konanTarget)` is Kotlin/Native HostManager target support, unrelated to Gradle caching
  - source: `    fun canCompileOnCurrentHost(konanTarget: KonanTarget) = hostManager.isEnabled(konanTarget)`

### `stableaidl/stableaidl-gradle-plugin/src/main/java/androidx/stableaidl/internal/LoggerWrapper.kt`
- line 43 [Cat-A]: `isEnabled` on `org.gradle.caching.configuration.BuildCache.enabled` — `logger` is org.gradle.api.logging.Logger; `isEnabled(LogLevel)` is a log-level predicate, not the removed no-arg `isEnabled()` property
  - source: `        if (!logger.isEnabled(ILOGGER_ERROR)) {`
- line 82 [Cat-A]: `isEnabled` on `org.gradle.caching.configuration.BuildCache.enabled` — same Logger.isEnabled(LogLevel) predicate on a different log level; unchanged in Gradle 10
  - source: `        if (!logger.isEnabled(logLevel)) {`

## Category B — `getName()` matches (overrides of unchanged Gradle/JDK String getters)

### `buildSrc/private/src/main/kotlin/androidx/build/clang/NativeTargetCompilation.kt`
- line 60 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — overrides org.gradle.api.Named.getName(): String (returns String, not migrated), not IvyArtifact
  - source: `    override fun getName(): String = konanTarget.name`

### `buildSrc/public/src/main/kotlin/androidx/build/BundleInsideHelper.kt`
- line 171 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `DontIncludeResourceTransformer.getName()` implements the Shadow plugin Transformer interface (String), not IvyArtifact
  - source: `        override fun getName(): String {`

### `inspection/inspection-gradle-plugin/src/main/kotlin/androidx/inspection/gradle/ShadowDependenciesTask.kt`
- line 150 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `RenameServicesTransformer.getName()` implements the Shadow plugin Transformer interface (String), not IvyArtifact
  - source: `    override fun getName(): String {`

### `profileinstaller/integration-tests/profile-verification/build.gradle`
- line 60 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `file.getName()` is java.io.File.getName(), a JDK call inside a file loop
  - source: `                if (file.getName().endsWith("-release.apk")) {`

## Category B — other matches on non-Gradle / unchanged receivers

### `benchmark/baseline-profile-gradle-plugin/src/main/kotlin/androidx/baselineprofile/gradle/consumer/BaselineProfileConsumerPlugin.kt`
- line 169 [Cat-B]: `getWarnings` on `org.gradle.api.tasks.compile.CompileOptions.warnings` — overrides AgpPlugin.getWarnings() returning the baseline-profile plugin's own `Warnings` type, not CompileOptions
  - source: `    override fun getWarnings() = baselineProfileExtension.warnings`

### `benchmark/baseline-profile-gradle-plugin/src/main/kotlin/androidx/baselineprofile/gradle/utils/AgpPlugin.kt`
- line 232 [Cat-B]: `getWarnings` on `org.gradle.api.tasks.compile.CompileOptions.warnings` — declares `protected open fun getWarnings(): Warnings?`, the plugin's own abstract accessor for its `Warnings` model type
  - source: `    protected open fun getWarnings(): Warnings? = null`
- line 112 [Cat-B]: `getWarnings` on `org.gradle.api.tasks.compile.CompileOptions.warnings` — call to the locally-declared `getWarnings(): Warnings?` (line 232), then `logger.setWarnings(Warnings)`; receiver is the plugin, not CompileOptions
  - source: `                getWarnings()?.let { warnings -> logger.setWarnings(warnings) }`
- line 173 [Cat-B]: `getWarnings` on `org.gradle.api.tasks.compile.CompileOptions.warnings` — second call site of the same locally-declared `getWarnings(): Warnings?`; same custom `Warnings` model
  - source: `                getWarnings()?.let { warnings -> logger.setWarnings(warnings) }`

### `buildSrc/kotlin-dsl-dependency.gradle`
- line 27 [Cat-B]: `getGradleVersion` on `org.gradle.api.tasks.wrapper.Wrapper.gradleVersion` — `project.gradle.getGradleVersion()` is org.gradle.api.invocation.Gradle.getGradleVersion(): String, unchanged; not the Wrapper task property
  - source: `    def dashIndex = project.gradle.getGradleVersion().indexOf("-")`
- line 28 [Cat-B]: `getGradleVersion` on `org.gradle.api.tasks.wrapper.Wrapper.gradleVersion` — same Gradle.getGradleVersion() reference building the kotlin-dsl version string
  - source: `    def kotlinDslVersion = dashIndex == -1 ? project.gradle.getGradleVersion()`
- line 29 [Cat-B]: `getGradleVersion` on `org.gradle.api.tasks.wrapper.Wrapper.gradleVersion` — third reference to Gradle.getGradleVersion() in the same ternary expression
  - source: `            : project.gradle.getGradleVersion().substring(0, dashIndex)`

### `inspection/inspection-gradle-plugin/src/main/kotlin/androidx/inspection/gradle/GenerateInspectionPlatformVersionTask.kt`
- line 88 [Cat-B]: `getVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — calls the task's own `private fun getVersion(): String?` (declared in the same class), not a MavenPublication
  - source: `        file.writeText(getVersion())`

### `lint-checks/build.gradle`
- line 70 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — `mainSources.getOutput()` returns org.gradle.api.tasks.SourceSetOutput, and `.dir(...)` is SourceSetOutput.dir(); not the Jacoco extension
  - source: `mainSources.getOutput().dir(exportTaskProvider.flatMap { it.outputDir })`

### `room3/room3-compiler/build.gradle`
- line 137 [Cat-B]: `getOutputDirectory` on `org.gradle.api.plugins.antlr.AntlrTask.outputDirectory` — receiver is the build's own `GenerateAntlrGrammar` task; `getOutputDirectory()` is its `abstract DirectoryProperty` (already lazy), accessed via `.asFile.get()` — not Gradle's AntlrTask
  - source: `        File outputDirectoryFile = getOutputDirectory().asFile.get()`
- line 141 [Cat-B]: `getAntlrClasspath` on `org.gradle.api.plugins.antlr.AntlrTask.antlrClasspath` — `getAntlrClasspath()` is the `GenerateAntlrGrammar` task's own `abstract ConfigurableFileCollection`, assigned to the javaexec spec classpath; not Gradle's AntlrTask
  - source: `            classpath = getAntlrClasspath()`

## Category C — operator matches on non-Gradle DSL receivers

### `test/ext/junit-gtest/build.gradle`
- line 88 [Cat-C]: `excludes` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.excludes` — `excludes` here is AGP's `packagingOptions.jniLibs.excludes` (a MutableSet<String> in the Android DSL), so `+=` is plain Kotlin set mutation, not a Gradle lazy property
  - source: `            excludes += "**/libc++_shared.so"`
