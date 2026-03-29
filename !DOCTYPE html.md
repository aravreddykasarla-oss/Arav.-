<!DOCTYPE html>  
  
<html lang="en">  
<head>  
<meta charset="UTF-8"/>  
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
<title>Doubt Solver</title>  
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet"/>  
<style>  
  * { box-sizing: border-box; margin: 0; padding: 0; }  
  body { font-family: 'Plus Jakarta Sans', sans-serif; background: #EFF6FF; height: 100vh; display: flex; flex-direction: column; overflow: hidden; }  
  body.dark { background: #0F172A; }  
  @keyframes bounce { 0%,80%,100%{transform:translateY(0)} 40%{transform:translateY(-6px)} }  
  @keyframes fadeUp { from{opacity:0;transform:translateY(8px)} to{opacity:1;transform:translateY(0)} }  
  ::-webkit-scrollbar { width: 4px; }  
  ::-webkit-scrollbar-thumb { background: #BFDBFE; border-radius: 4px; }  
  #key-bar { background: #FEF9C3; border-bottom: 2px solid #FDE047; padding: 8px 14px; display: flex; align-items: center; gap: 8px; font-size: 12px; color: #713F12; flex-shrink: 0; flex-wrap: wrap; }  
  #key-bar.saved { background: #DCFCE7; border-color: #86EFAC; color: #14532D; }  
  #key-input { flex: 1; min-width: 200px; border: 1px solid #FDE047; border-radius: 8px; padding: 6px 10px; font-size: 12px; font-family: inherit; background: #fff; }  
  #key-save { background: #EAB308; color: #fff; border: none; border-radius: 8px; padding: 6px 16px; cursor: pointer; font-size: 12px; font-weight: 700; white-space: nowrap; }  
  #key-link { color: #92400E; font-size: 11px; white-space: nowrap; text-decoration: underline; }  
  #app { display: flex; flex: 1; overflow: hidden; }  
  #sidebar { width: 250px; min-width: 250px; background: #fff; border-right: 1px solid #DBEAFE; display: flex; flex-direction: column; transition: all 0.2s; }  
  body.dark #sidebar { background: #1E293B; border-color: #334155; }  
  #sidebar-header { padding: 15px 13px 11px; border-bottom: 1px solid #DBEAFE; display: flex; align-items: center; justify-content: space-between; }  
  body.dark #sidebar-header { border-color: #334155; }  
  .logo { width: 36px; height: 36px; border-radius: 10px; background: linear-gradient(135deg,#3B82F6,#06B6D4); display:flex; align-items:center; justify-content:center; font-size:18px; }  
  .logo-title { font-weight: 800; font-size: 14px; color: #1E3A5F; }  
  body.dark .logo-title { color: #E2E8F0; }  
  .logo-sub { font-size: 10px; color: #60A5FA; }  
  #theme-btn { background: #DBEAFE; border: none; border-radius: 8px; padding: 5px 8px; cursor: pointer; font-size: 13px; }  
  body.dark #theme-btn { background: #334155; }  
  #chat-list { flex: 1; overflow-y: auto; padding: 8px; }  
  .section-label { font-size: 10px; font-weight: 700; color: #60A5FA; letter-spacing: 1px; padding: 4px 8px 6px; text-transform: uppercase; }  
  .chat-item { display: flex; align-items: center; gap: 9px; padding: 8px 9px; border-radius: 11px; cursor: pointer; margin-bottom: 2px; border: 1px solid transparent; transition: background 0.15s; }  
  .chat-item:hover { background: #F0F9FF; }  
  body.dark .chat-item:hover { background: #334155; }  
  .chat-icon { width: 38px; height: 38px; border-radius: 11px; background: #F0F9FF; display:flex; align-items:center; justify-content:center; font-size:17px; flex-shrink:0; }  
  body.dark .chat-icon { background: #334155; }  
  .chat-name { font-weight: 700; font-size: 12px; color: #1E3A5F; }  
  body.dark .chat-name { color: #E2E8F0; }  
  .chat-preview { font-size: 11px; color: #60A5FA; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; max-width: 130px; }  
  #main { flex: 1; display: flex; flex-direction: column; min-width: 0; }  
  #chat-header { background: #fff; border-bottom: 1px solid #DBEAFE; padding: 10px 15px; display: flex; align-items: center; gap: 10px; }  
  body.dark #chat-header { background: #1E293B; border-color: #334155; }  
  #menu-btn { background: none; border: none; cursor: pointer; font-size: 17px; color: #60A5FA; padding: 3px; }  
  #header-icon { width: 36px; height: 36px; border-radius: 10px; display:flex; align-items:center; justify-content:center; font-size:19px; }  
  #header-name { font-weight: 800; font-size: 14px; color: #1E3A5F; }  
  body.dark #header-name { color: #E2E8F0; }  
  #header-status { font-size: 11px; color: #22C55E; font-weight: 600; }  
  #clear-btn { margin-left: auto; background: #DBEAFE; border: none; border-radius: 8px; padding: 5px 10px; cursor: pointer; font-size: 11px; color: #60A5FA; font-weight: 600; }  
  body.dark #clear-btn { background: #334155; }  
  #messages { flex: 1; overflow-y: auto; padding: 13px 13px 6px; background: #F0F9FF; }  
  body.dark #messages { background: #0F172A; }  
  .msg-row { display: flex; align-items: flex-end; gap: 7px; margin-bottom: 10px; animation: fadeUp 0.25s ease; }  
  .msg-row.user { flex-direction: row-reverse; }  
  .msg-avatar { width: 28px; height: 28px; border-radius: 8px; display:flex; align-items:center; justify-content:center; font-size:14px; flex-shrink:0; }  
  .msg-bubble { max-width: 72%; display: flex; flex-direction: column; }  
  .msg-row.user .msg-bubble { align-items: flex-end; }  
  .msg-text { padding: 9px 13px; font-size: 13.5px; line-height: 1.65; white-space: pre-wrap; word-break: break-word; }  
  .msg-text.ai { background: #fff; color: #1E3A5F; border-radius: 15px 15px 15px 3px; border: 1px solid #DBEAFE; box-shadow: 0 1px 4px rgba(0,0,0,0.06); }  
  body.dark .msg-text.ai { background: #1E293B; color: #E2E8F0; border-color: #334155; }  
  .msg-text.user { background: #3B82F6; color: #fff; border-radius: 15px 15px 3px 15px; box-shadow: 0 2px 10px rgba(59,130,246,0.25); }  
  .msg-time { font-size: 10px; color: #93C5FD; margin-top: 3px; padding: 0 3px; }  
  body.dark .msg-time { color: #64748B; }  
  .typing { display: flex; gap: 4px; padding: 10px 14px; }  
  .dot { width: 7px; height: 7px; border-radius: 50%; animation: bounce 1.2s infinite; }  
  #input-area { background: #fff; border-top: 1px solid #DBEAFE; padding: 10px 13px; display: flex; gap: 8px; align-items: flex-end; }  
  body.dark #input-area { background: #1E293B; border-color: #334155; }  
  #msg-input { flex: 1; background: #fff; border: 1.5px solid #BFDBFE; border-radius: 12px; padding: 9px 12px; color: #1E3A5F; font-size: 13.5px; font-family: inherit; resize: none; line-height: 1.5; max-height: 100px; }  
  body.dark #msg-input { background: #0F172A; border-color: #334155; color: #E2E8F0; }  
  #msg-input:focus { outline: none; border-color: #3B82F6; }  
  #send-btn { width: 40px; height: 40px; border-radius: 11px; border: none; background: linear-gradient(135deg,#3B82F6,#06B6D4); cursor: pointer; display:flex; align-items:center; justify-content:center; font-size:16px; box-shadow: 0 3px 10px rgba(59,130,246,0.35); color: white; transition: all 0.2s; }  
  #send-btn:disabled { background: #DBEAFE; box-shadow: none; cursor: not-allowed; opacity: 0.5; }  
  body.dark #send-btn:disabled { background: #334155; }  
</style>  
</head>  
<body>  
  
<div id="key-bar">  
  🔑 <strong>Groq API Key:</strong>  
  <input id="key-input" type="password" placeholder="Paste your Groq key here (gsk_...)"/>  
  <button id="key-save" onclick="saveKey()">Connect AI</button>  
  <a id="key-link" href="https://console.groq.com/keys" target="_blank">Get FREE key here →</a>  
</div>  
  
<div id="app">  
  <div id="sidebar">  
    <div id="sidebar-header">  
      <div style="display:flex;align-items:center;gap:8px">  
        <div class="logo">🧠</div>  
        <div>  
          <div class="logo-title">Class Buddy</div>  
          <div class="logo-sub">AI Tutor • Always on</div>  
        </div>  
      </div>  
      <button id="theme-btn" onclick="toggleDark()">🌙</button>  
    </div>  
    <div id="chat-list"></div>  
  </div>  
  
  <div id="main">  
    <div id="chat-header">  
      <button id="menu-btn" onclick="toggleSidebar()">☰</button>  
      <div id="header-icon"></div>  
      <div>  
        <div id="header-name"></div>  
        <div id="header-status">● Online</div>  
      </div>  
      <button id="clear-btn" onclick="clearChat()">🗑 Clear</button>  
    </div>  
    <div id="messages"></div>  
    <div id="input-area">  
      <textarea id="msg-input" rows="1" placeholder="Ask anything..."></textarea>  
      <button id="send-btn" onclick="sendMessage()">➤</button>  
    </div>  
  </div>  
</div>  
  
<script>  
const CHATS = [  
  { id:"math",      label:"Math",      icon:"➗", color:"#3B82F6" },  
  { id:"science",   label:"Science",   icon:"🔬", color:"#10B981" },  
  { id:"history",   label:"History",   icon:"📜", color:"#F59E0B" },  
  { id:"english",   label:"English",   icon:"📖", color:"#8B5CF6" },  
  { id:"physics",   label:"Physics",   icon:"⚡", color:"#EF4444" },  
  { id:"chemistry", label:"Chemistry", icon:"🧪", color:"#06B6D4" },  
  { id:"biology",   label:"Biology",   icon:"🧬", color:"#84CC16" },  
  { id:"cs",        label:"CS",        icon:"💻", color:"#F97316" },  
  { id:"geography", label:"Geography", icon:"🌍", color:"#14B8A6" },  
  { id:"general",   label:"General",   icon:"💡", color:"#EC4899" },  
];  
  
let groqKey = "";  
let activeId = "math";  
let loading = false;  
let histories = {};  
CHATS.forEach(c => {  
  histories[c.id] = [{ role:"assistant", text:"Hi! 👋 I'm your "+c.label+" tutor. Ask me anything — World War 2, atoms, news, math, science — I know it all!", time:Date.now() }];  
});  
  
function saveKey() {  
  const val = document.getElementById("key-input").value.trim();  
  if (!val.startsWith("gsk_")) {  
    alert("Key should start with gsk_\n\nGet your free key at: console.groq.com/keys");  
    return;  
  }  
  groqKey = val;  
  const bar = document.getElementById("key-bar");  
  bar.className = "saved";  
  bar.innerHTML = "✅ <strong>AI Connected!</strong> Ask me anything — World War 2, atoms, news, math, any topic!";  
}  
  
function fmt(d) { return new Date(d).toLocaleTimeString([], {hour:"2-digit", minute:"2-digit"}); }  
  
function renderSidebar() {  
  const list = document.getElementById("chat-list");  
  list.innerHTML = '<div class="section-label">Subjects</div>';  
  CHATS.forEach(ch => {  
    const a = activeId === ch.id;  
    const last = histories[ch.id].slice(-1)[0];  
    const div = document.createElement("div");  
    div.className = "chat-item";  
    div.style.background = a ? "#DBEAFE" : "";  
    div.style.borderColor = a ? ch.color+"33" : "transparent";  
    div.innerHTML =  
      '<div class="chat-icon" style="background:'+(a ? ch.color+"22" : "")+'">'+ch.icon+'</div>'+  
      '<div style="flex:1;min-width:0">'+  
        '<div class="chat-name" style="color:'+(a ? ch.color : "")+'">'+ch.label+'</div>'+  
        '<div class="chat-preview">'+(last ? last.text.slice(0,28)+"..." : "")+'</div>'+  
      '</div>';  
    div.onclick = () => { activeId = ch.id; renderAll(); };  
    list.appendChild(div);  
  });  
}  
  
function renderHeader() {  
  const ch = CHATS.find(c => c.id === activeId);  
  document.getElementById("header-icon").textContent = ch.icon;  
  document.getElementById("header-icon").style.background = ch.color+"22";  
  document.getElementById("header-name").textContent = ch.label+" Tutor";  
  document.getElementById("msg-input").placeholder = "Ask anything about "+ch.label+"...";  
}  
  
function renderMessages() {  
  const ch = CHATS.find(c => c.id === activeId);  
  const box = document.getElementById("messages");  
  box.innerHTML = "";  
  histories[activeId].forEach(msg => {  
    const u = msg.role === "user";  
    const row = document.createElement("div");  
    row.className = "msg-row"+(u ? " user" : "");  
    if (!u) row.innerHTML += '<div class="msg-avatar" style="background:'+ch.color+'22">'+ch.icon+'</div>';  
    row.innerHTML +=  
      '<div class="msg-bubble">'+  
        '<div class="msg-text '+(u?"user":"ai")+'">'+msg.text+'</div>'+  
        '<div class="msg-time">'+fmt(msg.time)+(u?" ✓✓":"")+'</div>'+  
      '</div>';  
    box.appendChild(row);  
  });  
  if (loading) {  
    const row = document.createElement("div");  
    row.className = "msg-row";  
    row.innerHTML =  
      '<div class="msg-avatar" style="background:'+ch.color+'22">'+ch.icon+'</div>'+  
      '<div class="msg-text ai" style="padding:0"><div class="typing">'+  
        '<div class="dot" style="background:'+ch.color+';animation-delay:0s"></div>'+  
        '<div class="dot" style="background:'+ch.color+';animation-delay:0.2s"></div>'+  
        '<div class="dot" style="background:'+ch.color+';animation-delay:0.4s"></div>'+  
      '</div></div>';  
    box.appendChild(row);  
  }  
  box.scrollTop = box.scrollHeight;  
}  
  
function renderAll() { renderSidebar(); renderHeader(); renderMessages(); }  
  
async function sendMessage() {  
  const input = document.getElementById("msg-input");  
  const q = input.value.trim();  
  if (!q || loading) return;  
  if (!groqKey) {  
    alert("Please paste your free Groq API key in the yellow bar!\n\nGet it FREE (no credit card) at:\nconsole.groq.com/keys");  
    return;  
  }  
  const ch = CHATS.find(c => c.id === activeId);  
  histories[activeId].push({ role:"user", text:q, time:Date.now() });  
  input.value = "";  
  loading = true;  
  document.getElementById("send-btn").disabled = true;  
  renderAll();  
  
  const apiMsgs = histories[activeId].slice(1).map(m => ({ role:m.role, content:m.text }));  
  
  try {  
    // Use XMLHttpRequest instead of fetch to avoid CORS preflight  
    const answer = await new Promise((resolve, reject) => {  
      const xhr = new XMLHttpRequest();  
      xhr.open("POST", "https://api.groq.com/openai/v1/chat/completions", true);  
      xhr.setRequestHeader("Content-Type", "application/json");  
      xhr.setRequestHeader("Authorization", "Bearer " + groqKey);  
      xhr.onload = function() {  
        try {  
          const data = JSON.parse(xhr.responseText);  
          if (data.error) reject(new Error(data.error.message));  
          else resolve(data?.choices?.[0]?.message?.content?.trim() || "No response.");  
        } catch(e) { reject(new Error("Parse error")); }  
      };  
      xhr.onerror = () => reject(new Error("Network blocked. Try opening the HTML file directly in your browser instead of CodePen."));  
      xhr.ontimeout = () => reject(new Error("Request timed out"));  
      xhr.timeout = 30000;  
      xhr.send(JSON.stringify({  
        model: "llama3-8b-8192",  
        messages: [  
          { role:"system", content:"You are a friendly expert "+ch.label+" tutor. Answer any question clearly with examples and step by step explanations. Be warm and encouraging." },  
          ...apiMsgs  
        ],  
        max_tokens: 1024,  
        temperature: 0.7,  
      }));  
    });  
    histories[activeId].push({ role:"assistant", text:answer, time:Date.now() });  
  } catch(e) {  
    histories[activeId].push({ role:"assistant", text:"Error: "+e.message, time:Date.now() });  
  }  
  loading = false;  
  document.getElementById("send-btn").disabled = false;  
  renderAll();  
}  
  
function clearChat() {  
  const ch = CHATS.find(c => c.id === activeId);  
  histories[activeId] = [{ role:"assistant", text:"Hi! 👋 I'm your "+ch.label+" tutor. Ask me anything!", time:Date.now() }];  
  renderAll();  
}  
  
function toggleDark() {  
  document.body.classList.toggle("dark");  
  document.getElementById("theme-btn").textContent = document.body.classList.contains("dark") ? "☀️" : "🌙";  
}  
  
function toggleSidebar() {  
  const sb = document.getElementById("sidebar");  
  sb.style.display = sb.style.display === "none" ? "flex" : "none";  
}  
  
document.getElementById("msg-input").addEventListener("keydown", e => {  
  if (e.key === "Enter" && !e.shiftKey) { e.preventDefault(); sendMessage(); }  
});  
  
renderAll();  
</script>  
  
</body>  
</html>  
