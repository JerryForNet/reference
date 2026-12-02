Gradle 备忘清单
===

Gradle 是一个基于 Groovy / Kotlin DSL 的现代构建系统，广泛用于 Java、Kotlin、Android 与 Spring Boot 项目。本文整理了 Gradle 常用命令、构建脚本写法、依赖管理、任务编排与性能优化等速查内容。

入门
---

### 环境要求

- JDK：Gradle 8.x 需要 JDK 8 以上，Gradle 9.x 需要 JDK 17 以上
- 建议始终使用项目自带的 `gradlew`（Wrapper）而不是本机安装的 `gradle`

```bash
$ gradle -v    # 查看 Gradle、JVM、OS 版本
$ java -version
```

### 生成 Wrapper

Wrapper 是一套脚本 + `gradle-wrapper.jar`，把 Gradle 版本固定在项目里，团队成员/CI 拿到的版本完全一致。

```bash
$ gradle wrapper --gradle-version 8.7        # 生成/升级 Wrapper
$ gradle wrapper --gradle-version 8.7 --distribution-type all
```

```properties
# gradle/wrapper/gradle-wrapper.properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.7-bin.zip
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

使用 Wrapper：

```bash
$ ./gradlew build        # Unix / macOS
$ gradlew.bat build      # Windows
```

### 目录结构

```bash
.
├── settings.gradle(.kts)   # 项目设置：包含哪些子项目、插件仓库
├── build.gradle(.kts)      # 根项目构建脚本
├── gradle.properties       # 构建环境属性
├── gradle/
│   ├── wrapper/            # Wrapper 脚本与 jar
│   └── libs.versions.toml  # 版本目录（Version Catalog）
├── buildSrc/               # 自定义构建逻辑（Kotlin/Groovy 插件）
└── sub-project/
    ├── build.gradle(.kts)
    └── src/main/java/...
```

### 初始化项目

```bash
$ gradle init                 # 交互式生成基础项目
$ gradle init --type java --dsl kotlin --project-name demo --incubating
$ gradle init --type java-application --dsl groovy --project-name demo
```

构建脚本
---

### Groovy DSL（`build.gradle`）

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.2.0'
    id 'io.spring.dependency-management' version '1.1.4'
}

group = 'com.example'
version = '1.0.0'

java {
    sourceCompatibility = JavaVersion.VERSION_17
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

repositories {
    mavenCentral()
    maven { url 'https://repo.example.com/public' }
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

### Kotlin DSL（`build.gradle.kts`）

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.2.0"
}

group = "com.example"
version = "1.0.0"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

tasks.test {
    useJUnitPlatform()
}
```

### 常用 DSL 片段

```groovy
// 打包时排除依赖
configurations {
    all {
        exclude group: 'commons-logging', module: 'commons-logging'
    }
}

// 全局设置编译参数
tasks.withType(JavaCompile).configureEach {
    options.encoding = 'UTF-8'
    options.compilerArgs << '-parameters'
}

// 复制资源到构建目录
tasks.register('copyResources', Copy) {
    from 'src/main/resources'
    into layout.buildDirectory.dir('extra-resources')
}
```

任务（Task）
---

### 声明任务

```groovy
// 推荐：惰性注册（只有真正被请求时才配置）
tasks.register('hello') {
    description = '打印一句话'
    group = 'demo'
    doLast {
        println 'Hello, Gradle!'
    }
}

// 旧写法：立即创建并配置
task hello2 {
    doLast {
        println 'Hello, Gradle!'
    }
}

// 自定义任务类型
abstract class GreetTask extends DefaultTask {
    @Input
    abstract Property<String> getGreeting()

    @TaskAction
    void greet() {
        println greeting.get()
    }
}

tasks.register('greet', GreetTask) {
    greeting = '你好'
}
```

### 任务依赖关系

```groovy
tasks.register('a')
tasks.register('b') {
    dependsOn 'a'          // b 之前执行 a
}
tasks.register('c') {
    finalizedBy 'b'        // b 执行结束后执行 c（无论成功失败）
}
tasks.register('d') {
    mustRunAfter 'a'       // 顺序约束，不强制执行
}
tasks.register('e') {
    shouldRunAfter 'b'     // 顺序约束（弱）
}
```

### 常用内置任务
<!--rehype:wrap-class=col-span-2-->

任务 | 说明
:- | :-
`clean` | 删除 `build/` 目录
`build` | 执行 `assemble` + `check`
`assemble` | 编译打包产物
`check` | 执行所有校验（测试、静态检查）
`test` | 执行单元测试
`jar` / `war` | 生成 jar / war 包
`install` | 安装到本地 Maven 仓库
`tasks` | 列出所有任务
`projects` | 列出所有子项目
`dependencies` | 查看依赖树
`wrapper` | 生成 Wrapper
`init` | 生成新项目骨架
`help` | 帮助信息

