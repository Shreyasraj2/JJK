# JJK: Cursed Technique System

AR hand-tracking particle engine built with Three.js, MediaPipe Hands, and Web Audio API.

Perform Gojo Satoru and Ryomen Sukuna techniques using your hands in real-time.

## Features

- **25,000 particle formation system** with custom GLSL gaussian shaders
- **Real-time hand tracking** via MediaPipe (2 hands simultaneously)
- **Gojo techniques**: Red (point), Blue (peace sign), Purple (pinch or merge Red+Blue), Infinite Void (open palm domain expansion)
- **Sukuna techniques**: Cleave (all fingers up), Fuga bow (two fists), Malevolent Shrine (prayer hands domain expansion)
- **Two-hand support**: Red with one hand + Blue with the other, bring together to merge into Hollow Purple
- **Voice-activated domain expansion**: Say "Domain Expansion" to trigger
- **AR mode**: Overlay particles on your camera feed with mix-blend-mode
- **Background music**: AIZO and SPECIALZ with EQ visualizer
- **Domain cinematic**: Full-screen anime-style domain expansion sequence
- **Screenshot capture**: Save your techniques as PNG

## Gesture Guide

| Gesture | Gojo | Sukuna |
|---------|------|--------|
| Point (index up) | Reversal Red | Fuga |
| Peace sign | Limitless Blue | Cleave |
| Pinch | Hollow Purple | - |
| Open palm (spread) | Domain: Infinite Void | - |
| Both fists | - | Fuga Bow (pull apart to charge) |
| Prayer hands | - | Domain: Malevolent Shrine |
| Say "Domain Expansion" | Infinite Void | Malevolent Shrine |

## Setup

```bash
# Add music files to the project root:
# - King Gnu - AIZO.mp3
# - SPECIALZ.mp3

# Start a local server
python3 -m http.server 3000

# Open in browser
open http://localhost:3000
```

Requires HTTPS or localhost for camera/microphone access.

## Tech Stack

- Three.js v0.160.0 (particles, bloom, post-processing)
- MediaPipe Hands (hand landmark detection)
- Web Speech API (voice recognition)
- Web Audio API (technique sounds, music)
- Custom GLSL shaders (gaussian glow particles)
