# Design Document: Android 客户端开发学习路径

## Overview

本设计文档描述了一个循序渐进的 Android 客户端开发学习路径，基于 bili_tube 项目的实际架构设计。学习者将在 rPlay 工程中实践以下核心技术栈：

- **UI 框架**: Jetpack Compose + Material 3
- **架构模式**: MVVM (Model-View-ViewModel)
- **依赖注入**: Koin
- **网络请求**: Ktor + kotlinx.serialization
- **本地存储**: DataStore + Room
- **导航**: Navigation Compose (类型安全路由)
- **图片加载**: Coil
- **分页**: Paging 3

学习路径分为 10 个模块，每个模块都有明确的学习目标和实践任务。

## Architecture

### 整体架构图

```mermaid
graph TB
    subgraph UI Layer
        Composable[Composable Functions]
        Theme[Theme System]
        Navigation[Navigation Compose]
    end
    
    subgraph ViewModel Layer
        VM[ViewModel]
        State[UI State - StateFlow]
        Action[User Actions]
    end
    
    subgraph Data Layer
        Repo[Repository]
        Remote[Remote Data Source - Ktor]
        Local[Local Data Source]
        DS[DataStore]
        Room[Room Database]
    end
    
    subgraph DI Layer
        Koin[Koin Modules]
    end
    
    Composable --> VM
    VM --> State
    Action --> VM
    VM --> Repo
    Repo --> Remote
    Repo --> Local
    Local --> DS
    Local --> Room
    Koin -.-> VM
    Koin -.-> Repo
    Koin -.-> Remote
```

### 项目结构设计

```
rPlay/
├── app/
│   └── src/main/java/com/example/rplay/
│       ├── RPlayApp.kt              # Application 类
│       ├── MainActivity.kt          # 主 Activity
│       ├── AppState.kt              # 全局应用状态
│       ├── app/
│       │   └── Route.kt             # 路由定义
│       ├── core/
│       │   ├── Constants.kt         # 常量定义
│       │   └── extension/           # Kotlin 扩展函数
│       ├── data/
│       │   ├── local/
│       │   │   ├── datastore/       # DataStore 配置
│       │   │   └── room/            # Room 数据库
│       │   ├── remote/              # 网络数据源
│       │   └── repository/          # Repository 实现
│       ├── di/
│       │   ├── AppModule.kt         # 应用级依赖
│       │   ├── DataModule.kt        # 数据层依赖
│       │   ├── RoomModule.kt        # Room 依赖
│       │   └── ViewModelModule.kt   # ViewModel 依赖
│       ├── features/
│       │   ├── main/                # 主页面模块
│       │   │   ├── MainNav.kt
│       │   │   ├── home/            # 首页
│       │   │   └── profile/         # 个人中心
│       │   └── detail/              # 详情页模块
│       ├── model/
│       │   └── UIModel.kt           # UI 数据模型
│       ├── nav/
│       │   ├── AppNav.kt            # 导航配置
│       │   └── AppRoute.kt          # 路由定义
│       └── ui/
│           ├── component/           # 可复用组件
│           ├── theme/               # 主题配置
│           └── viewmodel/           # 共享 ViewModel
└── gradle/
    └── libs.versions.toml           # 依赖版本管理
```

## Components and Interfaces

### 1. Gradle 配置组件

#### libs.versions.toml 结构

```toml
[versions]
agp = "8.12.0"
kotlin = "2.2.20"
composeBom = "2025.10.00"
koin = "4.1.1"
ktor = "3.3.1"
room = "2.8.2"
coil = "3.3.0"
navigation = "2.9.5"
paging = "3.3.6"
datastore = "1.1.7"
lifecycle = "2.9.4"

[libraries]
# Compose
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
androidx-compose-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-compose-material3 = { group = "androidx.compose.material3", name = "material3" }

# Koin
koin-android = { module = "io.insert-koin:koin-android", version.ref = "koin" }
koin-androidx-compose = { module = "io.insert-koin:koin-androidx-compose", version.ref = "koin" }

# Ktor
ktor-client-core = { module = "io.ktor:ktor-client-core", version.ref = "ktor" }
ktor-client-okhttp = { module = "io.ktor:ktor-client-okhttp", version.ref = "ktor" }
ktor-client-content-negotiation = { module = "io.ktor:ktor-client-content-negotiation", version.ref = "ktor" }
ktor-serialization-kotlinx-json = { module = "io.ktor:ktor-serialization-kotlinx-json", version.ref = "ktor" }

# Room
androidx-room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
androidx-room-ktx = { module = "androidx.room:room-ktx", version.ref = "room" }
androidx-room-compiler = { module = "androidx.room:room-compiler", version.ref = "room" }

[bundles]
ktor-client = ["ktor-client-core", "ktor-client-okhttp", "ktor-client-content-negotiation", "ktor-serialization-kotlinx-json"]
koin = ["koin-android", "koin-androidx-compose"]
room = ["androidx-room-runtime", "androidx-room-ktx"]

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
ksp = { id = "com.google.devtools.ksp", version = "2.2.20-2.0.4" }
androidx-room = { id = "androidx.room", version.ref = "room" }
```