### 生命周期与钩子

```groovy
// 构建开始前
gradle.taskGraph.whenReady { graph ->
    println "本次执行的任务：${graph.allTasks*.name}"
}

// 所有项目配置完成
gradle.projectsEvaluated {
    println '所有项目已配置'
}

// 子项目配置完成
subprojects {
    afterEvaluate {
        println "子项目 ${project.name} 配置完成"
    }
}
```

### 增量构建与输入输出

```groovy
tasks.register('processFile') {
    inputs.file('input.txt')     // 输入
    outputs.file('output.txt')   // 输出
    doLast {
        println "输入变化才会重新执行"
    }
}

// 手动判定是否需要重新执行
tasks.register('check1') {
    outputs.upToDateWhen { false }   // 总是重新执行
}
```

自定义任务类中推荐使用注解声明输入输出：

```kotlin
abstract class ProcessTask : DefaultTask() {
    @get:InputFile
    abstract val source: RegularFileProperty

    @get:OutputFile
    abstract val target: RegularFileProperty

    @get:Incremental
    @get:InputDirectory
    abstract val sourceDir: DirectoryProperty

    @TaskAction
    fun run() {
        // ...
    }
}
```

依赖管理
---

### 声明依赖

```groovy
dependencies {
    implementation 'com.google.guava:guava:33.0.0-jre'   // 编译 + 运行时
    api 'com.google.guava:guava:33.0.0-jre'               // 对使用方可见（java-library）
    compileOnly 'org.projectlombok:lombok:1.18.30'        // 仅编译期
    annotationProcessor 'org.projectlombok:lombok:1.18.30' // 注解处理器
    runtimeOnly 'org.postgresql:postgresql:42.7.1'        // 仅运行时
    testImplementation 'org.junit.jupiter:junit-jupiter:5.10.2'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
    developmentOnly 'org.springframework.boot:spring-boot-devtools'
}
```

### 常用配置（Configuration）
<!--rehype:wrap-class=col-span-2-->

配置 | 说明
:- | :-
`implementation` | 编译与运行都可见，不会传递给使用方
`api` | 编译与运行可见，并传递给使用方（`java-library` / `java-plugin`）
`compileOnly` | 仅编译期可见
`runtimeOnly` | 仅运行时可见
`testImplementation` | 测试编译期
`testRuntimeOnly` | 测试运行时
`annotationProcessor` / `kapt` | 注解处理器 / Kotlin 注解处理器
`classpath` | 构建脚本自身的类路径

查看某个配置的依赖树：

```bash
$ ./gradlew dependencies --configuration runtimeClasspath
$ ./gradlew dependencyInsight --dependency guava --configuration runtimeClasspath
```

### 解析策略与版本冲突

```groovy
configurations.all {
    resolutionStrategy {
        failOnVersionConflict()             // 出现冲突直接失败
        force 'com.google.guava:guava:33.0.0-jre'
        eachDependency { details ->
            if (details.requested.group == 'commons-logging') {
                details.useVersion '1.3.0'
            }
        }
    }
}
```

依赖替换（把 A 换成 B）：

```groovy
configurations.all {
    resolutionStrategy.dependencySubstitution {
        substitute module('org.apache.commons:commons-lang3') using module('org.apache.commons:commons-lang3:3.14.0')
        substitute project(':legacy-utils') using project(':new-utils')
    }
}
```

### BOM / 版本平台

```groovy
dependencies {
    implementation platform('com.fasterxml.jackson:jackson-bom:2.16.1')
    implementation 'com.fasterxml.jackson.core:jackson-databind'   // 不写版本号
}
```

### 依赖锁定

```groovy
dependencyLocking {
    lockAllConfigurations()
}
```

```bash
$ ./gradlew dependencies --write-locks   # 生成 gradle.lockfile
$ ./gradlew dependencies                 # 校验锁定版本
```

### 版本目录（Version Catalog）

`gradle/libs.versions.toml`：

```toml
[versions]
spring = "3.2.0"
junit = "5.10.2"

[libraries]
spring-boot-starter-web = { module = "org.springframework.boot:spring-boot-starter-web", version.ref = "spring" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit" }

[plugins]
spring-boot = { id = "org.springframework.boot", version.ref = "spring" }
```

使用：

```kotlin
plugins {
    alias(libs.plugins.spring.boot)
}

dependencies {
    implementation(libs.spring.boot.starter.web)
    testImplementation(libs.junit.jupiter)
}
```

仓库配置
---

### 仓库声明

```groovy
repositories {
    mavenLocal()
    mavenCentral()
    google()
    maven { url 'https://jitpack.io' }
    maven {
        url = uri('https://repo.example.com/releases')
        credentials {
            username = project.findProperty('repoUser') ?: ''
            password = project.findProperty('repoPassword') ?: ''
        }
        content {
            includeGroup 'com.example'
        }
    }
}
```

