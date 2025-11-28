<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Paranoia at Home</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <!-- Music Toggle -->
  <button id="music-toggle" aria-label="Toggle horror music">♫</button>
  <audio id="bg-music" loop>
    <!-- TODO: Replace "horror.mp3" with your horror audio file -->
    <source src="horror.mp3" type="audio/mpeg" />
    Your browser does not support the audio element.
  </audio>

  <!-- HUD -->
  <header id="hud">
    <div class="hud-item">
      Level: <span id="level-display">1</span> / 4
    </div>
    <div class="hud-item">
      Time Left: <span id="timer-display">05:00</span>
    </div>
    <div class="hud-item">
      Mind: <span id="sanity-display">Stable</span>
    </div>
  </header>

  <!-- Main Game Area -->
  <main id="game">
    <section id="room-wrapper">
      <div id="room" class="room dim">
        <div class="wall wall-left"></div>
        <div class="wall wall-right"></div>

        <div class="wall wall-center">
          <!-- Main door (position can flip left/right) -->
          <div id="door-main" class="door door-right"></div>

          <!-- Extra impossible door -->
          <div id="door-extra" class="door door-left hidden"></div>

          <!-- Blood stain that appears over time -->
          <div id="blood-stain" class="blood hidden"></div>
        </div>

        <!-- Light overlay for flicker effects -->
        <div id="light-overlay" class="light-overlay"></div>
      </div>
    </section>

    <!-- Controls -->
    <section id="controls">
      <button id="start-btn">Start Game</button>
      <button id="move-btn" class="hidden">Move Deeper</button>
      <button id="observe-btn" class="hidden">Question Reality</button>
    </section>

    <!-- Narration / Unreliable thoughts -->
    <section id="narration" aria-live="polite"></section>
  </main>

  <!-- End Screen -->
  <section id="end-screen" class="hidden">
    <h2 id="end-title"></h2>
    <p id="end-message"></p>
    <button id="restart-btn">Play Again</button>
  </section>

  <script src="script.js"></script>
</body>
</html>
/* BASIC RESET */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html,
body {
  height: 100%;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
  background: radial-gradient(circle at top, #222 0%, #050505 60%);
  color: #f5f5f5;
}

/* MUSIC TOGGLE BUTTON */
#music-toggle {
  position: fixed;
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
  border: 1px solid #aa0000;
  background: rgba(10, 10, 10, 0.9);
  color: #ff5555;
  padding: 10px 14px;
  font-size: 20px;
  cursor: pointer;
  border-radius: 50%;
  z-index: 1000;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
}

#music-toggle.active {
  background: #aa0000;
  color: #fff;
  box-shadow: 0 0 15px rgba(255, 50, 50, 0.7);
  transform: translateY(-50%) scale(1.05);
}

#music-toggle:hover {
  transform: translateY(-50%) scale(1.08);
}

/* HUD */
#hud {
  display: flex;
  justify-content: center;
  gap: 2rem;
  padding: 12px 20px;
  background: linear-gradient(to right, #050505, #111111);
  border-bottom: 1px solid #333;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.7);
  font-size: 14px;
}

.hud-item span {
  color: #ff5555;
  font-weight: 600;
}

/* MAIN LAYOUT */
#game {
  margin: 0 auto;
  padding: 24px 16px;
  max-width: 900px;
  text-align: center;
}

/* ROOM */
#room-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 20px;
}

