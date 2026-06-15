# Migration Notes

Curated analysis of every site `apply_migrations.py` deferred for the
`g94-to-PAPI-20260204` distro pair. The mechanically-rewritable sites were
applied by the tool; the real hand-applied sites (MetalavaRunner `ExecSpec`
output streams, four `options.compilerArgs <<` Cat-C operators) were fixed and
removed from this list. What remains below is split into:

- **Confirmed false positives** — the scanner matched a Gradle property *name*,
  but the receiver at the call site is not a migrated `org.gradle` type.
- **Deferred to compile (task 07/08)** — a single test fixture that *implements*
  Gradle `ExecSpec`/`ProcessForkOptions` interfaces; these are interface-method
  override declarations, not call sites, and their correct post-migration shape
  depends on the migrated interface signatures.

## Confirmed false positives

### baseline-profile plugin — own `Warnings` type and AndroidX logger (not `CompileOptions`)
- line 169 [Cat-B] `getWarnings` on `CompileOptions.warnings` — `BaselineProfileConsumerPlugin.getWarnings()` returns the plugin's own `Warnings?`, delegating to `baselineProfileExtension.warnings`
  - source: `    override fun getWarnings() = baselineProfileExtension.warnings`
- line 112 [Cat-A] `setWarnings` on `CompileOptions.warnings` — `logger.setWarnings(Warnings)` on AndroidX baseline-profile logger, not `CompileOptions`
  - source: `                getWarnings()?.let { warnings -> logger.setWarnings(warnings) }`
- line 173 [Cat-A] `setWarnings` on `CompileOptions.warnings` — `logger.setWarnings(Warnings)` on AndroidX baseline-profile logger, not `CompileOptions`
  - source: `                getWarnings()?.let { warnings -> logger.setWarnings(warnings) }`
- line 122 [Cat-A] `setWarnings` on `CompileOptions.warnings` — call to local `fun setWarnings()` helper declared in `AgpPlugin.configureWithAndroidPlugin`, no receiver
  - source: `                setWarnings()`
- line 139 [Cat-A] `setWarnings` on `CompileOptions.warnings` — call to local `fun setWarnings()` helper declared in `AgpPlugin.configureWithAndroidPlugin`, no receiver
  - source: `                setWarnings()`
- line 156 [Cat-A] `setWarnings` on `CompileOptions.warnings` — call to local `fun setWarnings()` helper declared in `AgpPlugin.configureWithAndroidPlugin`, no receiver
  - source: `                setWarnings()`
- line 112 [Cat-B] `getWarnings` on `CompileOptions.warnings` — `AgpPlugin.getWarnings()` returns the plugin's own `Warnings?`, not a `CompileOptions` boolean
  - source: `                getWarnings()?.let { warnings -> logger.setWarnings(warnings) }`
- line 173 [Cat-B] `getWarnings` on `CompileOptions.warnings` — `AgpPlugin.getWarnings()` returns the plugin's own `Warnings?`, not a `CompileOptions` boolean
  - source: `                getWarnings()?.let { warnings -> logger.setWarnings(warnings) }`
- line 232 [Cat-B] `getWarnings` on `CompileOptions.warnings` — declaration of `AgpPlugin.getWarnings(): Warnings?`, the plugin's own open method
  - source: `    protected open fun getWarnings(): Warnings? = null`

### protobuf builder (not `EarModule`)
- line 663 [Cat-A] `setPath` on `EarModule.path` — `PathProto.Path.Builder.setPath(String)`, a generated protobuf builder method, not a Gradle Ear descriptor
  - source: `                    .setSourcePath(PathProto.Path.newBuilder().setPath(path).build())`

### `java.io.File` (not Gradle `ForkOptions`/`IvyArtifact`)
- line 106 [Cat-A] `setExecutable` on `ForkOptions.executable` — `java.io.File.setExecutable(boolean)` on `xcodeGenBinary`, a JDK API
  - source: `        require(xcodeGenBinary.setExecutable(true)) { "Cannot mark $xcodeGenBinary executable." }`
