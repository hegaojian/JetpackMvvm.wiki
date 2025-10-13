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
