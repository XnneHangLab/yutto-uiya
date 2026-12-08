# 📝 更新日志

各版本的下载地址见 [GitHub Releases](https://github.com/XnneHangLab/yutto-uiya/releases)。

## v2.3.5（2026-12-08）

**合集与番剧分组、H.265 和独立字幕／弹幕下载**

- 自动检测 BV / AV 播放地址所属合集并列出全部成员。检测失败时提示并继续解析当前投稿（[#112](https://github.com/XnneHangLab/yutto-uiya/pull/112)、[#113](https://github.com/XnneHangLab/yutto-uiya/pull/113)）；
- 多 P 投稿按 BV 独立分组，同名投稿分别显示。支持整组或逐分 P 勾选，点击「下载所选」才会开始下载（[#113](https://github.com/XnneHangLab/yutto-uiya/pull/113)）；
- 新增 H.265（HEVC）编码选项，默认仍为 H.264（[#114](https://github.com/XnneHangLab/yutto-uiya/pull/114)）；
- 番剧解析结果分为「正片」和「附加内容」，附加内容默认不勾选（[#115](https://github.com/XnneHangLab/yutto-uiya/pull/115)）；
- 修复仅选择字幕或弹幕时无法下载的问题（[#116](https://github.com/XnneHangLab/yutto-uiya/pull/116)）；
- 内核升级至 uiya-yutto 0.3.5。BV 批量请求只处理当前投稿的分 P，应用使用明确的合集入口解析整个合集（[#112](https://github.com/XnneHangLab/yutto-uiya/pull/112)）。

## v2.3.3（2026-11-01）

**修复多 P 下载覆盖，支持播放地址展开合集**

- 修复多 P 视频列表显示正确但下载仍使用同一文件名的问题，下载时按分 P 名称保存（[#109](https://github.com/XnneHangLab/yutto-uiya/pull/109)）；
- 内核升级至 uiya-yutto 0.3.4，同步上游更新（[#110](https://github.com/XnneHangLab/yutto-uiya/pull/110)）；
- 支持直接从合集成员的 BV 播放地址解析所属合集，并展开成员视频内的各个分 P；没有合集信息的多 P 投稿继续按当前 BV 解析；
- 更新合集解析排查说明，补充内核升级、重启 server 和合集入口排查步骤。

## v2.3.2（2026-10-17）

::: danger 多 P 下载覆盖风险
此版本仅修复了解析列表的标题显示，下载时仍可能因同名覆盖其他分 P。安装附件已撤下，请升级至 2.3.3，并核对此前下载的多 P 文件数量和内容。
:::

**多 P 标题与编码偏好修复**

- 修复普通多 P、混合列表及同名分组中的分 P 标题显示（[#103](https://github.com/XnneHangLab/yutto-uiya/pull/103)）；
- 视频编码明确提供 H.264（兼容优先）和 AV1（体积优先），不可用时自动回退（[#104](https://github.com/XnneHangLab/yutto-uiya/pull/104)、[#105](https://github.com/XnneHangLab/yutto-uiya/pull/105)）；
- Windows 与 macOS 便携包内置 Python 环境、下载引擎和 FFmpeg（[#100](https://github.com/XnneHangLab/yutto-uiya/pull/100)）。

## v2.3.1（2026-08-19）

**实际资源与番剧详情**

- 新增视频编码偏好：可主动选择 AV1；自动模式继续采用内核的兼容优先与回退策略（[#96](https://github.com/XnneHangLab/yutto-uiya/issues/96)）；
- 下载卡片与控制台显示最终选择的画质、编码、分辨率和转码动作（[#97](https://github.com/XnneHangLab/yutto-uiya/issues/97)）；
- 番剧详情补全发布方、剧情简介、标签、发布时间和分集时长（[#98](https://github.com/XnneHangLab/yutto-uiya/issues/98)）；
- 内核升级至 uiya-yutto 0.3.2，支持结构化的最终媒体选择事件。

## v2.3.0（2026-08-12）

**解析与网络体验修复**

- 恢复 PGC / 番剧分集标题，解析结果不再显示通用视频标题（[#85](https://github.com/XnneHangLab/yutto-uiya/issues/85)）；
- 封面抓取失败时提供更可用的诊断信息（[#87](https://github.com/XnneHangLab/yutto-uiya/issues/87)）；
- 默认使用直连；需要时仍可启用系统或环境代理（[#88](https://github.com/XnneHangLab/yutto-uiya/issues/88)）；
- 内核升级至 uiya-yutto 0.3.0（[#91](https://github.com/XnneHangLab/yutto-uiya/issues/91)）；
- 明确封面与视频、音频同时下载时内嵌，单独下载时另存（[#93](https://github.com/XnneHangLab/yutto-uiya/issues/93)）。

## v2.2.1（2026-07-19）

**FFmpeg 路径修复与内核升级**

- 修复自定义 FFmpeg 路径：环境检查与 serve 现在使用同一个可执行文件，不再依赖文件名必须为 `ffmpeg`（[#77](https://github.com/XnneHangLab/yutto-uiya/issues/77)）；
- 音频-only mp3/flac 转码逻辑下沉到 uiya-yutto 内核的 `resolve_audio_save_codec`，前端不再显式覆盖编码（[#74](https://github.com/XnneHangLab/yutto-uiya/issues/74)）；
- 内核升级至 uiya-yutto 0.2.4；
- 项目以 AGPL-3.0-only 许可证发布。

## v2.2.0（2026-07-18）

**迁移到常驻 yutto server** —— 解析与下载不再逐次启动子进程抓日志，改由一个随应用
自动启停的后台 server 驱动，结构化事件实时回传。

- 收藏夹 / 合集解析大幅提速，列表边解析边逐条平滑出现；
- 下载卡片显示阶段（解析中 / 写入附件 / 下载中 / 后处理中）与实时进度条
  （百分比 · 已下载 / 总量 · 速率），不再需要去控制台看进度；
- 下载队列串行执行，显著降低触发 B 站风控的概率；
- 修复仅音频 MP3 / FLAC 下载在合并阶段必然失败的问题（现在自动转码）；
- 保存设置会自动重启 server，下载目录 / FFmpeg / Python 的修改立即生效；
- 内核升级至 uiya-yutto 0.2.1。

::: warning 升级后需要知道的变化
- **画质菜单**总是显示完整档位（最高 8K），实际画质下载时自动降级，选高了不会失败
  —— 详见 [画质菜单与批量下载画质说明](/troubleshooting/quality-auto-downgrade)；
- **队列串行**是刻意设计（防风控），同一时刻只有一个任务在下载，其余显示「排队中」；
- **正在解析 / 下载时保存设置会中断这些任务**（设置页会先提示）；
- 之前用 MP3 / FLAC 仅音频下载失败过的用户，现在可以再试了；
- **疑难解答**从应用内移到了本文档站点，应用内的入口会直接打开本站。
:::

## v2.1.0（2026-07-11）

**批量解析提速**

- 内核升级至 uiya-yutto 0.1.0，合集 / 收藏夹批量解析并发执行，等待时间大幅缩短；
- 新增「解析并发数」设置项；
- 批量解析时单个视频失败不再中断整体任务；
- VitePress 文档站点上线。

## v2.0.2（2026-07-05）

**下载目录可配置与疑难解答**

- 下载目录可独立配置，不再绑定根目录；
- 应用内疑难解答页面（v2.2.0 起移至本文档站点）；
- 音频格式选择（M4A / MP3 / FLAC / WAV）；
- 非首页懒加载，优化启动速度。

## v2.0.1（2026-04-16）

**资源选择器与多平台构建**

- 下载资源选择器（视频 / 音频 / 封面 / 字幕 / 弹幕）；
- 音频画质选项；
- 平台信息展示与一键 uv sync；
- 多平台 Release 构建流水线。

## v2.0.0（2026-04-12）

**从 Streamlit 迁移至 Tauri**

- 全新 Tauri 2 + React 桌面客户端；
- 全局快捷键呼出窗口；
- 合集 / 收藏夹批量解析与下载；
- 实时控制台日志；
- 扫码登录。