### 插件仓库

```groovy
// settings.gradle
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven { url 'https://repo.example.com/gradle-plugins' }
    }
}

dependencyResolutionManagement {
    repositories {
        mavenCentral()
    }
}
```

命令与参数
---

### 常用命令

```bash
$ ./gradlew build                 # 编译 + 测试 + 打包
$ ./gradlew clean build           # 清理后重新构建
$ ./gradlew assemble              # 只产出制品
$ ./gradlew test                  # 执行测试
$ ./gradlew check                 # 执行所有校验
$ ./gradlew tasks                 # 列出任务
$ ./gradlew tasks --all           # 列出所有任务（含无分组）
$ ./gradlew tasks --group build   # 按分组过滤
$ ./gradlew projects              # 列出子项目
$ ./gradlew properties            # 打印项目属性
$ ./gradlew dependencies          # 依赖树
$ ./gradlew buildEnvironment      # 构建脚本 classpath
$ ./gradlew wrapper --gradle-version 8.7
$ ./gradlew init
$ ./gradlew help --task test      # 查看某个任务的说明
```

### 常用参数
<!--rehype:wrap-class=col-span-2-->

参数 | 说明
:- | :-
`-q`, `--quiet` | 只输出错误
`-i`, `--info` | 输出 INFO 日志
`-d`, `--debug` | 输出 DEBUG 日志
`-w`, `--warn` | 输出 WARN 日志
`-s`, `--stacktrace` | 打印异常堆栈
`-S`, `--full-stacktrace` | 打印完整异常堆栈
`-m`, `--dry-run` | 只打印将要执行的任务，不真正执行
`-P<key>=<value>` | 设置项目属性，如 `-Penv=prod`
`-D<key>=<value>` | 设置系统属性，如 `-Dorg.gradle.debug=true`
`-b`, `--build-file` | 指定构建脚本（Gradle 8 已废弃）
`--offline` | 离线模式，不访问网络
`--refresh-dependencies` | 强制重新下载依赖
`--parallel` | 并行执行多项目任务
`--max-workers=N` | 指定并发 worker 数量
`--continue` | 任务失败后继续执行其它任务
`--rerun-tasks` | 忽略缓存，强制重新执行所有任务
`--no-daemon` / `--daemon` | 不使用 / 使用守护进程
`--profile` | 生成构建性能报告（`build/reports/profile`）
`--scan` | 生成构建扫描链接（需联网）
`--configuration-cache` | 开启配置缓存
`--build-cache` | 开启构建缓存
`--write-verification-metadata` | 生成依赖校验元数据

示例：

```bash
$ ./gradlew :app:assembleRelease -Penv=prod --no-daemon
$ ./gradlew test --tests 'com.example.UserServiceTest' -i
$ ./gradlew build --offline --parallel
```

多项目构建
---

### settings.gradle

```groovy
rootProject.name = 'demo'

include 'app'
include 'libs:common'
include 'libs:api'

// 指定子项目目录
project(':app').projectDir = file('application')

// 版本目录
dependencyResolutionManagement {
    versionCatalogs {
        libs {
            from(files('../gradle/libs.versions.toml'))
        }
    }
}
```

### 根项目中统一配置

```groovy
subprojects {
    apply plugin: 'java'

    group = 'com.example'
    version = '1.0.0'

    repositories {
        mavenCentral()
    }

    dependencies {
        testImplementation 'org.junit.jupiter:junit-jupiter:5.10.2'
    }
}

// 只在需要的子项目上配置
project(':app') {
    apply plugin: 'org.springframework.boot'
}
```

### 复合构建（Composite Build）

```groovy
// settings.gradle
includeBuild '../build-logic'
includeBuild '../shared-utils'
```

复合构建让多个独立仓库的构建互相依赖，可用于抽取公共构建逻辑。

Gradle 属性
---

### gradle.properties

```properties
# JVM 参数（-Xmx 建议不超过物理内存的 75%）
org.gradle.jvmargs=-Xmx2g -XX:MaxMetaspaceSize=768m -Dfile.encoding=UTF-8

# 开启并行与缓存
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configureondemand=true

# 守护进程
org.gradle.daemon=true
org.gradle.daemon.idletimeout=3600000

# 控制台输出
org.gradle.console=rich

# 项目自定义属性
appVersion=1.0.0
springBootVersion=3.2.0
```

在脚本中读取：

```groovy
println project.findProperty('appVersion')
println project.property('appVersion')
```

```bash
$ ./gradlew properties | grep appVersion
```

### init script（全局初始化脚本）

放在 `~/.gradle/init.d/*.gradle` 或通过 `-I` 指定：