- line 60 [Cat-B] `getName` on `IvyArtifact.name` — `java.io.File.getName()` on the `file` loop variable
  - source: `                if (file.getName().endsWith("-release.apk")) {`

### `org.gradle.api.invocation.Gradle.getGradleVersion()` (not `Wrapper.gradleVersion`)
- line 27 [Cat-B] `getGradleVersion` on `Wrapper.gradleVersion` — receiver is `project.gradle` (`org.gradle.api.invocation.Gradle`); `getGradleVersion()` returns `String`, unchanged in Gradle 10
  - source: `    def dashIndex = project.gradle.getGradleVersion().indexOf("-")`
- line 28 [Cat-B] `getGradleVersion` on `Wrapper.gradleVersion` — receiver is `project.gradle` (`org.gradle.api.invocation.Gradle`); `getGradleVersion()` returns `String`, unchanged in Gradle 10
  - source: `    def kotlinDslVersion = dashIndex == -1 ? project.gradle.getGradleVersion()`
- line 29 [Cat-B] `getGradleVersion` on `Wrapper.gradleVersion` — receiver is `project.gradle` (`org.gradle.api.invocation.Gradle`); `getGradleVersion()` returns `String`, unchanged in Gradle 10
  - source: `            : project.gradle.getGradleVersion().substring(0, dashIndex)`

### `MavenArtifactRepository.setUrl(Object)` with a `File` arg (only `setUrl(URI)` was removed)
- line 145 [Cat-A] `setUrl` on `UrlArtifactRepository.url` — `getRepositoryDirectory()` returns `java.io.File`, so this binds to the surviving `setUrl(Object)` overload; removed accessor is `setUrl(java.net.URI)` only
  - source: `            it.maven { repo -> repo.setUrl(getRepositoryDirectory()) }`
- line 146 [Cat-A] `setUrl` on `UrlArtifactRepository.url` — `getPerProjectRepositoryDirectory()` returns `java.io.File`, so this binds to the surviving `setUrl(Object)` overload; removed accessor is `setUrl(java.net.URI)` only
  - source: `            it.maven { repo -> repo.setUrl(getPerProjectRepositoryDirectory()) }`

### `SourceDirectorySet.setIncludes` (not in migration data)
- line 83 [Cat-A] `setIncludes` on `JacocoTaskExtension.includes` — `resources` is `kmpExtension.sourceSets["androidMain"].resources` (a `SourceDirectorySet`); `setIncludes` is not a migrated property (only `JacocoTaskExtension.includes` is in the data)
  - source: `        resources.setIncludes(includes)`

### Kotlin/Native `HostManager.isEnabled(KonanTarget)` (not Gradle `BuildCache`/`JacocoTaskExtension`)
- line 294 [Cat-A] `isEnabled` on `BuildCache.enabled` — `hostManager` is `org.jetbrains.kotlin.konan.target.HostManager`; `isEnabled(KonanTarget)` takes an argument, unrelated to the no-arg `enabled` getter
  - source: `    return nativeTargets().any { !hostManager.isEnabled(it.konanTarget) }`
- line 77 [Cat-A] `isEnabled` on `BuildCache.enabled` — `HostManager().isEnabled(KonanTarget)` (Kotlin/Native), takes an argument, unrelated to the no-arg `enabled` getter
  - source: `    if (!HostManager().isEnabled(kotlinNativeTarget.konanTarget)) {`
- line 57 [Cat-A] `isEnabled` on `BuildCache.enabled` — `hostManager.isEnabled(KonanTarget)` (Kotlin/Native), takes an argument, unrelated to the no-arg `enabled` getter
  - source: `    fun canCompileOnCurrentHost(konanTarget: KonanTarget) = hostManager.isEnabled(konanTarget)`

