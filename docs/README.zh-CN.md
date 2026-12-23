# 脑放声学实验室 · 20xinaudio

[下载 Windows 安装包](https://github.com/20xin/20xin/releases/latest/download/20xinaudio.exe)　·　[全部版本](https://github.com/20xin/20xin/releases)　·　[语音指令](VOICE.md)　·　[English](README.md)

![音乐播放与一句话调音](images/player-zh.png)

## 从播放一首歌开始

1. 下载 **20xinaudio.exe**，从下载目录运行安装程序。默认选择 Windows 显示语言，未匹配时默认英文。中文界面保留“脑放声学实验室”名称。
2. 在“音频路由”里选择监听输出。先调低耳放音量，避免把麦克风对准音箱。软件内按 **F12** 可以立即静音并停止。
3. 在“音乐播放”中添加本地歌曲。选择立体声或八轨处理路径，直出模式会跳过调音。
4. 输入“低频收紧一些”或“人声靠前一点”。使用语音时，先在“音频路由”里选择指令麦，再点击“说话”。查看调音方案，用 A/B 对比效果。
5. 右上角“乞讨”后面的语言按钮可以随时切换界面。“乞讨”打开对应语言的官网支持页，打赏完全自愿。

## 安装和升级

支持 Windows 10 和 11 x64，使用 .NET Framework 4.8 和 [Microsoft Visual C++ x64 运行库](https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist)。从 1.1.9 或更早版本升级，请退出旧程序并使用完整安装包。原有的本地播放列表与调音设置会保留。

安装包和安装后的主程序都叫 **20xinaudio.exe**，请将下载的安装文件放在安装目录之外。免安装版请完整解压到新文件夹后再运行。GitHub 自动生成的源码归档只含公开说明资料。

安装程序尚无 Windows Authenticode 发布者签名。可用 PowerShell 运行 `Get-FileHash .\20xinaudio.exe -Algorithm SHA256`，核对同一发行版中的 SHA256SUMS.txt。请保留系统安全防护。

[官网](https://www.2j8.com/)　·　[隐私说明](PRIVACY.md)　·　[第三方许可](LICENSES.md)　·　[反馈问题](https://github.com/20xin/20xin/issues)
