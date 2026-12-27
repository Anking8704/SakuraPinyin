# Sakura Pinyin 0.14.0

适用于 Windows 和 Android 的中文拼音输入法。支持全拼、简拼、错拼纠正、分段改词和本机学习。

[官网下载与安装指南](https://niefei.work/sakura-pinyin/) · [备用站](https://anking8704.github.io/LumiCode/sakura-pinyin/) · [本版发布记录](https://github.com/Anking8704/SakuraPinyin/releases/tag/v0.14.0)

## 下载

| 版本 | Android 8.0+ | Windows 11 x64 | SHA-256 |
| --- | --- | --- | --- |
| 标准版 | [APK · 116.6 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.14.0/Sakura-Pinyin-0.14.0-Standard-Android.apk) | [ZIP · 114.6 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.14.0/Sakura-Pinyin-0.14.0-Standard-Windows-x64.zip) | [校验清单](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.14.0/Sakura-Pinyin-0.14.0-Standard-SHA256.txt) |
| 离线完整版 | [APK · 971.7 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.14.0/Sakura-Pinyin-0.14.0-Android.apk) | [ZIP · 865.5 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.14.0/Sakura-Pinyin-0.14.0-Windows-x64.zip) | [校验清单](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.14.0/Sakura-Pinyin-0.14.0-SHA256.txt) |

两版都能离线打字、学习常用字词和识别英日文。只想打字或已有云翻译密钥，选标准版即可。需要断网翻译时，选内置中、英、日翻译模型的离线完整版。

## 试试新版

- **按拼写记住常用单字**　开启学习后，在普通输入框里用 `w` 选「问」并确认三次，再打 `w` 时「问」会排到前面。`wen` 按自己的使用记录排序。手机和电脑各自保存记忆。
- **网络词和长句**　按 13 类整理了 1,042 个互联网词条，补充全拼和简拼匹配。可以试试 `xhs` 找「小红书」、`yyds` 找「永远的神」。长句能点选一段改词，确认后整句写入。
- **安卓手写**　默认只打字，上滑输入大写、下滑输入标点。点工具栏里的笔形键开始手写，选字后能继续写，点键盘图标返回。
- **安卓日语与共享接口**　长按「中英」，点花心进入日语。支持罗马字转假名及汉字候选，也能直接输入平假名或片假名。AI 对话和云翻译可以共用服务地址与密钥，分别选模型。

## 安装与切换

**安卓**　安装其中一个 APK，打开 Sakura Pinyin，在系统中启用并选择键盘。两个版本共用包名和签名，若无法覆盖安装，请先保留原应用和数据。包含 arm64-v8a、armeabi-v7a 和 x86_64 库，在 Android 15 x86_64 模拟器验证过，ARM 真机体验仍待验证。

**Windows**　保存草稿并退出旧托盘工具，将 ZIP 完整解压到新文件夹，保留 mt 目录。运行 `Sakura Pinyin.exe`，在「设置 → 系统输入法」里安装或更新引擎，按 Windows 提示确认。用 Win + 空格切换输入法，空闲时轻按 Shift 切换中英。已打开的应用如仍在用旧引擎，请保存工作后重新打开。Windows 版尚未使用受信任的代码签名证书签名。

## 安卓键盘

- 左右滑动候选栏找字，点右侧箭头展开更多候选。长按第一排输入数字，点「符」找符号和表情。找不到笔形键时，在设置中打开「显示手写键」。
- 轻点「中英」切换英文直输。选「中译英」或「中译日」时，空格选词，句号后可以继续写。手机点「译英」或「译日」，电脑按回车才翻译整句。
- 用「共享接口与模型」配置地址、密钥和模型。可获取模型列表或自行填写。联网查询需要服务与模型支持搜索。点「插入」才将回答或截图译文放入当前输入框。
- 剪贴板可按需开启 24 小时历史，最多 200 条文字在本机加密保存。可单条删除或清空，关闭记录会清空历史。系统限制可能导致部分复制未被记录。

## 隐私与许可

学习和手写识别在本机完成。Android 的应用内试打框不学习，Windows 的系统输入学习需要托盘工具运行。系统标记的密码和禁止个性化的输入框会跳过学习。输入私人内容时可先暂停学习。

翻译和 AI 需按实际需要配置。使用云端功能时，待译文字或提问及近期对话会发给所选服务，可能产生费用。安卓截图授权只取一帧，图片留在手机上。**配置云端密钥并开启「截图后自动云翻译」时，授权截图会向服务商发送整屏识别文字。** 请避开验证码、密码及私人消息。

手写模型使用 Make Me a Hanzi 公开笔画数据。独立文件 `assets/ink/sakura.ink` 可依文鼎公众授权书提取和再分发，详见 APK 内的 `assets/licenses/Ink.txt` 和 `ARPHICPL.TXT`。日语转换数据基于 Mozc 的开放词典，许可和修改说明见 `assets/licenses/Japanese.txt`。

本仓库只用于发布安装包、校验值和说明。GitHub 自动生成的仓库归档只含说明。第三方许可随安装包附带，Windows 见「第三方说明.txt」和 licenses，Android 见 APK 内的 assets/licenses。
