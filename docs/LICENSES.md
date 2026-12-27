# Distribution and notices

20xinaudio (脑放声学实验室) is a free-to-use desktop application for Windows and Intel macOS. This public repository hosts documentation and compiled releases. The application’s original source code is not published here. Its copyright holders retain their rights.

Third-party software, models and data retain their respective licenses. The application’s packaging and integrity checks do not restrict rights granted under those licenses.

- [License texts distributed with the Windows application](licenses/LICENSES.txt)
- [Component versions, attribution and upstream sources](licenses/THIRD-PARTY-NOTICES.txt)
- [FFmpeg licensing guidance](https://ffmpeg.org/legal.html)

The application invokes the unmodified LGPL Windows build of FFmpeg as a separate command-line process through standard pipes. The release attachment **FFmpeg-source-and-build.zip** contains the matching FFmpeg revision, build scripts, version information and build flags. Users do not need the source archive to run the application.

Speech recognition for Mandarin uses a quantized Paraformer model. Additional languages use [Whisper](https://github.com/openai/whisper) through the CPU build of [whisper.cpp](https://github.com/ggml-org/whisper.cpp). See the notices for model origins and conversions.

## 中文说明

本仓库提供脑放声学实验室的使用说明和编译成品，自有程序源代码未公开。第三方程序、模型和数据保留原作者的许可。FFmpeg 作为独立程序运行，对应源码与构建资料随发行版单独提供。

## Intel macOS trial

The macOS folder of FFmpeg-source-and-build.zip contains the audio helper build recipe, pinned FFmpeg, LAME, Opus and SoXR sources, and licence texts. See the software bundle for the third-party notices and model credits.

Mac 试用版音频解码器使用的 FFmpeg、LAME、Opus 和 SoXR 源码、相应许可及构建步骤位于附件的 macOS 目录。
