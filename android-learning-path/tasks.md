# 学习计划: Android 客户端开发渐进式学习路径

## 学习理念

这是一个**渐进式学习计划**，每个阶段都有：
- 🎯 **明确的学习目标** - 你将学到什么
- 📚 **核心概念** - 需要理解的知识点
- 🔨 **动手实践** - 具体的编码任务
- ✅ **阶段成果** - 可运行、可验证的结果
- 🔗 **参考代码** - bili_tube 中对应的实现

每个阶段完成后，你都会有一个**可运行的应用**，而不是一堆零散的代码。

---

## 阶段一：Hello Compose - 理解声明式 UI

### 🎯 学习目标
理解 Jetpack Compose 的基本概念，能够创建简单的 UI 界面

### 📚 核心概念
- @Composable 函数是什么
- Column、Row、Box 基础布局
- Modifier 修饰符的作用
- @Preview 预览功能

### 🔨 动手实践

- [x] 1.1 在 MainActivity 中用 Compose 显示 "Hello rPlay" ✅
  - 修改 MainActivity.kt，使用 setContent { } 设置 Compose UI
  - 创建一个简单的 Text 组件
  - **运行应用，看到文字显示在屏幕上**
  - _Requirements: 2.1_

- [x] 1.2 创建一个简单的个人卡片组件 ✅
  - 创建 ui/component/ProfileCard.kt
  - 使用 Column 垂直排列：头像占位符(Box)、名字(Text)、简介(Text)
  - 使用 Modifier 设置大小、边距、背景色
  - 添加 @Preview 预览
  - **在 Preview 窗口中看到卡片效果**
  - _Requirements: 2.1, 2.2, 2.5, 2.6_

- [x] 1.3 创建一个视频卡片组件（静态版本）✅
  - 创建 ui/component/VideoCard.kt
  - 使用 Row + Column 组合布局
  - 包含：封面占位符、标题、作者、播放量
  - 参考 bili_tube 的 VideoCard 布局结构
  - **在 Preview 中看到视频卡片效果**
  - _Requirements: 2.1, 2.2, 2.5, 2.6_

### ✅ 阶段成果
运行应用后，能看到一个简单的界面，Preview 中能看到你创建的组件

### 🔗 参考代码
- `bili_tube/app/src/main/java/com/laohei/bili_tube/ui/component/` 目录下的组件

---

## 阶段二：主题与样式 - 让应用更美观

### 🎯 学习目标
理解 Material 3 主题系统，能够统一管理应用的颜色和字体

### 📚 核心概念
- Color Scheme（颜色方案）
- Typography（字体排版）
- MaterialTheme 的使用
- 深色/浅色主题切换

### 🔨 动手实践

- [ ] 2.1 创建颜色定义文件
  - 创建 ui/theme/Color.kt
  - 定义品牌主色、背景色、文字颜色等
  - 参考 bili_tube 的颜色定义
  - _Requirements: 2.4_

- [ ] 2.2 创建字体样式文件
  - 创建 ui/theme/Type.kt
  - 定义标题、正文、标签等字体样式
  - _Requirements: 2.4_

- [ ] 2.3 创建主题文件
  - 创建 ui/theme/Theme.kt
  - 实现 RPlayTheme Composable
  - 支持深色/浅色主题
  - _Requirements: 2.4, 10.5_

- [ ] 2.4 应用主题到 MainActivity
  - 用 RPlayTheme 包裹内容
  - 使用 MaterialTheme.colorScheme 和 MaterialTheme.typography
  - **运行应用，看到统一的主题样式**
  - _Requirements: 2.4_

- [ ] 2.5 更新 VideoCard 使用主题
  - 将硬编码的颜色替换为 MaterialTheme.colorScheme.xxx
  - 将硬编码的字体替换为 MaterialTheme.typography.xxx
  - **Preview 中看到主题化的卡片**
  - _Requirements: 2.4, 2.5_

### ✅ 阶段成果
应用有了统一的视觉风格，切换系统深色模式时应用也会跟随变化

### 🔗 参考代码
- `bili_tube/app/src/main/java/com/laohei/bili_tube/ui/theme/`

---

## 阶段三：列表展示 - 显示多个视频卡片

### 🎯 学习目标
理解 LazyColumn/LazyRow 的工作原理，能够高效展示列表数据

### 📚 核心概念
- LazyColumn vs Column 的区别
- items() 函数的使用
- key 的作用（列表性能优化）
- 列表项的点击事件

