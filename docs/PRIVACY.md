# Playback, voice and data choices

20xinaudio 1.1.16 processes music and command audio on your device. It estimates tempo, meter, key, chords and melodies and selected parts locally. The player decodes the track and selects the lead vocal or instrument locally. The score and A-B loop points stay in memory and are never sent to the website. Your music folders, playlists and settings stay on your Windows account. The command mic is active only after you select Speak. The app processes a short clip in memory, up to 18 seconds. It does not save a recording or send the command audio to a speech service. The text field may retain the most recent command locally. The optional custom model integration sends text, parameters and track features to a service on this computer.

The app checks for updates at launch and periodically while running. It requests a signed update list from www.2j8.com over HTTPS and includes the app version in the request. You choose whether to download and install an update. A local version marker keeps the release notes from appearing on every launch. The app also retrieves banners from the website. Opening the website, support page or a partner link launches a browser. Links to GitHub or payment providers are subject to their own privacy policies.

- **Install only** keeps usage statistics and fault reporting off. Local audio checks can run without sharing.
- **Share and install** enables usage statistics and fault reports. Usage statistics include a random installation ID, session ID, version and periodic activity updates. The running app reports activity roughly every 75 seconds when enabled.
- **Fault reports** include incident time, app version, error code and recent numeric audio measurements such as sample rate, buffer load and underruns. The website keeps fault reports for 30 days. Reports do not include music, command audio, song names, paths or device serial numbers. A pending crash report may be sent on the next launch.
- **Update → Diagnostics** lets you change or withdraw each sharing choice separately. Turning off fault reports clears queued reports.
- **Feedback** sends the text you submit, an optional ID, the version and receipt identifiers. Drafts stay local.

GitHub issues are public. Never include private information in an issue.

## 中文说明

音乐、节拍、拍号、调式、和弦、分轨、声部旋律分析与语音调音都在本机处理。扒谱时，播放器在本机解码并判断主唱或主奏乐器的旋律，谱面和 A-B 循环点保存在内存中，不会发送到网站。点击“说话”后才会启用指令麦，单次最长 18 秒。程序不保存或上传语音录音，最近一次文字指令可能保存在本机。可选的本机自训模型只接收文字、参数和音轨特征。

软件每次启动时检查更新，在运行期间定期复查。检查时会通过 HTTPS 向 www.2j8.com 请求带签名的更新清单，请求中包含当前软件版本。是否下载和安装由你决定。软件在本机记录已读的版本号，避免重复弹出本版说明。软件也会联网读取官网横幅。

选择“仅安装”不会授权发送使用统计和故障日志。“同意分享并安装”允许发送随机安装编号、会话编号、版本、运行统计和故障数值摘要。故障摘要在网站保留 30 天。两项授权都可在“更新 → 音频自检”中单独修改或关闭。主动留言时只提交填写的文字、可选 ID、版本和回执所需编号。请勿在公开的 GitHub 问题中贴出私人资料。
