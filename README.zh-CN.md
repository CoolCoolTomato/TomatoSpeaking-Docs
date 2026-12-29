# Tomato Speaking 番茄口语

[English](README.md)

番茄口语是一款雅思口语练习桌面应用。你可以录下自己的回答，查看转写和纠错，再根据自己的经历生成参考答案。使用应用无需注册账号。

## 下载安装

在 [Tomato Speaking 发布页](https://github.com/CoolCoolTomato/TomatoSpeaking/releases)选择与你电脑匹配的安装包。

| 平台 | 安装包 |
| --- | --- |
| 搭载 Apple 芯片的 Mac | [TomatoSpeaking-0.1.0-macos-arm64.dmg](https://github.com/CoolCoolTomato/TomatoSpeaking/releases/download/v0.1.0/TomatoSpeaking-0.1.0-macos-arm64.dmg) |
| 搭载 Intel 芯片的 Mac | [TomatoSpeaking-0.1.0-macos-x64.dmg](https://github.com/CoolCoolTomato/TomatoSpeaking/releases/download/v0.1.0/TomatoSpeaking-0.1.0-macos-x64.dmg) |
| Windows x64 | [TomatoSpeaking-0.1.0-windows-x64-setup.exe](https://github.com/CoolCoolTomato/TomatoSpeaking/releases/download/v0.1.0/TomatoSpeaking-0.1.0-windows-x64-setup.exe) |

macOS 上打开磁盘映像，将 Tomato Speaking 拖入「应用程序」。Windows 上打开安装包，按提示安装。首批安装包是预览版。macOS 安装包已使用 Developer ID 签名并通过 Apple 公证。Windows 安装包未签名。详情见发布说明。

## 开始练习

1. 打开题库。可以导入内置的 430 道题目，涵盖 Part 1、2、3，也可以手动添加，或用应用中的模板导入 JSON 或 CSV。
2. 进入 **设置 → AI 接口**。简易设置使用你自己的硅基流动 API Key。高级设置可以分别配置转写、纠错和语音合成服务。服务商可能按调用收费。
3. 打开一道题并录音，结束后可以先试听。点击 **分析** 保存本次练习并开始转写和纠错，点击 **取消** 则丢弃暂存录音。
4. 有转写后，点击 **生成新回答** 创建新的参考答案版本。可以回听、跟读，也可以锁定想继续练习的版本。合成语音失败时，可以单独重试语音。

## 数据与隐私

题库、练习记录、参考答案和音频保存在本机。API Key 保存在系统凭据库。使用 AI 功能时，应用会将本次任务所需的录音或文本发送给你配置的服务商。

目标分数用于调整参考答案的措辞。应用提供语法和表达建议，不评估发音，也不提供雅思成绩预测。
