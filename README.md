[简体中文](docs/zh-CN.md) · **English**

# AskGPT — AI Paper Reader for Zotero

[![License](https://img.shields.io/badge/License-AGPL--3.0-green.svg?style=flat-square)](LICENSE)
[![Release](docs/images/release.svg)](https://github.com/Marco0431/askgpt-zotero/releases/latest)
[![Zotero Plugins grade](https://zoteroplugins.org/badge/askgpt-zotero.svg)](https://zoteroplugins.org/p/askgpt-zotero)
[![Listed in the Zotero Chinese Community plugin store](https://zotero-chinese.com/badges/listed.svg)](https://zotero-chinese.com/plugins/#search=AskGPT)

Select a passage in Zotero, press **Ctrl+K** (**Cmd+K** on Mac), and ask a question with the paper still in view.

[Download askgpt.xpi](https://github.com/Marco0431/askgpt-zotero/releases/latest/download/askgpt.xpi) for Zotero 7–11 · [Install and try](#install-and-try) · [User guide](docs/guide.md)

## Interface preview

![Demo of a figure question, model settings, and a formatted answer using sample paper content](docs/images/askgpt-tour.gif)

## Install and try

1. In Zotero, open **Tools → Plugins → ⚙ → Install Plugin From File…**. Select the downloaded XPI and restart.
2. Open a paper, press **Ctrl+K** (**Cmd+K** on Mac), and open **Settings**. Enter the API URL and key, click **Fetch models**, and pick one. Click **Test connection**, then **Save and return**.
3. Select a passage and ask, “Which assumption does this argument depend on?”

<img src="docs/images/askgpt-model.png" width="550" alt="Fetch models has returned two example models. The selected ID appears in the Model field." />

Your provider receives the question, paper context, conversation history and any images you send. [Data and costs](docs/guide.md#data-and-costs)

## Ask about a figure

Paste a figure into the question box with an image-capable model selected. Try “Where do these curves diverge?”

<img src="docs/images/askgpt-chat.jpg" width="620" alt="Sample question with a plot attached. The answer compares the curves and points out the missing error bands." />

## Keep an answer with the paper

Click **Save note** to keep the latest answer. Here’s how the question and answer appear in the note.

![The Save note button highlighted in AskGPT beside a preview of the note generated from the sample answer](docs/images/askgpt-note.png)

[Web search](docs/guide.md#web-search) · [Troubleshooting](docs/guide.md#troubleshooting) · [Report an issue](https://github.com/Marco0431/askgpt-zotero/issues/new/choose)
