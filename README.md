# Sakura Pinyin

Windows 和 Android 的中文拼音与日语输入法。支持全拼、简拼、错拼纠正、分段改词、本机学习和罗马字输入。

[官网下载与安装指南](https://niefei.work/sakura-pinyin/) · [备用站](https://anking8704.github.io/LumiCode/sakura-pinyin/) · [本版发布记录](https://github.com/Anking8704/SakuraPinyin/releases/tag/v0.17.0)

## 下载

| 系统 | 标准版 | 离线完整版 |
| --- | --- | --- |
| Windows 11 x64 · 0.17.0 | [ZIP · 129.0 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.17.0/Sakura-Pinyin-0.17.0-Standard-Windows-x64.zip) · [SHA-256](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.17.0/Sakura-Pinyin-0.17.0-Standard-SHA256.txt) | [ZIP · 879.7 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.17.0/Sakura-Pinyin-0.17.0-Windows-x64.zip) · [SHA-256](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.17.0/Sakura-Pinyin-0.17.0-SHA256.txt) |
| Android 8.0+ · 0.17.0 | [APK · 119.8 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.17.0/Sakura-Pinyin-0.17.0-Standard-Android.apk) · [SHA-256](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.17.0/Sakura-Pinyin-0.17.0-Standard-SHA256.txt) | [APK · 954.1 MiB](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.17.0/Sakura-Pinyin-0.17.0-Android.apk) · [SHA-256](https://github.com/Anking8704/SakuraPinyin/releases/download/v0.17.0/Sakura-Pinyin-0.17.0-SHA256.txt) |

两版都能离线打字、学习常用字词和识别英日文。只想打字或已有云翻译密钥，选标准版即可。需要断网翻译时，选内置中、英、日翻译模型的离线完整版。

## 原图翻译

安卓点键盘上的截图键，授权后译图仍在键盘里。轻点对照原文，双指缩放，单指拖动。点「看文字」可复制或插入译文。Windows 按 Ctrl + Alt + Q 框选，滚轮缩放，点按对照。两端都能打开图片，点「保存译图」另存整张 PNG，原图保持不变。识别出的行与译文对不上时，会保留文字，避免盖错位置。

## 检查与安装更新

- Windows 在托盘或「设置 → 常规」，安卓在 Sakura Pinyin 应用中打开「检查更新」。每 24 小时最多自动查一次，可跳过某版或关闭每日检查。检查时会获取官网、备用站或 GitHub 上的公开清单，不发送输入内容或词库。
- 先点「下载新版」，校验完成再点「确认安装」。已下载同版型的新版本时，可点「本机选包」。Windows 选未解压的 ZIP，安卓选 APK。内置更新只接受更高版本。
- 安卓可能要求在系统设置里允许此来源安装应用，也可直接通过系统文件管理器打开官网 APK。Windows 重启托盘前请保存草稿，更新系统引擎时按系统提示确认。
- 保留 [Windows 0.15.1](https://github.com/Anking8704/SakuraPinyin/releases/tag/v0.15.1) 和 [Android 0.16.0](https://github.com/Anking8704/SakuraPinyin/releases/tag/v0.16.0) 的下载和校验清单。安卓通常不能直接覆盖降级，卸载会丢失本机数据，请先备份。

## Windows 0.17.0

- **日语输入**　在「设置 → 常规」或托盘选择「日语」。也可以打开小球，点左瓣，再点花心「日语」。输入 `nihongo`，空格选「日本語」，再按空格换词，回车确认。上下键预览，数字 1 至 5 直接上屏。未选词时，回车保留假名。
- **平假名和片假名**　可以选定一种假名直接输入，也可以用 F6 和 F7 转换当前读音。试试 `sakura` 和 `ko-hi-`。日语输入在本机完成，「中译日」仍是独立的翻译模式。

## 拼音与安卓键盘

- **按拼写记住常用单字**　开启学习后，在普通输入框里用 `w` 选「问」并确认三次，再打 `w` 时「问」会排到前面。`wen` 按自己的使用记录排序。手机和电脑各自保存记忆。
- **网络词和长句**　按 13 类整理了 1,042 个互联网词条，补充全拼和简拼匹配。可以试试 `xhs` 找「小红书」、`yyds` 找「永远的神」。长句能点选一段改词，确认后整句写入。
- **安卓手写**　默认只打字，上滑输入大写、下滑输入标点。点工具栏里的笔形键开始手写，选字后能继续写，点键盘图标返回。
- **安卓日语与共享接口**　长按「中英」，点花心进入日语。支持罗马字转假名及汉字候选，也能直接输入平假名或片假名。AI 对话和云翻译可以共用服务地址与密钥，分别选模型。

## 安装与切换

**安卓**　安装其中一个 APK，打开 Sakura Pinyin，在系统中启用并选择键盘。两个版本共用包名和签名，若无法覆盖安装，请先保留原应用和数据。包含 arm64-v8a、armeabi-v7a 和 x86_64 库，在 Android 15 x86_64 模拟器验证过，ARM 真机体验仍待验证。

**Windows**　保存草稿并退出旧托盘。完整解压 ZIP，打开 `Sakura Pinyin.exe`，点「安装或更新」。已有输入法会一并更新引擎，第一次使用请在「设置 → 系统输入法」注册。按 Windows 提示确认，用 Win + 空格切换。程序安装到 `%LOCALAPPDATA%\Programs\SakuraPinyinDesktop`，登录时从这里启动。安装完成后可移走解压副本。若应用仍在使用旧引擎，请保存工作并重开应用。

更新会保留默认输入法、个人词库和已学记忆。Windows 程序尚无受信任的 Authenticode 签名。遇到设备策略限制，请勿关闭安全设置。

## 安卓键盘 0.17.0

- **升级**　Android 8.0 及以上任选一个 APK。装过官方旧版的用户可直接覆盖安装，保留原有设置和学习记录。
- **日语手写**　长按「中英」，点花心「日语」，点工具栏上的笔形键。五十音表也有同一入口。一次写一个字，点候选后继续写。从假名表进入时，按系统返回可回到刚才的分组和位置。点左下角的键盘图标返回打字。
- **按字形选字**　「混写」识别日文汉字和平、片假名。点「あ」筛选平假名，点「ア」筛选片假名。切换时会用原笔迹重新识别。手写只在本机运行，两版都能离线使用。

- 左右滑动候选栏找字，点右侧箭头展开更多候选。长按第一排输入数字，点「符」找符号和表情。找不到笔形键时，在设置中打开「显示手写键」。
- 轻点「中英」切换英文直输。选「中译英」或「中译日」时，空格选词，句号后可以继续写。手机点「译英」或「译日」，电脑按回车才翻译整句。
- 用「共享接口与模型」配置地址、密钥和模型。可获取模型列表或自行填写。联网查询需要服务与模型支持搜索。点「插入」才将回答或截图译文放入当前输入框。
- 剪贴板可按需开启 24 小时历史，最多 200 条文字在本机加密保存。可单条删除或清空，关闭记录会清空历史。系统限制可能导致部分复制未被记录。

## 隐私与许可

学习和手写识别在本机完成。Android 的应用内试打框不学习，Windows 的系统输入学习需要托盘工具运行。系统标记的密码和禁止个性化的输入框会跳过学习。输入私人内容时可先暂停学习。

翻译和 AI 需按实际需要配置。使用云端功能时，待译文字或提问及近期对话会发给所选服务，可能产生费用。安卓截图授权只取一帧，图片留在手机上。**配置云端密钥并开启「截图后自动云翻译」时，授权截图会向服务商发送整屏识别文字。** 请避开验证码、密码及私人消息。

中文手写模型使用 Make Me a Hanzi 公开笔画数据。独立文件 `assets/ink/sakura.ink` 可依文鼎公众授权书提取和再分发，详见 APK 内的 `assets/licenses/Ink.txt` 和 `ARPHICPL.TXT`。日语转换数据基于 Mozc 的开放词典，许可和修改说明见 Windows 包内的 `licenses/Japanese.txt` 或 APK 内的 `assets/licenses/Japanese.txt`。

日语手写数据基于 [KanjiVG](https://kanjivg.tagaini.net/) 笔画，经筛选、扩增、训练和量化。原始数据由 Ulrich Apel 和 KanjiVG 贡献者提供。独立模型文件 `assets/ink/japanese.ink` 采用 [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)，可从 APK 提取。来源与修改说明见 `assets/licenses/JapaneseInk.txt`。

本仓库只用于发布安装包、校验值和说明。GitHub 自动生成的仓库归档只含说明和公开更新清单。第三方许可随安装包附带，Windows 见「第三方说明.txt」和 licenses，Android 见 APK 内的 assets/licenses。
