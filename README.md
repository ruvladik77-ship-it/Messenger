# KaM — мессенджер на Cloudflare Workers

Всё приложение в одном репозитории: сервер (Worker), страница и база D1.

- Приложение: `/`
- API: `/api/*`

## Настройка

1. База D1 с именем `kam` уже создана, её ID вставлен в блок `toml` ниже.
2. В Cloudflare: Workers & Pages → messenger → Settings → Builds → Build configuration:
   - **Build command:**
     ```
     awk '/^```javascript/{f=1;next} /^```$/{f=0} f' README.md > worker.js && awk '/^```toml/{f=1;next} /^```$/{f=0} f' README.md > wrangler.toml
     ```
   - **Deploy command:** `npx wrangler deploy`
   - **Root directory:** `/`
3. Закоммить README в `main` и запусти Retry deployment.

Таблицы и стартовые данные создаются автоматически при первом запросе.

## wrangler.toml

```toml
name = "messenger"
main = "worker.js"
compatibility_date = "2024-09-01"

[[d1_databases]]
binding = "DB"
database_name = "kam"
database_id = "16c4367c-0013-4601-baa4-4dc584a2bf54"
```

## worker.js

```javascript
// KaM v3 — Cloudflare Worker: web app at "/", API at "/api/*", storage in D1 (binding "DB").
// Each device creates a random token (kept in the browser) and registers a unique @nickname.
// Messages are sent only between accounts that share a conversation.

const HTML = `<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>KaM</title>
<style>
  :root { --blue:#3390ec; --blue-soft:#e7f2fd; --muted:#8e8e93; --bg:#fff; --bg-alt:#f4f4f5; --border:#e6e6e6; --bubble-out:#effdde; }
  * { box-sizing:border-box; margin:0; padding:0; }
  html, body { height:100%; }
  body { font-family:-apple-system,"Segoe UI",Roboto,Arial,sans-serif; background:#dfe5ea; color:#000; display:flex; justify-content:center; }
  button { font:inherit; background:none; border:none; color:inherit; cursor:pointer; }
  input { font:inherit; }
  .app { position:relative; width:100%; max-width:440px; height:100%; background:var(--bg); overflow:hidden; display:flex; flex-direction:column; }
  @media (min-width:441px) { body { align-items:center; padding:20px 0; } .app { height:860px; border-radius:28px; box-shadow:0 10px 40px rgba(0,0,0,.15); } }

  .topbar { display:flex; align-items:center; gap:12px; padding:14px 14px 8px; }
  .logo { width:44px; height:44px; border-radius:50%; background:linear-gradient(135deg,#3390ec,#5eb5f7); color:#fff; font-weight:700; display:flex; align-items:center; justify-content:center; flex-shrink:0; }
  .title { font-size:22px; font-weight:600; color:var(--blue); flex:1; }
  .icon-btn { width:40px; height:40px; border-radius:50%; display:flex; align-items:center; justify-content:center; color:#222; }
  .icon-btn:hover { background:var(--bg-alt); }
  .icon-btn svg { width:22px; height:22px; stroke:currentColor; fill:none; stroke-width:2; stroke-linecap:round; stroke-linejoin:round; }

  .search-bar { margin:0 12px 8px; display:none; }
  .search-bar.open { display:block; }
  .search-bar input { width:100%; border:none; outline:none; padding:10px 14px; border-radius:22px; background:var(--bg-alt); font-size:15px; }
  .status { text-align:center; font-size:13px; color:#d9534f; padding:0 12px; }
  .status:empty { display:none; }

  .view { flex:1; overflow-y:auto; display:none; padding-bottom:96px; }
  .view.active { display:block; }
  .row { display:flex; align-items:center; gap:12px; padding:9px 14px; cursor:pointer; }
  .row:hover, .row:active { background:var(--bg-alt); }
  .avatar { width:56px; height:56px; border-radius:50%; flex-shrink:0; display:flex; align-items:center; justify-content:center; color:#fff; font-weight:600; font-size:22px; }
  .body { flex:1; min-width:0; }
  .line { display:flex; align-items:center; gap:6px; }
  .name { font-size:16px; font-weight:600; flex:1; min-width:0; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
  .meta { font-size:13px; color:var(--muted); white-space:nowrap; }
  .last { font-size:14px; color:var(--muted); flex:1; min-width:0; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; margin-top:3px; }
  .hint { text-align:center; color:var(--muted); padding:40px 20px; font-size:14px; }

  .profile { text-align:center; padding:30px 16px 18px; }
  .profile .avatar { margin:0 auto 12px; width:96px; height:96px; font-size:38px; }
  .profile h2 { font-size:20px; }
  .profile p { color:var(--muted); font-size:14px; margin:6px 0 14px; }
  .btn { background:var(--blue); color:#fff; padding:10px 18px; border-radius:22px; font-size:15px; }

  .bottom-nav { position:absolute; left:12px; right:12px; bottom:12px; height:68px; background:#fff; border-radius:34px; box-shadow:0 4px 18px rgba(0,0,0,.12); display:flex; align-items:center; justify-content:space-around; z-index:5; }
  .nav-item { display:flex; flex-direction:column; align-items:center; gap:3px; font-size:13px; color:#222; padding:6px 10px; border-radius:24px; min-width:110px; }
  .nav-item svg { width:24px; height:24px; stroke:currentColor; fill:none; stroke-width:2; stroke-linecap:round; stroke-linejoin:round; }
  .nav-item.active { color:var(--blue); background:var(--blue-soft); }

  .chat-screen { position:absolute; inset:0; background:#dbe8d4; display:none; flex-direction:column; z-index:10; }
  .chat-screen.open { display:flex; }
  .chat-top { display:flex; align-items:center; gap:10px; padding:10px 12px; background:#fff; border-bottom:1px solid var(--border); }
  .chat-top .avatar { width:40px; height:40px; font-size:16px; }
  .chat-top b { font-size:16px; }
  .messages { flex:1; overflow-y:auto; padding:14px 12px; display:flex; flex-direction:column; gap:8px; }
  .msg { max-width:78%; padding:8px 12px; border-radius:14px; background:#fff; font-size:15px; line-height:1.35; word-wrap:break-word; box-shadow:0 1px 1px rgba(0,0,0,.06); }
  .msg.out { align-self:flex-end; background:var(--bubble-out); }
  .msg.in { align-self:flex-start; }
  .msg .time { display:block; text-align:right; font-size:11px; color:var(--muted); margin-top:3px; }
  .composer { display:flex; align-items:center; gap:6px; padding:8px 10px; background:#fff; border-top:1px solid var(--border); }
  .composer input { flex:1; border:none; outline:none; padding:10px 14px; border-radius:22px; background:var(--bg-alt); font-size:15px; }
  .send-btn { width:44px; height:44px; border-radius:50%; background:var(--blue); color:#fff; display:flex; align-items:center; justify-content:center; flex-shrink:0; }
  .send-btn svg { width:20px; height:20px; stroke:#fff; fill:none; stroke-width:2.2; stroke-linecap:round; stroke-linejoin:round; }

  .auth { position:absolute; inset:0; background:#fff; z-index:20; display:none; flex-direction:column; align-items:center; justify-content:center; padding:24px; text-align:center; }
  .auth.open { display:flex; }
  .auth h2 { font-size:22px; color:var(--blue); margin-bottom:8px; }
  .auth p { color:var(--muted); font-size:14px; margin-bottom:18px; }
  .auth input { width:100%; max-width:320px; border:1px solid var(--border); outline:none; padding:12px 14px; border-radius:14px; font-size:16px; margin-bottom:10px; }
  .auth .err { color:#d9534f; font-size:14px; min-height:20px; margin-bottom:8px; }
  :focus-visible { outline:2px solid var(--blue); outline-offset:2px; }
</style>
</head>
<body>
<div class="app">

  <div class="auth" id="auth">
    <h2>Создай аккаунт</h2>
    <p>Придумай уникальный ник. По нему тебя смогут найти другие люди.<br>3–20 символов: латиница, цифры и _</p>
    <input id="authNick" placeholder="@ник" autocomplete="off" maxlength="21">
    <div class="err" id="authErr"></div>
    <button class="btn" id="authBtn">Создать</button>
  </div>

  <div class="topbar">
    <div class="logo">K</div>
    <div class="title">KaM</div>
    <button class="icon-btn" id="searchBtn" aria-label="Поиск">
      <svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="7"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
    </button>
  </div>

  <div class="search-bar" id="searchBar">
    <input type="search" id="searchInput" placeholder="Найти по @нику" autocomplete="off">
  </div>

  <div class="status" id="status"></div>

  <section class="view active" id="view-chats">
    <div id="chatList"></div>
  </section>

  <section class="view" id="view-profile">
    <div class="profile">
      <div class="avatar" style="background:linear-gradient(135deg,#3390ec,#5eb5f7)">K</div>
      <h2 id="myNick">@...</h2>
      <p>Так тебя найдут другие люди</p>
      <button class="btn" id="copyNick">Скопировать ник</button>
    </div>
  </section>

  <nav class="bottom-nav" aria-label="Навигация">
    <button class="nav-item active" data-view="chats">
      <svg viewBox="0 0 24 24"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
      Чаты
    </button>
    <button class="nav-item" data-view="profile">
      <svg viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"/><path d="M4 21a8 8 0 0 1 16 0"/></svg>
      Профиль
    </button>
  </nav>

  <div class="chat-screen" id="chatScreen">
    <div class="chat-top">
      <button class="icon-btn" id="backBtn" aria-label="Назад">
        <svg viewBox="0 0 24 24"><line x1="19" y1="12" x2="5" y2="12"/><polyline points="12 19 5 12 12 5"/></svg>
      </button>
      <div class="avatar" id="chatAvatar"></div>
      <b id="chatTitle"></b>
    </div>
    <div class="messages" id="messages"></div>
    <form class="composer" id="composer" autocomplete="off">
      <input type="text" id="msgInput" placeholder="Сообщение" aria-label="Сообщение">
      <button type="submit" class="send-btn" aria-label="Отправить">
        <svg viewBox="0 0 24 24"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
      </button>
    </form>
  </div>

</div>

<script>
(function () {
  "use strict";

  const API = "/api";
  const TOKEN_KEY = "kam_token";
  let token = localStorage.getItem(TOKEN_KEY);
  if (!token) {
    token = (window.crypto && crypto.randomUUID) ? crypto.randomUUID() : (Date.now().toString(36) + Math.random().toString(36).slice(2) + Math.random().toString(36).slice(2));
    localStorage.setItem(TOKEN_KEY, token);
  }

  const COLORS = ["#e17076", "#7bc862", "#65aadd", "#a695e7", "#ee7aae", "#6ec9cb", "#faa774", "#3390ec"];
  let me = null;
  let convs = [];
  let foundUser = null;
  let currentConv = null;
  let knownCount = -1;
  let msgTimer = null;
  let searchTimer = null;
  let loopsStarted = false;

  const $ = (s) => document.querySelector(s);
  const el = (tag, cls, text) => {
    const n = document.createElement(tag);
    if (cls) n.className = cls;
    if (text !== undefined) n.textContent = text;
    return n;
  };
  const colorFor = (name) => {
    let h = 0;
    for (let i = 0; i < name.length; i++) h = (h * 31 + name.charCodeAt(i)) >>> 0;
    return COLORS[h % COLORS.length];
  };
  const fmt = (ts) => {
    if (!ts) return "";
    const d = new Date(ts);
    return String(d.getHours()).padStart(2, "0") + ":" + String(d.getMinutes()).padStart(2, "0");
  };
  const setStatus = (t) => { $("#status").textContent = t; };
  const avatarFor = (name) => {
    const a = el("div", "avatar", name.charAt(0).toUpperCase());
    a.style.background = colorFor(name);
    return a;
  };

  async function api(path, method, body) {
    const res = await fetch(API + path, {
      method: method || "GET",
      headers: { "Content-Type": "application/json", "X-Token": token },
      body: body ? JSON.stringify(body) : undefined,
    });
    let data = null;
    try { data = await res.json(); } catch (e) {}
    if (!res.ok) {
      const err = new Error((data && data.error) || ("HTTP " + res.status));
      err.status = res.status;
      throw err;
    }
    return data;
  }

  // ---------- Account ----------
  function showAuth() { $("#auth").classList.add("open"); }

  function startLoops() {
    if (loopsStarted) return;
    loopsStarted = true;
    loadConversations();
    setInterval(() => { if (!currentConv) loadConversations(); }, 5000);
  }

  async function init() {
    try {
      me = await api("/me");
      $("#myNick").textContent = "@" + me.nickname;
      startLoops();
    } catch (e) {
      if (e.status === 401) showAuth();
      else setStatus("Нет связи с сервером");
    }
  }

  $("#authBtn").addEventListener("click", async () => {
    const nick = $("#authNick").value.trim().toLowerCase().replace(/^@/, "");
    if (!/^[a-z0-9_]{3,20}$/.test(nick)) {
      $("#authErr").textContent = "Ник: 3–20 символов, латиница, цифры или _";
      return;
    }
    try {
      me = await api("/register", "POST", { nickname: nick });
      $("#myNick").textContent = "@" + me.nickname;
      $("#auth").classList.remove("open");
      startLoops();
    } catch (e) {
      $("#authErr").textContent = e.status === 409 ? "Этот ник уже занят" : "Не удалось создать аккаунт";
    }
  });

  $("#copyNick").addEventListener("click", () => {
    const text = "@" + (me ? me.nickname : "");
    if (navigator.clipboard) navigator.clipboard.writeText(text).then(() => setStatus("Ник скопирован"));
    else setStatus(text);
  });

  // ---------- Conversations ----------
  async function loadConversations() {
    try {
      convs = await api("/conversations");
      setStatus("");
      renderList();
    } catch (e) {
      setStatus("Нет связи с сервером");
    }
  }

  function renderList() {
    const list = $("#chatList");
    const q = $("#searchInput").value.trim().toLowerCase().replace(/^@/, "");
    list.innerHTML = "";

    if (q && foundUser) {
      const row = el("div", "row");
      row.appendChild(avatarFor(foundUser));
      const body = el("div", "body");
      body.appendChild(el("div", "name", "@" + foundUser));
      body.appendChild(el("div", "last", "Нажми, чтобы написать"));
      row.appendChild(body);
      row.addEventListener("click", () => startChat(foundUser));
      list.appendChild(row);
    }

    const items = convs.filter((c) => !q || c.name.indexOf(q) !== -1);
    items.forEach((c) => {
      const row = el("div", "row");
      row.appendChild(avatarFor(c.name));
      const body = el("div", "body");
      const line = el("div", "line");
      line.appendChild(el("div", "name", "@" + c.name));
      line.appendChild(el("span", "meta", fmt(c.last_at)));
      body.appendChild(line);
      body.appendChild(el("div", "last", c.last || "Нет сообщений"));
      row.appendChild(body);
      row.addEventListener("click", () => openConv(c.id, c.name));
      list.appendChild(row);
    });

    if (!items.length && !(q && foundUser)) {
      list.appendChild(el("div", "hint", q ? "Никого не найдено по этому нику" : "Нажми на лупу и найди человека по нику"));
    }
  }

  async function startChat(nick) {
    try {
      const conv = await api("/conversations", "POST", { nickname: nick });
      $("#searchInput").value = "";
      $("#searchBar").classList.remove("open");
      foundUser = null;
      await loadConversations();
      openConv(conv.id, conv.name);
    } catch (e) {
      setStatus(e.status === 404 ? "Такого пользователя нет" : "Не удалось открыть чат");
    }
  }

  $("#searchInput").addEventListener("input", () => {
    const q = $("#searchInput").value.trim().toLowerCase().replace(/^@/, "");
    clearTimeout(searchTimer);
    if (!/^[a-z0-9_]{3,20}$/.test(q)) { foundUser = null; renderList(); return; }
    searchTimer = setTimeout(async () => {
      try {
        const r = await api("/users/search?nick=" + encodeURIComponent(q));
        foundUser = r.nickname && r.nickname !== (me && me.nickname) ? r.nickname : null;
      } catch (e) { foundUser = null; }
      renderList();
    }, 300);
  });

  $("#searchBtn").addEventListener("click", () => {
    const bar = $("#searchBar");
    bar.classList.toggle("open");
    if (bar.classList.contains("open")) $("#searchInput").focus();
    else { $("#searchInput").value = ""; foundUser = null; renderList(); }
  });

  // ---------- Chat screen ----------
  function openConv(id, name) {
    currentConv = { id: id, name: name };
    knownCount = -1;
    const av = $("#chatAvatar");
    av.textContent = name.charAt(0).toUpperCase();
    av.style.background = colorFor(name);
    $("#chatTitle").textContent = "@" + name;
    $("#messages").innerHTML = "";
    $("#chatScreen").classList.add("open");
    loadMessages();
    clearInterval(msgTimer);
    msgTimer = setInterval(loadMessages, 2000);
  }

  function closeConv() {
    $("#chatScreen").classList.remove("open");
    currentConv = null;
    clearInterval(msgTimer);
    loadConversations();
  }

  async function loadMessages() {
    const convId = currentConv && currentConv.id;
    if (!convId) return;
    try {
      const msgs = await api("/conversations/" + encodeURIComponent(convId) + "/messages");
      if (!currentConv || currentConv.id !== convId) return;
      if (msgs.length === knownCount) return;
      knownCount = msgs.length;
      renderMessages(msgs);
    } catch (e) {
      setStatus("Нет связи с сервером");
    }
  }

  function renderMessages(msgs) {
    const box = $("#messages");
    const nearBottom = box.scrollHeight - box.scrollTop - box.clientHeight < 80;
    box.innerHTML = "";
    if (!msgs.length) {
      box.appendChild(el("div", "hint", "Напиши первое сообщение"));
      return;
    }
    msgs.forEach((m) => {
      const out = me && m.author === me.nickname;
      const bubble = el("div", "msg " + (out ? "out" : "in"));
      bubble.appendChild(document.createTextNode(m.text));
      bubble.appendChild(el("span", "time", fmt(m.created_at)));
      box.appendChild(bubble);
    });
    if (nearBottom) box.scrollTop = box.scrollHeight;
  }

  $("#backBtn").addEventListener("click", closeConv);

  $("#composer").addEventListener("submit", async (e) => {
    e.preventDefault();
    const input = $("#msgInput");
    const text = input.value.trim();
    if (!text || !currentConv) return;
    input.value = "";
    try {
      await api("/conversations/" + encodeURIComponent(currentConv.id) + "/messages", "POST", { text: text });
      knownCount = -1;
      await loadMessages();
    } catch (err) {
      input.value = text;
      setStatus("Не удалось отправить");
    }
  });

  // ---------- Navigation ----------
  document.querySelectorAll(".nav-item").forEach((btn) => {
    btn.addEventListener("click", () => {
      document.querySelectorAll(".nav-item").forEach((n) => n.classList.remove("active"));
      document.querySelectorAll(".view").forEach((v) => v.classList.remove("active"));
      btn.classList.add("active");
      $("#view-" + btn.dataset.view).classList.add("active");
      $("#searchBar").classList.remove("open");
    });
  });

  init();
})();
</script>
</body>
</html>`;

// ---------- Database setup (runs once per Worker instance) ----------

const SETUP_SQL = [
  `CREATE TABLE IF NOT EXISTS accounts (
     token      TEXT PRIMARY KEY,
     nickname   TEXT NOT NULL UNIQUE,
     created_at INTEGER NOT NULL
   )`,
  `CREATE TABLE IF NOT EXISTS conversations (
     id         TEXT PRIMARY KEY,
     created_at INTEGER NOT NULL
   )`,
  `CREATE TABLE IF NOT EXISTS conversation_members (
     conversation_id TEXT NOT NULL,
     nickname        TEXT NOT NULL,
     PRIMARY KEY (conversation_id, nickname)
   )`,
  `CREATE TABLE IF NOT EXISTS conversation_messages (
     id              TEXT PRIMARY KEY,
     conversation_id TEXT NOT NULL,
     author          TEXT NOT NULL,
     text            TEXT NOT NULL,
     created_at      INTEGER NOT NULL
   )`,
  `CREATE INDEX IF NOT EXISTS idx_conv_messages ON conversation_messages(conversation_id, created_at)`,
  `CREATE INDEX IF NOT EXISTS idx_members_nick ON conversation_members(nickname)`,
];

let setupPromise = null;

function ensureDatabase(env) {
  if (!setupPromise) {
    setupPromise = env.DB.batch(SETUP_SQL.map((sql) => env.DB.prepare(sql))).catch((err) => {
      setupPromise = null; // retry on next request
      throw err;
    });
  }
  return setupPromise;
}

// ---------- HTTP helpers ----------

const CORS = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET,POST,OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type, X-Token",
};

function json(data, status = 200) {
  return new Response(JSON.stringify(data), {
    status,
    headers: { "Content-Type": "application/json; charset=utf-8", ...CORS },
  });
}

async function readJson(request) {
  try {
    return await request.json();
  } catch {
    return null;
  }
}

// Nicknames: 3–20 chars, a–z, 0–9, underscore. Stored lowercase.
function normalizeNick(value) {
  const n = String(value ?? "").trim().toLowerCase().replace(/^@/, "");
  return /^[a-z0-9_]{3,20}$/.test(n) ? n : null;
}

async function getAccount(env, token) {
  if (!token) return null;
  return env.DB.prepare("SELECT token, nickname FROM accounts WHERE token = ?").bind(token).first();
}

// ---------- API ----------

async function handleApi(request, env, url) {
  const p = url.pathname.replace(/^\/api/, "").split("/").filter(Boolean);
  const method = request.method;
  const token = request.headers.get("X-Token") || "";

  // POST /api/register  { nickname }  — creates the account bound to this device token
  if (p[0] === "register" && method === "POST") {
    const existing = await getAccount(env, token);
    if (existing) return json({ nickname: existing.nickname });

    const body = await readJson(request);
    const nick = normalizeNick(body?.nickname);
    if (!token || !nick) return json({ error: "invalid nickname" }, 400);

    try {
      await env.DB.prepare(
        "INSERT INTO accounts (token, nickname, created_at) VALUES (?, ?, ?)"
      ).bind(token, nick, Date.now()).run();
    } catch (err) {
      if (/UNIQUE/i.test(String(err))) return json({ error: "nickname taken" }, 409);
      throw err;
    }
    return json({ nickname: nick }, 201);
  }

  // Everything below needs a registered account.
  const me = await getAccount(env, token);
  if (!me) return json({ error: "unauthorized" }, 401);

  // GET /api/me
  if (p[0] === "me" && method === "GET") {
    return json({ nickname: me.nickname });
  }

  // GET /api/users/search?nick=name — exact match only
  if (p[0] === "users" && p[1] === "search" && method === "GET") {
    const nick = normalizeNick(url.searchParams.get("nick"));
    if (!nick) return json({ nickname: null });
    const row = await env.DB.prepare("SELECT nickname FROM accounts WHERE nickname = ?").bind(nick).first();
    return json({ nickname: row ? row.nickname : null });
  }

  // GET /api/conversations — my direct chats
  // POST /api/conversations { nickname } — open (or reuse) a direct chat
  if (p[0] === "conversations" && p.length === 1) {
    if (method === "GET") {
      const { results } = await env.DB.prepare(
        `SELECT c.id,
                (SELECT m2.nickname FROM conversation_members m2
                  WHERE m2.conversation_id = c.id AND m2.nickname <> ?1) AS name,
                (SELECT text FROM conversation_messages m
                  WHERE m.conversation_id = c.id ORDER BY m.created_at DESC LIMIT 1) AS last,
                (SELECT created_at FROM conversation_messages m
                  WHERE m.conversation_id = c.id ORDER BY m.created_at DESC LIMIT 1) AS last_at
           FROM conversations c
           JOIN conversation_members me ON me.conversation_id = c.id AND me.nickname = ?1
          ORDER BY last_at DESC NULLS LAST, c.created_at DESC`
      ).bind(me.nickname).all();
      return json(results);
    }

    if (method === "POST") {
      const body = await readJson(request);
      const target = normalizeNick(body?.nickname);
      if (!target) return json({ error: "invalid nickname" }, 400);
      if (target === me.nickname) return json({ error: "cannot chat with yourself" }, 400);

      const exists = await env.DB.prepare("SELECT 1 AS ok FROM accounts WHERE nickname = ?").bind(target).first();
      if (!exists) return json({ error: "user not found" }, 404);

      const [a, b] = [me.nickname, target].sort();
      const id = a + "--" + b; // nicknames contain no "-", so this id is unique per pair
      const now = Date.now();
      await env.DB.batch([
        env.DB.prepare("INSERT OR IGNORE INTO conversations (id, created_at) VALUES (?, ?)").bind(id, now),
        env.DB.prepare("INSERT OR IGNORE INTO conversation_members (conversation_id, nickname) VALUES (?, ?)").bind(id, a),
        env.DB.prepare("INSERT OR IGNORE INTO conversation_members (conversation_id, nickname) VALUES (?, ?)").bind(id, b),
      ]);
      return json({ id, name: target });
    }
    return json({ error: "method not allowed" }, 405);
  }

  // GET/POST /api/conversations/:id/messages — only members can read or write
  if (p[0] === "conversations" && p.length === 3 && p[2] === "messages") {
    const convId = p[1];
    const member = await env.DB.prepare(
      "SELECT 1 AS ok FROM conversation_members WHERE conversation_id = ? AND nickname = ?"
    ).bind(convId, me.nickname).first();
    if (!member) return json({ error: "not found" }, 404);

    if (method === "GET") {
      const { results } = await env.DB.prepare(
        `SELECT id, author, text, created_at FROM (
           SELECT id, author, text, created_at FROM conversation_messages
            WHERE conversation_id = ? ORDER BY created_at DESC LIMIT 100
         ) ORDER BY created_at ASC`
      ).bind(convId).all();
      return json(results);
    }

    if (method === "POST") {
      const body = await readJson(request);
      const text = String(body?.text ?? "").trim().slice(0, 4000);
      if (!text) return json({ error: "text is required" }, 400);

      const msg = { id: crypto.randomUUID(), author: me.nickname, text, created_at: Date.now() };
      await env.DB.prepare(
        "INSERT INTO conversation_messages (id, conversation_id, author, text, created_at) VALUES (?, ?, ?, ?, ?)"
      ).bind(msg.id, convId, msg.author, msg.text, msg.created_at).run();
      return json(msg, 201);
    }
    return json({ error: "method not allowed" }, 405);
  }

  return json({ error: "not found" }, 404);
}

// ---------- Entry point ----------

export default {
  async fetch(request, env) {
    if (request.method === "OPTIONS") return new Response(null, { status: 204, headers: CORS });

    const url = new URL(request.url);

    if (url.pathname === "/" || url.pathname === "/index.html") {
      return new Response(HTML, {
        headers: { "Content-Type": "text/html; charset=utf-8", "Cache-Control": "no-cache" },
      });
    }

    if (url.pathname.startsWith("/api/")) {
      try {
        await ensureDatabase(env);
        return await handleApi(request, env, url);
      } catch (err) {
        console.error(err);
        return json({ error: "server error" }, 500);
      }
    }

    return json({ error: "not found" }, 404);
  },
};
```
