# <img src="images/brain.svg" width="34" height="34" alt=""> 20xinaudio

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md)

**Better sound from budget headphones and speakers**

20xinaudio is a free Windows music player and real-time mixer. Adjust the sound of your headphones, desktop speakers or hi-fi system. Reduce bass boom, bring out vocals, soften harsh treble and improve stereo focus. Mixing engineers can isolate vocals and instruments from a stereo mix, process each stem independently and export a new master.

**24-band dynamic EQ · 5 independent delays · 29 mixer channels · 80 effects presets**

Windows 10 / 11 x64 · [Download EXE](https://github.com/20xin/20xin/releases/download/v1.1.17/20xinaudio_setup_Windows_1.1.17.exe) · [Portable ZIP](https://github.com/20xin/20xin/releases/download/v1.1.17/20xinaudio_1.1.17_Windows_x64.zip) · [Releases](https://github.com/20xin/20xin/releases/latest) · [Website](https://www.2j8.com/en/)

## 1.1.17 · Piano registers and faster playback

Open the part selector to the left of Numbered and choose Piano. The upper and lower rows follow the same beats. Notes sounding together appear vertically. The score updates after playback starts. Part scores use separated audio. Registers are estimated by pitch and cannot identify which hand played a note. Fast arpeggios and dense mixes can cause omissions.

Music and bus effects start first. Separation and scoring run in the background. Solo or muted tracks wait for separation. Adjust an instrument or group by name, for example “Turn down all strings”. Vertical spread is more pronounced.

### Loop the beats you want to practise

Press A where the passage starts and B where it ends. Playback returns to A and repeats the selection. The waveform and score highlight the same range.

Drag across the full score or choose Select loop and click the first and last beats. Both beats are included.

The player and score share A and B. Change notation, speed or direction without losing the loop. Turning the loop off keeps both points. Clear them or switch tracks to remove the selection.

Start a track and listen while your PC works out the beat, chords and melody. Read numbered or staff notation on the left and browse your playlist on the right.

**60%–200%** · Click the score to open it. Zoom with the wheel or +/−, click a beat to jump there, and press Esc to return.

Slow a guitar solo to 0.7× to pick out the notes, then work back up to full speed. The slider runs from **0.3× to 3.0×** in **0.1× steps** while preserving pitch.

- **Reverse and fade-in.** Switch between forward and reverse playback. Each time you press Play or Resume, the sound fades in over one second.
- Each beat gets a cell. A chord held for four beats appears four times. Red marks the current beat and the line tracks its progress. Green marks the next change. The countdown in seconds follows the playback speed and direction.
- The player estimates BPM, meter, key and chords on your device. Click the meter before the key to regroup beats or mark the current beat as the start of a bar. Corrections apply to this track for the session. Rubato and dense arrangements can affect accuracy. Rests and uncertain beats stay blank.
- **Update notifications.** The app checks for updates at every launch and prompts you before installation. Release notes open once after each update in your chosen interface language, with 11 languages supported. Revisit them under **Update → What’s new**. Release notes now use closer paragraph spacing and adapt to the length of each translation.

![Numbered melody, chords and waveform in the player](images/player.png)

![Read both registers together](images/score.png)

The new model uses isolated parts and note attacks. Vocals use up to eight positions per beat. Dense mixes can still cause errors.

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

Try “Turn the guitars up a little”, “Bring the violin forward” or “Turn down all strings”. Group commands respect locked tracks. Separate elevation filters adjust vertical spread while keeping bass stable. Height perception depends on your ears and headphones.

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
| **Audio I/O** | Local player, audio interface or system loopback. WASAPI shared or exclusive. 48 kHz floating-point processing. Optional output upsampling to 384 kHz / 32-bit on compatible devices. |
| **Export** | 24-bit PCM WAV, 32-bit float WAV, 24-bit FLAC, ALAC, MP3 320 kbps, AAC 256 kbps or Opus 192 kbps. Render a new file without overwriting the original. |

[Mixer](images/mixer.png) · [Dynamic EQ](images/dynamic-eq.png) · [Tuning plan](images/plan.png) · [Dual microphones](images/vocals.png)

## Offline voice and text control

Select a command microphone or type a request. The tuning plan shows the target, original value, new value and reason. Review changes, undo them or compare A/B.

`more bass` · `widen the soundstage` · `bring the vocals forward`

11 interface languages and 10 speech languages. Both Chinese interfaces use Mandarin. Speech recognition runs locally with the included models. [Voice commands](VOICE.md)

<details>
<summary><strong>Installation and privacy</strong></summary>

Windows 10 / 11 x64, .NET Framework 4.8 and the Microsoft Visual C++ x64 runtime. Setup follows the system display language and falls back to English.

On 1.1.10, 1.1.11, 1.1.12, 1.1.13, 1.1.14, 1.1.15 or 1.1.16, choose **Update → Download** and pick when to install after verification. On 1.1.9 or earlier, close the app and run the full installer, `20xinaudio_setup_Windows_1.1.17.exe`. The installed app is still `20xinaudio.exe`. For portable use, extract the entire ZIP.

The installer has no Windows Authenticode signature. Compare its SHA-256 with [SHA256SUMS.txt](https://github.com/20xin/20xin/releases/download/v1.1.17/SHA256SUMS.txt). The app checks for updates and banners online. Usage statistics and fault reports are optional.

</details>

[Runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) · [Privacy](PRIVACY.md) · [Licenses](LICENSES.md) · [Report an issue](https://github.com/20xin/20xin/issues) · [Support](https://www.2j8.com/en/support/)