### `org.gradle.api.logging.Logger.isEnabled(LogLevel)` predicate (not the `enabled` property getter)
- line 43 [Cat-A] `isEnabled` on `BuildCache.enabled` — `LoggerWrapper`'s `logger: org.gradle.api.logging.Logger`; `isEnabled(LogLevel)` is the log-level predicate (takes an argument), not a removed `enabled` accessor
  - source: `        if (!logger.isEnabled(ILOGGER_ERROR)) {`
- line 82 [Cat-A] `isEnabled` on `BuildCache.enabled` — `LoggerWrapper`'s `logger: org.gradle.api.logging.Logger`; `isEnabled(LogLevel)` is the log-level predicate (takes an argument), not a removed `enabled` accessor
  - source: `        if (!logger.isEnabled(logLevel)) {`

### `Named.getName()` overrides returning `String` (not `IvyArtifact.name`)
- line 60 [Cat-B] `getName` on `IvyArtifact.name` — `NativeTargetCompilation.getName()` override implementing `org.gradle.api.Named`, returns `String` (unchanged)
  - source: `    override fun getName(): String = konanTarget.name`
- line 171 [Cat-B] `getName` on `IvyArtifact.name` — `BundleInsideHelper` `Named.getName()` override, returns `String` (unchanged)
  - source: `        override fun getName(): String {`
- line 150 [Cat-B] `getName` on `IvyArtifact.name` — `ShadowDependenciesTask` `Named.getName()` override, returns `String` (unchanged)
  - source: `    override fun getName(): String {`

### task's own method / property (not the matched Gradle type)
- line 88 [Cat-B] `getVersion` on `MavenPublication.version` — `GenerateInspectionPlatformVersionTask.getVersion()` is the task's own method returning `String` (from `inspectionProjectVersion.get()` or a prebuilt version)
  - source: `        file.writeText(getVersion())`
- line 137 [Cat-B] `getOutputDirectory` on `AntlrTask.outputDirectory` — custom `GenerateAntlrGrammar.getOutputDirectory()` is the task's own `DirectoryProperty`; `.asFile.get()` already uses the provider API
  - source: `        File outputDirectoryFile = getOutputDirectory().asFile.get()`
- line 141 [Cat-B] `getAntlrClasspath` on `AntlrTask.antlrClasspath` — custom `GenerateAntlrGrammar.getAntlrClasspath()` is the task's own `ConfigurableFileCollection`, assigned to the `javaexec` spec's `classpath`
  - source: `            classpath = getAntlrClasspath()`

### `SourceSet.getOutput()` (not `JacocoTaskExtension.output`)
- line 70 [Cat-B] `getOutput` on `JacocoTaskExtension.output` — `mainSources` is a `SourceSet`; `getOutput()` returns `SourceSetOutput`, unchanged
  - source: `mainSources.getOutput().dir(exportTaskProvider.flatMap { it.outputDir })`

### AGP `jniLibs.excludes` packaging DSL (not `JacocoTaskExtension.excludes`)
- line 88 [Cat-C] `excludes` on `JacocoTaskExtension.excludes` — inside `packagingOptions { jniLibs { ... } }`; receiver is AGP's `com.android.build.api.dsl.JniLibsPackaging.excludes` (a `MutableSet<String>` with its own setter), not a Gradle core lazy property
  - source: `            excludes += "**/libc++_shared.so"`

## Deferred to compile (task 07/08) — `FakeGradleExecOperations.kt` test fixture

`CapturingExecSpec : ExecSpec` and `FakeGradleExecOperations : ExecOperations`
(in `src/test`) *implement* the Gradle `ExecSpec`/`BaseExecSpec`/`ProcessForkOptions`
interfaces. The hits below are `override fun set*`/`is*` declarations, not call
sites: their correctness depends on the post-migration interface signatures
(removed setters, new `Property`-returning getters). These test sources are not
compiled by `./gradlew help` or `:assemble`, so they cannot be validated in this
static task; defer the interface-shape rewrite to compile output in task 07/08.

