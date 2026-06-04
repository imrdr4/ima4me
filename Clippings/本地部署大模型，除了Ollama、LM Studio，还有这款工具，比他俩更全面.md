---
title: 本地部署大模型，除了Ollama、LM Studio，还有这款工具，比他俩更全面
source: https://zhuanlan.zhihu.com/p/1966209740628557913
author:
  - "[[是但求其发一个喜欢用云开发工具的程序员]]"
published:
created: 2026-06-03
description: 我试了Ollama、LM Studio，最后才发现“能离线用”的AI是什么样的 过去我们用AI，总是绕不开“云端”。 每次调用模型，都要联网、等待、上传、再下载结果。可真正想在 自己的电脑上部署一个完全离线的大模型， 过…
tags:
  - clippings
  - ollama
---
9 人赞同了该文章

我试了Ollama、 [LM Studio](https://zhida.zhihu.com/search?content_id=265632146&content_type=Article&match_order=1&q=LM+Studio&zhida_source=entity) ，最后才发现“能离线用”的AI是什么样的

---

过去我们用AI，总是绕不开“云端”。  
每次调用模型，都要联网、等待、上传、再下载结果。

![](https://pic2.zhimg.com/v2-686fa0898f35745afd890c3e4924c963_1440w.jpg)

可真正想在 **自己的电脑上** 部署一个 **完全离线** 的大模型，  
过程往往没有想象中那么简单。

---

### 从Ollama到LM Studio，AI本地化任重道远

当我第一次尝试在Windows上部署AI模型时，最先接触到的两个名字，就是 **Ollama** 和 **LM Studio** 。

![](https://pic1.zhimg.com/v2-2ed67f18380ee4697d41f4f35665515e_1440w.jpg)

![](https://pic3.zhimg.com/v2-458fd23f12ded74b8ee0873911ec46b8_1440w.jpg)

它们确实能在本地加载模型，看起来好像就是“离线AI”的雏形。  
但真用起来才发现——

> Ollama更像一个 [命令行工具](https://zhida.zhihu.com/search?content_id=265632146&content_type=Article&match_order=1&q=%E5%91%BD%E4%BB%A4%E8%A1%8C%E5%B7%A5%E5%85%B7&zhida_source=entity) ，模型下载依赖外网，离线时就彻底瘫痪；  
> LM Studio虽然界面友好，但依然要联网认证、更新插件，离线后功能缺一半。

比如你部署ollama以后，需要执行以下命令操作大模型或者是操作ollama服务

```bash
#下载模型
ollama pull gemma3

# 删除模型
ollama rm gemma3

#列出模型
ollama ls

#启动ollama
ollama serve
```

更关键的是，这两款软件都只解决了“模型能跑”的问题，  
却没有把AI作为一个 **完整的本地工具系统** 来做。

换句话说：  
Ollama偏部署，LM Studio偏体验。  
一个“会跑”，一个“好看”，但都不算“能用”。

---

### 真正的离线AI，应该是什么样的？

真正的离线AI，不应该只是一个能跑模型的“容器”。  
它应该能在 **完全本地环境下** 完成从输入、理解、处理到输出的全链路体验——  
哪怕电脑完全断网，也依然能工作。

最近我发现了一款能做到这一点的工具： **[Flowy AIPC](https://zhida.zhihu.com/search?content_id=265632146&content_type=Article&match_order=1&q=Flowy+AIPC&zhida_source=entity)** 。  
从 [FlowyAIPC官网](https://link.zhihu.com/?target=https%3A//www.flowyaipc.com.cn/%3F1027zhihu/) 下载安装包 → 一键安装 → 打开即可使用。

![](https://pic3.zhimg.com/v2-88ffaf0dfb49ff19118b091978433932_1440w.jpg)

FlowyAIPC自动识别设备适配的大模型并支持一键安装

![](https://pic4.zhimg.com/v2-4da6e7af9fa6caef1cb846decebf6885_1440w.jpg)

等待下载完成即可拥有本地大模型

![](https://pica.zhimg.com/v2-9d4c17494f35c279d9bfee0becc81472_1440w.jpg)

你还可以在FlowyAIPC [模型商店](https://zhida.zhihu.com/search?content_id=265632146&content_type=Article&match_order=1&q=%E6%A8%A1%E5%9E%8B%E5%95%86%E5%BA%97&zhida_source=entity) 一键部署自己想要的大模型

![](https://pic2.zhimg.com/v2-4192ff34df34363540ac7a8d01e33db1_1440w.jpg)

![](https://pic1.zhimg.com/v2-0d7cffa3a6255ba1f4fdfaec61ee4e7c_1440w.jpg)

不需要命令行、不需要手动下载模型包，更不用担心联网验证、填写Key等。

> Flowy AIPC可以在完全离线状态下运行，  
> 所有数据、聊天记录、知识库内容都保存在你的本地电脑中。

在联网的情况下，你可以选择云端模型进行提问，选择本地模型也可以打开联网搜索搭配最新信息回答

![](https://pic4.zhimg.com/v2-444a86f6dd8f79084bcbfa4b8cea88fd_1440w.jpg)

你也可以一键开启 [隐私模式](https://zhida.zhihu.com/search?content_id=265632146&content_type=Article&match_order=1&q=%E9%9A%90%E7%A7%81%E6%A8%A1%E5%BC%8F&zhida_source=entity) ，所有操作内容都完全保留在本地，尽情享受数据私有化的安全与私密

![](https://pic3.zhimg.com/v2-9a9bcd6ab77c601cf868fe6bc1741b6a_1440w.jpg)

除了问答和生成，它还能直接应用到具体场景，比如：

**📝 会议纪要:支持会议现场实时录音转文字字幕，并支持实时翻译语言，会后支持一键生成会议总结以及思维导图，自动提炼会议重点，离线使用无需担心会议内容泄露**

**📚 知识库:知识库支持完全离线检索和数据处理，无需担心本地数据上传云端**

![](https://pic4.zhimg.com/v2-ca6cd5834adb701b31c18ceef79817fb_1440w.jpg)

**🧠 思维导图：输入主题想法或者长文，支持一键生成思维导图提炼所有重点信息**

![](https://picx.zhimg.com/v2-44aea936c0a85cf142280c5b553537bf_1440w.jpg)

**📁 文件内容分析与提炼、文本续写、周报生成、翻译等更多技能**

![](https://pica.zhimg.com/v2-eb0b4339a9a583a6b1a3e58553d36d36_1440w.jpg)

这已经不只是一个模型运行环境，更是一个“个人AI工作台”。

---

### 当AI真正属于“你自己”

在经历了几轮尝试之后，我越来越确定——  
**离线AI的意义，在于对本地数据的绝对掌控感。** 当AI不再依赖云端，不再上传任何数据，它才算真正属于“用户自己”。

![](https://pic2.zhimg.com/v2-f7cd98d12da8794d85df1982db6db9fd_1440w.jpg)

Flowy AIPC做到了这一点。它让AI从“服务”变成“工具”，从“云端”回到“桌面”，从“使用者”变成“拥有者”。 这或许才是AI发展的正确道路。

---

👉 快速安装FlowyAIPC： **[www.flowyaipc.com.cn](https://link.zhihu.com/?target=https%3A//www.flowyaipc.com.cn/%3F1027zhihu/)**

还没有人送礼物，鼓励一下作者吧

发布于 2025-10-28 10:03・广东