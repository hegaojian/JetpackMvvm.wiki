# 🚀 快速开始（Getting-Started）

本文档将指导你在最短时间内完成 **JetpackMvvm** 的集成、运行与体验。

---

## 1️⃣ 快速集成

### 1.1 添加 JitPack 仓库

在项目根目录 `root build.gradle` 中加入 JitPack 仓库：

```gradle
allprojects {
    repositories {
        google()
        mavenCentral()
        // 添加 JitPack 仓库
        maven { url 'https://jitpack.io' }
    }
}
```
### 1.2 添加依赖

在应用模块 `app/build.gradle` 中添加 JetpackMvvm 依赖：

```gradle
dependencies {
    // JetpackMvvm 核心库
    implementation 'com.github.hegaojian:JetpackMvvm:2.0.0'
}
```
### 1.3 初始化

在你的Application中初始化：

```kotlin
JetpackMvvm.init(this)
```
## 2️⃣ 快速使用示例（以登录为例）

下面演示如何使用 JetpackMvvm 框架快速发起网络请求并处理结果。

### 2.1 Activity 

```kotlin
class LoginActivity : BaseActivity<UserViewModel, ActivityLoginBinding>() {

    override fun initView(savedInstanceState: Bundle?) {

        // 调用 ViewModel 的 login 方法，并观察结果
        mViewModel.login(userName, pwd).obs(this) {
            onSuccess {
                // 请求成功，保存用户信息
                UserManager.saveUser(it)
            }
            onError { //选传
                // 请求失败，该方法可不写，不写则走框架默认错误逻辑
            }
        }
    }
}
```
### ✅ 说明

- `BaseActivity` 已自动绑定 `UserViewModel` 和 `ActivityLoginBinding`  
- `obs(this)` 是框架封装的 LiveData 观察器，自动处理生命周期  
- `onSuccess/onError` 可分别处理成功和失败逻辑

---


### 2.2 ViewModel 

```kotlin
class UserViewModel : BaseViewModel() {

    fun login(username: String, password: String)  = request {
        onRequest {
            UserRepository.login(username, password).await()
        }
        loadingType = LoadingType.LOADING_DIALOG
        loadingMessage = "正在登录中..."
    }
}
```

### ✅ 说明

- `request { }` 内封装了协程请求、异常捕获和 UI 状态管理  
- `loadingType` + `loadingMessage` 可自定义加载样式与类型  
- 支持链式响应观察，Activity 中无需额外 LiveData 绑定
- `onRequest`代码块中默认执行在子线程，耗时操作不影响主线程
