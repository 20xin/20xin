<img src="images/brain.svg" width="64" height="64" alt="20xinaudio">

# 20xinaudio · 脑放声学实验室

**Windows x64** · [Download the installer](https://github.com/20xin/20xin/releases/latest/download/20xinaudio.exe) · [All releases](https://github.com/20xin/20xin/releases) · [中文说明](README.zh-CN.md) · [Voice commands in 11 languages](VOICE.md)

Listen to local music, separate a mix into up to eight stems and adjust the sound with a short phrase. Try **“Bring the vocals forward”**, switch between A and B, then undo the change if you prefer the original mix.

![Music player and voice tuning controls](images/player.png)

## Get started

1. Download **20xinaudio.exe** from [Releases](https://github.com/20xin/20xin/releases). Choose a language. Setup follows your Windows display language and defaults to English if there is no match.
2. In **Routing**, choose an output. Start with headphones and low volume. Keep microphone inputs away from loudspeakers. Press **F12** in the app to mute and stop.
3. Add a local track in **Player**. Use **Stereo** for playback or an eight-stem mode for individual parts.
4. Type a command and choose **Tune**. For voice input, select a **Command mic** in Routing, click **Speak**, then pause. Review the plan in **Plan** and compare the result. **Direct** bypasses voice tuning and track processing.
5. Change languages with the button to the right of **Support**. Support opens the corresponding website language in your browser.

## Inside the mixer

- Tune each track with 24 bands of dynamic EQ, compression, delay, reverb and spatial controls.
- Combine two vocal microphones with a backing track and adjust pitch correction independently.
- Save a scene or export a new audio file while keeping the original.
- Run speech recognition locally. The installer includes the models.

![Dynamic EQ with independent controls for 24 bands](images/effects.png)

## Installation notes

Windows 10 or 11, 64-bit Intel or AMD. Use .NET Framework 4.8 and the [Microsoft Visual C++ x64 runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). If upgrading from 1.1.9 or earlier, close the app and run the full installer. The application and installer are both named **20xinaudio.exe**. Keep the installer in Downloads, outside the application directory.

For a portable copy, extract the entire Windows x64 ZIP to a new folder before opening the program. The automatic source archives on GitHub contain the public documentation. The desktop application is distributed as compiled software.

The Windows binaries do not have an Authenticode publisher signature. Verify the file against **SHA256SUMS.txt** from the same release before installation. Do not disable Windows security features.

## Privacy and support

Music processing and speech recognition run on this computer. The app contacts the project website for banners and update checks. Sending feedback, usage statistics and fault reports is optional. See [Privacy](PRIVACY.md) and [third-party licenses](LICENSES.md).

[Official website](https://www.2j8.com/en/) · [Support the project](https://www.2j8.com/en/support/) · [Report an issue](https://github.com/20xin/20xin/issues)

Please leave personal file paths, recordings, payment details and private logs out of public issues.