### 2. 主题系统组件

#### Theme.kt 接口

```kotlin
@Composable
fun RPlayTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
)
```

#### Color.kt 定义

```kotlin
// 品牌色
val Primary = Color(0xFF6200EE)
val PrimaryVariant = Color(0xFF3700B3)
val Secondary = Color(0xFF03DAC6)

// 深色主题
val DarkColorScheme = darkColorScheme(...)

// 浅色主题
val LightColorScheme = lightColorScheme(...)
```

### 3. 导航组件

#### AppRoute.kt - 类型安全路由

```kotlin
@Serializable
sealed class AppRoute {
    @Serializable
    data object Splash : AppRoute()
    
    @Serializable
    data object Main : AppRoute()
    
    @Serializable
    data class Detail(val id: String) : AppRoute()
}
```

#### AppNav.kt - 导航配置

```kotlin
@Composable
fun AppNav(
    navController: NavHostController,
    startDestination: AppRoute = AppRoute.Splash
) {
    NavHost(
        navController = navController,
        startDestination = startDestination
    ) {
        composable<AppRoute.Splash> { SplashScreen(...) }
        composable<AppRoute.Main> { MainScreen(...) }
        composable<AppRoute.Detail> { DetailScreen(...) }
    }
}
```

### 4. ViewModel 组件

#### 基础 ViewModel 模式

```kotlin
class HomeViewModel(
    private val repository: HomeRepository
) : ViewModel() {
    
    // UI 状态
    private val _uiState = MutableStateFlow(HomeUiState())
    val uiState: StateFlow<HomeUiState> = _uiState.asStateFlow()
    
    // 分页数据
    val items = repository.getItemsPager()
        .cachedIn(viewModelScope)
    
    // 处理用户操作
    fun onAction(action: HomeAction) {
        when (action) {
            is HomeAction.Refresh -> refresh()
            is HomeAction.LoadMore -> loadMore()
        }
    }
}
```

#### UI State 定义

```kotlin
data class HomeUiState(
    val isLoading: Boolean = false,
    val error: String? = null,
    val items: List<ItemModel> = emptyList()
)

sealed class HomeAction {
    data object Refresh : HomeAction()
    data object LoadMore : HomeAction()
}
```

### 5. 依赖注入模块

#### AppModule.kt

```kotlin
val appModule = module {
    singleOf(::HttpClientFactory)
    singleOf(::SharedViewModel)
}
```

#### DataModule.kt

```kotlin
val dataModule = module {
    singleOf(::HomeRepository)
    singleOf(::ApiService)
}
```

#### ViewModelModule.kt

```kotlin
val viewModelModule = module {
    viewModelOf(::HomeViewModel)
    viewModelOf(::DetailViewModel)
}
```

### 6. 网络层组件

#### HttpClientFactory

```kotlin
object HttpClientFactory {
    val client: HttpClient by lazy {
        HttpClient(OkHttp) {
            install(ContentNegotiation) {
                json(Json { 
                    ignoreUnknownKeys = true 
                    isLenient = true
                })
            }
            defaultRequest {
                header(HttpHeaders.UserAgent, USER_AGENT)
            }
        }
    }
}
```

#### API 接口定义

```kotlin
interface ApiService {
    suspend fun getItems(page: Int): ApiResponse<List<Item>>
}

class ApiServiceImpl(
    private val client: HttpClient
) : ApiService {
    override suspend fun getItems(page: Int): ApiResponse<List<Item>> {
        return client.get("$BASE_URL/items") {
            parameter("page", page)
        }.body()
    }
}
```

### 7. 本地存储组件

#### DataStore 配置

```kotlin
val Context.dataStore: DataStore<Preferences> by preferencesDataStore(name = "rplay_prefs")

// 使用示例
suspend fun saveToken(token: String) {
    context.dataStore.edit { prefs ->
        prefs[TOKEN_KEY] = token
    }
}

fun getToken(): Flow<String?> {
    return context.dataStore.data.map { prefs ->
        prefs[TOKEN_KEY]
    }
}
```

#### Room 数据库