.room {
  position: relative;
  width: 100%;
  max-width: 700px;
  height: 350px;
  background: radial-gradient(circle at top, #1b1b1b 0%, #050505 80%);
  border-radius: 16px;
  overflow: hidden;
  border: 2px solid #222;
  box-shadow: 0 0 30px rgba(0, 0, 0, 0.9);
}

/* Walls */
.wall {
  position: absolute;
  height: 100%;
  background: linear-gradient(to bottom, #141414, #050505);
}

.wall-left,
.wall-right {
  width: 20%;
  top: 0;
}

.wall-left {
  left: 0;
  border-right: 1px solid #222;
}

.wall-right {
  right: 0;
  border-left: 1px solid #222;
}

.wall-center {
  position: absolute;
  left: 20%;
  right: 20%;
  top: 0;
  bottom: 0;
  background: radial-gradient(circle at top, #191919 0%, #050505 80%);
}

/* Doors */
.door {
  position: absolute;
  bottom: 0;
  width: 70px;
  height: 180px;
  background: repeating-linear-gradient(
    90deg,
    #111,
    #111 4px,
    #151515 4px,
    #151515 8px
  );
  border: 2px solid #444;
  border-radius: 3px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.8);
  transition: left 0.4s ease, right 0.4s ease, opacity 0.4s ease;
}

.door::before {
  content: "";
  position: absolute;
  top: 50%;
  right: 12px;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #aa0000;
  box-shadow: 0 0 6px rgba(255, 0, 0, 0.9);
}

/* Door positions */
.door-left {
  left: 18px;
}

.door-right {
  right: 18px;
}

/* Blood Stain */
.blood {
  position: absolute;
  width: 80px;
  height: 120px;
  bottom: 10px;
  left: 50%;
  transform: translateX(-50%);
  background: radial-gradient(circle at top, #ff0000 0%, #550000 60%);
  filter: blur(1px);
  opacity: 0.8;
  border-radius: 40px 40px 0 0;
  box-shadow: 0 0 20px rgba(255, 0, 0, 0.5);
  transition: opacity 0.5s ease;
}

/* Light overlay for flicker / dim states */
.light-overlay {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at center, transparent 0%, #000 80%);
  mix-blend-mode: multiply;
  pointer-events: none;
  transition: background 0.3s ease, opacity 0.3s ease;
}

/* DIM / BRIGHT STATES */
.room.dim .light-overlay {
  opacity: 0.9;
}

.room.bright .light-overlay {
  opacity: 0.4;
}

/* Flicker animation */
.flicker {
  animation: flickerLights 0.18s infinite alternate;
}

@keyframes flickerLights {
  from {
    opacity: 0.8;
  }
  to {
    opacity: 0.1;
  }
}

/* CONTROLS */
#controls {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 16px;
}

#controls button {
  padding: 10px 18px;
  border-radius: 999px;
  border: 1px solid #aa0000;
  background: #161616;
  color: #f5f5f5;
  font-size: 14px;
  cursor: pointer;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  transition: background 0.2s ease, transform 0.1s ease, box-shadow 0.2s ease;
}

#controls button:hover {
  background: #aa0000;
  box-shadow: 0 0 15px rgba(255, 50, 50, 0.6);
  transform: translateY(-1px);
}

#controls button:active {
  transform: translateY(1px) scale(0.98);
}

/* NARRATION */
#narration {
  min-height: 80px;
  padding: 10px 14px;
  border-radius: 12px;
  border: 1px solid #333;
  background: rgba(5, 5, 5, 0.75);
  max-width: 700px;
  margin: 0 auto;
  font-size: 14px;
  line-height: 1.5;
  text-align: left;
}

/* END SCREEN */
#end-screen {
  max-width: 500px;
  margin: 30px auto;
  padding: 20px 18px;
  background: #050505;
  border-radius: 16px;
  border: 1px solid #aa0000;
  text-align: center;
  box-shadow: 0 0 30px rgba(0, 0, 0, 0.9);
}

#end-screen h2 {
  margin-bottom: 10px;
  color: #ff5555;
}

#end-screen p {
  margin-bottom: 16px;
  font-size: 14px;
  line-height: 1.5;
}

#end-screen button {
  padding: 8px 18px;
  border-radius: 999px;
  border: 1px solid #aa0000;
  background: #161616;
  color: #f5f5f5;
  cursor: pointer;
  text-transform: uppercase;
  font-size: 13px;
}

/* UTILITY */
.hidden {
  display: none !important;
}
// =========================
// BASIC GAME STATE
// =========================
const gameState = {
  level: 1,
  maxLevels: 4,
  movesInLevel: 0,
  timerSeconds: 0,
  timerIntervalId: null,
  shiftIntervalId: null,
  inProgress: false,
};

// Level configuration: adjust difficulty, paranoia, etc.
const levelConfigs = [
  {
    id: 1,
    name: "Hairline Cracks",
    description: "Small things are wrong. You tell yourself it's just fatigue.",
    movesToExit: 4,
    shiftInterval: 9000, // ms between automatic shifts
  },
  {
    id: 2,
    name: "Echoes in the Walls",
    description: "Rooms feel longer. Corners feel closer.",
    movesToExit: 5,
    shiftInterval: 7000,
  },
  {
    id: 3,
    name: "Doubled Doors",
    description: "You see exits where there were none. Or were they always there?",
    movesToExit: 6,
    shiftInterval: 6000,
  },
  {
    id: 4,
    name: "No Way Out",
    description: "Every door leads back here. Time leaks away.",
    movesToExit: 7,
    shiftInterval: 5000,
  },
];

