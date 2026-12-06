# 开发指南

## 构建与测试

安装 JDK 17。仓库自带 Gradle Wrapper，首次运行时会下载所需的 Gradle 版本。

| 操作 | Linux / macOS | Windows |
| --- | --- | --- |
| 构建库和源码 JAR，并运行测试 | `./gradlew build` | `.\gradlew.bat build` |
| 运行 JUnit 5 测试 | `./gradlew test` | `.\gradlew.bat test` |

库和源码 JAR 位于 `build/libs/`。HTML 测试报告位于 `build/reports/tests/test/index.html`。播放测试在系统无法提供所需的 Java Sound 音频输出时会跳过。

推送到 `master` 或向其提交拉取请求时，[测试工作流](.github/workflows/test.yml) 会使用 JDK 17 运行完整构建。

## 发布

在 GitHub 上发布带 `v` 前缀标签的 Release，例如 `v0.0.1-alpha2`。[发布工作流](.github/workflows/release.yml) 会从标签去掉前缀得出版本号，并使用 Vanniktech Maven Publish 插件对产物签名后发布到 Maven Central。
