# UnipusAI-Helper（个人修改版）

<p align="center">
  <b>U 校园 AI 版自动化学习助手 · 油猴脚本个人修改版</b><br/>
  Fork 自 <a href="https://github.com/YSJohnson/UnipusAI-Helper">YSJohnson/UnipusAI-Helper</a>，基于上游 <code>v0.1.7</code> 持续修复与增强
</p>

<p align="center">
  <img alt="Userscript" src="https://img.shields.io/badge/userscript-0.1.36--patched-007AFF">
  <img alt="Base" src="https://img.shields.io/badge/base-v0.1.7-555555">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-AGPL--3.0--or--later-blue.svg"></a>
</p>

> 本仓库为个人维护的修改版分支：保留上游全部源码便于对照，实际安装请使用根目录的 **`unipus-ai-helper.patched.user.js`** 或 Release 附件。
> 原作者：**YSJohnson**；协议：**AGPL-3.0-or-later**。本修改版同样以 AGPL-3.0-or-later 发布。

---

## 一键安装 / 更新

**在线安装（推荐，需先装 Tampermonkey 篡改猴 或 ScriptCat 脚本猫）**

<https://raw.githubusercontent.com/zywwzy1221/UnipusAI-Helper/main/unipus-ai-helper.patched.user.js>

- 打开上面的 Raw 链接，脚本管理器会弹出安装/更新页面。
- 也可在 [Releases](../../releases) 下载 `unipus-ai-helper.patched.user.js` 后拖入脚本管理器。
- 首次使用请在浏览器扩展页为 Tampermonkey 打开 **「允许用户脚本」**（Edge 打开 `edge://extensions/` → 篡改猴 → 详细信息 → 允许用户脚本）。
- 已安装旧版时直接打开在线链接即可覆盖升级：`@name`、`@namespace` 保持不变，可平滑覆盖。

---

## 当前版本：0.1.36-patched

### 0.1.36 更新内容

- **仓库链接指向本 Fork**：工作台「Github 仓库」按钮与头部 `@homepageURL` / `@supportURL` 均指向 `zywwzy1221/UnipusAI-Helper`。
- **同步上游修复**
  - 日志与诊断快照自动脱敏，不再输出 API Key、Secret、Token 等敏感配置。
  - 平台限制提交频率（`600001` / `600002`）时立即停止批量任务、保留勾选并提示稍后继续。
  - 角色扮演题优先点击录音位图标；页面存在可用提交按钮时仍执行整页提交，避免被误判为自提交跳过。
  - 支持 course-v2 限时自主口语题：点击「开始」后等待准备倒计时结束、自动进入录音态再录制。
  - 口语稿禁止复读题目；按录音时长控制稿长；个人陈述题不再把样例音频当作答案；区分朗读/回答意图。

### 历史版本要点

| 版本 | 主要内容 |
| --- | --- |
| 0.1.36 | 链接指向本 Fork；同步上游脱敏/限流/角色扮演/限时口语题/防复读 |
| 0.1.35 | 刷时长融合版精简：移除重复保活、优化 quota 计算与面板渲染、合并入口 |
| 0.1.34 | Tab 顺序调整为：任务 / 刷时长 / 设置 / 日志 |
| 0.1.33 | 融合 `ucloud-timer v14.1.0`，新增工作台「刷时长」Tab |
| 0.1.32 | 口语录音修复：等待真实起录并按页面计时器对齐、开头被吃重放补齐、残留计时守卫、停止只点一次 |
| 0.1.31 | 修复录音题一句误点多次被当成重录 |
| 0.1.30 | 修复 Preview 长视频等待/超时判定与倍速等待 |
| 0.1.29 | 修复翻译题答案带 `<p>` / `<em>` 标签 |
| 0.1.28 | 满分题不再重复点题号读答案 |
| 0.1.27 | 修复统计栏题号误识别、点题号读取答案、AI 多选提示 |
| 0.1.26 | 修复答题小结 `_analysisDoc` 调用错误 |
| 0.1.25 | 题号答案读取与答题小结延迟渲染适配 |

完整差异见 [`patches/`](patches/) 目录与各版本提交记录。

---

## 主要功能

- **悬浮工作台**：任务 / 刷时长 / 设置 / 日志 四个 Tab，按单元章节分组、默认勾选必修未完成、支持断点续跑与一键停止。
- **双代播放器适配**：兼容旧版 `course-v2`（`ucontent.unipus.cn`）与新版 `course-v3`（`ipub.unipus.cn` 跨域 iframe）。
- **官方答案优先 + AI 兜底**：客观题优先读取官方答案（含多选），主观题与未命中题目回落到 OpenAI 兼容大模型；支持目标正确率。
- **音视频与口语**：虚拟麦克风注入、在线 STT/TTS、样音题/录音题/角色扮演/限时自主口语题；修复口语判 0 分与录音计时卡住。
- **刷时长 Tab**：内置自动/学习时长模式，按单元章节分组轮播、仅刷当前单元、断点续挂、温和保活。
- **诊断导出**：日志与页面结构快照一键导出，并自动脱敏密钥。

---

## 仓库结构

```text
unipus-ai-helper.patched.user.js   # 本修改版成品（根目录，保持稳定 Raw 安装链接）
patches/                           # 源码补丁与说明（相对上一版的 unified diff）
├── README.md
└── unipus-fixes-0.1.36.patch

userscript/                        # 上游油猴脚本 TypeScript 源码（参考）
unipus_helper/                     # 上游 Python 桌面版源码
UnipusAI_Helper.py                 # 上游桌面版入口
website/ docs/ scripts/ tests/     # 上游官网、文档、脚本与测试
```

> 根目录其余文件为上游原项目内容（Fork 自带），仅作源码参考与后续同步使用。

---

## 与上游的关系

- 上游主线已更新到 `v0.2.0` 一带（工作台 UI 重构、学习时长模式、AI 意图分类/低分复核等）。本修改版基于 `v0.1.7`，按需挑选修复移植，**不追求与上游文件逐字一致**。
- 有意未合并的上游变更：工作台 UI 重构与压缩、学习时长模式（本版已有「刷时长」Tab）、目录中断误报、取消默认勾选，以及依赖大量流程改造的 AI 意图分类与低分复核重录。
- 上游项目：<https://github.com/YSJohnson/UnipusAI-Helper>（欢迎支持原作者）。

---

## 致谢与许可

- 原作者：**YSJohnson** 及上游贡献者
- 协议：[AGPL-3.0-or-later](LICENSE)（本修改版遵循同一协议，保留原署名）
- 刷时长模块源自 `ucloud-timer v14.1.0` 思路融合

> 仅供学习交流使用，请遵守平台规则与相关法律法规；使用本脚本产生的任何后果由使用者自行承担。