- line 59 [Cat-A] `setExecutable` on `ForkOptions.executable` — `CapturingExecSpec.setExecutable(Any)` interface override declaration
  - source: `    override fun setExecutable(p0: Any) {`
- line 63 [Cat-A] `setExecutable` on `ForkOptions.executable` — `CapturingExecSpec.setExecutable(String)` interface override declaration
  - source: `    override fun setExecutable(p0: String) {`
- line 67 [Cat-A] `setStandardOutput` on `AbstractExecTask.standardOutput` — `CapturingExecSpec.setStandardOutput(OutputStream)` interface override declaration
  - source: `    override fun setStandardOutput(p0: OutputStream): BaseExecSpec {`
- line 72 [Cat-A] `setCommandLine` on `BaseExecSpec.commandLine` — `CapturingExecSpec.setCommandLine(List)` interface override declaration (commandLine is read_only)
  - source: `    override fun setCommandLine(p0: MutableList<String>) {`
- line 77 [Cat-A] `setCommandLine` on `BaseExecSpec.commandLine` — `CapturingExecSpec.setCommandLine(vararg Any)` interface override declaration (commandLine is read_only)
  - source: `    override fun setCommandLine(vararg p0: Any) {`
- line 82 [Cat-A] `setCommandLine` on `BaseExecSpec.commandLine` — `CapturingExecSpec.setCommandLine(Iterable)` interface override declaration (commandLine is read_only)
  - source: `    override fun setCommandLine(p0: MutableIterable<*>) {`
- line 111 [Cat-A] `setWorkingDir` on `ProcessForkOptions.workingDir` — `CapturingExecSpec.setWorkingDir(File?)` interface override declaration
  - source: `    override fun setWorkingDir(p0: File?) {`
- line 115 [Cat-A] `setWorkingDir` on `ProcessForkOptions.workingDir` — `CapturingExecSpec.setWorkingDir(Any?)` interface override declaration
  - source: `    override fun setWorkingDir(p0: Any?) {`
- line 123 [Cat-A] `setEnvironment` on `ProcessForkOptions.environment` — `CapturingExecSpec.setEnvironment(Map)` interface override declaration
  - source: `    override fun setEnvironment(p0: MutableMap<String, *>) {`
- line 147 [Cat-A] `setIgnoreExitValue` on `AbstractExecTask.ignoreExitValue` — `CapturingExecSpec.setIgnoreExitValue(Boolean)` interface override declaration
  - source: `    override fun setIgnoreExitValue(p0: Boolean): BaseExecSpec {`
- line 156 [Cat-A] `setStandardInput` on `AbstractExecTask.standardInput` — `CapturingExecSpec.setStandardInput(InputStream?)` interface override declaration
  - source: `    override fun setStandardInput(p0: InputStream?): BaseExecSpec {`
- line 165 [Cat-A] `setErrorOutput` on `AbstractExecTask.errorOutput` — `CapturingExecSpec.setErrorOutput(OutputStream?)` interface override declaration
  - source: `    override fun setErrorOutput(p0: OutputStream?): BaseExecSpec {`
- line 178 [Cat-A] `isIgnoreExitValue` on `AbstractExecTask.ignoreExitValue` — `CapturingExecSpec.isIgnoreExitValue()` interface override declaration (boolean getter)
  - source: `    override fun isIgnoreExitValue(): Boolean {`
- line 190 [Cat-A] `setArgs` on `AbstractExecTask.args` — `CapturingExecSpec.setArgs(List)` interface override declaration
  - source: `    override fun setArgs(p0: MutableList<String>): ExecSpec {`
- line 196 [Cat-A] `setArgs` on `AbstractExecTask.args` — `CapturingExecSpec.setArgs(Iterable)` interface override declaration
  - source: `    override fun setArgs(p0: MutableIterable<*>): ExecSpec {`
