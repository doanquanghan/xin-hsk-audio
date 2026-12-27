# Xin HSK Audio CDN Library

Static vocabulary audio library served via jsDelivr for **Xin HSK**.

## Contents
- `assets/audio/words/vocab/zh/<xx>/<sha1>.mp3` — 11,962 deduplicated Chinese MP3s (`zh-CN-XiaoxiaoNeural`, `-10%`, 24 kbps mono, 24 kHz, silence-trimmed; ~24.86 MB)
- `assets/audio/words/vocab/en/<xx>/<sha1>.mp3` — 8,218 deduplicated English MP3s (`en-US-AriaNeural`, `-5%`, 24 kbps mono, 24 kHz, silence-trimmed; ~23.01 MB)
- `assets/audio/words/vocab/audio-manifest.json` — generation & storage metadata
- `assets/audio/words/dinh-thach-supplement/` — 432 supplement MP3s (~4.77 MB)

## jsDelivr CDN Usage
Set on the Xin HSK server:
```env
PUBLIC_AUDIO_BASE_URL=https://cdn.jsdelivr.net/gh/doanquanghan/xin-hsk-audio@v1
```