### 🔨 动手实践

- [ ] 3.1 创建模拟数据
  - 创建 model/VideoItem.kt 数据类
  - 创建 data/FakeData.kt 提供模拟视频列表
  - 包含 10-20 条模拟数据
  - _Requirements: 6.3_

- [ ] 3.2 创建首页界面
  - 创建 features/home/HomeScreen.kt
  - 使用 LazyColumn 展示视频列表
  - 每个 item 使用 VideoCard 组件
  - **运行应用，看到可滚动的视频列表**
  - _Requirements: 8.1_

- [ ] 3.3 添加点击事件
  - 给 VideoCard 添加 onClick 参数
  - 点击时用 Toast 显示视频标题
  - **点击卡片，看到 Toast 提示**
  - _Requirements: 2.3_

- [ ] 3.4 添加列表头部
  - 在 LazyColumn 中使用 item { } 添加头部
  - 头部显示 "推荐视频" 标题
  - **列表顶部显示标题，向下滚动时标题会滚出屏幕**
  - _Requirements: 8.1_

### ✅ 阶段成果
应用显示一个可滚动的视频列表，点击卡片有反馈

### 🔗 参考代码
- `bili_tube/app/src/main/java/com/laohei/bili_tube/features/main/home/`

---

## 阶段四：页面导航 - 多页面应用

### 🎯 学习目标
理解 Navigation Compose 的工作原理，能够实现页面间的跳转和参数传递

### 📚 核心概念
- NavController 和 NavHost
- 路由定义（使用 sealed class）
- 页面跳转 navigate()
- 参数传递
- 返回栈管理

### 🔨 动手实践

- [ ] 4.1 添加 Navigation 依赖
  - 更新 libs.versions.toml 添加 navigation 版本
  - 更新 build.gradle.kts 添加依赖
  - 添加 kotlin-serialization 插件（用于类型安全路由）
  - **确保项目能正常编译**
  - _Requirements: 1.2, 1.4_

- [ ] 4.2 定义路由
  - 创建 nav/AppRoute.kt
  - 使用 sealed class 定义 Home、Detail(id) 路由
  - 使用 @Serializable 注解
  - _Requirements: 3.1_

- [ ] 4.3 创建详情页面
  - 创建 features/detail/DetailScreen.kt
  - 接收视频 ID 参数
  - 显示视频详情（暂时用模拟数据）
  - 添加返回按钮
  - _Requirements: 3.4_

- [ ] 4.4 配置导航图
  - 创建 nav/AppNav.kt
  - 配置 NavHost 和各个 composable 目的地
  - 在 MainActivity 中使用 AppNav
  - **运行应用，默认显示首页**
  - _Requirements: 3.2_

- [ ] 4.5 实现页面跳转
  - 点击 VideoCard 时导航到详情页
  - 传递视频 ID 参数
  - 详情页点击返回按钮回到首页
  - **点击卡片进入详情，点击返回回到列表**
  - _Requirements: 3.3, 3.4_

### ✅ 阶段成果
应用有两个页面，可以在首页和详情页之间跳转

### 🔗 参考代码
- `bili_tube/app/src/main/java/com/laohei/bili_tube/nav/`

---

## 阶段五：状态管理 - ViewModel 入门

### 🎯 学习目标
理解 MVVM 架构，能够使用 ViewModel 管理 UI 状态

### 📚 核心概念
- ViewModel 的作用和生命周期
- StateFlow 响应式状态
- UI State 模式
- collectAsStateWithLifecycle

### 🔨 动手实践

- [ ] 5.1 添加 ViewModel 依赖
  - 添加 lifecycle-viewmodel-compose 依赖
  - **确保项目能正常编译**
  - _Requirements: 1.3_

- [ ] 5.2 创建 HomeViewModel
  - 创建 features/home/HomeViewModel.kt
  - 定义 HomeUiState 数据类（包含 videos 列表、isLoading 等）
  - 使用 MutableStateFlow 管理状态
  - 提供 loadVideos() 方法加载模拟数据
  - _Requirements: 4.1, 4.2_

- [ ] 5.3 更新 HomeScreen 使用 ViewModel
  - 使用 viewModel() 获取 ViewModel 实例
  - 使用 collectAsStateWithLifecycle 收集状态
  - 根据 isLoading 显示加载状态
  - **运行应用，观察状态变化**
  - _Requirements: 4.3_

