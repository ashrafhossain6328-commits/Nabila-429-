<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PITCH // BOX — Spatial Dark Aesthetic</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500;600&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-pitch: #030306;
      --box-surface: rgba(14, 15, 22, 0.72);
      --box-border: rgba(255, 255, 255, 0.08);
      --accent: #38bdf8;
      --accent-secondary: #818cf8;
      --accent-rgb: 56, 189, 248;
      --box-radius: 20px;
      --glow-intensity: 0.45;
      --grid-opacity: 0.06;
      --blur-amount: 18px;
      --text-primary: #f8fafc;
      --text-secondary: #94a3b8;
      --text-muted: #475569;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      background-color: var(--bg-pitch);
      color: var(--text-primary);
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }

    body {
      min-height: 100vh;
      background-color: var(--bg-pitch);
      overflow-x: hidden;
      position: relative;
      -webkit-font-smoothing: antialiased;
    }

    /* Pitch Architectural Grid & Ambient Orbs */
    .pitch-backdrop {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
      background-image:
        linear-gradient(to right, rgba(255, 255, 255, var(--grid-opacity)) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255, 255, 255, var(--grid-opacity)) 1px, transparent 1px);
      background-size: 48px 48px;
      mask-image: radial-gradient(ellipse 85% 85% at 50% 40%, #000 35%, transparent 100%);
      -webkit-mask-image: radial-gradient(ellipse 85% 85% at 50% 40%, #000 35%, transparent 100%);
    }

    .ambient-orb {
      position: fixed;
      border-radius: 50%;
      filter: blur(130px);
      pointer-events: none;
      z-index: 0;
      opacity: calc(var(--glow-intensity) * 0.55);
      transition: background 0.6s ease, opacity 0.3s ease;
    }

    .orb-1 {
      width: 520px;
      height: 520px;
      top: -120px;
      left: -100px;
      background: radial-gradient(circle, rgba(var(--accent-rgb), 0.75), transparent 70%);
      animation: floatOrb1 18s ease-in-out infinite alternate;
    }

    .orb-2 {
      width: 600px;
      height: 600px;
      bottom: -180px;
      right: -120px;
      background: radial-gradient(circle, var(--accent-secondary), transparent 70%);
      animation: floatOrb2 22s ease-in-out infinite alternate;
    }

    @keyframes floatOrb1 {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(80px, 60px) scale(1.12); }
    }

    @keyframes floatOrb2 {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(-90px, -70px) scale(1.15); }
    }

    .noise-overlay {
      position: fixed;
      inset: 0;
      z-index: 1;
      pointer-events: none;
      opacity: 0.03;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
    }

    .container {
      position: relative;
      z-index: 2;
      max-width: 1240px;
      margin: 0 auto;
      padding: 0 24px 80px;
    }

    /* Navigation Bar */
    header {
      position: sticky;
      top: 16px;
      z-index: 50;
      margin-bottom: 48px;
    }

    .nav-box {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 24px;
      border-radius: 999px;
      background: rgba(10, 11, 16, 0.78);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid rgba(255, 255, 255, 0.09);
      box-shadow: 0 12px 40px -10px rgba(0, 0, 0, 0.8);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      font-family: 'Space Grotesk', sans-serif;
      font-weight: 700;
      font-size: 1.05rem;
      letter-spacing: 0.06em;
      color: var(--text-primary);
      text-decoration: none;
    }

    .brand-cube {
      width: 24px;
      height: 24px;
      border-radius: 6px;
      border: 1.5px solid var(--accent);
      background: rgba(var(--accent-rgb), 0.14);
      box-shadow: 0 0 16px rgba(var(--accent-rgb), 0.5);
      display: grid;
      place-items: center;
      position: relative;
    }

    .brand-cube::after {
      content: '';
      width: 8px;
      height: 8px;
      background: var(--accent);
      border-radius: 2px;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 28px;
    }

    .nav-links a {
      color: var(--text-secondary);
      text-decoration: none;
      font-size: 0.875rem;
      font-weight: 500;
      transition: color 0.2s ease;
    }

    .nav-links a:hover {
      color: var(--text-primary);
    }

    .status-pill {
      display: flex;
      align-items: center;
      gap: 8px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.75rem;
      color: var(--accent);
      background: rgba(var(--accent-rgb), 0.1);
      border: 1px solid rgba(var(--accent-rgb), 0.28);
      padding: 6px 12px;
      border-radius: 999px;
    }

    .pulse-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--accent);
      box-shadow: 0 0 10px var(--accent);
      animation: pulse 2s infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.4; transform: scale(0.8); }
    }

    /* Spotlight Glassmorphic Box Component */
    .spotlight-box {
      position: relative;
      background: var(--box-surface);
      border-radius: var(--box-radius);
      border: 1px solid var(--box-border);
      backdrop-filter: blur(var(--blur-amount));
      -webkit-backdrop-filter: blur(var(--blur-amount));
      overflow: hidden;
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.3s ease, box-shadow 0.3s ease;
      box-shadow:
        0 20px 50px -15px rgba(0, 0, 0, 0.85),
        inset 0 1px 0 0 rgba(255, 255, 255, 0.08);
    }

    .spotlight-box::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: inherit;
      padding: 1px;
      background: radial-gradient(
        480px circle at var(--mouse-x, -500px) var(--mouse-y, -500px),
        rgba(var(--accent-rgb), calc(var(--glow-intensity) * 1.4)),
        transparent 60%
      );
      -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
      -webkit-mask-composite: xor;
      mask-composite: exclude;
      pointer-events: none;
      z-index: 3;
    }

    .spotlight-box::after {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(
        420px circle at var(--mouse-x, -500px) var(--mouse-y, -500px),
        rgba(var(--accent-rgb), calc(var(--glow-intensity) * 0.22)),
        transparent 65%
      );
      pointer-events: none;
      z-index: 1;
    }

    .box-inner {
      position: relative;
      z-index: 2;
      height: 100%;
    }

    /* Hero Section */
    .hero-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 32px;
      align-items: center;
      margin-bottom: 56px;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.78rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 18px;
      padding: 6px 12px;
      border-radius: 8px;
      background: rgba(var(--accent-rgb), 0.08);
      border: 1px solid rgba(var(--accent-rgb), 0.22);
    }

    h1 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: clamp(2.5rem, 5vw, 4.15rem);
      font-weight: 700;
      line-height: 1.06;
      letter-spacing: -0.03em;
      margin-bottom: 20px;
      background: linear-gradient(135deg, #ffffff 25%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    h1 span {
      background: linear-gradient(135deg, var(--accent) 0%, var(--accent-secondary) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero-sub {
      font-size: 1.08rem;
      line-height: 1.65;
      color: var(--text-secondary);
      max-width: 540px;
      margin-bottom: 32px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
    }

    .btn-primary {
      appearance: none;
      border: none;
      cursor: pointer;
      padding: 13px 24px;
      border-radius: 12px;
      font-family: 'Inter', sans-serif;
      font-weight: 600;
      font-size: 0.92rem;
      color: #030306;
      background: var(--accent);
      box-shadow: 0 0 28px rgba(var(--accent-rgb), 0.45);
      transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease;
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 38px rgba(var(--accent-rgb), 0.7);
      filter: brightness(1.08);
    }

    .btn-secondary {
      appearance: none;
      cursor: pointer;
      padding: 13px 22px;
      border-radius: 12px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.85rem;
      color: var(--text-primary);
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.12);
      transition: all 0.2s ease;
    }

    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.09);
      border-color: rgba(var(--accent-rgb), 0.5);
    }

    /* 3D Hero Tesseract Card */
    .hero-visual-box {
      height: 410px;
      perspective: 1000px;
      transform-style: preserve-3d;
    }

    .hero-canvas-wrap {
      position: relative;
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 20px;
    }

    #tesseractCanvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
    }

    .hud-row {
      position: relative;
      z-index: 3;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.72rem;
      color: var(--text-secondary);
      pointer-events: none;
    }

    .hud-tag {
      padding: 4px 10px;
      border-radius: 6px;
      background: rgba(0, 0, 0, 0.55);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    /* Section Header */
    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      margin-bottom: 24px;
      gap: 16px;
    }

    .section-title {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.55rem;
      font-weight: 600;
      letter-spacing: -0.02em;
    }

    .section-desc {
      color: var(--text-secondary);
      font-size: 0.9rem;
      margin-top: 4px;
    }

    /* Bento Grid Layout */
    .bento-grid {
      display: grid;
      grid-template-columns: repeat(12, 1fr);
      gap: 22px;
      margin-bottom: 36px;
    }

    .col-7 { grid-column: span 7; }
    .col-5 { grid-column: span 5; }
    .col-6 { grid-column: span 6; }
    .col-12 { grid-column: span 12; }

    .card-pad {
      padding: 24px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 16px;
      gap: 12px;
    }

    .card-title {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.15rem;
      font-weight: 600;
      color: var(--text-primary);
    }

    .card-sub {
      font-size: 0.83rem;
      color: var(--text-secondary);
      margin-top: 3px;
    }

    .chip-group {
      display: flex;
      gap: 6px;
      background: rgba(0, 0, 0, 0.45);
      padding: 4px;
      border-radius: 10px;
      border: 1px solid rgba(255, 255, 255, 0.07);
    }

    .chip-btn {
      appearance: none;
      border: none;
      background: transparent;
      color: var(--text-secondary);
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.72rem;
      padding: 5px 10px;
      border-radius: 7px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .chip-btn.active {
      background: rgba(var(--accent-rgb), 0.2);
      color: var(--accent);
      box-shadow: inset 0 0 0 1px rgba(var(--accent-rgb), 0.4);
    }

    .viz-canvas-box {
      position: relative;
      width: 100%;
      height: 240px;
      border-radius: calc(var(--box-radius) - 6px);
      background: rgba(3, 4, 8, 0.85);
      border: 1px solid rgba(255, 255, 255, 0.06);
      overflow: hidden;
    }

    .viz-canvas-box canvas {
      width: 100%;
      height: 100%;
      display: block;
      cursor: crosshair;
    }

    /* Live Box & Pitch Studio Controls */
    .studio-controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
      margin-top: 8px;
    }

    .control-item {
      background: rgba(0, 0, 0, 0.35);
      border: 1px solid rgba(255, 255, 255, 0.06);
      padding: 14px;
      border-radius: 12px;
    }

    .control-label {
      display: flex;
      justify-content: space-between;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.75rem;
      color: var(--text-secondary);
      margin-bottom: 10px;
    }

    .control-label span:last-child {
      color: var(--accent);
    }

    input[type="range"] {
      -webkit-appearance: none;
      width: 100%;
      height: 5px;
      border-radius: 99px;
      background: rgba(255, 255, 255, 0.12);
      outline: none;
    }

    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      width: 16px;
      height: 16px;
      border-radius: 50%;
      background: var(--accent);
      cursor: pointer;
      box-shadow: 0 0 12px var(--accent);
      transition: transform 0.15s ease;
    }

    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.2);
    }

    .theme-swatches {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 16px;
    }

    .swatch-btn {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 8px 12px;
      border-radius: 10px;
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(255, 255, 255, 0.09);
      color: var(--text-secondary);
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.75rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .swatch-btn.active {
      border-color: var(--accent);
      color: var(--text-primary);
      background: rgba(var(--accent-rgb), 0.12);
    }

    .swatch-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
    }

    /* Isometric Monolith Matrix */
    .matrix-container {
      height: 270px;
      display: grid;
      place-items: center;
      background: radial-gradient(circle at center, rgba(var(--accent-rgb), 0.08), rgba(2, 2, 5, 0.95));
      border-radius: calc(var(--box-radius) - 6px);
      border: 1px solid rgba(255, 255, 255, 0.06);
      overflow: hidden;
      position: relative;
    }

    .iso-grid {
      display: grid;
      grid-template-columns: repeat(6, 44px);
      grid-template-rows: repeat(6, 44px);
      gap: 10px;
      transform: rotateX(56deg) rotateZ(-45deg);
      transform-style: preserve-3d;
    }

    .iso-tile {
      width: 44px;
      height: 44px;
      border-radius: 8px;
      background: linear-gradient(145deg, rgba(24, 26, 38, 0.95), rgba(8, 9, 14, 0.98));
      border: 1px solid rgba(255, 255, 255, 0.1);
      box-shadow: 0 8px 16px rgba(0, 0, 0, 0.85);
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.3s ease, box-shadow 0.3s ease, background 0.3s ease;
      cursor: pointer;
      position: relative;
    }

    .iso-tile:hover,
    .iso-tile.active-wave {
      transform: translateZ(26px);
      border-color: var(--accent);
      background: linear-gradient(145deg, rgba(var(--accent-rgb), 0.38), rgba(14, 16, 26, 0.95));
      box-shadow:
        0 20px 30px rgba(0, 0, 0, 0.9),
        0 0 22px rgba(var(--accent-rgb), 0.65);
    }

    /* Footer / Telemetry Strip */
    .telemetry-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
      padding: 18px 24px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.78rem;
      color: var(--text-secondary);
    }

    .telemetry-metrics {
      display: flex;
      flex-wrap: wrap;
      gap: 24px;
    }

    .metric span {
      color: var(--accent);
      font-weight: 600;
    }

    /* Toast Notification */
    .toast {
      position: fixed;
      bottom: 24px;
      right: 24px;
      z-index: 100;
      padding: 12px 18px;
      border-radius: 12px;
      background: rgba(12, 14, 22, 0.92);
      border: 1px solid var(--accent);
      color: var(--text-primary);
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.8rem;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.8), 0 0 20px rgba(var(--accent-rgb), 0.35);
      transform: translateY(120%);
      opacity: 0;
      transition: all 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .toast.show {
      transform: translateY(0);
      opacity: 1;
    }

    @media (max-width: 960px) {
      .hero-grid {
        grid-template-columns: 1fr;
      }
      .col-7, .col-5, .col-6 {
        grid-column: span 12;
      }
      .nav-links {
        display: none;
      }
      .studio-controls {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="pitch-backdrop"></div>
  <div class="ambient-orb orb-1"></div>
  <div class="ambient-orb orb-2"></div>
  <div class="noise-overlay"></div>

  <div class="container">
    <header>
      <nav class="nav-box">
        <a href="#" class="brand">
          <div class="brand-cube"></div>
          PITCH // BOX
        </a>
        <div class="nav-links">
          <a href="#visualizers">Visualizers</a>
          <a href="#studio">Box Studio</a>
          <a href="#matrix">3D Matrix</a>
        </div>
        <div class="status-pill">
          <span class="pulse-dot"></span>
          <span id="fpsCounter">60 FPS</span>
        </div>
      </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero-grid">
      <div>
        <div class="eyebrow">01 // SPATIAL DARK ARCHITECTURE</div>
        <h1>Precision Boxes on a <span>Pitch-Black</span> Canvas.</h1>
        <p class="hero-sub">
          An interactive visual environment crafted with obsidian depth, cursor-reactive spotlight borders, generative canvas telemetry, and tactile 3D box geometry.
        </p>
        <div class="hero-actions">
          <button class="btn-primary" onclick="triggerPulseWave()">Pulse Box Matrix</button>
          <button class="btn-secondary" onclick="copyCssTokens()">Copy CSS Variables</button>
        </div>
      </div>

      <div class="spotlight-box hero-visual-box" id="heroTiltBox">
        <div class="box-inner hero-canvas-wrap">
          <div class="hud-row">
            <span class="hud-tag">OBJ // HYPERCUBE_V4</span>
            <span class="hud-tag" id="cursorCoords">X: 000 Y: 000</span>
          </div>
          <canvas id="tesseractCanvas"></canvas>
          <div class="hud-row">
            <span class="hud-tag">SUBSTRATE: #030306</span>
            <span class="
