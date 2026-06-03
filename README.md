# 🦓 Zippy Zebra

A smooth, mobile-friendly Flappy Bird clone — built with vanilla Canvas & Web Audio.

**Play it here:** [zippy-zebra.pages.dev](https://zippy-zebra.pages.dev)

![Zippy Zebra gameplay](https://img.shields.io/badge/play-now-4CAF50?style=for-the-badge)

## 🎮 How to Play

- **Tap** the screen or press **Space** / **Arrow Up** to flap
- Navigate through the pipes — don't hit them or the ground
- Score increases each time you pass a pipe
- Difficulty ramps up at score milestones (Level 2 @ 5, Level 3 @ 10, etc.)

## ✨ Features

- **Smooth 60fps gameplay** — fixed-timestep physics, no frame-rate jitter
- **Spring-based rotation** — zebra tilts with natural spring physics
- **Mobile-optimized** — DPI-aware, haptic feedback, scroll/zoom locked
- **Animated score counter** — numbers roll up smoothly
- **Parallax background** — layered hills, clouds, twinkling stars
- **Web Audio SFX** — synthesized flap, score, death, and level-up sounds
- **Looping background music**
- **Persistent high score** — saved to localStorage
- **Zero dependencies** — single HTML file, no build step

## 🚀 Tech

- Vanilla JavaScript (ES6)
- HTML5 Canvas
- Web Audio API
- Pointer Events API

## 📱 Controls

| Input | Action |
|-------|--------|
| Tap / Click | Flap |
| Space | Flap |
| Arrow Up | Flap |

## 📦 Project Structure

```
├── index.html              # Game (single file, zero deps)
├── Public/
│   └── Zip_Zip_Zebra_.mp3  # Background music
└── README.md
```

## 🌐 Deploy

This is a static site — just host `index.html` and the `Public/` folder anywhere:

- [Cloudflare Pages](https://pages.cloudflare.com)
- [Netlify](https://netlify.com)
- [Vercel](https://vercel.com)
- [GitHub Pages](https://pages.github.com)

---

Made with ❤️
