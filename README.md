# Riru-CarrotJuicer（中文汉化存档）

> 本仓库是 [CNA-Bld/Riru-CarrotJuicer](https://github.com/CNA-Bld/Riru-CarrotJuicer) 的 fork 汉化存档，保留上游提交历史与署名；上游许可证为 MIT（见 [LICENSE](LICENSE)，Copyright (c) 2020 Rikka，源自 Riru 模板）。Windows 对应实现见 [xf8410/CarrotJuicer](https://github.com/xf8410/CarrotJuicer)（上游同为 CNA-Bld）。
>
> **非官方与风险声明**：本项目与 Cygames 及《赛马娘 Pretty Derby》官方无关，非官方工具。此类涉及客户端内部函数的历史工具可能违反游戏服务条款、触发反作弊或导致账号处罚，也可能因客户端版本更新而失效或造成崩溃。本汉化只做历史资料整理与只读观察、外部模拟方向的研究记录，**不提供安装、注入、绕过反作弊或自动化代玩教程**，不鼓励在正式账号或当前版本上使用；原始英文说明请以上游仓库为准。

## 这是什么（历史用途）

Riru-CarrotJuicer 是 CarrotJuicer 的 Android 实现，也是 2021 年《赛马娘 Pretty Derby》日服早期社区数据提取的源头之一：它以 Riru（Magisk 生态的注入框架）模块形式 hook 客户端 `libnative.so` 中的解密函数，把游戏与服务器之间往来的数据包保存下来，供研究者离线查看。后来许多育成辅助、数据站与模拟器所依赖的「响应包结构」「`race_scenario` 逐帧比赛数据」等认识，都可追溯到这一代工具与 [Hakuraku](https://github.com/sshz-org/hakuraku) 等配套查看工具；Windows 版 README 亦交叉引用本仓为 Android 实现。

它的历史价值主要在数据格式考古，而非现行可用性：上游 README 自述仅支持 Android >= 8.0 与 Android 6，Riru 框架与客户端此后均已迭代多年（我方记录的现行日服 Android 客户端已到 versionName 2.34.0 一代），本存档**未经真机验证**，不应假设仍能工作。

## 上游记录的功能概览

以下为上游 README 与源码结构的历史记载摘要，仅作资料说明：

- **数据包保存**：捕获的数据包保存在游戏数据目录 `/data/data/jp.co.cygames.umamusume/files/CarrotJuicer/`；响应可用 msgpack 工具（如 `msgpack2json`）离线查看，Hakuraku 提供过网页版查看界面。
- **`race_scenario` 字段**：含比赛的数据包里常有一个 base64 编码字段（多名为 `race_scenario`），内含逐帧、逐马的比赛进程信息，是后来赛道模拟研究的重要数据来源；解析细节见 Hakuraku 的 README 与网页工具。
- **请求包格式观察**：`*Q.msgpack` 实际并非纯 msgpack——前 4 字节为小端整数 `offset`（观测值恒为 0xA6=166）；其后 52 字节 `[+0x04, +0x38)` 对同一客户端跨会话不变（未验证是按账号还是按客户端）；再后 114 字节 `[+0x38, +0xB0)` 每次请求不同；剩余部分为标准 msgpack，起始于 `+0xB0`（即 `offset + 4`，与 Windows 版的 `+0xAA` 差 6 字节）。去掉前 170 字节后可用 msgpack 工具查看。

## 源码结构（只读索引）

- `module/src/main/cpp/`：原生源码——`main.cpp`（Riru 模块入口）、`hook.cpp` / `hook.h`（解密函数 hook 与落盘）、`log.h`；hook 框架依赖子模块 Dobby（`module/src/main/cpp/Dobby`，上游 `.gitmodules` 以 SSH 地址引用，本存档未拉取）。
- `template/magisk_module/`：Magisk 模块模板脚本（源自 Rikka 的 Riru 模板）。
- `build.gradle`、`module.gradle` 等：上游以 Android Studio / Gradle 的 `:module:assembleRelease` 任务构建，产物 zip 在 `out` 目录。本汉化存档未本地构建/运行，构建方式仅作历史记载，不作现行指导。

## 汉化说明

- 本次汉化（2026-12-24，xf8410）：仓库中文介绍、本 README 中文详细介绍。术语口径与我方赛马娘项目一致（育成、支援卡、主数据、逐帧 `race_scenario`）。
- 未汉化：源码内字符串与注释、Magisk 模板脚本（多为 API 名、路径、日志标识，改动可能影响解析与对照上游，故保留原文）；LICENSE 按 MIT 要求保留原文。
- 致谢：上游作者 CNA-Bld；上游自述本模块深受 Riru-Il2CppDumper 启发，模板源自 Rikka。