- [ ] 5.4 添加刷新功能
  - 在 HomeScreen 添加刷新按钮
  - 点击时调用 ViewModel 的 refresh() 方法
  - 刷新时显示 loading 状态
  - **点击刷新，看到 loading 状态变化**
  - _Requirements: 4.4, 4.5_

- [ ] 5.5 验证 ViewModel 生命周期
  - 旋转屏幕，观察数据是否保持
  - **旋转屏幕后，列表数据不会丢失**
  - _Requirements: 4.6, 9.5_

### ✅ 阶段成果
应用使用 ViewModel 管理状态，旋转屏幕数据不丢失

### 🔗 参考代码
- `bili_tube/app/src/main/java/com/laohei/bili_tube/features/main/home/recommend/RecommendViewModel.kt`

---

## 阶段六：依赖注入 - Koin 入门

### 🎯 学习目标
理解依赖注入的概念，能够使用 Koin 管理依赖

### 📚 核心概念
- 什么是依赖注入，为什么需要它
- Koin 的 module、single、factory、viewModelOf
- Application 类的作用
- koinViewModel 的使用

### 🔨 动手实践

- [ ] 6.1 添加 Koin 依赖
  - 更新 libs.versions.toml 添加 koin 版本
  - 添加 koin-android 和 koin-androidx-compose 依赖
  - **确保项目能正常编译**
  - _Requirements: 1.2, 1.3_

- [ ] 6.2 创建 Application 类
  - 创建 RPlayApp.kt 继承 Application
  - 在 AndroidManifest.xml 中注册
  - **应用能正常启动**
  - _Requirements: 5.1, 9.1_

- [ ] 6.3 创建 Koin 模块
  - 创建 di/ViewModelModule.kt
  - 使用 viewModelOf 注册 HomeViewModel
  - _Requirements: 5.2, 5.4_

- [ ] 6.4 初始化 Koin
  - 在 RPlayApp 中调用 startKoin
  - 加载 viewModelModule
  - **应用能正常启动，无 Koin 错误**
  - _Requirements: 5.1_

- [ ] 6.5 使用 koinViewModel
  - 更新 HomeScreen，使用 koinViewModel() 替代 viewModel()
  - **功能与之前相同，但依赖由 Koin 管理**
  - _Requirements: 5.3_

### ✅ 阶段成果
应用使用 Koin 管理 ViewModel 依赖

### 🔗 参考代码
- `bili_tube/app/src/main/java/com/laohei/bili_tube/BiliTubeApp.kt`
- `bili_tube/app/src/main/java/com/laohei/bili_tube/di/`

---

## 阶段七：网络请求 - 获取真实数据

### 🎯 学习目标
理解网络请求的实现，能够使用 Ktor 获取远程数据

### 📚 核心概念
- Ktor HttpClient 配置
- 协程与挂起函数
- JSON 序列化/反序列化
- 网络错误处理

### 🔨 动手实践

- [ ] 7.1 添加网络相关依赖
  - 添加 Ktor、kotlinx-serialization 依赖
  - 添加网络权限到 AndroidManifest.xml
  - **确保项目能正常编译**
  - _Requirements: 1.3, 6.1_

- [ ] 7.2 创建 HttpClient
  - 创建 data/remote/HttpClientFactory.kt
  - 配置 OkHttp 引擎和 JSON 序列化
  - 注册到 Koin 模块
  - _Requirements: 6.1, 6.6_

- [ ] 7.3 更新数据模型
  - 更新 VideoItem 添加 @Serializable 注解
  - 创建 ApiResponse 通用响应包装类
  - _Requirements: 6.3_

- [ ] 7.4 创建 API 服务
  - 创建 data/remote/ApiService.kt
  - 实现获取视频列表的接口（可以用公开 API 或模拟服务器）
  - 注册到 Koin 模块
  - _Requirements: 6.2_

- [ ] 7.5 创建网络结果封装
  - 创建 core/NetworkResult.kt
  - 定义 Success、Error、Loading 状态
  - 实现 safeApiCall 函数
  - _Requirements: 6.4_

- [ ] 7.6 更新 ViewModel 使用网络数据
  - 注入 ApiService
  - 使用 safeApiCall 发起请求
  - 处理加载、成功、错误状态
  - **运行应用，从网络加载数据（或显示错误状态）**
  - _Requirements: 6.2, 6.4_