// Unreliable narration snippets
const narrationPool = {
  neutral: [
    "The hallway feels… longer than before.",
    "You could swear the light was brighter a moment ago.",
    "The house is quiet. Too quiet.",
    "Your own breathing sounds like someone else’s.",
  ],
  paranoid: [
    "You blink. The door is on the other side of the wall now.",
    "You were sure this wall was clean. The stain pulses in the corner of your eye.",
    "You know this room. You don’t recognize this room.",
    "You touch the wall. It’s warm. Walls aren’t supposed to be warm.",
  ],
  timePressure: [
    "You are losing minutes you never had.",
    "The clock in your head is ticking too loudly.",
    "You feel like you’ve been here longer than five minutes.",
  ],
};

// DOM references
const levelDisplay = document.getElementById("level-display");
const timerDisplay = document.getElementById("timer-display");
const sanityDisplay = document.getElementById("sanity-display");

const roomEl = document.getElementById("room");
const doorMain = document.getElementById("door-main");
const doorExtra = document.getElementById("door-extra");
const bloodStain = document.getElementById("blood-stain");
const lightOverlay = document.getElementById("light-overlay");

const startBtn = document.getElementById("start-btn");
const moveBtn = document.getElementById("move-btn");
const observeBtn = document.getElementById("observe-btn");

const narrationEl = document.getElementById("narration");

const endScreen = document.getElementById("end-screen");
const endTitle = document.getElementById("end-title");
const endMessage = document.getElementById("end-message");
const restartBtn = document.getElementById("restart-btn");

const musicToggle = document.getElementById("music-toggle");
const bgMusic = document.getElementById("bg-music");

// =========================
// UTILITY FUNCTIONS
// =========================

function getCurrentLevelConfig() {
  return levelConfigs[gameState.level - 1];
}

function formatTime(seconds) {
  const m = Math.floor(seconds / 60);
  const s = seconds % 60;
  const mm = m < 10 ? "0" + m : m;
  const ss = s < 10 ? "0" + s : s;
  return `${mm}:${ss}`;
}

function setNarration(text) {
  narrationEl.textContent = text;
}

function pickRandom(arr) {
  return arr[Math.floor(Math.random() * arr.length)];
}

// =========================
// MUSIC CONTROL
// =========================
musicToggle.addEventListener("click", () => {
  if (bgMusic.paused) {
    bgMusic.play().catch(() => {
      // autoplay might be blocked; no need to handle further
    });
    musicToggle.classList.add("active");
  } else {
    bgMusic.pause();
    musicToggle.classList.remove("active");
  }
});

// =========================
// TIMER / LEVEL UPDATES
// =========================

function startTimer(durationSeconds) {
  clearInterval(gameState.timerIntervalId);
  gameState.timerSeconds = durationSeconds;
  timerDisplay.textContent = formatTime(gameState.timerSeconds);

  gameState.timerIntervalId = setInterval(() => {
    gameState.timerSeconds -= 1;
    if (gameState.timerSeconds < 0) {
      gameState.timerSeconds = 0;
    }

    timerDisplay.textContent = formatTime(gameState.timerSeconds);
    updateSanityDisplay();

    if (gameState.timerSeconds === 0) {
      clearInterval(gameState.timerIntervalId);
      handleGameOver("time");
    } else if (gameState.timerSeconds <= 60 && gameState.timerSeconds % 10 === 0) {
      // extra paranoia narration in last minute
      setNarration(pickRandom(narrationPool.timePressure));
    }
  }, 1000);
}

// Mind/sanity text just for feel (no deep mechanic, easy to expand)
function updateSanityDisplay() {
  const remaining = gameState.timerSeconds;
  let statusText = "Stable";

  if (remaining <= 240 && remaining > 150) {
    statusText = "Unsteady";
  } else if (remaining <= 150 && remaining > 60) {
    statusText = "Fracturing";
  } else if (remaining <= 60) {
    statusText = "Gone";
  }

  sanityDisplay.textContent = statusText;
}

// =========================
// ENVIRONMENT UPDATE CODE
// (Key Mechanic: environmental shifts)
// =========================

function resetEnvironment() {
  // base state for new level
  doorMain.classList.remove("door-left");
  doorMain.classList.add("door-right");

  doorExtra.classList.add("hidden");
  bloodStain.classList.add("hidden");

  roomEl.classList.remove("bright");
  roomEl.classList.add("dim");

  lightOverlay.classList.remove("flicker");
}