```bash
$ ./gradlew build -I my-init.gradle
```

```groovy
// init.gradle
allprojects {
    repositories {
        maven { url 'https://repo.example.com/public' }
    }
    tasks.withType(JavaCompile).configureEach {
        options.encoding = 'UTF-8'
    }
}
```

性能优化
---

### 常用手段

```bash
$ ./gradlew build --parallel --build-cache --configuration-cache
```

- **并行构建**：多模块项目设置 `org.gradle.parallel=true`
- **配置缓存**：`--configuration-cache`（Gradle 6.6+ 稳定），减少配置阶段耗时
- **构建缓存**：`--build-cache`，相同输入直接复用输出
- **守护进程**：`--daemon` 复用 JVM，避免每次重新启动
- **增量构建**：为任务正确声明 `inputs` / `outputs`
- **避免在配置阶段做重活**：把 `project` 引用、`file()` 读取等放到执行阶段

### 内存与常见调优

```properties
org.gradle.jvmargs=-Xmx4g -XX:MaxMetaspaceSize=1g
kotlin.daemon.jvmargs=-Xmx2g
```

### 排查构建缓慢

```bash
$ ./gradlew build --profile          # 生成 HTML 报告
$ ./gradlew build --scan             # 生成在线扫描报告
$ ./gradlew buildEnvironment         # 查看构建脚本依赖
```

常见问题排查
---

### 依赖冲突

```bash
$ ./gradlew dependencyInsight --dependency <artifact> --configuration runtimeClasspath
```

在 `configurations.all { resolutionStrategy { force 'group:artifact:version' } }` 中锁定版本。

### 找不到插件

```text
Plugin [id: 'xxx', version: 'x.y'] was not found
```

- 检查 `pluginManagement.repositories` 是否包含 `gradlePluginPortal()`
- 检查插件坐标与版本是否正确
- 私有插件需配置仓库凭证

### 找不到依赖

- 检查 `repositories` 是否包含对应仓库
- 清理缓存并重新下载：

```bash
$ ./gradlew clean
$ ./gradlew build --refresh-dependencies
```

### 缓存目录

```bash
# 依赖与构建缓存
$ ls ~/.gradle/caches/modules-2/files-2.1
$ ls ~/.gradle/caches/build-cache-1

# Wrapper 发行包
$ ls ~/.gradle/wrapper/dists
```

```bash
# 彻底清理（谨慎）
$ rm -rf ~/.gradle/caches
```

### 启动失败 / 内存溢出

```text
Could not determine java version from '17.0.8'
```

- 升级 Gradle 版本以支持当前 JDK
- 设置 `org.gradle.jvmargs` 增大堆内存
- 使用 `./gradlew --stop` 停止守护进程后重试

### 任务被跳过（UP-TO-DATE）

```bash
$ ./gradlew build --rerun-tasks   # 忽略缓存强制执行
$ ./gradlew clean build           # 先清理
```

发布与产物
---

### Maven 发布

```groovy
plugins {
    id 'java-library'
    id 'maven-publish'
}

publishing {
    publications {
        mavenJava(MavenPublication) {
            from components.java
            artifactId = 'common-utils'
            version = '1.0.0'
            pom {
                name = 'Common Utils'
                description = '公共工具库'
            }
        }
    }
    repositories {
        maven {
            url = uri(layout.buildDirectory.dir('repo'))
        }
    }
}
```

```bash
$ ./gradlew publishToMavenLocal
$ ./gradlew publish
```

### 本地发布到 Maven 仓库

```bash
$ ./gradlew publishToMavenLocal
$ ls ~/.m2/repository/com/example/common-utils/1.0.0
```

其它
---

### Gradle 与 Maven 对照
<!--rehype:wrap-class=col-span-2-->

Maven | Gradle
:- | :-
`pom.xml` | `build.gradle`
`mvn clean package` | `gradle build`
`mvn dependency:tree` | `gradle dependencies`
`mvn install` | `gradle publishToMavenLocal`
`mvn -DskipTests package` | `gradle build -x test`
`<properties>` | `gradle.properties` / 扩展属性
`<profiles>` | `gradle.properties` 分环境配置
`<dependencyManagement>` | `platform(...)` / `resolutionStrategy`
`maven-shade-plugin` | Shadow 插件（`com.github.johnrengelman.shadow`）

另见
---

- [Gradle 官方文档](https://docs.gradle.org/current/userguide/userguide.html) _(<docs.gradle.org>)_
- [Gradle 插件门户](https://plugins.gradle.org/) _(<plugins.gradle.org>)_
- [Gradle 版本说明](https://gradle.org/releases/) _(<gradle.org>)_
- [Gradle 缓存机制](https://docs.gradle.org/current/userguide/build_cache.html) _(<docs.gradle.org>)_