```kotlin
@Database(
    entities = [ItemEntity::class],
    version = 1
)
abstract class RPlayDatabase : RoomDatabase() {
    abstract fun itemDao(): ItemDao
    
    companion object {
        @Volatile
        private var INSTANCE: RPlayDatabase? = null
        
        fun getInstance(context: Context): RPlayDatabase {
            return INSTANCE ?: synchronized(this) {
                Room.databaseBuilder(
                    context.applicationContext,
                    RPlayDatabase::class.java,
                    "rplay.db"
                ).build().also { INSTANCE = it }
            }
        }
    }
}

@Dao
interface ItemDao {
    @Query("SELECT * FROM items")
    fun getAllItems(): Flow<List<ItemEntity>>
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertItems(items: List<ItemEntity>)
}
```

### 8. Repository 模式

```kotlin
class HomeRepository(
    private val apiService: ApiService,
    private val itemDao: ItemDao,
    private val context: Context
) {
    fun getItemsPager(): Flow<PagingData<Item>> {
        return Pager(
            config = PagingConfig(
                pageSize = 20,
                enablePlaceholders = false
            ),
            pagingSourceFactory = { ItemPagingSource(apiService) }
        ).flow
    }
    
    fun getCachedItems(): Flow<List<Item>> {
        return itemDao.getAllItems().map { entities ->
            entities.map { it.toItem() }
        }
    }
}
```

### 9. 分页组件

#### PagingSource 实现

```kotlin
class ItemPagingSource(
    private val apiService: ApiService
) : PagingSource<Int, Item>() {
    
    override suspend fun load(params: LoadParams<Int>): LoadResult<Int, Item> {
        return try {
            val page = params.key ?: 1
            val response = apiService.getItems(page)
            
            LoadResult.Page(
                data = response.data,
                prevKey = if (page == 1) null else page - 1,
                nextKey = if (response.data.isEmpty()) null else page + 1
            )
        } catch (e: Exception) {
            LoadResult.Error(e)
        }
    }
    
    override fun getRefreshKey(state: PagingState<Int, Item>): Int? {
        return state.anchorPosition?.let { anchorPosition ->
            state.closestPageToPosition(anchorPosition)?.prevKey?.plus(1)
                ?: state.closestPageToPosition(anchorPosition)?.nextKey?.minus(1)
        }
    }
}
```

## Data Models

### API 响应模型

```kotlin
@Serializable
data class ApiResponse<T>(
    val code: Int,
    val message: String,
    val data: T
)
```

### 视频卡片模型

```kotlin
@Serializable
data class VideoItem(
    val id: String,
    val title: String,
    val cover: String,
    val author: String,
    val playCount: Long,
    val duration: Int,
    val createTime: Long
)
```

### UI 状态模型

```kotlin
data class AppState(
    val isLogin: Boolean = false,
    val isDarkTheme: Boolean = false
)

data class HomeUiState(
    val isLoading: Boolean = false,
    val isRefreshing: Boolean = false,
    val error: String? = null
)
```

### Room Entity

```kotlin
@Entity(tableName = "videos")
data class VideoEntity(
    @PrimaryKey val id: String,
    val title: String,
    val cover: String,
    val author: String,
    val playCount: Long,
    val duration: Int,
    val createTime: Long,
    val cachedAt: Long = System.currentTimeMillis()
)
```



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

基于需求分析，以下是本学习项目需要验证的核心正确性属性：

### Property 1: UI 交互事件处理正确性

*For any* UI 组件和任意用户交互事件（点击、滑动等），当事件触发时，对应的事件处理函数应该被正确调用，且 UI 状态应该按预期更新。

**Validates: Requirements 2.3**

### Property 2: 导航系统正确性

*For any* 导航操作序列（包括前进、后退、参数传递），导航栈的状态应该保持一致，且参数传递应该保持数据完整性。具体来说：
- 导航到新页面后，返回栈深度增加 1
- 返回操作后，返回栈深度减少 1
- 传递的参数在目标页面应该能够正确获取

**Validates: Requirements 3.3, 3.4**

### Property 3: Action 处理正确性

*For any* ViewModel 和任意 Action，当 Action 被分发时，ViewModel 应该正确处理该 Action 并更新对应的 UI 状态。Action 处理应该是幂等的（相同的 Action 在相同状态下产生相同的结果）。

**Validates: Requirements 4.4**

### Property 4: 状态保存和恢复正确性

*For any* UI 状态，当应用进入后台或发生配置变更时，状态应该被正确保存；当应用恢复或配置变更完成时，状态应该能够正确恢复到之前的值。

**Validates: Requirements 4.6, 9.4, 9.5**

### Property 5: 序列化/反序列化正确性（Round-Trip）

*For any* 有效的数据模型对象，序列化后再反序列化应该产生与原始对象等价的对象。这是一个经典的 round-trip 属性：`deserialize(serialize(obj)) == obj`

**Validates: Requirements 6.3**

### Property 6: 网络错误处理正确性

*For any* 网络请求，当请求失败时（网络错误、超时、服务器错误等），系统应该：
- 不会崩溃
- 返回统一的错误类型
- UI 能够正确显示错误状态

