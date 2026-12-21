# 🪟 Glassmorphism New Year 2027 Greeting Card

A frosted-glass parallax greeting card with an animated aurora background. Tilting your cursor (desktop) or phone (mobile) shifts the depth layers in real-time using CSS 3D transforms and smooth interpolation.

## ✨ Features

- **True Glassmorphism**: `backdrop-filter: blur(20px) saturate(1.4)` with layered transparency
- **Animated Aurora Background**: Multi-stop radial gradients with slow CSS keyframe drift
- **Mouse Parallax (Desktop)**: Cursor position maps to 3D card rotation with lerp smoothing
- **Device Orientation Parallax (Mobile)**: Gyroscope-driven tilt with iOS 13+ permission handling
- **Multi-Layer Depth**: 3 glass cards + 3 floating orbs at different Z-depths for convincing parallax
- **Responsive Typography**: `clamp()`-based fluid sizing from mobile to ultrawide
- **Accessibility**: Respects `prefers-reduced-motion` by disabling all animations
- **Zero Dependencies**: Pure HTML/CSS/Vanilla JS — no build step required

## 🚀 Quick Start

```bash
# Just open the file directly
open index.html

# Or serve locally (required for iOS sensor permissions on some browsers)
npx serve .
python3 -m http.server 8000
