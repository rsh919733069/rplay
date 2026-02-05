# Requirements Document

## Introduction

本文档定义了一个 Android 客户端开发学习路径的需求规格。用户是一个客户端初学者，希望通过学习 bili_tube 项目来掌握 Android 客户端开发的核心概念和最佳实践，并在 rPlay 工程中进行实践。

学习路径将从基础开始，循序渐进地覆盖以下核心领域：
- 项目结构和 Gradle 配置
- Jetpack Compose UI 开发
- 导航和页面架构
- 数据层（网络请求、本地存储）
- 状态管理和 ViewModel
- 依赖注入

## Glossary

- **rPlay**: 用户新建的空白 Android 工程，用于学习实践
- **bili_tube**: 参考项目，一个完整的 Bilibili 客户端实现
- **Jetpack_Compose**: Android 现代声明式 UI 框架
- **ViewModel**: Android 架构组件，用于管理 UI 相关数据和业务逻辑
- **Navigation_Compose**: Jetpack Compose 的导航组件
- **Koin**: 轻量级 Kotlin 依赖注入框架
- **Ktor**: Kotlin 多平台 HTTP 客户端库
- **Room**: Android 本地数据库持久化库
- **DataStore**: Android 数据存储解决方案，用于存储键值对或类型化对象
- **Coil**: Kotlin 协程图片加载库
- **MVVM**: Model-View-ViewModel 架构模式

## Requirements

### Requirement 1: 项目基础配置

**User Story:** As a 初学者, I want to 理解并配置 Android 项目的基础结构, so that I can 建立正确的项目骨架并理解 Gradle 构建系统。

#### Acceptance Criteria

1. WHEN 用户查看 rPlay 项目 THEN THE rPlay 项目 SHALL 包含正确的多模块 Gradle 配置（使用 Version Catalog）
2. WHEN 用户配置依赖 THEN THE Gradle_配置 SHALL 使用 libs.versions.toml 统一管理依赖版本
3. WHEN 用户添加 Compose 依赖 THEN THE 项目 SHALL 正确配置 Compose BOM 和相关依赖
4. WHEN 用户配置 Kotlin 插件 THEN THE 项目 SHALL 包含 kotlin-android、kotlin-compose 和 kotlin-serialization 插件
5. THE rPlay 项目 SHALL 遵循 bili_tube 的包结构组织方式（app、core、data、di、features、model、nav、ui）

### Requirement 2: Jetpack Compose 基础 UI

**User Story:** As a 初学者, I want to 学习 Jetpack Compose 的基础组件和布局, so that I can 构建现代化的 Android UI。

#### Acceptance Criteria

1. WHEN 用户创建 UI 组件 THEN THE 组件 SHALL 使用 @Composable 注解定义
2. WHEN 用户构建布局 THEN THE 布局 SHALL 使用 Column、Row、Box 等基础布局组件
3. WHEN 用户添加交互 THEN THE UI 组件 SHALL 正确处理点击、滑动等用户交互事件
4. WHEN 用户定义主题 THEN THE 主题系统 SHALL 包含 Color、Typography、Theme 配置
5. WHEN 用户创建可复用组件 THEN THE 组件 SHALL 遵循单一职责原则，支持参数化配置
6. THE UI 组件 SHALL 支持 @Preview 注解进行预览调试

### Requirement 3: 导航和页面架构

**User Story:** As a 初学者, I want to 理解并实现页面导航系统, so that I can 构建多页面应用并管理页面间的跳转。

#### Acceptance Criteria

1. WHEN 用户定义路由 THEN THE 路由系统 SHALL 使用 sealed class 和 @Serializable 注解定义类型安全的路由
2. WHEN 用户配置导航 THEN THE Navigation_Compose SHALL 正确配置 NavHost 和 composable 目的地
3. WHEN 用户进行页面跳转 THEN THE 导航系统 SHALL 支持参数传递和返回结果
4. WHEN 用户处理返回操作 THEN THE 导航系统 SHALL 正确管理返回栈
5. WHEN 用户配置页面动画 THEN THE 导航系统 SHALL 支持自定义进入和退出动画
6. THE 导航架构 SHALL 支持嵌套导航（如底部导航栏内的子导航）

### Requirement 4: 状态管理和 ViewModel

**User Story:** As a 初学者, I want to 理解 MVVM 架构和状态管理, so that I can 正确分离 UI 和业务逻辑。

#### Acceptance Criteria

1. WHEN 用户创建 ViewModel THEN THE ViewModel SHALL 继承 androidx.lifecycle.ViewModel
2. WHEN 用户管理 UI 状态 THEN THE 状态 SHALL 使用 StateFlow 或 MutableState 进行管理
3. WHEN UI 订阅状态 THEN THE Composable 函数 SHALL 使用 collectAsStateWithLifecycle 收集状态
4. WHEN 用户处理用户操作 THEN THE ViewModel SHALL 通过 Action/Event 模式处理用户意图
5. WHEN 用户处理副作用 THEN THE ViewModel SHALL 使用协程处理异步操作
6. THE 状态管理 SHALL 支持 UI 状态的保存和恢复

