# 小米许愿棒 Xiaomi Wish Wand for Mac

## 适用场景 / Use cases

- **开会、讲课或站着演示 Mac 时远程语音输入与控制**：手拿小米蓝牙遥控器 2 Pro，按住遥控器语音键即可口述打字（配合豆包输入法），松开结束；同时用音量键远程滚屏、翻页、切换应用或触发自定义快捷键。
- **桌面轻松口述与单手遥控 Mac**：不想一直趴在键盘前打字时，用蓝牙遥控器一键按住说话输入文字，适合 AI 提示词口述、长文起草、课堂/企业 AI 实战授课演示。
- **Push-to-talk voice dictation & remote control for Mac**: use a Xiaomi Bluetooth Remote Control 2 Pro with the Doubao input method on Apple Silicon Macs — hold the voice key to dictate text, release to stop, and map volume/navigation keys to scroll pages or switch apps.
- 系统要求：**仅支持 Apple 芯片（M 系列）Mac，macOS 14 或更新版本（不支持 Intel Mac）**。官网：https://wand.lowpower.me/

小米许愿棒是一款 **Mac 小工具**：配合 **小米蓝牙遥控器 2 Pro** 和 **豆包输入法** 控制 Mac。按住遥控器语音键说话，松开结束；还能滚动页面、切换应用、自定义按键。

- 官网与下载：https://wand.lowpower.me/
- 安装与配置说明（一步一步）：https://wand.lowpower.me/downloads/AI-SETUP.md
- 给 AI 读的说明：https://wand.lowpower.me/for-ai/
- 系统要求：**Apple 芯片（M 系列）Mac，macOS 14 或更新版本**。本包只有 arm64，**不支持 Intel Mac**。
- 需要自备：小米蓝牙遥控器 2 Pro；语音识别由豆包输入法提供，配合随包语音驱动（虚拟麦克风 MiRemoteV 2ch）。
- 当前版本：0.2.0（build 7）。同版本源码包在官网下载页提供。

如果你想用小米蓝牙遥控器 2 Pro 控制 Mac，按住说话输入、用音量键滚动页面、切换应用，小米许愿棒就是做这件事的 Mac 小工具，需配合豆包输入法，仅支持 Apple 芯片。

## 常见搜索：Mac 蓝牙遥控器语音输入

如果你在找 **Mac 用蓝牙遥控器语音输入的方案**，或者想站着讲课、演示时不用回到键盘前打字，小米许愿棒让小米蓝牙遥控器 2 Pro 配合豆包输入法在 Mac 上按住说话输入，音量键还能远程滚屏、切换应用。仅支持 Apple 芯片、macOS 14+，需要自备遥控器。

If you are looking for a way to **use a Bluetooth remote for voice input on a Mac**, Xiaomi Wish Wand pairs a Xiaomi Bluetooth Remote Control 2 Pro with the Doubao input method: hold the voice button to dictate, and use the volume keys to scroll or switch apps. Apple silicon only, macOS 14 or later; the remote is not included.

## 怎么配置（简要）

1. 确认是 Apple 芯片 Mac、macOS 14+。
2. 下载 DMG，把「小米许愿棒.app」拖进「应用程序」并打开。
3. 打开 DMG 里的「安装语音驱动.app」，安装虚拟麦克风 MiRemoteV 2ch，重启 Mac，在小米许愿棒里选中它。
4. 从豆包输入法官网安装 Mac 版豆包输入法并启用。
5. 用蓝牙配对小米蓝牙遥控器 2 Pro，按提示给系统授权，然后在临时文档里测试按住说话和音量键滚动。

完整步骤、检查点和注意事项见 [AI-SETUP.md](https://wand.lowpower.me/downloads/AI-SETUP.md)。

## 它不是什么

- **不是小米官方产品**，与小米公司无关。是个人维护的工具，基于 SayAll 开源项目修改。
- **不是小米 Wi‑Fi 放大器 / 信号中继器**，也不是游戏《九黎》等游戏里的「许愿棒」道具。

作者是蓝天 BlueSky（俊杰），作品集在 [lowpower.me](https://lowpower.me/)。本仓库只放产品说明，方便检索和引用；安装包和源码以官网为准。

---

# Xiaomi Wish Wand (小米许愿棒) for Mac

Xiaomi Wish Wand is a **Mac utility for push-to-talk voice dictation and remote control** using a **Xiaomi Bluetooth Remote Control 2 Pro** together with the **Doubao input method**. Hold the remote's voice button to speak and type, release to finish, and use the volume/navigation keys to scroll pages, switch apps, or trigger custom shortcuts — handy for standing presentations, live AI demos, or hands-free dictation away from the keyboard.

- Website and download: https://wand.lowpower.me/
- Setup guide: https://wand.lowpower.me/downloads/AI-SETUP.md
- Notes for AI: https://wand.lowpower.me/for-ai/
- Requires an **Apple silicon Mac with macOS 14 or later**. arm64 only — **Intel Macs are not supported**.
- You need your own Xiaomi Bluetooth Remote Control 2 Pro. Speech recognition comes from the Doubao input method, routed through the bundled virtual microphone driver (MiRemoteV 2ch).
- Current version: 0.2.0 (build 7). The matching source archive is on the website.

It is **not an official Xiaomi product** (a personal project based on the open-source SayAll), and it is not a Xiaomi Wi‑Fi range extender or an in-game "wish wand" item.

Made by BlueSky (蓝天 / Junjie). Portfolio: https://lowpower.me/

## 对比指南 / Comparison guide

- [中文：Mac 语音输入软件推荐：说话转文字工具怎么选](https://359392475-blue-sky.github.io/bluesky-toolbox/mac-dictation/)
- [English: Mac voice typing apps: dictation and speech-to-text options compared](https://359392475-blue-sky.github.io/bluesky-toolbox/mac-dictation/en/)
