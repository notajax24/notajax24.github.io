<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Ajay Jachak — UI/UX Designer &amp; Design Engineer</title>
    <meta
      name="description"
      content="Portfolio of Ajay Jachak, a UI/UX Designer & Design Engineer based in Pune, India — crafting tactile interfaces, scalable design systems, and interactive web experiences."
    />
    <meta name="theme-color" content="#FAF9F5" />
    <meta property="og:type" content="website" />
    <meta
      property="og:title"
      content="Ajay Jachak — UI/UX Designer & Design Engineer"
    />
    <meta
      property="og:description"
      content="Tactile interfaces, scalable design systems, and interactive web experiences from Pune, India."
    />
    <meta name="twitter:card" content="summary" />
    <meta
      name="twitter:title"
      content="Ajay Jachak — UI/UX Designer & Design Engineer"
    />
    <meta
      name="twitter:description"
      content="UI/UX Designer & Design Engineer based in Pune, India."
    />
    <link
      rel="icon"
      type="image/svg+xml"
      href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='16' fill='%238BC34A' stroke='%2333691E' stroke-width='4'/%3E%3Ctext x='32' y='43' text-anchor='middle' font-family='sans-serif' font-weight='800' font-size='34' fill='%23162908'%3EA%3C/text%3E%3C/svg%3E"
    />
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Caveat:wght@600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500;600&family=Poppins:wght@500;600;700;800&display=swap"
      rel="stylesheet"
    />

    <style>
      :root {
        --paper: #faf9f5;
        --paper-card: #ffffff;
        --ink: #18181b;
        --slate: #52525b;
        --hairline: #e4e2da;
        --sage-light: #9ccc65;
        --sage: #8bc34a;
        --sage-mid: #7cb342;
        --sage-dark: #558b2f;
        --sage-deep: #33691e;
        --highlighter: #fef08a;
        --figma-blue: #0d99ff;
        --figma-red: #ff4d4f;
      }

      * {
        box-sizing: border-box;
        -webkit-tap-highlight-color: transparent;
      }

      html,
      body {
        margin: 0;
        padding: 0;
        background-color: var(--paper);
        color: var(--ink);
        font-family: "Inter", sans-serif;
        overflow-x: hidden;
        -webkit-font-smoothing: antialiased;
      }

      @media (prefers-reduced-motion: no-preference) {
        html {
          scroll-behavior: smooth;
        }
      }

      @media (hover: hover) and (pointer: fine) {
        body.custom-cursor-active,
        body.custom-cursor-active * {
          cursor: none !important;
        }
        body.custom-cursor-active input,
        body.custom-cursor-active textarea,
        body.custom-cursor-active select {
          cursor: text !important;
        }
      }

      @media (prefers-reduced-motion: reduce) {
        .buddy-eyes,
        .steam-wisp-1,
        .steam-wisp-2,
        .clay-star-badge.spinning,
        .eraser-3d:hover,
        .eraser-3d.wiggling {
          animation: none !important;
        }
        .draw-path {
          transition: none !important;
          stroke-dashoffset: 0 !important;
        }
        .case-spread,
        .notebook-card,
        .bounce-letter,
        .pantone-card,
        .mockup-layer,
        .case-notes-drawer,
        .skill-pill {
          transition: none !important;
        }
      }

      .font-heading {
        font-family: "Poppins", sans-serif;
      }
      .font-body {
        font-family: "Inter", sans-serif;
      }
      .font-hand {
        font-family: "Caveat", cursive;
      }
      .font-mono-spec {
        font-family: "JetBrains Mono", monospace;
      }

      /* Subtle Paper Grain Overlay */
      .paper-grain {
        position: fixed;
        inset: 0;
        pointer-events: none;
        z-index: 60;
        opacity: 0.036;
        background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.82' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
      }

      /* Ink Trail Canvas */
      #ink-trail-canvas {
        position: fixed;
        inset: 0;
        pointer-events: none;
        z-index: 55;
        display: none;
      }
      body.ink-trail-active #ink-trail-canvas {
        display: block;
      }

      /* Vertical Ink Scroll Progress Bar */
      .scroll-ink-track {
        position: fixed;
        top: 50%;
        right: 12px;
        transform: translateY(-50%);
        width: 4px;
        height: 150px;
        background: rgba(24, 24, 27, 0.1);
        border-radius: 999px;
        z-index: 45;
        overflow: hidden;
      }
      .scroll-ink-fill {
        width: 100%;
        height: 0%;
        background: var(--ink);
        border-radius: 999px;
        transition: height 0.08s linear;
      }

      /* ===================================================================== */
      /* FIGMA REDLINES INSPECTOR OVERLAY                                      */
      /* ===================================================================== */
      body.redlines-active {
        background-image:
          linear-gradient(
            to right,
            rgba(13, 153, 255, 0.07) 1px,
            transparent 1px
          ),
          linear-gradient(
            to bottom,
            rgba(13, 153, 255, 0.07) 1px,
            transparent 1px
          );
        background-size: 8px 8px;
      }

      .figma-spec-tag {
        display: none;
        position: absolute;
        top: -22px;
        left: 0;
        background: var(--figma-blue);
        color: #ffffff;
        font-family: "JetBrains Mono", monospace;
        font-size: 10px;
        font-weight: 500;
        padding: 2px 7px;
        border-radius: 3px;
        white-space: nowrap;
        pointer-events: none;
        z-index: 35;
        box-shadow: 0 2px 6px rgba(13, 153, 255, 0.25);
      }

      .figma-spacing-tag {
        display: none;
        position: absolute;
        bottom: -20px;
        right: 8px;
        background: var(--figma-red);
        color: #ffffff;
        font-family: "JetBrains Mono", monospace;
        font-size: 9.5px;
        font-weight: 500;
        padding: 1px 6px;
        border-radius: 3px;
        white-space: nowrap;
        pointer-events: none;
        z-index: 35;
      }

      body.redlines-active .figma-box {
        outline: 1px solid var(--figma-blue) !important;
        outline-offset: 2px;
        position: relative;
      }
      body.redlines-active .figma-spec-tag,
      body.redlines-active .figma-spacing-tag {
        display: inline-flex;
        align-items: center;
      }
      body.redlines-active .figma-box::before,
      body.redlines-active .figma-box::after {
        content: "";
        position: absolute;
        width: 6px;
        height: 6px;
        background: #ffffff;
        border: 1.5px solid var(--figma-blue);
        pointer-events: none;
        z-index: 36;
      }
      body.redlines-active .figma-box::before {
        top: -5px;
        left: -5px;
      }
      body.redlines-active .figma-box::after {
        bottom: -5px;
        right: -5px;
      }

      /* ===================================================================== */
      /* CUSTOM CHARACTER CURSOR: "INK PEN BUDDY"                              */
      /* ===================================================================== */
      #pen-buddy {
        position: fixed;
        top: 0;
        left: 0;
        width: 48px;
        height: 58px;
        pointer-events: none;
        z-index: 100;
        transform: translate3d(-120px, -120px, 0);
        will-change: transform;
        display: none;
        filter: drop-shadow(0 6px 10px rgba(24, 24, 27, 0.18));
      }

      @media (hover: hover) and (pointer: fine) {
        body.custom-cursor-active #pen-buddy {
          display: block;
        }
      }

      #pen-buddy-inner {
        width: 100%;
        height: 100%;
        transform-origin: 6px 4px;
        transition: transform 0.14s cubic-bezier(0.34, 1.56, 0.64, 1);
      }

      #pen-buddy.clicking #pen-buddy-inner {
        transform: scale(0.84, 1.12) rotate(-14deg);
      }

      #pen-buddy .buddy-sparkle {
        opacity: 0;
        transform: scale(0.3) rotate(-20deg);
        transform-origin: 40px 12px;
        transition:
          opacity 0.18s ease,
          transform 0.24s cubic-bezier(0.34, 1.56, 0.64, 1);
      }
      #pen-buddy.hovering .buddy-sparkle {
        opacity: 1;
        transform: scale(1.1) rotate(0deg);
      }
      #pen-buddy.hovering #pen-buddy-inner {
        transform: scale(1.08) translateY(-2px);
      }

      @keyframes buddyBlink {
        0%,
        91%,
        100% {
          transform: scaleY(1);
        }
        95.5% {
          transform: scaleY(0.08);
        }
      }
      .buddy-eyes {
        transform-origin: 22px 24px;
        animation: buddyBlink 3.6s infinite;
      }

      .ink-splatter-dot {
        position: fixed;
        border-radius: 50%;
        pointer-events: none;
        z-index: 99;
        background: var(--ink);
      }

      /* ===================================================================== */
      /* 6 TACTILE PINTEREST-STYLE 3D OBJECTS                                  */
      /* ===================================================================== */
      .obj-3d {
        transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
        pointer-events: auto;
        user-select: none;
      }
      .obj-3d:hover {
        transform: scale(1.07) translateY(-4px);
      }

      /* 1. Glossy 3D Clay Star Badge */
      .clay-star-badge {
        position: relative;
        width: 98px;
        height: 98px;
        display: flex;
        align-items: center;
        justify-content: center;
        filter: drop-shadow(0 14px 18px rgba(255, 77, 79, 0.24));
      }
      .clay-star-badge.spinning {
        animation: starBounceSpin 0.65s cubic-bezier(0.34, 1.56, 0.64, 1);
      }
      @keyframes starBounceSpin {
        0% {
          transform: scale(1) rotate(0deg);
        }
        45% {
          transform: scale(1.18) rotate(190deg);
        }
        100% {
          transform: scale(1) rotate(360deg);
        }
      }

      /* 2. Top-Down 3D Ceramic Coffee Mug with Steam */
      .coffee-mug-3d {
        position: relative;
        width: 86px;
        height: 86px;
        filter: drop-shadow(0 14px 18px rgba(24, 24, 27, 0.16));
      }
      @keyframes steamRise {
        0% {
          transform: translateY(6px) scaleX(0.9);
          opacity: 0;
        }
        35% {
          opacity: 0.65;
        }
        100% {
          transform: translateY(-20px) scaleX(1.2);
          opacity: 0;
        }
      }
      .steam-wisp-1 {
        animation: steamRise 2.8s infinite ease-out;
      }
      .steam-wisp-2 {
        animation: steamRise 2.8s 1.2s infinite ease-out;
      }

      /* 3. Classic 3D Pink-and-Blue Rubber Eraser */
      .eraser-3d {
        width: 96px;
        height: 44px;
        border-radius: 8px;
        display: flex;
        overflow: hidden;
        border: 1.5px solid rgba(24, 24, 27, 0.18);
        transform: rotate(-14deg);
        box-shadow:
          inset 0 3px 4px rgba(255, 255, 255, 0.55),
          inset 0 -4px 6px rgba(24, 24, 27, 0.18),
          0 8px 0 #c44558,
          0 14px 20px rgba(24, 24, 27, 0.16);
      }
      .eraser-pink {
        width: 64%;
        background: linear-gradient(
          160deg,
          #ff9aa8 0%,
          #f26b7a 65%,
          #df5365 100%
        );
        display: flex;
        align-items: center;
        justify-content: center;
        font-family: "JetBrains Mono", monospace;
        font-size: 8px;
        font-weight: 600;
        color: rgba(255, 255, 255, 0.85);
        letter-spacing: 0.08em;
      }
      .eraser-blue {
        width: 36%;
        background: linear-gradient(
          160deg,
          #6ea8fe 0%,
          #3b82f6 65%,
          #2563eb 100%
        );
        border-left: 1.5px solid rgba(255, 255, 255, 0.45);
      }
      @keyframes eraserWiggle {
        0%,
        100% {
          transform: rotate(-14deg);
        }
        25% {
          transform: rotate(-22deg) translateX(-4px);
        }
        60% {
          transform: rotate(-7deg) translateX(4px);
        }
      }
      .eraser-3d:hover,
      .eraser-3d.wiggling {
        animation: eraserWiggle 0.45s ease-in-out;
      }

      /* 4. Interactive 3D Pantone Swatch Fan */
      .pantone-fan {
        position: relative;
        width: 72px;
        height: 108px;
      }
      .pantone-card {
        position: absolute;
        inset: 0;
        background: #ffffff;
        border-radius: 7px;
        padding: 5px 5px 14px 5px;
        border: 1px solid var(--hairline);
        box-shadow: 0 8px 16px rgba(24, 24, 27, 0.12);
        transform-origin: 16px 92px;
        transition: transform 0.38s cubic-bezier(0.34, 1.56, 0.64, 1);
        display: flex;
        flex-direction: column;
        justify-content: space-between;
      }
      .pantone-swatch {
        width: 100%;
        height: 60px;
        border-radius: 4px;
      }
      .pantone-card:nth-child(1) {
        transform: rotate(-6deg);
        z-index: 1;
      }
      .pantone-card:nth-child(2) {
        transform: rotate(2deg);
        z-index: 2;
      }
      .pantone-card:nth-child(3) {
        transform: rotate(10deg);
        z-index: 3;
      }
      .pantone-card:nth-child(4) {
        transform: rotate(18deg);
        z-index: 4;
      }

      .pantone-fan:hover .pantone-card:nth-child(1),
      .pantone-fan.fanned .pantone-card:nth-child(1) {
        transform: rotate(-26deg);
      }
      .pantone-fan:hover .pantone-card:nth-child(2),
      .pantone-fan.fanned .pantone-card:nth-child(2) {
        transform: rotate(-8deg);
      }
      .pantone-fan:hover .pantone-card:nth-child(3),
      .pantone-fan.fanned .pantone-card:nth-child(3) {
        transform: rotate(10deg);
      }
      .pantone-fan:hover .pantone-card:nth-child(4),
      .pantone-fan.fanned .pantone-card:nth-child(4) {
        transform: rotate(28deg);
      }

      .pantone-rivet {
        position: absolute;
        left: 12px;
        bottom: 10px;
        width: 8px;
        height: 8px;
        border-radius: 50%;
        background: radial-gradient(circle at 35% 35%, #ffffff, #94a3b8);
        border: 1px solid rgba(24, 24, 27, 0.3);
        z-index: 10;
      }

      /* 5. Tactile 3D Acrylic Design Ruler */
      .acrylic-ruler {
        width: 196px;
        height: 36px;
        border-radius: 6px;
        background: linear-gradient(
          180deg,
          rgba(255, 255, 255, 0.78) 0%,
          rgba(226, 232, 240, 0.52) 100%
        );
        backdrop-filter: blur(6px);
        border: 1px solid rgba(24, 24, 27, 0.18);
        box-shadow:
          inset 0 2px 3px rgba(255, 255, 255, 0.9),
          inset 0 -2px 4px rgba(15, 23, 42, 0.08),
          0 10px 22px rgba(24, 24, 27, 0.12);
        transform: rotate(7deg);
        position: relative;
        overflow: hidden;
      }

      /* 6. Glossy Red Pushpin & Masking Tape */
      .pushpin-3d {
        width: 24px;
        height: 24px;
        border-radius: 50%;
        background: radial-gradient(
          circle at 32% 30%,
          #ff8a8a 0%,
          #ef4444 48%,
          #991b1b 100%
        );
        box-shadow:
          inset 0 2px 3px rgba(255, 255, 255, 0.65),
          0 5px 8px rgba(24, 24, 27, 0.28),
          0 2px 2px rgba(24, 24, 27, 0.35);
        position: relative;
      }
      .pushpin-3d::after {
        content: "";
        position: absolute;
        top: 5px;
        left: 6px;
        width: 6px;
        height: 4px;
        border-radius: 50%;
        background: rgba(255, 255, 255, 0.7);
        transform: rotate(-25deg);
      }

      .masking-tape {
        position: absolute;
        width: 96px;
        height: 26px;
        background: rgba(254, 240, 138, 0.62);
        border-left: 1px dashed rgba(24, 24, 27, 0.12);
        border-right: 1px dashed rgba(24, 24, 27, 0.12);
        box-shadow: 0 2px 6px rgba(24, 24, 27, 0.06);
        backdrop-filter: blur(1px);
        pointer-events: none;
      }

      /* ===================================================================== */
      /* TACTILE 3D SAGE-GREEN MECHANICAL KEYCAPS                              */
      /* ===================================================================== */
      .keycap-btn {
        position: relative;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        width: 4.35rem;
        height: 4.35rem;
        border-radius: 14px;
        border: 1px solid rgba(51, 105, 30, 0.45);
        background: linear-gradient(
          155deg,
          var(--sage-light) 0%,
          var(--sage) 52%,
          var(--sage-mid) 100%
        );
        color: #162908;
        font-family: "Poppins", sans-serif;
        font-weight: 800;
        font-size: 1.55rem;
        user-select: none;
        box-shadow:
          inset 0 2px 3px rgba(255, 255, 255, 0.58),
          inset 0 -3px 5px rgba(51, 105, 30, 0.32),
          0 6px 0 var(--sage-dark),
          0 8px 0 var(--sage-deep),
          0 14px 24px rgba(24, 24, 27, 0.16);
        transition:
          transform 0.08s ease,
          box-shadow 0.08s ease;
      }
      @media (min-width: 640px) {
        .keycap-btn {
          width: 5.35rem;
          height: 5.35rem;
          font-size: 1.9rem;
          border-radius: 16px;
        }
      }
      .keycap-btn::before {
        content: "";
        position: absolute;
        inset: 6px 7px 9px 7px;
        border-radius: 9px;
        background: linear-gradient(
          145deg,
          rgba(85, 139, 47, 0.24),
          rgba(255, 255, 255, 0.26)
        );
        pointer-events: none;
      }
      .keycap-btn span {
        position: relative;
        z-index: 2;
        transform: translateY(-2px);
      }
      .keycap-btn:hover {
        transform: translateY(-2px);
        box-shadow:
          inset 0 2px 3px rgba(255, 255, 255, 0.68),
          inset 0 -3px 5px rgba(51, 105, 30, 0.32),
          0 8px 0 var(--sage-dark),
          0 10px 0 var(--sage-deep),
          0 18px 28px rgba(24, 24, 27, 0.18);
      }
      .keycap-btn:active,
      .keycap-btn.pressed {
        transform: translateY(6px);
        box-shadow:
          inset 0 2px 4px rgba(51, 105, 30, 0.4),
          0 1px 0 var(--sage-dark),
          0 2px 0 var(--sage-deep),
          0 4px 8px rgba(24, 24, 27, 0.14);
      }

      .keycap-mini-green {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: 0.45rem;
        padding: 0.65rem 1.25rem;
        border-radius: 10px;
        border: 1px solid rgba(51, 105, 30, 0.42);
        background: linear-gradient(
          155deg,
          var(--sage-light) 0%,
          var(--sage) 55%,
          var(--sage-mid) 100%
        );
        color: #162908;
        font-family: "Poppins", sans-serif;
        font-weight: 600;
        font-size: 0.82rem;
        user-select: none;
        box-shadow:
          inset 0 1px 2px rgba(255, 255, 255, 0.58),
          0 4px 0 var(--sage-dark),
          0 8px 16px rgba(24, 24, 27, 0.12);
        transition:
          transform 0.08s ease,
          box-shadow 0.08s ease;
      }
      .keycap-mini-green:hover {
        transform: translateY(-1px);
      }
      .keycap-mini-green:active {
        transform: translateY(3px);
        box-shadow:
          inset 0 1px 2px rgba(51, 105, 30, 0.35),
          0 1px 0 var(--sage-dark),
          0 2px 5px rgba(24, 24, 27, 0.1);
      }

      /* ===================================================================== */
      /* EDITORIAL CASE STUDY SPREADS & NOTEBOOK STICKY CARDS                  */
      /* ===================================================================== */
      .case-spread {
        position: relative;
        background: var(--paper-card);
        border: 1.5px solid var(--hairline);
        border-radius: 18px;
        box-shadow: 0 16px 40px rgba(24, 24, 27, 0.06);
        transition:
          transform 0.32s cubic-bezier(0.22, 1, 0.36, 1),
          box-shadow 0.32s ease;
      }
      .case-spread:hover {
        transform: translateY(-3px);
        box-shadow: 0 22px 48px rgba(24, 24, 27, 0.09);
      }

      .mockup-stage {
        position: relative;
        overflow: hidden;
        border-radius: 12px;
        border: 1px solid var(--hairline);
        background: var(--paper);
      }
      .mockup-layer {
        transition:
          opacity 0.32s ease,
          transform 0.32s ease;
      }
      .mockup-layer.is-hidden {
        opacity: 0;
        pointer-events: none;
        position: absolute;
        inset: 0;
        transform: scale(0.985);
      }

      .case-notes-drawer {
        display: grid;
        grid-template-rows: 0fr;
        transition: grid-template-rows 0.32s cubic-bezier(0.16, 1, 0.3, 1);
      }
      .case-notes-drawer.open {
        grid-template-rows: 1fr;
      }
      .case-notes-inner {
        overflow: hidden;
      }

      /* Notebook-grid sticky-note cards */
      .notebook-card {
        position: relative;
        background-color: #ffffff;
        background-image:
          linear-gradient(
            to right,
            rgba(24, 24, 27, 0.045) 1px,
            transparent 1px
          ),
          linear-gradient(
            to bottom,
            rgba(24, 24, 27, 0.045) 1px,
            transparent 1px
          );
        background-size: 20px 20px;
        border: 1.5px solid var(--hairline);
        border-radius: 14px;
        box-shadow: 0 10px 26px rgba(24, 24, 27, 0.055);
        transition:
          transform 0.28s cubic-bezier(0.34, 1.56, 0.64, 1),
          box-shadow 0.28s ease;
      }
      .notebook-card:hover {
        transform: rotate(0deg) translateY(-4px) !important;
        box-shadow: 0 18px 36px rgba(24, 24, 27, 0.09);
      }

      /* Skill Pill Yellow Marker Highlight */
      .skill-pill {
        position: relative;
        display: inline-block;
        padding: 4px 11px;
        border-radius: 999px;
        font-size: 0.78rem;
        font-weight: 500;
        color: var(--ink);
        background: rgba(250, 249, 245, 0.92);
        border: 1px solid var(--hairline);
        cursor: pointer;
        transition:
          background-color 0.2s ease,
          border-color 0.2s ease,
          transform 0.2s ease;
      }
      .skill-pill:focus-visible {
        outline: 2px solid var(--figma-blue);
        outline-offset: 2px;
      }
      .skill-pill.highlighted {
        background-color: var(--highlighter);
        border-color: #eab308;
        transform: translateY(-2px);
      }

      /* Nav underline doodle */
      .nav-link {
        position: relative;
        padding-bottom: 3px;
      }
      .nav-link svg {
        position: absolute;
        left: 0;
        bottom: -2px;
        width: 100%;
        height: 5px;
        overflow: visible;
      }
      .nav-link svg path {
        stroke-dasharray: 120;
        stroke-dashoffset: 120;
        transition: stroke-dashoffset 0.3s ease;
      }
      .nav-link:hover svg path {
        stroke-dashoffset: 0;
      }

      .bounce-letter {
        display: inline-block;
        transition:
          transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1),
          color 0.2s ease;
      }
      .bounce-letter:hover {
        transform: translateY(-6px) rotate(var(--hover-rot, -5deg));
        color: var(--sage-dark);
      }

      .draw-path {
        stroke-dasharray: 1;
        stroke-dashoffset: 1;
        transition: stroke-dashoffset 1.05s cubic-bezier(0.22, 1, 0.36, 1);
      }
      .draw-path.drawn {
        stroke-dashoffset: 0;
      }

      /* Mobile Navigation Drawer */
      .mobile-nav-drawer {
        display: grid;
        grid-template-rows: 0fr;
        transition: grid-template-rows 0.26s cubic-bezier(0.16, 1, 0.3, 1);
      }
      .mobile-nav-drawer.open {
        grid-template-rows: 1fr;
      }
      .mobile-nav-inner {
        overflow: hidden;
      }

      /* Subtle WebGL layering (kept cleanly under fixed header) */
      #gl {
        position: fixed;
        inset: 0;
        width: 100%;
        height: 100%;
        pointer-events: none;
        z-index: 40;
      }

      /* Postcard Airmail Border */
      .airmail-card {
        background: #ffffff;
        border: 2px dashed rgba(24, 24, 27, 0.22);
        box-shadow: 0 18px 44px rgba(24, 24, 27, 0.06);
      }

      .postage-stamp {
        background: var(--paper);
        border: 1.5px dashed rgba(24, 24, 27, 0.32);
        box-shadow:
          inset 0 0 0 3px var(--paper),
          inset 0 0 0 4px rgba(24, 24, 27, 0.14);
      }

      .sent-stamp {
        opacity: 0;
        transform: scale(2.1) rotate(-18deg);
        pointer-events: none;
        transition:
          opacity 0.2s ease,
          transform 0.32s cubic-bezier(0.22, 1, 0.36, 1);
      }
      .sent-stamp.stamped {
        opacity: 0.94;
        transform: scale(1) rotate(-10deg);
      }

      .ink-confetti {
        position: fixed;
        pointer-events: none;
        z-index: 75;
        font-family: "Caveat", cursive;
        font-weight: 700;
        font-size: 1.35rem;
        will-change: transform, opacity;
      }

      #toast-msg {
        position: fixed;
        bottom: 24px;
        left: 50%;
        transform: translateX(-50%) translateY(80px);
        background: var(--ink);
        color: var(--paper);
        font-family: "Inter", sans-serif;
        font-size: 12px;
        font-weight: 500;
        padding: 9px 18px;
        border-radius: 999px;
        box-shadow: 0 10px 24px rgba(24, 24, 27, 0.2);
        z-index: 110;
        opacity: 0;
        pointer-events: none;
        transition:
          transform 0.28s cubic-bezier(0.34, 1.56, 0.64, 1),
          opacity 0.22s ease;
      }
      #toast-msg.show {
        transform: translateX(-50%) translateY(0);
        opacity: 1;
      }
    </style>
  </head>
  <body
    class="custom-cursor-active selection:bg-[#FEF08A] selection:text-[#18181B]"
  >
    <div class="paper-grain" aria-hidden="true"></div>
    <canvas id="ink-trail-canvas" aria-hidden="true"></canvas>
    <div id="toast-msg" role="status" aria-live="polite">Copied</div>

    <!-- Vertical Ink Scroll Progress Bar -->
    <div class="scroll-ink-track hidden sm:block" aria-hidden="true">
      <div id="scroll-ink-fill" class="scroll-ink-fill"></div>
    </div>

    <!-- ===================================================================== -->
    <!-- CUSTOM CHARACTER CURSOR: "INK PEN BUDDY"                              -->
    <!-- ===================================================================== -->
    <div id="pen-buddy" aria-hidden="true">
      <div id="pen-buddy-inner">
        <svg viewBox="0 0 54 62" fill="none" xmlns="http://www.w3.org/2000/svg">
          <!-- Excited Hover Sparkle -->
          <g class="buddy-sparkle">
            <path
              d="M41 4 L43 10 L49 12 L43 14 L41 20 L39 14 L33 12 L39 10 Z"
              fill="#FEF08A"
              stroke="#18181B"
              stroke-width="1.4"
              stroke-linejoin="round"
            />
          </g>
          <!-- Plump Cream & Charcoal Fountain-Pen Nib Buddy -->
          <g transform="rotate(-34 22 30)">
            <!-- Nib Tip -->
            <path
              d="M22 2 L15.5 15 H28.5 L22 2 Z"
              fill="#FAF9F5"
              stroke="#18181B"
              stroke-width="2"
              stroke-linejoin="round"
            />
            <path
              d="M22 2 V11"
              stroke="#18181B"
              stroke-width="1.5"
              stroke-linecap="round"
            />
            <circle cx="22" cy="11" r="1.4" fill="#18181B" />
            <!-- Plump Cream Body -->
            <rect
              x="14"
              y="15"
              width="16"
              height="28"
              rx="6"
              fill="#FAF9F5"
              stroke="#18181B"
              stroke-width="2"
            />
            <!-- Charcoal Collar & Cap -->
            <rect x="14" y="37" width="16" height="6" fill="#18181B" />
            <path
              d="M14 43 H30 V47.5 C30 51 26.5 53 22 53 C17.5 53 14 51 14 47.5 V43 Z"
              fill="#8BC34A"
              stroke="#18181B"
              stroke-width="2"
            />
            <!-- Expressive Eyes -->
            <g class="buddy-eyes">
              <circle
                cx="19"
                cy="25"
                r="2.7"
                fill="#FFFFFF"
                stroke="#18181B"
                stroke-width="1.2"
              />
              <circle
                cx="25.5"
                cy="25"
                r="2.7"
                fill="#FFFFFF"
                stroke="#18181B"
                stroke-width="1.2"
              />
              <circle
                class="buddy-pupil"
                cx="19"
                cy="25"
                r="1.25"
                fill="#18181B"
              />
              <circle
                class="buddy-pupil"
                cx="25.5"
                cy="25"
                r="1.25"
                fill="#18181B"
              />
            </g>
            <!-- Little Smile -->
            <path
              d="M20.2 30.2 Q22.2 32.4 24.4 30.2"
              stroke="#18181B"
              stroke-width="1.35"
              stroke-linecap="round"
            />
          </g>
        </svg>
      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- FIXED MINIMALIST TOP NAVIGATION BAR                                   -->
    <!-- ===================================================================== -->
    <header
      class="fixed top-0 left-0 right-0 z-50 bg-[#FAF9F5]/90 backdrop-blur-md border-b border-[#E4E2DA]"
    >
      <div
        class="max-w-6xl mx-auto px-5 sm:px-8 h-16 flex items-center justify-between gap-4"
      >
        <a
          href="#hero"
          class="font-hand font-bold text-3xl text-[#18181B] tracking-tight hover:text-[#33691E] transition"
        >
          Ajay.
        </a>

        <nav
          aria-label="Primary navigation"
          class="hidden md:flex items-center gap-8 text-sm font-medium text-[#18181B]"
        >
          <a href="#work" class="nav-link">
            Work
            <svg viewBox="0 0 60 8" fill="none">
              <path
                d="M2 5 Q 15 1, 30 5 T 58 4"
                stroke="#18181B"
                stroke-width="1.8"
                stroke-linecap="round"
              />
            </svg>
          </a>
          <a href="#craft" class="nav-link">
            Craft
            <svg viewBox="0 0 60 8" fill="none">
              <path
                d="M2 5 Q 15 1, 30 5 T 58 4"
                stroke="#18181B"
                stroke-width="1.8"
                stroke-linecap="round"
              />
            </svg>
          </a>
          <a href="#journey" class="nav-link">
            Journey
            <svg viewBox="0 0 60 8" fill="none">
              <path
                d="M2 5 Q 15 1, 30 5 T 58 4"
                stroke="#18181B"
                stroke-width="1.8"
                stroke-linecap="round"
              />
            </svg>
          </a>
          <a href="#contact" class="nav-link">
            Contact
            <svg viewBox="0 0 60 8" fill="none">
              <path
                d="M2 5 Q 15 1, 30 5 T 58 4"
                stroke="#18181B"
                stroke-width="1.8"
                stroke-linecap="round"
              />
            </svg>
          </a>
        </nav>

        <!-- Interactive Toggle Pills: Redlines, Ink Trail, Sound & Mobile Menu -->
        <div class="flex items-center gap-1.5 sm:gap-2">
          <button
            id="redlines-toggle"
            type="button"
            aria-pressed="false"
            class="text-xs font-medium px-2.5 sm:px-3 py-1.5 rounded-full border border-[#E4E2DA] bg-white text-[#18181B] hover:border-[#0D99FF] transition flex items-center gap-1.5"
            title="Toggle Figma Redlines Inspector"
          >
            <span
              id="redlines-dot"
              class="w-2 h-2 rounded-full bg-[#0D99FF]/35 transition"
            ></span>
            <span>Redlines</span>
          </button>

          <button
            id="ink-trail-toggle"
            type="button"
            aria-pressed="false"
            class="text-xs font-medium px-2.5 sm:px-3 py-1.5 rounded-full border border-[#E4E2DA] bg-white text-[#18181B] hover:border-[#18181B] transition flex items-center gap-1.5"
            title="Toggle Hand-Drawn Ink Trail"
          >
            <span
              id="ink-trail-dot"
              class="w-2 h-2 rounded-full bg-[#18181B]/25 transition"
            ></span>
            <span class="hidden sm:inline">Ink Trail</span>
            <span class="sm:hidden">Ink</span>
          </button>

          <button
            id="sound-toggle"
            type="button"
            aria-pressed="true"
            aria-label="Toggle click sound effects"
            title="Sound effects ON"
            class="w-8 h-8 rounded-full border border-[#E4E2DA] bg-white text-[#18181B] hover:border-[#18181B] transition inline-flex items-center justify-center"
          >
            <svg
              id="sound-icon-on"
              class="w-3.5 h-3.5"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              aria-hidden="true"
            >
              <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
              <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
              <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
            </svg>
            <svg
              id="sound-icon-off"
              class="w-3.5 h-3.5 hidden"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              aria-hidden="true"
            >
              <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
              <line x1="23" y1="9" x2="17" y2="15"></line>
              <line x1="17" y1="9" x2="23" y2="15"></line>
            </svg>
          </button>

          <button
            id="mobile-menu-toggle"
            type="button"
            aria-expanded="false"
            aria-controls="mobile-nav-drawer"
            aria-label="Toggle navigation menu"
            class="md:hidden w-8 h-8 rounded-full border border-[#E4E2DA] bg-white text-[#18181B] hover:border-[#18181B] transition inline-flex items-center justify-center"
          >
            <svg
              class="w-4 h-4"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              aria-hidden="true"
            >
              <line x1="4" y1="7" x2="20" y2="7"></line>
              <line x1="4" y1="12" x2="20" y2="12"></line>
              <line x1="4" y1="17" x2="20" y2="17"></line>
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div id="mobile-nav-drawer" class="mobile-nav-drawer md:hidden">
        <div class="mobile-nav-inner">
          <nav
            aria-label="Mobile navigation"
            class="px-5 py-3 border-t border-[#E4E2DA] bg-[#FAF9F5] flex items-center justify-between gap-2 text-sm font-medium text-[#18181B]"
          >
            <a
              href="#work"
              class="mobile-nav-link px-2 py-1.5 rounded-lg hover:bg-white transition"
              >Work</a
            >
            <a
              href="#craft"
              class="mobile-nav-link px-2 py-1.5 rounded-lg hover:bg-white transition"
              >Craft</a
            >
            <a
              href="#journey"
              class="mobile-nav-link px-2 py-1.5 rounded-lg hover:bg-white transition"
              >Journey</a
            >
            <a
              href="#contact"
              class="mobile-nav-link px-2 py-1.5 rounded-lg hover:bg-white transition"
              >Contact</a
            >
          </nav>
        </div>
      </div>
    </header>

    <main>
      <!-- =================================================================== -->
      <!-- SECTION 1: HERO & MULTI-LAYER PARALLAX + 6 TACTILE 3D OBJECTS       -->
      <!-- =================================================================== -->
      <section
        id="hero"
        class="relative min-h-screen pt-28 pb-24 px-5 sm:px-8 flex flex-col items-center justify-center overflow-hidden"
      >
        <!-- Floating Tactile 3D Objects Layer -->
        <div
          class="pointer-events-none absolute inset-0 max-w-6xl mx-auto"
          aria-hidden="true"
        >
          <!-- 3D Object 1: Glossy 3D Clay Star Badge -->
          <div
            class="parallax-el absolute top-24 left-4 sm:left-10 z-10 hidden sm:block"
            data-scroll-speed="-0.12"
            data-depth="20"
          >
            <div
              id="clay-star"
              class="obj-3d clay-star-badge"
              title="Click to spin!"
            >
              <svg
                class="absolute inset-0 w-full h-full"
                viewBox="0 0 120 120"
                fill="none"
              >
                <defs>
                  <radialGradient id="clayStarGrad" cx="34%" cy="28%" r="72%">
                    <stop offset="0%" stop-color="#FF9B8A" />
                    <stop offset="55%" stop-color="#FF4D4F" />
                    <stop offset="100%" stop-color="#B91C1C" />
                  </radialGradient>
                </defs>
                <path
                  d="M60 8 L73 29 L97 23 L91 47 L112 60 L91 73 L97 97 L73 91 L60 112 L47 91 L23 97 L29 73 L8 60 L29 47 L23 23 L47 29 Z"
                  fill="url(#clayStarGrad)"
                  stroke="#FAF9F5"
                  stroke-width="2"
                  stroke-linejoin="round"
                />
                <ellipse
                  cx="46"
                  cy="35"
                  rx="12"
                  ry="5"
                  fill="rgba(255,255,255,0.38)"
                  transform="rotate(-24 46 35)"
                />
              </svg>
              <div class="relative z-10 text-center leading-tight -rotate-6">
                <span
                  class="block text-[9px] font-mono-spec font-semibold tracking-wider text-white/95"
                  >UI / UX</span
                >
                <span
                  class="block font-heading font-extrabold text-xs text-[#FEF08A]"
                  >2026</span
                >
              </div>
            </div>
          </div>

          <!-- 3D Object 2: Top-Down 3D Ceramic Coffee Mug with Animated Steam -->
          <div
            class="parallax-el absolute top-28 right-5 sm:right-12 z-10 hidden md:block"
            data-scroll-speed="0.1"
            data-depth="-18"
          >
            <div class="obj-3d coffee-mug-3d" title="Fresh design fuel">
              <svg viewBox="0 0 100 100" fill="none">
                <!-- Mug Handle -->
                <rect
                  x="74"
                  y="42"
                  width="18"
                  height="14"
                  rx="7"
                  fill="#FAF9F5"
                  stroke="#18181B"
                  stroke-width="2.2"
                />
                <!-- Ceramic Rim -->
                <circle
                  cx="46"
                  cy="50"
                  r="34"
                  fill="#FFFFFF"
                  stroke="#18181B"
                  stroke-width="2.2"
                />
                <circle
                  cx="46"
                  cy="50"
                  r="27"
                  fill="#F4F1EA"
                  stroke="#E4E2DA"
                  stroke-width="1.5"
                />
                <!-- Rich Espresso Surface -->
                <circle cx="46" cy="50" r="24" fill="#4A2E1B" />
                <!-- Latte Art Heart -->
                <path
                  d="M46 58 C46 58 36 51 36 45 C36 42 38.5 40 41 40 C43 40 44.8 41.2 46 43 C47.2 41.2 49 40 51 40 C53.5 40 56 42 56 45 C56 51 46 58 46 58 Z"
                  fill="#EFE4D2"
                  fill-opacity="0.88"
                />
                <!-- Animated Steam Wisps -->
                <path
                  class="steam-wisp-1"
                  d="M38 26 Q34 18 40 10"
                  stroke="#18181B"
                  stroke-opacity="0.35"
                  stroke-width="2"
                  stroke-linecap="round"
                />
                <path
                  class="steam-wisp-2"
                  d="M52 24 Q56 16 50 8"
                  stroke="#18181B"
                  stroke-opacity="0.3"
                  stroke-width="2"
                  stroke-linecap="round"
                />
              </svg>
            </div>
          </div>

          <!-- 3D Object 3: Classic Pink-and-Blue Rubber Eraser -->
          <div
            class="parallax-el absolute bottom-28 left-8 sm:left-16 z-10 hidden md:block"
            data-scroll-speed="0.14"
            data-depth="16"
          >
            <div id="rubber-eraser" class="obj-3d eraser-3d" title="Wiggle me!">
              <div class="eraser-pink">ERASE</div>
              <div class="eraser-blue"></div>
            </div>
          </div>

          <!-- 3D Object 4: Interactive 3D Pantone Swatch Fan -->
          <div
            class="parallax-el absolute bottom-24 right-8 sm:right-16 z-10 hidden sm:block"
            data-scroll-speed="-0.1"
            data-depth="-22"
          >
            <div class="obj-3d flex flex-col items-center">
              <div
                id="pantone-fan"
                class="pantone-fan"
                title="Click or hover to fan swatches"
              >
                <div class="pantone-card">
                  <div class="pantone-swatch" style="background: #18181b"></div>
                  <span class="font-mono-spec text-[7.5px] text-[#52525B]"
                    >#18181B</span
                  >
                </div>
                <div class="pantone-card">
                  <div class="pantone-swatch" style="background: #fef08a"></div>
                  <span class="font-mono-spec text-[7.5px] text-[#52525B]"
                    >#FEF08A</span
                  >
                </div>
                <div class="pantone-card">
                  <div class="pantone-swatch" style="background: #8bc34a"></div>
                  <span class="font-mono-spec text-[7.5px] text-[#52525B]"
                    >#8BC34A</span
                  >
                </div>
                <div class="pantone-card">
                  <div class="pantone-swatch" style="background: #0d99ff"></div>
                  <span class="font-mono-spec text-[7.5px] text-[#52525B]"
                    >#0D99FF</span
                  >
                </div>
                <div class="pantone-rivet"></div>
              </div>
            </div>
          </div>

          <!-- 3D Object 5: Tactile 3D Acrylic Design Ruler -->
          <div
            class="parallax-el absolute bottom-10 left-1/2 -translate-x-1/2 z-10 hidden lg:block"
            data-scroll-speed="0.06"
            data-depth="12"
          >
            <div
              class="obj-3d acrylic-ruler flex items-end px-3 pb-1"
              title="8pt Grid Ruler"
            >
              <svg class="w-full h-full" viewBox="0 0 180 28" fill="none">
                <path
                  d="M6 28 V14 M14 28 V20 M22 28 V16 M30 28 V20 M38 28 V12 M46 28 V20 M54 28 V16 M62 28 V20 M70 28 V12 M78 28 V20 M86 28 V16 M94 28 V20 M102 28 V12 M110 28 V20 M118 28 V16 M126 28 V20 M134 28 V12 M142 28 V20 M150 28 V16 M158 28 V20 M166 28 V12"
                  stroke="#18181B"
                  stroke-opacity="0.55"
                  stroke-width="1.2"
                />
                <text
                  x="4"
                  y="10"
                  fill="#18181B"
                  fill-opacity="0.6"
                  font-family="JetBrains Mono, monospace"
                  font-size="7"
                >
                  0
                </text>
                <text
                  x="34"
                  y="10"
                  fill="#18181B"
                  fill-opacity="0.6"
                  font-family="JetBrains Mono, monospace"
                  font-size="7"
                >
                  16
                </text>
                <text
                  x="66"
                  y="10"
                  fill="#18181B"
                  fill-opacity="0.6"
                  font-family="JetBrains Mono, monospace"
                  font-size="7"
                >
                  32
                </text>
                <text
                  x="98"
                  y="10"
                  fill="#18181B"
                  fill-opacity="0.6"
                  font-family="JetBrains Mono, monospace"
                  font-size="7"
                >
                  48
                </text>
                <text
                  x="130"
                  y="10"
                  fill="#18181B"
                  fill-opacity="0.6"
                  font-family="JetBrains Mono, monospace"
                  font-size="7"
                >
                  64px
                </text>
              </svg>
            </div>
          </div>
        </div>

        <!-- Hero Core Typography & Keycaps -->
        <div class="relative z-10 max-w-4xl mx-auto text-center">
          <div class="figma-box inline-block px-3 py-2 mb-6">
            <span class="figma-spec-tag">H1 · Poppins 800 · 84px / 0.96</span>
            <span class="figma-spacing-tag">mb: 24px</span>

            <h1
              aria-label="The Art of Designing"
              class="font-heading font-extrabold tracking-tight text-[#18181B] leading-[0.96] select-none"
            >
              <div
                aria-hidden="true"
                class="text-xl sm:text-2xl md:text-3xl mb-1.5 tracking-wide text-[#52525B] font-semibold"
              >
                <span class="bounce-letter" style="--hover-rot: -6deg">T</span
                ><span class="bounce-letter" style="--hover-rot: 4deg">H</span
                ><span class="bounce-letter" style="--hover-rot: -4deg">E</span>
              </div>

              <div
                aria-hidden="true"
                class="text-5xl sm:text-7xl md:text-[5.25rem] flex items-center justify-center flex-wrap gap-x-3 sm:gap-x-5"
              >
                <span>
                  <span
                    class="bounce-letter -rotate-2"
                    style="--hover-rot: -8deg"
                    >A</span
                  ><span
                    class="bounce-letter translate-y-1 rotate-2"
                    style="--hover-rot: 6deg"
                    >R</span
                  ><span
                    class="bounce-letter -rotate-1"
                    style="--hover-rot: -5deg"
                    >T</span
                  >
                </span>
                <span class="inline-flex items-center">
                  <span
                    class="bounce-letter inline-flex items-center justify-center"
                    style="--hover-rot: 5deg"
                  >
                    <svg
                      class="w-[0.8em] h-[0.8em] inline-block"
                      viewBox="0 0 72 72"
                      fill="none"
                    >
                      <circle
                        cx="36"
                        cy="36"
                        r="27"
                        stroke="#18181B"
                        stroke-width="9.5"
                        fill="#FFFFFF"
                      />
                      <circle
                        cx="28"
                        cy="35"
                        r="6.5"
                        fill="#FAF9F5"
                        stroke="#18181B"
                        stroke-width="1.8"
                      />
                      <circle
                        cx="44"
                        cy="35"
                        r="6.5"
                        fill="#FAF9F5"
                        stroke="#18181B"
                        stroke-width="1.8"
                      />
                      <circle
                        class="eye-pupil-l"
                        cx="28"
                        cy="35"
                        r="3.2"
                        fill="#18181B"
                      />
                      <circle
                        class="eye-pupil-r"
                        cx="44"
                        cy="35"
                        r="3.2"
                        fill="#18181B"
                      />
                    </svg> </span
                  ><span
                    class="bounce-letter rotate-2"
                    style="--hover-rot: -6deg"
                    >F</span
                  >
                </span>
              </div>

              <div
                aria-hidden="true"
                class="relative inline-block text-5xl sm:text-7xl md:text-[5.25rem] mt-1 px-2"
              >
                <svg
                  class="absolute inset-0 w-full h-full -z-10 pointer-events-none"
                  viewBox="0 0 560 95"
                  preserveAspectRatio="none"
                  fill="none"
                >
                  <path
                    class="draw-path"
                    pathLength="1"
                    d="M12 68 C 140 56, 380 52, 548 63"
                    stroke="#FEF08A"
                    stroke-width="32"
                    stroke-linecap="round"
                  />
                </svg>
                <span class="bounce-letter rotate-1" style="--hover-rot: -6deg"
                  >D</span
                ><span
                  class="bounce-letter -translate-y-0.5 -rotate-1"
                  style="--hover-rot: 6deg"
                  >E</span
                ><span class="bounce-letter rotate-1" style="--hover-rot: -5deg"
                  >S</span
                ><span
                  class="bounce-letter translate-y-0.5 -rotate-1"
                  style="--hover-rot: 7deg"
                  >I</span
                ><span class="bounce-letter rotate-1" style="--hover-rot: -5deg"
                  >G</span
                ><span
                  class="bounce-letter -translate-y-0.5 -rotate-1"
                  style="--hover-rot: 5deg"
                  >N</span
                ><span class="bounce-letter rotate-1" style="--hover-rot: -6deg"
                  >I</span
                ><span class="bounce-letter -rotate-1" style="--hover-rot: 6deg"
                  >N</span
                ><span class="bounce-letter rotate-1" style="--hover-rot: -5deg"
                  >G</span
                >
              </div>
            </h1>
          </div>

          <!-- Centerpiece: "WHO" -> [ A ][ J ][ A ][ Y ] -> "DESIGNS" -->
          <div class="relative mt-5 mb-9 inline-flex flex-col items-center">
            <div class="self-start -ml-2 sm:-ml-10 mb-1 flex items-end gap-1">
              <span
                class="font-hand font-bold text-3xl sm:text-4xl text-[#18181B] -rotate-6 inline-block"
                >WHO</span
              >
              <svg
                class="w-11 h-9 sm:w-12 sm:h-11 text-[#18181B] translate-y-2.5"
                viewBox="0 0 64 54"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <path
                  class="draw-path"
                  pathLength="1"
                  d="M8 6 C 2 24, 18 42, 46 44"
                />
                <path
                  class="draw-path"
                  pathLength="1"
                  d="M38 38 L48 44 L39 50"
                />
              </svg>
            </div>

            <div
              id="keycap-row"
              class="figma-box flex items-center justify-center gap-3 sm:gap-4 my-2 p-2 rounded-2xl"
            >
              <span class="figma-spec-tag"
                >Auto Layout · Horizontal · Gap 16px</span
              >
              <button
                type="button"
                class="keycap-btn"
                data-key="a"
                data-idx="0"
                aria-label="Press key A"
              >
                <span>A</span>
              </button>
              <button
                type="button"
                class="keycap-btn"
                data-key="j"
                data-idx="1"
                aria-label="Press key J"
              >
                <span>J</span>
              </button>
              <button
                type="button"
                class="keycap-btn"
                data-key="a"
                data-idx="2"
                aria-label="Press key A"
              >
                <span>A</span>
              </button>
              <button
                type="button"
                class="keycap-btn"
                data-key="y"
                data-idx="3"
                aria-label="Press key Y"
              >
                <span>Y</span>
              </button>
            </div>

            <div class="w-full flex items-start justify-between mt-2 px-1">
              <span
                id="status-badge"
                class="font-hand text-xl text-[#52525B] pt-2"
              >
                click or type A · J · A · Y
              </span>

              <div class="flex items-start gap-1 -mr-2 sm:-mr-10 -mt-2">
                <svg
                  class="w-10 h-10 sm:w-12 sm:h-11 text-[#18181B]"
                  viewBox="0 0 60 54"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path
                    class="draw-path"
                    pathLength="1"
                    d="M12 6 C 36 10, 48 26, 40 46"
                  />
                  <path
                    class="draw-path"
                    pathLength="1"
                    d="M34 39 L40 48 L48 41"
                  />
                </svg>
                <span
                  class="font-hand font-bold text-3xl sm:text-4xl text-[#18181B] rotate-6 mt-5 inline-block"
                  >DESIGNS</span
                >
              </div>
            </div>
          </div>

          <p
            class="max-w-xl mx-auto text-sm sm:text-base text-[#52525B] leading-relaxed"
          >
            UI/UX Designer &amp; Design Engineer based in Pune, India — crafting
            tactile interfaces, scalable design systems, and interactive web
            experiences.
          </p>
        </div>
      </section>

      <!-- =================================================================== -->
      <!-- SECTION 2: FLAGSHIP CASE STUDIES (#work — 2 VERTICAL SPREADS)       -->
      <!-- =================================================================== -->
      <section
        id="work"
        class="scroll-mt-16 py-24 sm:py-28 px-5 sm:px-8 max-w-5xl mx-auto border-t border-[#E4E2DA]"
      >
        <div
          class="mb-14 flex flex-col sm:flex-row sm:items-end justify-between gap-4"
        >
          <div class="relative inline-block">
            <h2
              class="font-heading font-bold text-3xl sm:text-4xl tracking-tight text-[#18181B] relative z-10 px-2"
            >
              Selected Case Studies
            </h2>
            <!-- Hand-drawn oval circle around title -->
            <svg
              class="absolute -inset-x-3 -inset-y-2 w-[calc(100%+24px)] h-[calc(100%+16px)] pointer-events-none"
              viewBox="0 0 360 72"
              fill="none"
              preserveAspectRatio="none"
            >
              <path
                class="draw-path"
                pathLength="1"
                d="M18 42 C 14 14, 110 6, 196 8 C 295 10, 352 22, 344 46 C 336 66, 232 68, 148 66 C 58 64, 16 56, 26 34"
                stroke="#8BC34A"
                stroke-width="2.6"
                stroke-linecap="round"
              />
            </svg>
          </div>
          <span class="font-hand text-2xl text-[#52525B] -rotate-2">
            quality over quantity — 2 deep dives ↓
          </span>
        </div>

        <div class="space-y-16">
          <!-- =============================================================== -->
          <!-- CASE STUDY 01: TRISHUL FITNESS CLUB                             -->
          <!-- =============================================================== -->
          <article class="case-spread figma-box p-6 sm:p-10">
            <span class="figma-spec-tag"
              >Case Spread 01 · Padding 40px · Radius 18px</span
            >
            <span class="figma-spacing-tag">mb: 64px</span>

            <!-- Masking Tape & Glossy Red Pushpin (3D Object 6) -->
            <div class="masking-tape -top-3 left-10 -rotate-3"></div>
            <div
              class="pushpin-3d absolute -top-3 right-8 sm:right-12"
              title="Pinned case study"
            ></div>

            <!-- Header + High-Fi / Wireframe Toggle -->
            <div
              class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6"
            >
              <div>
                <span class="font-mono-spec text-xs text-[#52525B]"
                  >01 // BRAND IDENTITY, UI/UX DESIGN &amp; WEB
                  ENGINEERING</span
                >
                <h3
                  class="font-heading font-bold text-2xl sm:text-3xl text-[#18181B] mt-1"
                >
                  Trishul Fitness Club
                </h3>
              </div>

              <div
                class="inline-flex p-1 rounded-full border border-[#E4E2DA] bg-[#FAF9F5] self-start sm:self-auto"
                role="group"
                aria-label="Trishul Fitness Club view toggle"
              >
                <button
                  type="button"
                  aria-pressed="true"
                  class="mode-toggle-btn px-3.5 py-1.5 rounded-full text-xs font-medium bg-white text-[#18181B] shadow-sm transition"
                  data-project="tfc"
                  data-mode="hifi"
                >
                  High-Fi UI
                </button>
                <button
                  type="button"
                  aria-pressed="false"
                  class="mode-toggle-btn px-3.5 py-1.5 rounded-full text-xs font-medium text-[#52525B] transition"
                  data-project="tfc"
                  data-mode="wire"
                >
                  Wireframe
                </button>
              </div>
            </div>

            <!-- Interactive Crossfading SVG Mockup Stage -->
            <div class="mockup-stage mb-7">
              <!-- High-Fi UI SVG -->
              <div id="tfc-hifi" class="mockup-layer w-full">
                <svg
                  class="w-full h-auto block"
                  viewBox="0 0 820 380"
                  fill="none"
                  xmlns="http://www.w3.org/2000/svg"
                >
                  <rect width="820" height="380" fill="#121214" />
                  <!-- Nav -->
                  <rect
                    x="36"
                    y="26"
                    width="22"
                    height="22"
                    rx="5"
                    fill="#FF4D4F"
                  />
                  <text
                    x="68"
                    y="42"
                    fill="#FFFFFF"
                    font-family="Poppins, sans-serif"
                    font-weight="700"
                    font-size="14"
                    letter-spacing="1"
                  >
                    TRISHUL FITNESS CLUB
                  </text>
                  <rect
                    x="660"
                    y="24"
                    width="124"
                    height="26"
                    rx="13"
                    fill="#FACC15"
                    fill-opacity="0.16"
                    stroke="#FACC15"
                    stroke-opacity="0.55"
                  />
                  <text
                    x="678"
                    y="41"
                    fill="#FACC15"
                    font-family="JetBrains Mono, monospace"
                    font-weight="600"
                    font-size="10"
                  >
                    FITPASS READY
                  </text>
                  <line
                    x1="36"
                    y1="68"
                    x2="784"
                    y2="68"
                    stroke="#FFFFFF"
                    stroke-opacity="0.09"
                  />

                  <!-- Left Hero -->
                  <text
                    x="36"
                    y="116"
                    fill="#FF4D4F"
                    font-family="JetBrains Mono, monospace"
                    font-weight="600"
                    font-size="11"
                    letter-spacing="1.5"
                  >
                    NASHIK ROAD · LAUNCH 2026
                  </text>
                  <text
                    x="36"
                    y="162"
                    fill="#FFFFFF"
                    font-family="Poppins, sans-serif"
                    font-weight="800"
                    font-size="40"
                  >
                    FORGE YOUR
                  </text>
                  <text
                    x="36"
                    y="206"
                    fill="#FACC15"
                    font-family="Poppins, sans-serif"
                    font-weight="800"
                    font-size="40"
                  >
                    STRENGTH.
                  </text>
                  <text
                    x="36"
                    y="242"
                    fill="#A1A1AA"
                    font-family="Inter, sans-serif"
                    font-size="14"
                  >
                    Strength floor, certified coaches, and instant
                  </text>
                  <text
                    x="36"
                    y="264"
                    fill="#A1A1AA"
                    font-family="Inter, sans-serif"
                    font-size="14"
                  >
                    mobile-first FITPASS membership onboarding.
                  </text>
                  <rect
                    x="36"
                    y="294"
                    width="156"
                    height="42"
                    rx="9"
                    fill="#FF4D4F"
                  />
                  <text
                    x="62"
                    y="320"
                    fill="#FFFFFF"
                    font-family="Poppins, sans-serif"
                    font-weight="600"
                    font-size="13"
                  >
                    Claim Free Trial
                  </text>
                  <rect
                    x="206"
                    y="294"
                    width="120"
                    height="42"
                    rx="9"
                    stroke="#FFFFFF"
                    stroke-opacity="0.24"
                  />
                  <text
                    x="232"
                    y="320"
                    fill="#E4E4E7"
                    font-family="Inter, sans-serif"
                    font-weight="500"
                    font-size="13"
                  >
                    View Plans
                  </text>

                  <!-- Right Membership Card -->
                  <rect
                    x="512"
                    y="102"
                    width="272"
                    height="234"
                    rx="14"
                    fill="#1C1C20"
                    stroke="#FFFFFF"
                    stroke-opacity="0.12"
                  />
                  <text
                    x="536"
                    y="136"
                    fill="#FACC15"
                    font-family="JetBrains Mono, monospace"
                    font-weight="600"
                    font-size="11"
                  >
                    PRO ANNUAL TIER
                  </text>
                  <text
                    x="536"
                    y="178"
                    fill="#FFFFFF"
                    font-family="Poppins, sans-serif"
                    font-weight="800"
                    font-size="32"
                  >
                    ₹9,999
                  </text>
                  <text
                    x="652"
                    y="178"
                    fill="#A1A1AA"
                    font-family="Inter, sans-serif"
                    font-size="13"
                  >
                    / year
                  </text>
                  <line
                    x1="536"
                    y1="202"
                    x2="760"
                    y2="202"
                    stroke="#FFFFFF"
                    stroke-opacity="0.09"
                  />
                  <text
                    x="536"
                    y="232"
                    fill="#E4E4E7"
                    font-family="Inter, sans-serif"
                    font-size="12.5"
                  >
                    ✓ Full Strength &amp; Cardio Zone
                  </text>
                  <text
                    x="536"
                    y="260"
                    fill="#E4E4E7"
                    font-family="Inter, sans-serif"
                    font-size="12.5"
                  >
                    ✓ FITPASS Check-In Included
                  </text>
                  <text
                    x="536"
                    y="288"
                    fill="#E4E4E7"
                    font-family="Inter, sans-serif"
                    font-size="12.5"
                  >
                    ✓ 1-on-1 Trainer Assessment
                  </text>
                </svg>
              </div>

              <!-- Hand-Drawn Lo-Fi Wireframe SVG -->
              <div id="tfc-wire" class="mockup-layer is-hidden w-full">
                <svg
                  class="w-full h-auto block"
                  viewBox="0 0 820 380"
                  fill="none"
                  stroke="#18181B"
                  stroke-width="1.6"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <rect width="820" height="380" fill="#FAF9F5" />
                  <rect
                    x="28"
                    y="24"
                    width="764"
                    height="332"
                    rx="10"
                    fill="#FFFFFF"
                    stroke="#E4E2DA"
                  />
                  <line x1="28" y1="68" x2="792" y2="68" stroke="#E4E2DA" />
                  <rect
                    x="48"
                    y="38"
                    width="140"
                    height="16"
                    rx="3"
                    stroke-dasharray="4 3"
                  />
                  <rect
                    x="652"
                    y="34"
                    width="116"
                    height="24"
                    rx="12"
                    fill="#FEF08A"
                  />
                  <text
                    x="670"
                    y="50"
                    fill="#18181B"
                    stroke="none"
                    font-family="JetBrains Mono, monospace"
                    font-size="10"
                    font-weight="600"
                  >
                    FITPASS CTA
                  </text>

                  <text
                    x="48"
                    y="114"
                    fill="#52525B"
                    stroke="none"
                    font-family="Caveat, cursive"
                    font-size="22"
                  >
                    Bold Athletic Hero + Above-the-Fold Value
                  </text>
                  <rect x="48" y="132" width="320" height="30" rx="5" />
                  <rect x="48" y="174" width="240" height="30" rx="5" />
                  <line
                    x1="48"
                    y1="228"
                    x2="360"
                    y2="228"
                    stroke-opacity="0.4"
                  />
                  <line
                    x1="48"
                    y1="250"
                    x2="300"
                    y2="250"
                    stroke-opacity="0.4"
                  />
                  <rect
                    x="48"
                    y="282"
                    width="150"
                    height="40"
                    rx="8"
                    fill="#8BC34A"
                    fill-opacity="0.28"
                  />
                  <rect
                    x="212"
                    y="282"
                    width="112"
                    height="40"
                    rx="8"
                    stroke-dasharray="4 3"
                  />

                  <rect
                    x="512"
                    y="102"
                    width="256"
                    height="224"
                    rx="12"
                    stroke-dasharray="6 4"
                  />
                  <text
                    x="546"
                    y="142"
                    fill="#18181B"
                    stroke="none"
                    font-family="Caveat, cursive"
                    font-size="22"
                  >
                    Transparent Pricing Card
                  </text>
                  <line
                    x1="536"
                    y1="176"
                    x2="742"
                    y2="176"
                    stroke-opacity="0.35"
                  />
                  <line
                    x1="536"
                    y1="212"
                    x2="718"
                    y2="212"
                    stroke-opacity="0.35"
                  />
                  <line
                    x1="536"
                    y1="248"
                    x2="690"
                    y2="248"
                    stroke-opacity="0.35"
                  />
                  <text
                    x="536"
                    y="296"
                    fill="#0D99FF"
                    stroke="none"
                    font-family="JetBrains Mono, monospace"
                    font-size="10"
                  >
                    ← Reduces phone-call friction
                  </text>
                </svg>
              </div>
            </div>

            <!-- Description + Tags -->
            <p class="text-sm sm:text-base text-[#52525B] leading-relaxed mb-5">
              Designed and engineered a high-contrast launch identity and
              conversion-focused web experience for a Nashik fitness club,
              spotlighting FITPASS membership onboarding and transparent pricing
              on mobile.
            </p>

            <div class="flex flex-wrap gap-2 mb-6">
              <span
                class="text-xs font-medium px-3 py-1 rounded-full bg-[#FAF9F5] border border-[#E4E2DA]"
                >Brand Identity</span
              >
              <span
                class="text-xs font-medium px-3 py-1 rounded-full bg-[#FAF9F5] border border-[#E4E2DA]"
                >Conversion UX</span
              >
              <span
                class="text-xs font-medium px-3 py-1 rounded-full bg-[#FAF9F5] border border-[#E4E2DA]"
                >Responsive Grid</span
              >
              <span
                class="text-xs font-medium px-3 py-1 rounded-full bg-[#FAF9F5] border border-[#E4E2DA]"
                >Next.js &amp; Tailwind</span
              >
            </div>

            <!-- Footer Actions + Expandable Design Process & Case Notes Drawer -->
            <div class="pt-5 border-t border-[#E4E2DA]">
              <div class="flex flex-wrap items-center justify-between gap-4">
                <a
                  href="https://tfcnashik.com"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="keycap-mini-green"
                >
                  Visit tfcnashik.com ↗
                </a>

                <button
                  type="button"
                  aria-expanded="false"
                  aria-controls="notes-tfc"
                  class="case-notes-btn text-sm font-medium text-[#18181B] hover:text-[#33691E] transition inline-flex items-center gap-1.5"
                  data-target="notes-tfc"
                >
                  <span>Design Process &amp; Case Notes</span>
                  <span class="notes-icon font-mono-spec text-base leading-none"
                    >+</span
                  >
                </button>
              </div>

              <div id="notes-tfc" class="case-notes-drawer">
                <div class="case-notes-inner">
                  <div
                    class="pt-6 grid grid-cols-1 md:grid-cols-2 gap-5 text-sm text-[#52525B] leading-relaxed"
                  >
                    <div
                      class="p-4 rounded-xl bg-[#FAF9F5] border border-[#E4E2DA]"
                    >
                      <span class="font-hand text-xl text-[#18181B] block mb-1"
                        >1. Problem Framing</span
                      >
                      Local gym websites often hide membership pricing behind
                      lead forms, causing high mobile drop-off. We mapped a
                      30-second discovery flow from Google Maps to trial
                      booking.
                    </div>
                    <div
                      class="p-4 rounded-xl bg-[#FAF9F5] border border-[#E4E2DA]"
                    >
                      <span class="font-hand text-xl text-[#18181B] block mb-1"
                        >2. Visual Hierarchy &amp; Handoff</span
                      >
                      Paired high-contrast athletic typography with a clear
                      FITPASS badge and thumb-zone CTAs, then translated Figma
                      tokens directly into responsive Tailwind components.
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </article>

          <!-- =============================================================== -->
          <!-- CASE STUDY 02: RANDOM MOVIE PICKER                              -->
          <!-- =============================================================== -->
          <article class="case-spread figma-box p-6 sm:p-10">
            <span class="figma-spec-tag">Case Spread 02 · Interactive UX</span>

            <!-- Masking Tape & Metallic Paperclip (3D Object 6) -->
            <div class="masking-tape -top-3 right-12 rotate-2"></div>
            <svg
              class="absolute -top-5 left-10 w-8 h-14 text-[#71717A] drop-shadow-md pointer-events-none"
              viewBox="0 0 32 60"
              fill="none"
              stroke="currentColor"
              stroke-width="2.6"
              stroke-linecap="round"
            >
              <path
                d="M12 12 V42 C12 48 22 48 22 42 V10 C22 3 8 3 8 10 V46 C8 55 26 55 26 46 V18"
              />
            </svg>

            <div
              class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6"
            >
              <div>
                <span class="font-mono-spec text-xs text-[#52525B]"
                  >02 // PRODUCT DESIGN, UX ARCHITECTURE &amp; NEXT.JS
                  FRONTEND</span
                >
                <h3
                  class="font-heading font-bold text-2xl sm:text-3xl text-[#18181B] mt-1"
                >
                  Random Movie Picker
                </h3>
              </div>

              <div
                class="inline-flex p-1 rounded-full border border-[#E4E2DA] bg-[#FAF9F5] self-start sm:self-auto"
                role="group"
                aria-label="Random Movie Picker view toggle"
              >
                <button
                  type="button"
                  aria-pressed="true"
                  class="mode-toggle-btn px-3.5 py-1.5 rounded-full text-xs font-medium bg-white text-[#18181B] shadow-sm transition"
                  data-project="rmp"
                  data-mode="hifi"
                >
                  High-Fi UI
                </button>
                <button
                  type="button"
                  aria-pressed="false"
                  class="mode-toggle-btn px-3.5 py-1.5 rounded-full text-xs font-medium text-[#52525B] transition"
                  data-project="rmp"
                  data-mode="wire"
                >
                  Wireframe
                </button>
              </div>
            </div>

            <!-- Interactive Crossfading SVG Mockup Stage -->
            <div class="mockup-stage mb-7">
              <!-- High-Fi UI SVG -->
              <div id="rmp-hifi" class="mockup-layer w-full">
                <svg
                  class="w-full h-auto block"
                  viewBox="0 0 820 380"
                  fill="none"
                  xmlns="http://www.w3.org/2000/svg"
                >
                  <rect width="820" height="380" fill="#14141C" />
                  <!-- Genre Filter Pills -->
                  <rect
                    x="36"
                    y="28"
                    width="84"
                    height="30"
                    rx="15"
                    fill="#FF5A36"
                  />
                  <text
                    x="58"
                    y="47"
                    fill="#FFFFFF"
                    font-family="Inter, sans-serif"
                    font-weight="600"
                    font-size="12"
                  >
                    Sci-Fi
                  </text>
                  <rect
                    x="132"
                    y="28"
                    width="90"
                    height="30"
                    rx="15"
                    fill="#FFFFFF"
                    fill-opacity="0.08"
                  />
                  <text
                    x="152"
                    y="47"
                    fill="#D4D4D8"
                    font-family="Inter, sans-serif"
                    font-size="12"
                  >
                    Thriller
                  </text>
                  <rect
                    x="234"
                    y="28"
                    width="122"
                    height="30"
                    rx="15"
                    fill="#FFFFFF"
                    fill-opacity="0.08"
                  />
                  <text
                    x="252"
                    y="47"
                    fill="#D4D4D8"
                    font-family="Inter, sans-serif"
                    font-size="12"
                  >
                    Mind-Bending
                  </text>

                  <!-- Shuffle Action -->
                  <rect
                    x="646"
                    y="25"
                    width="138"
                    height="36"
                    rx="9"
                    fill="#FEF08A"
                  />
                  <text
                    x="672"
                    y="48"
                    fill="#18181B"
                    font-family="Poppins, sans-serif"
                    font-weight="700"
                    font-size="13"
                  >
                    🎲 Shuffle Pick
                  </text>
                  <line
                    x1="36"
                    y1="80"
                    x2="784"
                    y2="80"
                    stroke="#FFFFFF"
                    stroke-opacity="0.08"
                  />

                  <!-- Cinematic Movie Card -->
                  <rect
                    x="36"
                    y="108"
                    width="176"
                    height="236"
                    rx="14"
                    fill="#232336"
                    stroke="#FFFFFF"
                    stroke-opacity="0.14"
                  />
                  <text
                    x="58"
                    y="152"
                    fill="#FEF08A"
                    font-family="JetBrains Mono, monospace"
                    font-weight="600"
                    font-size="12"
                  >
                    2014
                  </text>
                  <text
                    x="58"
                    y="190"
                    fill="#FFFFFF"
                    font-family="Poppins, sans-serif"
                    font-weight="700"
                    font-size="22"
                  >
                    Interstellar
                  </text>
                  <rect
                    x="58"
                    y="288"
                    width="66"
                    height="26"
                    rx="7"
                    fill="#000000"
                    fill-opacity="0.45"
                  />
                  <text
                    x="70"
                    y="305"
                    fill="#FEF08A"
                    font-family="Inter, sans-serif"
                    font-weight="600"
                    font-size="12"
                  >
                    ★ 8.7
                  </text>

                  <!-- Movie Details -->
                  <text
                    x="242"
                    y="134"
                    fill="#FF5A36"
                    font-family="JetBrains Mono, monospace"
                    font-weight="600"
                    font-size="11.5"
                    letter-spacing="1"
                  >
                    SCI-FI · ADVENTURE · 2H 49M
                  </text>
                  <text
                    x="242"
                    y="176"
                    fill="#FFFFFF"
                    font-family="Poppins, sans-serif"
                    font-weight="700"
                    font-size="32"
                  >
                    Interstellar
                  </text>
                  <text
                    x="242"
                    y="214"
                    fill="#A1A1AA"
                    font-family="Inter, sans-serif"
                    font-size="14"
                  >
                    A team of explorers travels through a wormhole in space
                  </text>
                  <text
                    x="242"
                    y="238"
                    fill="#A1A1AA"
                    font-family="Inter, sans-serif"
                    font-size="14"
                  >
                    in an attempt to ensure humanity's survival.
                  </text>
                  <rect
                    x="242"
                    y="276"
                    width="164"
                    height="42"
                    rx="9"
                    fill="#FFFFFF"
                    fill-opacity="0.1"
                  />
                  <text
                    x="266"
                    y="302"
                    fill="#FFFFFF"
                    font-family="Inter, sans-serif"
                    font-weight="500"
                    font-size="13"
                  >
                    + Save to Watchlist
                  </text>
                </svg>
              </div>

              <!-- Hand-Drawn Lo-Fi Wireframe SVG -->
              <div id="rmp-wire" class="mockup-layer is-hidden w-full">
                <svg
                  class="w-full h-auto block"
                  viewBox="0 0 820 380"
                  fill="none"
                  stroke="#18181B"
                  stroke-width="1.6"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <rect width="820" height="380" fill="#FAF9F5" />
                  <rect
                    x="28"
                    y="24"
                    width="764"
                    height="332"
                    rx="10"
                    fill="#FFFFFF"
                    stroke="#E4E2DA"
                  />
                  <!-- Genre Chips Skeleton -->
                  <rect
                    x="48"
                    y="42"
                    width="84"
                    height="28"
                    rx="14"
                    fill="#FEF08A"
                  />
                  <rect x="144" y="42" width="84" height="28" rx="14" />
                  <rect x="240" y="42" width="108" height="28" rx="14" />
                  <rect
                    x="636"
                    y="40"
                    width="132"
                    height="32"
                    rx="8"
                    fill="#8BC34A"
                    fill-opacity="0.28"
                  />
                  <text
                    x="662"
                    y="60"
                    fill="#18181B"
                    stroke="none"
                    font-family="JetBrains Mono, monospace"
                    font-size="10.5"
                    font-weight="600"
                  >
                    SHUFFLE CTA
                  </text>

                  <!-- Poster + Skeleton -->
                  <rect
                    x="48"
                    y="100"
                    width="172"
                    height="226"
                    rx="12"
                    stroke-dasharray="6 4"
                  />
                  <text
                    x="98"
                    y="218"
                    fill="#52525B"
                    stroke="none"
                    font-family="Caveat, cursive"
                    font-size="24"
                  >
                    Poster
                  </text>
                  <rect x="248" y="116" width="290" height="30" rx="5" />
                  <line
                    x1="248"
                    y1="176"
                    x2="700"
                    y2="176"
                    stroke-opacity="0.4"
                  />
                  <line
                    x1="248"
                    y1="202"
                    x2="620"
                    y2="202"
                    stroke-opacity="0.4"
                  />
                  <rect
                    x="248"
                    y="254"
                    width="156"
                    height="40"
                    rx="8"
                    stroke-dasharray="4 3"
                  />
                  <text
                    x="248"
                    y="324"
                    fill="#0D99FF"
                    stroke="none"
                    font-family="JetBrains Mono, monospace"
                    font-size="10.5"
                  >
                    Decision-fatigue flow: Mood → 1-Tap Shuffle → Watch
                  </text>
                </svg>
              </div>
            </div>

            <p class="text-sm sm:text-base text-[#52525B] leading-relaxed mb-5">
              Eliminates streaming choice paralysis with a joyful single-tap
              genre and mood discovery flow, backed by programmatic SEO genre
              pages and mobile-first ergonomics.
            </p>

            <div class="flex flex-wrap gap-2 mb-6">
              <span
                class="text-xs font-medium px-3 py-1 rounded-full bg-[#FAF9F5] border border-[#E4E2DA]"
                >Product Design</span
              >
              <span
                class="text-xs font-medium px-3 py-1 rounded-full bg-[#FAF9F5] border border-[#E4E2DA]"
                >Micro-Interactions</span
              >
              <span
                class="text-xs font-medium px-3 py-1 rounded-full bg-[#FAF9F5] border border-[#E4E2DA]"
                >Programmatic SEO</span
              >
              <span
                class="text-xs font-medium px-3 py-1 rounded-full bg-[#FAF9F5] border border-[#E4E2DA]"
                >Next.js</span
              >
            </div>

            <div class="pt-5 border-t border-[#E4E2DA]">
              <div class="flex flex-wrap items-center justify-between gap-4">
                <a
                  href="https://randommoviespicker.com"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="keycap-mini-green"
                >
                  Visit randommoviespicker.com ↗
                </a>

                <button
                  type="button"
                  aria-expanded="false"
                  aria-controls="notes-rmp"
                  class="case-notes-btn text-sm font-medium text-[#18181B] hover:text-[#33691E] transition inline-flex items-center gap-1.5"
                  data-target="notes-rmp"
                >
                  <span>Design Process &amp; Case Notes</span>
                  <span class="notes-icon font-mono-spec text-base leading-none"
                    >+</span
                  >
                </button>
              </div>

              <div id="notes-rmp" class="case-notes-drawer">
                <div class="case-notes-inner">
                  <div
                    class="pt-6 grid grid-cols-1 md:grid-cols-2 gap-5 text-sm text-[#52525B] leading-relaxed"
                  >
                    <div
                      class="p-4 rounded-xl bg-[#FAF9F5] border border-[#E4E2DA]"
                    >
                      <span class="font-hand text-xl text-[#18181B] block mb-1"
                        >1. Solving Choice Paralysis</span
                      >
                      Replaced endless streaming carousels with a focused
                      single-card reveal. Users pick a mood chip and tap once to
                      get a curated recommendation with rating and runtime.
                    </div>
                    <div
                      class="p-4 rounded-xl bg-[#FAF9F5] border border-[#E4E2DA]"
                    >
                      <span class="font-hand text-xl text-[#18181B] block mb-1"
                        >2. Mobile Ergonomics &amp; Scale</span
                      >
                      Positioned the shuffle trigger within easy thumb reach and
                      built modular genre templates that scale cleanly for
                      organic search discovery.
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </article>
        </div>
      </section>

      <!-- =================================================================== -->
      <!-- SECTION 3: UI/UX CRAFT & SKILLS (#craft — 4 STICKY-NOTE CARDS)      -->
      <!-- =================================================================== -->
      <section
        id="craft"
        class="scroll-mt-16 py-24 sm:py-28 px-5 sm:px-8 max-w-6xl mx-auto border-t border-[#E4E2DA]"
      >
        <div
          class="mb-14 flex flex-col sm:flex-row sm:items-end justify-between gap-4"
        >
          <div>
            <span class="font-hand text-2xl text-[#52525B] block mb-1"
              >design toolkit</span
            >
            <h2
              class="font-heading font-bold text-3xl sm:text-4xl tracking-tight text-[#18181B]"
            >
              UI/UX Craft &amp; Skills
            </h2>
          </div>
          <span class="font-hand text-xl text-[#52525B]"
            >hover, focus, or tap a skill to highlight related craft ✦</span
          >
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <!-- Sticky Card 1: UI & Visual Design -->
          <div class="notebook-card figma-box p-7 -rotate-1">
            <span class="figma-spec-tag">Card 1 · 20px Grid</span>
            <div
              class="masking-tape -top-3 left-1/2 -translate-x-1/2 rotate-1"
            ></div>
            <h3 class="font-heading font-bold text-lg text-[#18181B] mb-4">
              01. UI &amp; Visual Design
            </h3>
            <div class="flex flex-wrap gap-2">
              <button type="button" class="skill-pill" data-group="systems">
                Design Systems
              </button>
              <button type="button" class="skill-pill" data-group="visual">
                Typography
              </button>
              <button type="button" class="skill-pill" data-group="visual">
                Color Theory
              </button>
              <button type="button" class="skill-pill" data-group="layout">
                Responsive Grids
              </button>
              <button type="button" class="skill-pill" data-group="motion">
                Micro-interactions
              </button>
              <button type="button" class="skill-pill" data-group="visual">
                Dark/Light Theming
              </button>
            </div>
          </div>

          <!-- Sticky Card 2: UX Research & Architecture -->
          <div class="notebook-card figma-box p-7 rotate-1">
            <span class="figma-spec-tag">Card 2 · 20px Grid</span>
            <div
              class="masking-tape -top-3 left-1/2 -translate-x-1/2 -rotate-2"
            ></div>
            <h3 class="font-heading font-bold text-lg text-[#18181B] mb-4">
              02. UX Research &amp; Architecture
            </h3>
            <div class="flex flex-wrap gap-2">
              <button type="button" class="skill-pill" data-group="ux">
                User Flows
              </button>
              <button type="button" class="skill-pill" data-group="ux">
                Wireframing
              </button>
              <button type="button" class="skill-pill" data-group="ux">
                Information Architecture
              </button>
              <button type="button" class="skill-pill" data-group="ux">
                Usability Testing
              </button>
              <button type="button" class="skill-pill" data-group="ux">
                Conversion UX
              </button>
              <button type="button" class="skill-pill" data-group="systems">
                Accessibility (WCAG)
              </button>
            </div>
          </div>

          <!-- Sticky Card 3: Prototyping & Tools -->
          <div class="notebook-card figma-box p-7 rotate-1">
            <span class="figma-spec-tag">Card 3 · 20px Grid</span>
            <div
              class="masking-tape -top-3 left-1/2 -translate-x-1/2 rotate-2"
            ></div>
            <h3 class="font-heading font-bold text-lg text-[#18181B] mb-4">
              03. Prototyping &amp; Tools
            </h3>
            <div class="flex flex-wrap gap-2">
              <button type="button" class="skill-pill" data-group="systems">
                Figma
              </button>
              <button type="button" class="skill-pill" data-group="layout">
                Auto-Layout
              </button>
              <button type="button" class="skill-pill" data-group="motion">
                Interactive Prototypes
              </button>
              <button type="button" class="skill-pill" data-group="systems">
                Component Libraries
              </button>
              <button type="button" class="skill-pill" data-group="motion">
                Framer Motion
              </button>
              <button type="button" class="skill-pill" data-group="systems">
                Design Tokens
              </button>
            </div>
          </div>

          <!-- Sticky Card 4: Design Engineering -->
          <div class="notebook-card figma-box p-7 -rotate-1">
            <span class="figma-spec-tag">Card 4 · 20px Grid</span>
            <div
              class="masking-tape -top-3 left-1/2 -translate-x-1/2 -rotate-1"
            ></div>
            <h3 class="font-heading font-bold text-lg text-[#18181B] mb-4">
              04. Design Engineering
            </h3>
            <div class="flex flex-wrap gap-2">
              <button type="button" class="skill-pill" data-group="code">
                Next.js
              </button>
              <button type="button" class="skill-pill" data-group="code">
                React
              </button>
              <button type="button" class="skill-pill" data-group="code">
                TypeScript
              </button>
              <button type="button" class="skill-pill" data-group="layout">
                Tailwind CSS
              </button>
              <button type="button" class="skill-pill" data-group="systems">
                Shadcn/UI
              </button>
              <button type="button" class="skill-pill" data-group="motion">
                CSS/SVG Animation
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- =================================================================== -->
      <!-- SECTION 4: JOURNEY TIMELINE (#journey — SELF-DRAWING INK LINE)      -->
      <!-- =================================================================== -->
      <section
        id="journey"
        class="scroll-mt-16 py-24 sm:py-28 px-5 sm:px-8 max-w-4xl mx-auto border-t border-[#E4E2DA]"
      >
        <div class="mb-14">
          <span class="font-hand text-2xl text-[#52525B] block mb-1"
            >milestones</span
          >
          <h2
            class="font-heading font-bold text-3xl sm:text-4xl tracking-tight text-[#18181B]"
          >
            Journey
          </h2>
        </div>

        <div class="relative pl-10 sm:pl-14">
          <!-- Self-Drawing Vertical Ink Timeline SVG -->
          <svg
            class="absolute left-3 sm:left-5 top-2 bottom-2 w-4 h-[calc(100%-16px)] pointer-events-none"
            viewBox="0 0 16 400"
            preserveAspectRatio="none"
            fill="none"
          >
            <path
              class="draw-path"
              pathLength="1"
              d="M8 2 Q 11 100, 7 200 T 9 398"
              stroke="#18181B"
              stroke-width="2.2"
              stroke-linecap="round"
            />
          </svg>

          <div class="space-y-10">
            <!-- Milestone 1 -->
            <div class="relative">
              <span
                class="absolute -left-[35px] sm:-left-[43px] top-1.5 w-3.5 h-3.5 rounded-full bg-[#8BC34A] border-2 border-[#18181B]"
              ></span>
              <span class="font-mono-spec text-xs text-[#33691E] font-semibold"
                >2026 — Present</span
              >
              <h3
                class="font-heading font-bold text-lg sm:text-xl text-[#18181B] mt-0.5"
              >
                Software &amp; Design Engineer — Programming.com (Poonawalla
                Fincorp)
              </h3>
              <p class="text-sm text-[#52525B] mt-1">
                Pune, India · Bridging UI/UX systems and production frontend
                engineering for fintech workflows.
              </p>
            </div>

            <!-- Milestone 2 -->
            <div class="relative">
              <span
                class="absolute -left-[35px] sm:-left-[43px] top-1.5 w-3.5 h-3.5 rounded-full bg-[#FEF08A] border-2 border-[#18181B]"
              ></span>
              <span class="font-mono-spec text-xs text-[#52525B] font-semibold"
                >2025</span
              >
              <h3
                class="font-heading font-bold text-lg sm:text-xl text-[#18181B] mt-0.5"
              >
                Freelance UI/UX &amp; Full-Stack Developer
              </h3>
              <p class="text-sm text-[#52525B] mt-1">
                Pune, India · Partnered with local businesses and indie founders
                to design and ship conversion-ready web products.
              </p>
            </div>

            <!-- Milestone 3 -->
            <div class="relative">
              <span
                class="absolute -left-[35px] sm:-left-[43px] top-1.5 w-3.5 h-3.5 rounded-full bg-white border-2 border-[#18181B]"
              ></span>
              <span class="font-mono-spec text-xs text-[#52525B] font-semibold"
                >2022 — 2024</span
              >
              <h3
                class="font-heading font-bold text-lg sm:text-xl text-[#18181B] mt-0.5"
              >
                Software Engineer — Cognizant (Credit Suisse)
              </h3>
              <p class="text-sm text-[#52525B] mt-1">
                Pune, India · Built reliable enterprise interfaces and
                data-heavy web applications in financial services.
              </p>
            </div>

            <!-- Milestone 4 -->
            <div class="relative">
              <span
                class="absolute -left-[35px] sm:-left-[43px] top-1.5 w-3.5 h-3.5 rounded-full bg-white border-2 border-[#18181B]"
              ></span>
              <span class="font-mono-spec text-xs text-[#52525B] font-semibold"
                >2017 — 2021</span
              >
              <h3
                class="font-heading font-bold text-lg sm:text-xl text-[#18181B] mt-0.5"
              >
                B.E. Information Technology — DPCOE
              </h3>
              <p class="text-sm text-[#52525B] mt-1">
                Pune, India · Foundation in software engineering, human-computer
                interaction, and web technologies.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- =================================================================== -->
      <!-- SECTION 5: CONTACT POSTCARD (#contact)                              -->
      <!-- =================================================================== -->
      <section
        id="contact"
        class="scroll-mt-16 py-24 sm:py-28 px-5 sm:px-8 max-w-5xl mx-auto border-t border-[#E4E2DA]"
      >
        <div
          class="airmail-card figma-box relative rounded-2xl p-7 sm:p-12 overflow-hidden"
        >
          <span class="figma-spec-tag">Postcard · Dashed Airmail Border</span>

          <!-- Animated Red-Ink "SENT ✓" Rubber Stamp -->
          <div
            id="sent-stamp"
            class="sent-stamp absolute top-8 right-8 sm:right-12 z-30 border-[3px] border-[#FF4D4F] text-[#FF4D4F] rounded-md px-4 py-1.5 font-heading font-extrabold text-xl sm:text-2xl tracking-widest uppercase select-none bg-white/95"
          >
            SENT ✓
          </div>

          <div class="grid grid-cols-1 md:grid-cols-12 gap-10 md:gap-12">
            <!-- Left: Message Form -->
            <div class="md:col-span-7 md:border-r md:border-[#E4E2DA] md:pr-10">
              <span class="font-hand text-2xl text-[#52525B] block mb-1"
                >send a note</span
              >
              <h2
                class="font-heading font-bold text-2xl sm:text-3xl text-[#18181B] mb-7"
              >
                Let's design something memorable
              </h2>

              <form id="postcard-form" class="space-y-5">
                <div>
                  <label
                    for="pc-name"
                    class="text-xs font-medium text-[#52525B] block mb-1.5"
                    >Name</label
                  >
                  <input
                    id="pc-name"
                    type="text"
                    required
                    placeholder="Alex Rivera"
                    class="w-full bg-[#FAF9F5] border border-[#E4E2DA] focus:border-[#18181B] rounded-lg outline-none px-3.5 py-2.5 text-sm text-[#18181B] transition"
                  />
                </div>
                <div>
                  <label
                    for="pc-email"
                    class="text-xs font-medium text-[#52525B] block mb-1.5"
                    >Email</label
                  >
                  <input
                    id="pc-email"
                    type="email"
                    required
                    placeholder="alex@studio.design"
                    class="w-full bg-[#FAF9F5] border border-[#E4E2DA] focus:border-[#18181B] rounded-lg outline-none px-3.5 py-2.5 text-sm text-[#18181B] transition"
                  />
                </div>
                <div>
                  <label
                    for="pc-msg"
                    class="text-xs font-medium text-[#52525B] block mb-1.5"
                    >Message</label
                  >
                  <textarea
                    id="pc-msg"
                    rows="3"
                    required
                    placeholder="Tell me about your product, team, or design challenge..."
                    class="w-full bg-[#FAF9F5] border border-[#E4E2DA] focus:border-[#18181B] rounded-lg outline-none px-3.5 py-2.5 text-sm text-[#18181B] resize-none transition"
                  ></textarea>
                </div>
                <div class="pt-1 flex items-center gap-4">
                  <button type="submit" class="keycap-mini-green">
                    Send Postcard →
                  </button>
                  <span
                    id="pc-status"
                    class="font-hand text-xl text-[#33691E] hidden"
                    >Stamped &amp; ready!</span
                  >
                </div>
              </form>
            </div>

            <!-- Right: Postage Stamp, Live IST Clock & Copy Email Keycap -->
            <div class="md:col-span-5 flex flex-col justify-between gap-8">
              <div class="flex items-start justify-between">
                <div>
                  <span class="text-xs font-medium text-[#52525B] block"
                    >Based in</span
                  >
                  <p
                    class="font-heading font-semibold text-base text-[#18181B] mt-0.5"
                  >
                    Pune, India
                  </p>
                  <p
                    id="ist-clock"
                    class="font-mono-spec text-xs text-[#52525B] tabular-nums mt-1"
                  >
                    --:--:-- IST
                  </p>
                </div>

                <div
                  class="postage-stamp w-20 h-24 p-2 flex flex-col items-center justify-between text-center rotate-2 select-none"
                >
                  <span
                    class="font-mono-spec text-[8px] font-semibold tracking-widest text-[#52525B]"
                    >AIR MAIL</span
                  >
                  <svg
                    class="w-7 h-7 text-[#18181B]"
                    viewBox="0 0 40 40"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.6"
                    stroke-linecap="round"
                  >
                    <circle cx="20" cy="20" r="13" />
                    <path d="M13 22 L20 13 L27 22 M16 26 H24" />
                  </svg>
                  <span
                    class="font-mono-spec text-[9px] font-bold text-[#FF4D4F]"
                    >PUNE • IN</span
                  >
                </div>
              </div>

              <div class="space-y-2.5">
                <span class="font-hand text-xl text-[#52525B] block"
                  >or click to copy email:</span
                >
                <button
                  id="copy-email-key"
                  type="button"
                  class="keycap-mini-green w-full"
                >
                  <span id="copy-email-text"
                    >ajay.jachak@example.com — Copy</span
                  >
                </button>
              </div>

              <div
                class="flex items-center gap-6 pt-4 border-t border-[#E4E2DA] text-sm font-medium text-[#18181B]"
              >
                <a
                  href="https://github.com/ajayjachak"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="hover:text-[#558B2F] transition"
                  >GitHub ↗</a
                >
                <a
                  href="https://linkedin.com/in/ajayjachak"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="hover:text-[#558B2F] transition"
                  >LinkedIn ↗</a
                >
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="pb-12 pt-4 px-5 sm:px-8 max-w-5xl mx-auto text-center">
      <p class="font-hand text-2xl text-[#52525B]">
        Hand-crafted with ink &amp; code by
        <span class="text-[#18181B] font-bold">Ajay Jachak</span> — 2026
      </p>
    </footer>

    <script>
      (() => {
        "use strict";

        // Easy config: update email and optionally paste a Formspree / Web3Forms endpoint URL.
        const CONFIG = {
          email: "ajay.jachak@example.com",
          formEndpoint: "",
        };

        const reducedMotionMQ = window.matchMedia(
          "(prefers-reduced-motion: reduce)",
        );
        const finePointerMQ = window.matchMedia(
          "(hover: hover) and (pointer: fine)",
        );
        let reducedMotion = reducedMotionMQ.matches;
        let finePointer = finePointerMQ.matches;

        const syncBodyCursorMode = () => {
          document.body.classList.toggle(
            "custom-cursor-active",
            finePointer && !reducedMotion,
          );
        };
        syncBodyCursorMode();

        reducedMotionMQ.addEventListener?.("change", (e) => {
          reducedMotion = e.matches;
          syncBodyCursorMode();
          if (reducedMotion) {
            document
              .querySelectorAll(".draw-path")
              .forEach((p) => p.classList.add("drawn"));
          }
        });
        finePointerMQ.addEventListener?.("change", (e) => {
          finePointer = e.matches;
          syncBodyCursorMode();
        });

        // =========================================================================
        // 1. PROCEDURAL WEB AUDIO API — MECHANICAL KEYCAP CLICK (WITH MUTE TOGGLE)
        // =========================================================================
        const soundToggle = document.getElementById("sound-toggle");
        const soundIconOn = document.getElementById("sound-icon-on");
        const soundIconOff = document.getElementById("sound-icon-off");

        let soundMuted = false;
        try {
          soundMuted = localStorage.getItem("ajay-sound-muted") === "1";
        } catch (_) {}

        function syncSoundUI() {
          if (!soundToggle) return;
          soundToggle.setAttribute("aria-pressed", String(!soundMuted));
          soundToggle.title = soundMuted
            ? "Sound effects OFF"
            : "Sound effects ON";
          soundIconOn?.classList.toggle("hidden", soundMuted);
          soundIconOff?.classList.toggle("hidden", !soundMuted);
        }
        syncSoundUI();

        const SoundEngine = {
          ctx: null,
          ensure() {
            if (!this.ctx) {
              const AC = window.AudioContext || window.webkitAudioContext;
              if (AC) this.ctx = new AC();
            }
            if (this.ctx && this.ctx.state === "suspended")
              this.ctx.resume().catch(() => {});
          },
          click(pitch = 1.0) {
            if (soundMuted) return;
            this.ensure();
            if (!this.ctx) return;
            const now = this.ctx.currentTime;
            const len = Math.floor(this.ctx.sampleRate * 0.024);
            const buf = this.ctx.createBuffer(1, len, this.ctx.sampleRate);
            const data = buf.getChannelData(0);
            for (let i = 0; i < len; i++)
              data[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / len, 2.2);

            const src = this.ctx.createBufferSource();
            src.buffer = buf;
            const bp = this.ctx.createBiquadFilter();
            bp.type = "bandpass";
            bp.frequency.value = 1850 * pitch;
            bp.Q.value = 1.6;
            const gain = this.ctx.createGain();
            gain.gain.setValueAtTime(0.18, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.024);
            src.connect(bp);
            bp.connect(gain);
            gain.connect(this.ctx.destination);
            src.start(now);

            const osc = this.ctx.createOscillator();
            const og = this.ctx.createGain();
            osc.type = "triangle";
            osc.frequency.setValueAtTime(280 * pitch, now);
            osc.frequency.exponentialRampToValueAtTime(95, now + 0.042);
            og.gain.setValueAtTime(0.12, now);
            og.gain.exponentialRampToValueAtTime(0.001, now + 0.045);
            osc.connect(og);
            og.connect(this.ctx.destination);
            osc.start(now);
            osc.stop(now + 0.048);
          },
        };

        const toastEl = document.getElementById("toast-msg");
        let toastTimer = null;
        function showToast(msg) {
          toastEl.textContent = msg;
          toastEl.classList.add("show");
          clearTimeout(toastTimer);
          toastTimer = setTimeout(() => toastEl.classList.remove("show"), 2200);
        }

        soundToggle?.addEventListener("click", () => {
          soundMuted = !soundMuted;
          try {
            localStorage.setItem("ajay-sound-muted", soundMuted ? "1" : "0");
          } catch (_) {}
          syncSoundUI();
          if (!soundMuted) SoundEngine.click(1.18);
          showToast(soundMuted ? "Sound OFF" : "Sound ON");
        });

        async function copyText(text) {
          if (navigator.clipboard && window.isSecureContext) {
            try {
              await navigator.clipboard.writeText(text);
              return true;
            } catch (_) {}
          }
          const ta = document.createElement("textarea");
          ta.value = text;
          ta.setAttribute("readonly", "");
          ta.style.position = "fixed";
          ta.style.opacity = "0";
          document.body.appendChild(ta);
          ta.select();
          let ok = false;
          try {
            ok = document.execCommand("copy");
          } catch (_) {
            ok = false;
          }
          document.body.removeChild(ta);
          return ok;
        }

        // =========================================================================
        // 2. MOBILE NAVIGATION DRAWER
        // =========================================================================
        const mobileMenuToggle = document.getElementById("mobile-menu-toggle");
        const mobileNavDrawer = document.getElementById("mobile-nav-drawer");

        function setMobileMenu(open) {
          if (!mobileMenuToggle || !mobileNavDrawer) return;
          mobileNavDrawer.classList.toggle("open", open);
          mobileMenuToggle.setAttribute("aria-expanded", String(open));
        }
        mobileMenuToggle?.addEventListener("click", () => {
          setMobileMenu(!mobileNavDrawer.classList.contains("open"));
          SoundEngine.click(1.05);
        });
        document.querySelectorAll(".mobile-nav-link").forEach((link) => {
          link.addEventListener("click", () => setMobileMenu(false));
        });
        window.addEventListener("keydown", (e) => {
          if (e.key === "Escape") setMobileMenu(false);
        });

        // =========================================================================
        // 3. TOP NAV TOGGLES: DYNAMIC FIGMA REDLINES & DPR-AWARE INK TRAIL
        // =========================================================================
        const redlinesToggle = document.getElementById("redlines-toggle");
        const redlinesDot = document.getElementById("redlines-dot");
        let redlinesOn = false;

        function refreshRedlines() {
          if (!redlinesOn) return;
          document.querySelectorAll(".figma-box").forEach((box) => {
            const spec = box.querySelector(".figma-spec-tag");
            const spacing = box.querySelector(".figma-spacing-tag");
            const cs = getComputedStyle(box);
            const r = box.getBoundingClientRect();
            const w = Math.round(r.width);
            const h = Math.round(r.height);
            const padX = Math.round(parseFloat(cs.paddingLeft) || 0);
            const rad = Math.round(parseFloat(cs.borderTopLeftRadius) || 0);
            const gap = Math.round(parseFloat(cs.columnGap || cs.gap) || 0);
            const h1 = box.querySelector("h1");
            if (spec) {
              if (h1) {
                const sample = h1.querySelector(".text-5xl") || h1;
                const hcs = getComputedStyle(sample);
                spec.textContent = `H1 · Poppins ${hcs.fontWeight} · ${Math.round(parseFloat(hcs.fontSize))}px · ${w}×${h}`;
              } else if (box.id === "keycap-row") {
                spec.textContent = `Auto Layout · Row · Gap ${gap}px · ${w}×${h}`;
              } else {
                spec.textContent = `${w}×${h} · p:${padX}px · r:${rad}px`;
              }
            }
            if (spacing) {
              const mb = Math.round(parseFloat(cs.marginBottom) || 0);
              spacing.textContent = `mb: ${mb}px`;
            }
          });
        }

        redlinesToggle.addEventListener("click", () => {
          redlinesOn = !redlinesOn;
          document.body.classList.toggle("redlines-active", redlinesOn);
          redlinesToggle.setAttribute("aria-pressed", String(redlinesOn));
          redlinesDot.className = redlinesOn
            ? "w-2 h-2 rounded-full bg-[#0D99FF] transition"
            : "w-2 h-2 rounded-full bg-[#0D99FF]/35 transition";
          if (redlinesOn) refreshRedlines();
          SoundEngine.click(redlinesOn ? 1.2 : 0.9);
          showToast(redlinesOn ? "Figma Redlines ON" : "Figma Redlines OFF");
        });

        // Ink Trail Ribbon Canvas (Retina / DPR scaled)
        const inkCanvas = document.getElementById("ink-trail-canvas");
        const inkCtx = inkCanvas.getContext("2d");
        const inkTrailToggle = document.getElementById("ink-trail-toggle");
        const inkTrailDot = document.getElementById("ink-trail-dot");
        let inkTrailOn = false;
        let inkViewW = window.innerWidth;
        let inkViewH = window.innerHeight;
        const trailPoints = [];

        function resizeInkCanvas() {
          const dpr = Math.min(window.devicePixelRatio || 1, 2);
          inkViewW = window.innerWidth;
          inkViewH = window.innerHeight;
          inkCanvas.width = Math.round(inkViewW * dpr);
          inkCanvas.height = Math.round(inkViewH * dpr);
          inkCanvas.style.width = `${inkViewW}px`;
          inkCanvas.style.height = `${inkViewH}px`;
          inkCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }
        resizeInkCanvas();

        inkTrailToggle.addEventListener("click", () => {
          inkTrailOn = !inkTrailOn;
          document.body.classList.toggle("ink-trail-active", inkTrailOn);
          inkTrailToggle.setAttribute("aria-pressed", String(inkTrailOn));
          inkTrailDot.className = inkTrailOn
            ? "w-2 h-2 rounded-full bg-[#18181B] transition"
            : "w-2 h-2 rounded-full bg-[#18181B]/25 transition";
          if (!inkTrailOn) {
            trailPoints.length = 0;
            inkCtx.clearRect(0, 0, inkViewW, inkViewH);
          }
          SoundEngine.click(inkTrailOn ? 1.15 : 0.9);
          showToast(inkTrailOn ? "Ink Trail ON" : "Ink Trail OFF");
        });

        // =========================================================================
        // 4. 3D OBJECT MICRO-INTERACTIONS (CSS + THREE.JS BRIDGE)
        // =========================================================================
        const clayStar = document.getElementById("clay-star");
        if (clayStar) {
          clayStar.addEventListener("click", () => {
            clayStar.classList.remove("spinning");
            void clayStar.offsetWidth;
            clayStar.classList.add("spinning");
            window.__ajay3D?.spinStar?.();
            SoundEngine.click(1.25);
          });
        }

        const rubberEraser = document.getElementById("rubber-eraser");
        if (rubberEraser) {
          rubberEraser.addEventListener("click", () => {
            rubberEraser.classList.remove("wiggling");
            void rubberEraser.offsetWidth;
            rubberEraser.classList.add("wiggling");
            window.__ajay3D?.wiggleEraser?.();
            SoundEngine.click(0.85);
          });
        }

        const pantoneFan = document.getElementById("pantone-fan");
        if (pantoneFan) {
          let fanPinned = false;
          pantoneFan.addEventListener("click", () => {
            fanPinned = !fanPinned;
            pantoneFan.classList.toggle("fanned", fanPinned);
            window.__ajay3D?.setFan?.(fanPinned);
            SoundEngine.click(1.1);
          });
          pantoneFan.addEventListener("mouseenter", () => {
            window.__ajay3D?.setFan?.(true);
          });
          pantoneFan.addEventListener("mouseleave", () => {
            if (!fanPinned) window.__ajay3D?.setFan?.(false);
          });
        }

        // =========================================================================
        // 5. INK PEN BUDDY CURSOR, MULTI-LAYER PARALLAX & SCROLL PROGRESS
        // =========================================================================
        const penBuddy = document.getElementById("pen-buddy");
        const buddyPupils = document.querySelectorAll(".buddy-pupil");
        const parallaxEls = document.querySelectorAll(".parallax-el");
        const eyePupilL = document.querySelector(".eye-pupil-l");
        const eyePupilR = document.querySelector(".eye-pupil-r");
        const scrollInkFill = document.getElementById("scroll-ink-fill");

        let maxDocScroll = 1;
        function updateMaxScroll() {
          maxDocScroll = Math.max(
            1,
            document.documentElement.scrollHeight - window.innerHeight,
          );
        }
        updateMaxScroll();
        if ("ResizeObserver" in window) {
          new ResizeObserver(updateMaxScroll).observe(document.body);
        }

        let rawMX = -120,
          rawMY = -120;
        let buddyX = -120,
          buddyY = -120,
          buddyTilt = 0;
        let normMX = 0,
          normMY = 0,
          smoothMX = 0,
          smoothMY = 0;
        let smoothScroll = window.scrollY;
        let pointerInside = false;

        window.addEventListener(
          "resize",
          () => {
            resizeInkCanvas();
            updateMaxScroll();
            if (redlinesOn) refreshRedlines();
          },
          { passive: true },
        );

        window.addEventListener(
          "mousemove",
          (e) => {
            if (!finePointer) return;
            pointerInside = true;
            const vx = e.clientX - rawMX;
            rawMX = e.clientX;
            rawMY = e.clientY;
            buddyTilt = Math.max(-22, Math.min(22, vx * 0.85));
            normMX = (e.clientX / window.innerWidth - 0.5) * 2;
            normMY = (e.clientY / window.innerHeight - 0.5) * 2;

            if (inkTrailOn && !reducedMotion) {
              trailPoints.push({ x: e.clientX, y: e.clientY, life: 1.0 });
              if (trailPoints.length > 42) trailPoints.shift();
            }

            const interactive = e.target.closest?.(
              "a, button, input, textarea, .obj-3d, .skill-pill",
            );
            penBuddy.classList.toggle("hovering", Boolean(interactive));
          },
          { passive: true },
        );

        document.addEventListener("mouseleave", () => {
          pointerInside = false;
          rawMX = -120;
          rawMY = -120;
          penBuddy.classList.remove("hovering");
        });

        // Ink-splatter burst on click (skip form inputs & reduced motion)
        window.addEventListener("mousedown", (e) => {
          if (!finePointer || reducedMotion) return;
          if (e.target.closest?.("input, textarea, select")) return;
          penBuddy.classList.add("clicking");
          for (let i = 0; i < 6; i++) {
            const dot = document.createElement("div");
            dot.className = "ink-splatter-dot";
            const size = 3 + Math.random() * 4;
            dot.style.width = `${size}px`;
            dot.style.height = `${size}px`;
            dot.style.left = `${e.clientX}px`;
            dot.style.top = `${e.clientY}px`;
            document.body.appendChild(dot);
            const ang = Math.random() * Math.PI * 2;
            const dist = 14 + Math.random() * 24;
            dot.animate(
              [
                { transform: "translate(-50%, -50%) scale(1)", opacity: 0.9 },
                {
                  transform: `translate(calc(-50% + ${Math.cos(ang) * dist}px), calc(-50% + ${Math.sin(ang) * dist}px)) scale(0.2)`,
                  opacity: 0,
                },
              ],
              { duration: 380, easing: "cubic-bezier(0.16, 1, 0.3, 1)" },
            ).onfinish = () => dot.remove();
          }
        });
        window.addEventListener("mouseup", () =>
          penBuddy.classList.remove("clicking"),
        );

        function animateLoop() {
          requestAnimationFrame(animateLoop);

          // Vertical scroll ink bar (uses cached maxDocScroll)
          if (scrollInkFill) {
            scrollInkFill.style.height = `${Math.min(100, (window.scrollY / maxDocScroll) * 100).toFixed(1)}%`;
          }

          if (reducedMotion) {
            for (let i = 0; i < parallaxEls.length; i++) {
              parallaxEls[i].style.transform = "";
            }
            return;
          }

          smoothMX += (normMX - smoothMX) * 0.08;
          smoothMY += (normMY - smoothMY) * 0.08;
          smoothScroll += (window.scrollY - smoothScroll) * 0.12;

          // Ink Pen Buddy spring physics (desktop fine pointers only)
          if (finePointer) {
            buddyX += (rawMX - buddyX) * 0.24;
            buddyY += (rawMY - buddyY) * 0.24;
            buddyTilt *= 0.86;
            const tx = pointerInside ? buddyX - 6 : -120;
            const ty = pointerInside ? buddyY - 4 : -120;
            penBuddy.style.transform = `translate3d(${tx.toFixed(1)}px, ${ty.toFixed(1)}px, 0) rotate(${buddyTilt.toFixed(1)}deg)`;

            const lookX = Math.max(
              -1.1,
              Math.min(1.1, (rawMX - buddyX) * 0.08),
            );
            const lookY = Math.max(
              -1.1,
              Math.min(1.1, (rawMY - buddyY) * 0.08),
            );
            if (buddyPupils.length === 2) {
              buddyPupils[0].setAttribute("cx", (19 + lookX).toFixed(2));
              buddyPupils[0].setAttribute("cy", (25 + lookY).toFixed(2));
              buddyPupils[1].setAttribute("cx", (25.5 + lookX).toFixed(2));
              buddyPupils[1].setAttribute("cy", (25 + lookY).toFixed(2));
            }
          }

          // Multi-layer scroll + mouse depth parallax
          for (let i = 0; i < parallaxEls.length; i++) {
            const el = parallaxEls[i];
            const spd = parseFloat(el.dataset.scrollSpeed) || 0;
            const depth = parseFloat(el.dataset.depth) || 0;
            el.style.transform = `translate3d(${(smoothMX * depth).toFixed(1)}px, ${(smoothScroll * spd + smoothMY * depth).toFixed(1)}px, 0)`;
          }

          // Hero 'O' eyes tracking
          if (eyePupilL && eyePupilR) {
            eyePupilL.setAttribute("cx", (28 + smoothMX * 2.5).toFixed(1));
            eyePupilL.setAttribute("cy", (35 + smoothMY * 2.5).toFixed(1));
            eyePupilR.setAttribute("cx", (44 + smoothMX * 2.5).toFixed(1));
            eyePupilR.setAttribute("cy", (35 + smoothMY * 2.5).toFixed(1));
          }

          // Draw fading Ink Trail ribbon (decay ALL points including index 0)
          if (inkTrailOn && trailPoints.length > 0) {
            inkCtx.clearRect(0, 0, inkViewW, inkViewH);
            for (let i = 0; i < trailPoints.length; i++) {
              trailPoints[i].life -= 0.025;
            }
            for (let i = 1; i < trailPoints.length; i++) {
              const p0 = trailPoints[i - 1];
              const p1 = trailPoints[i];
              if (p1.life <= 0) continue;
              inkCtx.beginPath();
              inkCtx.moveTo(p0.x, p0.y);
              inkCtx.lineTo(p1.x, p1.y);
              inkCtx.strokeStyle = `rgba(24, 24, 27, ${(Math.max(0, p1.life) * 0.45).toFixed(2)})`;
              inkCtx.lineWidth = Math.max(1, p1.life * 3.2);
              inkCtx.lineCap = "round";
              inkCtx.stroke();
            }
            while (trailPoints.length > 0 && trailPoints[0].life <= 0) {
              trailPoints.shift();
            }
          }
        }
        requestAnimationFrame(animateLoop);

        // =========================================================================
        // 6. INTERACTIVE 3D KEYCAPS ([A][J][A][Y])
        // =========================================================================
        const keycaps = Array.from(document.querySelectorAll(".keycap-btn"));
        const statusBadge = document.getElementById("status-badge");
        const statuses = [
          "UI/UX Designer",
          "Design Systems",
          "Design Engineer",
          "Pune, India",
        ];
        let statusIdx = 0;
        const GLYPHS = ["✦", "◇", "+", "*", "→"];
        const COLORS = ["#18181B", "#33691E", "#0D99FF", "#FF4D4F"];

        function burstConfetti(x, y) {
          if (reducedMotion) return;
          for (let i = 0; i < 6; i++) {
            const el = document.createElement("span");
            el.className = "ink-confetti";
            el.textContent = GLYPHS[Math.floor(Math.random() * GLYPHS.length)];
            el.style.color = COLORS[Math.floor(Math.random() * COLORS.length)];
            el.style.left = `${x}px`;
            el.style.top = `${y}px`;
            document.body.appendChild(el);
            const ang = -Math.PI / 2 + (Math.random() - 0.5) * 2.1;
            const dist = 42 + Math.random() * 62;
            el.animate(
              [
                { transform: "translate(-50%, -50%) scale(0.6)", opacity: 1 },
                {
                  transform: `translate(calc(-50% + ${Math.cos(ang) * dist}px), calc(-50% + ${Math.sin(ang) * dist}px)) scale(1.08)`,
                  opacity: 0,
                },
              ],
              { duration: 600, easing: "cubic-bezier(0.16, 1, 0.3, 1)" },
            ).onfinish = () => el.remove();
          }
        }

        function pressKeycap(btn) {
          btn.classList.add("pressed");
          setTimeout(() => btn.classList.remove("pressed"), 130);
          SoundEngine.click(0.92 + (Number(btn.dataset.idx) || 0) * 0.08);
          const r = btn.getBoundingClientRect();
          burstConfetti(r.left + r.width / 2, r.top + 8);
          statusBadge.textContent = statuses[statusIdx];
          statusIdx = (statusIdx + 1) % statuses.length;
        }

        keycaps.forEach((btn) =>
          btn.addEventListener("click", () => pressKeycap(btn)),
        );

        let lastA = 0;
        window.addEventListener("keydown", (e) => {
          if (e.metaKey || e.ctrlKey || e.altKey) return;
          if (
            ["INPUT", "TEXTAREA", "SELECT"].includes(
              document.activeElement.tagName,
            )
          )
            return;
          const k = e.key.toLowerCase();
          if (k === "a") {
            pressKeycap(keycaps[lastA === 0 ? 0 : 2]);
            lastA = lastA === 0 ? 2 : 0;
          } else if (k === "j") {
            pressKeycap(keycaps[1]);
          } else if (k === "y") {
            pressKeycap(keycaps[3]);
          }
        });

        // =========================================================================
        // 7. HIGH-FI VS WIREFRAME CROSSFADE & CASE NOTES DRAWER
        // =========================================================================
        document.querySelectorAll(".mode-toggle-btn").forEach((btn) => {
          btn.addEventListener("click", () => {
            const proj = btn.dataset.project;
            const mode = btn.dataset.mode;
            SoundEngine.click(1.08);

            document
              .getElementById(`${proj}-hifi`)
              .classList.toggle("is-hidden", mode !== "hifi");
            document
              .getElementById(`${proj}-wire`)
              .classList.toggle("is-hidden", mode !== "wire");

            document
              .querySelectorAll(`.mode-toggle-btn[data-project="${proj}"]`)
              .forEach((b) => {
                const active = b === btn;
                b.setAttribute("aria-pressed", String(active));
                b.classList.toggle("bg-white", active);
                b.classList.toggle("text-[#18181B]", active);
                b.classList.toggle("shadow-sm", active);
                b.classList.toggle("text-[#52525B]", !active);
              });
          });
        });

        document.querySelectorAll(".case-notes-btn").forEach((btn) => {
          btn.addEventListener("click", () => {
            const target = document.getElementById(btn.dataset.target);
            if (!target) return;
            const isOpen = target.classList.toggle("open");
            btn.setAttribute("aria-expanded", String(isOpen));
            const icon = btn.querySelector(".notes-icon");
            if (icon) icon.textContent = isOpen ? "−" : "+";
            SoundEngine.click(isOpen ? 1.12 : 0.92);
            setTimeout(updateMaxScroll, 350);
          });
        });

        // =========================================================================
        // 8. SKILL PILL YELLOW MARKER RELATED HIGHLIGHT (HOVER, FOCUS, TAP)
        // =========================================================================
        const skillPills = document.querySelectorAll(".skill-pill");
        let pinnedGroup = null;

        function applySkillHighlight(grp) {
          skillPills.forEach((p) => {
            p.classList.toggle(
              "highlighted",
              Boolean(grp) && p.dataset.group === grp,
            );
          });
        }

        skillPills.forEach((pill) => {
          const grp = pill.dataset.group;
          pill.addEventListener("mouseenter", () => applySkillHighlight(grp));
          pill.addEventListener("mouseleave", () =>
            applySkillHighlight(pinnedGroup),
          );
          pill.addEventListener("focus", () => applySkillHighlight(grp));
          pill.addEventListener("blur", () => applySkillHighlight(pinnedGroup));
          pill.addEventListener("click", () => {
            pinnedGroup = pinnedGroup === grp ? null : grp;
            applySkillHighlight(pinnedGroup);
            SoundEngine.click(pinnedGroup ? 1.12 : 0.95);
          });
        });

        // =========================================================================
        // 9. SCROLL-TRIGGERED SVG INK-DRAW REVEALS
        // =========================================================================
        const drawPaths = document.querySelectorAll(".draw-path");
        if (reducedMotion) {
          drawPaths.forEach((p) => p.classList.add("drawn"));
        } else {
          const drawObserver = new IntersectionObserver(
            (entries) => {
              entries.forEach((entry) => {
                if (entry.isIntersecting) {
                  entry.target.classList.add("drawn");
                  drawObserver.unobserve(entry.target);
                }
              });
            },
            { threshold: 0.2 },
          );
          drawPaths.forEach((p) => drawObserver.observe(p));
        }

        // =========================================================================
        // 10. CONTACT POSTCARD: LIVE IST CLOCK, COPY EMAIL & HONEST SUBMISSION
        // =========================================================================
        const istClock = document.getElementById("ist-clock");
        function updateIST() {
          try {
            istClock.textContent = `${new Intl.DateTimeFormat("en-IN", {
              timeZone: "Asia/Kolkata",
              hour: "2-digit",
              minute: "2-digit",
              second: "2-digit",
              hour12: false,
            }).format(new Date())} IST`;
          } catch (_) {
            istClock.textContent = "IST";
          }
        }
        updateIST();
        setInterval(updateIST, 1000);

        const copyEmailKey = document.getElementById("copy-email-key");
        const copyEmailText = document.getElementById("copy-email-text");
        copyEmailText.textContent = `${CONFIG.email} — Copy`;

        copyEmailKey.addEventListener("click", async () => {
          SoundEngine.click(1.15);
          const ok = await copyText(CONFIG.email);
          if (ok) {
            showToast(`Copied! ${CONFIG.email}`);
            copyEmailText.textContent = "Copied! ✓";
          } else {
            showToast("Copy blocked — please copy email manually");
            copyEmailText.textContent = CONFIG.email;
          }
          setTimeout(() => {
            copyEmailText.textContent = `${CONFIG.email} — Copy`;
          }, 2200);
        });

        const postcardForm = document.getElementById("postcard-form");
        const sentStamp = document.getElementById("sent-stamp");
        const pcStatus = document.getElementById("pc-status");
        postcardForm.addEventListener("submit", async (e) => {
          e.preventDefault();
          const name = document.getElementById("pc-name").value.trim();
          const email = document.getElementById("pc-email").value.trim();
          const message = document.getElementById("pc-msg").value.trim();
          if (!name || !email || !message) return;

          SoundEngine.click(0.85);

          if (CONFIG.formEndpoint) {
            try {
              const res = await fetch(CONFIG.formEndpoint, {
                method: "POST",
                headers: {
                  "Content-Type": "application/json",
                  Accept: "application/json",
                },
                body: JSON.stringify({ name, email, message }),
              });
              if (!res.ok) throw new Error("Request failed");
              pcStatus.textContent = "Stamped & sent!";
              sentStamp.classList.add("stamped");
              pcStatus.classList.remove("hidden");
              postcardForm.reset();
            } catch (_) {
              showToast("Could not send — opening email draft instead");
              const subj = encodeURIComponent(`Portfolio inquiry from ${name}`);
              const body = encodeURIComponent(
                `From: ${name} <${email}>\n\n${message}`,
              );
              window.location.href = `mailto:${CONFIG.email}?subject=${subj}&body=${body}`;
              return;
            }
          } else {
            // No backend endpoint configured yet: open a pre-filled email draft
            const subj = encodeURIComponent(`Portfolio inquiry from ${name}`);
            const body = encodeURIComponent(
              `From: ${name} <${email}>\n\n${message}`,
            );
            pcStatus.textContent = "Opening email draft…";
            sentStamp.classList.add("stamped");
            pcStatus.classList.remove("hidden");
            window.location.href = `mailto:${CONFIG.email}?subject=${subj}&body=${body}`;
            postcardForm.reset();
          }

          setTimeout(() => {
            sentStamp.classList.remove("stamped");
            pcStatus.classList.add("hidden");
          }, 4500);
        });
      })();
    </script>

    <!-- ===================================================================== -->
    <!-- ENHANCED THREE.JS 3D PARALLAX OVERLAY (SAFE FALLBACK + INTERACTIVE)   -->
    <!-- ===================================================================== -->
    <canvas id="gl" aria-hidden="true"></canvas>
    <script type="module">
      import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js";

      const canvas = document.getElementById("gl");
      const hiddenEls = [];

      const restoreFallbacks = () => {
        hiddenEls.forEach((el) => {
          el.style.opacity = "";
        });
      };

      let renderer;
      try {
        renderer = new THREE.WebGLRenderer({
          canvas,
          alpha: true,
          antialias: true,
          powerPreference: "high-performance",
        });
      } catch (_) {
        restoreFallbacks();
        throw new Error("WebGL unavailable — keeping SVG fallbacks.");
      }

      canvas.addEventListener("webglcontextlost", (e) => {
        e.preventDefault();
        restoreFallbacks();
      });

      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
      renderer.toneMapping = THREE.ACESFilmicToneMapping;
      renderer.toneMappingExposure = 1.05;

      const scene = new THREE.Scene();
      const cam = new THREE.OrthographicCamera(0, 1, 0, -1, -1000, 1000);

      const resize = () => {
        renderer.setSize(window.innerWidth, window.innerHeight, false);
        cam.right = window.innerWidth;
        cam.bottom = -window.innerHeight;
        cam.updateProjectionMatrix();
      };
      window.addEventListener("resize", resize, { passive: true });
      resize();

      scene.add(new THREE.HemisphereLight(0xffffff, 0x8a877d, 2.0));
      const sun = new THREE.DirectionalLight(0xffffff, 1.5);
      sun.position.set(-1.2, 2.2, 3.2);
      scene.add(sun);
      const rim = new THREE.DirectionalLight(0xfef08a, 0.55);
      rim.position.set(2, -1, 1.5);
      scene.add(rim);

      const mat = (c, opts = {}) =>
        new THREE.MeshStandardMaterial({
          color: c,
          roughness: 0.34,
          metalness: 0.04,
          ...opts,
        });

      const add = (p, g, mOrC, x = 0, y = 0, z = 0) => {
        const m = typeof mOrC === "object" ? mOrC : mat(mOrC);
        const mesh = new THREE.Mesh(g, m);
        mesh.position.set(x, y, z);
        p.add(mesh);
        return mesh;
      };

      const box = (w, h, d) => new THREE.BoxGeometry(w, h, d);
      const cyl = (r, h, seg = 48) => new THREE.CylinderGeometry(r, r, h, seg);

      function makeCanvasTex(w, h, drawFn) {
        const c = document.createElement("canvas");
        c.width = w;
        c.height = h;
        const ctx = c.getContext("2d");
        drawFn(ctx, w, h);
        const tex = new THREE.CanvasTexture(c);
        tex.colorSpace = THREE.SRGBColorSpace;
        tex.anisotropy = 4;
        return tex;
      }

      // Interactive animation state driven by DOM clicks/hover
      const animState = {
        starSpin: 0,
        eraserWiggle: 0,
        fanTarget: 0,
        fanAmount: 0,
        pantoneCards: [],
        steamPuffs: [],
      };

      window.__ajay3D = {
        spinStar() {
          animState.starSpin = 1.0;
        },
        wiggleEraser() {
          animState.eraserWiggle = 1.0;
        },
        setFan(open) {
          animState.fanTarget = open ? 1 : 0;
        },
      };

      // Procedural textures preserving the original handcrafted labels & details
      const starLabelTex = makeCanvasTex(256, 256, (ctx, w, h) => {
        ctx.clearRect(0, 0, w, h);
        ctx.translate(w / 2, h / 2);
        ctx.rotate(-0.1);
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        ctx.fillStyle = "rgba(255,255,255,0.96)";
        ctx.font = "700 28px 'JetBrains Mono', monospace";
        ctx.fillText("UI / UX", 0, -18);
        ctx.fillStyle = "#FEF08A";
        ctx.font = "800 40px 'Poppins', sans-serif";
        ctx.fillText("2026", 0, 22);
      });

      const coffeeTex = makeCanvasTex(256, 256, (ctx, w, h) => {
        const cx = w / 2;
        const cy = h / 2;
        ctx.fillStyle = "#4A2E1B";
        ctx.beginPath();
        ctx.arc(cx, cy, w / 2, 0, Math.PI * 2);
        ctx.fill();
        // Subtle crema ring
        ctx.strokeStyle = "rgba(214, 175, 130, 0.35)";
        ctx.lineWidth = 10;
        ctx.beginPath();
        ctx.arc(cx, cy, w * 0.42, 0, Math.PI * 2);
        ctx.stroke();
        // Latte art heart
        ctx.fillStyle = "rgba(239, 228, 210, 0.9)";
        ctx.beginPath();
        ctx.moveTo(cx, cy + 44);
        ctx.bezierCurveTo(cx, cy + 44, cx - 54, cy + 4, cx - 54, cy - 22);
        ctx.bezierCurveTo(cx - 54, cy - 42, cx - 34, cy - 52, cx - 22, cy - 52);
        ctx.bezierCurveTo(cx - 10, cy - 52, cx - 4, cy - 44, cx, cy - 32);
        ctx.bezierCurveTo(cx + 4, cy - 44, cx + 10, cy - 52, cx + 22, cy - 52);
        ctx.bezierCurveTo(cx + 34, cy - 52, cx + 54, cy - 42, cx + 54, cy - 22);
        ctx.bezierCurveTo(cx + 54, cy + 4, cx, cy + 44, cx, cy + 44);
        ctx.fill();
      });

      const eraserTex = makeCanvasTex(256, 160, (ctx, w, h) => {
        const grad = ctx.createLinearGradient(0, 0, w, h);
        grad.addColorStop(0, "#FF9AA8");
        grad.addColorStop(0.65, "#F26B7A");
        grad.addColorStop(1, "#DF5365");
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, w, h);
        ctx.fillStyle = "rgba(255,255,255,0.88)";
        ctx.font = "700 38px 'JetBrains Mono', monospace";
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        ctx.fillText("ERASE", w / 2, h / 2 + 2);
      });

      const rulerTex = makeCanvasTex(512, 96, (ctx, w, h) => {
        ctx.clearRect(0, 0, w, h);
        ctx.fillStyle = "rgba(24,24,27,0.72)";
        ctx.font = "600 18px 'JetBrains Mono', monospace";
        const labels = ["0", "16", "32", "48", "64px"];
        const total = 16;
        for (let i = 0; i <= total; i++) {
          const x = 18 + i * ((w - 36) / total);
          const tall = i % 4 === 0;
          const mid = i % 2 === 0;
          const tickH = tall ? 44 : mid ? 28 : 18;
          ctx.fillRect(x - 1, h - tickH, 2.2, tickH);
          if (tall) {
            ctx.fillText(labels[i / 4] || "", Math.min(x - 6, w - 58), 30);
          }
        }
      });

      const makePantoneCardTex = (hex) =>
        makeCanvasTex(160, 320, (ctx, w, h) => {
          ctx.fillStyle = "#FFFFFF";
          ctx.fillRect(0, 0, w, h);
          ctx.fillStyle = hex;
          ctx.fillRect(14, 14, w - 28, 210);
          ctx.fillStyle = "#52525B";
          ctx.font = "600 22px 'JetBrains Mono', monospace";
          ctx.textAlign = "left";
          ctx.fillText(hex.toUpperCase(), 16, 268);
        });

      // Every model is built roughly 100 units wide
      const build = {
        "#clay-star": (g) => {
          const s = new THREE.Shape();
          for (let i = 0; i < 16; i++) {
            const a = (i / 16) * Math.PI * 2;
            const r = i % 2 ? 34 : 50;
            s[i ? "lineTo" : "moveTo"](Math.cos(a) * r, Math.sin(a) * r);
          }
          const geo = new THREE.ExtrudeGeometry(s, {
            depth: 10,
            bevelThickness: 6,
            bevelSize: 4,
            bevelSegments: 4,
          });
          geo.center();
          add(g, geo, mat(0xff4d4f, { roughness: 0.28, metalness: 0.05 }));
          add(
            g,
            new THREE.PlaneGeometry(58, 58),
            new THREE.MeshBasicMaterial({
              map: starLabelTex,
              transparent: true,
              depthWrite: false,
            }),
            0,
            0,
            12,
          );
          g.userData.type = "star";
        },
        ".coffee-mug-3d": (g) => {
          const m = new THREE.Group();
          g.add(m);
          m.rotation.x = 1.08;
          add(m, cyl(36, 44), mat(0xffffff, { roughness: 0.22 }));
          add(
            m,
            new THREE.CircleGeometry(30, 48),
            new THREE.MeshBasicMaterial({ map: coffeeTex }),
            0,
            22.4,
            0,
          ).rotation.x = -Math.PI / 2;
          add(
            m,
            new THREE.TorusGeometry(33, 3.2, 12, 48),
            0xfaf9f5,
            0,
            22,
            0,
          ).rotation.x = Math.PI / 2;
          add(m, new THREE.TorusGeometry(14, 5, 12, 32), 0xfaf9f5, 40, 0, 0);
          // Subtle floating steam puffs
          for (let i = 0; i < 3; i++) {
            const puff = add(
              g,
              new THREE.SphereGeometry(5, 14, 14),
              new THREE.MeshBasicMaterial({
                color: 0xffffff,
                transparent: true,
                opacity: 0.35,
              }),
              (i - 1) * 10,
              28 + i * 8,
              0,
            );
            puff.userData.phase = i * 2.1;
            animState.steamPuffs.push(puff);
          }
          g.userData.type = "mug";
        },
        "#rubber-eraser": (g) => {
          const pinkMat = mat(0xffffff, { map: eraserTex, roughness: 0.55 });
          add(g, box(64, 42, 22), pinkMat, -18);
          add(g, box(36, 42, 22), mat(0x3b82f6, { roughness: 0.52 }), 32);
          g.userData.tilt = 0.24;
          g.userData.type = "eraser";
        },
        "#pantone-fan": (g) => {
          const hexes = ["#18181b", "#fef08a", "#8bc34a", "#0d99ff"];
          hexes.forEach((hex, i) => {
            const p = new THREE.Group();
            g.add(p);
            p.position.set(-22, -48, i * 4.5);
            const baseRot = 0.14 - i * 0.14;
            const openRot = 0.48 - i * 0.31;
            p.rotation.z = baseRot;
            const cardTex = makePantoneCardTex(hex);
            add(
              p,
              box(54, 112, 3),
              [
                mat(0xffffff),
                mat(0xffffff),
                mat(0xffffff),
                mat(0xffffff),
                mat(0xffffff, { map: cardTex, roughness: 0.4 }),
                mat(0xfaf9f5),
              ],
              22,
              48,
            );
            p.userData.baseRot = baseRot;
            p.userData.openRot = openRot;
            animState.pantoneCards.push(p);
          });
          // Metallic rivet at bottom-left pivot
          add(
            g,
            cyl(6, 22, 24),
            mat(0xcbd5e1, { metalness: 0.7, roughness: 0.25 }),
            -12,
            -38,
            10,
          ).rotation.x = Math.PI / 2;
          g.userData.type = "pantone";
        },
        ".acrylic-ruler": (g) => {
          add(
            g,
            box(100, 18.5, 5),
            new THREE.MeshStandardMaterial({
              color: 0xe2e8f0,
              transparent: true,
              opacity: 0.76,
              roughness: 0.14,
              metalness: 0.08,
            }),
          );
          add(
            g,
            new THREE.PlaneGeometry(96, 17),
            new THREE.MeshBasicMaterial({
              map: rulerTex,
              transparent: true,
              depthWrite: false,
            }),
            0,
            0,
            2.9,
          );
          g.userData.tilt = -0.12;
          g.userData.type = "ruler";
        },
        ".pushpin-3d": (g) => {
          add(
            g,
            new THREE.SphereGeometry(40, 28, 28),
            mat(0xef4444, { roughness: 0.18, metalness: 0.08 }),
            0,
            8,
            22,
          );
          add(
            g,
            cyl(6, 46, 20),
            mat(0x94a3b8, { metalness: 0.75, roughness: 0.25 }),
            0,
            -34,
            0,
          );
          g.userData.type = "pushpin";
        },
      };

      const items = Object.entries(build).flatMap(([sel, make]) =>
        [...document.querySelectorAll(sel)].map((el) => {
          const g = new THREE.Group();
          make(g);
          scene.add(g);
          el.style.opacity = "0";
          hiddenEls.push(el);
          return { el, g };
        }),
      );

      // Motion & pointer media queries
      const stillMQ = window.matchMedia("(prefers-reduced-motion: reduce)");
      const fineMQ = window.matchMedia("(hover: hover) and (pointer: fine)");
      let still = stillMQ.matches;
      let fine = fineMQ.matches;
      stillMQ.addEventListener?.("change", (e) => (still = e.matches));
      fineMQ.addEventListener?.("change", (e) => (fine = e.matches));

      // Paper plane companion (desktop fine-pointer only, offset from Ink Pen Buddy)
      const mouse = { x: -200, y: -200 };
      const pos = { x: -200, y: -200 };
      let hover = null;
      let angle = 0;

      window.addEventListener(
        "pointermove",
        (e) => {
          if (!fine || e.pointerType === "touch") return;
          mouse.x = e.clientX;
          mouse.y = e.clientY;
          hover = e.target.closest?.("a,button,.obj-3d,.skill-pill") || null;
        },
        { passive: true },
      );

      document.addEventListener("mouseleave", () => {
        mouse.x = -200;
        mouse.y = -200;
        hover = null;
      });

      const plane = new THREE.Group();
      const body = new THREE.Group();
      plane.add(body);
      scene.add(plane);

      const wing = (pts, c) => {
        const g = new THREE.BufferGeometry().setFromPoints(
          pts.map((p) => new THREE.Vector3(...p)),
        );
        g.computeVertexNormals();
        const m = mat(c);
        m.side = THREE.DoubleSide;
        body.add(new THREE.Mesh(g, m));
      };
      const nose = [26, 0, 0];
      wing([nose, [-20, 18, 6], [-12, 2, 0]], 0xffffff);
      wing([nose, [-12, -2, 0], [-20, -18, 6]], 0xe8f0dc);
      wing([nose, [-12, 2, 0], [-18, 0, -12]], 0x8bc34a);
      wing([nose, [-18, 0, -12], [-12, -2, 0]], 0x33691e);

      function fly(s) {
        if (!fine || mouse.x < -100) {
          plane.visible = false;
          return;
        }
        let tx = mouse.x - 56;
        let ty = mouse.y + 44;
        if (hover?.isConnected) {
          const r = hover.getBoundingClientRect();
          tx = r.x + r.width / 2;
          ty = r.y - 24 + (still ? 0 : Math.sin(s * 4) * 4);
        }
        if (still) {
          pos.x = tx;
          pos.y = ty;
          angle = 0.35;
          body.rotation.x = -0.6;
        } else {
          const dx = tx - pos.x;
          const dy = ty - pos.y;
          pos.x += dx * 0.08;
          pos.y += dy * 0.08;
          const want = Math.hypot(dx, dy) > 6 ? Math.atan2(-dy, dx) : 0.35;
          const turn = Math.atan2(
            Math.sin(want - angle),
            Math.cos(want - angle),
          );
          angle += turn * 0.12;
          body.rotation.x = -0.6 + turn * 0.75;
        }
        plane.position.set(pos.x, -pos.y, 100);
        plane.rotation.z = angle;
        plane.visible = true;
      }

      const cards = [...document.querySelectorAll(".notebook-card")];

      renderer.setAnimationLoop((ms) => {
        const s = still ? 0 : ms / 1000;

        // Smooth decay for interactive 3D animations
        if (animState.starSpin > 0.001) animState.starSpin *= 0.9;
        else animState.starSpin = 0;

        if (animState.eraserWiggle > 0.001) animState.eraserWiggle *= 0.88;
        else animState.eraserWiggle = 0;

        animState.fanAmount +=
          (animState.fanTarget - animState.fanAmount) * (still ? 1 : 0.14);

        animState.pantoneCards.forEach((p) => {
          p.rotation.z =
            p.userData.baseRot +
            (p.userData.openRot - p.userData.baseRot) * animState.fanAmount;
        });

        animState.steamPuffs.forEach((puff) => {
          if (still) {
            puff.visible = false;
            return;
          }
          puff.visible = true;
          const t = (s * 0.7 + puff.userData.phase) % 1;
          puff.position.y = 26 + t * 34;
          puff.position.x = Math.sin(t * Math.PI * 2 + puff.userData.phase) * 7;
          const sc = 0.55 + t * 0.9;
          puff.scale.setScalar(sc);
          puff.material.opacity = Math.sin(t * Math.PI) * 0.34;
        });

        // Batch ALL DOM reads before writes to avoid layout thrashing
        const itemRects = items.map(({ el }) => el.getBoundingClientRect());
        const useCardParallax = !still && window.innerWidth > 900;
        const cardRects = useCardParallax
          ? cards.map((c) => c.parentElement.getBoundingClientRect())
          : null;

        items.forEach(({ el, g }, i) => {
          const r = itemRects[i];
          g.visible = r.width > 0 && r.bottom > 0 && r.top < window.innerHeight;
          if (!g.visible) return;
          g.position.set(r.x + r.width / 2, -(r.y + r.height / 2), 0);
          const targetWidth = el.matches(".pushpin-3d") ? 26 : r.width;
          g.scale.setScalar(targetWidth / 100);

          let rx = still ? -0.1 : Math.sin(s + i) * 0.22 - 0.14;
          let ry = still ? 0.12 : Math.sin(s * 0.7 + i) * 0.42;
          let rz = g.userData.tilt || 0;

          if (g.userData.type === "star" && animState.starSpin > 0) {
            rz += (1 - animState.starSpin) * Math.PI * 2;
            const bounce = 1 + Math.sin(animState.starSpin * Math.PI) * 0.18;
            g.scale.multiplyScalar(bounce);
          }
          if (g.userData.type === "eraser" && animState.eraserWiggle > 0) {
            rz +=
              Math.sin(animState.eraserWiggle * 26) *
              animState.eraserWiggle *
              0.35;
          }
          g.rotation.set(rx, ry, rz);
        });

        if (useCardParallax) {
          cards.forEach((c, i) => {
            const r = cardRects[i];
            const offset = Math.max(
              -30,
              Math.min(
                30,
                (r.top + r.height / 2 - window.innerHeight / 2) *
                  (i % 2 ? 0.07 : 0.03),
              ),
            );
            c.style.translate = `0 ${offset.toFixed(1)}px`;
          });
        } else {
          cards.forEach((c) => {
            if (c.style.translate) c.style.translate = "";
          });
        }

        fly(s);
        renderer.render(scene, cam);
      });
    </script>
  </body>
</html>
