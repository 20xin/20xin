# <img src="images/brain.svg" width="34" height="34" alt=""> 20xinaudio

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md)

**HIFI upsampling, 4× smoothing and 28 classic tube amp models. Switch between A and B while the same track plays.**

Windows 10 / 11 x64 · [Download EXE](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_setup_Windows_1.2.3.exe) · [Portable ZIP](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_Windows_x64.zip) · [Releases](https://github.com/20xin/20xin/releases/latest) · [Website](https://www.20xin.com/en/)

[Intel macOS 13.4+ · Mac trial without Apple notarization](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip) · [HIFI](https://www.20xin.com/en/#hifi) · [SHA-256](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt)

This build has an ad hoc signature. It has not been notarized by Apple. macOS may block the first launch. Compare the SHA-256 with our website. If blocked, keep the message and stop. Leave system protections enabled.

## 1.2.3 · One familiar passage, two ways to hear it

### HIFI upsampling · SoXR

Select HIFI in Routing and play a local track at 1.0×. Start with filters, harmonics and gain compensation off. Match levels when comparing. The player skips resampling when the source and output rates match. Windows offers shared and exclusive output. Mac uses shared Core Audio. If your device supports it, you can upsample to 384 kHz. Upsampling cannot restore detail missing from a recording.

Auto selects a supported rate and bit depth up to 384 kHz. At normal speed, matching rates skip conversion. Upsampling uses high-precision SoXR. Auto chooses a high rate, preferring 24 bits or more, and enables smooth sampling. It keeps monitor gain, mute and the system default device intact.

![HIFI upsampling](images/hifi-en.webp)

### Smooth sampling   4×

Three points are estimated between each pair of samples. The waveform is reconstructed at 4× density, then band-limited for the selected output rate.

![Smooth sampling](images/interpolate-en.webp)

### Tube simulation · Classic amps

Choose from 79 tube entries for the preamp, driver, power and rectifier stages. Bypass any stage or turn off tubes to hear the unprocessed path.

NHA-300B　·　JJ 6SN7 → JJ 6SL7 → Western Electric 300B

All 28 amps have individual bass, midrange and treble responses. Enhanced sound is on by default. Toggle it during playback. Each output remembers the setting. Drive stays at 100% with true-peak protection. Enhanced sound emphasizes tonal differences. Models use selected measurements, specifications and estimates. They approximate the hardware.

![Classic amps](images/ampmodels-en.webp)

[Tube simulation](images/tube-en.webp) · [Shape the tone on your terms](images/hifi-en.webp)

### A/B comparison

Compare HIFI too. A and B each save inputs, outputs, mics, volume and sound quality. Copy duplicates the current setup. Device or format changes resume playback in place. Master mute stays global.

Set up A and copy it to B. Match the volume, change a filter or amp and switch as you listen. Device or format changes pause briefly and resume in place.

![A/B](images/ab123-en.webp)

### macOS · Intel · Mac trial without Apple notarization

[Intel macOS 13.4+ · Mac trial without Apple notarization](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip)

This build has an ad hoc signature. It has not been notarized by Apple. macOS may block the first launch. Compare the SHA-256 with our website. If blocked, keep the message and stop. Leave system protections enabled.

Unzip the archive and drag the entire 20xinaudio.app into Applications. Turn down the volume, add a local song, choose your output and left and right channels under Routing, then start playback.

Singing and voice control require microphone permission. The Mac trial uses shared Core Audio. For streaming, capture the app’s audio or use an existing loopback device. The Windows cable driver is not installed on Mac. Settings stay on this Mac. Download updates for your chip from our website.

![macOS · Core Audio](images/mac123-en.webp)

### Vocals · Follow lead

Each mic can follow the original lead or use nearby notes in the scale. The two microphones have separate tone and effects controls. Follow lead locks the correction amount and restores the manual value when turned off. Natural corrections glide, hard tuning snaps. More opens the selected mic’s mixer. Follow the lead or bypass effects per mic. Adjust lead removal, reverb and echo directly.

### Windows · Go live with the 20xin cable

Windows setup and updates include a Microsoft-signed audio driver. In Stream send, connect 20xin output. Select 20xin input as the microphone in your streaming app. Keep your usual default device and leave the return out of Music input. Stop playback before switching devices. Use headphones, turn off duplicate monitoring and run the feedback check.

Review the driver prompt if Windows requests permission. A portable edition is also available.

<details>
<summary><strong>1.2.3 · HIFI / Bug fixes / Player and routing</strong></summary>

### HIFI

- **A/B comparison**　Compare HIFI too. A and B each save inputs, outputs, mics, volume and sound quality. Copy duplicates the current setup. Device or format changes resume playback in place. Master mute stays global.
- **HIFI mode**　Select HIFI in Routing to bypass mixing, separation and mic effects. Use 1.0×, lower the amplifier first, and compare at matched levels.
- **HIFI · Rate and depth**　Auto selects a supported rate and bit depth up to 384 kHz. At normal speed, matching rates skip conversion. Upsampling uses high-precision SoXR.
- **Auto optimize**　Auto chooses a high rate, preferring 24 bits or more, and enables smooth sampling. It keeps monitor gain, mute and the system default device intact.
- **HIFI · 4× smoothing**　Three intermediate samples per interval reconstruct the signal at 4× density. Band limiting precedes output at the selected rate.
- **Output format**　4× is internal density. A 48 kHz output can use 192 kHz reconstruction. Bit depth sets quantization precision. Upsampling cannot restore missing detail.
- **Device & format**　Shared output follows the system mixer. Exclusive auto prefers the source rate. Manual lets you select a supported rate and bit depth.

### Filters & harmonics

- **HIFI · Live controls**　Change digital filters, H2 and H3 during playback. Single-source local HIFI processes them on the decoder thread and crossfades changes without repeatedly reopening the device.
- **Digital filter**　Choose from eight filters including linear phase, minimum phase and an 18 Hz high-pass. Tap the question mark to compare responses and see the cutoff at the current rate.
- **Filter reference**　Source mode keeps the cutoff tied to the recording after upsampling. Output mode follows the device rate. The 18 Hz high-pass stays fixed. Both are bypassed when filtering is off.
- **H2 / H3**　H2 and H3 add −35, −30 and −25 dBc. Closer to 0 is stronger. Values refer to a full-scale tone. Actual harmonics depend on the music level.
- **Harmonic mode**　All 28 amps have individual bass, midrange and treble responses. Enhanced sound is on by default. Toggle it during playback. Each output remembers the setting. Drive stays at 100% with true-peak protection.
- **Auto dither**　When reducing to 16- or 24-bit integers, low-level triangular noise disperses quantization distortion. Exact samples, silence and increased bit depth need no added noise.
- **Headroom**　Reduce both channels together to leave headroom for peaks from filters and harmonics. Try −1 dB first.

### Bug fixes

- **Mute all**　Fixed a device interruption leaving the player muted after restart. Only a manual click turns on master mute. F12 and feedback protection stop playback without changing that switch.
- **Monitor output**　If a device drops out or reading stalls on a single local route, the player tries once to resume on the same device at the saved position. A changed device or failed retry stops playback.
- **Repeat one**　Fixed repeat stopping at the end of a song with Quality open. Single-route HIFI repeat reuses the stream at normal speed. Quick Stop now updates the status immediately.
- **Playback buffer**　Fixed a possible wait with large buffers at 384 kHz. Switching back to shared clears incompatible overrides. If a new format is rejected, the previous format is tried once.
- **Filters & harmonics**　Harmonic levels now reserve peak headroom. Change the rate and bit depth together, then resume without repeated stops.
- **Presets**　Legacy presets no longer parse format labels as integers. A/B comparison and previous settings are preserved. Voice control better distinguishes the whole mix from a selected track.
- **Feedback**　Feedback errors identify the step and code. Drafts stay local. Retrying unchanged text uses the same request ID to prevent duplicates.

### Stereo and AI stems

- **Stereo**　Added device profiles, exclusive format matching, peak protection and optional harmonics. Improved dynamics for stereo, AI separation and normal-speed playback.
- **AI separation**　Mix at 48 kHz in floating point with peak protection and fixed track order. Separate vocal and instrument transcription merges vibrato and keeps solo rests.
- **Mixer**　Lead vocals, harmonies and instruments are analyzed separately. Solo rests are preserved. Guitar uses a single staff, keyboards can use a grand staff and chord tones can sustain independently.
- **Lead instrument**　Vocal scores consolidate vibrato. An initial full score appears before refinement by part. Fast passages have fewer spurious notes. Both automatic melody and lead instrument preserve solo rests.
- **Anti-clip**　True-peak protection estimates peaks between samples and reduces both channels together near overload. It also affects exports.

### Vocals

- **Pitch correction**　Each mic can follow the original lead or use nearby notes in the scale. The two microphones have separate tone and effects controls.
- **Follow lead**　Follow lead locks the correction amount and restores the manual value when turned off. Natural corrections glide, hard tuning snaps. More opens the selected mic’s mixer.
- **Bypass effects**　Follow the lead or bypass effects per mic. Adjust lead removal, reverb and echo directly.
- **Stream send**　Setup and updates include a Microsoft-signed audio driver. The endpoints 20xin output and 20xin input appear when you enable the cable.
- **20xin input**　Apply and start playback. Choose 20xin input as the streaming app’s microphone. Disable duplicate monitoring.
- **Feedback check**　Stream send matches recording returns and blocks invalid connections. This update added feedback checks and simplified routing and themes.

### Player and routing

- **Add folder**　Adding or dropping a folder includes songs from every subfolder. Paths distinguish identical names. Press F5 to add new tracks while retaining the current order.
- **Routing**　Use system defaults for music input and monitor output. Multiple routes include duplicate and loop detection. A first-run guide explains connections.
- **Audio quality**　Auto dither defaults to off. Apply rate and depth together and resume after a brief pause. Open the illustrated settings from Monitor or Monitor output.
- **Playlist**　Added playlist search, initials, waveform seeking, speed selection and a Lunar New Year theme. The updater resumes and verifies large downloads in parts.
- **Voice tuning**　Added a vocal pitch model, solo detection, fixed mixer ordering and a live pitch graph. Fixed loading older presets and identifying channels in voice commands.
- **UI**　Classic dark · Moonlit ink · Lunar New Year · Apricot · Polar glow · Obsidian gold
- **www.20xin.com**　Revised diagnostics and statistics settings. Tuning terms are sent only when you choose to share them. The official site is www.20xin.com.

</details>

## Transcription by part

Lead vocals, harmonies and instruments are analyzed separately. Vibrato fragments are merged, solo rests kept and staves chosen by instrument. Check fast runs and overlapping parts against the recording.

**24-band dynamic EQ · 5 independent delays · 29 mixer channels · 80 effects presets**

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

Windows 1.1.18 users can update in the app or extract the update ZIP outside the install folder. Quit the app, run updata/update.exe and select the installed 20xinaudio.exe. For earlier versions use the full installer.

20xinaudio_setup_Windows_1.2.3.exe · [Update ZIP · 1.1.18 → 1.2.3](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_update.zip) · [Source and build notes](https://github.com/20xin/20xin/releases/download/v1.2.3/FFmpeg-source-and-build.zip)

The installer has no Windows Authenticode signature. Compare its SHA-256 with [SHA256SUMS.txt](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt). The app checks for updates and banners online. Usage statistics and fault reports are optional.

Usage and fault sharing are optional. Ad views count separately and can be disabled in Diagnostics. IP counting needs separate consent. You review each shared phrase, kept for 90 days without recordings.

</details>

[Runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) · [Privacy](PRIVACY.md) · [Licenses](LICENSES.md) · [Report an issue](https://github.com/20xin/20xin/issues) · [Support](https://www.20xin.com/en/support/)
