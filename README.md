# Sakura Pinyin

适用于 Windows 和 Android 的中文拼音输入法，支持全拼、简拼、分段改词、常见错拼纠正与本机学习。

[官网下载与安装指南](https://niefei.work/sakura-pinyin/) · [备用站](https://anking8704.github.io/LumiCode/sakura-pinyin/)

## 下载

| 版本 | Android 0.12.0 | Windows 0.10.0 x64 | SHA-256 |
| --- | --- | --- | --- |
| 标准版 | [APK · 103.1 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.12.0/Sakura-Pinyin-0.12.0-Standard-Android.apk) | [ZIP · 114.5 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.10.0-standard/Sakura-Pinyin-0.10.0-Standard-Windows-x64.zip) | [校验清单](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.12.0/Sakura-Pinyin-0.12.0-Standard-SHA256.txt) |
| 离线完整版 | [APK · 958.2 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.12.0/Sakura-Pinyin-0.12.0-Android.apk) | [ZIP · 865.5 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.10.0/Sakura-Pinyin-0.10.0-Windows-x64.zip) | [校验清单](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.12.0/Sakura-Pinyin-0.12.0-SHA256.txt) |

两版共用基础词库。拼音、英文直输、个人词库、学习和英日文识图均可离线使用。标准版翻译需要自备云端 API 密钥。离线完整版内置中、英、日翻译模型，可选云翻译。

## 安卓新功能

- **直接手写**　中文或中译模式下，在字母区写一个字，点候选即可。可以撤笔、重写，选完回到字母键盘。识别在本机完成。
- **AI 对话**　点键盘上的「AI」，进入「设置接口与模型」。可选择 OpenAI 兼容的 Chat Completions、Responses 或阿里百炼。填入可信的 HTTPS 服务地址与自己的密钥，点「获取模型」，搜索、手选并保存。服务没有模型列表时可手填模型名。
- **联网查询**　选择支持搜索的接口与模型，在键盘里提问、查看来源和追问。若服务没有提供检索信息，界面会提示「未确认联网」。点「插入」才会写入当前输入框。
- **剪贴板**　点工具栏的剪贴板，第一次可开启 24 小时记录。最多 200 条文字在本机加密保存，点记录粘贴。可单条删除或清空，关闭后会清空历史。系统限制可能导致部分复制未被记录。过期记录不可再用，设备休眠可能延后文件清理。

## 安卓键盘

- 左右滑动候选栏选字，点右侧箭头查看更多候选，上下滑动选词。
- 字母键短上滑输入大写，短下滑输入键面标点。长按第一排输入数字，点「符」输入中文、英文、数学符号、单位或表情。
- 轻点「中英」快速切换直输，长按可选中文、英文、中译英或中译日。翻译模式下空格选词，句号后可以继续写，点「译英」或「译日」才翻译整句。
- 点截图键或右侧花瓣并授权，默认识别当前一屏。长译文在键盘内滑动阅读，点「插入」才会写入原输入框。

## 安装与切换

**Android 8.0 及以上**　选择一个 APK，安装后打开 Sakura Pinyin，在系统中启用键盘，再回到应用选择 Sakura Pinyin。两个版本使用相同包名和签名，可尝试覆盖安装，不能同时安装。请保留系统原有键盘备用。包含 arm64-v8a、armeabi-v7a 和 x86_64 库。已在 Android 15 x86_64 模拟器验证，ARM 真机兼容性待验证。

**Windows 11 x64**　将 ZIP 完整解压至新文件夹，保留 mt 目录。运行 Sakura Pinyin.exe 后可在「设置 → 试打」体验。需要在其他程序输入时，在「系统输入法」安装或更新。Windows 版本仍为 0.10.0，已装该引擎的用户无需更新。两个版本分开解压，保存草稿并退出当前托盘工具后再切换。输入空闲时轻按 Shift 切换中英。Windows 版尚未使用受信任的代码签名证书签名。

## 隐私和许可

AI 与翻译分开配置，两个版本的 AI 都需自行提供密钥。获取列表不会发送聊天内容。点提问会把当前问题和最近最多 6 轮对话发送到所选服务，联网查询可能还会使用搜索服务并计费。退出对话会清除本次本机记录。AI 不会自动获取其他应用的聊天内容或剪贴历史。

手写模型基于 Make Me a Hanzi 的公开笔画数据制作。独立文件 assets/ink/sakura.ink 可按文鼎公众授权书提取和再分发，详见 APK 中 assets/licenses/Ink.txt 和 ARPHICPL.TXT。

拼音、学习及截图识别在本机处理。云翻译需要自行配置，服务商可能按量收费。手机截图每次授权只取一帧，图片留在本机。**已配置云端密钥且开启「截图后自动云翻译」时，授权截图即会将整屏识别出的文字发送给所选服务商。** 此选项默认开启，可在设置中关闭。请避开密码、验证码和其他敏感信息。

本仓库仅用于发布安装文件和说明。GitHub 自动生成的仓库归档只含说明。第三方许可与署名随安装包附带，Windows 见「第三方说明.txt」和 licenses，Android 见 APK 内的 assets/licenses。
