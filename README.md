
### Key Technical Decisions

1.  **Vanilla JS over Frameworks**: Device orientation APIs require direct event binding and async permission flows that don't map cleanly to reactive frameworks. The parallax loop runs at 60fps via `requestAnimationFrame` with zero virtual DOM overhead.

2.  **Lerp Smoothing**: Raw gyroscope data is noisy. Direct mapping causes visible jitter. The linear interpolation formula (`current += (target - current) * 0.08`) acts as a low-pass filter, creating the premium "weighted glass" feel that distinguishes this from basic CSS hover effects.

3.  **Three-Layer Card System**: True parallax requires at least 3 depth planes. Two layers look flat; three creates convincing spatial separation. The floating orbs at positive Z-values provide foreground reference points that make the backward depth readable.

4.  **iOS Permission UX**: Rather than failing silently on iOS, the code detects the permission requirement and shows a styled button. This is critical because `DeviceOrientationEvent.requestPermission()` *must* be called from a user gesture — it cannot be auto-triggered on page load.

5.  **Backdrop-Filter Saturation Boost**: Adding `saturate(1.4)` alongside `blur(20px)` compensates for the desaturation that blur naturally causes. This keeps the aurora colors vibrant through the glass rather than washed out — a subtle detail most glassmorphism implementations miss.