**Validates: Requirements 6.4**

### Property 7: 数据存储一致性

*For any* 数据存储操作（DataStore 或 Room），写入的数据应该能够被正确读取。具体来说：
- DataStore: `read(write(key, value)) == value`
- Room: 插入的实体应该能够通过查询正确获取

**Validates: Requirements 7.1, 7.3**

### Property 8: 分页逻辑正确性

*For any* 分页请求序列，分页系统应该：
- 正确维护页码状态
- 不会重复加载相同的数据
- 正确处理边界情况（首页、末页）
- 刷新操作应该重置分页状态

**Validates: Requirements 8.2**

## Error Handling

### 网络错误处理

```kotlin
sealed class NetworkResult<T> {
    data class Success<T>(val data: T) : NetworkResult<T>()
    data class Error<T>(val exception: Throwable) : NetworkResult<T>()
    class Loading<T> : NetworkResult<T>()
}

suspend fun <T> safeApiCall(
    apiCall: suspend () -> T
): NetworkResult<T> {
    return try {
        NetworkResult.Success(apiCall())
    } catch (e: Exception) {
        NetworkResult.Error(e)
    }
}
```

### UI 错误状态处理

```kotlin
@Composable
fun ErrorState(
    message: String,
    onRetry: () -> Unit
) {
    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text(text = message)
        Spacer(modifier = Modifier.height(16.dp))
        Button(onClick = onRetry) {
            Text("重试")
        }
    }
}
```

### 数据库错误处理

```kotlin
suspend fun <T> safeDbOperation(
    operation: suspend () -> T
): Result<T> {
    return try {
        Result.success(operation())
    } catch (e: SQLiteException) {
        Result.failure(e)
    }
}
```

## Testing Strategy

### 测试框架选择

- **单元测试**: JUnit 5 + MockK
- **属性测试**: Kotest Property Testing
- **UI 测试**: Compose UI Testing
- **集成测试**: AndroidX Test

### 单元测试

单元测试用于验证具体的示例和边界情况：

```kotlin
class HomeViewModelTest {
    @Test
    fun `initial state should be loading false`() {
        val viewModel = HomeViewModel(mockRepository)
        assertEquals(false, viewModel.uiState.value.isLoading)
    }
    
    @Test
    fun `refresh action should set loading to true`() {
        val viewModel = HomeViewModel(mockRepository)
        viewModel.onAction(HomeAction.Refresh)
        assertEquals(true, viewModel.uiState.value.isLoading)
    }
}
```

### 属性测试

属性测试用于验证通用属性，每个属性测试至少运行 100 次迭代：

```kotlin
class SerializationPropertyTest : StringSpec({
    // Feature: android-learning-path, Property 5: 序列化/反序列化正确性
    "serialization round trip should preserve data" {
        checkAll(100, Arb.videoItem()) { item ->
            val json = Json.encodeToString(item)
            val decoded = Json.decodeFromString<VideoItem>(json)
            decoded shouldBe item
        }
    }
    
    // Feature: android-learning-path, Property 7: 数据存储一致性
    "datastore write then read should return same value" {
        checkAll(100, Arb.string()) { value ->
            dataStore.edit { it[KEY] = value }
            val read = dataStore.data.first()[KEY]
            read shouldBe value
        }
    }
})
```

### UI 测试

```kotlin
class HomeScreenTest {
    @get:Rule
    val composeTestRule = createComposeRule()
    
    @Test
    fun homeScreen_displaysVideoList() {
        composeTestRule.setContent {
            HomeScreen(viewModel = mockViewModel)
        }
        
        composeTestRule.onNodeWithTag("video_list")
            .assertIsDisplayed()
    }
    
    @Test
    fun homeScreen_clickCard_navigatesToDetail() {
        // ...
    }
}
```

### 测试覆盖要求

| 测试类型 | 覆盖目标 | 最小迭代次数 |
|---------|---------|-------------|
| 单元测试 | 边界情况、错误处理 | N/A |
| 属性测试 | 通用属性验证 | 100 |
| UI 测试 | 用户交互流程 | N/A |
| 集成测试 | 端到端流程 | N/A |

### 测试文件组织

```
app/src/test/java/com/example/rplay/
├── viewmodel/
│   ├── HomeViewModelTest.kt
│   └── DetailViewModelTest.kt
├── repository/
│   └── HomeRepositoryTest.kt
├── property/
│   ├── SerializationPropertyTest.kt
│   ├── NavigationPropertyTest.kt
│   └── DataStorePropertyTest.kt
└── util/
    └── Arbitraries.kt  # 属性测试的数据生成器

app/src/androidTest/java/com/example/rplay/
├── ui/
│   ├── HomeScreenTest.kt
│   └── NavigationTest.kt
└── integration/
    └── AppFlowTest.kt
```
