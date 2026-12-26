# Playback, voice and data choices

20xinaudio 1.1.18 processes music and command audio on your device. It estimates tempo, meter, key, chords and melodies and selected parts locally. The player decodes the track and selects the lead vocal or instrument locally. The score and A-B loop points stay in memory and are never sent to the website. Your music folders, playlists and settings stay on your Windows account. The command mic is active only after you select Speak. The app processes a short clip in memory, up to 18 seconds. It does not save a recording or send the command audio to a speech service. The text field may retain the most recent command locally. The optional custom model integration sends text, parameters and track features to a service on this computer.

The app checks for updates at launch and periodically while running. It requests a signed update list from www.20xin.com over HTTPS and includes the app version in the request. You choose whether to download and install an update. A local version marker keeps the release notes from appearing on every launch. The app also retrieves banners from the website. Opening the website, support page or a partner link launches a browser. Links to GitHub or payment providers are subject to their own privacy policies.

- **Install only** keeps usage statistics and fault reporting off. Local audio checks can run without sharing.
- **Share and install** enables usage statistics and fault reports. Usage statistics include a random installation ID, session ID, version and periodic activity updates. The running app reports activity roughly every 75 seconds when enabled.
- **Fault reports** include incident time, app version, error code and recent numeric audio measurements such as sample rate, buffer load and underruns. The website keeps fault reports for 30 days. Reports do not include music, command audio, song names, paths or device serial numbers. A pending crash report may be sent on the next launch.
- **Update → Diagnostics** lets you change or withdraw each sharing choice separately. Turning off fault reports clears queued reports.
- **Feedback** sends the text you submit, an optional ID, the version and receipt identifiers. Drafts stay local.

GitHub issues are public. Never include private information in an issue.

## 中文说明

音乐、节拍、拍号、调式、和弦、分轨、声部旋律分析与语音调音都在本机处理。扒谱时，播放器在本机解码并判断主唱或主奏乐器的旋律，谱面和 A-B 循环点保存在内存中，不会发送到网站。点击“说话”后才会启用指令麦，单次最长 18 秒。程序不保存或上传语音录音，最近一次文字指令可能保存在本机。可选的本机自训模型只接收文字、参数和音轨特征。

软件每次启动时检查更新，在运行期间定期复查。检查时会通过 HTTPS 向 www.20xin.com 请求带签名的更新清单，请求中包含当前软件版本。是否下载和安装由你决定。软件在本机记录已读的版本号，避免重复弹出本版说明。软件也会联网读取官网横幅。

选择“仅安装”不会授权发送使用统计和故障日志。“同意分享并安装”允许发送随机安装编号、会话编号、版本、运行统计和故障数值摘要。故障摘要在网站保留 30 天。两项授权都可在“更新 → 音频自检”中单独修改或关闭。主动留言时只提交填写的文字、可选 ID、版本和回执所需编号。请勿在公开的 GitHub 问题中贴出私人资料。

## 1.1.18 · Ad views and tuning feedback

A web ad counts once after at least half of it stays visible for a second. Each signed desktop banner counts once per load after one continuous second in the foreground. This separate request carries the campaign revision, placement and counting preference, without a cookie or an installation ID. You can disable it in Update → Diagnostics → Ad view counts.

Daily IP counting requires separate permission. The site uses the connecting address to make a daily keyed token and clears prior days’ tokens on the next statistics request. The statistics database stores no plain IP. A proxy or shared connection affects these figures. Network and CDN providers still process connection data.

Tuning feedback is sent only after you confirm the displayed text. The site receives the phrase, interface language, detected action and channels. Applied parameters are sent only when you approve the result and select the extra option. The private dashboard retains these records for 90 days without installation IDs, user tracks or command recordings.

The included RMVPE model runs locally. A repair download is available from [www.20xin.com](https://www.20xin.com/). The app also downloads signed software updates and ads from this site.

## 1.1.18 · 广告与听感词

网页广告至少一半连续可见一秒、客户端每次加载的已签名广告在前台可见一秒，分别计一次。仅发送广告版本、展示渠道与去重选项，不含 Cookie 或安装编号。可在「更新 → 音频自检 → 广告展示统计」关闭。每日 IP 去重默认关闭，另行同意后以连接地址生成当日标记，下次统计时清理旧日标记，统计库不保存明文 IP。共享网络与代理会影响结果。网络和 CDN 服务仍需处理连接信息。

每次分享听感词前可审核文字。官网接收短语、语言、识别动作和目标通道。只有认可调音结果并勾选附加选项时才分享已应用的参数变化。私有后台保留 90 天，不包含安装编号、乐曲或指令录音。增强人声模型随软件安装，歌曲在本机分析。
