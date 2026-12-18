# -<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>Истребители — воздушный бой (вид сбоку)</title>
<style>
  * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
  body {
    margin: 0; overflow: hidden; background: #0a1b30; color: white;
    font: 16px Arial, sans-serif; touch-action: none;
  }
  canvas { display: block; width: 100vw; height: 100vh; }
  .overlay {
    position: fixed; inset: 0; display: flex; align-items: center;
    justify-content: center; background: #06101ddd; text-align: center;
    overflow: auto; padding: 16px; z-index: 10;
  }
  .panel { max-width: 760px; width: 100%; padding: 22px; }
  h1 { color: #8ddcff; margin-top: 0; }
  button {
    color: white; background: #175886; border: 1px solid #70c8ff;
    border-radius: 9px; padding: 12px 16px; font-size: 16px;
    cursor: pointer; touch-action: none;
  }
  button:active, button.active { background: #36a5e2; }
  .planes, .row { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin: 16px 0; }
  .help { color: #c1d5e6; line-height: 1.65; font-size: 14px; }
  #result { display: none; }
  #editorBar {
    display: none; position: fixed; top: 10px; left: 50%; transform: translateX(-50%);
    z-index: 15; background: #071628e6; border: 1px solid #70c8ff;
    border-radius: 12px; padding: 8px 12px; gap: 8px; align-items: center;
    flex-wrap: wrap; justify-content: center; max-width: 94vw; font-size: 14px;
  }
  #editorBar button { padding: 7px 12px; font-size: 14px; }
  #hud {
    position: fixed; top: 10px; left: 10px; z-index: 2; pointer-events: none;
    text-shadow: 0 1px 4px #000; line-height: 1.5; font-size: 14px;
  }
  #controls { display: none; position: fixed; inset: 0; pointer-events: none; z-index: 5; }
  .draggable { pointer-events: auto; touch-action: none; }
  .pad { position: fixed; left: 14px; bottom: 18px; display: grid; gap: 7px; grid-template-columns: repeat(3, 52px); }
  .ctl { min-height: 46px; padding: 6px 8px; font-size: 13px; opacity: .9; }
  .free-btn {
    position: fixed; width: 82px; min-height: 46px; padding: 6px 5px;
    font-size: 12px; opacity: .9; text-align: center; line-height: 1.15;
  }
  #stick {
    position: fixed; left: 190px; bottom: 26px; width: 96px; height: 96px;
    border: 2px solid #a8ddff99; border-radius: 50%; background: #1e5c7b55;
  }
  #nub {
    position: absolute; width: 38px; height: 38px; left: 27px; top: 27px;
    border-radius: 50%; background: #8ddcffaa; pointer-events: none;
  }
  #radar {
    position: fixed; width: 120px; height: 120px; border-radius: 50%;
    border: 2px solid #70c8ff; background: #04101ccc; overflow: hidden;
  }
  #radarCanvas { width: 100%; height: 100%; display: block; }
  #settingsPanel {
    display: none; position: fixed; inset: 0; z-index: 20;
    background: #06101dee; align-items: center; justify-content: center; padding: 16px;
  }
  #settingsPanel .panel { max-width: 680px; }
  .reticle-grid {
    display: grid; grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
    gap: 10px; margin: 16px 0;
  }
  .reticle-item {
    background: #0e2a44; border: 1px solid #2f6d9a; border-radius: 10px;
    padding: 10px; cursor: pointer; text-align: center; font-size: 13px;
    transition: background .15s;
  }
  .reticle-item:hover { background: #154a72; }
  .reticle-item.selected { border-color: #4cff9f; background: #1d5c86; box-shadow: 0 0 0 2px #4cff9f55 inset; }
  .reticle-item canvas { display: block; margin: 0 auto 6px; background: #071628; border-radius: 6px; }
  body.editing .draggable {
    outline: 2px dashed #ffe047;
    outline-offset: 2px;
    cursor: grab;
    opacity: 1;
  }
  body.editing .draggable.selected {
    outline-color: #4cff9f;
    background-color: #216e9a;
  }
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud"></div>

<div id="menu" class="overlay">
  <div class="panel">
    <h1>Истребители: воздушный бой</h1>
    <p>Вид сбоку — выберите самолёт для боя против F-18</p>
    <div class="planes">
      <button onclick="startGame('Су-30СМ2')">Су-30СМ2</button>
      <button onclick="startGame('Су-57')">Су-57</button>
      <button onclick="startGame('Су-27')">Су-27</button>
    </div>
    <div class="row">
      <button onclick="openEditor()">Настроить кнопки</button>
      <button onclick="toggleFullscreen()">Полный экран</button>
    </div>
    <div class="help">
      Телефон: джойстик или стрелки — тангаж и скорость; правые кнопки перетаскиваются по отдельности.<br>
      ПК: W/S — тангаж, A/D — тормоз/газ, R — РЛС/ОЛС, T — захват, Пробел — ракета, F — пушка, C — ЛТЦ, X — Чакра Фролова, Q — смена ракеты.
    </div>
  </div>
</div>

<div id="editorBar">
  <span>Тяните любую кнопку пальцем</span>
  <label>Размер <input id="editScale" type="range" min="0.7" max="1.45" step="0.05" value="1"></label>
  <button onclick="resetLayout()">Сброс</button>
  <button onclick="closeEditor()">Готово</button>
</div>

<div id="result" class="overlay">
  <div class="panel">
    <h1 id="resultTitle">Бой окончен</h1>
    <p id="resultText"></p>
    <div class="row">
      <button onclick="startGame(selectedPlane)">Повторить</button>
      <button onclick="showMenu()">В меню</button>
    </div>
  </div>
</div>

<div id="settingsPanel">
  <div class="panel">
    <h1>Настройки прицела пушки</h1>
    <p>Выберите тип прицела. Настройка сохраняется автоматически.</p>
    <div class="reticle-grid" id="reticleGrid"></div>
    <div class="row">
      <button onclick="closeSettings()">Готово</button>
    </div>
  </div>
</div>

<div id="controls">
  <div id="leftPad" class="pad draggable" data-drag="leftPad">
    <span></span>
    <button class="ctl" data-hold="up">▲</button>
    <span></span>
    <button class="ctl" data-hold="left">◀</button>
    <button class="ctl" data-hold="down">▼</button>
    <button class="ctl" data-hold="right">▶</button>
  </div>

  <div id="stick" class="draggable" data-drag="stick">
    <div id="nub"></div>
  </div>

  <div id="radar" class="draggable" data-drag="radar">
    <canvas id="radarCanvas" width="120" height="120"></canvas>
  </div>

  <button class="ctl free-btn draggable" id="sensorBtn" data-drag="sensorBtn">РЛС</button>
  <button class="ctl free-btn draggable" id="lockBtn" data-drag="lockBtn">ЗАХВАТ</button>
  <button class="ctl free-btn draggable" id="missileSelBtn" data-drag="missileSelBtn">Р-73</button>
  <button class="ctl free-btn draggable" id="missileBtn" data-drag="missileBtn">ПУСК</button>
  <button class="ctl free-btn draggable" id="gunBtn" data-drag="gunBtn" data-hold="gun">ПУШКА</button>
  <button class="ctl free-btn draggable" id="flareBtn" data-drag="flareBtn">ЛТЦ</button>
  <button class="ctl free-btn draggable" id="chakraBtn" data-drag="chakraBtn">ЧАКРА</button>
  <button class="ctl free-btn draggable" id="settingsBtn" data-drag="settingsBtn">ПРИЦЕЛ</button>
  <button class="ctl free-btn draggable" id="fullBtn" data-drag="fullBtn">ЭКРАН</button>
  <button class="ctl free-btn draggable" id="menuBtn" data-drag="menuBtn">МЕНЮ</button>
</div>

<script>
"use strict";

const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");
const hud = document.getElementById("hud");
const menu = document.getElementById("menu");
const editorBar = document.getElementById("editorBar");
const result = document.getElementById("result");
const resultTitle = document.getElementById("resultTitle");
const resultText = document.getElementById("resultText");
const controls = document.getElementById("controls");
const stick = document.getElementById("stick");
const nub = document.getElementById("nub");
const editScale = document.getElementById("editScale");
const radarEl = document.getElementById("radar");
const radarCtx = document.getElementById("radarCanvas").getContext("2d");
const settingsPanel = document.getElementById("settingsPanel");
const reticleGrid = document.getElementById("reticleGrid");

const WORLD = { minX: 80, maxX: 3120, minY: 70, groundY: 1120 };

const SPECS = {
  "Су-30СМ2": { speed: 175, turn: 2.35, missiles: 8, flares: 48, hp: 110, stealth: 1.0,  body: "#1a1f26", accent: "#3a4450" },
  "Су-57":    { speed: 192, turn: 2.55, missiles: 6, flares: 40, hp: 100, stealth: 0.58, body: "#e6f5ff", accent: "#8fd4ff" },
  "Су-27":    { speed: 180, turn: 2.25, missiles: 6, flares: 36, hp: 105, stealth: 1.1,  body: "#1e4fd8", accent: "#5b86ff" }
};

const TACTIC_LABELS = {
  bvr_skate: "Дальний пуск и отворот",
  energy_climb: "Набор высоты",
  boom_zoom: "Атака с пикирования",
  notch: "Отворот 90° от РЛС",
  extend: "Отрыв на форсаже",
  headon_pass: "Лобовой проход",
  evade_missile: "Противоракетный манёвр"
};

// Реалистичные ТТХ ракет
const MISSILE_TYPES = {
  "Р-73": {
    guidance: "ОЛС",
    maxSpeed: 420,       // максимальная скорость
    accel: 320,          // ускорение двигателя
    drag: 0.62,          // коэффициент сопротивления
    turn: 4.2,           // максимальная угловая скорость (рад/с) при макс. скорости
    minTurn: 1.4,        // минимальная угловая скорость на малой скорости
    life: 4.6,           // время жизни, с
    dmg: 34,
    seekerCone: Math.PI / 3,   // сектор захвата (60°) от хвоста цели
    seekerRange: 1080,
    flareResist: 0.35,   // вероятность увода ЛТЦ
    label: "Р-73 (тепло)"
  },
  "Р-27ЭР": {
    guidance: "РЛС",
    maxSpeed: 520,
    accel: 280,
    drag: 0.45,
    turn: 3.1,
    minTurn: 1.1,
    life: 7.2,
    dmg: 42,
    seekerCone: Math.PI / 3.6, // ~50° от носа цели
    seekerRange: 1450,
    flareResist: 0.0,    // РЛС не уводится ЛТЦ
    label: "Р-27ЭР (РЛС)"
  }
};
let selectedMissile = "Р-73";

// 10 прицелов
const RETICLES = [
  { id: "ring",     name: "Кольцо" },
  { id: "dot",      name: "Точка" },
  { id: "cross",    name: "Перекрестие" },
  { id: "ringcross",name: "Кольцо+крест" },
  { id: "corners",  name: "Уголки" },
  { id: "grid",     name: "Сетка 3×3" },
  { id: "doublering",name:"Двойное кольцо" },
  { id: "chevron",  name: "Шеврон" },
  { id: "diamond",  name: "Диамант" },
  { id: "lead",     name: "С упреждением" }
];
const RETICLE_KEY = "fighter_reticle_v1";
let selectedReticle = localStorage.getItem(RETICLE_KEY) || "ring";

let selectedPlane = "Су-30СМ2";
let state = "menu";
let editing = false;
let selectedDragId = "missileBtn";
let player = null, enemy = null;
let missiles = [], bullets = [], flares = [], particles = [], clouds = [];
let lastTime = performance.now();
let audioCtx = null;
const cam = { x: 0, y: 0 };

const held = new Set();
const activePointers = new Map();
const stickState = { id: null, dx: 0, dy: 0 };
const dragState = { id: null, pointerId: null, offsetX: 0, offsetY: 0 };

let noiseBuffer = null;
function ensureAudio() {
  if (!audioCtx) {
    try { audioCtx = new (window.AudioContext || window.webkitAudioContext)(); } catch (_) {}
  }
  if (audioCtx && audioCtx.state === "suspended") audioCtx.resume();
  if (audioCtx && !noiseBuffer) {
    const len = audioCtx.sampleRate * 2;
    noiseBuffer = audioCtx.createBuffer(1, len, audioCtx.sampleRate);
    const d = noiseBuffer.getChannelData(0);
    for (let i = 0; i < len; i++) d[i] = Math.random() * 2 - 1;
  }
}
function noiseBurst(dur, vol, filterType, freq, q) {
  if (!audioCtx || !noiseBuffer) return;
  const src = audioCtx.createBufferSource();
  src.buffer = noiseBuffer;
  const g = audioCtx.createGain();
  const f = audioCtx.createBiquadFilter();
  f.type = filterType || "lowpass";
  f.frequency.value = freq || 800;
  f.Q.value = q || 1;
  g.gain.setValueAtTime(vol, audioCtx.currentTime);
  g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
  src.connect(f); f.connect(g); g.connect(audioCtx.destination);
  src.start(); src.stop(audioCtx.currentTime + dur);
}
function tone(freq, dur, type, vol, slideTo) {
  if (!audioCtx) return;
  const o = audioCtx.createOscillator();
  const g = audioCtx.createGain();
  o.type = type || "sine";
  o.frequency.setValueAtTime(freq, audioCtx.currentTime);
  if (slideTo) o.frequency.exponentialRampToValueAtTime(slideTo, audioCtx.currentTime + dur);
  g.gain.setValueAtTime(vol, audioCtx.currentTime);
  g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
  o.connect(g); g.connect(audioCtx.destination);
  o.start(); o.stop(audioCtx.currentTime + dur);
}
function sfxGun() {
  ensureAudio();
  tone(90, 0.05, "square", 0.08, 55);
  noiseBurst(0.06, 0.12, "lowpass", 1800, 1.5);
}
function sfxMissileIgnite() {
  ensureAudio();
  noiseBurst(0.9, 0.18, "bandpass", 600, 0.8);
  tone(220, 0.9, "sawtooth", 0.05, 90);
}
function sfxMissileDrop() {
  ensureAudio();
  tone(340, 0.08, "triangle", 0.05, 200);
  noiseBurst(0.1, 0.06, "highpass", 1200, 1);
}
function sfxBoom() {
  ensureAudio();
  noiseBurst(0.7, 0.35, "lowpass", 500, 1);
  tone(70, 0.6, "sine", 0.12, 30);
}
function sfxBeep(freq, dur, type, vol) {
  ensureAudio();
  tone(freq, dur, type, vol || 0.05);
}

const missileAudio = new Map();
function updateMissileSound(m) {
  if (!audioCtx) return;
  const d = dist(m, player);
  const vol = clamp(1 - d / 1400, 0, 1) * 0.06;
  if (vol <= 0.001) return;
  if (!missileAudio.has(m)) {
    const o = audioCtx.createOscillator();
    const g = audioCtx.createGain();
    o.type = "sawtooth";
    o.frequency.value = 180 + Math.random() * 40;
    g.gain.value = 0;
    o.connect(g); g.connect(audioCtx.destination);
    o.start();
    missileAudio.set(m, { o, g });
  }
  const a = missileAudio.get(m);
  a.g.gain.setTargetAtTime(vol, audioCtx.currentTime, 0.05);
  a.o.frequency.setTargetAtTime(180 + m.speed * 0.3, audioCtx.currentTime, 0.1);
}
function stopMissileSound(m) {
  const a = missileAudio.get(m);
  if (!a) return;
  try { a.o.stop(); } catch (_) {}
  missileAudio.delete(m);
}

function toggleFullscreen() {
  const el = document.documentElement;
  if (!document.fullscreenElement && !document.webkitFullscreenElement) {
    const req = el.requestFullscreen || el.webkitRequestFullscreen;
    if (req) Promise.resolve(req.call(el)).catch(() => {});
  } else {
    const exit = document.exitFullscreen || document.webkitExitFullscreen;
    if (exit) Promise.resolve(exit.call(document)).catch(() => {});
  }
  updateFullBtnLabel();
}
function updateFullBtnLabel() {
  const isFull = Boolean(document.fullscreenElement || document.webkitFullscreenElement);
  const btn = document.getElementById("fullBtn");
  if (btn) btn.textContent = isFull ? "ОКНО" : "ЭКРАН";
}
document.addEventListener("fullscreenchange", updateFullBtnLabel);
document.addEventListener("webkitfullscreenchange", updateFullBtnLabel);

let skyGrad = null;
function resize() {
  const dpr = window.devicePixelRatio || 1;
  canvas.width = Math.round(window.innerWidth * dpr);
  canvas.height = Math.round(window.innerHeight * dpr);
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  skyGrad = null;
  applyLayout();
}
window.addEventListener("resize", resize);

const clamp = (v, a, b) => Math.max(a, Math.min(b, v));
const dist = (a, b) => Math.hypot(b.x - a.x, b.y - a.y);
const angleTo = (a, b) => Math.atan2(b.y - a.y, b.x - a.x);
const normAngle = (a) => Math.atan2(Math.sin(a), Math.cos(a));

const LAYOUT_KEY = "fighter_side_layout_v5";
let layout = JSON.parse(localStorage.getItem(LAYOUT_KEY) || "null") || {};

function getDefaultPositions() {
  const w = window.innerWidth, h = window.innerHeight;
  const r1 = Math.max(12, w - 184);
  const r2 = Math.max(12, w - 94);
  return {
    leftPad:       { x: 14,  y: h - 120, s: 1 },
    stick:         { x: Math.min(186, w * 0.25), y: h - 118, s: 1 },
    radar:         { x: 14,  y: 12,      s: 1 },
    sensorBtn:     { x: r1,  y: h - 280, s: 1 },
    lockBtn:       { x: r2,  y: h - 280, s: 1 },
    missileSelBtn: { x: r1,  y: h - 224, s: 1 },
    missileBtn:    { x: r2,  y: h - 224, s: 1 },
    gunBtn:        { x: r1,  y: h - 168, s: 1 },
    flareBtn:      { x: r2,  y: h - 168, s: 1 },
    chakraBtn:     { x: r1,  y: h - 112, s: 1 },
    settingsBtn:   { x: r2,  y: h - 112, s: 1 },
    fullBtn:       { x: r2,  y: 12,      s: 1 },
    menuBtn:       { x: r2,  y: 62,      s: 1 }
  };
}

function applyLayout() {
  const defaults = getDefaultPositions();
  Object.keys(defaults).forEach((id) => {
    const el = document.getElementById(id);
    if (!el) return;
    const cfg = layout[id] || defaults[id];
    const x = clamp(cfg.x, 4, Math.max(4, window.innerWidth - 52));
    const y = clamp(cfg.y, 4, Math.max(4, window.innerHeight - 40));
    el.style.right = "auto"; el.style.bottom = "auto";
    el.style.left = x + "px"; el.style.top = y + "px";
    el.style.transform = `scale(${cfg.s || 1})`;
    el.style.transformOrigin = "top left";
  });
}
function saveLayout() { localStorage.setItem(LAYOUT_KEY, JSON.stringify(layout)); }

function selectDraggable(id) {
  selectedDragId = id;
  document.querySelectorAll(".draggable").forEach((el) => {
    el.classList.toggle("selected", el.dataset.drag === id);
  });
  const defaults = getDefaultPositions();
  const cfg = layout[id] || defaults[id];
  editScale.value = cfg.s || 1;
}
editScale.addEventListener("input", () => {
  if (!editing || !selectedDragId) return;
  const defaults = getDefaultPositions();
  const cur = layout[selectedDragId] || { ...defaults[selectedDragId] };
  cur.s = Number(editScale.value);
  layout[selectedDragId] = cur;
  saveLayout();
  applyLayout();
});

document.querySelectorAll(".draggable").forEach((el) => {
  const id = el.dataset.drag;
  el.addEventListener("pointerdown", (e) => {
    if (!editing) return;
    e.preventDefault(); e.stopPropagation();
    el.setPointerCapture(e.pointerId);
    selectDraggable(id);
    const rect = el.getBoundingClientRect();
    dragState.id = id; dragState.pointerId = e.pointerId;
    dragState.offsetX = e.clientX - rect.left;
    dragState.offsetY = e.clientY - rect.top;
  });
  el.addEventListener("pointermove", (e) => {
    if (!editing || dragState.pointerId !== e.pointerId || dragState.id !== id) return;
    e.preventDefault();
    const defaults = getDefaultPositions();
    const cur = layout[id] || { ...defaults[id] };
    cur.x = clamp(e.clientX - dragState.offsetX, 4, window.innerWidth - 48);
    cur.y = clamp(e.clientY - dragState.offsetY, 4, window.innerHeight - 38);
    layout[id] = cur;
    applyLayout();
  });
  const stopDrag = (e) => {
    if (dragState.pointerId === e.pointerId) {
      dragState.id = null; dragState.pointerId = null; saveLayout();
    }
  };
  el.addEventListener("pointerup", stopDrag);
  el.addEventListener("pointercancel", stopDrag);
});

function openEditor() {
  editing = true;
  document.body.classList.add("editing");
  menu.style.display = "none"; result.style.display = "none";
  controls.style.display = "block"; editorBar.style.display = "flex";
  applyLayout(); selectDraggable(selectedDragId);
}
function closeEditor() {
  editing = false;
  document.body.classList.remove("editing");
  editorBar.style.display = "none"; controls.style.display = "none";
  menu.style.display = "flex"; saveLayout();
}
function resetLayout() {
  layout = {};
  localStorage.removeItem(LAYOUT_KEY);
  applyLayout(); selectDraggable(selectedDragId);
}

let cloudSprite = null;
function makeCloudSprite() {
  const c = document.createElement("canvas");
  c.width = 260; c.height = 90;
  const g = c.getContext("2d");
  for (let i = 0; i < 7; i++) {
    g.fillStyle = `rgba(225,240,255,${0.10 + Math.random() * 0.08})`;
    g.beginPath();
    g.ellipse(30 + Math.random() * 200, 30 + Math.random() * 30,
              40 + Math.random() * 50, 16 + Math.random() * 12, 0, 0, Math.PI * 2);
    g.fill();
  }
  cloudSprite = c;
}
function makeClouds() {
  if (!cloudSprite) makeCloudSprite();
  clouds = Array.from({ length: 18 }, () => ({
    x: WORLD.minX + Math.random() * (WORLD.maxX - WORLD.minX),
    y: WORLD.minY + 40 + Math.random() * 680,
    scale: 0.7 + Math.random() * 0.8
  }));
}

function createPlane(name, x, y, angle, isPlayer) {
  const s = isPlayer
    ? SPECS[name]
    : { speed: 170, turn: 2.08, missiles: 6, flares: 36, hp: 100, stealth: 1.0, body: "#c0392b", accent: "#ff6b7a" };
  return {
    name, isPlayer, x, y, angle,
    baseSpeed: s.speed, speed: s.speed, turn: s.turn,
    hp: s.hp, maxHp: s.hp, missiles: s.missiles, flares: s.flares,
    body: s.body, accent: s.accent, stealth: s.stealth,
    sensor: "РЛС", lockProgress: 0, locked: false,
    gunCd: 0, missileCd: isPlayer ? 0 : 3.2, flareCd: 0,
    chakraTimer: 0, chakraCd: 0, chakraDir: -1,
    pitchOffset: 0, tactic: "energy_climb", tacticTimer: 2.2,
    tacticSide: 1, desiredSpeed: s.speed
  };
}

function startGame(name) {
  editing = false;
  document.body.classList.remove("editing");
  editorBar.style.display = "none";
  selectedPlane = name || selectedPlane;
  player = createPlane(selectedPlane, 900, 540, 0, true);
  enemy = createPlane("F-18", 2150, 460, Math.PI, false);
  missiles = []; bullets = []; flares = []; particles = [];
  missileAudio.forEach((a) => { try { a.o.stop(); } catch (_) {} });
  missileAudio.clear();
  held.clear();
  makeClouds();
  state = "play";
  menu.style.display = "none"; result.style.display = "none";
  controls.style.display = "block";
  applyLayout();
  updateFullBtnLabel();
  updateButtonLabels();
  sfxBeep(520, 0.09, "triangle", 0.05);
}
function showMenu() {
  if (editing) return;
  state = "menu"; held.clear();
  controls.style.display = "none";
  result.style.display = "none";
  menu.style.display = "flex";
}
function endGame(victory) {
  state = "result"; held.clear();
  controls.style.display = "none";
  resultTitle.textContent = victory ? "Победа!" : "Самолёт сбит";
  resultText.textContent = victory
    ? `${player.name} сбил F-18.`
    : `F-18 победил ${player.name}. Используйте ОЛС и Р-73 для скрытной атаки, Р-27ЭР — для дальнего боя.`;
  result.style.display = "flex";
  sfxBeep(victory ? 760 : 190, 0.3, "sawtooth", 0.06);
}

const btnEls = {};
["sensorBtn","lockBtn","missileSelBtn","missileBtn","flareBtn","chakraBtn","settingsBtn","fullBtn","menuBtn","gunBtn"].forEach(id => btnEls[id] = document.getElementById(id));
let lastHudHtml = "";

function updateButtonLabels() {
  if (!player) return;
  btnEls.sensorBtn.textContent = player.sensor;
  btnEls.lock
