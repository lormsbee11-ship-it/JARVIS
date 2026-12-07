html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#05090f">
<title>J.A.R.V.I.S. — Personal Interface</title>
<style>
:root {
  --bg:#05090f;
  --blue:#45c8ff;
  --cyan:#a4efff;
  --muted:#7794a7;
  --line:rgba(69,190,255,.25);
}
* { box-sizing:border-box; }
body {
  margin:0;
  min-height:100svh;
  background:radial-gradient(ellipse at center,#10334b,#05090f 70%);
  color:#e7f8ff;
  font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
  letter-spacing:.04em;
}
button,input { font:inherit; }
.app {
  max-width:520px;
  min-height:100svh;
  margin:auto;
  padding:25px 20px;
  display:flex;
  flex-direction:column;
}
.topbar {
  display:flex;
  align-items:center;
  justify-content:space-between;
}
.brand {
  display:flex;
  align-items:center;
  gap:12px;
}
.brand-mark {
  width:38px;height:38px;
  border:1px solid var(--blue);
  border-radius:50%;
  display:grid;place-items:center;
  color:var(--cyan);
  box-shadow:0 0 15px #168dc9;
}
.brand-name { font-weight:bold;font-size:14px;letter-spacing:3px; }
.version { font-size:9px;color:var(--muted);margin-top:4px; }
button {
  cursor:pointer;
  color:var(--cyan);
  background:#102b3d;
  border:1px solid var(--line);
  border-radius:10px;
  padding:10px 14px;
}
.clock-block { text-align:center;margin-top:35px; }
.clock {
  font-size:55px;
  font-weight:200;
  letter-spacing:7px;
  text-shadow:0 0 20px var(--blue);
}
.date { font-size:10px;color:var(--muted);margin-top:10px; }
.core-wrap {
  flex:1;
  min-height:280px;
  display:grid;
  place-items:center;
}
.core {
  width:min(70vw,290px);
  aspect-ratio:1;
  position:relative;
  display:grid;
  place-items:center;
}
.ring {
  position:absolute;
  inset:0;
  border-radius:50%;
  border:1px solid rgba(100,215,255,.6);
  box-shadow:0 0 25px rgba(40,170,255,.2);
  animation:spin 20s linear infinite;
}
.ring:before {
  content:"";
  position:absolute;
  inset:12px;
  border:1px dashed var(--cyan);
  border-radius:50%;
}
.ring-two {
  inset:25px;
  border:3px solid transparent;
  border-top-color:var(--blue);
  border-bottom-color:var(--cyan);
  animation:spin 8s linear infinite reverse;
}
.ring-three {
  inset:55px;
  animation:pulse 3s ease-in-out infinite;
}
.core-center {
  width:105px;height:105px;
  border:1px solid var(--cyan);
  border-radius:50%;
  display:grid;place-items:center;
  text-align:center;
  background:radial-gradient(circle,#145477,#061725 70%);
  box-shadow:0 0 30px #168dc9;
}
.core-center strong {
  color:var(--cyan);
  font-size:13px;
  letter-spacing:2px;
}
.core-center small {
  display:block;
  font-size:8px;
  margin-top:7px;
  color:#a4efff;
}
@keyframes spin { to {transform:rotate(360deg)} }
@keyframes pulse {
  50% {transform:scale(1.12);opacity:.6}
}
.greeting { text-align:center;margin-bottom:22px; }
.greeting h1 { font-size:19px;font-weight:400; }
.greeting span { color:var(--cyan); }
.greeting p { font-size:9px;color:var(--muted); }
.panels {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:12px;
}
.panel {
  padding:15px;
  min-height:90px;
  border:1px solid var(--line);
  border-radius:13px;
  background:rgba(8,25,39,.85);
}
.panel-label { color:var(--muted);font-size:9px; }
.status { margin-top:13px;font-size:12px;color:#8fffd1; }
.weather { margin-top:12px;font-size:19px; }
.panel-sub { color:var(--muted);font-size:9px;margin-top:5px; }
.bottom-bar { text-align:center;padding-top:20px; }
.mic-button {
  width:60px;height:60px;
  border-radius:50%;
  font-size:23px;
  box-shadow:0 0 22px #168dc9;
}
.mic-button.listening { animation:pulse 1s infinite; }
.mic-hint { color:var(--muted);font-size:9px;margin-top:9px; }
.chat-overlay {
  position:fixed;
  inset:0;
  z-index:5;
  background:rgba(0,0,0,.8);
  display:none;
  align-items:flex-end;
}
.chat-overlay.open { display:flex; }
.chat-sheet {
  width:100%;
  max-width:520px;
  height:75%;
  margin:auto;
  padding:20px;
  border:1px solid var(--line);
  border-radius:22px 22px 0 0;
  background:#081725;
  display:flex;
  flex-direction:column;
}
.chat-head {
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding-bottom:15px;
  border-bottom:1px solid var(--line);
}
.chat-title { font-size:12px;letter-spacing:2px; }
.chat-title span { color:var(--cyan); }
.chat-status { color:#71d7b4;font-size:9px;margin-top:6px; }
.messages {
  flex:1;
  overflow-y:auto;
  padding:15px 0;
  display:flex;
  flex-direction:column;
  gap:12px;
}
.message {
  max-width:88%;
  padding:12px;
  border:1px solid var(--line);
  border-radius:12px;
  font-size:12px;
  line-height:1.6;
}
.assistant { align-self:flex-start;background:#102b3d; }
.user { align-self:flex-end;background:#16445b; }
.message-label {
  display:block;
  color:var(--cyan);
  font-size:8px;
  margin-bottom:5px;
}
.chat-form { display:flex;gap:8px;padding-top:12px; }
.chat-input {
  flex:1;
  min-width:0;
  padding:13px;
  color:white;
  background:#030c14;
  border:1px solid var(--line);
  border-radius:10px;
}
.send-button { width:48px; }
</style>
</head>
<body>
<main class="app">
<header class="topbar">
  <div class="brand">
    <div class="brand-mark">J</div>
    <div>
      <div class="brand-name">J.A.R.V.I.S.</div>
      <div class="version">PERSONAL INTERFACE · V 1.0</div>
    </div>
  </div>
  <button id="chatOpen">⌁ CHAT</button>
</header>

<section class="clock-block">
  <div class="clock" id="clock">00:00</div>
  <div class="date" id="date">Loading...</div>
</section>

<section class="core-wrap">
  <div class="core">
    <div class="ring"></div>
    <div class="ring ring-two"></div>
    <div class="ring ring-three"></div>
    <div class="core-center">
      <div>
        <strong>J.A.R.V.I.S.</strong>
        <small>SYSTEM ONLINE</small>
      </div>
    </div>
  </div>
</section>

<section class="greeting">
  <h1>Good day, <span>Sir.</span></h1>
  <p>ALL SYSTEMS STANDING BY</p>
</section>

<section class="panels">
  <div class="panel">
    <div class="panel-label">SYSTEM STATUS</div>
    <div class="status">● Operational</div>
    <div class="panel-sub">Interface active</div>
  </div>
  <div class="panel">
    <div class="panel-label">WEATHER</div>
    <div class="weather">☁ --°</div>
    <div class="panel-sub">Service not connected</div>
  </div>
</section>

<div class="bottom-bar">
  <button class="mic-button" id="micButton">🎙</button>
  <div class="mic-hint" id="micHint">TAP TO SPEAK</div>
</div>

<section class="chat-overlay" id="chatOverlay">
  <div class="chat-sheet">
    <div class="chat-head">
      <div>
        <div class="chat-title">J.A.R.V.I.S. <span>COMMUNICATIONS</span></div>
        <div class="chat-status">● LOCAL DEMO MODE</div>
      </div>
      <button id="chatClose">✕</button>
    </div>
    <div class="messages" id="messages">
      <div class="message assistant">
        <span class="message-label">J.A.R.V.I.S.</span>
        Good day, Sir. All systems are standing by. How may I assist you?
      </div>
    </div>
    <form class="chat-form" id="chatForm">
      <input class="chat-input" id="chatInput" placeholder="Type a message..." autocomplete="off">
      <button class="send-button" type="submit">➤</button>
    </form>
  </div>
</section>
</main>

<script>
function updateClock() {
  const now = new Date();
  document.getElementById("clock").textContent =
    now.toLocaleTimeString("en-GB",{hour:"2-digit",minute:"2-digit"});
  document.getElementById("date").textContent =
    now.toLocaleDateString("en-GB",{
      weekday:"long",day:"numeric",month:"long",year:"numeric"
    });
}
updateClock();
setInterval(updateClock,1000);

const overlay = document.getElementById("chatOverlay");
document.getElementById("chatOpen").onclick =
  () => overlay.classList.add("open");
document.getElementById("chatClose").onclick =
  () => overlay.classList.remove("open");

function speak(text) {
  if (!("speechSynthesis" in window)) return;
  window.speechSynthesis.cancel();
  const speech = new SpeechSynthesisUtterance(text);
  speech.lang = "en-GB";
  speech.rate = .92;
  speech.pitch = .9;
  const voice = speechSynthesis.getVoices().find(v =>
    v.lang.toLowerCase().startsWith("en-gb")
  );
  if (voice) speech.voice = voice;
  speechSynthesis.speak(speech);
}

function replyTo(text) {
  const t = text.toLowerCase();
  if (t.includes("hello") || t.includes("hi"))
    return "Good day, Sir. How may I help you?";
  if (t.includes("time"))
    return "The time is " + new Date().toLocaleTimeString("en-GB");
  if (t.includes("date"))
    return "Today is " + new Date().toLocaleDateString("en-GB");
  if (t.includes("your name"))
    return "I am J.A.R.V.I.S., your personal digital assistant.";
  if (t.includes("how are you"))
    return "All systems are functioning normally, Sir.";
  if (t.includes("weather"))
    return "My weather service is not connected yet, Sir.";
  if (t.includes("thank"))
    return "You're most welcome, Sir.";
  return "I have received your message, Sir. I am currently in local demonstration mode. A real AI connection is needed for advanced conversations.";
}

function addMessage(text,sender) {
  const bubble = document.createElement("div");
  bubble.className = "message " + sender;
  const label = document.createElement("span");
  label.className = "message-label";
  label.textContent = sender === "user" ? "YOU" : "J.A.R.V.I.S.";
  bubble.appendChild(label);
  bubble.appendChild(document.createTextNode(text));
  const messages = document.getElementById("messages");
  messages.appendChild(bubble);
  messages.scrollTop = messages.scrollHeight;
}

document.getElementById("chatForm").addEventListener("submit",e=>{
  e.preventDefault();
  const input = document.getElementById("chatInput");
  const text = input.value.trim();
  if (!text) return;
  addMessage(text,"user");
  input.value = "";
  const answer = replyTo(text);
  setTimeout(()=>{
    addMessage(answer,"assistant");
    speak(answer);
  },350);
});

const mic = document.getElementById("micButton");
const hint = document.getElementById("micHint");
const SpeechRecognition =
  window.SpeechRecognition || window.webkitSpeechRecognition;

if (SpeechRecognition) {
  const recognition = new SpeechRecognition();
  recognition.lang = "en-GB";
  recognition.continuous = false;
  mic.onclick = ()=>{
    try {
      recognition.start();
      mic.classList.add("listening");
      hint.textContent = "LISTENING...";
    } catch(e) {
      hint.textContent = "PLEASE TRY AGAIN";
    }
  };
  recognition.onresult = e=>{
    const spoken = e.results[0][0].transcript;
    overlay.classList.add("open");
    document.getElementById("chatInput").value = spoken;
    document.getElementById("chatForm").requestSubmit();
  };
  recognition.onend = ()=>{
    mic.classList.remove("listening");
    hint.textContent = "TAP TO SPEAK";
  };
  recognition.onerror = ()=>{
    mic.classList.remove("listening");
    hint.textContent = "MICROPHONE UNAVAILABLE";
  };
} else {
  mic.onclick = ()=>{
    hint.textContent = "VOICE INPUT NOT SUPPORTED HERE";
  };
}
</script>
</body>
<
 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>J.A.R.V.I.S. // MK-III Audio HUD</title>
  <style>
    :root {
      --bg: #020813;
      --panel: rgba(5, 22, 46, 0.8);
      --border: rgba(0, 217, 255, 0.36);
      --cyan: #00d9ff;
      --cyan-soft: #8bf0ff;
      --glow: rgba(0, 217, 255, 0.5);
      --text: #e2f9ff;
      --muted: #7aa7c7;
      --ok: #38f2af;
      --listen: #ff5e7e;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background:
        radial-gradient(circle at 50% 22%, rgba(0, 145, 255, 0.2), transparent 55%),
        linear-gradient(rgba(0, 217, 255, 0.04) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0, 217, 255, 0.04) 1px, transparent 1px),
        var(--bg);
      background-size: 100% 100%, 26px 26px, 26px 26px, 100% 100%;
      color: var(--text);
      min-height: 100vh;
      padding: env(safe-area-inset-top, 14px) 14px env(safe-area-inset-bottom, 22px);
      display: flex;
      justify-content: center;
    }
    .hud { width: 100%; max-width: 520px; display: flex; flex-direction: column; gap: 12px; }
    .panel {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px 14px;
      box-shadow: 0 0 18px rgba(0, 217, 255, 0.12), inset 0 0 14px rgba(0, 217, 255, 0.06);
      -webkit-backdrop-filter: blur(10px);
      backdrop-filter: blur(10px);
    }
    .top-bar { display: flex; justify-content: space-between; align-items: center; gap: 10px; }
    .brand { font-size: 11px; letter-spacing: 0.24em; color: var(--cyan); font-weight: 700; }
    .clock { font-size: 25px; font-weight: 700; letter-spacing: 0.06em; color: #fff; text-shadow: 0 0 10px var(--glow); }
    .date { font-size: 11px; color: var(--muted); letter-spacing: 0.08em; text-transform: uppercase; }
    .pill-btn {
      font-size: 12px; font-weight: 600; padding: 8px 12px; border-radius: 999px;
      border: 1px solid var(--cyan); color: #fff; background: rgba(0, 217, 255, 0.2); cursor: pointer;
    }

    /* Core & Audio Visualizer */
    .core-wrap { display: flex; flex-direction: column; align-items: center; padding: 14px 10px 12px; }
    .core { width: 146px; height: 146px; position: relative; display: grid; place-items: center; cursor: pointer; -webkit-tap-highlight-color: transparent; }
    .ring { position: absolute; border-radius: 50%; border: 2px solid transparent; transition: border-color 0.25s; }
    .r1 { width: 144px; height: 144px; border-top-color: var(--cyan); border-bottom-color: var(--cyan); box-shadow: 0 0 16px var(--glow); animation: spin 9s linear infinite; }
    .r2 { width: 114px; height: 114px; border-left-color: var(--cyan-soft); border-right-color: rgba(0, 217, 255, 0.35); border-style: dashed; animation: spin-rev 6s linear infinite; }
    .r3 { width: 82px; height: 82px; border-top-color: #fff; border-left-color: var(--cyan); animation: spin 3.5s linear infinite; }
    .core-center {
      width: 50px; height: 50px; border-radius: 50%;
      background: radial-gradient(circle, #fff 0%, var(--cyan) 55%, rgba(0, 217, 255, 0.15) 100%);
      box-shadow: 0 0 26px var(--cyan), 0 0 50px rgba(0, 217, 255, 0.5);
      animation: pulse 2.4s ease-in-out infinite;
    }
    .core.speaking .r1 { animation-duration: 2s; }
    .core.speaking .core-center { transform: scale(1.14); box-shadow: 0 0 34px #fff, 0 0 65px var(--cyan); }
    .core.listening .r1 { border-top-color: var(--listen); border-bottom-color: var(--listen); box-shadow: 0 0 22px var(--listen); animation-duration: 1.5s; }
    .core.listening .core-center { background: radial-gradient(circle, #fff 0%, var(--listen) 65%, transparent 100%); box-shadow: 0 0 30px var(--listen); }

    .eq { display: flex; align-items: flex-end; justify-content: center; gap: 4px; height: 22px; margin-top: 10px; }
    .eq span { width: 4px; height: 5px; border-radius: 2px; background: var(--cyan); opacity: 0.45; transition: height 0.15s; }
    .eq.active span { opacity: 1; animation: eqBounce 0.55s ease-in-out infinite alternate; }
    .eq.active span:nth-child(2) { animation-delay: 0.1s; }
    .eq.active span:nth-child(3) { animation-delay: 0.2s; }
    .eq.active span:nth-child(4) { animation-delay: 0.3s; }
    .eq.active span:nth-child(5) { animation-delay: 0.15s; }
    .eq.active span:nth-child(6) { animation-delay: 0.25s; }
    .eq.active span:nth-child(7) { animation-delay: 0.05s; }
    @keyframes eqBounce { from { height: 5px; } to { height: 22px; } }
    @keyframes spin { to { transform: rotate(360deg); } }
    @keyframes spin-rev { to { transform: rotate(-360deg); } }
    @keyframes pulse { 0%, 100% { opacity: 0.85; transform: scale(0.96); } 50% { opacity: 1; transform: scale(1.04); } }

    .core-label { margin-top: 8px; font-size: 11px; letter-spacing: 0.16em; color: var(--cyan-soft); text-transform: uppercase; text-align: center; }

    /* Audio Control Strip */
    .audio-controls { display: flex; gap: 8px; margin-top: 10px; width: 100%; }
    select {
      flex: 1; background: rgba(2, 12, 27, 0.9); border: 1px solid var(--border);
      color: var(--text); border-radius: 10px; padding: 8px 10px; font-size: 13px; outline: none;
    }

    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .panel-title { font-size: 10px; letter-spacing: 0.2em; text-transform: uppercase; color: var(--cyan); margin-bottom: 8px; display: flex; justify-content: space-between; align-items: center; }
    .weather-temp { font-size: 25px; font-weight: 700; color: #fff; }
    .meta-line { font-size: 12px; color: var(--muted); margin-top: 3px; line-height: 1.35; }
    .status-row { display: flex; justify-content: space-between; font-size: 12px; margin-bottom: 5px; }
    .dot { display: inline-block; width: 7px; height: 7px; border-radius: 50%; background: var(--ok); box-shadow: 0 0 8px var(--ok); margin-right: 6px; }

    .chat-log { height: 175px; overflow-y: auto; display: flex; flex-direction: column; gap: 8px; padding-right: 4px; margin-bottom: 10px; }
    .msg { font-size: 13.5px; line-height: 1.4; padding: 8px 11px; border-radius: 10px; max-width: 90%; }
    .msg.jarvis { align-self: flex-start; background: rgba(0, 217, 255, 0.1); border: 1px solid rgba(0, 217, 255, 0.28); }
    .msg.user { align-self: flex-end; background: rgba(255, 255, 255, 0.08); border: 1px solid rgba(255, 255, 255, 0.16); }
    .chips { display: flex; gap: 6px; overflow-x: auto; margin-bottom: 8px; padding-bottom: 2px; }
    .chip { white-space: nowrap; font-size: 11px; padding: 6px 10px; border-radius: 999px; border: 1px solid var(--border); background: rgba(0, 217, 255, 0.08); color: var(--cyan-soft); cursor: pointer; }
    .input-row { display: flex; gap: 8px; }
    input[type="text"] { flex: 1; background: rgba(2, 12, 27, 0.85); border: 1px solid var(--border); border-radius: 10px; padding: 10px 12px; color: #fff; font-size: 15px; outline: none; }
    button.btn { background: rgba(0, 217, 255, 0.18); border: 1px solid var(--cyan); color: #fff; border-radius: 10px; padding: 0 13px; font-size: 14px; font-weight: 600; cursor: pointer; }
    button.btn.listening { background: rgba(255, 94, 126, 0.32); border-color: var(--listen); }

    .rem-list { display: flex; flex-direction: column; gap: 6px; margin-top: 8px; }
    .rem-item { display: flex; justify-content: space-between; align-items: center; font-size: 13px; padding: 7px 10px; border-radius: 8px; background: rgba(0, 217, 255, 0.06); border: 1px solid rgba(0, 217, 255, 0.18); }
    .rem-item.done span { text-decoration: line-through; color: var(--muted); }
    .rem-actions { display: flex; gap: 8px; }
    .mini-btn { background: none; border: none; color: var(--cyan-soft); font-size: 13px; cursor: pointer; }
  </style>
</head>
<body>
  <main class="hud">
    <section class="panel top-bar">
      <div>
        <div class="brand">J.A.R.V.I.S. // MK-III</div>
        <div class="clock" id="clock">--:--:--</div>
        <div class="date" id="date">Loading date...</div>
      </div>
      <button class="pill-btn" id="initAudioBtn" type="button">🔊 Initialize Audio</button>
    </section>

    <section class="panel core-wrap">
      <div class="core" id="core">
        <div class="ring r1"></div>
        <div class="ring r2"></div>
        <div class="ring r3"></div>
        <div class="core-center"></div>
      </div>
      <div class="eq" id="eq">
        <span></span><span></span><span></span><span></span><span></span><span></span><span></span>
      </div>
      <div class="core-label" id="coreLabel">Tap "Initialize Audio" Above First, Sir</div>
      <div class="audio-controls">
        <select id="voiceSelect" aria-label="Select J.A.R.V.I.S. Voice">
          <option value="">Loading voices...</option>
        </select>
        <button class="btn" id="testVoiceBtn" type="button">Test Voice</button>
      </div>
    </section>

    <section class="grid-2">
      <div class="panel">
        <div class="panel-title">
          <span>Weather</span>
          <button class="mini-btn" id="refreshWeather" type="button">↻</button>
        </div>
        <div class="weather-temp" id="wTemp">--°F</div>
        <div class="meta-line" id="wDesc">Scanning atmosphere...</div>
        <div class="meta-line" id="wExtra"></div>
      </div>
      <div class="panel">
        <div class="panel-title"><span>System Status</span></div>
        <div class="status-row"><span><span class="dot"></span>Core</span><span>ONLINE</span></div>
        <div class="status-row"><span><span class="dot"></span>Audio</span><span id="sAudio">STANDBY</span></div>
        <div class="status-row"><span><span class="dot"></span>Network</span><span id="sNet">CONNECTED</span></div>
        <div class="status-row"><span><span class="dot"></span>Reminders</span><span id="sRem">0 ACTIVE</span></div>
      </div>
    </section>

    <section class="panel">
      <div class="panel-title"><span>Talk to J.A.R.V.I.S.</span></div>
      <div class="chat-log" id="chatLog"></div>
      <div class="chips">
        <button class="chip" type="button" data-q="Status report">Status report</button>
        <button class="chip" type="button" data-q="What is the weather?">Weather</button>
        <button class="chip" type="button" data-q="What time is it?">Time</button>
        <button class="chip" type="button" data-q="Set a timer for 1 minute">1m Timer</button>
        <button class="chip" type="button" data-q="List my reminders">Reminders</button>
      </div>
      <form class="input-row" id="chatForm">
        <input type="text" id="chatInput" placeholder="Type or use iPhone mic..." autocomplete="off" />
        <button class="btn" id="micBtn" type="button">🎙️</button>
        <button class="btn" type="submit">Send</button>
      </form>
    </section>

    <section class="panel">
      <div class="panel-title"><span>Reminders</span></div>
      <form class="input-row" id="remForm">
        <input type="text" id="remInput" placeholder="Add a reminder, Sir..." autocomplete="off" />
        <button class="btn" type="submit">Add</button>
      </form>
      <div class="rem-list" id="remList"></div>
    </section>
  </main>

  <script>
    const clockEl = document.getElementById("clock");
    const dateEl = document.getElementById("date");
    const coreEl = document.getElementById("core");
    const eqEl = document.getElementById("eq");
    const coreLabel = document.getElementById("coreLabel");
    const initAudioBtn = document.getElementById("initAudioBtn");
    const voiceSelect = document.getElementById("voiceSelect");
    const testVoiceBtn = document.getElementById("testVoiceBtn");
    const chatLog = document.getElementById("chatLog");
    const chatForm = document.getElementById("chatForm");
    const chatInput = document.getElementById("chatInput");
    const micBtn = document.getElementById("micBtn");
    const remForm = document.getElementById("remForm");
    const remInput = document.getElementById("remInput");
    const remList = document.getElementById("remList");
    const sRem = document.getElementById("sRem");
    const sNet = document.getElementById("sNet");
    const sAudio = document.getElementById("sAudio");

    let audioCtx = null;
    let audioUnlocked = false;
    let voiceMuted = false;
    let voices = [];
    let weatherSummary = "Atmosphere data is currently unavailable, Sir.";
    let reminders = [];
    try { reminders = JSON.parse(localStorage.getItem("jarvis_reminders") || "[]"); } catch {}

    // 1. Clock & Network
    function updateClock() {
      const now = new Date();
      clockEl.textContent = now.toLocaleTimeString([], { hour: "2-digit", minute: "2-digit", second: "2-digit" });
      dateEl.textContent = now.toLocaleDateString([], { weekday: "long", month: "short", day: "numeric", year: "numeric" });
      sNet.textContent = navigator.onLine ? "CONNECTED" : "OFFLINE";
    }
    setInterval(updateClock, 1000);
    updateClock();

    // 2. Web Audio HUD Chimes (Sci-Fi Feedback)
    function ensureAudioCtx() {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return null;
      if (!audioCtx) audioCtx = new Ctx();
      if (audioCtx.state === "suspended") audioCtx.resume();
      return audioCtx;
    }

    function playChime(type = "ack") {
      if (voiceMuted) return;
      const ctx = ensureAudioCtx();
      if (!ctx) return;
      const now = ctx.currentTime;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.connect(gain);
      gain.connect(ctx.destination);

      if (type === "boot") {
        osc.type = "sine";
        osc.frequency.setValueAtTime(420, now);
        osc.frequency.exponentialRampToValueAtTime(880, now + 0.18);
        gain.gain.setValueAtTime(0.08, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);
        osc.start(now); osc.stop(now + 0.3);
      } else if (type === "listen") {
        osc.type = "triangle";
        osc.frequency.setValueAtTime(660, now);
        osc.frequency.exponentialRampToValueAtTime(990, now + 0.1);
        gain.gain.setValueAtTime(0.07, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.14);
        osc.start(now); osc.stop(now + 0.15);
      } else {
        osc.type = "sine";
        osc.frequency.setValueAtTime(740, now);
        gain.gain.setValueAtTime(0.05, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
        osc.start(now); osc.stop(now + 0.13);
      }
    }

    // 3. British-English Voice Engine
    function loadVoices() {
      if (!("speechSynthesis" in window)) return;
      const all = speechSynthesis.getVoices();
      if (!all.length) return;
      const english = all.filter(v => v.lang.startsWith("en"));
      voices = english.length ? english : all;

      // Sort British English voices to the top
      voices.sort((a, b) => {
        const aUK = a.lang.includes("GB") ? 0 : 1;
        const bUK = b.lang.includes("GB") ? 0 : 1;
        return aUK - bUK;
      });

      voiceSelect.innerHTML = "";
      voices.forEach((v, i) => {
        const opt = document.createElement("option");
        opt.value = i;
        opt.textContent = `${v.name} (${v.lang})`;
        voiceSelect.appendChild(opt);
      });

      const preferred = voices.findIndex(v => v.lang === "en-GB" && /daniel|oliver|arthur|george|male|uk/i.test(v.name));
      if (preferred >= 0) voiceSelect.value = preferred;
    }

    if ("speechSynthesis" in window) {
      loadVoices();
      speechSynthesis.onvoiceschanged = loadVoices;
    }

    function speak(text) {
      if (voiceMuted || !("speechSynthesis" in window)) return;
      try {
        speechSynthesis.resume();
        const utter = new SpeechSynthesisUtterance(text);
        const chosen = voices[Number(voiceSelect.value)];
        if (chosen) utter.voice = chosen;
        utter.lang = chosen ? chosen.lang : "en-GB";
        utter.rate = 0.94;
        utter.pitch = 0.92;
        utter.onstart = () => {
          coreEl.classList.add("speaking");
          eqEl.classList.add("active");
          coreLabel.textContent = "Speaking, Sir...";
        };
        utter.onend = utter.onerror = () => {
          coreEl.classList.remove("speaking");
          eqEl.classList.remove("active");
          coreLabel.textContent = "Tap Core to Speak, Sir";
        };
        speechSynthesis.speak(utter);
      } catch {}
    }

    initAudioBtn.addEventListener("click", () => {
      if (!audioUnlocked) {
        audioUnlocked = true;
        voiceMuted = false;
        ensureAudioCtx();
        loadVoices();
        playChime("boot");
        sAudio.textContent = "ACTIVE";
        initAudioBtn.textContent = "🔊 Audio: ON";
        coreLabel.textContent = "Tap Core to Speak, Sir";
        speak("Audio systems initialized. At your service, Sir.");
      } else {
        voiceMuted = !voiceMuted;
        sAudio.textContent = voiceMuted ? "MUTED" : "ACTIVE";
        initAudioBtn.textContent = voiceMuted ? "🔇 Audio: OFF" : "🔊 Audio: ON";
        if (voiceMuted && "speechSynthesis" in window) speechSynthesis.cancel();
      }
    });

    testVoiceBtn.addEventListener("click", () => {
      audioUnlocked = true;
      voiceMuted = false;
      ensureAudioCtx();
      playChime("boot");
      sAudio.textContent = "ACTIVE";
      initAudioBtn.textContent = "🔊 Audio: ON";
      speak("J.A.R.V.I.S. voice calibration complete, Sir.");
    });

    // 4. Weather (Free Open-Meteo)
    function weatherCodeText(code) {
      if (code === 0) return "Clear sky";
      if (code <= 3) return "Partly cloudy";
      if (code <= 48) return "Foggy";
      if (code <= 67) return "Rain";
      if (code <= 77) return "Snow";
      if (code <= 82) return "Rain showers";
      return "Stormy";
    }

    async function fetchWeather(lat, lon, label) {
      try {
        const url = `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,relative_humidity_2m,wind_speed_10m,weather_code&temperature_unit=fahrenheit&wind_speed_unit=mph`;
        const res = await fetch(url);
        const data = await res.json();
        const c = data.current;
        const temp = Math.round(c.temperature_2m);
        const desc = weatherCodeText(c.weather_code);
        document.getElementById("wTemp").textContent = `${temp}°F`;
        document.getElementById("wDesc").textContent = `${desc} (${label})`;
        document.getElementById("wExtra").textContent = `Wind ${Math.round(c.wind_speed_10m)} mph · Humidity ${c.relative_humidity_2m}%`;
        weatherSummary = `It is currently ${temp} degrees Fahrenheit with ${desc.toLowerCase()} in ${label}, Sir.`;
      } catch {
        document.getElementById("wDesc").textContent = "Weather link offline";
      }
    }

    function loadWeather() {
      if ("geolocation" in navigator) {
        navigator.geolocation.getCurrentPosition(
          pos => fetchWeather(pos.coords.latitude, pos.coords.longitude, "Local"),
          () => fetchWeather(51.5072, -0.1276, "London")
        );
      } else {
        fetchWeather(51.5072, -0.1276, "London");
      }
    }
    document.getElementById("refreshWeather").addEventListener("click", loadWeather);
    loadWeather();

    // 5. Reminders
    function saveReminders() {
      try { localStorage.setItem("jarvis_reminders", JSON.stringify(reminders)); } catch {}
      renderReminders();
    }

    function renderReminders() {
      remList.innerHTML = "";
      const activeCount = reminders.filter(r => !r.done).length;
      sRem.textContent = `${activeCount} ACTIVE`;
      reminders.forEach((r, idx) => {
        const div = document.createElement("div");
        div.className = "rem-item" + (r.done ? " done" : "");
        const span = document.createElement("span");
        span.textContent = r.text;
        const actions = document.createElement("div");
        actions.className = "rem-actions";
        const doneBtn = document.createElement("button");
        doneBtn.className = "mini-btn"; doneBtn.type = "button";
        doneBtn.textContent = r.done ? "Undo" : "✓";
        doneBtn.onclick = () => { reminders[idx].done = !reminders[idx].done; saveReminders(); };
        const delBtn = document.createElement("button");
        delBtn.className = "mini-btn"; delBtn.type = "button";
        delBtn.textContent = "✕";
        delBtn.onclick = () => { reminders.splice(idx, 1); saveReminders(); };
        actions.append(doneBtn, delBtn);
        div.append(span, actions);
        remList.appendChild(div);
      });
    }

    remForm.addEventListener("submit", e => {
      e.preventDefault();
      const text = remInput.value.trim();
      if (!text) return;
      reminders.unshift({ text, done: false });
      remInput.value = "";
      saveReminders();
      reply(`Reminder logged, Sir: "${text}".`);
    });
    renderReminders();

    // 6. Chat & Command Brain
    function addMessage(sender, text) {
      const div = document.createElement("div");
      div.className = `msg ${sender}`;
      div.textContent = text;
      chatLog.appendChild(div);
      chatLog.scrollTop = chatLog.scrollHeight;
    }

    function reply(text) {
      playChime("ack");
      addMessage("jarvis", text);
      speak(text);
    }

    function handleCommand(raw) {
      const text = raw.trim();
      if (!text) return;
      ensureAudioCtx();
      addMessage("user", text);
      const q = text.toLowerCase();

      if (q.startsWith("remind me to ") || q.startsWith("add reminder ")) {
        const item = text.replace(/^(remind me to|add reminder)\s+/i, "").trim();
        if (item) {
          reminders.unshift({ text: item, done: false });
          saveReminders();
          return reply(`Very well, Sir. I have added "${item}" to your reminders.`);
        }
      }
      const timerMatch = q.match(/timer.*?(\d+)\s*(second|sec|minute|min)/i);
      if (timerMatch) {
        const amt = Number(timerMatch[1]);
        const isMin = timerMatch[2].startsWith("min");
        const ms = amt * (isMin ? 60000 : 1000);
        setTimeout(() => {
          playChime("boot");
          reply(`Excuse me, Sir. Your ${amt} ${isMin ? "minute" : "second"} timer has finished.`);
        }, ms);
        return reply(`Timer set for ${amt} ${isMin ? "minute" : "second"}${amt === 1 ? "" : "s"}, Sir.`);
      }
      if (/^[\d\s+\-*/().]+$/.test(q) && /\d/.test(q)) {
        try {
          const ans = Function(`"use strict"; return (${q})`)();
          return reply(`The result is ${ans}, Sir.`);
        } catch {}
      }
      if (q.includes("time")) {
        return reply(`The time is ${new Date().toLocaleTimeString([], { hour: "numeric", minute: "2-digit" })}, Sir.`);
      }
      if (q.includes("date") || q.includes("day")) {
        return reply(`Today is ${new Date().toLocaleDateString([], { weekday: "long", month: "long", day: "numeric" })}, Sir.`);
      }
      if (q.includes("weather") || q.includes("temperature")) {
        return reply(weatherSummary);
      }
      if (q.includes("status")) {
        const active = reminders.filter(r => !r.done).length;
        return reply(`All systems are operational, Sir. Network is ${navigator.onLine ? "online" : "offline"}, and you have ${active} active reminder${active === 1 ? "" : "s"}.`);
      }
      if (q.includes("reminder")) {
        const active = reminders.filter(r => !r.done);
        if (!active.length) return reply("You have no pending reminders, Sir.");
        return reply(`You have ${active.length} active reminder${active.length === 1 ? "" : "s"}, Sir: ${active.map(r => r.text).join("; ")}.`);
      }
      if (q.includes("thank")) {
        return reply("Always a pleasure, Sir.");
      }
      if (q.includes("hello") || q.includes("hi") || q.includes("jarvis")) {
        return reply("At your service, Sir. What can I do for you?");
      }
      return reply("Understood, Sir. You can ask for the time, date, weather, a status report, math, a timer, or say 'Remind me to...'");
    }

    chatForm.addEventListener("submit", e => {
      e.preventDefault();
      handleCommand(chatInput.value);
      chatInput.value = "";
    });

    document.querySelectorAll(".chip").forEach(btn => {
      btn.addEventListener("click", () => handleCommand(btn.dataset.q));
    });

    // 7. Microphone Speech Input
    const SpeechRec = window.SpeechRecognition || window.webkitSpeechRecognition;
    let recognition = null;
    let isListening = false;

    if (SpeechRec) {
      recognition = new SpeechRec();
      recognition.lang = "en-US";
      recognition.interimResults = false;
      recognition.onstart = () => {
        isListening = true;
        micBtn.classList.add("listening");
        coreEl.classList.add("listening");
        eqEl.classList.add("active");
        coreLabel.textContent = "Listening, Sir... Speak now";
      };
      recognition.onend = () => {
        isListening = false;
        micBtn.classList.remove("listening");
        coreEl.classList.remove("listening");
        eqEl.classList.remove("active");
        coreLabel.textContent = "Tap Core to Speak, Sir";
      };
      recognition.onresult = e => handleCommand(e.results[0][0].transcript);
      recognition.onerror = e => {
        reply(`Microphone notice, Sir: ${e.error}. Tip: tap the text box and use your iPhone keyboard's mic button.`);
      };
    }

    function toggleListening() {
      ensureAudioCtx();
      if (!recognition) {
        return reply("Safari's web mic is unavailable here, Sir. Tap the text box and use your iPhone keyboard's microphone button instead.");
      }
      if (isListening) {
        recognition.stop();
        return;
      }
      try {
        playChime("listen");
        recognition.start();
      } catch {
        reply("Microphone could not start, Sir. Check Safari Microphone permission and iPhone Settings > General > Keyboard > Enable Dictation.");
      }
    }

    micBtn.addEventListener("click", toggleListening);
    coreEl.addEventListener("click", toggleListening);

    addMessage("jarvis", "Good day, Sir. Tap 'Initialize Audio' at the top right to enable sound and voice.");
  </script>
</body>
</html>
