# devlop-frame

个人 Java 学习项目，包含手写的 MyBatis、Spring IoC 和 Spring MVC 示例。各模块目前是独立 Maven 项目，不是聚合式 Maven 工程。

## 项目结构

```text
.
├── devlop-mybatis/       # 简化版 MyBatis：Mapper 代理、SQL 参数解析与类型处理
├── devlop-spring/        # 简化版 Spring：组件扫描、Bean 创建与依赖注入
├── devlop-spring-mvc/    # 简化版 Spring MVC：注解、控制器分发与 XML 配置
└── out/artifacts/        # 历史 IntelliJ Web 部署产物；不是源码目录
```

## 环境要求

- JDK 8 或更高版本（模块以 Java 8 源码/目标版本配置）
- Maven

## 构建

在仓库根目录分别构建需要的模块：

```bash
mvn -f devlop-mybatis/pom.xml clean package
mvn -f devlop-spring/pom.xml clean package
mvn -f devlop-spring-mvc/pom.xml clean package
```

目前没有根级聚合 `pom.xml`，因此不能在根目录直接用一次 `mvn package` 构建所有模块。首次构建需要联网下载 Maven 依赖。

## 运行说明

`devlop-mybatis` 和 `devlop-spring` 都有 `com.Main` 示例入口，可在 IDE 中将对应模块的 `src/main/java` 标记为源码目录后运行。

`devlop-spring-mvc` 是 Servlet Web 示例，依赖 `javax.servlet` API（scope 为 `provided`），需要部署到兼容 Servlet 2.5 的容器中运行。仓库里的 `out/artifacts/` 是旧的 IntelliJ 部署输出，不作为正式构建入口；实际部署应从 Maven 项目构建并配置 Web 容器。

## Git 忽略规则

仓库忽略 IntelliJ IDEA 配置（`.idea/`、`*.iml`）和 Maven 构建输出（`target/`）。`out/` 没有整体忽略，便于明确判断其中是否有需要保留的文件；当前 Git 仍跟踪其中的 JSP 与 `web.xml`，其余历史编译产物已从版本控制移除。
