<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TRIPOTRI — New Year Clovers</title>
  <style>
    :root {
      --ivory: #FAF7F0;
      --ivory-deep: #F2ECE0;
      --matcha: #6E8266;
      --matcha-dark: #54664D;
      --rose: #C8969E;
      --rose-soft: #F6E9EC;
      --ink: #2F332D;
      --muted: #6C7068;
      --gold: #D4B26A;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: var(--ivory);
      color: var(--ink);
      font-family: "Georgia", "Times New Roman", serif;
      min-height: 100dvh;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow-x: hidden;
    }

    .app {
      width: 100%;
      max-width: 440px;
      min-height: 100dvh;
      background: var(--ivory);
      position: relative;
      display: flex;
      flex-direction: column;
      padding: 20px;
    }

    .screen {
      display: none;
      flex: 1;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 18px;
      animation: fadeIn 0.35s ease;
    }
    .screen.active { display: flex; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Top Audio Toggle */
    .audio-btn {
      position: fixed;
      top: 14px;
      right: 14px;
      z-index: 50;
      background: rgba(250, 247, 240, 0.9);
      border: 1px solid rgba(110, 130, 102, 0.35);
      color: var(--matcha-dark);
      border-radius: 999px;
      padding: 6px 12px;
      font-size: 12px;
      cursor: pointer;
    }

    /* Screen 1: Home / Bunny */
    .home-stage {
      position: relative;
      width: 100%;
      text-align: center;
    }
    .home-img {
      width: 100%;
      border-radius: 20px;
      display: block;
      cursor: pointer;
      user-select: none;
      transition: transform 0.25s ease;
    }
    .home-img.squish { transform: scale(0.96, 1.04); }

    .star {
      position: absolute;
      width: 14px;
      height: 14px;
      pointer-events: none;
      background: radial-gradient(circle, #FFF7D6 0%, var(--gold) 65%, transparent 100%);
      clip-path: polygon(50% 0%, 62% 38%, 100% 50%, 62% 62%, 50% 100%, 38% 62%, 0% 50%, 38% 38%);
      animation: twinkle 2.4s infinite ease-in-out;
    }
    .star.s1 { top: 28%; left: 22%; animation-delay: 0s; }
    .star.s2 { top: 26%; right: 20%; animation-delay: 0.7s; }
    .star.s3 { bottom: 22%; left: 50%; transform: translateX(-50%); animation-delay: 1.4s; }
    .star.boost { transform: scale(1.65); filter: brightness(1.4); }

    @keyframes twinkle {
      0%, 100% { opacity: 0.35; transform: scale(0.85); }
      50% { opacity: 1; transform: scale(1.15); }
    }

    .tickle-toast {
      position: fixed;
      top: 22%;
      left: 50%;
      transform: translateX(-50%) translateY(10px);
      background: var(--rose-soft);
      color: var(--ink);
      border: 1px solid var(--rose);
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 14px;
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      z-index: 40;
    }
    .tickle-toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

    /* Shared Buttons & Logo */
    .logo-img {
      max-width: 210px;
      height: auto;
      margin-bottom: 8px;
    }
    .girl-img {
      width: 210px;
      max-width: 72%;
      border-radius: 16px;
    }
    .btn {
      width: 100%;
      max-width: 300px;
      padding: 14px 22px;
      border-radius: 999px;
      font-size: 15px;
      font-family: inherit;
      cursor: pointer;
      transition: transform 0.15s ease, opacity 0.2s ease;
    }
    .btn:active { transform: scale(0.97); }
    .btn-primary {
      background: var(--matcha);
      color: var(--ivory);
      border: none;
    }
    .btn-outline {
      background: var(--rose-soft);
      color: var(--ink);
      border: 1.5px solid var(--rose);
    }
    .btn-ghost {
      width: auto;
      padding: 8px 18px;
      font-size: 13px;
      background: transparent;
      color: var(--muted);
      border: 1px solid rgba(110, 130, 102, 0.35);
    }

    /* Screen 3: Get my CLOVER */
    .unicorn-card {
      width: 100%;
      background: var(--rose-soft);
      border: 1px solid rgba(200, 150, 158, 0.5);
      border-radius: 24px;
      padding: 28px 20px;
      text-align: center;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }
    .badge {
      align-self: center;
      background: var(--ivory);
      color: var(--matcha-dark);
      border: 1px solid var(--matcha);
      padding: 5px 14px;
      border-radius: 999px;
      font-size: 12px;
      letter-spacing: 0.08em;
    }
    .input-pill {
      width: 100%;
      padding: 13px 18px;
      border-radius: 999px;
      border: 1.5px solid var(--matcha);
      background: var(--ivory);
      font-size: 15px;
      text-align: center;
      outline: none;
    }

    /* Screen 4: Fixed Single Letter Studio */
    .letter-sheet {
      width: 100%;
      background: #FFFDF8;
      border: 1px solid rgba(110, 130, 102, 0.25);
      border-radius: 18px;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      box-shadow: 0 10px 30px rgba(47, 51, 45, 0.06);
    }
    .photo-slot {
      width: 100%;
      aspect-ratio: 16 / 9;
      background: var(--ivory-deep);
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      cursor: pointer;
      position: relative;
    }
    .photo-slot img { width: 100%; height: 100%; object-fit: cover; }
    .letter-textarea {
      width: 100%;
      min-height: 170px;
      border: none;
      background: transparent;
      resize: vertical;
      font-family: inherit;
      font-size: 15px;
      line-height: 1.75;
      color: var(--ink);
      outline: none;
    }
    .sticker-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }
    .sticker-slot {
      min-height: 64px;
      border-radius: 12px;
      background: var(--ivory);
      border: 1px dashed rgba(110, 130, 102, 0.4);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 26px;
      cursor: pointer;
    }
    .signoff {
      display: flex;
      justify-content: space-between;
      font-style: italic;
      font-size: 14px;
      color: var(--muted);
      padding-top: 6px;
      border-top: 1px solid rgba(110, 130, 102, 0.18);
    }

    /* Screen 5: Envelopes & Reveal */
    .envelope-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      width: 100%;
    }
    .env-card {
      background: var(--ivory-deep);
      border: 1.5px solid transparent;
      border-radius: 14px;
      padding: 8px;
      cursor: pointer;
      text-align: center;
      font-size: 11px;
    }
    .env-card.selected { border-color: var(--matcha); }
    .env-card img { width: 100%; height: 74px; object-fit: cover; border-radius: 10px; }

    .stage-box {
      width: 100%;
      min-height: 280px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 12px;
    }
    .stage-env {
      width: 240px;
      border-radius: 16px;
      cursor: pointer;
      transition: transform 0.6s ease, opacity 0.5s ease;
    }
    .stage-env.opened { transform: translateY(-24px) scale(0.92); opacity: 0.35; }
    .extracted-letter {
      width: 100%;
      cursor: pointer;
      transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* Fullscreen Reader */
    .fullscreen-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: var(--ivory);
      z-index: 100;
      padding: 20px;
      overflow-y: auto;
      flex-direction: column;
      gap: 14px;
    }
    .fullscreen-overlay.open { display: flex; }
    .action-bar { display: flex; gap: 10px; flex-wrap: wrap; justify-content: center; }

    /* My Clovers */
    .clover-list { width: 100%; display: flex; flex-direction: column; gap: 10px; }
    .clover-item {
      background: #FFFDF8;
      border: 1px solid rgba(110, 130, 102, 0.25);
      border-radius: 14px;
      padding: 12px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 14px;
    }
  </style>