// Trigger one environment shift (called automatically and by player)
function triggerEnvironmentShift() {
  // Flip main door side sometimes
  if (Math.random() < 0.5) {
    doorMain.classList.toggle("door-left");
    doorMain.classList.toggle("door-right");
  }

  // Show/hide impossible extra door
  if (Math.random() < 0.6) {
    doorExtra.classList.toggle("hidden");
  }

  // Show blood stain over time
  if (Math.random() < 0.7) {
    bloodStain.classList.remove("hidden");
  }

  // Change lighting between dim and bright
  if (Math.random() < 0.5) {
    roomEl.classList.toggle("dim");
    roomEl.classList.toggle("bright");
  }

  // Short flicker for paranoia
  lightOverlay.classList.add("flicker");
  setTimeout(() => lightOverlay.classList.remove("flicker"), 400);

  // Update narration with paranoid text
  setNarration(pickRandom(narrationPool.paranoid));
}

// Start automatic environment shifts for current level
function startEnvironmentShifts() {
  clearInterval(gameState.shiftIntervalId);
  const config = getCurrentLevelConfig();

  gameState.shiftIntervalId = setInterval(() => {
    triggerEnvironmentShift();
  }, config.shiftInterval);
}

// =========================
// LEVEL FLOW
// =========================

function startLevel(levelNumber) {
  gameState.level = levelNumber;
  gameState.movesInLevel = 0;
  gameState.inProgress = true;

  const config = getCurrentLevelConfig();

  levelDisplay.textContent = gameState.level.toString();
  resetEnvironment();

  // 5 minutes per level (300 seconds)
  startTimer(300);
  startEnvironmentShifts();

  startBtn.classList.add("hidden");
  moveBtn.classList.remove("hidden");
  observeBtn.classList.remove("hidden");
  endScreen.classList.add("hidden");

  setNarration(config.description);
}

// Called when player presses "Move Deeper"
function handleMove() {
  if (!gameState.inProgress) return;

  gameState.movesInLevel += 1;

  // small chance to shift the environment
  if (Math.random() < 0.7) {
    triggerEnvironmentShift();
  } else {
    setNarration(pickRandom(narrationPool.neutral));
  }

  const config = getCurrentLevelConfig();
  if (gameState.movesInLevel >= config.movesToExit) {
    handleLevelComplete();
  }
}

// Called when player presses "Question Reality"
function handleObserve() {
  if (!gameState.inProgress) return;

  // Always cause a shift when observing
  triggerEnvironmentShift();
}

// When player reaches exit of current level
function handleLevelComplete() {
  clearInterval(gameState.timerIntervalId);
  clearInterval(gameState.shiftIntervalId);

  if (gameState.level < gameState.maxLevels) {
    setNarration(
      `You force yourself through a door that wasn't there before. The house rearranges itself... Level ${gameState.level +
        1} awaits.`
    );

    gameState.inProgress = false;

    // short pause, then next level
    setTimeout(() => {
      startLevel(gameState.level + 1);
    }, 2500);
  } else {
    // completed final level
    handleGameWin();
  }
}

// =========================
// GAME OVER / VICTORY
// =========================

function handleGameOver(reason) {
  gameState.inProgress = false;
  clearInterval(gameState.shiftIntervalId);

  moveBtn.classList.add("hidden");
  observeBtn.classList.add("hidden");
  startBtn.classList.remove("hidden");

  endScreen.classList.remove("hidden");

  if (reason === "time") {
    endTitle.textContent = "You Stayed Too Long.";
    endMessage.textContent =
      "The house doesn’t need monsters. It only needed your attention. Somewhere between one blink and the next, time slipped, and now this is the only room you remember.";
  } else {
    endTitle.textContent = "You Broke.";
    endMessage.textContent =
      "You stopped trusting the walls. Then the walls stopped trusting you. The layout is fixed now. Only you keep changing.";
  }
}

// When player survives all 4 levels within time
function handleGameWin() {
  gameState.inProgress = false;

  moveBtn.classList.add("hidden");
  observeBtn.classList.add("hidden");
  startBtn.classList.remove("hidden");

  endScreen.classList.remove("hidden");
  endTitle.textContent = "You Escaped. Probably.";
  endMessage.textContent =
    "You step outside. The air is different. The sky is wrong. Your front door is behind you. It has always been behind you. Hasn’t it?";
}

// Restart from level 1
function restartGame() {
  endScreen.classList.add("hidden");
  startLevel(1);
}

// =========================
// BUTTON EVENTS
// =========================

startBtn.addEventListener("click", () => {
  startLevel(1);
});

moveBtn.addEventListener("click", handleMove);
observeBtn.addEventListener("click", handleObserve);

restartBtn.addEventListener("click", restartGame);

// Optional: start with a flavor line
setNarration(
  "You wake up in your own house. Every shadow is exactly where you left it. For now."
);
