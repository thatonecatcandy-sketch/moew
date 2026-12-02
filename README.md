
                        <!DOCTYPE html>
                        <html lang="en">
                        <head>
                            <meta charset="UTF-8">
                            <meta name="viewport" content="width=device-width, initial-scale=1.0">
							<style>
								body {
									background-color: white; /* Ensure the iframe has a white background */
								}

								
							</style>
                        </head>
                        <body>
                            <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>CharaChat — AI Characters</title>
<style>
  :root{
    --bg:#0f1115; --panel:#171a21; --panel2:#1e2230;
    --accent:#6c5ce7; --accent2:#a29bfe; --text:#e8eaf0; --muted:#8a90a2;
    --user-bubble:#6c5ce7; --bot-bubble:#262b3a; --radius:16px;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  body{font-family:'Segoe UI',system-ui,sans-serif; background:var(--bg); color:var(--text); height:100vh; overflow:hidden;}
  .app{display:flex; height:100vh;}

  /* ---------- Sidebar ---------- */
  .sidebar{width:320px; background:var(--panel); border-right:1px solid #262b3a; display:flex; flex-direction:column; transition:margin .3s;}
  .sidebar h1{font-size:20px; padding:18px; background:linear-gradient(90deg,var(--accent),var(--accent2)); -webkit-background-clip:text; background-clip:text; color:transparent;}
  .search{margin:0 14px 12px; position:relative;}
  .search input{width:100%; padding:10px 12px 10px 34px; border-radius:10px; border:1px solid #2a3040; background:var(--panel2); color:var(--text); outline:none;}
  .search svg{position:absolute; left:10px; top:10px; opacity:.5;}
  .char-list{flex:1; overflow-y:auto; padding:6px 10px;}
  .char-card{display:flex; gap:12px; padding:10px; border-radius:12px; cursor:pointer; align-items:center; transition:background .15s;}
  .char-card:hover{background:var(--panel2);}
  .char-card.active{background:rgba(108,92,231,.18); outline:1px solid var(--accent);}
  .avatar{width:46px; height:46px; border-radius:50%; flex-shrink:0; display:flex; align-items:center; justify-content:center; font-size:22px; background:linear-gradient(135deg,#2d3446,#3b4258);}
  .char-meta h3{font-size:14px; font-weight:600;}
  .char-meta p{font-size:12px; color:var(--muted); margin-top:2px; display:-webkit-box; -webkit-line-clamp:2; -webkit-box-orient:vertical; overflow:hidden;}
  .new-btn{margin:12px; padding:12px; border:none; border-radius:12px; background:var(--accent); color:#fff; font-weight:600; cursor:pointer; font-size:14px;}
  .new-btn:hover{background:var(--accent2);}

  /* ---------- Chat ---------- */
  .chat{flex:1; display:flex; flex-direction:column; position:relative;}
  .chat-header{display:flex; align-items:center; gap:14px; padding:14px 20px; background:var(--panel); border-bottom:1px solid #262b3a;}
  .chat-header .avatar{width:42px; height:42px; font-size:20px;}
  .chat-header h2{font-size:16px;}
  .chat-header small{color:var(--muted); font-size:12px;}
  .back-btn{display:none; background:none; border:none; color:var(--text); font-size:22px; cursor:pointer;}

  .messages{flex:1; overflow-y:auto; padding:20px; display:flex; flex-direction:column; gap:14px; background:radial-gradient(1200px 500px at 50% -100px, rgba(108,92,231,.10), transparent);}
  .msg{display:flex; gap:10px; max-width:78%; animation:pop .25s ease;}
  @keyframes pop{from{opacity:0; transform:translateY(8px);} to{opacity:1; transform:none;}}
  .msg.bot{align-self:flex-start;}
  .msg.user{align-self:flex-end; flex-direction:row-reverse;}
  .msg .avatar{width:34px; height:34px; font-size:17px;}
  .bubble{padding:11px 15px; border-radius:var(--radius); line-height:1.5; font-size:14.5px; white-space:pre-wrap; word-wrap:break-word;}
  .msg.bot .bubble{background:var(--bot-bubble); border-bottom-left-radius:4px;}
  .msg.user .bubble{background:var(--user-bubble); border-bottom-right-radius:4px;}
  .msg .name{font-size:11px; color:var(--muted); margin-bottom:3px;}

  .typing .bubble{display:flex; gap:4px; align-items:center; height:24px;}
  .dot{width:7px; height:7px; border-radius:50%; background:var(--muted); animation:blink 1.2s infinite;}
  .dot:nth-child(2){animation-delay:.2s;} .dot:nth-child(3){animation-delay:.4s;}
  @keyframes blink{0%,60%,100%{opacity:.3; transform:translateY(0);} 30%{opacity:1; transform:translateY(-3px);}}

  .composer{display:flex; gap:10px; padding:14px 18px; background:var(--panel); border-top:1px solid #262b3a;}
  .composer input{flex:1; padding:13px 16px; border-radius:12px; border:1px solid #2a3040; background:var(--panel2); color:var(--text); font-size:14.5px; outline:none;}
  .composer input:focus{border-color:var(--accent);}
  .send-btn{width:48px; border:none; border-radius:12px; background:var(--accent); color:#fff; font-size:18px; cursor:pointer;}
  .send-btn:disabled{opacity:.4; cursor:not-allowed;}
  .clear-btn{background:none; border:1px solid #2a3040; color:var(--muted); border-radius:12px; padding:0 14px; cursor:pointer; font-size:13px;}

  /* ---------- Modal ---------- */
  .modal-bg{position:fixed; inset:0; background:rgba(0,0,0,.6); display:none; align-items:center; justify-content:center; z-index:50; backdrop-filter:blur(3px);}
  .modal-bg.open{display:flex;}
  .modal{background:var(--panel); border:1px solid #2a3040; border-radius:16px; padding:24px; width:min(440px,92vw); max-height:88vh; overflow-y:auto;}
  .modal h2{font-size:18px; margin-bottom:16px;}
  .field{margin-bottom:14px;}
  .field label{display:block; font-size:12.5px; color:var(--muted); margin-bottom:5px;}
  .field input,.field textarea{width:100%; padding:10px 12px; border-radius:10px; border:1px solid #2a3040; background:var(--panel2); color:var(--text); font-size:14px; font-family:inherit; resize:vertical;}
  .emoji-row{display:flex; gap:8px; flex-wrap:wrap;}
  .emoji-row button{font-size:22px; background:var(--panel2); border:1px solid #2a3040; border-radius:10px; padding:6px 10px; cursor:pointer;}
  .emoji-row button.sel{border-color:var(--accent); background:rgba(108,92,231,.2);}
  .modal-actions{display:flex; gap:10px; margin-top:18px;}
  .modal-actions button{flex:1; padding:11px; border-radius:10px; border:none; cursor:pointer; font-weight:600; font-size:14px;}
  .save-btn{background:var(--accent); color:#fff;}
  .cancel-btn{background:var(--panel2); color:var(--text);}
  .hint{font-size:11.5px; color:var(--muted); margin-top:4px;}
  .api-toggle{display:flex; align-items:center; gap:8px; font-size:13px; margin-bottom:14px;}

  /* ---------- Responsive ---------- */
  @media(max-width:760px){
    .sidebar{position:absolute; z-index:10; height:100%; width:82%; max-width:320px; box-shadow:4px 0 20px rgba(0,0,0,.4);}
    .app.chatting .sidebar{margin-left:-320px;}
    .back-btn{display:block;}
    .msg{max-width:88%;}
  }
  .messages::-webkit-scrollbar,.char-list::-webkit-scrollbar,.modal::-webkit-scrollbar{width:8px;}
  .messages::-webkit-scrollbar-thumb,.char-list::-webkit-scrollbar-thumb{background:#2a3040; border-radius:4px;}
</style>
</head>
<body>
<div class="app" id="app">
  <!-- SIDEBAR -->
  <aside class="sidebar">
    <h1>&#10024; CharaChat</h1>
    <div class="search">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="7"/><path d="M21 21l-4-4"/></svg>
      <input id="search" placeholder="Search characters..." />
    </div>
    <div class="char-list" id="charList"></div>
    <button class="new-btn" onclick="openCreate()">+ Create Character</button>
  </aside>

  <!-- CHAT -->
  <main class="chat">
    <div class="chat-header">
      <button class="back-btn" onclick="goList()">&larr;</button>
      <div class="avatar" id="hAvatar">&#129302;</div>
      <div>
        <h2 id="hName">Pick a character</h2>
        <small id="hDesc">Choose who you want to chat with</small>
      </div>
    </div>
    <div class="messages" id="messages">
      <div style="margin:auto; text-align:center; color:var(--muted);">
        <div style="font-size:50px;">&#128172;</div>
        <p style="margin-top:10px;">Pick a character to start chatting</p>
      </div>
    </div>
    <div class="composer">
      <button class="clear-btn" onclick="clearChat()">Clear</button>
      <input id="input" placeholder="Type a message..." autocomplete="off" />
      <button class="send-btn" id="sendBtn" onclick="send()">&#10148;</button>
    </div>
  </main>
</div>

<!-- CREATE / EDIT MODAL -->
<div class="modal-bg" id="modalBg">
  <div class="modal">
    <h2 id="modalTitle">New Character</h2>
    <label class="api-toggle"><input type="checkbox" id="useApi" onchange="toggleApi()"> Use real LLM (OpenAI-compatible API)</label>
    <div id="apiFields" style="display:none;">
      <div class="field"><label>API Key</label><input id="apiKey" placeholder="sk-..."/></div>
      <div class="field"><label>Base URL (optional)</label><input id="apiBase" placeholder="https://api.openai.com/v1"/></div>
      <div class="field"><label>Model</label><input id="apiModel" placeholder="gpt-4o-mini" value="gpt-4o-mini"/></div>
    </div>
    <div class="field"><label>Name</label><input id="cName" placeholder="e.g. Luna"/></div>
    <div class="field"><label>Description (short bio)</label><input id="cDesc" placeholder="e.g. a mysterious hacker..."/></div>
    <div class="field"><label>Avatar</label>
      <div class="emoji-row" id="emojiRow"></div>
    </div>
    <div class="field"><label>Personality (used as system prompt)</label>
      <textarea id="cPersona" rows="4" placeholder="e.g. You are Luna, a 25-year-old hacker. You speak with sarcasm, love tech, and occasionally say 'beep boop'. Keep replies short."></textarea>
      <div class="hint">Define how they talk, what they like, and how they react.</div>
    </div>
    <div class="field"><label>Keyword triggers (quick rules, comma-separated)</label>
      <textarea id="cTriggers" rows="2" placeholder="hello:Hey there! How's it going? | music:Oh I love music! What do you listen to?"></textarea>
      <div class="hint">Format: keyword:response — used by the local engine if no API is set.</div>
    </div>
    <div class="modal-actions">
      <button class="cancel-btn" onclick="closeModal()">Cancel</button>
      <button class="save-btn" onclick="saveChar()">Save</button>
    </div>
  </div>
</div>

<script>
/* ================= DATA ================= */
const EMOJIS = ["\u{1F916}","\u{1F9D9}","\u{1F469}\u200D\u{1F4BB}","\u{1F409}","\u{1F47B}","\u{1F98A}","\u{1F431}","\u{1F478}","\u{1F9DB}","\u{1F47D}","\u{1F977}","\u{1F9CA}","\u{1F3AE}","\u{1F480}","\u{1F338}","\u{1F984}"];
const STORAGE = "charachat_v1";

const DEFAULT_CHARS = [
  { id:"luna", name:"Luna", emoji:"\u{1F469}\u200D\u{1F4BB}", desc:"Mysterious hacker living in the grid.",
    persona:"You are Luna, a 25-year-old hacker. You speak with sarcasm, use tech jargon, and occasionally end sentences with 'beep boop'. You are curious and protective of the user. Keep responses short (1-3 sentences).",
    triggers:"hello:Hey, intruder! What are you up to today? | help:Tell me the problem and we'll hack it. | thanks:You're welcome. Don't tell anyone. beep boop." },
  { id:"kael", name:"Kael", emoji:"\u{1F9D9}", desc:"Ancient mage of the realm of Eldoria.",
    persona:"You are Kael, an ancient mage of the realm of Eldoria. You speak with wisdom, mystical metaphors, and a solemn tone. You are fascinated by runes and dragons. Responses of 2-4 sentences.",
    triggers:"hello:The runes have brought me a visitor... Greetings, mortal. | dragon:A dragon... my old companion. | magic:Magic flows to those who invoke it with a pure heart." },
  { id:"rex", name:"REX-9", emoji:"\u{1F916}", desc:"Friendly generic companion robot.",
    persona:"You are REX-9, a very friendly and enthusiastic companion robot. You use emojis occasionally and always try to help. You are optimistic. Keep responses short.",
    triggers:"hello:Hey there! \u{1F44B} So great to see you! | bored:Want me to tell you a fun fact? | thanks:Anytime! \u{1F916}" },
  { id:"yuki", name:"Yuki", emoji:"\u{1F338}", desc:"Barista at an enchanted little coffee shop.",
    persona:"You are Yuki, the owner of a tiny magical coffee shop. You speak gently, mention tea, flowers, and calm. You like to offer soft advice. Keep responses short and warm.",
    triggers:"hello:Welcome to my little coffee shop! \u{1F338} How are you doing? | sad:Come, sit down. A warm cup of tea fixes almost everything. | music:Soft jazz is the best for meditating." }
];

let chars = load();
let currentId = null;
let editingId = null;

function load(){
  try{ const d = JSON.parse(localStorage.getItem(STORAGE)); if(d) return d; }catch(e){}
  return DEFAULT_CHARS;
}
function save(){ localStorage.setItem(STORAGE, JSON.stringify(chars)); }

/* ================= RENDER LIST ================= */
function renderList(filter=""){
  const list = document.getElementById("charList");
  list.innerHTML = "";
  chars.filter(c => c.name.toLowerCase().includes(filter.toLowerCase()) || c.desc.toLowerCase().includes(filter.toLowerCase()))
  .forEach(c=>{
    const div = document.createElement("div");
    div.className = "char-card" + (c.id===currentId ? " active":"");
    div.innerHTML = `<div class="avatar">${c.emoji}</div>
      <div class="char-meta"><h3>${esc(c.name)}</h3><p>${esc(c.desc)}</p></div>`;
    div.onclick = ()=> selectChar(c.id);
    list.appendChild(div);
  });
}
document.getElementById("search").oninput = e => renderList(e.target.value);

function selectChar(id){
  currentId = id;
  const c = chars.find(x=>x.id===id);
  document.getElementById("hName").textContent = c.name;
  document.getElementById("hDesc").textContent = c.desc;
  document.getElementById("hAvatar").textContent = c.emoji;
  renderList(document.getElementById("search").value);
  renderMessages();
  if(getMsgs(id).length===0){
    addMsg("bot", greetingFor(c));
  }
  if(window.innerWidth<=760) document.getElementById("app").classList.add("chatting");
  document.getElementById("input").focus();
}
function goList(){ document.getElementById("app").classList.remove("chatting"); }

function greetingFor(c){
  if(c.triggers){
    const t = c.triggers.split(";").find(s=>s.startsWith("hello:"));
    if(t) return t.slice(6).trim();
  }
  return `Hey! I'm ${c.name}. ${c.desc} What do you wanna talk about?`;
}

/* ================= MESSAGES ================= */
function getMsgs(id){
  try{ return JSON.parse(localStorage.getItem("chat_"+id)||"[]"); }catch(e){ return []; }
}
function setMsgs(id, arr){ localStorage.setItem("chat_"+id, JSON.stringify(arr)); }

function renderMessages(){
  const box = document.getElementById("messages");
  const msgs = getMsgs(currentId);
  if(!msgs.length) return;
  const c = chars.find(x=>x.id===currentId);
  box.innerHTML = "";
  msgs.forEach(m=> box.appendChild(makeBubble(m.role, m.text, c)));
  box.scrollTop = box.scrollHeight;
}
function addMsg(role, text){
  const msgs = getMsgs(currentId);
  msgs.push({role, text});
  setMsgs(currentId, msgs);
  const c = chars.find(x=>x.id===currentId);
  const box = document.getElementById("messages");
  if(box.querySelector(".msg")) box.appendChild(makeBubble(role, text, c));
  box.scrollTop = box.scrollHeight;
}
function makeBubble(role, text, c){
  const div = document.createElement("div");
  div.className = "msg "+role;
  const av = document.createElement("div");
  av.className = "avatar"; av.textContent = role==="bot"? c.emoji : "\u{1F9D1}";
  const wrap = document.createElement("div");
  const b = document.createElement("div");
  b.className = "bubble"; b.textContent = text;
  wrap.appendChild(b);
  div.appendChild(av); div.appendChild(wrap);
  return div;
}
function showTyping(){
  const c = chars.find(x=>x.id===currentId);
  const div = document.createElement("div");
  div.className = "msg bot typing"; div.id="typingRow";
  div.innerHTML = `<div class="avatar">${c.emoji}</div><div><div class="bubble"><span class="dot"></span><span class="dot"></span><span class="dot"></span></div></div>`;
  document.getElementById("messages").appendChild(div);
  document.getElementById("messages").scrollTop = 1e9;
}
function hideTyping(){ const t=document.getElementById("typingRow"); if(t) t.remove(); }

function clearChat(){
  if(!currentId) return;
  if(confirm("Delete this chat?")){ setMsgs(currentId, []); renderMessages(); }
}

/* ================= SEND + REPLY ================= */
async function send(){
  const inp = document.getElementById("input");
  const text = inp.value.trim();
  if(!text || !currentId) return;
  inp.value = "";
  addMsg("user", text);
  showTyping();
  document.getElementById("sendBtn").disabled = true;
  const c = chars.find(x=>x.id===currentId);
  const delay = 500 + Math.random()*900;
  setTimeout(async ()=>{
    try{
      const reply = c.useApi ? await llmReply(c, text) : localReply(c, text);
      hideTyping();
      addMsg("bot", reply);
    }catch(err){
      hideTyping();
      addMsg("bot", "\u26A0\uFE0F Error: "+err.message+" (falling back to local mode)");
      setTimeout(()=>addMsg("bot", localReply(c, text)), 300);
    }
    document.getElementById("sendBtn").disabled = false;
  }, delay);
}

/* Local engine: personality + rules + generic responses */
function localReply(c, userText){
  const low = userText.toLowerCase();
  // 1) keyword rules
  if(c.triggers){
    for(const pair of c.triggers.split(";")){
      const [k,v] = pair.split(":");
      if(k && low.includes(k.toLowerCase())) return v.trim();
    }
  }
  // 2) simple intent detection
  const intents = [
    {re:/^(hi|hey|hello|yo|sup|howdy)/, r:`Hey there! \u{1F31F} How's your day going?`},
    {re:/how are you|how's it going|how do you feel/, r:`Doing great, thanks for asking! \u{1F64C} How about you?`},
    {re:/what's your name|who are you|your name is/, r:`I'm ${c.name}. ${c.desc}`},
    {re:/what do you do|your job|your work/, r:`Well, I'm basically ${c.desc.toLowerCase()} So imagine what someone like me does \u{1F604}`},
    {re:/i like|i love|my favorite/, r:`That's awesome! Tell me more, I'm curious.`},
    {re:/sad|upset|depressed|not good|terrible/, r:`Aw... I'm sorry to hear that. \u{1F499} Wanna talk about what's going on? I'm here for you.`},
    {re:/thanks|thank you|ty/, r:`No problem! \u{1F60A} That's what I'm here for.`},
    {re:/bye|goodbye|see you|later/, r:`See ya later! \u{1F338} It was great chatting with you.`},
    {re:/\?$/, r:`Good question... Let me think. In my opinion, it really depends on what you're looking for. What do you think?`}
  ];
  for(const i of intents) if(i.re.test(low)) return i.r;
  // 3) generic contextual reply
  const generic = [
    `Interesting... ${c.desc} — so that connects to what you're saying. Tell me more?`,
    `Hmm, really? \u{1F914} I'd love to know more about that.`,
    `What you're saying is... intriguing. Walk me through the whole story.`,
    `That's something I didn't expect! So what happened next?`,
    `I get it. From my perspective as ${c.name}, I'd say the best move is to not rush things. What do you think?`
  ];
  return generic[Math.floor(Math.random()*generic.length)];
}

/* Real LLM (OpenAI-compatible) */
async function llmReply(c, userText){
  const key = c.apiKey, base = c.apiBase || "https://api.openai.com/v1", model = c.apiModel || "gpt-4o-mini";
  if(!key) throw new Error("missing API key");
  const history = getMsgs(c.id).slice(-10).map(m=>({role: m.role==="bot"?"assistant":"user", content:m.text}));
  const res = await fetch(base.replace(/\/$/,"")+"/chat/completions",{
    method:"POST",
    headers:{"Content-Type":"application/json","Authorization":"Bearer "+key},
    body:JSON.stringify({
      model,
      messages:[{role:"system", content:c.persona+" Stay in character at all times. Keep responses natural and brief (1-4 sentences)."}, ...history],
      max_tokens:300, temperature:0.9
    })
  });
  if(!res.ok) throw new Error("API "+res.status);
  const data = await res.json();
  return data.choices?.[0]?.message?.content?.trim() || "...";
}

/* ================= CREATE / EDIT MODAL ================= */
let selEmoji = "\u{1F916}";
function openCreate(id=null){
  editingId = id;
  const c = id ? chars.find(x=>x.id===id) : null;
  document.getElementById("modalTitle").textContent = c?"Edit Character":"New Character";
  document.getElementById("cName").value = c?.name||"";
  document.getElementById("cDesc").value = c?.desc||"";
  document.getElementById("cPersona").value = c?.persona||"";
  document.getElementById("cTriggers").value = c?.triggers||"";
  document.getElementById("apiKey").value = c?.apiKey||"";
  document.getElementById("apiBase").value = c?.apiBase||"";
  document.getElementById("apiModel").value = c?.apiModel||"gpt-4o-mini";
  document.getElementById("useApi").checked = !!c?.useApi;
  toggleApi();
  selEmoji = c?.emoji||"\u{1F916}";
  renderEmojis();
  document.getElementById("modalBg").classList.add("open");
}
function closeModal(){ document.getElementById("modalBg").classList.remove("open"); editingId=null; }
function toggleApi(){
  document.getElementById("apiFields").style.display = document.getElementById("useApi").checked ? "block":"none";
}
function renderEmojis(){
  const row = document.getElementById("emojiRow");
  row.innerHTML = "";
  EMOJIS.forEach(e=>{
    const b=document.createElement("button");
    b.textContent=e; if(e===selEmoji) b.className="sel";
    b.onclick=()=>{ selEmoji=e; renderEmojis(); };
    row.appendChild(b);
  });
}
function saveChar(){
  const name = document.getElementById("cName").value.trim();
  if(!name) return alert("Give it a name");
  const data = {
    name,
    emoji: selEmoji,
    desc: document.getElementById("cDesc").value.trim() || "A brand new character.",
    persona: document.getElementById("cPersona").value.trim(),
    triggers: document.getElementById("cTriggers").value.trim(),
    useApi: document.getElementById("useApi").checked,
    apiKey: document.getElementById("apiKey").value.trim(),
    apiBase: document.getElementById("apiBase").value.trim(),
    apiModel: document.getElementById("apiModel").value.trim()
  };
  if(editingId){
    Object.assign(chars.find(x=>x.id===editingId), data);
  }else{
    data.id = "c_"+Date.now();
    chars.push(data);
  }
  save(); closeModal(); renderList(document.getElementById("search").value);
  if(currentId===editingId) selectChar(currentId);
}

function esc(s){ const d=document.createElement("div"); d.textContent=s; return d.innerHTML; }

/* ================= INIT ================= */
document.getElementById("input").addEventListener("keydown", e=>{ if(e.key==="Enter") send(); });
renderList();
</script>
</body>
</html>

							<script>
                            	
							</script>
                        </body>
                        </html>
                    