</head>
<body>
  <button class="audio-btn" id="audioToggle" type="button">Lofi: Off</button>
  <div class="tickle-toast" id="tickleToast">Hehe, That Tickles!</div>

  <main class="app">
    <!-- 1. Home -->
    <section class="screen active" id="screen-home">
      <div class="home-stage">
        <img id="homeMascot" class="home-img" alt="Bunny Mascot" onclick="patBunny()" />
        <span class="star s1"></span>
        <span class="star s2"></span>
        <span class="star s3"></span>
      </div>
    </section>

    <!-- 2. Second Screen Options -->
    <section class="screen" id="screen-menu">
      <img id="menuLogo" class="logo-img" alt="TRIPOTRI" />
      <img id="menuGirl" class="girl-img" alt="Clover Girl" />
      <button class="btn btn-primary" onclick="goScreen('screen-name')">Get my CLOVER</button>
      <button class="btn btn-outline" onclick="openComposer('direct')">Give someone CLOVER</button>
      <button class="btn btn-ghost" onclick="renderMyClovers(); goScreen('screen-my')">My CLOVERS</button>
    </section>

    <!-- 3. Get my CLOVER Name Entry -->
    <section class="screen" id="screen-name">
      <img id="nameLogo" class="logo-img" alt="TRIPOTRI" />
      <div class="unicorn-card">
        <span class="badge">OH UNICORN!</span>
        <p style="font-size: 16px;">your name, please...</p>
        <input id="ownerNameInput" class="input-pill" type="text" placeholder="Type your name" maxlength="32" />
        <button class="btn btn-primary" onclick="submitOwnerName()">Continue</button>
      </div>
      <button class="btn btn-ghost" onclick="goScreen('screen-menu')">Back</button>
    </section>

    <!-- 4. Fixed Single Letter Studio -->
    <section class="screen" id="screen-letter">
      <div class="letter-sheet">
        <div class="photo-slot" onclick="document.getElementById('photoInput').click()">
          <span id="photoPlaceholder" style="font-size:13px; color:var(--muted);">+ Add image</span>
          <img id="photoPreview" style="display:none;" alt="Uploaded letter photo" />
        </div>
        <input id="photoInput" type="file" accept="image/*" hidden onchange="handlePhoto(event)" />

        <textarea id="letterBody" class="letter-textarea" placeholder="Write your New Year letter..."></textarea>

        <div class="sticker-row">
          <div class="sticker-slot" id="sticker1" onclick="cycleSticker(1)">🍀</div>
          <div class="sticker-slot" id="sticker2" onclick="cycleSticker(2)">✨</div>
        </div>

        <div class="signoff">
          <span id="toLabel">To: —</span>
          <span id="fromLabel">From: —</span>
        </div>
      </div>

      <button class="btn btn-primary" onclick="saveAndPreviewEnvelope()">Seal & Choose Envelope</button>
      <button class="btn btn-ghost" onclick="goScreen('screen-menu')">Back</button>
    </section>

    <!-- 5. Envelope Selection & Reveal -->
    <section class="screen" id="screen-envelope">
      <div class="envelope-grid" id="envelopeGrid"></div>
      <div class="stage-box">
        <img id="stageEnvelope" class="stage-env" alt="Selected Envelope" onclick="openEnvelope()" />
        <button class="btn btn-outline" id="openFullBtn" style="display:none;" onclick="openFullscreen()">
          Open Full Screen Letter
        </button>
      </div>
      <button class="btn btn-ghost" onclick="goScreen('screen-menu')">Back to Menu</button>
    </section>

    <!-- 6. My CLOVERS -->
    <section class="screen" id="screen-my">
      <h2 style="font-size:18px; color:var(--matcha-dark);">My CLOVERS</h2>
      <div class="clover-list" id="cloverList"></div>
      <button class="btn btn-ghost" onclick="goScreen('screen-menu')">Back</button>
    </section>
  </main>

  <!-- Fullscreen Reader -->
  <div class="fullscreen-overlay" id="fullscreenOverlay">
    <div class="letter-sheet" id="fullscreenSheet"></div>
    <div class="action-bar">
      <button class="btn btn-primary" style="width:auto;" onclick="shareLetter()">Share</button>
      <button class="btn btn-outline" style="width:auto;" onclick="downloadSnapshot()">Save Image</button>
      <button class="btn btn-ghost" onclick="closeFullscreen()">Close</button>
    </div>
  </div>

  <script>
    // Time-lock toggle (set true for Dec 31, 2026 unlock)
    const LOCK_ENABLED = false;
    const UNLOCK_DATE = new Date("2026-12-31T00:00:00");

    // Local asset paths (place these files next to index.html)
    const ASSETS = {
      mascot: "33225.png",
      logo: "33191_2.png",
      girl: "33227.png",
      envelopes: [
        { id: "kraft", label: "Kraft Lace", src: "33250.jpg" },
        { id: "ribbon", label: "Blush Ribbon", src: "33251.jpg" },
        { id: "rhinestone", label: "Rhinestone", src: "33253.jpg" }
      ]
    };

    const STICKERS = ["🍀", "✨", "🌙", "🌸", "💌", "🕊️"];
    const state = {
      mode: "link", // "link" | "direct"
      ownerName: localStorage.getItem("tripotri_owner") || "",
      photoData: "",
      sticker1: "🍀",
      sticker2: "✨",
      envelopeIndex: 0,
      opened: false
    };

    // Init images
    document.getElementById("homeMascot").src = ASSETS.mascot;
    document.getElementById("menuLogo").src = ASSETS.logo;
    document.getElementById("nameLogo").src = ASSETS.logo;
    document.getElementById("menuGirl").src = ASSETS.girl;

    // Gentle blink every ~2.8s
    setInterval(() => {
      const el = document.getElementById("homeMascot");
      el.style.filter = "brightness(0.96)";
      setTimeout(() => (el.style.filter = ""), 140);
    }, 2900);

    // Soft WebAudio lofi & giggle chime
    let audioCtx = null, lofiTimer = null, lofiOn = false;
    function toggleAudio() {
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      lofiOn = !lofiOn;
      document.getElementById("audioToggle").textContent = lofiOn ? "Lofi: On" : "Lofi: Off";
      if (lofiOn) {
        const notes = [261.63, 329.63, 392.0, 493.88];
        let i = 0;
        lofiTimer = setInterval(() => {
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = "sine";
          osc.frequency.value = notes[i++ % notes.length];
          gain.gain.setValueAtTime(0.0001, audioCtx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.02, audioCtx.currentTime + 0.25);
          gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + 1.4);
          osc.connect(gain).connect(audioCtx.destination);
          osc.start();
          osc.stop(audioCtx.currentTime + 1.45);
        }, 1500);
      } else {
        clearInterval(lofiTimer);
      }
    }
    document.getElementById("audioToggle").addEventListener("click", toggleAudio);

    function playGiggle() {
      try {
        const ctx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
        [520, 640, 760].forEach((freq, idx) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = "triangle";
          osc.frequency.value = freq;
          gain.gain.setValueAtTime(0.03, ctx.currentTime + idx * 0.08);
          gain.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + idx * 0.08 + 0.14);
          osc.connect(gain).connect(ctx.destination);
          osc.start(ctx.currentTime + idx * 0.08);
          osc.stop(ctx.currentTime + idx * 0.08 + 0.15);
        });
      } catch (_) {}
    }

    function goScreen(id) {
      document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));
      document.getElementById(id).classList.add("active");
    }

    let patLock = false;
    function patBunny() {
      if (patLock) return;
      patLock = true;
      const img = document.getElementById("homeMascot");
      const stars = document.querySelectorAll(".star");
      const toast = document.getElementById("tickleToast");

      img.classList.add("squish");
      stars.forEach(s => s.classList.add("boost"));
      playGiggle();

      setTimeout(() => toast.classList.add("show"), 50);
      setTimeout(() => {
        toast.classList.remove("show");
        goScreen("screen-menu");
        img.classList.remove("squish");
        stars.forEach(s => s.classList.remove("boost"));
        patLock = false;
      }, 1500);
    }

    function submitOwnerName() {
      const name = document.getElementById("ownerNameInput").value.trim() || "Friend";
      state.ownerName = name;
      localStorage.setItem("tripotri_owner", name);
      openComposer("link");
    }

    function openComposer(mode) {
      state.mode = mode;
      const sender = state.ownerName || "You";
      document.getElementById("toLabel").textContent = mode === "link" ? `To: ${sender}` : "To: Someone Special";
      document.getElementById("fromLabel").textContent = mode === "link" ? "From: A New Year Clover" : `From: ${sender}`;
      goScreen("screen-letter");
    }

    function handlePhoto(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        state.photoData = reader.result;
        const img = document.getElementById("photoPreview");
        img.src = state.photoData;
        img.style.display = "block";
        document.getElementById("photoPlaceholder").style.display = "none";
      };
      reader.readAsDataURL(file);
    }

    function cycleSticker(slot) {
      const key = slot === 1 ? "sticker1" : "sticker2";
      const next = STICKERS[(STICKERS.indexOf(state[key]) + 1) % STICKERS.length];
      state[key] = next;
      document.getElementById("sticker" + slot).textContent = next;
    }

    function saveAndPreviewEnvelope() {
      const body = document.getElementById("letterBody").value.trim() || "Wishing you a calm, bright New Year.";
      const record = {
        id: Date.now(),
        mode: state.mode,
        to: document.getElementById("toLabel").textContent,
        from: document.getElementById("fromLabel").textContent,
        body,
        photoData: state.photoData,
        sticker1: state.sticker1,
        sticker2: state.sticker2,
        envelopeIndex: state.envelopeIndex
      };
      const existing = JSON.parse(localStorage.getItem("tripotri_clovers") || "[]");
      existing.unshift(record);
      localStorage.setItem("tripotri_clovers", JSON.stringify(existing));

      buildEnvelopeGrid();
      state.opened = false;
      document.getElementById("stageEnvelope").classList.remove("opened");
      document.getElementById("openFullBtn").style.display = "none";
      goScreen("screen-envelope");
    }

    function buildEnvelopeGrid() {
      const grid = document.getElementById("envelopeGrid");
      grid.innerHTML = "";
      ASSETS.envelopes.forEach((env, idx) => {
        const card = document.createElement("div");
        card.className = "env-card" + (idx === state.envelopeIndex ? " selected" : "");
        card.innerHTML = `<img src="${env.src}" alt="${env.label}" /><div>${env.label}</div>`;
        card.onclick = () => {
          state.envelopeIndex = idx;
          state.opened = false;
          document.getElementById("openFullBtn").style.display = "none";
          buildEnvelopeGrid();
          syncStageEnvelope();
        };
        grid.appendChild(card);
      });
      syncStageEnvelope();
    }

    function syncStageEnvelope() {
      const stage = document.getElementById("stageEnvelope");
      stage.src = A
