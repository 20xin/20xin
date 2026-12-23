<p align="center">
  <img src="images/brain.svg" width="62" height="62" alt="20xinaudio">
</p>

<h1 align="center">20xinaudio</h1>

<p align="center">
  <strong>One stereo file. Up to eight stems. Your mix.</strong><br>
  脑放声学实验室 · 把一首成品歌重新放上调音台。
</p>

<p align="center">
  <strong><a href="https://github.com/20xin/20xin/releases/latest/download/20xinaudio.exe">Windows x64 installer</a></strong>
  · <a href="README.zh-CN.md"><strong>中文介绍</strong></a>
  · <a href="https://github.com/20xin/20xin/releases/download/v1.1.10/20xinaudio_1.1.10_Windows_x64.zip">Portable ZIP</a>
  · <a href="https://www.2j8.com/en/">Website</a>
</p>

The chorus hits and the singer disappears behind the guitars. All you have is a stereo file. **What if you could reach for the vocal fader?**

**20xinaudio** is a free Windows music player with a real-time mixer. Local AI separates a song into parts you can solo, pan and EQ. Bring out the lead vocal, follow the bass line or switch between two mixes while the song keeps playing.

![The 20xinaudio mixer with eight music channels, two mic inputs, a backing bus, a vocal bus and the master](images/mixer.png)

<p align="center"><strong>13 signal paths · 24-band dynamic EQ &nbsp; · &nbsp; 26&nbsp;mix&nbsp;styles · 80&nbsp;presets</strong></p>

## One sentence, 26 changes

> **“Tighter bass, vocals forward, wider soundstage.”**

You can type that into the player or say it into the command mic. Here’s what version 1.1.10 proposed on a synthetic eight-part test mix.

![Tuning plan showing the first eight of 26 edits, including the bass EQ, low-band ratio and threshold](images/plan.png)

| Goal | Settings | Listening test |
| --- | --- | --- |
| Tighter bass | **−1.6 dB at 85 Hz**, low band at **2.2:1** | Can you hear the end of one bass note before the next kick lands? |
| Vocals forward | Vocal reverb send **11% → 7.5%**, plus **0.9 dB at 2.48 kHz** | Does the first syllable come through more clearly? |
| Wider stage | Backing bus width **100% → 110%** and lead vocal width **100% → 85%** | Do the instruments spread out while the singer stays centered? |

**Why narrow the vocal when you asked for a wider mix?** A tighter center gives the instruments more room on either side. The lead stays in focus as the backing spreads out.

Open **Plan** to inspect the target, previous value, new value and reason for each edit. Lock a channel to keep automatic tuning away from it. You can still edit it by hand.

## “More bass” and “deeper bass” sound different

Try three requests from the same starting scene. These curves come from the app’s EQ engine. Notice how tightening the bass calls for a cut where adding weight calls for a boost.

![Static EQ curves for more bass, tighter bass and deeper bass, with separate peaks and cuts between 24 Hz and 1 kHz](images/bass-eq.svg)

| Request | The move |
| --- | --- |
| **More bass** | A **+1.4 dB low shelf at 105 Hz** adds weight across the bottom end. |
| **Tighten the bass** | A **−1.6 dB bell at 85 Hz** works with multiband compression to control bass that lingers. |
| **Deeper bass** | A **+0.7 dB shelf at 67 Hz** and **−0.7 dB at 245 Hz** shift the emphasis lower. |

<details>
<summary>How to read the chart and reproduce the comparison</summary>

The screenshots use a synthetic eight-part reference mix. For the three EQ examples we used the same reference and default settings. Each request starts from a fresh copy. The graph covers 24 Hz to 1 kHz and shows the static EQ contribution only. Compression, the separate low-cut filter and other processing are outside the plot. These are example settings, not measurements of a headphone or predictions for every song.

The English and Chinese commands produced matching curves. [Download the full 1,201-point EQ data from 24 Hz to 20 kHz](data/bass-eq.csv).

</details>

## Go from listening to engineering

### Hear what the mix is hiding

Use **Stereo** for whole-song processing. Switch to **8 stems · fast** for a quicker start or **8 stems · fine** for more detailed separation with a longer startup buffer. Solo the bass guitar, follow the backing harmony or listen to the snare in isolation. Check the result before adjusting it. Stem separation estimates parts from the mix, so some sound can bleed between channels.

Eight music parts, two microphones, a backing bus, a vocal bus and the master give you **13 independent signal paths**. Assign a role when the automatic label misses, then pan, mute, solo or lock that channel.

### Make a surgical edit

Try **“Cut 2 dB at 3.2 kHz on channel three.”** For a different problem, try **“Clear up the mud.”** On the reference mix, the latter opened a band at 315 Hz with a static cut of 1.8 dB and another 0.9 dB of dynamic cut available.

![The 24-band dynamic EQ on the backing bus, focused on a 315 Hz cut with a dynamic threshold](images/dynamic-eq.png)

<details>
<summary><strong>DSP specifications</strong> · 321 settings on each of 13 processing chains</summary>

