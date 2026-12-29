<!DOCTYPE html>
<html lang="bn" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>সুরক্ষা শিল্ড MASTER PRO | Cyber Defence Suite</title>
  <!-- Advanced Security CSP -->
  <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'unsafe-inline' https://unpkg.com https://cdnjs.cloudflare.com https://www.gstatic.com https://apis.google.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: blob: https://*.googleusercontent.com https://*.fbcdn.net; connect-src 'self' https://api.pwnedpasswords.com https://*.googleapis.com https://*.firebaseio.com https://identitytoolkit.googleapis.com; frame-src 'self' https://*.firebaseapp.com https://accounts.google.com https://www.facebook.com;" />
  <meta name="referrer" content="strict-origin-when-cross-origin" />
  <meta name="theme-color" content="#090d16" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;600;700&display=swap" rel="stylesheet">
  <!-- QR Scanner & Generator -->
  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

  <style>
    :root {
      --bg: #090d16; --card: #111827; --text: #f3f4f6; --muted: #9ca3af;
      --accent: #3b82f6; --danger: #ef4444; --warning: #f59e0b; --safe: #10b981;
      --border: #1f2937;
    }
    body.light {
      --bg: #f8fafc; --card: #ffffff; --text: #0f172a; --muted: #475569; --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Hind Siliguri', sans-serif; }
    body { background: var(--bg); color: var(--text); min-height: 100vh; padding-bottom: 40px; }

    /* Mandatory Auth Gate */
    #authGate {
      position: fixed; inset: 0; background: var(--bg); z-index: 999;
      display: flex; align-items: center; justify-content: center; padding: 16px;
    }
    .auth-card {
      background: var(--card); border: 1px solid var(--border); border-radius: 16px;
      max-width: 420px; width: 100%; padding: 28px 22px; text-align: center;
      box-shadow: 0 20px 40px rgba(0,0,0,0.45);
    }
    .auth-btn {
      width: 100%; padding: 12px 16px; margin-top: 12px; border-radius: 10px;
      border: 1px solid var(--border); font-weight: 700; font-size: 0.96rem;
      cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 8px;
    }
    .btn-google { background: #ffffff; color: #111827; }
    .btn-facebook { background: #1877f2; color: #ffffff; border-color: #1877f2; }
    .btn-demo { background: transparent; color: var(--muted); font-size: 0.85rem; margin-top: 14px; }

    header {
      background: var(--card); border-bottom: 1px solid var(--border);
      padding: 12px 16px; position: sticky; top: 0; z-index: 50;
      display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px;
    }
    .brand { display: flex; align-items: center; gap: 8px; font-weight: 700; font-size: 1.1rem; }
    .badge { background: linear-gradient(90deg, #3b82f6, #8b5cf6); color: #fff; font-size: 0.68rem; padding: 2px 7px; border-radius: 6px; }
    .controls { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    select, button, input, textarea {
      font-family: inherit; font-size: 0.95rem; border-radius: 8px;
      border: 1px solid var(--border); background: var(--bg); color: var(--text); padding: 8px 12px;
    }
    button { cursor: pointer; background: var(--accent); color: #fff; border: none; font-weight: 600; }
    button.secondary { background: transparent; border: 1px solid var(--border); color: var(--text); }
    button.danger { background: var(--danger); }

    nav {
      display: flex; overflow-x: auto; gap: 6px; padding: 10px 16px;
      background: var(--card); border-bottom: 1px solid var(--border);
    }
    nav button { white-space: nowrap; background: transparent; color: var(--muted); border: 1px solid transparent; padding: 6px 12px; }
    nav button.active { background: rgba(59,130,246,0.15); color: var(--accent); border-color: var(--accent); }

    main { max-width: 900px; margin: 16px auto; padding: 0 14px; display: none; }
    .panel { display: none; background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 18px; }
    .panel.active { display: block; }
    h2 { font-size: 1.22rem; margin-bottom: 8px; }
    p.desc { color: var(--muted); font-size: 0.9rem; margin-bottom: 14px; }
    input[type="text"], input[type="password"], textarea { width: 100%; margin-bottom: 10px; }
    textarea { min-height: 110px; }
    .btn-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; }
    .result-box { margin-top: 14px; padding: 14px; border-radius: 10px; border: 1px solid var(--border); background: var(--bg); display: none; }
    .risk-badge { display: inline-block; padding: 4px 10px; border-radius: 20px; font-weight: 700; font-size: 0.85rem; margin-bottom: 8px; }
    .risk-safe { background: rgba(16,185,129,0.2); color: var(--safe); }
    .risk-warn { background: rgba(245,158,11,0.2); color: var(--warning); }
    .risk-high { background: rgba(239,68,68,0.2); color: var(--danger); }
    ul.reasons, .manual-list { margin: 8px 0 0 18px; font-size: 0.92rem; line-height: 1.7; }

    .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 10px; margin-bottom: 14px; }
    .stat-card { background: var(--bg); border: 1px solid var(--border); border-radius: 10px; padding: 12px; text-align: center; }
    .stat-num { font-size: 1.5rem; font-weight: 700; color: var(--accent); }
    .status-bar { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 14px; font-size: 0.78rem; }
    .pill { background: rgba(16,185,129,0.12); color: var(--safe); padding: 4px 9px; border-radius: 20px; border: 1px solid rgba(16,185,129,0.3); }
    #qr-reader { width: 100%; max-width: 340px; margin: 10px auto; border-radius: 10px; overflow: hidden; }
    #qr-output { margin: 12px auto 0; background: #fff; padding: 12px; border-radius: 10px; width: fit-content; display: none; }
    .progress-wrap { background: var(--bg); border-radius: 10px; height: 10px; overflow: hidden; margin: 10px 0; border: 1px solid var(--border); }
    .progress-bar { height: 100%; width: 0%; background: var(--safe); transition: width 0.3s; }
    .history-item { padding: 8px 10px; border-bottom: 1px solid var(--border); font-size: 0.88rem; word-break: break-all; }
  </style>
</head>
<body>

<!-- MANDATORY GOOGLE & FACEBOOK AUTH GATE -->
<div id="authGate">
  <div class="auth-card">
    <div style="font-size:2.4rem; margin-bottom:8px;">🛡️</div>
    <h2>সুরক্ষা শিল্ড <span class="badge">MASTER PRO</span></h2>
    <p class="desc" style="margin-top:6px;">
      অ্যাডভান্সড সাইবার সিকিউরিটি প্ল্যাটফর্মটি ব্যবহার করতে আপনার <b>Google</b> অথবা <b>Facebook</b> অ্যাকাউন্ট দিয়ে লগইন করুন।
    </p>
    <button id="googleLoginBtn" class="auth-btn btn-google">🔵 Google অ্যাকাউন্ট দিয়ে প্রবেশ করুন</button>
    <button id="facebookLoginBtn" class="auth-btn btn-facebook">📘 Facebook অ্যাকাউন্ট দিয়ে প্রবেশ করুন</button>
    <p id="authStatus" style="margin-top:12px; font-size:0.85rem; color:var(--warning);"></p>
    <button id="localPreviewBtn" class="auth-btn btn-demo">টেস্টিং মোড (ডেমো ভিউ দেখুন)</button>
  </div>
</div>

<header>
  <div class="brand">
    <span>🛡️</span>
    <span>সুরক্ষা শিল্ড</span>
    <span class="badge">MASTER PRO</span>
  </div>
  <div class="controls">
    <span id="userLabel" style="font-size:0.82rem; color:var(--safe);"></span>
    <select id="langSelect" aria-label="Language">
      <option value="bn">বাংলা</option>
      <option value="en">English</option>
      <option value="ar">العربية</option>
    </select>
    <button class="secondary" id="themeBtn">☀️</button>
    <button class="danger" id="logoutBtn" style="display:none; padding:6px 10px; font-size:0.82rem;">লগআউট</button>
  </div>
</header>

<nav id="mainNav" style="display:none;">
  <button class="active" data-tab="phishing">ফিশিং ও স্ক্যাম</button>
  <button data-tab="qr">QR প্রটেক্টর</button>
  <button data-tab="logs">SSH লগ মনিটর</button>
  <button data-tab="pass">পাসওয়ার্ড ও কোড</button>
  <button data-tab="history">হিস্ট্রি ও ড্যাশবোর্ড</button>
  <button data-tab="helpline">জরুরি হেল্পলাইন</button>
  <button data-tab="manual">ম্যানুয়াল</button>
</nav>

<main id="appMain">
  <div class="status-bar">
    <span class="pill">✔ CSP Firewall</span>
    <span class="pill">✔ Zero-XSS</span>
    <span class="pill">✔ QR Isolation</span>
    <span class="pill">✔ Breach Check (k-Anonymity)</span>
    <span class="pill">✔ Auto-Lock (15m)</span>
  </div>

  <!-- 1. Phishing & Scam Detector -->
  <section id="phishing" class="panel active">
    <h2>ফিশিং লিংক ও স্ক্যাম মেসেজ ডিটেক্টর</h2>
    <p class="desc">সন্দেহজনক URL বা মেসেজ পেস্ট করুন। প্রতিটি স্ক্যান স্বয়ংক্রিয়ভাবে হিস্ট্রি ড্যাশবোর্ডে সেভ হবে।</p>
    <input type="text" id="urlInput" maxlength="2000" placeholder="https://example.com বা সন্দেহজনক মেসেজ লিখুন..." />
    <div class="btn-row">
      <button id="scanBtn">স্ক্যান করুন</button>
      <button class="secondary" id="clearUrlBtn">ক্লিয়ার</button>
      <button class="secondary" id="demoScamBtn">নকল বিকাশ টেস্ট</button>
    </div>
    <div id="phishResult" class="result-box">
      <div id="riskBadge" class="risk-badge"></div>
      <div id="riskScoreText" style="font-weight:600; margin-bottom:6px;"></div>
      <ul id="riskReasons" class="reasons"></ul>
    </div>
  </section>

  <!-- 2. Universal QR Protector -->
  <section id="qr" class="panel">
    <h2>নিরাপদ QR কোড স্ক্যানার ও জেনারেটর</h2>
    <p class="desc">ক্যামেরা বা গ্যালারির ছবি থেকে QR স্ক্যান করুন। লিংক অটো-ওপেন হবে না—আগে ফিশিং স্ক্যানারে চেক হবে।</p>
    <div class="btn-row">
      <button id="startCamBtn">ক্যামেরা চালু করুন</button>
      <button class="secondary" id="stopCamBtn">বন্ধ করুন</button>
      <label class="secondary" style="padding:8px 12px; border-radius:8px; cursor:pointer;">
        ছবি আপলোড করুন
        <input type="file" id="qrFileInput" accept="image/*" style="display:none;" />
      </label>
    </div>
    <div id="qr-reader"></div>
    <hr style="border:0; border-top:1px solid var(--border); margin:16px 0;">
    <input type="text" id="qrGenInput" maxlength="500" placeholder="QR তৈরির জন্য নিরাপদ লিংক বা টেক্সট লিখুন..." />
    <button id="qrGenBtn">নিরাপদ QR তৈরি করুন</button>
    <div id="qr-output"></div>
  </section>

  <!-- 3. SSH / Server Log Monitor -->
  <section id="logs" class="panel">
    <h2>সার্ভার ও SSH লগ মনিটর</h2>
    <textarea id="logInput" maxlength="50000" placeholder="Failed password for root from 192.168.1.50 port 44322 ssh2"></textarea>
    <div class="btn-row">
      <button id="analyzeLogBtn">লগ বিশ্লেষণ করুন</button>
      <button class="secondary" id="exportCsvBtn">CSV ডাউনলোড</button>
    </div>
    <div id="logResult" class="result-box">
      <div id="logSummary" style="font-weight:600; margin-bottom:6px;"></div>
      <ul id="logList" class="reasons"></ul>
    </div>
  </section>

  <!-- 4. Password Generator, Breach Checker & Code Guard -->
  <section id="pass" class="panel">
    <h2>পাসওয়ার্ড জেনারেটর, ব্রিচ চেকার ও কোড গার্ড</h2>
    <input type="password" id="passInput" maxlength="128" placeholder="পাসওয়ার্ড লিখুন (শক্তি ও ডেটা লিক চেক করতে)..." />
    <div class="btn-row">
      <button id="checkPassBtn">শক্তি যাচাই</button>
      <button class="secondary" id="breachCheckBtn">ডেটা লিক (Breach) চেক</button>
      <button class="secondary" id="genPassBtn">শক্তিশালী পাসওয়ার্ড তৈরি</button>
    </div>
    <div id="passResult" class="result-box"></div>
    <hr style="border:0; border-top:1px solid var(--border); margin:16px 0;">
    <h2 style="font-size:1.05rem;">সোর্স কোড নিরাপত্তা স্ক্যান</h2>
    <textarea id="codeInput" maxlength="10000" placeholder='const password = "admin123"; eval(userInput);'></textarea>
    <button id="checkCodeBtn">কোড নিরাপত্তা চেক করুন</button>
    <div id="codeResult" class="result-box"></div>
  </section>

  <!-- 5. History Dashboard & Checklist -->
  <section id="history" class="panel">
    <h2>স্ক্যান হিস্ট্রি ও সিকিউরিটি ড্যাশবোর্ড</h2>
    <div class="stats-grid">
      <div class="stat-card"><div id="statTotal" class="stat-num">0</div><div>মোট স্ক্যান</div></div>
      <div class="stat-card"><div id="statHigh" class="stat-num" style="color:var(--danger);">0</div><div>উচ্চ ঝুঁকি</div></div>
      <div class="stat-card"><div id="statSafe" class="stat-num" style="color:var(--safe);">0</div><div>নিরাপদ</div></div>
    </div>
    <div class="btn-row">
      <button class="danger" id="clearHistoryBtn" style="font-size:0.85rem;">হিস্ট্রি মুছে ফেলুন</button>
    </div>
    <div id="historyList" class="result-box" style="display:block; max-height:220px; overflow-y:auto;"></div>
    <hr style="border:0; border-top:1px solid var(--border); margin:16px 0;">
    <h2 style="font-size:1.05rem;">ব্যক্তিগত সাইবার সুরক্ষা চেকলিস্ট</h2>
    <div class="progress-wrap"><div id="checkProgress" class="progress-bar"></div></div>
    <label style="display:block; margin:6px 0;"><input type="checkbox" class="sec-check" /> সব অ্যাকাউন্টে 2FA চালু করেছি</label>
    <label style="display:block; margin:6px 0;"><input type="checkbox" class="sec-check" /> কখনোই OTP বা পিন কারো সাথে শেয়ার করি না</label>
    <label style="display:block; margin:6px 0;"><input type="checkbox" class="sec-check" /> অজানা QR বা শর্ট লিংকে সরাসরি ক্লিক করি না</label>
    <label style="display:block; margin:6px 0;"><input type="checkbox" class="sec-check" /> প্রতিটি গুরুত্বপূর্ণ অ্যাকাউন্টে আলাদা পাসওয়ার্ড ব্যবহার করি</label>
  </section>

  <!-- 6. Emergency Cyber Helpline -->
  <section id="helpline" class="panel">
    <h2>জরুরি সাইবার হেল্পলাইন ও করণীয়</h2>
    <p class="desc">যদি ভুল করে ফিশিং লিংকে ক্লিক করে ফেলেন বা OTP/পিন দিয়ে দেন, সাথে সাথে নিচের পদক্ষেপ নিন:</p>
    <ul class="manual-list">
      <li><b>১. দ্রুত পাসওয়ার্ড ও পিন পরিবর্তন:</b> আক্রান্ত অ্যাকাউন্ট (বিকাশ, নগদ, Gmail, Facebook) থেকে সাথে সাথে পিন/পাসওয়ার্ড পরিবর্তন করুন।</li>
      <li><b>২. ডিভাইস লগআউট:</b> অন্য সব অচেনা ডিভাইস থেকে সেশন লগআউট করে দিন এবং 2FA চালু করুন।</li>
      <li><b>৩. আর্থিক প্রতারণা হলে:</b> সংশ্লিষ্ট মোবাইল ব্যাংকিং বা ব্যাংকের অফিসিয়াল হেল্পলাইনে কল করে অ্যাকাউন্ট সাময়িকভাবে লক করুন।</li>
      <li><b>৪. বাংলাদেশ জরুরি সহায়তা:</b> জাতীয় জরুরি সেবা <b>৯৯৯</b> অথবা নিকটস্থ থানায় স্ক্রিনশটসহ জিডি (GD) করুন।</li>
    </ul>
  </section>

  <!-- 7. User Manual -->
  <section id="manual" class="panel">
    <h2>ইউজার ম্যানুয়াল (User Manual)</h2>
    <ul class="manual-list">
      <li><b>লগইন:</b> অ্যাপটি ব্যবহারের জন্য Google অথবা Facebook অ্যাকাউন্ট দিয়ে লগইন করুন।</li>
      <li><b>ফিশিং চেক:</b> সন্দেহজনক লিংক বা মেসেজ পেস্ট করে <b>স্ক্যান করুন</b> চাপুন।</li>
      <li><b>QR প্রটেক্টর:</b> ক্যামেরা বা ছবি দিয়ে QR স্ক্যান করলে সেটি আগে ফিশিং স্ক্যানারে চেক হবে।</li>
      <li><b>পাসওয়ার্ড ব্রিচ চেক:</b> নিরাপদ SHA-1 k-Anonymity পদ্ধতিতে চেক করে আপনার পাসওয়ার্ড আগে কোনো ডেটা লিকে ফাঁস হয়েছে কি না (আসল পাসওয়ার্ড কোথাও পাঠানো হয় না)।</li>
      <li><b>SSH লগ:</b> লগ পেস্ট করে ফায়ারওয়াল রুল তৈরি ও CSV রিপোর্ট ডাউনলোড করুন।</li>
    </ul>
  </section>
</main>

<!-- Firebase SDK (Google & Facebook Auth Ready) -->
<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
  import { getAuth, signInWithPopup, GoogleAuthProvider, FacebookAuthProvider, onAuthStateChanged, signOut } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";

  const firebaseConfig = {
    apiKey: "YOUR_FIREBASE_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    appId: "YOUR_APP_ID"
  };

  let auth = null;
  const authStatus = document.getElementById("authStatus");
  try {
    if (firebaseConfig.apiKey && firebaseConfig.apiKey !== "YOUR_FIREBASE_API_KEY") {
      const app = initializeApp(firebaseConfig);
      auth = getAuth(app);
      onAuthStateChanged(auth, user => {
        if (user) unlockApp(user.displayName || user.email || "Authenticated User");
      });
    }
  } catch (e) {
    authStatus.textContent = "Firebase কনফিগারেশন সম্পন্ন হলে লাইভ লগইন চালু হবে।";
  }

  function unlockApp(name) {
    document.getElementById("authGate").style.display = "none";
    document.getElementById("mainNav").style.display = "flex";
    document.getElementById("appMain").style.display = "block";
    document.getElementById("logoutBtn").style.display = "inline-block";
    document.getElementById("userLabel").textContent = "👤 " + name;
    resetIdleTimer();
  }

  document.getElementById("googleLoginBtn").addEventListener("click", async () => {
    if (!auth) { authStatus.textContent = "লাইভ Google লগইনের জন্য কোডে আপনার firebaseConfig বসান।"; return; }
    try { await signInWithPopup(auth, new GoogleAuthProvider()); } catch (e) { authStatus.textContent = "Google লগইন ব্যর্থ: " + e.message; }
  });
  document.getElementById("facebookLoginBtn").addEventListener("click", async () => {
    if (!auth) { authStatus.textContent = "লাইভ Facebook লগইনের জন্য কোডে আপনার firebaseConfig বসান।"; return; }
    try { await signInWithPopup(auth, new FacebookAuthProvider()); } catch (e) { authStatus.textContent = "Facebook লগইন ব্যর্থ: " + e.message; }
  });
  document.getElementById("localPreviewBtn").addEventListener("click", () => unlockApp("Demo Mode"));
  document.getElementById("logoutBtn").addEventListener("click", async () => {
    if (auth) await signOut(auth).catch(() => {});
    location.reload();
  });

  let idleTimer;
  function resetIdleTimer() {
    clearTimeout(idleTimer);
    idleTimer = setTimeout(() => location.reload(), 15 * 60 * 1000);
  }
  ["click", "keydown", "touchstart"].forEach(ev => document.addEventListener(ev, resetIdleTimer));
</script>

<script>
  document.getElementById("themeBtn").addEventListener("click", () => {
    document.body.classList.toggle("light");
    document.getElementById("themeBtn").textContent = document.body.classList.contains("light") ? "🌙" : "☀️";
  });
  document.querySelectorAll("nav button").forEach(btn => {
    btn.addEventListener("click", () => {
      document.querySelectorAll("nav button, .panel").forEach(el => el.classList.remove("active"));
      btn.classList.add("active");
      document.getElementById(btn.dataset.tab).classList.add("active");
    });
  });
  document.getElementById("langSelect").addEventListener("change", e => {
    document.documentElement.dir = e.target.value === "ar" ? "rtl" : "ltr";
  });

  // Scan History Storage (Local Only)
  function getHistory() {
    try { return JSON.parse(localStorage.getItem("shurokkha_history") || "[]"); } catch { return []; }
  }
  function saveHistory(text, score) {
    const h = getHistory();
    h.unshift({ text: text.slice(0, 120), score, time: new Date().toLocaleTimeString() });
    localStorage.setItem("shurokkha_history", JSON.stringify(h.slice(0, 30)));
    renderHistory();
  }
  function renderHistory() {
    const h = getHistory();
    document.getElementById("statTotal").textContent = h.length;
    document.getElementById("statHigh").textContent = h.filter(x => x.score >= 55).length;
    document.getElementById("statSafe").textContent = h.filter(x => x.score < 25).length;
    const list = document.getElementById("historyList");
    list.textContent = "";
    if (!h.length) { list.textContent = "এখনো কোনো স্ক্যান হিস্ট্রি নেই।"; return; }
    h.forEach(item => {
      const div = document.createElement("div");
      div.className = "history-item";
      div.textContent = `[${item.time}] স্কোর ${item.score}/100 — ${item.text}`;
      list.appendChild(div);
    });
  }
  document.getElementById("clearHistoryBtn").addEventListener("click", () => {
    localStorage.removeItem("shurokkha_history");
    renderHistory();
  });
  renderHistory();

  // Phishing Scanner
  function scanUrlText(raw) {
    const input = (raw || "").trim();
    if (!input) return;
    let score = 0;
    const reasons = [];
    if (/javascript:|data:|vbscript:/i.test(input)) { score += 65; reasons.push("বিপজ্জনক প্রোটোকল শনাক্ত হয়েছে।"); }
    if (/http:\/\//i.test(input)) { score += 20; reasons.push("অনিরাপদ HTTP লিংক (HTTPS নয়)।"); }
    if (/\]\(http|\s{2,}/.test(input)) { score += 40; reasons.push("অস্বাভাবিক URL ফরম্যাট শনাক্ত হয়েছে।"); }
    if (/(free|offer|win|gift|verify|login|otp|pin|bkash|nagad|claim|prize)/i.test(input)) { score += 35; reasons.push("প্রতারণামূলক/জরুরি শব্দ পাওয়া গেছে।"); }
    if (/\.(xyz|top|tk|ml|ga|cf|gq|click|zip)(\/|$|\?)/i.test(input)) { score += 25; reasons.push("উচ্চ-ঝুঁকিপূর্ণ ডোমেইন এক্সটেনশন।"); }

    score = Math.min(100, score);
    saveHistory(input, score);

    const box = document.getElementById("phishResult");
    const badge = document.getElementById("riskBadge");
    const list = document.getElementById("riskReasons");
    box.style.display = "block"; list.textContent = "";
    document.getElementById("riskScoreText").textContent = "ঝুঁকি স্কোর: " + score + " / 100";
    badge.className = "risk-badge " + (score >= 55 ? "risk-high" : score >= 25 ? "risk-warn" : "risk-safe");
    badge.textContent = score >= 55 ? "উচ্চ ঝুঁকি — ক্লিক করবেন না!" : score >= 25 ? "মাঝারি ঝুঁকি — সতর্ক থাকুন" : "প্রাথমিকভাবে নিরাপদ";
    (reasons.length ? reasons : ["কোনো সন্দেহজনক প্যাটার্ন পাওয়া যায়নি।"]).forEach(r => {
      const li = document.createElement("li"); li.textContent = r; list.appendChild(li);
    });
  }
  document.getElementById("scanBtn").addEventListener("click", () => scanUrlText(document.getElementById("urlInput").value));
  document.getElementById("clearUrlBtn").addEventListener("click", () => {
    document.getElementById("urlInput").value = ""; document.getElementById("phishResult").style.display = "none";
  });
  document.getElementById("demoScamBtn").addEventListener("click", () => {
    const s = "http://free-bkash-offer-login-verify.xyz/claim";
    document.getElementById("urlInput").value = s; scanUrlText(s);
  });

  // QR Scanner & Generator
  let qrCam = null;
  function handleQr(text) {
    document.getElementById("urlInput").value = text;
    document.querySelector('nav button[data-tab="phishing"]').click();
    scanUrlText(text);
  }
  document.getElementById("startCamBtn").addEventListener("click", async () => {
    if (!window.Html5Qrcode) return;
    if (!qrCam) qrCam = new Html5Qrcode("qr-reader");
    try { await qrCam.start({ facingMode: "environment" }, { fps: 10, qrbox: 220 }, txt => { qrCam.stop(); handleQr(txt); }); }
    catch { alert("ক্যামেরা চালু করা যায়নি। ছবি আপলোড করে চেষ্টা করুন।"); }
  });
  document.getElementById("stopCamBtn").addEventListener("click", () => qrCam && qrCam.stop().catch(() => {}));
  document.getElementById("qrFileInput").addEventListener("change", async e => {
    const file = e.target.files[0]; if (!file || !window.Html5Qrcode) return;
    try { const txt = await new Html5Qrcode("qr-reader").scanFile(file, true); handleQr(txt); }
    catch { alert("ছবিতে কোনো স্পষ্ট QR পাওয়া যায়নি।"); }
  });
  document.getElementById("qrGenBtn").addEventListener("click", () => {
    const val = document.getElementById("qrGenInput").value.trim(); const out = document.getElementById("qr-output");
    if (!val || !window.QRCode) return;
    out.textContent = ""; out.style.display = "flex"; new QRCode(out, { text: val, width: 180, height: 180 });
  });

  // Logs & CSV
  let csvRows = [];
  document.getElementById("analyzeLogBtn").addEventListener("click", () => {
    const lines = document.getElementById("logInput").value.split("\n").filter(Boolean);
    const counts = {}; let total = 0;
    lines.forEach(l => {
      if (/failed password/i.test(l)) { total++; const m = l.match(/from\s+([\d.]+)/i); if (m) counts[m[1]] = (counts[m[1]] || 0) + 1; }
    });
    const list = document.getElementById("logList"); list.textContent = "";
    document.getElementById("logResult").style.display = "block";
    document.getElementById("logSummary").textContent = "মোট ব্যর্থ লগইন: " + total;
    csvRows = [["IP", "Attempts", "Firewall_Rule"]];
    Object.entries(counts).forEach(([ip, c]) => {
      const rule = "sudo ufw deny from " + ip; csvRows.push([ip, c, rule]);
      const li = document.createElement("li"); li.textContent = ip + " (" + c + " বার) → " + rule; list.appendChild(li);
    });
  });
  document.getElementById("exportCsvBtn").addEventListener("click", () => {
    if (csvRows.length <= 1) return;
    const a = document.createElement("a");
    a.href = URL.createObjectURL(new Blob([csvRows.map(r => r.join(",")).join("\n")], { type: "text/csv" }));
    a.download = "shurokkha-log-report.csv"; a.click();
  });

  // Password Strength, Generator & k-Anonymity Breach Check
  document.getElementById("checkPassBtn").addEventListener("click", () => {
    const p = document.getElementById("passInput").value; const box = document.getElementById("passResult");
    box.style.display = "block"; let pts = 0;
    if (p.length >= 8) pts++; if (p.length >= 12) pts++; if (/[A-Z]/.test(p) && /[a-z]/.test(p)) pts++;
    if (/\d/.test(p)) pts++; if (/[^A-Za-z0-9]/.test(p)) pts++;
    box.textContent = pts >= 4 ? "ফলাফল: শক্তিশালী (Strong)" : pts >= 2 ? "ফলাফল: মাঝারি (Medium)" : "ফলাফল: দুর্বল (Weak)";
  });
  document.getElementById("genPassBtn").addEventListener("click", () => {
    const chars = "ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnpqrstuvwxyz23456789!@#$%^&*()-_=+";
    let out = ""; const arr = new Uint32Array(18); crypto.getRandomValues(arr);
    arr.forEach(n => out += chars[n % chars.length]);
    document.getElementById("passInput").type = "text";
    document.getElementById("passInput").value = out;
    const box = document.getElementById("passResult"); box.style.display = "block";
    box.textContent = "নতুন শক্তিশালী পাসওয়ার্ড তৈরি হয়েছে: " + out;
  });
  document.getElementById("breachCheckBtn").addEventListener("click", async () => {
    const p = document.getElementById("passInput").value; const box = document.getElementById("passResult");
    if (!p) return; box.style.display = "block"; box.textContent = "চেক করা হচ্ছে...";
    try {
      const buf = await crypto.subtle.digest("SHA-1", new TextEncoder().encode(p));
      const hash = Array.from(new Uint8Array(buf)).map(b => b.toString(16).padStart(2, "0")).join("").toUpperCase();
      const prefix = hash.slice(0, 5), suffix = hash.slice(5);
      const res = await fetch("https://api.pwnedpasswords.com/range/" + prefix);
      const text = await res.text();
      const found = text.split("\n").find(line => line.startsWith(suffix));
      box.textContent = found
        ? "সতর্কতা: এই পাসওয়ার্ডটি পূর্বে " + found.split(":")[1].trim() + " বার ডেটা লিকে ফাঁস হয়েছে! এটি ব্যবহার করবেন না।"
        : "নিরাপদ: পরিচিত কোনো ডেটা লিকে এই পাসওয়ার্ডটি পাওয়া যায়নি।";
    } catch { box.textContent = "ডেটা লিক চেক করা যায়নি (ইন্টারনেট সংযোগ পরীক্ষা করুন)।"; }
  });

  // Code Guard
  document.getElementById("checkCodeBtn").addEventListener("click", () => {
    const code = document.getElementById("codeInput").value; const box = document.getElementById("codeResult");
    box.style.display = "block"; const a = [];
    if (/password\s*=\s*["'][^"']+["']/i.test(code)) a.push("হার্ডকোডেড পাসওয়ার্ড পাওয়া গেছে!");
    if (/\beval\s*\(/.test(code)) a.push("অনিরাপদ eval() পাওয়া গেছে!");
    if (/innerHTML\s*=/.test(code)) a.push("XSS ঝুঁকিপূর্ণ innerHTML পাওয়া গেছে!");
    box.textContent = a.length ? "সতর্কতা: " + a.join(" | ") : "কোনো সাধারণ ত্রুটি পাওয়া যায়নি।";
  });

  // Checklist progress
  document.querySelectorAll(".sec-check").forEach(cb => {
    cb.addEventListener("change", () => {
      const all = document.querySelectorAll(".sec-check");
      const done = document.querySelectorAll(".sec-check:checked");
      document.getElementById("checkProgress").style.width = ((done.length / all.length) * 100) + "%";
    });
  });
</script>
</body>
</html>
