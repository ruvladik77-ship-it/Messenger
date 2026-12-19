# Messenger (KaM)

Мессенджер на Cloudflare Workers + D1.

- Страница приложения: `/`
- API: `/api/chats`, `/api/chats/:id/messages`

## Настройка

1. Создай базу D1 `kam` (Storage & Databases → D1).
2. В `wrangler.toml` укажи её `database_id`.
3. В Settings → Builds задай:
   - Build command: `awk '/^```javascript/{f=1;next} /^```$/{f=0} f' README.md > worker.mjs`
   - Deploy command: `npx wrangler deploy`

Таблицы и стартовые чаты создаются автоматически при первом запросе.

## Код Worker

Этот блок извлекается в `worker.mjs` при сборке. Не добавляй других блоков ```javascript в этот файл.

```javascript
// KaM — one-file Cloudflare Worker: serves the web app at "/" and the API at "/api/*".
// Storage: Cloudflare D1 (binding "DB"). Tables and default chats are created automatically.

const HTML = `<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>KaM</title>
<style>
  :root {
    --blue: #3390ec;
    --blue-soft: #e7f2fd;
    --green: #4fae4e;
    --muted: #8e8e93;
    --bg: #ffffff;
    --bg-alt: #f4f4f5;
    --border: #e6e6e6;
    --bubble-out: #effdde;
    --badge-gray: #c4c9cc;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html, body { height: 100%; }
  body {
    font-family: -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
    background: #dfe5ea;
    color: #000;
    display: flex;
    justify-content: center;
  }
  button { font: inherit; background: none; border: none; color: inherit; cursor: pointer; }
  input { font: inherit; }
  .app {
    position: relative;
    width: 100%;
    max-width: 440px;
    height: 100%;
    background: var(--bg);
    overflow: hidden;
    display: flex;
    flex-direction: column;
  }
  @media (min-width: 441px) {
    body { align-items: center; padding: 20px 0; }
    .app { height: 860px; border-radius: 28px; box-shadow: 0 10px 40px rgba(0,0,0,.15); }
  }

  .topbar { display: flex; align-items: center; gap: 12px; padding: 14px 14px 8px; }
  .logo {
    width: 44px; height: 44px; border-radius: 50%;
    background: linear-gradient(135deg, #3390ec, #5eb5f7);
    color: #fff; font-weight: 700; font-size: 16px;
    display: flex; align-items: center; justify-content: center; flex-shrink: 0;
  }
  .title { font-size: 22px; font-weight: 600; color: var(--blue); flex: 1; }
  .icon-btn {
    width: 40px; height: 40px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center; color: #222;
  }
  .icon-btn:hover { background: var(--bg-alt); }
  .icon-btn svg { width: 22px; height: 22px; stroke: currentColor; fill: none; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }

  .tabs { margin: 6px 12px 10px; background: var(--bg-alt); border-radius: 999px; display: flex; padding: 4px; }
  .tab {
    flex: 1; padding: 9px 8px; border-radius: 999px;
    font-size: 15px; font-weight: 500; color: #555;
    display: flex; align-items: center; justify-content: center; gap: 6px;
  }
  .tab.active { background: var(--blue-soft); color: var(--blue); }
  .count { background: #c9ccd0; color: #fff; font-size: 12px; padding: 1px 7px; border-radius: 999px; }
  .tab.active .count { background: var(--blue); }

  .status { text-align: center; font-size: 13px; color: #d9534f; min-height: 0; padding: 0 12px; }
  .status:empty { display: none; }

  .search-bar { margin: 0 12px 8px; display: none; }
  .search-bar.open { display: block; }
  .search-bar input {
    width: 100%; border: none; outline: none;
    padding: 10px 14px; border-radius: 22px;
    background: var(--bg-alt); font-size: 15px;
  }

  .view { flex: 1; overflow-y: auto; display: none; padding-bottom: 96px; }
  .view.active { display: block; }

  .chat { display: flex; align-items: center; gap: 12px; padding: 9px 14px; cursor: pointer; }
  .chat:hover, .chat:active { background: var(--bg-alt); }
  .avatar {
    width: 56px; height: 56px; border-radius: 50%; flex-shrink: 0;
    display: flex; align-items: center; justify-content: center;
    color: #fff; font-weight: 600; font-size: 22px; overflow: hidden;
  }
  .chat-body { flex: 1; min-width: 0; }
  .chat-row1, .chat-row2 { display: flex; align-items: center; gap: 6px; }
  .chat-name {
    font-size: 16px; font-weight: 600;
    white-space: nowrap; overflow: hidden; text-overflow: ellipsis; flex: 1; min-width: 0;
  }
  .meta { font-size: 13px; color: var(--muted); white-space: nowrap; }
  .last {
    font-size: 14px; color: var(--muted);
    white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
    flex: 1; min-width: 0; margin-top: 3px;
  }
  .empty { text-align: center; color: var(--muted); padding: 40px 20px; font-size: 14px; }

  .list-section { padding: 6px 0; }
  .row { display: flex; align-items: center; gap: 14px; padding: 12px 16px; cursor: pointer; }
  .row:hover, .row:active { background: var(--bg-alt); }
  .row-icon {
    width: 36px; height: 36px; border-radius: 50%;
    background: var(--blue-soft); color: var(--blue);
    display: flex; align-items: center; justify-content: center; flex-shrink: 0;
  }
  .row-icon svg { width: 20px; height: 20px; stroke: currentColor; fill: none; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
  .row-text { font-size: 16px; flex: 1; }
  .divider { height: 8px; background: var(--bg-alt); }
  .profile-head { text-align: center; padding: 28px 16px 18px; }
  .profile-head .avatar { margin: 0 auto 12px; width: 96px; height: 96px; font-size: 38px; background: linear-gradient(135deg,#3390ec,#5eb5f7); }
  .profile-head h2 { font-size: 20px; font-weight: 600; }
  .profile-head p { color: var(--muted); font-size: 14px; margin-top: 4px; }

  .bottom-nav {
    position: absolute; left: 12px; right: 12px; bottom: 12px; height: 68px;
    background: #fff; border-radius: 34px; box-shadow: 0 4px 18px rgba(0,0,0,.12);
    display: flex; align-items: center; justify-content: space-around; padding: 0 6px; z-index: 5;
  }
  .nav-item {
    display: flex; flex-direction: column; align-items: center; gap: 3px;
    font-size: 13px; color: #222; padding: 6px 10px; border-radius: 24px; min-width: 88px;
  }
  .nav-item svg { width: 24px; height: 24px; stroke: currentColor; fill: none; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
  .nav-item.active { color: var(--blue); background: var(--blue-soft); }
  .nav-avatar { width: 24px; height: 24px; border-radius: 50%; background: linear-gradient(135deg, #ff7a59, #ffb36b); }

  .chat-screen {
    position: absolute; inset: 0; background: #dbe8d4;
    display: none; flex-direction: column; z-index: 10;
  }
  .chat-screen.open { display: flex; }
  .chat-top {
    display: flex; align-items: center; gap: 10px; padding: 10px 12px;
    background: #fff; border-bottom: 1px solid var(--border);
  }
  .chat-top .avatar { width: 40px; height: 40px; font-size: 16px; }
  .chat-top .info { flex: 1; min-width: 0; }
  .chat-top .info b { display: block; font-size: 16px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .chat-top .info span { font-size: 13px; color: var(--muted); }
  .messages { flex: 1; overflow-y: auto; padding: 14px 12px; display: flex; flex-direction: column; gap: 8px; }
  .msg {
    max-width: 78%; padding: 8px 12px; border-radius: 14px;
    background: #fff; font-size: 15px; line-height: 1.35;
    word-wrap: break-word; box-shadow: 0 1px 1px rgba(0,0,0,.06);
  }
  .msg.out { align-self: flex-end; background: var(--bubble-out); border-bottom-right-radius: 4px; }
  .msg.in { align-self: flex-start; border-bottom-left-radius: 4px; }
  .msg .author { display: block; font-size: 13px; font-weight: 600; color: var(--blue); margin-bottom: 2px; }
  .msg .time { display: block; text-align: right; font-size: 11px; color: var(--muted); margin-top: 3px; }
  .composer { display: flex; align-items: center; gap: 6px; padding: 8px 10px; background: #fff; border-top: 1px solid var(--border); }
  .composer input {
    flex: 1; border: none; outline: none; padding: 10px 14px;
    border-radius: 22px; background: var(--bg-alt); font-size: 15px;
  }
  .send-btn {
    width: 44px; height: 44px; border-radius: 50%; background: var(--blue); color: #fff;
    display: flex; align-items: center; justify-content: center; flex-shrink: 0;
  }
  .send-btn svg { width: 20px; height: 20px; stroke: #fff; fill: none; stroke-width: 2.2; stroke-linecap: round; stroke-linejoin: round; }

  :focus-visible { outline: 2px solid var(--blue); outline-offset: 2px; }
</style>
</head>
<body>
<div class="app">

  <div class="topbar">
    <div class="logo">K</div>
    <div class="title">KaM</div>
    <button class="icon-btn" id="searchBtn" aria-label="Поиск">
      <svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="7"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
    </button>
    <button class="icon-btn" id="newChatBtn" aria-label="Новый чат">
      <svg viewBox="0 0 24 24"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
    </button>
  </div>

  <div class="search-bar" id="searchBar">
    <input type="search" id="searchInput" placeholder="Поиск чатов" autocomplete="off">
  </div>

  <section class="view active" id="view-chats">
    <div class="tabs" role="tablist">
      <button class="tab active" data-filter="all" role="tab">Все чаты <span class="count" id="countAll">0</span></button>
      <button class="tab" data-filter="subs" role="tab">Мои подписчики <span class="count" id="countSubs">0</span></button>
    </div>
    <div class="status" id="status"></div>
    <div id="chatList"></div>
  </section>

  <section class="view" id="view-settings">
    <div class="list-section">
      <div class="row"><div class="row-icon"><svg viewBox="0 0 24 24"><path d="M18 8a6 6 0 0 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.7 21a2 2 0 0 1-3.4 0"/></svg></div><div class="row-text">Уведомления</div></div>
      <div class="row"><div class="row-icon"><svg viewBox="0 0 24 24"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg></div><div class="row-text">Конфиденциальность</div></div>
      <div class="row"><div class="row-icon"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M8 14s1.5 2 4 2 4-2 4-2"/></svg></div><div class="row-text">Оформление</div></div>
    </div>
  </section>

  <section class="view" id="view-profile">
    <div class="profile-head">
      <div class="avatar">K</div>
      <h2>KaM User</h2>
      <p>@kam_user</p>
    </div>
    <div class="divider"></div>
    <div class="list-section">
      <div class="row" id="openSaved"><div class="row-icon"><svg viewBox="0 0 24 24"><path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z"/></svg></div><div class="row-text">Избранное</div></div>
    </div>
  </section>

  <nav class="bottom-nav" aria-label="Навигация">
    <button class="nav-item active" data-view="chats">
      <svg viewBox="0 0 24 24"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
      Чаты
    </button>
    <button class="nav-item" data-view="settings">
      <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M12 2v3M12 19v3M4.2 4.2l2.1 2.1M17.7 17.7l2.1 2.1M2 12h3M19 12h3M4.2 19.8l2.1-2.1M17.7 6.3l2.1-2.1"/></svg>
      Настройки
    </button>
    <button class="nav-item" data-view="profile">
      <div class="nav-avatar"></div>
      Профиль
    </button>
  </nav>

  <div class="chat-screen" id="chatScreen" role="dialog" aria-modal="true">
    <div class="chat-top">
      <button class="icon-btn" id="backBtn" aria-label="Назад">
        <svg viewBox="0 0 24 24"><line x1="19" y1="12" x2="5" y2="12"/><polyline points="12 19 5 12 12 5"/></svg>
      </button>
      <div class="avatar" id="chatAvatar"></div>
      <div class="info">
        <b id="chatTitle"></b>
        <span id="chatSub"></span>
      </div>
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

  const API_URL = "/api";
  const LIST_REFRESH_MS = 5000;
  const MESSAGE_REFRESH_MS = 2000;
  const AUTHOR = "Вы";

  let chats = [];
  let currentChatId = null;
  let currentFilter = "all";
  let knownMessageCount = -1;
  let msgTimer = null;

  const $ = (sel) => document.querySelector(sel);
  const el = (tag, cls, text) => {
    const n = document.createElement(tag);
    if (cls) n.className = cls;
    if (text !== undefined) n.textContent = text;
    return n;
  };

  function formatTime(ts) {
    if (!ts) return "";
    const d = new Date(ts);
    return String(d.getHours()).padStart(2, "0") + ":" + String(d.getMinutes()).padStart(2, "0");
  }

  function setStatus(text) { $("#status").textContent = text; }

  async function api(path, options = {}) {
    const res = await fetch(API_URL + path, {
      ...options,
      headers: { "Content-Type": "application/json" },
    });
    if (!res.ok) throw new Error("HTTP " + res.status);
    return res.json();
  }

  function makeAvatar(chat) {
    const a = el("div", "avatar", chat.initial || "?");
    a.style.background = chat.color || "#65aadd";
    return a;
  }

  async function loadChats() {
    try {
      chats = await api("/chats");
      setStatus("");
      renderChats();
    } catch (e) {
      setStatus("Нет связи с сервером");
    }
  }

  function renderChats() {
    const list = $("#chatList");
    const query = $("#searchInput").value.trim().toLowerCase();
    list.innerHTML = "";

    $("#countAll").textContent = chats.length;
    $("#countSubs").textContent = chats.filter(c => c.sub).length;

    const items = chats.filter(c =>
      (currentFilter === "all" || c.sub) &&
      (!query || c.name.toLowerCase().includes(query))
    );

    if (items.length === 0) {
      list.appendChild(el("div", "empty", chats.length ? "Ничего не найдено" : "Здесь пока пусто"));
      return;
    }

    items.forEach(chat => {
      const row = el("div", "chat");
      row.tabIndex = 0;
      row.setAttribute("role", "button");
      row.appendChild(makeAvatar(chat));

      const body = el("div", "chat-body");
      const r1 = el("div", "chat-row1");
      r1.appendChild(el("div", "chat-name", chat.name));
      r1.appendChild(el("span", "meta", formatTime(chat.last_at)));
      body.appendChild(r1);

      const r2 = el("div", "chat-row2");
      r2.appendChild(el("div", "last", chat.last || "Нет сообщений"));
      body.appendChild(r2);

      row.appendChild(body);
      row.addEventListener("click", () => openChat(chat.id));
      row.addEventListener("keydown", (e) => { if (e.key === "Enter") openChat(chat.id); });
      list.appendChild(row);
    });
  }

  function openChat(id) {
    const chat = chats.find(c => c.id === id);
    if (!chat) return;
    currentChatId = id;
    knownMessageCount = -1;

    const avatar = $("#chatAvatar");
    avatar.textContent = chat.initial || "?";
    avatar.style.background = chat.color || "#65aadd";
    $("#chatTitle").textContent = chat.name;
    $("#chatSub").textContent = chat.sub
      ? (chat.subs ? chat.subs + " подписчиков" : "канал")
      : "чат";

    $("#messages").innerHTML = "";
    $("#chatScreen").classList.add("open");
    loadMessages();
    clearInterval(msgTimer);
    msgTimer = setInterval(loadMessages, MESSAGE_REFRESH_MS);
  }

  function closeChat() {
    $("#chatScreen").classList.remove("open");
    currentChatId = null;
    clearInterval(msgTimer);
    loadChats();
  }

  async function loadMessages() {
    const chatId = currentChatId;
    if (!chatId) return;
    try {
      const msgs = await api("/chats/" + encodeURIComponent(chatId) + "/messages");
      if (chatId !== currentChatId) return;
      if (msgs.length === knownMessageCount) return;
      knownMessageCount = msgs.length;
      renderMessages(msgs);
      setStatus("");
    } catch (e) {
      setStatus("Нет связи с сервером");
    }
  }

  function renderMessages(msgs) {
    const box = $("#messages");
    const nearBottom = box.scrollHeight - box.scrollTop - box.clientHeight < 80;
    box.innerHTML = "";
    if (msgs.length === 0) {
      box.appendChild(el("div", "empty", "Напишите первое сообщение"));
      return;
    }
    msgs.forEach(m => {
      const isOut = m.author === AUTHOR;
      const bubble = el("div", "msg " + (isOut ? "out" : "in"));
      if (!isOut) bubble.appendChild(el("span", "author", m.author));
      bubble.appendChild(document.createTextNode(m.text));
      bubble.appendChild(el("span", "time", formatTime(m.created_at)));
      box.appendChild(bubble);
    });
    if (nearBottom) box.scrollTop = box.scrollHeight;
  }

  $("#backBtn").addEventListener("click", closeChat);

  $("#composer").addEventListener("submit", async (e) => {
    e.preventDefault();
    const input = $("#msgInput");
    const text = input.value.trim();
    if (!text || !currentChatId) return;
    input.value = "";
    try {
      await api("/chats/" + encodeURIComponent(currentChatId) + "/messages", {
        method: "POST",
        body: JSON.stringify({ text, author: AUTHOR }),
      });
      knownMessageCount = -1;
      await loadMessages();
    } catch (err) {
      input.value = text;
      setStatus("Не удалось отправить. Проверь связь.");
    }
  });

  $("#newChatBtn").addEventListener("click", async () => {
    const name = prompt("Название нового чата:");
    if (!name || !name.trim()) return;
    try {
      await api("/chats", { method: "POST", body: JSON.stringify({ name: name.trim() }) });
      await loadChats();
    } catch (e) {
      setStatus("Не удалось создать чат");
    }
  });

  document.querySelectorAll(".tab").forEach(tab => {
    tab.addEventListener("click", () => {
      document.querySelectorAll(".tab").forEach(t => t.classList.remove("active"));
      tab.classList.add("active");
      currentFilter = tab.dataset.filter;
      renderChats();
    });
  });

  function showView(name) {
    document.querySelectorAll(".view").forEach(v => v.classList.remove("active"));
    document.querySelectorAll(".nav-item").forEach(n => n.classList.remove("active"));
    const view = $("#view-" + name);
    if (view) view.classList.add("active");
    const btn = document.querySelector('.nav-item[data-view="' + name + '"]');
    if (btn) btn.classList.add("active");
    $("#searchBar").classList.remove("open");
  }

  document.querySelectorAll(".nav-item").forEach(btn => {
    btn.addEventListener("click", () => showView(btn.dataset.view));
  });

  $("#openSaved").addEventListener("click", () => openChat("saved"));

  $("#searchBtn").addEventListener("click", () => {
    const bar = $("#searchBar");
    bar.classList.toggle("open");
    if (bar.classList.contains("open")) $("#searchInput").focus();
    else { $("#searchInput").value = ""; renderChats(); }
  });

  $("#searchInput").addEventListener("input", renderChats);

  loadChats();
  setInterval(() => { if (!currentChatId) loadChats(); }, LIST_REFRESH_MS);
})();
</script>
</body>
</html>`;

