
<!DOCTYPE html>
<html lang="en">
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
</html>
