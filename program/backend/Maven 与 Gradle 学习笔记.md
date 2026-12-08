> [!info] 基于 **Maven 3.9.16 + Gradle 9.9.3 + Java 21 + Spring Boot 4.2**
> 目标：能看懂、能改、能排查一个 Java 项目的构建配置。
> 前置：[[Java 学习笔记]]、[[SpringBoot 学习笔记]]。
> 说明：Maven 4 仍是 RC（4.0.0-rc-7），生产用 **Maven 3.9.x**；Gradle 当前稳定版 **9.9.3**。

**目录**

- [[#一、构建工具解决什么问题]]
- [[#二、Maven 核心概念]]
- [[#三、Maven 依赖管理]]
- [[#四、Maven 生命周期与插件]]
- [[#五、Maven 多模块]]
- [[#六、Maven 配置、仓库与发布]]
- [[#七、Gradle 核心概念]]
- [[#八、Gradle 依赖与配置]]
- [[#九、Gradle 任务、多项目与版本目录]]
- [[#十、Maven vs Gradle]]
- [[#十一、Spring Boot 项目实战（两套写法）]]
- [[#十二、CI/CD 与构建优化]]
- [[#十三、常见坑清单]]
- [[#十四、命令速查]]

---

# 一、构建工具解决什么问题

没有构建工具时，你需要手动：

- 下载 jar、处理版本冲突
- `javac` 编译、管理 classpath
- 跑测试、打包 jar/war
- 复制依赖、生成可执行包
- 发布到仓库、在 CI 里重复以上步骤

构建工具把这些变成**声明式配置 + 一条命令**：

```
源码 + 配置（pom.xml / build.gradle.kts）
        ↓
  解析依赖 → 编译 → 测试 → 打包 → 发布
```

| 工具 | 配置语言 | 特点 |
|---|---|---|
| **Maven** | XML（pom.xml） | 约定优于配置、稳定、生态广、学习曲线平 |
| **Gradle** | Groovy / Kotlin DSL | 灵活、增量构建快、Android 默认 |
| Ant + Ivy | XML | 老项目，逐步淘汰 |

> [!tip] 怎么选
> 新 Java 后端项目：团队熟哪个用哪个；Spring Boot 两者都支持。
> 需要高度定制构建、多语言/Android：Gradle。
> 追求稳定、可预测、DBA/运维也能看懂：Maven。

---

# 二、Maven 核心概念

## 2.1 标准目录结构

```
demo/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/          # 源码
    │   └── resources/     # 配置文件
    └── test/
        ├── java/          # 测试源码
        └── resources/     # 测试配置
```

Maven 约定：源码放 `src/main/java`，测试放 `src/test/java`，资源放 `resources`。
**遵循约定就不用写配置**，这是 Maven 最大的优点。

## 2.2 坐标（GAV）

每个构件由三元组唯一标识：

```xml
<groupId>com.example</groupId>
<artifactId>shop</artifactId>
<version>1.0.0-SNAPSHOT</version>
```

| 元素 | 含义 | 示例 |
|---|---|---|
| groupId | 组织/域名倒写 | `com.example` |
| artifactId | 项目/模块名 | `shop-order` |
| version | 版本 | `1.0.0`、`1.0.0-SNAPSHOT` |
| packaging | 打包类型 | `jar`（默认）、`war`、`pom` |
| classifier | 附加分类 | `sources`、`javadoc` |

`SNAPSHOT` 表示开发中的不稳定版本，会被反复覆盖；正式发布用 release 版本。

## 2.3 最小 pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>demo</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
</project>
```

> [!warning] 编码
> 不设 `UTF-8`，中文注释/资源在 Windows 上可能乱码；统一设置。

## 2.4 parent 与继承

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.0</version>
    <relativePath/>
</parent>
```

parent 提供：

- 依赖版本管理（BOM）
- 插件版本与默认配置
- Java 版本、编码等属性

> [!tip] 不要盲目继承 parent
> 公司一般有自己的 parent（继承 Spring Boot parent 或 import BOM），统一依赖/插件/发布配置。

## 2.5 属性（properties）

```xml
<properties>
    <java.version>21</java.version>
    <maven.compiler.release>${java.version}</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <spring-boot.version>4.2.0</spring-boot.version>
</properties>
```

- 自定义属性可在 pom 里用 `${...}` 引用。
- `project.version`、`project.basedir` 等是内置属性。
- 命令行覆盖：`mvn -DskipTests package`。

---

# 三、Maven 依赖管理

## 3.1 声明依赖

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>

    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

有 BOM/parent 管理时**不要写版本**；第三方库需要写。

## 3.2 scope（作用域）

| scope | 编译 | 测试 | 运行 | 打包 | 典型 |
|---|---|---|---|---|---|
| `compile`（默认） | ✅ | ✅ | ✅ | ✅ | Spring 依赖 |
| `provided` | ✅ | ✅ | ❌ | ❌ | Servlet API、Lombok（部分） |
| `runtime` | ❌ | ✅ | ✅ | ✅ | JDBC 驱动 |
| `test` | ❌ | ✅ | ❌ | ❌ | JUnit、Mockito |
| `system` | ✅ | ✅ | ✅ | ❌ | 本地 jar（**避免**） |
| `import` | — | — | — | — | 仅用于 `dependencyManagement` 导入 BOM |

> [!warning] provided 的坑
> `provided` 依赖不会打进包，运行环境必须提供；本地 IDE 能跑、线上 `NoClassDefFoundError` 常见于此。

## 3.3 传递依赖与冲突

Maven 会自动引入依赖的依赖（传递依赖），但可能版本冲突。

### 冲突调解规则

1. **路径最短优先**（nearest wins）。
2. 路径长度相同：**先声明者优先**。

```bash
mvn dependency:tree
mvn dependency:tree -Dincludes=org.slf4j
mvn dependency:analyze
```

### 排除依赖

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>foo</artifactId>
    <version>1.0.0</version>
    <exclusions>
        <exclusion>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-simple</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

### 强制版本

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>33.4.0-jre</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

> [!tip] 统一版本用 dependencyManagement
> 子模块只写 groupId/artifactId，不写 version；父 POM 统一管理。

## 3.4 BOM（Bill of Materials）

BOM 是一组依赖版本的清单，导入后不用逐个写版本。

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>4.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

适用：公司内部 BOM、多个项目共享版本。

## 3.5 optional 与 provided 的区别

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>redis-client</artifactId>
    <optional>true</optional>
</dependency>
```

- `optional=true`：**不传递**给下游项目，下游需要自己声明。
- 适合「只有部分功能需要」的依赖（如某个序列化器）。

## 3.6 依赖调解实战

```bash
# 看完整依赖树
mvn dependency:tree

# 只看某个依赖从哪来
mvn dependency:tree -Dincludes=com.fasterxml.jackson.core:jackson-databind

# 分析未使用/未声明依赖
mvn dependency:analyze

# 强制刷新 SNAPSHOT
mvn -U clean package
```

> [!warning] 不要用 `system` scope
> 它依赖本地绝对路径，换机器/CI 直接失败；把 jar 安装到本地仓库或私服。

---

# 四、Maven 生命周期与插件

## 4.1 三套生命周期

| 生命周期 | 主要阶段 |
|---|---|
| `clean` | `pre-clean` → `clean` → `post-clean` |
| `default`（build） | `validate` → `compile` → `test` → `package` → `verify` → `install` → `deploy` |
| `site` | `pre-site` → `site` → `post-site` → `site-deploy` |

常用 default 阶段：

| 阶段 | 做什么 |
|---|---|
| `validate` | 校验项目配置 |
| `compile` | 编译主源码 |
| `test` | 运行单元测试 |
| `package` | 打成 jar/war |
| `verify` | 运行集成测试/校验 |
| `install` | 安装到本地仓库（`~/.m2/repository`） |
| `deploy` | 发布到远程仓库（Nexus） |

> [!tip] 阶段是「累计」的
> `mvn package` 会依次执行 validate→compile→test→package；不是只执行 package。

## 4.2 插件与 goal

Maven 的功能几乎都由插件完成：

```bash
mvn compiler:compile          # 编译插件
mvn surefire:test             # 测试插件
mvn jar:jar                   # 打包
mvn dependency:tree           # 依赖树
mvn spring-boot:run           # Spring Boot 运行
mvn spring-boot:repackage     # 打成可执行 jar
```

插件配置：

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <release>21</release>
                <parameters>true</parameters>
            </configuration>
        </plugin>
    </plugins>
</build>
```

`<parameters>true</parameters>` 保留方法参数名（Spring MVC/MyBatis 需要）。

## 4.3 常用插件

| 插件 | 用途 |
|---|---|
| `maven-compiler-plugin` | 编译、Java 版本 |
| `maven-surefire-plugin` | 单元测试 |
| `maven-failsafe-plugin` | 集成测试（`*IT`） |
| `maven-jar-plugin` | 打 jar |
| `maven-war-plugin` | 打 war |
| `maven-shade-plugin` | 打 fat jar（合并依赖） |
| `maven-assembly-plugin` | 自定义分发包 |
| `spring-boot-maven-plugin` | 可执行 jar、`run`、build-image |
| `maven-enforcer-plugin` | 强制 JDK/Maven 版本、依赖收敛 |
| `maven-source-plugin` | 生成 sources jar |
| `maven-javadoc-plugin` | 生成 javadoc |

## 4.4 跳过测试

```bash
mvn -DskipTests package          # 编译测试，但不运行
mvn -Dmaven.test.skip=true package  # 连测试编译都跳过（慎用）
```

> [!warning] 不要长期跳过测试
> CI 必须跑测试；本地赶时间可以跳，合并前补跑。

## 4.5 多环境 profile

```xml
<profiles>
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <spring.profiles.active>dev</spring.profiles.active>
        </properties>
    </profile>
    <profile>
        <id>prod</id>
        <properties>
            <spring.profiles.active>prod</spring.profiles.active>
        </properties>
    </profile>
</profiles>
```

```bash
mvn -Pprod package
```

> [!tip] profile 不要滥用
> 它会让构建结果依赖「激活了哪个 profile」，难复现。环境差异优先用 Spring profile/环境变量，而不是 Maven profile。

---

# 五、Maven 多模块

## 5.1 结构

```
shop/
├── pom.xml                 # 父 POM，packaging=pom
├── common/
│   └── pom.xml
├── service/
│   └── pom.xml
└── web/
    └── pom.xml
```

父 POM：

```xml
<groupId>com.example</groupId>
<artifactId>shop-parent</artifactId>
<version>1.0.0-SNAPSHOT</version>
<packaging>pom</packaging>

<modules>
    <module>common</module>
    <module>service</module>
    <module>web</module>
</modules>
```

子模块：

```xml
<parent>
    <groupId>com.example</groupId>
    <artifactId>shop-parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <relativePath>../pom.xml</relativePath>
</parent>

<artifactId>shop-service</artifactId>
```

依赖兄弟模块：

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>shop-common</artifactId>
    <version>${project.version}</version>
</dependency>
```

## 5.2 Reactor 构建顺序

Maven 根据模块依赖自动排序（被依赖的先构建）。

```bash
mvn -pl service -am package     # 构建 service 及其依赖
mvn -pl web -am package         # 构建 web 及其依赖
mvn -pl common,service package  # 指定模块
```

| 参数 | 作用 |
|---|---|
| `-pl` | 指定模块 |
| `-am` | also make：同时构建依赖模块 |
| `-amd` | also make dependents：同时构建依赖它的模块 |
| `-rf` | resume from：从失败模块继续 |

## 5.3 dependencyManagement 统一版本

父 POM：

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>shop-common</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

子模块只写 groupId/artifactId，不写 version。

> [!warning] 循环依赖
> 模块 A 依赖 B，B 又依赖 A，Maven 直接报错。抽公共模块或调整依赖方向。

---

# 六、Maven 配置、仓库与发布

## 6.1 settings.xml

Maven 有两级配置：

| 文件 | 作用 |
|---|---|
| `~/.m2/settings.xml` | 用户级：镜像、私服、凭据、本地仓库 |
| `$MAVEN_HOME/conf/settings.xml` | 全局级（不改） |
| 项目 `pom.xml` | 项目级：依赖、插件、profile |

```xml
<settings>
    <localRepository>${user.home}/.m2/repository</localRepository>

    <mirrors>
        <mirror>
            <id>aliyun</id>
            <mirrorOf>central</mirrorOf>
            <url>https://maven.aliyun.com/repository/public</url>
        </mirror>
    </mirrors>

    <servers>
        <server>
            <id>nexus-releases</id>
            <username>${env.NEXUS_USER}</username>
            <password>${env.NEXUS_PASS}</password>
        </server>
    </servers>
</settings>
```

> [!warning] 不要把密码写进 settings.xml
> 用环境变量/密钥管理；`${env.XXX}` 是 Maven 支持的插值。

## 6.2 仓库

```xml
<repositories>
    <repository>
        <id>company-nexus</id>
        <url>https://nexus.example.com/repository/maven-public/</url>
    </repository>
</repositories>
```

- Maven 默认从 Maven Central 下载。
- 公司一般用 Nexus/Artifactory 代理 Central + 私服。
- 国内可用阿里云镜像加速。
- 不要在 pom 里乱加公共仓库（构建不可复现、安全风险）。

## 6.3 发布到私服

```xml
<distributionManagement>
    <repository>
        <id>nexus-releases</id>
        <url>https://nexus.example.com/repository/maven-releases/</url>
    </repository>
    <snapshotRepository>
        <id>nexus-snapshots</id>
        <url>https://nexus.example.com/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

```bash
mvn clean deploy
```

- `deploy` 会先执行 install 之前的所有阶段。
- release 版本不能重复发布；SNAPSHOT 可以覆盖。
- 发布前跑 `mvn verify`。

## 6.4 Maven Wrapper

```bash
mvn -N wrapper:wrapper -Dmaven=3.9.16
```

生成：

```
mvnw
mvnw.cmd
.mvn/wrapper/maven-wrapper.properties
```

之后统一用 `./mvnw`，不依赖机器安装的 Maven 版本。

> [!tip] 提交 wrapper
> `mvnw`、`mvnw.cmd`、`.mvn/` 都提交；CI 用 `./mvnw`。

## 6.5 常用分析命令

```bash
mvn dependency:tree
mvn dependency:analyze
mvn versions:display-dependency-updates
mvn versions:display-plugin-updates
mvn help:effective-pom
mvn -X clean package          # debug
mvn -U clean package          # 强制更新 SNAPSHOT
```

## 6.6 Maven 4 说明

Maven 4（`4.0.0-rc-7`）还没 GA，主要变化：

- `modelVersion` 4.0.0，构建 POM 与消费 POM 分离。
- 更好的 reactor、并发构建、错误信息。
- `mvn` 自身改进。

> [!warning] 生产继续用 3.9.x
> 新特性可以关注，但团队/CI 统一 3.9.16，等 GA 再评估升级。

---

# 七、Gradle 核心概念

## 7.1 安装与 Wrapper

```bash
# macOS
brew install gradle
gradle -v
```

但项目里**一律用 Wrapper**：

```bash
gradle wrapper --gradle-version 9.9.3 --distribution-type bin
./gradlew -v
```

生成：

```
gradlew
gradlew.bat
gradle/wrapper/gradle-wrapper.jar
gradle/wrapper/gradle-wrapper.properties
```

> [!tip] 提交 wrapper 文件
> 保证 CI/同事用同一 Gradle 版本；`gradle-wrapper.jar` 也要提交。

## 7.2 Groovy DSL vs Kotlin DSL

| | Groovy DSL（`build.gradle`） | Kotlin DSL（`build.gradle.kts`） |
|---|---|---|
| 语法 | 动态、简洁 | 静态、类型安全 |
| IDE 补全 | 一般 | 好 |
| 编译速度 | 略快 | 首次略慢 |
| 推荐 | 老项目 | **新项目** |

本笔记用 Kotlin DSL。

## 7.3 最小构建脚本

```kotlin
plugins {
    java
}

group = "com.example"
version = "1.0.0-SNAPSHOT"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.11.4")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

## 7.4 Java Toolchain

```kotlin
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}
```

- Gradle 自动找本机 JDK 21；没有可配置自动下载（foojay resolver 插件）。
- 保证 CI/本地编译版本一致，不依赖 `JAVA_HOME`。

## 7.5 插件

```kotlin
plugins {
    java
    application
    id("org.springframework.boot") version "4.2.0"
    id("io.spring.dependency-management") version "1.1.7"
}
```

| 插件 | 作用 |
|---|---|
| `java` | 编译、测试、jar |
| `java-library` | 提供 `api` 配置（库项目） |
| `application` | `run` 任务、启动脚本 |
| `maven-publish` | 发布到 Maven 仓库 |
| `org.springframework.boot` | `bootRun`、`bootJar` |
| `io.spring.dependency-management` | 导入 Spring Boot 依赖管理 |

## 7.6 任务（Task）

```bash
./gradlew tasks              # 列出任务
./gradlew build              # 编译 + 测试 + 打包
./gradlew test               # 只测试
./gradlew clean              # 清理
./gradlew bootRun            # 启动 Spring Boot
./gradlew bootJar            # 打可执行 jar
./gradlew dependencies       # 依赖树
```

自定义任务：

```kotlin
tasks.register("hello") {
    doLast {
        println("hello gradle")
    }
}

tasks.named("build") {
    dependsOn("hello")
}
```

任务依赖形成 DAG，Gradle 只执行受影响的部分（增量构建）。

> [!warning] 不要在配置阶段做重活
> `build.gradle.kts` 顶层代码在每次构建都会执行；耗时逻辑放 `doLast` 或 Provider。

---

# 八、Gradle 依赖与配置

## 8.1 常用 configuration

| 配置 | 用途 |
|---|---|
| `implementation` | 编译 + 运行，不暴露给下游 |
| `api` | 编译 + 运行，暴露给下游（需 `java-library`） |
| `compileOnly` | 仅编译（Lombok、Servlet API） |
| `runtimeOnly` | 仅运行（JDBC 驱动） |
| `testImplementation` | 测试编译 + 运行 |
| `testRuntimeOnly` | 仅测试运行（JUnit launcher） |
| `annotationProcessor` | 注解处理器（Lombok/MapStruct） |

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    compileOnly("org.projectlombok:lombok")
    annotationProcessor("org.projectlombok:lombok")
    runtimeOnly("com.mysql:mysql-connector-j")
    testImplementation("org.springframework.boot:spring-boot-starter-webmvc-test")
}
```

> [!warning] `implementation` vs `api`
> 库项目里，`api` 会把依赖暴露给使用方（编译需要）；滥用会导致下游被迫依赖一堆东西。
> 应用项目用 `implementation` 即可。

## 8.2 BOM / platform

```kotlin
dependencies {
    implementation(platform("org.springframework.boot:spring-boot-dependencies:4.2.0"))
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
}
```

- `platform(...)`：导入 BOM，版本由 BOM 管理。
- `enforcedPlatform(...)`：强制版本，慎用（会覆盖传递依赖）。

用 Spring Boot 插件 + dependency-management 插件时，通常不用手写 platform。

## 8.3 依赖冲突排查

```bash
./gradlew dependencies --configuration runtimeClasspath
./gradlew dependencyInsight --dependency jackson-databind --configuration runtimeClasspath
```

解决：

```kotlin
configurations.all {
    resolutionStrategy {
        force("com.google.guava:guava:33.4.0-jre")
    }
}
```

或排除：

```kotlin
implementation("com.example:foo:1.0.0") {
    exclude(group = "org.slf4j", module = "slf4j-simple")
}
```

> [!tip] 优先用 BOM/平台统一版本
> `force` 是最后手段，容易掩盖真实冲突。

## 8.4 版本目录（Version Catalog）

`gradle/libs.versions.toml`：

```toml
[versions]
springBoot = "4.2.0"
junit = "5.11.4"

[libraries]
spring-web = { module = "org.springframework.boot:spring-boot-starter-webmvc" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit" }

[plugins]
spring-boot = { id = "org.springframework.boot", version.ref = "springBoot" }
```

```kotlin
plugins {
    alias(libs.plugins.spring.boot)
}

dependencies {
    implementation(libs.spring.web)
    testImplementation(libs.junit.jupiter)
}
```

优点：版本集中、IDE 补全、多模块共享。

## 8.5 仓库与凭据

```kotlin
repositories {
    mavenCentral()
    maven {
        url = uri("https://nexus.example.com/repository/maven-public/")
        credentials {
            username = System.getenv("NEXUS_USER")
            password = System.getenv("NEXUS_PASS")
        }
    }
}
```

> [!warning] 不要把凭据写进 build.gradle.kts
> 用环境变量或 `~/.gradle/gradle.properties`（不要提交）。

---

# 九、Gradle 任务、多项目与版本目录

## 9.1 多项目结构

```
shop/
├── settings.gradle.kts
├── build.gradle.kts
├── common/
│   └── build.gradle.kts
├── service/
│   └── build.gradle.kts
└── web/
    └── build.gradle.kts
```

`settings.gradle.kts`：

```kotlin
rootProject.name = "shop"
include("common", "service", "web")
```

子模块依赖：

```kotlin
// service/build.gradle.kts
dependencies {
    implementation(project(":common"))
}
```

> [!tip] 根 build 只放公共配置
> 各模块的依赖放各自 `build.gradle.kts`；根项目用 `subprojects` 统一 Java 版本/仓库。

## 9.2 统一配置（简单版）

```kotlin
// 根 build.gradle.kts
subprojects {
    apply(plugin = "java")
    repositories { mavenCentral() }

    extensions.configure<JavaPluginExtension> {
        toolchain { languageVersion = JavaLanguageVersion.of(21) }
    }
}
```

复杂项目推荐 **buildSrc / convention plugin**，把构建逻辑写成可复用插件。

## 9.3 发布

```kotlin
plugins {
    `maven-publish`
}

publishing {
    publications {
        create<MavenPublication>("mavenJava") {
            from(components["java"])
        }
    }
    repositories {
        maven {
            url = uri("https://nexus.example.com/repository/maven-releases/")
            credentials {
                username = System.getenv("NEXUS_USER")
                password = System.getenv("NEXUS_PASS")
            }
        }
    }
}
```

```bash
./gradlew publish
```

## 9.4 构建缓存与性能

`gradle.properties`：

```properties
org.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
```

| 选项 | 作用 |
|---|---|
| `parallel` | 多模块并行 |
| `caching` | 复用任务输出 |
| `configuration-cache` | 缓存配置阶段（部分插件不兼容） |
| `daemon` | 复用 JVM，默认开启 |

```bash
./gradlew build --scan          # 构建分析
./gradlew build --refresh-dependencies
./gradlew build --no-daemon     # CI 临时/调试
```

> [!warning] configuration cache 兼容性
> 老插件可能不兼容，报错时先关闭，升级插件后再开。

---

# 十、Maven vs Gradle

| 维度 | Maven | Gradle |
|---|---|---|
| 配置 | XML，声明式 | Kotlin/Groovy DSL，可编程 |
| 学习曲线 | 平缓 | 陡一些（DSL/任务模型） |
| 构建速度 | 一般 | **增量/缓存更快** |
| 灵活性 | 中 | **高** |
| 稳定性 | **高**，行为可预测 | 插件/版本升级需注意 |
| 生态 | 极广 | 广（Android 默认） |
| 多模块 | 成熟 | 成熟，配置更灵活 |
| Spring Boot | 官方支持 | 官方支持 |
| Android | 不常用 | **标准** |
| 调试构建 | `-X` | `--stacktrace`、`--info` |
| 适合 | 企业后端、稳定优先 | 大型/多语言/定制构建 |

> [!tip] 不要为了「快」盲目迁移
> 小项目 Maven 完全够用；Gradle 的优势在复杂构建、增量、缓存。
> 迁移成本主要在插件/脚本/CI，不在依赖本身。

## 10.1 迁移思路

**Maven → Gradle**：

1. 用 `gradle init` 生成骨架，保留原目录结构。
2. 把 `pom.xml` 的依赖按 scope 映射到 `implementation/runtimeOnly/testImplementation`。
3. BOM 用 `platform(...)` 或 Spring Boot 插件。
4. 插件替换（shade → shadow，assembly → distribution）。
5. 多模块改 `settings.gradle.kts` + `project(":x")`。
6. CI 改用 `./gradlew`。

**Gradle → Maven**：

1. 依赖按 configuration 映射到 scope。
2. 自定义任务改成 Maven 插件/exec。
3. 版本目录改 `dependencyManagement`。
4. 多项目改 `<modules>`。

> [!warning] 别两套构建并存太久
> 同时维护 `pom.xml` 和 `build.gradle.kts` 容易漂移；迁移完成就删旧文件。

---

# 十一、Spring Boot 项目实战（两套写法）

## 11.1 Maven

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.0</version>
    <relativePath/>
</parent>

<groupId>com.example</groupId>
<artifactId>demo</artifactId>
<version>0.0.1-SNAPSHOT</version>

<properties>
    <java.version>21</java.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

```bash
./mvnw spring-boot:run
./mvnw clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

## 11.2 Gradle（Boot 4.2 官方生成）

```kotlin
plugins {
    java
    id("org.springframework.boot") version "4.2.0"
    id("io.spring.dependency-management") version "1.1.7"
}

group = "com.example"
version = "0.0.1-SNAPSHOT"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    testImplementation("org.springframework.boot:spring-boot-starter-validation-test")
    testImplementation("org.springframework.boot:spring-boot-starter-webmvc-test")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

```bash
./gradlew bootRun
./gradlew clean build
java -jar build/libs/demo-0.0.1-SNAPSHOT.jar
```

> [!tip] 用 start.spring.io 生成
> 选 Maven/Gradle、Java 21、Spring Boot 4.2，直接得到官方可用配置，比手抄稳。

---

# 十二、CI/CD 与构建优化

## 12.1 Maven CI

```bash
./mvnw -B -ntp clean verify
```

| 参数 | 作用 |
|---|---|
| `-B` | 批处理模式（无交互） |
| `-ntp` | 不打印下载进度 |
| `-U` | 强制更新 SNAPSHOT |
| `-DskipTests` | 跳过测试（不推荐） |

缓存：`~/.m2/repository`。

## 12.2 Gradle CI

```bash
./gradlew clean build --no-daemon --stacktrace
```

缓存：`~/.gradle/caches`、`~/.gradle/wrapper`。

## 12.3 可复现构建

**Maven**：

```xml
<properties>
    <project.build.outputTimestamp>2026-01-01T00:00:00Z</project.build.outputTimestamp>
</properties>
```

**Gradle**：

```kotlin
tasks.withType<AbstractArchiveTask> {
    isPreserveFileTimestamps = false
    isReproducibleFileOrder = true
}
```

## 12.4 依赖安全

```bash
# Maven
mvn org.owasp:dependency-check-maven:check

# Gradle
./gradlew dependencyCheckAnalyze
```

或接 Snyk/Dependabot/GitHub Actions。

> [!warning] 不要提交本地仓库/构建产物
> `target/`、`build/`、`.gradle/`、`~/.m2` 都不进 Git。

---

# 十三、常见坑清单

## 13.1 Maven

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 子模块写了版本 | 版本漂移 | 用 dependencyManagement |
| 2 | provided 依赖运行时缺失 | `NoClassDefFoundError` | 运行环境提供或改 runtime |
| 3 | 依赖冲突 | 方法找不到/行为异常 | `dependency:tree` + exclusions |
| 4 | 插件没写版本 | 构建不可复现 | parent/pluginManagement 管理 |
| 5 | `package` 以为没跑测试 | 测试失败 | 阶段是累计的 |
| 6 | SNAPSHOT 不更新 | 用旧包 | `-U` |
| 7 | 编码乱码 | 中文注释/资源 | `project.build.sourceEncoding` |
| 8 | JDK 版本不一致 | `release 21` 报错 | 配 toolchain/compiler release |
| 9 | 镜像挡了私服 | 依赖拉不到 | `mirrorOf` 排除私服 |
| 10 | `system` scope | 换机器失败 | 安装到仓库/私服 |
| 11 | 多模块 relativePath 错 | parent 找不到 | 检查相对路径 |
| 12 | 在 pom 里乱加 repository | 构建慢/不可复现 | 用 mirror/私服 |

## 13.2 Gradle

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 用 `compile` | 配置不存在 | `implementation` |
| 2 | 库项目用 implementation | 下游编译缺类 | `api` |
| 3 | 插件版本没写 | 解析失败 | plugins 里写版本/版本目录 |
| 4 | wrapper 版本不一致 | 本地能跑 CI 挂 | 提交 wrapper，统一 `./gradlew` |
| 5 | daemon 内存不足 | OOM/卡死 | 调 `org.gradle.jvmargs` |
| 6 | configuration cache 不兼容 | 构建报错 | 先关闭，升级插件 |
| 7 | 依赖缓存不更新 | 旧 SNAPSHOT | `--refresh-dependencies` |
| 8 | 测试没跑 | 0 tests | `useJUnitPlatform()` |
| 9 | bootJar 和 jar 混淆 | 产物不对 | Boot 项目用 `bootJar` |
| 10 | Kotlin DSL 类型错误 | 脚本编译失败 | `extensions.configure`/显式类型 |
| 11 | toolchain 下载失败 | 构建失败 | 配置 foojay resolver/本机 JDK |
| 12 | 构建脚本里做重活 | 每次构建变慢 | 放任务/Provider |

---

# 十四、命令速查

## 14.1 Maven

```bash
./mvnw clean package                 # 清理 + 打包
./mvnw clean install                 # 安装到本地仓库
./mvnw test                          # 测试
./mvnw -DskipTests package           # 跳过测试
./mvnw -pl service -am package       # 构建指定模块及依赖
./mvnw dependency:tree               # 依赖树
./mvnw dependency:analyze            # 依赖分析
./mvnw help:effective-pom            # 生效 POM
./mvnw versions:display-dependency-updates
./mvnw spring-boot:run               # 启动
./mvnw -Pprod package                # 激活 profile
./mvnw -U clean package              # 强制更新 SNAPSHOT
```

## 14.2 Gradle

```bash
./gradlew tasks                      # 任务列表
./gradlew build                      # 构建
./gradlew test                       # 测试
./gradlew clean                      # 清理
./gradlew bootRun                    # 启动 Spring Boot
./gradlew bootJar                    # 可执行 jar
./gradlew dependencies               # 依赖树
./gradlew dependencyInsight --dependency <name> --configuration runtimeClasspath
./gradlew build --refresh-dependencies
./gradlew build --scan               # 构建分析
./gradlew publish                    # 发布
./gradlew --stop                     # 停止 daemon
```

> [!success] 最后
> 构建工具的核心不是背命令，而是三件事：**依赖从哪来、生命周期怎么走、产物怎么出**。
> 把这三件事搞清楚，换 Maven/Gradle 都只是语法差异。
