# <img src="images/brain.svg" width="34" height="34" alt=""> 20xinaudio

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md)

**Better sound from budget headphones and speakers**

20xinaudio is a free Windows music player and real-time mixer. Adjust the sound of your headphones, desktop speakers or hi-fi system. Reduce bass boom, bring out vocals, soften harsh treble and improve stereo focus. Mixing engineers can isolate vocals and instruments from a stereo mix, process each stem independently and export a new master.

**24-band dynamic EQ · 5 independent delays · 29 mixer channels · 80 effects presets**

Windows 10 / 11 x64 · [Download EXE](https://github.com/20xin/20xin/releases/download/v1.1.18/20xinaudio_setup_Windows_1.1.18.exe) · [Portable ZIP](https://github.com/20xin/20xin/releases/download/v1.1.18/20xinaudio_1.1.18_Windows_x64.zip) · [Releases](https://github.com/20xin/20xin/releases/latest) · [Website](https://www.20xin.com/en/)

## 1.1.18 · Playback tuned to your device

Open Audio quality in Monitor. Shared mode follows Windows. Exclusive auto mode prefers the source rate and the best supported precision. Turn down your amp first and compare Direct and the processed mix at matched levels.

Save filters, H2 and H3 harmonics, headroom, balance and polarity per device. Harmonics start off. These settings affect monitoring only. Use the vendor’s panel for internal DAC settings.

[Audio quality](images/dac.png) · [Interface style](images/styles.png) · [Get started](images/guide.png)

Route up to four input pairs and four output pairs. Choose system defaults or add a virtual cable’s playback end and use its recording end as the streaming mic. Duplicate channels and loopback conflicts are checked.

Use system defaults or multiple inputs and outputs. Loopback conflicts are blocked. Open UI for six styles and the quick guide.

Upgrade to the 1.1.18 updater with the installer or offline update ZIP. It supports large files, resumable transfers and verification.

### Loop the beats you want to practise

Press A where the passage starts and B where it ends. Playback returns to A and repeats the selection. The waveform and score highlight the same range.

Drag across the full score or choose Select loop and click the first and last beats. Both beats are included.

The player and score share A and B. Change notation, speed or direction without losing the loop. Turning the loop off keeps both points. Clear them or switch tracks to remove the selection.

Start a track and listen while your PC works out the beat, chords and melody. Read numbered or staff notation on the left and browse your playlist on the right.

**60%–200%** · Click the score to open it. Zoom with the wheel or +/−, click a beat to jump there, and press Esc to return.

Press Ctrl+F to find titles, filenames or pinyin initials. Drag the list bar to jump. Choose 0.3× to 3.0× from the speed menu and seek on the bottom waveform.

- Optional vocal model in full score. See pitch and corrections while singing. Stems keep their order. Search the playlist or seek on the bottom waveform.
- Each beat gets a cell. A chord held for four beats appears four times. Red marks the current beat and the line tracks its progress. Green marks the next change. The countdown in seconds follows the playback speed and direction.
- The player estimates BPM, meter, key and chords on your device. Click the meter before the key to regroup beats or mark the current beat as the start of a bar. Corrections apply to this track for the session. Rubato and dense arrangements can affect accuracy. Rests and uncertain beats stay blank.
- **Update notifications.** The app checks for updates at every launch and prompts you before installation. Release notes open once after each update in your chosen interface language, with 11 languages supported. Revisit them under **Update → What’s new**. Release notes now use closer paragraph spacing and adapt to the length of each translation.

![Numbered melody, chords and waveform in the player](images/player.png)

![Full score](images/score.png)

In full score, use Solo recording for a single instrument or choose a lead or stem for ensembles. The enhanced vocal model is included. Songs stay on your computer. The lead line in dense ensembles, rests and fast slides can still be wrong. Use the score for practice and compare with the recording.

## Headphone and speaker tuning

| What you hear | What you can adjust |
| --- | --- |
| **Bass sounds thin** | Add weight with a low shelf. Use parametric EQ to balance kick and bass. |
| **Bass booms or lingers** | Cut a resonant band with parametric EQ. Use dynamic EQ or low-band compression to control peaks on louder passages. |
| **Vocals sound muffled** | Reduce low-mid buildup and adjust vocal presence. With separation enabled, change the lead vocal independently. |
| **Sharp consonants or cymbals** | Use the de-esser on the vocal or dynamic EQ on the treble. Set the threshold and maximum cut to preserve detail in quieter passages. |
| **Headphones sound too wide** | Adjust crossfeed, stereo width and image size to stabilize the center. |
| **Speakers sound off-center** | Adjust left and right delay for your listening position. Set separate delays for bass, mids and treble. Use mono bass to center the low end. |

Save a separate tuning scene for each pair of headphones or speakers. Copy A to B and compare the same passage at similar loudness. The software adjusts the playback signal. Results depend on the drivers, fit, speaker placement and room.

## Professional mixing and mastering

**29 independent processing chains** cover 24 music channels, 2 microphone inputs, a backing bus, a vocal bus and the master. Separate a stereo file into up to 24 estimated stems. Solo each part to check for bleed, assign its role and lock channels you want to preserve during automatic mixing.

Watch input pitch, deviation and correction while singing. Stems keep a fixed order. Adjust an instrument, a numbered channel or the whole stereo image. A review file restores only applied settings.

HTDemucs first separates vocals, drums, bass, guitar, piano and other sounds. YAMNet helps identify instruments for further separation using audio features. The mixer has 24 slots. Uncertain sounds stay in Other.

![Mixer](images/mixer.png) · [AI separation](images/route.png)

| Section | Controls and ranges |
| --- | --- |
| **Mixer** | 321 settings per chain × 29 + 16 global controls = **9,325 values per scene**. Fader −48 to +12 dB, input trim ±18 dB. |
| **Dynamic EQ** | **24 bands per chain**. 24 Hz–20 kHz, Q 0.2–14, gain ±15 dB in 0.1 dB steps, dynamic range ±12 dB. |
| **EQ routing** | Stereo, Mid, Side, left or right. 8 detector sources. Attack 0.2–160 ms, release 10–1,800 ms. |
| **Compression** | Ratio 1:1–20:1, attack 0.1–250 ms, release 8–2,400 ms. Sidechain, parallel mix, gate and transient shaping. |
| **Multiband** | 3 independent compressors. Crossovers at 45–650 Hz and 900 Hz–14.5 kHz. Ratio up to 12:1 per band. |
| **De-essing** | 2.5–14 kHz, up to 18 dB of reduction. Solo the detection band. |
| **Stereo image** | Width 0–200%, crossfeed 0–80%, mono bass 0–450 Hz, rotation ±45°. |
| **Time alignment** | 5 delay controls for low, mid, high, left and right. Each spans **0–40 ms in 0.05 ms steps**. |
| **Reverb and echo** | Pre-delay 0–160 ms, RT60 setting 0.15–9 s, echo 10–1,500 ms. |
| **Dual microphones** | 16 vocal tones. Independent pitch correction 0–100%, shift ±5 semitones, fine tuning ±50 cents. Frequency-selective backing ducking. |
| **Limiter** | Ceiling −18 to 0 dB, release 10–1,000 ms. |
| **Mix styles** | 26 styles and 80 effects presets. Switching styles replaces the last automatic mix and retains manual adjustments. |
| **Audio I/O** | Route up to four input pairs and four output pairs. Choose system defaults or add a virtual cable’s playback end and use its recording end as the streaming mic. Duplicate channels and loopback conflicts are checked. WASAPI · 32–384 kHz |
| **Export** | 24-bit PCM WAV, 32-bit float WAV, 24-bit FLAC, ALAC, MP3 320 kbps, AAC 256 kbps or Opus 192 kbps. Render a new file without overwriting the original. |

[Mixer](images/mixer.png) · [Dynamic EQ](images/dynamic-eq.png) · [Tuning plan](images/plan.png) · [Dual microphones](images/vocals.png)

## Offline voice and text control

Select a command microphone or type a request. The tuning plan shows the target, original value, new value and reason. Review changes, undo them or compare A/B.

`more bass` · `widen the soundstage` · `bring the vocals forward`

11 interface languages and 10 speech languages. Both Chinese interfaces use Mandarin. Speech recognition runs locally with the included models. [Voice commands](VOICE.md)

<details>
<summary><strong>Installation and privacy</strong></summary>

Windows 10 / 11 x64, .NET Framework 4.8 and the Microsoft Visual C++ x64 runtime. Setup follows the system display language and falls back to English.

20xinaudio 1.1.18 includes the new updater and enhanced vocal model. For 1.1.10 through 1.1.17, run the full installer or extract the entire update ZIP outside the app folder. Close the old app, run updata/update.exe from the extracted folder and select the installed 20xinaudio.exe. Settings and playlists are kept. For 1.1.9 and earlier use the full installer.

20xinaudio_setup_Windows_1.1.18.exe · [ZIP · 1.1.10–1.1.17 → 1.1.18](https://www.20xin.com/down/20xinaudio_1.1.18_update.zip)

The installer has no Windows Authenticode signature. Compare its SHA-256 with [SHA256SUMS.txt](https://github.com/20xin/20xin/releases/download/v1.1.18/SHA256SUMS.txt). The app checks for updates and banners online. Usage statistics and fault reports are optional.

Usage and fault sharing are optional. Ad views count separately and can be disabled in Diagnostics. IP counting needs separate consent. You review each shared phrase, kept for 90 days without recordings.

</details>

[Runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) · [Privacy](PRIVACY.md) · [Licenses](LICENSES.md) · [Report an issue](https://github.com/20xin/20xin/issues) · [Support](https://www.20xin.com/en/support/)
