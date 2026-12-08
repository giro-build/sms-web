```html
<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#111827">
  <title>Personal P2P Phone</title>
  <style>
    :root {
      color-scheme: dark;
      --bg: #0b1020;
      --panel: #151d31;
      --panel2: #1d2840;
      --text: #edf2ff;
      --muted: #9eabc5;
      --border: #2e3b58;
      --accent: #55c2ff;
      --accent-text: #07111b;
      --danger: #ff657a;
      --good: #4cd6a0;
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
    }
    * { box-sizing: border-box; }
    body { margin: 0; min-height: 100vh; background: var(--bg); color: var(--text); }
    button, input, textarea, select { font: inherit; }
    button {
      border: 1px solid var(--border); border-radius: 10px; padding: 9px 12px;
      color: var(--text); background: var(--panel2); cursor: pointer;
    }
    button:hover { filter: brightness(1.13); }
    button:disabled { opacity: .48; cursor: not-allowed; }
    input, textarea, select {
      width: 100%; padding: 10px; border-radius: 9px; color: var(--text);
      background: var(--bg); border: 1px solid var(--border);
    }
    textarea { min-height: 64px; resize: vertical; }
    label { display: block; color: var(--muted); font-size: .88rem; margin: 10px 0 5px; }
    .app-header {
      min-height: 62px; display: flex; align-items: center; justify-content: space-between;
      gap: 12px; padding: 10px 18px; border-bottom: 1px solid var(--border); background: var(--panel);
    }
    .brand { font-weight: 750; font-size: 1.08rem; }
    .identity { display: flex; gap: 8px; align-items: center; color: var(--muted); min-width: 0; }
    #myPath { color: var(--text); font-weight: 650; overflow-wrap: anywhere; }
    .status { font-size: .82rem; display: inline-flex; gap: 6px; align-items: center; }
    .dot { width: 9px; height: 9px; background: var(--muted); border-radius: 100%; }
    .dot.online { background: var(--good); box-shadow: 0 0 9px var(--good); }
    .layout { display: grid; grid-template-columns: 390px minmax(0, 1fr); min-height: calc(100vh - 62px); }
    aside { border-right: 1px solid var(--border); padding: 14px; display: flex; flex-direction: column; gap: 12px; min-width: 0; }
    .panel { background: var(--panel); border: 1px solid var(--border); border-radius: 14px; padding: 13px; min-width: 0; }
    .panel h2, .panel h3 { margin: 0 0 10px; font-size: 1rem; }
    .row { display: flex; align-items: center; gap: 8px; }
    .row > * { min-width: 0; }
    .grow { flex: 1; }
    .small { font-size: .84rem; color: var(--muted); }
    .accent { background: var(--accent); color: var(--accent-text); border-color: transparent; font-weight: 700; }
    .danger { color: #fff; background: #7d2637; border-color: #9f3549; }
    .mode-buttons { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; margin-top: 8px; }
    .mode-buttons button { padding: 8px 4px; font-size: .86rem; }
    #contactsList { display: flex; flex-direction: column; gap: 8px; max-height: 240px; overflow: auto; }
    .contact { border: 1px solid var(--border); border-radius: 10px; padding: 9px; }
    .contact-name { font-weight: 650; }
    .contact-path { font-size: .82rem; color: var(--muted); overflow-wrap: anywhere; }
    .contact-actions { display: flex; flex-wrap: wrap; gap: 5px; margin-top: 7px; }
    .contact-actions button { padding: 5px 7px; font-size: .8rem; }
    .chat-panel { display: flex; flex-direction: column; flex: 1; min-height: 280px; }
    #chatTitle { overflow-wrap: anywhere; }
    #messages {
      display: flex; flex-direction: column; gap: 7px; overflow: auto; flex: 1;
      min-height: 120px; max-height: 35vh; padding: 4px;
    }
    .message { max-width: 95%; align-self: flex-start; background: var(--panel2); border-radius: 10px; padding: 8px 9px; overflow-wrap: anywhere; }
    .message.mine { align-self: flex-end; background: color-mix(in srgb, var(--accent) 23%, var(--panel2)); }
    .message-meta { color: var(--muted); font-size: .73rem; margin-bottom: 3px; }
    .message-body a { color: var(--accent); }
    .message-tools { display: flex; justify-content: flex-end; margin-top: 4px; }
    .message-tools button { padding: 1px 6px; font-size: .77rem; }
    .file-preview { display: block; max-width: min(230px, 100%); max-height: 180px; margin: 6px 0; border-radius: 8px; }
    .chat-compose { display: flex; gap: 7px; margin-top: 8px; }
    .chat-compose input { min-width: 0; }
    .stage { display: flex; flex-direction: column; gap: 12px; padding: 14px; min-width: 0; }
    .stage-screen {
      position: relative; flex: 1; min-height: 360px; border-radius: 16px; overflow: hidden;
      background: radial-gradient(ellipse at center, #202a42 0%, #090d18 72%);
      border: 1px solid var(--border); display: grid; place-items: center;
    }
    #remoteVideo { width: 100%; height: 100%; max-height: calc(100vh - 190px); object-fit: contain; }
    #localVideo {
      position: absolute; right: 14px; bottom: 14px; width: 180px; height: 125px;
      object-fit: cover; background: #05070b; border: 2px solid var(--accent);
      border-radius: 12px; cursor: pointer; z-index: 2;
    }
    #localVideo.large { width: 280px; height: 200px; }
    #stageMessage { position: absolute; text-align: center; color: var(--muted); padding: 20px; }
    .call-label { color: var(--text); font-size: 1.2rem; font-weight: 700; margin-bottom: 5px; }
    .controls { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; }
    .controls button { min-width: 48px; }
    .volume { display: flex; align-items: center; gap: 8px; color: var(--muted); }
    .volume input { width: 115px; padding: 0; }
    dialog {
      width: min(520px, calc(100% - 24px)); max-height: 90vh; overflow: auto;
      color: var(--text); background: var(--panel); border: 1px solid var(--border);
      border-radius: 16px; padding: 20px;
    }
    dialog::backdrop { background: rgba(0,0,0,.72); }
    .dialog-actions { display: flex; flex-wrap: wrap; gap: 8px; justify-content: flex-end; margin-top: 16px; }
    .setting-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 0 12px; }
    .check-row { display: flex; align-items: center; gap: 8px; margin-top: 12px; color: var(--text); }
    .check-row input { width: auto; }
    #toast {
      position: fixed; bottom: 16px; left: 50%; transform: translateX(-50%);
      padding: 10px 15px; background: #263650; border: 1px solid var(--border);
      border-radius: 10px; opacity: 0; pointer-events: none; transition: opacity .2s; z-index: 20;
    }
    #toast.show { opacity: 1; }
    @media (max-width: 820px) {
      .layout { grid-template-columns: 1fr; }
      aside { border-right: 0; border-bottom: 1px solid var(--border); }
      .stage { min-height: 55vh; }
      .stage-screen { min-height: 42vh; }
      #remoteVideo { max-height: 60vh; }
      #messages { max-height: 34vh; }
    }
    @media (max-width: 520px) {
      .app-header { padding: 9px 11px; }
      .brand { font-size: .95rem; }
      .identity { font-size: .82rem; }
      .stage, aside { padding: 10px; }
      .setting-grid { grid-template-columns: 1fr; }
      #localVideo { width: 120px; height: 90px; right: 8px; bottom: 8px; }
      #localVideo.large { width: 190px; height: 145px; }
    }

    /* Themes */
    body[data-theme="light"] {
      color-scheme: light; --bg: #f2f5fa; --panel: #fff; --panel2: #e7edf5;
      --text: #192338; --muted: #5e6b80; --border: #cbd4e1; --accent-text: #fff;
    }
    body[data-theme="cyber"] {
      --bg: #050b18; --panel: #0c1930; --panel2: #102443; --text: #e4fbff;
      --muted: #8ab8ca; --border: #1d5571; --accent: #00e5ff; --accent-text: #001216;
    }
    body[data-theme="retro"] {
      --bg: #18251b; --panel: #27392b; --panel2: #354b37; --text: #e2e8c8;
      --muted: #aab895; --border: #526449; --accent: #b6d77b; --accent-text: #1b2616;
    }
    body[data-theme="light"] .stage-screen { background: radial-gradient(ellipse, #dce5f0, #9eacbf); }
  </style>
</head>
<body>
  <header class="app-header">
    <div class="brand">☎ Personal P2P Phone</div>
    <div class="identity">
      <span class="status"><i id="statusDot" class="dot"></i><span id="statusText">接続準備中</span></span>
      <span>あなたのパス:</span>
      <strong id="myPath">未設定</strong>
      <button id="copyPath" title="パスをコピー">📋</button>
    </div>
    <button id="openSettings" title="設定">⚙️</button>
  </header>

  <main class="layout">
    <aside>
      <section class="panel">
        <h2>発信</h2>
        <label for="dialPath">相手のパス</label>
        <div class="row">
          <input id="dialPath" class="grow" autocomplete="off" placeholder="電話番号・パスを入力">
          <button id="addContactQuick" title="電話帳に追加">＋</button>
        </div>
        <div class="mode-buttons">
          <button data-dial="audio">📞 音声</button>
          <button data-dial="video">📹 ビデオ</button>
          <button data-dial="chat">💬 チャット</button>
        </div>
        <div class="small" id="connectionHint" style="margin-top:8px">PeerJSサーバーへの接続を待っています</div>
      </section>

      <section class="panel">
        <div class="row">
          <h2 class="grow">電話帳</h2>
          <button id="addContact">＋ 追加</button>
        </div>
        <input id="contactSearch" placeholder="名前・パスで検索">
        <div id="contactsList" style="margin-top:9px"></div>
      </section>

      <section class="panel chat-panel" id="chatPanel">
        <div class="row">
          <h2 class="grow" id="chatTitle">チャット</h2>
          <button id="clearChat" title="この相手との履歴を全消去" disabled>🗑 全消去</button>
        </div>
        <div class="small" id="chatHint">電話帳から相手を選ぶか、チャット接続してください。</div>
        <div id="messages" aria-live="polite"></div>
        <div class="chat-compose">
          <input id="chatInput" placeholder="メッセージを入力" disabled>
          <input id="fileInput" type="file" hidden multiple>
          <button id="attachFile" title="ファイルを送信" disabled>📎</button>
          <button id="sendMessage" class="accent" disabled>送信</button>
        </div>
        <div class="small">ファイルは15MB以下。チャット欄へドラッグ＆ドロップでも送信できます。</div>
      </section>
    </aside>

    <section class="stage">
      <div class="stage-screen" id="stageScreen">
        <video id="remoteVideo" autoplay playsinline></video>
        <div id="stageMessage">
          <div class="call-label" id="stageTitle">通話ステージ</div>
          <div id="stageSub">通話・映像・画面共有がここに表示されます</div>
        </div>
        <video id="localVideo" autoplay playsinline muted hidden title="クリックでワイプサイズ切替"></video>
      </div>
      <div class="controls">
        <button id="muteButton" disabled>🎤 ミュート</button>
        <button id="cameraButton" disabled>📷 カメラON</button>
        <button id="shareButton" disabled>🖥️ 画面共有</button>
        <span class="volume">🔊 <input id="volumeSlider" type="range" min="0" max="1" step=".05" value="1" aria-label="相手の音量"></span>
        <button id="fullscreenButton">⛶ 全画面</button>
        <button id="hangupButton" class="danger" disabled>📵 終了</button>
      </div>
    </section>
  </main>

  <dialog id="settingsDialog">
    <h2>⚙️ 設定</h2>
    <form id="settingsForm">
      <div class="setting-grid">
        <div>
          <label for="settingsName">表示名</label>
          <input id="settingsName" maxlength="60" placeholder="表示名">
        </div>
        <div>
          <label for="settingsPath">自分のパス（最大48文字）</label>
          <input id="settingsPath" maxlength="48" placeholder="電話番号・好きな文字列">
        </div>
        <div>
          <label for="themeSelect">カラーテーマ</label>
          <select id="themeSelect">
            <option value="dark">ダーク</option>
            <option value="light">ライト</option>
            <option value="cyber">サイバーブルー</option>
            <option value="retro">レトロ電話風</option>
          </select>
        </div>
        <div>
          <label for="accentColor">アクセントカラー</label>
          <input id="accentColor" type="color" value="#55c2ff">
        </div>
        <div>
          <label for="micSelect">使用マイク</label>
          <select id="micSelect"><option value="">既定のマイク</option></select>
        </div>
        <div>
          <label for="cameraSelect">使用カメラ</label>
          <select id="cameraSelect"><option value="">既定のカメラ</option></select>
        </div>
      </div>
      <label class="check-row"><input id="ringEnabled" type="checkbox"> 着信音を鳴らす</label>
      <label for="ringVolume">着信音量 <span id="ringVolumeText">35%</span></label>
      <input id="ringVolume" type="range" min="0" max="1" step=".05">
      <div class="row" style="margin-top:10px">
        <button type="button" id="testRing">🔔 着信音テスト</button>
      </div>
      <hr style="border-color:var(--border);margin:18px 0">
      <h3>💾 バックアップ</h3>
      <div class="row">
        <button type="button" id="exportData">JSONを書き出す</button>
        <button type="button" id="importDataButton">JSONを読み込む</button>
        <input id="importData" type="file" accept="application/json,.json" hidden>
      </div>
      <div class="small" style="margin-top:8px">連絡先・メモ・チャット履歴・テーマなどを保存します。ファイル本体は履歴に含まれません。</div>
      <div class="dialog-actions">
        <button type="button" id="cancelSettings">キャンセル</button>
        <button type="submit" class="accent">保存</button>
      </div>
    </form>
  </dialog>

  <dialog id="incomingDialog">
    <h2>📲 着信中</h2>
    <p id="incomingInfo"></p>
    <p class="small" id="incomingMemo"></p>
    <div class="dialog-actions">
      <button id="rejectCall" class="danger">❌ 拒否</button>
      <button id="acceptAudio" class="accent">📞 音声で応答</button>
      <button id="acceptVideo" class="accent">📹 ビデオで応答</button>
    </div>
  </dialog>

  <div id="toast" role="status"></div>

  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <script>
    (() => {
      "use strict";

      const STORAGE_KEY = "personal-p2p-phone-v1";
      const PREFIX = "p2p-phone-v1-";
      const MAX_PATH = 48;
      const MAX_FILE = 15 * 1024 * 1024;
      const CHUNK_SIZE = 32 * 1024;
      const $ = (id) => document.getElementById(id);

      const defaults = {
        profile: { name: "", path: "" },
        contacts: [],
        chats: {},
        settings: { theme: "dark", accent: "#55c2ff", ring: true, ringVolume: 0.35, micId: "", cameraId: "" }
      };

      function readStore() {
        try {
          const value = JSON.parse(localStorage.getItem(STORAGE_KEY) || "null");
          if (!value || typeof value !== "object") return structuredClone(defaults);
          return {
            ...structuredClone(defaults), ...value,
            profile: { ...defaults.profile, ...(value.profile || {}) },
            settings: { ...defaults.settings, ...(value.settings || {}) },
            contacts: Array.isArray(value.contacts) ? value.contacts : [],
            chats: value.chats && typeof value.chats === "object" ? value.chats : {}
          };
        } catch { return structuredClone(defaults); }
      }
      let store = readStore();
      let peer = null;
      let activeCall = null;
      let activeData = null;
      let currentPath = "";
      let pendingCall = null;
      let callStream = null;
      let dummyStream = null;
      let cameraStream = null;
      let screenStream = null;
      let cameraEnabled = false;
      let sharingScreen = false;
      let ringTimer = null;
      let ringAudio = null;
      const dataConnections = new Map();
      const transfers = new Map();
      const runtimeUrls = new Map();

      function persist() {
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(store)); }
        catch { toast("保存容量が不足しています。不要なチャット履歴を削除してください。"); }
      }
      function toast(message) {
        const el = $("toast"); el.textContent = message; el.classList.add("show");
        clearTimeout(toast.timer); toast.timer = setTimeout(() => el.classList.remove("show"), 2600);
      }
      function randomPath() {
        return "phone-" + Math.random().toString(36).slice(2, 8);
      }
      function normalizePath(path) { return String(path || "").trim(); }
      function peerIdFor(path) {
        const bytes = new TextEncoder().encode(normalizePath(path));
        let hex = "";
        for (const byte of bytes) hex += byte.toString(16).padStart(2, "0");
        return PREFIX + hex;
      }
      function applySettings() {
        document.body.dataset.theme = store.settings.theme || "dark";
        document.documentElement.style.setProperty("--accent", store.settings.accent || "#55c2ff");
        $("myPath").textContent = store.profile.path || "未設定";
      }
      function setOnline(online, text) {
        $("statusDot").classList.toggle("online", online);
        $("statusText").textContent = text;
      }
      function contactFor(path) {
        return store.contacts.find(c => c.path === path);
      }
      function upsertContact(path, name, memo, connected) {
        path = normalizePath(path);
        if (!path) return;
        let item = contactFor(path);
        if (!item) {
          item = { path, name: name || path, memo: memo || "", lastConnected: 0 };
          store.contacts.unshift(item);
        } else {
          if (name && (!item.name || item.name === item.path)) item.name = name;
          if (memo && !item.memo) item.memo = memo;
        }
        if (connected) item.lastConnected = Date.now();
        persist(); renderContacts();
      }
      function friendlyName(path) {
        const contact = contactFor(path);
        return (contact && contact.name) || path || "相手";
      }
      function safeDate(time) {
        if (!time) return "";
        try { return new Date(time).toLocaleString(); } catch { return ""; }
      }

      function renderContacts() {
        const root = $("contactsList"); root.replaceChildren();
        const query = $("contactSearch").value.trim().toLocaleLowerCase();
        const list = store.contacts.filter(c =>
          `${c.name || ""} ${c.path || ""} ${c.memo || ""}`.toLocaleLowerCase().includes(query)
        ).sort((a, b) => (b.lastConnected || 0) - (a.lastConnected || 0));
        if (!list.length) {
          const empty = document.createElement("div"); empty.className = "small";
          empty.textContent = query ? "該当する連絡先がありません。" : "連絡先はまだありません。";
          root.append(empty); return;
        }
        for (const contact of list) {
          const card = document.createElement("article"); card.className = "contact";
          const title = document.createElement("div"); title.className = "contact-name";
          title.textContent = contact.name || contact.path;
          const path = document.createElement("div"); path.className = "contact-path"; path.textContent = contact.path;
          card.append(title, path);
          if (contact.memo) {
            const memo = document.createElement("div"); memo.className = "small"; memo.textContent = contact.memo; card.append(memo);
          }
          if (contact.lastConnected) {
            const last = document.createElement("div"); last.className = "small";
            last.textContent = "最終接続: " + safeDate(contact.lastConnected); card.append(last);
          }
          const actions = document.createElement("div"); actions.className = "contact-actions";
          const addAction = (text, fn) => { const b = document.createElement("button"); b.textContent = text; b.addEventListener("click", fn); actions.append(b); };
          addAction("📞", () => dial(contact.path, "audio"));
          addAction("📹", () => dial(contact.path, "video"));
          addAction("💬", () => dial(contact.path, "chat"));
          addAction("✏️ 編集", () => editContact(contact));
          addAction("🗑", () => {
            if (!confirm(`${contact.name || contact.path} を電話帳から削除しますか？`)) return;
            store.contacts = store.contacts.filter(c => c.path !== contact.path);
            persist(); renderContacts();
          });
          card.append(actions); root.append(card);
        }
      }
      function editContact(contact) {
        const name = prompt("表示名", contact.name || contact.path);
        if (name === null) return;
        const memo = prompt("メモ", contact.memo || "");
        if (memo === null) return;
        contact.name = name.trim() || contact.path;
        contact.memo = memo.trim();
        persist(); renderContacts();
        if (currentPath === contact.path) renderChat();
      }
      function addContact(path = "") {
        const p = normalizePath(path || prompt("相手のパスを入力してください", ""));
        if (!p) return;
        if (p === store.profile.path) { toast("自分自身のパスは登録できません。"); return; }
        const name = prompt("表示名（省略可）", p);
        if (name === null) return;
        const memo = prompt("メモ（省略可）", "");
        if (memo === null) return;
        upsertContact(p, name.trim() || p, memo.trim(), false);
      }

      function ensureChat(path) {
        if (!Array.isArray(store.chats[path])) store.chats[path] = [];
        return store.chats[path];
      }
      function addMessage(path, message) {
        const messages = ensureChat(path);
        messages.push(message);
        if (messages.length > 500) messages.splice(0, messages.length - 500);
        persist();
        if (currentPath === path) renderChat();
      }
      function linkify(container, text) {
        const regex = /https?:\/\/[^\s<]+/gi;
        let last = 0, match;
        while ((match = regex.exec(text))) {
          if (match.index > last) container.append(document.createTextNode(text.slice(last, match.index)));
          const a = document.createElement("a");
          let url = match[0];
          while (/[.,!?;:)\]}]+$/.test(url)) url = url.slice(0, -1);
          a.href = url; a.textContent = url; a.target = "_blank"; a.rel = "noopener noreferrer";
          container.append(a);
          if (url !== match[0]) container.append(document.createTextNode(match[0].slice(url.length)));
          last = match.index + match[0].length;
        }
        if (last < text.length) container.append(document.createTextNode(text.slice(last)));
      }
      function renderChat() {
        const root = $("messages"); root.replaceChildren();
        const hasPath = !!currentPath;
        $("chatTitle").textContent = hasPath ? "チャット — " + friendlyName(currentPath) : "チャット";
        $("chatHint").textContent = hasPath ? `相手のパス: ${currentPath}` : "電話帳から相手を選ぶか、チャット接続してください。";
        for (const id of ["chatInput", "attachFile", "sendMessage", "clearChat"]) $(id).disabled = !hasPath;
        if (!hasPath) return;
        for (const msg of ensureChat(currentPath)) {
          const box = document.createElement("div");
          box.className = "message" + (msg.from === "me" ? " mine" : "");
          const meta = document.createElement("div"); meta.className = "message-meta";
          meta.textContent = `${msg.from === "me" ? "自分" : friendlyName(currentPath)} · ${safeDate(msg.time)}`;
          box.append(meta);
          if (msg.kind === "file") {
            const label = document.createElement("div");
            label.textContent = `📎 ${msg.name || "ファイル"} (${formatBytes(msg.size || 0)})`;
            box.append(label);
            const url = runtimeUrls.get(msg.id);
            if (url && msg.mime && msg.mime.startsWith("image/")) {
              const img = document.createElement("img"); img.className = "file-preview";
              img.src = url; img.alt = msg.name || "受信画像"; box.append(img);
            }
            if (url) {
              const a = document.createElement("a"); a.href = url; a.download = msg.name || "download";
              a.textContent = "ダウンロード"; box.append(a);
            } else {
              const hint = document.createElement("div"); hint.className = "small";
              hint.textContent = msg.from === "me" ? "送信済み" : "受信ファイルはこのブラウザーの現在のセッションでは利用できません。";
              box.append(hint);
            }
          } else {
            const body = document.createElement("div"); body.className = "message-body";
            linkify(body, String(msg.text || "")); box.append(body);
          }
          const tools = document.createElement("div"); tools.className = "message-tools";
          const remove = document.createElement("button"); remove.textContent = "✕"; remove.title = "このメッセージを削除";
          remove.addEventListener("click", () => {
            store.chats[currentPath] = ensureChat(currentPath).filter(m => m.id !== msg.id);
            const oldUrl = runtimeUrls.get(msg.id);
            if (oldUrl) { URL.revokeObjectURL(oldUrl); runtimeUrls.delete(msg.id); }
            persist(); renderChat();
          });
          tools.append(remove); box.append(tools); root.append(box);
        }
        root.scrollTop = root.scrollHeight;
      }
      function formatBytes(n) {
        return n < 1024 * 1024 ? `${(n / 1024).toFixed(1)} KB` : `${(n / 1024 / 1024).toFixed(1)} MB`;
      }
      function newMessageId() { return `${Date.now()}-${Math.random().toString(36).slice(2)}`; }

      function selectChat(path) {
        currentPath = normalizePath(path);
        renderChat();
      }
      function attachDataConnection(conn) {
        dataConnections.set(conn.peer, conn);
        conn.on("open", () => {
          const remotePath = conn.metadata && conn.metadata.path
            ? String(conn.metadata.path) : pathFromPeerId(conn.peer);
          if (!remotePath) return;
          conn._remotePath = remotePath;
          activeData = conn;
          selectChat(remotePath);
          upsertContact(remotePath, conn.metadata && conn.metadata.name, "", true);
          $("connectionHint").textContent = "データ接続中: " + friendlyName(remotePath);
          toast("チャット接続しました。");
        });
        conn.on("data", data => handleData(conn, data));
        conn.on("close", () => {
          dataConnections.delete(conn.peer);
          if (activeData === conn) {
            activeData = null;
            if (currentPath === conn._remotePath) $("connectionHint").textContent = "データ接続が終了しました。";
          }
        });
        conn.on("error", err => toast("データ接続エラー: " + (err && err.type || "接続失敗")));
      }
      function pathFromPeerId(id) {
        if (!String(id).startsWith(PREFIX)) return "";
        const hex = String(id).slice(PREFIX.length);
        if (!hex || hex.length % 2 || !/^[0-9a-f]+$/i.test(hex)) return "";
        try {
          const bytes = new Uint8Array(hex.match(/.{2}/g).map(x => parseInt(x, 16)));
          return new TextDecoder().decode(bytes);
        } catch { return ""; }
      }
      function sendData(path, payload) {
        const conn = dataConnections.get(peerIdFor(path));
        if (!conn || !conn.open) return false;
        try { conn.send(payload); return true; } catch { return false; }
      }
      function handleData(conn, data) {
        const path = conn._remotePath || pathFromPeerId(conn.peer);
        if (!path || !data || typeof data !== "object") return;
        if (data.type === "chat" && typeof data.text === "string") {
          addMessage(path, { id: data.id || newMessageId(), from: "them", kind: "text", text: data.text.slice(0, 10000), time: Number(data.time) || Date.now() });
          upsertContact(path, conn.metadata && conn.metadata.name, "", true);
        } else if (data.type === "file-start") {
          if (!data.id || !Number.isFinite(data.size) || data.size < 0 || data.size > MAX_FILE) return;
          transfers.set(data.id, {
            path, name: String(data.name || "file").slice(0, 200),
            size: data.size, mime: String(data.mime || "application/octet-stream"),
            chunks: [], received: 0, expected: Math.ceil(data.size / CHUNK_SIZE)
          });
        } else if (data.type === "file-chunk" && transfers.has(data.id) && data.buffer instanceof ArrayBuffer) {
          const t = transfers.get(data.id);
          t.chunks[data.index] = data.buffer;
          t.received += data.buffer.byteLength;
          if (t.received >= t.size) {
            const blob = new Blob(t.chunks, { type: t.mime });
            const msgId = data.id;
            runtimeUrls.set(msgId, URL.createObjectURL(blob));
            addMessage(t.path, { id: msgId, from: "them", kind: "file", name: t.name, size: t.size, mime: t.mime, time: Date.now() });
            transfers.delete(data.id);
            upsertContact(t.path, conn.metadata && conn.metadata.name, "", true);
          }
        }
      }
      function connectData(path) {
        if (!peer || peer.destroyed) { toast("PeerJSに接続できていません。"); return null; }
        const peerId = peerIdFor(path);
        const existing = dataConnections.get(peerId);
        if (existing && existing.open) { activeData = existing; selectChat(path); return existing; }
        const conn = peer.connect(peerId, {
          reliable: true,
          metadata: { path: store.profile.path, name: store.profile.name }
        });
        attachDataConnection(conn);
        return conn;
      }
      function sendChat() {
        const text = $("chatInput").value.trim();
        if (!text || !currentPath) return;
        const conn = dataConnections.get(peerIdFor(currentPath));
        if (!conn || !conn.open) { toast("先に相手へチャット接続してください。"); return; }
        const msg = { id: newMessageId(), from: "me", kind: "text", text, time: Date.now() };
        if (!sendData(currentPath, { type: "chat", id: msg.id, text, time: msg.time })) {
          toast("メッセージを送信できませんでした。"); return;
        }
        addMessage(currentPath, msg); $("chatInput").value = "";
      }
      async function sendFiles(files) {
        if (!currentPath) return;
        const path = currentPath;
        const conn = dataConnections.get(peerIdFor(path));
        if (!conn || !conn.open) { toast("先に相手へチャット接続してください。"); return; }
        for (const file of files) {
          if (file.size > MAX_FILE) { toast(`${file.name}: 15MBを超えるファイルは送信できません。`); continue; }
          const id = newMessageId();
          const msg = { id, from: "me", kind: "file", name: file.name, size: file.size, mime: file.type || "application/octet-stream", time: Date.now() };
          const url = URL.createObjectURL(file); runtimeUrls.set(id, url);
          addMessage(path, msg);
          try {
            conn.send({ type: "file-start", id, name: file.name, size: file.size, mime: file.type || "application/octet-stream" });
            for (let offset = 0, index = 0; offset < file.size; offset += CHUNK_SIZE, index++) {
              const buffer = await file.slice(offset, offset + CHUNK_SIZE).arrayBuffer();
              if (!conn.open) throw new Error("接続が終了しました");
              conn.send({ type: "file-chunk", id, index, buffer });
              await new Promise(resolve => setTimeout(resolve, 8));
            }
            toast(`送信しました: ${file.name}`);
          } catch (error) { toast(`ファイル送信に失敗しました: ${error.message}`); }
        }
      }

      function makeDummyVideoStream() {
        if (dummyStream) return dummyStream;
        const canvas = document.createElement("canvas");
        canvas.width = 16; canvas.height = 16;
        const ctx = canvas.getContext("2d"); ctx.fillStyle = "#000"; ctx.fillRect(0, 0, 16, 16);
        if (canvas.captureStream) dummyStream = canvas.captureStream(1);
        else dummyStream = new MediaStream();
        return dummyStream;
      }
      async function makeCallStream() {
        if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) throw new Error("このブラウザーではマイクを利用できません。");
        const audio = { echoCancellation: true, noiseSuppression: true };
        if (store.settings.micId) audio.deviceId = { exact: store.settings.micId };
        const mic = await navigator.mediaDevices.getUserMedia({ audio, video: false });
        const stream = new MediaStream();
        mic.getAudioTracks().forEach(t => stream.addTrack(t));
        makeDummyVideoStream().getVideoTracks().forEach(t => stream.addTrack(t));
        callStream = stream;
        return stream;
      }
      async function dial(path, mode) {
        path = normalizePath(path || $("dialPath").value);
        if (!path) { toast("相手のパスを入力してください。"); return; }
        if (path === store.profile.path) { toast("自分自身には発信できません。"); return; }
        if (!peer || peer.destroyed) { toast("PeerJSに接続できていません。"); return; }
        $("dialPath").value = path;
        selectChat(path);
        if (mode === "chat") {
          connectData(path);
          return;
        }
        try {
          const stream = await makeCallStream();
          const call = peer.call(peerIdFor(path), stream, {
            metadata: { path: store.profile.path, name: store.profile.name, mode }
          });
          if (!call) throw new Error("発信を開始できませんでした");
          activeCall = call;
          setupCall(call, path, mode);
          $("stageTitle").textContent = "呼び出し中: " + friendlyName(path);
          $("stageSub").textContent = "相手の応答を待っています";
          setCallButtons(true);
          toast("発信しています…");
        } catch (error) {
          cleanupCall(); toast(error.message || "マイクを利用できません。");
        }
      }
      function setupCall(call, path, mode) {
        call._path = path; call._mode = mode;
        call.on("stream", stream => {
          $("remoteVideo").srcObject = stream;
          $("remoteVideo").play().catch(() => {});
          $("stageTitle").textContent = friendlyName(path);
          $("stageSub").textContent = mode === "video" ? "ビデオ通話中" : "音声通話中";
          $("stageMessage").hidden = true;
          upsertContact(path, call.metadata && call.metadata.name, "", true);
          selectChat(path);
        });
        call.on("close", () => { if (activeCall === call) cleanupCall(); });
        call.on("error", err => { toast("通話エラー: " + (err && err.type || "接続失敗")); if (activeCall === call) cleanupCall(); });
      }
      function setCallButtons(on) {
        ["muteButton", "cameraButton", "shareButton", "hangupButton"].forEach(id => $(id).disabled = !on);
      }
      function stopStream(stream) {
        if (stream) stream.getTracks().forEach(track => { try { track.stop(); } catch {} });
      }
      function cleanupCall() {
        if (activeCall) {
          const old = activeCall; activeCall = null;
          try { old.close(); } catch {}
        }
        stopStream(callStream); callStream = null;
        stopStream(cameraStream); cameraStream = null;
        stopStream(screenStream); screenStream = null;
        cameraEnabled = false; sharingScreen = false;
        $("remoteVideo").srcObject = null; $("localVideo").srcObject = null; $("localVideo").hidden = true;
        $("stageMessage").hidden = false;
        $("stageTitle").textContent = "通話ステージ";
        $("stageSub").textContent = "通話・映像・画面共有がここに表示されます";
        $("muteButton").textContent = "🎤 ミュート";
        $("cameraButton").textContent = "📷 カメラON";
        $("shareButton").textContent = "🖥️ 画面共有";
        setCallButtons(false);
      }
      function currentVideoSender() {
        return activeCall && activeCall.peerConnection &&
          activeCall.peerConnection.getSenders().find(s => s.track && s.track.kind === "video");
      }
      function currentAudioTracks() {
        return callStream ? callStream.getAudioTracks() : [];
      }
      async function replaceVideoTrack(track) {
        const sender = currentVideoSender();
        if (sender) await sender.replaceTrack(track || null);
      }
      async function toggleMute() {
        const tracks = currentAudioTracks();
        if (!tracks.length) return;
        const enabled = !tracks[0].enabled;
        tracks.forEach(t => t.enabled = enabled);
        $("muteButton").textContent = enabled ? "🎤 ミュート" : "🔇 ミュート解除";
      }
      async function toggleCamera() {
        if (!activeCall) return;
        try {
          if (sharingScreen) await stopScreenShare();
          if (cameraEnabled) {
            await replaceVideoTrack(makeDummyVideoStream().getVideoTracks()[0] || null);
            stopStream(cameraStream); cameraStream = null; cameraEnabled = false;
            $("localVideo").hidden = true;
            $("cameraButton").textContent = "📷 カメラON";
          } else {
            const video = { width: { ideal: 1280 }, height: { ideal: 720 } };
            if (store.settings.cameraId) video.deviceId = { exact: store.settings.cameraId };
            cameraStream = await navigator.mediaDevices.getUserMedia({ video, audio: false });
            const track = cameraStream.getVideoTracks()[0];
            await replaceVideoTrack(track);
            $("localVideo").srcObject = cameraStream; $("localVideo").hidden = false;
            $("localVideo").play().catch(() => {});
            cameraEnabled = true; $("cameraButton").textContent = "📷 カメラOFF";
          }
        } catch (error) { toast(error.message || "カメラを切り替えられませんでした。"); }
      }
      async function stopScreenShare() {
        if (!sharingScreen) return;
        sharingScreen = false;
        stopStream(screenStream); screenStream = null;
        if (cameraEnabled && cameraStream) {
          await replaceVideoTrack(cameraStream.getVideoTracks()[0]);
          $("localVideo").srcObject = cameraStream; $("localVideo").hidden = false;
        } else {
          await replaceVideoTrack(makeDummyVideoStream().getVideoTracks()[0] || null);
          $("localVideo").srcObject = null; $("localVideo").hidden = true;
        }
        $("shareButton").textContent = "🖥️ 画面共有";
      }
      async function toggleScreenShare() {
        if (!activeCall) return;
        if (sharingScreen) { await stopScreenShare(); return; }
        if (!navigator.mediaDevices || !navigator.mediaDevices.getDisplayMedia) {
          toast("このブラウザーでは画面共有を利用できません。"); return;
        }
        try {
          screenStream = await navigator.mediaDevices.getDisplayMedia({ video: true, audio: false });
          const track = screenStream.getVideoTracks()[0];
          if (!track) throw new Error("共有できる画面がありません。");
          await replaceVideoTrack(track);
          sharingScreen = true;
          $("localVideo").srcObject = screenStream; $("localVideo").hidden = false;
          $("localVideo").play().catch(() => {});
          $("shareButton").textContent = "🖥️ 共有停止";
          track.addEventListener("ended", () => { if (sharingScreen) stopScreenShare().catch(() => {}); }, { once: true });
        } catch (error) {
          stopStream(screenStream); screenStream = null;
          toast(error.message || "画面共有を開始できませんでした。");
        }
      }

      function playRingtone() {
        stopRingtone();
        if (!store.settings.ring) return;
        try {
          const AudioContextClass = window.AudioContext || window.webkitAudioContext;
          if (!AudioContextClass) return;
          ringAudio = new AudioContextClass();
          const volume = Math.max(0, Math.min(1, Number(store.settings.ringVolume) || 0));
          const playNote = (frequency, start, duration) => {
            const osc = ringAudio.createOscillator(), gain = ringAudio.createGain();
            osc.type = "sine"; osc.frequency.value = frequency;
            gain.gain.setValueAtTime(0.0001, start);
            gain.gain.exponentialRampToValueAtTime(Math.max(.001, volume * .16), start + .025);
            gain.gain.exponentialRampToValueAtTime(.0001, start + duration);
            osc.connect(gain); gain.connect(ringAudio.destination);
            osc.start(start); osc.stop(start + duration + .02);
          };
          const pattern = () => {
            if (!ringAudio || !pendingCall) return;
            const now = ringAudio.currentTime + .03;
            [880, 1175, 1397, 1760].forEach((f, i) => playNote(f, now + i * .13, .22));
          };
          pattern(); ringTimer = setInterval(pattern, 1700);
          ringAudio.resume().catch(() => {});
        } catch { /* 自動再生制限・AudioContext非対応時は無音で続行 */ }
      }
      function stopRingtone() {
        clearInterval(ringTimer); ringTimer = null;
        if (ringAudio) { try { ringAudio.close(); } catch {} ringAudio = null; }
      }
      function showIncoming(call) {
        pendingCall = call;
        const meta = call.metadata || {};
        const path = meta.path || pathFromPeerId(call.peer);
        call._path = path;
        const contact = contactFor(path);
        $("incomingInfo").textContent = `${contact ? contact.name : (meta.name || path || "不明な相手")} から着信`;
        $("incomingMemo").textContent = contact && contact.memo ? "メモ: " + contact.memo : (path ? "パス: " + path : "");
        $("incomingDialog").showModal();
        playRingtone();
      }
      async function answerIncoming(mode) {
        const call = pendingCall;
        if (!call) return;
        stopRingtone(); $("incomingDialog").close(); pendingCall = null;
        try {
          const stream = await makeCallStream();
          if (mode === "video") {
            const video = { width: { ideal: 1280 }, height: { ideal: 720 } };
            if (store.settings.cameraId) video.deviceId = { exact: store.settings.cameraId };
            cameraStream = await navigator.mediaDevices.getUserMedia({ video, audio: false });
            const cam = cameraStream.getVideoTracks()[0];
            const index = stream.getVideoTracks()[0];
            if (index) { stream.removeTrack(index); index.stop(); }
            stream.addTrack(cam); cameraEnabled = true;
            $("localVideo").srcObject = cameraStream; $("localVideo").hidden = false;
            $("cameraButton").textContent = "📷 カメラOFF";
          }
          call.answer(stream);
          activeCall = call; setupCall(call, call._path, mode);
          setCallButtons(true);
          $("stageTitle").textContent = "接続中: " + friendlyName(call._path);
          $("stageSub").textContent = mode === "video" ? "ビデオ通話を接続しています" : "音声通話を接続しています";
        } catch (error) {
          try { call.close(); } catch {}
          cleanupCall(); toast(error.message || "応答に失敗しました。");
        }
      }
      function rejectIncoming() {
        stopRingtone();
        if (pendingCall) { try { pendingCall.close(); } catch {} pendingCall = null; }
        $("incomingDialog").close();
      }

      function connectPeer(path) {
        if (!window.Peer) {
          setOnline(false, "PeerJS読込失敗");
          $("connectionHint").textContent = "PeerJS CDNを読み込めません。ネットワーク接続を確認してください。";
          return;
        }
        setOnline(false, "接続中");
        $("connectionHint").textContent = "PeerJSサーバーへ接続しています…";
        peer = new Peer(peerIdFor(path));
        peer.on("open", () => {
          setOnline(true, "オンライン");
          $("connectionHint").textContent = "着信待機中です。相手にあなたのパスを伝えてください。";
        });
        peer.on("call", call => {
          if (pendingCall || activeCall) { try { call.close(); } catch {} return; }
          showIncoming(call);
        });
        peer.on("connection", attachDataConnection);
        peer.on("disconnected", () => {
          setOnline(false, "再接続中");
          try { peer.reconnect(); } catch {}
        });
        peer.on("error", error => {
          setOnline(false, "接続エラー");
          const text = error && error.type === "unavailable-id"
            ? "このパスは現在使用中です。設定から別のパスを選んでください。"
            : `接続エラー: ${(error && error.type) || "PeerJSサーバーに接続できません"}`;
          $("connectionHint").textContent = text; toast(text);
        });
        peer.on("close", () => setOnline(false, "オフライン"));
      }
      function changeIdentity(name, path) {
        if (peer) {
          try { peer.destroy(); } catch {}
          peer = null;
        }
        for (const conn of dataConnections.values()) { try { conn.close(); } catch {} }
        dataConnections.clear(); activeData = null;
        if (activeCall) cleanupCall();
        store.profile = { name, path }; persist(); applySettings();
        connectPeer(path);
      }

      async function populateDevices() {
        const mic = $("micSelect"), camera = $("cameraSelect");
        const selectedMic = store.settings.micId, selectedCamera = store.settings.cameraId;
        mic.replaceChildren(new Option("既定のマイク", ""));
        camera.replaceChildren(new Option("既定のカメラ", ""));
        if (!navigator.mediaDevices || !navigator.mediaDevices.enumerateDevices) return;
        try {
          const devices = await navigator.mediaDevices.enumerateDevices();
          devices.filter(d => d.kind === "audioinput").forEach(d => mic.add(new Option(d.label || `マイク ${mic.length}`, d.deviceId)));
          devices.filter(d => d.kind === "videoinput").forEach(d => camera.add(new Option(d.label || `カメラ ${camera.length}`, d.deviceId)));
          mic.value = selectedMic; camera.value = selectedCamera;
        } catch { /* デバイス情報は権限状態により取得できない場合がある */ }
      }
      function openSettings() {
        $("settingsName").value = store.profile.name;
        $("settingsPath").value = store.profile.path || randomPath();
        $("themeSelect").value = store.settings.theme || "dark";
        $("accentColor").value = store.settings.accent || "#55c2ff";
        $("ringEnabled").checked = !!store.settings.ring;
        $("ringVolume").value = Number(store.settings.ringVolume);
        $("ringVolumeText").textContent = Math.round(Number(store.settings.ringVolume) * 100) + "%";
        populateDevices();
        $("settingsDialog").showModal();
      }
      $("settingsForm").addEventListener("submit", event => {
        event.preventDefault();
        const name = $("settingsName").value.trim().slice(0, 60);
        const path = normalizePath($("settingsPath").value).slice(0, MAX_PATH);
        if (!path) { toast("自分のパスを入力してください。"); return; }
        if (Array.from(path).length > MAX_PATH) { toast(`パスは${MAX_PATH}文字以内で入力してください。`); return; }
        const changed = path !== store.profile.path;
        store.settings.theme = $("themeSelect").value;
        store.settings.accent = $("accentColor").value;
        store.settings.ring = $("ringEnabled").checked;
        store.settings.ringVolume = Number($("ringVolume").value);
        store.settings.micId = $("micSelect").value;
        store.settings.cameraId = $("cameraSelect").value;
        persist(); applySettings(); $("settingsDialog").close();
        if (!store.profile.path || changed) changeIdentity(name, path);
        else { store.profile.name = name; persist(); }
        toast("設定を保存しました。");
      });
      function exportBackup() {
        const data = JSON.stringify({ app: "personal-p2p-phone", version: 1, exportedAt: new Date().toISOString(), store }, null, 2);
        const blob = new Blob([data], { type: "application/json" });
        const a = document.createElement("a"); a.href = URL.createObjectURL(blob);
        a.download = "p2p-phone-backup.json"; a.click(); setTimeout(() => URL.revokeObjectURL(a.href), 1000);
      }
      async function importBackup(file) {
        try {
          if (file.size > 10 * 1024 * 1024) throw new Error("ファイルが大きすぎます。");
          const data = JSON.parse(await file.text());
          const imported = data.store || data;
          if (!imported || typeof imported !== "object" || !imported.profile || !Array.isArray(imported.contacts)) {
            throw new Error("バックアップ形式が正しくありません。");
          }
          if (!confirm("現在の設定・電話帳・チャット履歴を読み込んだ内容で置き換えますか？")) return;
          store = {
            ...structuredClone(defaults), ...imported,
            profile: { ...defaults.profile, ...(imported.profile || {}) },
            settings: { ...defaults.settings, ...(imported.settings || {}) },
            contacts: Array.isArray(imported.contacts) ? imported.contacts : [],
            chats: imported.chats && typeof imported.chats === "object" ? imported.chats : {}
          };
          if (!store.profile.path) store.profile.path = randomPath();
          persist(); applySettings(); renderContacts(); selectChat("");
          $("settingsDialog").close();
          changeIdentity(store.profile.name || "", store.profile.path);
          toast("バックアップを復元しました。");
        } catch (error) { toast("読み込みに失敗しました: " + error.message); }
        finally { $("importData").value = ""; }
      }

      $("copyPath").addEventListener("click", async () => {
        const text = store.profile.path || "";
        if (!text) return;
        try {
          if (navigator.clipboard && window.isSecureContext) await navigator.clipboard.writeText(text);
          else {
            const area = document.createElement("textarea"); area.value = text;
            area.style.position = "fixed"; area.style.opacity = "0"; document.body.append(area);
            area.select(); document.execCommand("copy"); area.remove();
          }
          toast("パスをコピーしました。");
        } catch { toast("コピーできませんでした。パスを選択してコピーしてください。"); }
      });
      $("openSettings").addEventListener("click", openSettings);
      $("cancelSettings").addEventListener("click", () => $("settingsDialog").close());
      $("ringVolume").addEventListener("input", () => $("ringVolumeText").textContent = Math.round(Number($("ringVolume").value) * 100) + "%");
      $("testRing").addEventListener("click", () => {
        const wasEnabled = store.settings.ring;
        store.settings.ring = true; store.settings.ringVolume = Number($("ringVolume").value);
        pendingCall = pendingCall || { test: true };
        playRingtone();
        setTimeout(() => { if (pendingCall && pendingCall.test) { pendingCall = null; stopRingtone(); } }, 2200);
        store.settings.ring = wasEnabled;
      });
      $("exportData").addEventListener("click", exportBackup);
      $("importDataButton").addEventListener("click", () => $("importData").click());
      $("importData").addEventListener("change", () => { if ($("importData").files[0]) importBackup($("importData").files[0]); });
      $("contactSearch").addEventListener("input", renderContacts);
      $("addContact").addEventListener("click", () => addContact());
      $("addContactQuick").addEventListener("click", () => addContact($("dialPath").value));
      document.querySelectorAll("[data-dial]").forEach(button => button.addEventListener("click", () => dial($("dialPath").value, button.dataset.dial)));
      $("sendMessage").addEventListener("click", sendChat);
      $("chatInput").addEventListener("keydown", event => { if (event.key === "Enter") sendChat(); });
      $("clearChat").addEventListener("click", () => {
        if (!currentPath || !confirm(`${friendlyName(currentPath)} とのチャット履歴をすべて削除しますか？`)) return;
        for (const msg of ensureChat(currentPath)) {
          const url = runtimeUrls.get(msg.id);
          if (url) { URL.revokeObjectURL(url); runtimeUrls.delete(msg.id); }
        }
        store.chats[currentPath] = []; persist(); renderChat();
      });
      $("attachFile").addEventListener("click", () => $("fileInput").click());
      $("fileInput").addEventListener("change", () => {
        if ($("fileInput").files.length) sendFiles(Array.from($("fileInput").files));
        $("fileInput").value = "";
      });
      $("chatPanel").addEventListener("dragover", event => { event.preventDefault(); });
      $("chatPanel").addEventListener("drop", event => {
        event.preventDefault();
        if (event.dataTransfer && event.dataTransfer.files.length) sendFiles(Array.from(event.dataTransfer.files));
      });
      $("acceptAudio").addEventListener("click", () => answerIncoming("audio"));
      $("acceptVideo").addEventListener("click", () => answerIncoming("video"));
      $("rejectCall").addEventListener("click", rejectIncoming);
      $("muteButton").addEventListener("click", toggleMute);
      $("cameraButton").addEventListener("click", toggleCamera);
      $("shareButton").addEventListener("click", toggleScreenShare);
      $("hangupButton").addEventListener("click", cleanupCall);
      $("localVideo").addEventListener("click", () => $("localVideo").classList.toggle("large"));
      $("volumeSlider").addEventListener("input", () => $("remoteVideo").volume = Number($("volumeSlider").value));
      $("fullscreenButton").addEventListener("click", async () => {
        const target = $("stageScreen");
        try {
          if (document.fullscreenElement) await document.exitFullscreen();
          else if (target.requestFullscreen) await target.requestFullscreen();
          else toast("全画面表示に対応していません。");
        } catch { toast("全画面表示を開始できませんでした。"); }
      });
      $("incomingDialog").addEventListener("cancel", event => { event.preventDefault(); rejectIncoming(); });

      applySettings();
      renderContacts();
      renderChat();
      $("remoteVideo").volume = 1;
      if (!store.profile.path) {
        store.profile.path = randomPath();
        $("settingsPath").value = store.profile.path;
        openSettings();
      } else {
        connectPeer(store.profile.path);
      }
    })();
  </script>
</body>
</html>
```
