# Xin HSK Audio CDN Library

Static vocabulary audio library served via jsDelivr for **Xin HSK**.

## Contents
- `assets/audio/words/vocab/zh/<xx>/<sha1>.mp3` — deduplicated Chinese MP3s (`zh-CN-XiaoxiaoNeural`, `-10%`, 24 kbps mono, 24 kHz, silence-trimmed)
- `assets/audio/words/vocab/en/<xx>/<sha1>.mp3` — deduplicated English MP3s (`en-US-AriaNeural`, `-5%`, 24 kbps mono, 24 kHz, silence-trimmed)
- `assets/audio/words/vocab/audio-manifest.json` — generation & storage metadata
- `assets/audio/words/dinh-thach/` — 1,079 Dinh Thach vocabulary MP3s (100% coverage of `dinh-thach.json` references)
- `assets/audio/words/dinh-thach-supplement/` — 432 Dinh Thach supplement MP3s

## jsDelivr CDN Usage
Set on the Xin HSK server:
```env
PUBLIC_ASSET_BASE_URL=
PUBLIC_AUDIO_BASE_URL=https://cdn.jsdelivr.net/gh/doanquanghan/xin-hsk-audio@v3
```
