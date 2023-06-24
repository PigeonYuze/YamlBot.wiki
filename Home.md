# YamlBot

## 前言

本插件是一种基于 配置文件(包括但不限于`yaml`) 对 Bot 进行管理运行的 `mirai-console` 插件

你可以通过 `mirai-console` 下的 `config` 对本插件进行管理

本插件可以支持

- QQ 聊天环境下带有参数的指令(**未接入`mirai-console`的`Command`***)
- QQ 聊天环境下普通的指令(**未接入`mirai-console`的`Command`**)
- 监听事件
- 对 `mirai` 部分原生 API 的支持(如: 群公告 等)

值得注意的是，本插件并不具备逻辑编写和图灵完备，目前暂时也不会打算支持。正如上文所说，本插件立志于让您可通过简单的配置语言编写一个小程序。

## Mirai 使用

| `YamlBot` version   | `mirai` version |
|:-------------------:|:----------------|
|  `1.0.0≤x<1.6.0`    | `2.13.4`        |
|  `1.7.0≤x<2.0.0`    | `2.14.0`        |
|  `2.0.0≤x`*(TODO)*          | `2.15.0-RC`        |

## 运行要求

- `Java` 运行版本 ≥ 11
> 本插件的所有版本都需要 `Java version ≥ 11`
- 支持 [ffmpeg](https://github.com/FFmpeg/FFmpeg) 调用
> 用于语音转换的支持

## 使用方式

打开 [releases](https://github.com/PigeonYuze/YamlBot/releases)

选择最新版本，并找到其中的 `assets`

- 如果你的 `mirai` 版本小于 `2.11.0`， 下载结尾以`mirai.jar`的包(如: `YamlBot-1.14.5.mirai.jar`)
- 如果你的 `mirai` 版本大于 `2.11.0`(**对于大多数用户，请选择此项**), 下载结尾以`mirai2.jar`的包(如: `YamlBot-1.14.5.mirai2.jar`)

随后打开你的 `mcl` 把包丢进去

启动 `mcl`，此时 `YamlBot` 会自动加载默认的配置，你可以通过调节配置以配置您的`Bot`

- 若你的 `YamlBot` 版本小于 `2.0.0` 这些配置通常位于 `/config/com.pigeonyuze.yaml-bot/` 下，内建有指令配置 `CommandReg.yml` 和 监听配置 `EventListener.yml`
- 若你的 `YamlBot` 版本大于等于 `2.0.0` 这些配置通常位于 `/config/com.pigeonyuze.yaml-bot/` 下的指定目录，如指令配置应都位于`/config/com.pigeonyuze.yaml-bot/commands`, 监听配置位于 `/config/com.pigeonyuze.yaml-bot/listeners` 

## 编写配置

你可以参照相关 `wiki` 学习编写，
编写后可以通过`fork`本项目，并发起`pull request` 将您的配置提交到 `./your-config` 下，建议在命名处标注其内容+配置对象(如`hikokoto-Command.yml` 一言配置)

