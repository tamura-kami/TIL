---
title: "FFmpegでTheora・Vorbis動画をMP4へ変換する"
date: 2026-09-22
tags:
  - FFmpeg
  - MP4
  - Kamoso
summary: "TheoraとVorbisをストリームコピーできないMP4へ、H.264とAACに再エンコードして変換した記録"
---

## ご相談

Kamosoで録画した動画を、FFmpegでMP4へ変換しようとするとエラーになるという相談がありました。

```bash
ffmpeg -i input.mkv -c:v copy -c:a copy input6.mp4
```

```text
Could not find tag for codec theora in stream #0, codec not currently supported in container
Could not write header (incorrect codec parameters ?): Invalid argument
```

## 調べたこと

入力は、映像がTheora、音声がVorbisでした。また、ファイル名は `input.mkv` でしたが、FFmpegは中身をOggコンテナとして認識していました。

```text
Input #0, ogg, from 'input.mkv'
Video: theora
Audio: vorbis
```

`-c:v copy -c:a copy` は映像と音声を再エンコードせずコピーします。しかし、MP4コンテナはTheoraを格納できないため、この組み合わせでは変換できません。

## 解決

映像をH.264、音声をAACへ再エンコードしました。

```bash
ffmpeg -i input.mkv -c:v libx264 -pix_fmt yuv420p -c:a aac input6.mp4
```

このコマンドでMP4へ変換できることを確認しました。

## 補足

拡張子と実際のコンテナ形式は一致しないことがあります。内容は次のコマンドで確認できます。

```bash
ffprobe -v error \
  -show_entries format=format_name:stream=codec_name,codec_type \
  -of default=noprint_wrappers=1 input.mkv
```
