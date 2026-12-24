# Sakura Pinyin

适用于 Windows 和 Android 的中文拼音输入法。支持全拼、简拼、分段改词、常见错拼纠正与本机学习。

打开樱花菜单的左瓣，可选中文、英文、中译英或中译日。空格选词、标点续写，最后按回车或「译英」「译日」才翻译整句。输入空闲时，电脑轻按 Shift，手机点「中英」，即可在英文直输与上次的中文模式间切换。

- [下载 0.10.0 和 SHA-256 校验文件](https://github.com/Anking8704/SakuraPinyin/releases/tag/v0.10.0)
- [Niefei Works · 使用指南](https://anking8704.github.io/LumiCode/sakura-pinyin/#guide)

## 安装

**Android 8.0 及以上**　安装 APK，打开 Sakura Pinyin，在系统中启用键盘，再回到应用选择 Sakura Pinyin。包含 arm64-v8a、armeabi-v7a 和 x86_64 库。已在 Android 15 x86_64 模拟器验证，ARM 真机兼容性待验证。

**Windows 11 x64**　将 ZIP 完整解压到新文件夹，保留 mt 目录。运行 Sakura Pinyin.exe 后可先在「设置 → 试打」里体验。需要在其他程序里输入时，在「系统输入法」中选择安装或更新。保留系统原有键盘备用，已打开的程序可能要重新启动才能使用新引擎。Windows 版尚未使用受信任的代码签名证书签名。

## 隐私和许可

拼音与学习在本机处理。内置中英日离线翻译模型，截图每次单独操作，识图在本机完成。云翻译默认关闭，启用后主动提交的原文会发送给所选服务商，可能计费。请勿提交密码、验证码或敏感信息。

本仓库用于发布安装文件和说明。各第三方组件的许可与署名随安装包附带，Windows 见「第三方说明.txt」和 licenses，Android 见 APK 内的 assets/licenses。