### ✅ 阶段成果
应用能够发起网络请求，正确处理成功和失败情况

### 🔗 参考代码
- `bili_tube/app/src/main/java/com/laohei/bili_tube/network/`
- `bili_tube/bili_sdk/src/main/java/com/laohei/bili_sdk/apis/`

---

## 阶段八：本地存储 - 数据持久化

### 🎯 学习目标
理解本地数据存储方案，能够使用 DataStore 和 Room

### 📚 核心概念
- DataStore vs SharedPreferences
- Room 数据库（Entity、Dao、Database）
- Flow 响应式查询
- Repository 模式

### 🔨 动手实践

- [ ] 8.1 添加存储相关依赖
  - 添加 DataStore、Room 依赖
  - 添加 KSP 插件（Room 注解处理）
  - **确保项目能正常编译**
  - _Requirements: 1.3, 1.4_

- [ ] 8.2 配置 DataStore
  - 创建 data/local/datastore/DataStoreExt.kt
  - 定义 Context.dataStore 扩展属性
  - 创建保存/读取用户偏好的函数（如主题设置）
  - _Requirements: 7.1_

- [ ] 8.3 实现主题切换持久化
  - 保存用户的主题选择到 DataStore
  - 应用启动时读取并应用
  - **切换主题后重启应用，主题设置保持**
  - _Requirements: 7.1, 10.5_

- [ ] 8.4 创建 Room 实体
  - 创建 data/local/room/entity/VideoEntity.kt
  - 使用 @Entity 注解定义表结构
  - _Requirements: 7.2_

- [ ] 8.5 创建 DAO
  - 创建 data/local/room/dao/VideoDao.kt
  - 定义 insert、query、delete 方法
  - 使用 Flow 返回查询结果
  - _Requirements: 7.2, 7.3_

- [ ] 8.6 创建 Database
  - 创建 data/local/room/RPlayDatabase.kt
  - 配置 @Database 注解
  - 注册到 Koin 模块
  - _Requirements: 7.2_

- [ ] 8.7 创建 Repository
  - 创建 data/repository/VideoRepository.kt
  - 封装网络和本地数据源
  - 实现"网络优先，本地缓存"策略
  - **断网时能显示缓存数据**
  - _Requirements: 7.6_

### ✅ 阶段成果
应用能够缓存数据，断网时仍能显示内容

### 🔗 参考代码
- `bili_tube/app/src/main/java/com/laohei/bili_tube/data/local/`
- `bili_tube/app/src/main/java/com/laohei/bili_tube/data/repository/`

---

## 阶段九：分页加载 - 无限滚动列表

### 🎯 学习目标
理解 Paging 3 库的使用，能够实现无限滚动加载

### 📚 核心概念
- PagingSource 的工作原理
- Pager 和 PagingConfig
- collectAsLazyPagingItems
- 加载状态处理

### 🔨 动手实践

- [ ] 9.1 添加 Paging 依赖
  - 添加 paging-runtime 和 paging-compose 依赖
  - **确保项目能正常编译**
  - _Requirements: 1.3_

- [ ] 9.2 创建 PagingSource
  - 创建 data/paging/VideoPagingSource.kt
  - 实现 load() 和 getRefreshKey() 方法
  - _Requirements: 8.2_

- [ ] 9.3 更新 Repository
  - 添加返回 Flow<PagingData<VideoItem>> 的方法
  - 配置 Pager 和 PagingConfig
  - _Requirements: 8.2_

- [ ] 9.4 更新 ViewModel
  - 使用 cachedIn(viewModelScope) 缓存分页数据
  - _Requirements: 8.2_

- [ ] 9.5 更新 HomeScreen
  - 使用 collectAsLazyPagingItems 收集数据
  - 处理 LoadState（加载中、错误、到底了）
  - **滚动到底部时自动加载更多**
  - _Requirements: 8.1, 8.3, 8.4, 8.5_

- [ ] 9.6 添加下拉刷新
  - 使用 PullToRefreshBox 组件
  - 调用 pagingItems.refresh()
  - **下拉刷新，列表重新加载**
  - _Requirements: 8.6_

### ✅ 阶段成果
应用支持无限滚动和下拉刷新

### 🔗 参考代码
- `bili_tube/app/src/main/java/com/laohei/bili_tube/features/main/home/recommend/`

---

## 阶段十：底部导航 - 完整的应用结构

