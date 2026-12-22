[English](../README.md) · **简体中文**

# AskGPT — Zotero AI 文献阅读助手

[![Zotero](https://img.shields.io/badge/Zotero-Desktop-blue?style=flat-square&logo=zotero&logoColor=CC2936)](https://www.zotero.org)
[![License](https://img.shields.io/badge/License-AGPL--3.0-green.svg?style=flat-square)](../LICENSE)
[![Release](images/release.svg)](https://github.com/Marco0431/askgpt-zotero/releases/latest)
[![Zotero Plugins 评级](https://zoteroplugins.org/badge/askgpt-zotero.svg)](https://zoteroplugins.org/p/askgpt-zotero)
[![Zotero 中文社区 · 已收录](https://zotero-chinese.com/badges/listed.svg)](https://zotero-chinese.com/plugins/#search=AskGPT)

在 Zotero 里选中一段论文，按 **Ctrl+K**（Mac 用 **Cmd+K**），就能对照原文提问。

[下载 askgpt.xpi](https://github.com/Marco0431/askgpt-zotero/releases/latest/download/askgpt.xpi)（适用于 Zotero 7–11） · [快速开始](#快速开始) · [使用手册](guide.zh-CN.md)

## 界面预览

![用示例论文演示图表提问、模型设置和回答排版](images/askgpt-tour.gif)

## 快速开始

1. 在 Zotero 打开**工具 → 插件**，点齿轮菜单，选择从文件安装。选中下载的 XPI，然后重启。
2. 打开论文，按 **Ctrl+K**（Mac 用 **Cmd+K**）进入面板，在**设置**里填入 API 地址和密钥。点**获取模型**，选好模型后点**测试连接 → 保存并返回**。
3. 选中一段原文，试着问：“作者这一步推理依赖什么假设？”

<img src="images/askgpt-model-zh.png" width="550" alt="获取模型后，列表中出现了两个示例模型，选中的 ID 会填入模型栏。" />

你配置的服务商会收到问题、论文上下文、对话历史和你发送的图片。[数据与费用](guide.zh-CN.md#数据与费用)

## 对着论文里的图提问

选一个支持图片的模型，把图粘进提问框，问一句：“这两条曲线从哪里开始拉开差距？”

<img src="images/askgpt-chat-zh.jpg" width="620" alt="示例中附上了一张折线图，回答比较了两条曲线，也指出图中缺少误差带。" />

## 把看懂的内容留在文献旁

想留下这条解释时，点**存为笔记**。下图右边就是这组问答生成的笔记预览。

![左侧是 AskGPT 的存为笔记按钮，右侧预览了用示例回答生成的文献笔记](images/askgpt-note-zh.png)

[联网搜索](guide.zh-CN.md#联网搜索) · [常见问题](guide.zh-CN.md#常见问题) · [反馈问题](https://github.com/Marco0431/askgpt-zotero/issues/new/choose)