| Section | Controls |
| --- | --- |
| Dynamic EQ | 24 bands, 24 Hz–20 kHz, Q 0.2–14, static gain ±15 dB in 0.1 dB steps, dynamic range ±12 dB |
| Channel modes | Stereo, Mid, Side, left only or right only. The 24 bands share a detector source. |
| Dynamics | Compressor and sidechain, parallel mix, noise gate, de-esser, three-band compression, transient shaping and limiting |
| Imaging | Stereo width 0–200%, mono bass 0–450 Hz, rotation ±45°, crossfeed, distance and height |
| Timing and space | Low, mid, high, left and right delay controls from 0–40 ms in 0.05 ms steps, echo and reverb |
| Routing | Local player, audio device input or system loopback. WASAPI shared and exclusive output. |
| Sample rates | Stem separation and mixing run at 48 kHz in floating point. Six optional upsampling targets reach 384 kHz / 32-bit on supported hardware. |

Each processing chain has 321 settings, including switches and modes. Add 16 global controls and a single scene holds **4,189 parameter values**.

</details>

### Give two singers their own sound

Set **Mic 1** to gentle correction and **Mic 2** to a faster snap. Each mic has its own EQ, tone choice, pitch correction and de-essing. Use one singer per mic for pitch correction.

When the vocal comes in, duck just the part of the backing that masks the words. A useful starting point is **2.45 kHz**, **Q 0.85** and **3 dB** of base ducking. Listen to the kick and bass while the singer moves in and out.

<details>
<summary>See the dual-mic setup with 22% and 65% correction</summary>

![Two independent mic strips with different correction strengths, vocal blend and frequency-selective ducking](images/vocals.png)

</details>

### Compare a chorus, then keep your mix

1. Choose a track in **[Player](images/player.png)**. Pick your output in **Routing** and start at low volume.
2. Keep the original setup in **A**. Click **Copy**, then select **B**.
3. On B, try **Classic rock** or **Acoustic realism**, then fine-tune the strength. Switching styles replaces the earlier automatic mix while retaining your manual settings. Effects presets can be layered separately.
4. Replay the same passage and switch A/B. The monitor volume stays put. Match perceived loudness by ear so a louder mix doesn’t win by default.
5. Save the scene, or stop monitoring and choose **Routing → Remaster** to render a new file. The original stays intact. Live microphone audio and monitor volume are excluded.

Export **24-bit PCM WAV**, **32-bit float WAV**, **24-bit FLAC**, **ALAC**, **MP3**, **AAC** or **Opus**.

## Local voice control in 10 languages

The installer includes the speech models. You can tune by voice without a cloud account. In **Routing**, select a **Command mic**, click **Speak** and pause after the request. You can edit the transcript or type the command instead. Clear typed requests may apply immediately during monitoring. Use **Plan**, **Undo** and A/B to check the result.

**11 interface languages** include Simplified and Traditional Chinese, English, Japanese, German, Korean, Spanish, French, Brazilian Portuguese, Italian and Russian. Both Chinese interfaces use Mandarin. Change the language to the right of **Support**.

[Try commands in your language →](VOICE.md)

## Install on Windows

| Download | Choose this when… |
| --- | --- |
| **[20xinaudio.exe](https://github.com/20xin/20xin/releases/latest/download/20xinaudio.exe)** | You want the installer or are upgrading from 1.1.9 or earlier. Close the old app first. |
| **[Portable Windows x64 ZIP](https://github.com/20xin/20xin/releases/download/v1.1.10/20xinaudio_1.1.10_Windows_x64.zip)** | You want a self-contained folder. Extract every file to a new directory before launching. |
| [Release files and checksums](https://github.com/20xin/20xin/releases/latest) | You need SHA256SUMS.txt or the matching FFmpeg source and build information. |

Use Windows 10 or 11 x64, .NET Framework 4.8 and the [Microsoft Visual C++ x64 runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). Setup follows the Windows display language and falls back to English. The installer and installed program share the same filename. Keep the installer outside the application folder.

**Before listening**, lower your amplifier volume and keep microphones away from loudspeakers. Press **F12** in the app to mute and stop. **Direct** bypasses tuning, stem separation and microphones.

<details>
<summary>Verify the installer, privacy choices and source availability</summary>

The Windows binaries have no Authenticode publisher signature. Compare the result of this PowerShell command with the installer entry in SHA256SUMS.txt from the same release. Keep Windows security protections enabled.

```powershell
Get-FileHash .\20xinaudio.exe -Algorithm SHA256
```

Music processing and speech recognition run locally. The app contacts the website for banners and update checks. **Install only** leaves usage statistics and fault reporting off. You can change these independently in **Update → Diagnostics**.

The desktop application is distributed as compiled software. GitHub’s automatic source archives contain the public documentation. [Privacy](PRIVACY.md) · [Third-party licenses and source information](LICENSES.md)

</details>

---

**What did you hear?** [Open an issue](https://github.com/20xin/20xin/issues) with your version, signal path, the phrase you tried and what changed. Keep recordings, personal paths and private logs out of public issues.

[Official website](https://www.2j8.com/en/) · [Support development](https://www.2j8.com/en/support/) · [中文完整介绍](README.zh-CN.md)