### 🎯 学习目标
理解嵌套导航，能够实现带底部导航栏的多 Tab 应用

### 📚 核心概念
- 嵌套 NavHost
- BottomNavigation 组件
- 保持 Tab 状态
- 导航动画

### 🔨 动手实践

- [ ] 10.1 创建底部导航项
  - 定义 Home、Subscription、Profile 等 Tab
  - 为每个 Tab 准备图标
  - _Requirements: 3.6_

- [ ] 10.2 创建 MainScreen
  - 创建 features/main/MainScreen.kt
  - 使用 Scaffold + NavigationBar
  - 配置嵌套 NavHost
  - _Requirements: 3.6, 10.2_

- [ ] 10.3 创建各 Tab 页面
  - 创建 SubscriptionScreen（订阅页，可以是占位）
  - 创建 ProfileScreen（个人中心，可以是占位）
  - _Requirements: 10.2_

- [ ] 10.4 更新主导航
  - 修改 AppNav，Main 路由指向 MainScreen
  - 配置 Tab 切换动画
  - **运行应用，底部导航栏可以切换 Tab**
  - _Requirements: 3.5, 3.6_

- [ ] 10.5 保持 Tab 状态
  - 切换 Tab 时保持各 Tab 的滚动位置
  - 使用 rememberSaveable 或 NavHost 的 saveState
  - **切换 Tab 后返回，滚动位置保持**
  - _Requirements: 4.6_

### ✅ 阶段成果
应用有完整的底部导航结构，各 Tab 状态独立保持

### 🔗 参考代码
- `bili_tube/app/src/main/java/com/laohei/bili_tube/features/main/`

---

## 阶段十一：图片加载 - 显示网络图片

### 🎯 学习目标
理解图片加载库的使用，能够高效加载和缓存网络图片

### 📚 核心概念
- Coil 的基本使用
- AsyncImage 组件
- 图片缓存策略
- 占位图和错误图

### 🔨 动手实践

- [ ] 11.1 添加 Coil 依赖
  - 添加 coil-compose 依赖
  - **确保项目能正常编译**
  - _Requirements: 1.3_

- [ ] 11.2 配置 ImageLoader
  - 在 RPlayApp 中配置全局 ImageLoader
  - 设置内存缓存和磁盘缓存
  - _Requirements: 6.5_

- [ ] 11.3 更新 VideoCard 显示网络图片
  - 使用 AsyncImage 替换占位符
  - 添加 placeholder 和 error 图片
  - **视频封面正确显示**
  - _Requirements: 6.5_

- [ ] 11.4 优化图片加载
  - 添加 crossfade 动画
  - 配置合适的图片尺寸
  - **图片加载有淡入效果**
  - _Requirements: 6.5_

### ✅ 阶段成果
应用能够加载和显示网络图片

### 🔗 参考代码
- `bili_tube/app/src/main/java/com/laohei/bili_tube/BiliTubeApp.kt` (ImageLoader 配置)

---

## 阶段十二：完善与优化

### 🎯 学习目标
完善应用细节，学习常见的优化技巧

### 🔨 动手实践

- [ ] 12.1 添加启动页
  - 创建 SplashScreen
  - 显示应用 Logo
  - 延迟后跳转到主页
  - _Requirements: 3.3_

- [ ] 12.2 处理返回键
  - 实现双击退出确认
  - 使用 BackHandler
  - _Requirements: 9.3_

- [ ] 12.3 配置 Edge-to-Edge
  - 启用全屏显示
  - 正确处理系统栏
  - _Requirements: 9.6_

- [ ] 12.4 添加错误处理 UI
  - 创建通用的错误状态组件
  - 创建空状态组件
  - 在列表中使用
  - _Requirements: 8.5_

- [ ] 12.5 代码整理
  - 检查包结构是否清晰
  - 添加必要的注释
  - 删除无用代码
  - _Requirements: 1.5_

### ✅ 最终成果
一个完整的、结构清晰的视频浏览应用原型！

---

## 学习建议

1. **不要跳过阶段** - 每个阶段都建立在前一个阶段的基础上
2. **多看参考代码** - bili_tube 是很好的学习资源，遇到问题先看看它是怎么实现的
3. **动手实验** - 不要只是复制代码，尝试修改参数看看效果
4. **遇到问题就问** - 卡住了随时来问我，这是学习的正常过程
5. **做笔记** - 记录你学到的概念和遇到的坑

祝学习愉快！🚀
