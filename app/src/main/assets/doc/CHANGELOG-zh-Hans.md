******

### 发布历史

******

# v1.0.5

###### 2026/12/03

* `改进` 插件中心中的使用说明重新编写, 分为开始使用, 在脚本中使用, 运行要求与常见问题四部分
* `改进` 指向 autojs6.com 的链接改为 GitHub 上的地址 (该域名将于 2027 年 3 月到期)

# v1.0.4

###### 2026/10/05

* `改进` 应用与插件中心图标采用透明彩色闪电, 保留 SVG 原稿的比例, 留白, 渐变和内部阴影, 并支持通过 Icon Studio 重建和调整
* `改进` 插件中心图标采用统一工作台调整后的尺寸, 位置, 亮暗图稿与圆形底色, 保留可重建原稿和参数
* `改进` Android 系统应用信息图标与图标工作台共用图稿和亮暗底色, 保留插件中心透明图稿及现有启动器选项

# v1.0.3

###### 2026/09/19

* `修复` AGP 9.1 构建时的 SDK XML v4 解析警告, 以及 JVM 单元测试误触发 APK 原生库对齐检查的问题 (共享构建插件 1.8.3)
* `改进` compileSdk/targetSdk 升级至 37 (Android 17)

# v1.0.2

###### 2026/09/13

* `修复` 插件信息中的构建日期受构建环境语言影响, 未统一使用英文格式的问题

# v1.0.1

###### 2026/09/13

* `改进` 构建阶段校验 64 位原生库的 16 KB 内存页对齐及 Manifest 配置, 并输出校验报告
* `改进` 统一宿主激活流程, 插件信息及多语言文档, 并完善签名发布校验

# v1.0.0

###### 2026/09/02

* `提示` 首个版本每次只接收一个不可变 JavaScript 源码快照, 并且有意不提供 AutoJs6 全局对象, Java 桥, 文件系统, 网络, 定时器, 原生扩展或多文件导入
* `功能` 通过 `"quickjs";` 指令或 `*.quickjs.js` 和 `*.quickjs.mjs` 标记选择内嵌的官方 QuickJS 2026-06-04 引擎运行 JavaScript, 不会把执行转发给 Rhino, Node.js 或 Bun
* `功能` 通过版本化 AIDL 契约发现受保护的 runtime service, 使用 ParcelFileDescriptor 传输源码, 并通过 oneway callback 流式返回有界 stdout 和 stderr 事件
* `功能` 支持脚本和单文件 ES module, 包括 BigInt, Unicode, Promise job, module 顶层 await, 错误, 超时, 输出限制, 内存和栈限制, 取消及预热
* `功能` 发布采用相同原生引擎契约的 `arm64-v8a`, `armeabi-v7a`, x86_64, x86 和 universal APK
* `功能` 提供 Wake 激活, 完整 PluginInfo 元数据, 以及 10 种语言的插件中心说明, README 和 changelog
* `改进` 在隔离的 `:quickjs_runtime` 进程中为每个请求创建全新 JSRuntime 和 JSContext, 并且不编译 `quickjs-libc` 及文件系统和网络辅助代码
* `改进` 按归档 URL, 归档 SHA-256, 上游 commit, 单文件大小和单文件 SHA-256 固定逐字节一致的官方源码
* `改进` 以 16 KB 页面对齐构建原生库, 验证 ELF PT_LOAD 与 APK 未压缩数据对齐, 并在报告 `PAGE_SIZE=16384` 的 API 37 x86_64 google_apis_ps16k 模拟器上通过全部 3 组 Binder 与 QuickJS 仪器测试
* `改进` 在真实 Android 9, 12, 13 和 15 arm64 设备上覆盖 runtime 行为, 并提供 JVM 测试, instrumentation 测试, Android Lint, 源码验证和 APK 清单检查
* `依赖` 内嵌采用 MIT 许可证的官方 QuickJS 2026-06-04 源码, 对应 commit [`3d5e064e9dd67c70f7962836505a7fa067bf0a4e`](https://github.com/bellard/quickjs/commit/3d5e064e9dd67c70f7962836505a7fa067bf0a4e)