// ---------- Database setup (runs once per Worker instance) ----------

const SETUP_SQL = [
  `CREATE TABLE IF NOT EXISTS chats (
     id      TEXT PRIMARY KEY,
     name    TEXT NOT NULL,
     initial TEXT NOT NULL,
     color   TEXT NOT NULL DEFAULT '#65aadd',
     is_sub  INTEGER NOT NULL DEFAULT 0,
     subs    INTEGER NOT NULL DEFAULT 0
   )`,
  `CREATE TABLE IF NOT EXISTS messages (
     id         TEXT PRIMARY KEY,
     chat_id    TEXT NOT NULL REFERENCES chats(id),
     author     TEXT NOT NULL,
     text       TEXT NOT NULL,
     created_at INTEGER NOT NULL
   )`,
  `CREATE INDEX IF NOT EXISTS idx_messages_chat_time ON messages(chat_id, created_at)`,
  `INSERT OR IGNORE INTO chats (id, name, initial, color, is_sub, subs) VALUES ('saved', 'Избранное', '★', '#3390ec', 0, 0)`,
  `INSERT OR IGNORE INTO chats (id, name, initial, color, is_sub, subs) VALUES ('rec-room', 'Rec room rework', 'R', '#e17076', 1, 0)`,
  `INSERT OR IGNORE INTO chats (id, name, initial, color, is_sub, subs) VALUES ('gilla', 'Чат Gilla Rework', 'Г', '#65aadd', 1, 512)`,
  `INSERT OR IGNORE INTO chats (id, name, initial, color, is_sub, subs) VALUES ('gtshery', 'gtшеры', 'G', '#7bc862', 0, 0)`,
  `INSERT OR IGNORE INTO chats (id, name, initial, color, is_sub, subs) VALUES ('fun-monkes', 'Fun monkes | Фан гт группа', 'F', '#6ec9cb', 1, 923)`,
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
  "Access-Control-Allow-Headers": "Content-Type",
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

// ---------- API ----------

async function handleApi(request, env, url) {
  const parts = url.pathname.split("/").filter(Boolean); // ["api", "chats", id?, "messages"?]
  if (parts[0] !== "api" || parts[1] !== "chats") return json({ error: "not found" }, 404);

  // /api/chats
  if (parts.length === 2) {
    if (request.method === "GET") {
      const { results } = await env.DB.prepare(
        `SELECT c.id, c.name, c.initial, c.color, c.is_sub, c.subs,
                (SELECT text FROM messages m WHERE m.chat_id = c.id
                   ORDER BY m.created_at DESC LIMIT 1) AS last,
                (SELECT created_at FROM messages m WHERE m.chat_id = c.id
                   ORDER BY m.created_at DESC LIMIT 1) AS last_at
           FROM chats c
          ORDER BY last_at DESC NULLS LAST, c.name`
      ).all();
      return json(results.map((r) => ({ ...r, sub: !!r.is_sub, is_sub: undefined })));
    }

    if (request.method === "POST") {
      const body = await readJson(request);
      const name = String(body?.name ?? "").trim().slice(0, 64);
      if (!name) return json({ error: "name is required" }, 400);
      const id = crypto.randomUUID();
      const initial = name[0].toUpperCase();
      const color = "#65aadd";
      await env.DB.prepare(
        "INSERT INTO chats (id, name, initial, color, is_sub, subs) VALUES (?, ?, ?, ?, 0, 0)"
      ).bind(id, name, initial, color).run();
      return json({ id, name, initial, color }, 201);
    }

    return json({ error: "method not allowed" }, 405);
  }

  // /api/chats/:id/messages
  if (parts.length === 4 && parts[3] === "messages") {
    const chatId = parts[2];

    const chat = await env.DB.prepare("SELECT id FROM chats WHERE id = ?").bind(chatId).first();
    if (!chat) return json({ error: "chat not found" }, 404);

    if (request.method === "GET") {
      const { results } = await env.DB.prepare(
        `SELECT id, author, text, created_at FROM (
           SELECT id, author, text, created_at FROM messages
            WHERE chat_id = ? ORDER BY created_at DESC LIMIT 100
         ) ORDER BY created_at ASC`
      ).bind(chatId).all();
      return json(results);
    }

    if (request.method === "POST") {
      const body = await readJson(request);
      const text = String(body?.text ?? "").trim().slice(0, 4000);
      const author = String(body?.author ?? "Вы").trim().slice(0, 40) || "Вы";
      if (!text) return json({ error: "text is required" }, 400);

      const msg = { id: crypto.randomUUID(), author, text, created_at: Date.now() };
      await env.DB.prepare(
        "INSERT INTO messages (id, chat_id, author, text, created_at) VALUES (?, ?, ?, ?, ?)"
      ).bind(msg.id, chatId, msg.author, msg.text, msg.created_at).run();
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

## wrangler.toml

Этот файл лежит отдельно в корне репозитория:

```toml
name = "messenger"
main = "worker.mjs"
compatibility_date = "2024-09-01"

[[d1_databases]]
binding = "DB"
database_name = "kam"
database_id = "2a0b:4141:1820:20a::2"
```