### Requirement 5: 依赖注入

**User Story:** As a 初学者, I want to 理解并使用依赖注入, so that I can 实现松耦合的代码架构。

#### Acceptance Criteria

1. WHEN 用户配置 Koin THEN THE Application 类 SHALL 正确初始化 Koin 模块
2. WHEN 用户定义依赖 THEN THE Koin_模块 SHALL 使用 single、factory、viewModelOf 等 DSL 定义依赖
3. WHEN 用户在 Composable 中获取依赖 THEN THE 代码 SHALL 使用 koinInject 或 koinViewModel 获取实例
4. WHEN 用户组织模块 THEN THE 依赖注入 SHALL 按功能分离为 appModule、dataModule、viewModelModule 等
5. IF 依赖配置错误 THEN THE Koin SHALL 在启动时提供清晰的错误信息

### Requirement 6: 网络请求

**User Story:** As a 初学者, I want to 学习网络请求的实现, so that I can 从服务器获取数据并展示。

#### Acceptance Criteria

1. WHEN 用户配置 HTTP 客户端 THEN THE Ktor_客户端 SHALL 正确配置 OkHttp 引擎和 JSON 序列化
2. WHEN 用户发起网络请求 THEN THE 请求 SHALL 使用协程进行异步处理
3. WHEN 用户解析响应 THEN THE 响应数据 SHALL 使用 kotlinx.serialization 进行反序列化
4. IF 网络请求失败 THEN THE 系统 SHALL 提供统一的错误处理机制
5. WHEN 用户加载图片 THEN THE 图片加载 SHALL 使用 Coil 库并支持缓存
6. THE 网络层 SHALL 支持请求拦截器（如添加通用 Header）

### Requirement 7: 本地数据存储

**User Story:** As a 初学者, I want to 学习本地数据存储方案, so that I can 实现数据持久化和离线功能。

#### Acceptance Criteria

1. WHEN 用户存储简单数据 THEN THE DataStore SHALL 正确存储和读取键值对数据
2. WHEN 用户存储复杂数据 THEN THE Room_数据库 SHALL 正确定义 Entity、Dao 和 Database
3. WHEN 用户查询数据 THEN THE Room SHALL 支持 Flow 响应式查询
4. WHEN 用户更新数据 THEN THE 数据库操作 SHALL 在后台线程执行
5. IF 数据库结构变更 THEN THE Room SHALL 支持数据库迁移
6. THE 数据层 SHALL 通过 Repository 模式封装数据源

### Requirement 8: 列表和分页

**User Story:** As a 初学者, I want to 学习列表展示和分页加载, so that I can 高效展示大量数据。

#### Acceptance Criteria

1. WHEN 用户展示列表 THEN THE UI SHALL 使用 LazyColumn 或 LazyVerticalGrid 进行高效渲染
2. WHEN 用户加载分页数据 THEN THE Paging_库 SHALL 正确配置 PagingSource 和 Pager
3. WHEN 用户在 Compose 中使用分页 THEN THE 代码 SHALL 使用 collectAsLazyPagingItems 收集数据
4. WHEN 列表加载中 THEN THE UI SHALL 显示加载状态指示器
5. IF 加载失败 THEN THE UI SHALL 显示错误状态并支持重试
6. THE 列表 SHALL 支持下拉刷新功能

### Requirement 9: 应用生命周期和状态

**User Story:** As a 初学者, I want to 理解 Android 应用生命周期, so that I can 正确管理应用状态和资源。

#### Acceptance Criteria

1. WHEN 应用启动 THEN THE Application 类 SHALL 正确初始化全局依赖和配置
2. WHEN Activity 创建 THEN THE MainActivity SHALL 使用 setContent 设置 Compose UI
3. WHEN 用户按返回键 THEN THE 系统 SHALL 正确处理返回操作（如双击退出确认）
4. WHEN 应用进入后台 THEN THE 系统 SHALL 正确保存必要状态
5. WHEN 配置变更发生 THEN THE ViewModel SHALL 保持数据不丢失
6. THE 应用 SHALL 支持 Edge-to-Edge 全屏显示

### Requirement 10: 实践项目整合

**User Story:** As a 初学者, I want to 将所学知识整合到 rPlay 项目中, so that I can 构建一个完整的视频浏览应用原型。

#### Acceptance Criteria

1. WHEN 用户完成学习 THEN THE rPlay 项目 SHALL 包含完整的项目结构和基础配置
2. WHEN 用户运行应用 THEN THE 应用 SHALL 展示一个包含底部导航的主界面
3. WHEN 用户浏览内容 THEN THE 应用 SHALL 展示视频卡片列表（可使用模拟数据）
4. WHEN 用户点击卡片 THEN THE 应用 SHALL 导航到详情页面
5. THE 应用 SHALL 支持深色/浅色主题切换
6. THE 代码 SHALL 遵循 bili_tube 的架构模式和代码组织方式
