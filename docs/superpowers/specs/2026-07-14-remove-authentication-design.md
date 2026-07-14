# 去除登录认证功能设计

## 目标

彻底移除项目对 `FuckAD-Author` 子模块的依赖，以及该模块提供的登录、授权校验、退出登录和远程版本检查功能。改造后，LSPosed 模块无需登录即可运行，主界面的激活状态只反映 LibXposed 服务连接状态。

本次改造不改变应用专用 Hook、广告 SDK Hook、自动跳过、Shizuku 或 GKD 选择器功能。

## 非目标

- 不实现新的版本更新检查。
- 不保留可选认证构建模式。
- 不创建本地 `Author` 或 `JwtUtils` 空实现。
- 不主动迁移或清理旧版本留下的认证数据。
- 不改变 Release 签名配置。

## 当前认证链路

认证功能目前分布在三个层面：

1. 构建层：`settings.gradle.kts` 包含 `:FuckAD-Author`，`app` 通过 `implementation(project(":FuckAD-Author"))` 引入它。
2. LSPosed 运行层：`Loader` 被注册为内置 Hooker，在目标应用的 `Activity.onCreate()` 前执行登录与授权检查。
3. 主界面层：`MainActivity` 创建 `Author`，用它执行状态/版本检查，并提供退出登录菜单。

因此，单独删除子模块会导致 Gradle 配置失败和 Kotlin 未解析引用，必须同步移除全部调用链。

## 构建与仓库结构

实施时执行以下结构调整：

- 从 `settings.gradle.kts` 的模块列表中删除 `:FuckAD-Author`。
- 从 `app/build.gradle.kts` 删除 `implementation(project(":FuckAD-Author"))`。
- 从 `.gitmodules` 删除 `FuckAD-Author` 配置。
- 从 Git 索引移除 `FuckAD-Author` submodule gitlink。
- 保留 `gkd` 子模块及 `:gkd-selector` 配置。

完成后，Debug 构建只依赖当前应用模块、`gkd-selector`、LibXposed、DexKit、Shizuku、AndroidX 及现有广告 SDK 编译期依赖。

## LSPosed 运行层设计

`Loader.kt` 的唯一职责是把认证检查注入目标应用，因此直接删除该文件，不保留空实现。

`ModuleMain` 随之调整：

- 删除 `Loader` import。
- 删除只包含 `Loader` 的 `BUILTIN_HOOKERS`。
- Hooker 组合逻辑直接由可选的 `ClickInfo` 和应用专用 Hooker 构成。
- SDK Hooker 的解析、开关检查和安装流程保持不变。

去除 `Loader` 后，目标应用启动时不再 Hook `Activity.onCreate()` 以显示或刷新登录状态。应用专用 Hooker 与 SDK Hooker 仍按原有条件执行。

## 主界面设计

`MainActivity` 不再持有认证对象：

- 删除 `Author` import、字段和初始化。
- 删除所有 `author.check(...)` 调用。
- 删除状态区域触发版本检查的点击监听。
- 删除 `author.logout()` 菜单处理。
- 删除 `onServiceStateChanged()` 中对 `Author` 初始化状态的依赖。

退出登录入口同步删除：

- 从 `menu_main.xml` 删除 `menu_logout` 菜单项。
- 从默认、英文、简体中文和繁体中文字符串资源中删除 `menu_logout`。

状态区域改为纯展示，不响应点击。状态数据流如下：

1. `MainActivity` 启动或收到服务状态变化。
2. 如果 `XposedService` 存在，调用 `updateFrameworkStatus(name, apiLevel)`，显示“已激活”、框架名称和 API 版本。
3. 如果 `XposedService` 不存在，调用 `updateInactiveStatus()`，显示“未激活”并隐藏、清空框架信息。

显式的未激活更新可防止服务断开后界面继续显示过期的框架信息。

## 旧认证数据

旧版本可能在 SharedPreferences 中留下 `email`、`token`、`pubKey`、`name` 和 `id` 等字段。本次不主动删除这些字段，原因是其中部分键名过于通用，自动清理可能误删其他功能数据。

改造后的代码不读取这些字段，也不根据其存在与否改变行为。用户清除应用数据或卸载应用时，系统会自然删除这些残留数据。

## 错误处理

- `XposedService` 不可用属于正常未激活状态，不抛出异常。
- 服务重新连接时刷新为已激活状态。
- 服务断开时恢复未激活状态并清除旧框架信息。
- 不再产生登录失败、Token 失效、设备认证或认证网络请求相关错误。
- `FuckAD-Author` 目录不存在时，Gradle 仍应完成项目配置。

## 验证方案

### 自动验证

在 Windows PowerShell 中执行：

```powershell
.\gradlew.bat :app:testDebugUnitTest
.\gradlew.bat :app:assembleDebug
```

`assembleDebug` 应继续触发现有的 LSPosed APK 元数据校验。

### 静态检查

- Gradle 设置和依赖中不存在 `FuckAD-Author`。
- 源码中不存在 `com.hujiayucc.hook.author`、`Author` 或 `JwtUtils` 引用。
- 资源中不存在退出登录菜单和 `menu_logout` 字符串。
- `gkd-selector`、LibXposed、Shizuku 和现有 Hooker 依赖保持不变。

### 手机端验收

1. 未在 LSPosed 中启用模块时，主界面显示“未激活”。
2. 启用模块并使服务连接后，主界面显示框架名称和 API 版本。
3. 打开模块或被 Hook 应用时不出现登录界面。
4. 应用专用 Hook、广告 SDK Hook 和自动跳过功能仍可使用。
5. 主菜单中不再显示“退出登录”。

## 完成标准

- 不初始化 `FuckAD-Author` 子模块也能通过 Debug 单元测试和 APK 构建。
- APK 保留有效的现代 Xposed 元数据。
- 运行时不存在认证或远程版本检查入口。
- LSPosed 状态展示能够正确响应服务连接和断开。
- Release 签名不属于本次验收范围。
