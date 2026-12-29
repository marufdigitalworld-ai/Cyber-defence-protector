# Cyber-defence-protector
Cyber Defence Protector: 100% local, privacy-first Bangla defensive cybersecurity suite (phishing detector, log monitor, password &amp; code guard, awareness quiz).
<!DOCTYPE html>
<html lang="bn" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>সুরক্ষা শিল্ড PRO | Cyber Defence Protector</title>
  <!-- Strict Security CSP -->
  <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'unsafe-inline' https://unpkg.com https://cdnjs.cloudflare.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: blob:; connect-src 'self';" />
  <meta name="theme-color" content="#0f172a" />
  <link rel="manifest" href="manifest.json" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;600;700&display=swap" rel="stylesheet">
  <!-- QR Scanner & Generator Libraries -->
  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

  <style>
    :root {
      --bg: #0b1120;
      --card: #131c31;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #3b82f6;
      --accent-hover: #2563eb;
      --danger: #ef4444;
      --warning: #f59e0b;
      --safe: #10b981;
      --border: #1e293b;
    }
    body.light {
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Hind Siliguri', sans-serif; }
    body { background: var(--bg); color: var(--text); min-height: 100vh; padding-bottom: 40px; transition: background 0.2s, color 0.2s; }
    header {
      background: var(--card);
      border-bottom: 1px solid var(--border);
      padding: 12px 16px;
      position: sticky;
      top: 0;
      z-index: 50;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }
    .brand { display: flex; align-items: center; gap: 8px; font-weight: 700; font-size: 1.15rem; }
    .badge { background: var(--accent); color: #fff; font-size: 0.7rem; padding: 2px 6px; border-radius: 6px; }
    .controls { display: flex; align-items: center; gap: 8px; }
    select, button, input, textarea {
      font-family: inherit;
      font-size: 0.95rem;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      padding: 8px 12px;
    }
    button { cursor: pointer; background: var(--accent); color: #fff; border: none; font-weight: 600; transition: 0.2s; }
    button:hover { background: var(--accent-hover); }
    button.secondary { background: transparent; border: 1px solid var(--border); color: var(--text); }
    nav {
      display: flex;
      overflow-x: auto;
      gap: 6px;
      padding: 10px 16px;
      background: var(--card);
      border-bottom: 1px solid var(--border);
    }
    nav button { white-space: nowrap; background: transparent; color: var(--muted); border: 1px solid transparent; padding: 6px 12px; }
    nav button.active { background: rgba(59,130,246,0.15); color: var(--accent); border-color: var(--accent); }
    main { max-width: 820px; margin: 16px auto; padding: 0 14px; }
    .panel { display: none; background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 18px; }
    .panel.active { display: block; }
    h2 { font-size: 1.25rem; margin-bottom: 10px; }
    p.desc { color: var(--muted); font-size: 0.92rem; margin-bottom: 14px; }
    textarea, input[type="text"], input[type="password"] { width: 100%; margin-bottom: 10px; }
    textarea { min-height: 110px; resize: vertical; }
    .btn-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; }
    .result-box {
      margin-top: 14px;
      padding: 14px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--bg);
      display: none;
    }
    .risk-badge { display: inline-block; padding: 4px 10px; border-radius: 20px; font-weight: 700; font-size: 0.85rem; margin-bottom: 8px; }
    .risk-safe { background: rgba(16,185,129,0.2); color: var(--safe); }
    .risk-warn { background: rgba(245,158,11,0.2); color: var(--warning); }
    .risk-high { background: rgba(239,68,68,0.2); color: var(--danger); }
    ul.reasons { margin: 8px 0 0 18px; font-size: 0.92rem; line-height: 1.6; }
    #qr-reader { width: 100%; max-width: 340px; margin: 10px auto; border-radius: 10px; overflow: hidden; }
    #qr-output { margin-top: 12px; display: flex; justify-content: center; background: #fff; padding: 12px; border-radius: 10px; width: fit-content; margin-inline: auto; }
    .check-item { display: flex; align-items: center; gap: 8px; margin: 8px 0; font-size: 0.95rem; }
    .progress-wrap { background: var(--bg); border-radius: 10px; height: 10px; overflow: hidden; margin: 10px 0; border: 1px solid var(--border); }
    .progress-bar { height: 100%; width: 0%; background: var(--safe); transition: width 0.3s; }
    .footer-note { text-align: center; color: var(--muted); font-size: 0.82rem; margin-top: 24px; padding: 0 12px; }
  </style>
</head>
<body>

<header>
  <div class="brand">
    <span>🛡️</span>
    <span id="appTitle">সুরক্ষা শিল্ড</span>
    <span class="badge">PRO</span>
  </div>
  <div class="controls">
    <select id="langSelect" aria-label="Language">
      <option value="bn">বাংলা</option>
      <option value="en">English</option>
      <option value="hi">हिन्दी</option>
      <option value="ur">اردو</option>
      <option value="ar">العربية</option>
      <option value="es">Español</option>
    </select>
    <button class="secondary" id="themeBtn">☀️</button>
  </div>
</header>

<nav>
  <button class="active" data-tab="phishing" data-i18n="tabPhishing">ফিশিং ও স্ক্যাম</button>
  <button data-tab="qr" data-i18n="tabQr">QR স্ক্যানার</button>
  <button data-tab="logs" data-i18n="tabLogs">লগ মনিটর</button>
  <button data-tab="pass" data-i18n="tabPass">পাসওয়ার্ড ও কোড</button>
  <button data-tab="quiz" data-i18n="tabQuiz">সচেতনতা ও কুইজ</button>
</nav>

<main>
  <!-- 1. Phishing & Scam Detector -->
  <section id="phishing" class="panel active">
    <h2 data-i18n="phishTitle">ফিশিং লিংক ও স্ক্যাম মেসেজ ডিটেক্টর</h2>
    <p class="desc" data-i18n="phishDesc">সন্দেহজনক URL বা মেসেজ এখানে পেস্ট করুন। এটি ১০০% লোকালভাবে ঝুঁকি বিশ্লেষণ করবে।</p>
    <input type="text" id="urlInput" placeholder="https://example.com বা সন্দেহজনক মেসেজ লিখুন..." />
    <div class="btn-row">
      <button id="scanBtn" data-i18n="btnScan">স্ক্যান করুন</button>
      <button class="secondary" id="clearUrlBtn" data-i18n="btnClear">ক্লিয়ার</button>
      <button class="secondary" id="demoSafeBtn" data-i18n="btnDemoSafe">নিরাপদ লিংক</button>
      <button class="secondary" id="demoScamBtn" data-i18n="btnDemoScam">নকল বিকাশ লিংক</button>
    </div>
    <div id="phishResult" class="result-box">
      <div id="riskBadge" class="risk-badge"></div>
      <div id="riskScoreText" style="font-weight:600; margin-bottom:6px;"></div>
      <ul id="riskReasons" class="reasons"></ul>
    </div>
  </section>

  <!-- 2. Universal QR Code Scanner & Generator -->
  <section id="qr" class="panel">
    <h2 data-i18n="qrTitle">নিরাপদ QR কোড স্ক্যানার ও জেনারেটর</h2>
    <p class="desc" data-i18n="qrDesc">ক্যামেরা দিয়ে বা ছবি আপলোড করে QR স্ক্যান করুন। লিংক অটো-ওপেন হবে না—আগে ফিশিং স্ক্যানারে চেক হবে।</p>
    <div class="btn-row">
      <button id="startCamBtn" data-i18n="btnStartCam">ক্যামেরা চালু করুন</button>
      <button class="secondary" id="stopCamBtn" data-i18n="btnStopCam">বন্ধ করুন</button>
      <label class="secondary" style="padding:8px 12px; border-radius:8px; cursor:pointer; display:inline-block;">
        <span data-i18n="btnUploadQr">ছবি আপলোড করুন</span>
        <input type="file" id="qrFileInput" accept="image/*" style="display:none;" />
      </label>
    </div>
    <div id="qr-reader"></div>
    <hr style="border:0; border-top:1px solid var(--border); margin:18px 0;">
    <h2 style="font-size:1.1rem;" data-i18n="qrGenTitle">নিরাপদ QR কোড তৈরি করুন</h2>
    <input type="text" id="qrGenInput" placeholder="https://example.com" />
    <button id="qrGenBtn" data-i18n="btnGenQr">QR তৈরি করুন</button>
    <div id="qr-output" style="display:none;"></div>
  </section>

  <!-- 3. SSH / Server Log Monitor -->
  <section id="logs" class="panel">
    <h2 data-i18n="logTitle">সার্ভার ও SSH লগ মনিটর</h2>
    <p class="desc" data-i18n="logDesc">সার্ভারের লগ পেস্ট করে ব্যর্থ লগইন, সন্দেহজনক IP এবং ফায়ারওয়াল রুল তৈরি করুন।</p>
    <textarea id="logInput" placeholder="Failed password for root from 192.168.1.50 port 44322 ssh2"></textarea>
    <div class="btn-row">
      <button id="analyzeLogBtn" data-i18n="btnAnalyzeLog">লগ বিশ্লেষণ করুন</button>
      <button class="secondary" id="demoLogBtn" data-i18n="btnDemoLog">নমুনা লগ দিন</button>
      <button class="secondary" id="exportCsvBtn" data-i18n="btnExportCsv">CSV ডাউনলোড</button>
    </div>
    <div id="logResult" class="result-box">
      <div id="logSummary" style="font-weight:600; margin-bottom:6px;"></div>
      <ul id="logList" class="reasons"></ul>
    </div>
  </section>

  <!-- 4. Password & Code Guard -->
  <section id="pass" class="panel">
    <h2 data-i18n="passTitle">পাসওয়ার্ড শক্তি ও কোড গার্ড</h2>
    <input type="password" id="passInput" placeholder="পাসওয়ার্ড লিখুন..." />
    <button id="checkPassBtn" data-i18n="btnCheckPass">শক্তি যাচাই করুন</button>
    <div id="passResult" class="result-box"></div>
    <hr style="border:0; border-top:1px solid var(--border); margin:18px 0;">
    <h2 style="font-size:1.1rem;" data-i18n="codeTitle">সোর্স কোড নিরাপত্তা চেক</h2>
    <textarea id="codeInput" placeholder='const password = "admin123"; eval(userInput);'></textarea>
    <button id="checkCodeBtn" data-i18n="btnCheckCode">কোড স্ক্যান করুন</button>
    <div id="codeResult" class="result-box"></div>
  </section>

  <!-- 5. Awareness Checklist & Quiz -->
  <section id="quiz" class="panel">
    <h2 data-i18n="quizTitle">সাইবার সচেতনতা চেকলিস্ট</h2>
    <div class="progress-wrap"><div id="checkProgress" class="progress-bar"></div></div>
    <div id="checklist">
      <label class="check-item"><input type="checkbox" class="sec-check" /> <span data-i18n="chk1">সব অ্যাকাউন্টে 2FA (টু-ফ্যাক্টর অথেনটিকেশন) চালু করেছি।</span></label>
      <label class="check-item"><input type="checkbox" class="sec-check" /> <span data-i18n="chk2">কখনোই কারো সাথে OTP বা পিন শেয়ার করি না।</span></label>
      <label class="check-item"><input type="checkbox" class="sec-check" /> <span data-i18n="chk3">অজানা QR কোড বা শর্ট লিংকে সরাসরি ক্লিক করি না।</span></label>
      <label class="check-item"><input type="checkbox" class="sec-check" /> <span data-i18n="chk4">প্রতিটি গুরুত্বপূর্ণ অ্যাকাউন্টে আলাদা ও শক্তিশালী পাসওয়ার্ড ব্যবহার করি।</span></label>
    </div>
  </section>

  <p class="footer-note" data-i18n="footerNote">১০০% লোকাল ডিফেন্সিভ টুল • কোনো ব্যক্তিগত তথ্য সার্ভারে পাঠানো হয় না।</p>
</main>

<script>
  // Multi-language dictionary (Global i18n)
  const i18n = {
    bn: {
      dir: "ltr", title: "সুরক্ষা শিল্ড", tabPhishing: "ফিশিং ও স্ক্যাম", tabQr: "QR স্ক্যানার", tabLogs: "লগ মনিটর", tabPass: "পাসওয়ার্ড ও কোড", tabQuiz: "সচেতনতা ও কুইজ",
      phishTitle: "ফিশিং লিংক ও স্ক্যাম মেসেজ ডিটেক্টর", phishDesc: "সন্দেহজনক URL বা মেসেজ এখানে পেস্ট করুন। এটি ১০০% লোকালভাবে ঝুঁকি বিশ্লেষণ করবে।",
      btnScan: "স্ক্যান করুন", btnClear: "ক্লিয়ার", btnDemoSafe: "নিরাপদ লিংক", btnDemoScam: "নকল বিকাশ লিংক",
      qrTitle: "নিরাপদ QR কোড স্ক্যানার ও জেনারেটর", qrDesc: "ক্যামেরা দিয়ে বা ছবি আপলোড করে QR স্ক্যান করুন। লিংক অটো-ওপেন হবে না—আগে ফিশিং স্ক্যানারে চেক হবে।",
      btnStartCam: "ক্যামেরা চালু করুন", btnStopCam: "বন্ধ করুন", btnUploadQr: "ছবি আপলোড করুন", qrGenTitle: "নিরাপদ QR কোড তৈরি করুন", btnGenQr: "QR তৈরি করুন",
      logTitle: "সার্ভার ও SSH লগ মনিটর", logDesc: "সার্ভারের লগ পেস্ট করে ব্যর্থ লগইন, সন্দেহজনক IP এবং ফায়ারওয়াল রুল তৈরি করুন।",
      btnAnalyzeLog: "লগ বিশ্লেষণ করুন", btnDemoLog: "নমুনা লগ দিন", btnExportCsv: "CSV ডাউনলোড",
      passTitle: "পাসওয়ার্ড শক্তি ও কোড গার্ড", btnCheckPass: "শক্তি যাচাই করুন", codeTitle: "সোর্স কোড নিরাপত্তা চেক", btnCheckCode: "কোড স্ক্যান করুন",
      quizTitle: "সাইবার সচেতনতা চেকলিস্ট", chk1: "সব অ্যাকাউন্টে 2FA চালু করেছি।", chk2: "কখনোই OTP বা পিন শেয়ার করি না।", chk3: "অজানা QR বা শর্ট লিংকে সরাসরি ক্লিক করি না।", chk4: "সব অ্যাকাউন্টে আলাদা শক্তিশালী পাসওয়ার্ড ব্যবহার করি।",
      footerNote: "১০০% লোকাল ডিফেন্সিভ টুল • কোনো ব্যক্তিগত তথ্য সার্ভারে পাঠানো হয় না।"
    },
    en: {
      dir: "ltr", title: "Shurokkha Shield", tabPhishing: "Phishing & Scam", tabQr: "QR Scanner", tabLogs: "Log Monitor", tabPass: "Password & Code", tabQuiz: "Checklist",
      phishTitle: "Phishing URL & Scam Detector", phishDesc: "Paste a suspicious URL or message to analyze risk locally.",
      btnScan: "Scan Now", btnClear: "Clear", btnDemoSafe: "Safe Link", btnDemoScam: "Fake Offer Link",
      qrTitle: "Safe QR Code Scanner & Generator", qrDesc: "Scan via camera or image. URLs never auto-open—they go to the scanner first.",
      btnStartCam: "Start Camera", btnStopCam: "Stop", btnUploadQr: "Upload Image", qrGenTitle: "Generate Safe QR Code", btnGenQr: "Generate QR",
      logTitle: "Server & SSH Log Monitor", logDesc: "Paste logs to detect failed logins and generate firewall rules.",
      btnAnalyzeLog: "Analyze Logs", btnDemoLog: "Sample Logs", btnExportCsv: "Export CSV",
      passTitle: "Password Strength & Code Guard", btnCheckPass: "Check Strength", codeTitle: "Source Code Security Check", btnCheckCode: "Scan Code",
      quizTitle: "Cyber Awareness Checklist", chk1: "Enabled 2FA on all important accounts.", chk2: "Never share OTP or PIN with anyone.", chk3: "Never open unknown QR codes directly.", chk4: "Use unique strong passwords everywhere.",
      footerNote: "100% Local Defensive Tool • No personal data leaves your device."
    },
    hi: { dir: "ltr", title: "सुरक्षा शील्ड", tabPhishing: "फ़िशिंग स्कैन", tabQr: "QR स्कैनर", tabLogs: "लॉग मॉनिटर", tabPass: "पासवर्ड गार्ड", tabQuiz: "जागरूकता", btnScan: "स्कैन करें", btnClear: "साफ़ करें", footerNote: "100% लोकल डिफेंसिव टूल।" },
    ur: { dir: "rtl", title: "سرکشا شیلڈ", tabPhishing: "فشنگ اسکین", tabQr: "QR اسکینر", tabLogs: "لاگ مانیٹر", tabPass: "پاس ورڈ گارڈ", tabQuiz: "آگاہی", btnScan: "اسکین کریں", btnClear: "صاف کریں", footerNote: "100% لوکل ڈیفینسو ٹول۔" },
    ar: { dir: "rtl", title: "درع الحماية", tabPhishing: "فحص الروابط", tabQr: "ماسح QR", tabLogs: "مراقب السجلات", tabPass: "كلمة المرور", tabQuiz: "الوعي", btnScan: "فحص الآن", btnClear: "مسح", footerNote: "أداة دفاعية محلية 100%." },
    es: { dir: "ltr", title: "Escudo Shurokkha", tabPhishing: "Phishing", tabQr: "Escáner QR", tabLogs: "Registros", tabPass: "Contraseña", tabQuiz: "Conciencia", btnScan: "Escanear", btnClear: "Limpiar", footerNote: "Herramienta defensiva 100% local." }
  };

  function applyLang(lang) {
    const dict = i18n[lang] || i18n.bn;
    document.documentElement.lang = lang;
    document.documentElement.dir = dict.dir || "ltr";
    document.getElementById("appTitle").textContent = dict.title || i18n.en.title;
    document.querySelectorAll("[data-i18n]").forEach(el => {
      const key = el.getAttribute("data-i18n");
      el.textContent = dict[key] || i18n.en[key] || el.textContent;
    });
  }
  document.getElementById("langSelect").addEventListener("change", e => applyLang(e.target.value));

  // Theme Toggle
  document.getElementById("themeBtn").addEventListener("click", () => {
    document.body.classList.toggle("light");
    document.getElementById("themeBtn").textContent = document.body.classList.contains("light") ? "🌙" : "☀️";
  });

  // Tab Navigation
  document.querySelectorAll("nav button").forEach(btn => {
    btn.addEventListener("click", () => {
      document.querySelectorAll("nav button, .panel").forEach(el => el.classList.remove("active"));
      btn.classList.add("active");
      document.getElementById(btn.dataset.tab).classList.add("active");
    });
  });

  // Phishing & Scam Scanner (Safe textContent rendering)
  function scanUrlText(raw) {
    const input = raw.trim();
    if (!input) return;
    let score = 0;
    const reasons = [];
    const lower = input.toLowerCase();

    if (/javascript:|data:|vbscript:/i.test(input)) {
      score += 65;
      reasons.push("বিপজ্জনক প্রোটোকল (javascript:/data:) শনাক্ত হয়েছে।");
    }
    if (/http:\/\//i.test(input)) {
      score += 20;
      reasons.push("লিংকটি অনিরাপদ HTTP ব্যবহার করছে (HTTPS নয়)।");
    }
    if (/\]\(http|\s{2,}/.test(input)) {
      score += 40;
      reasons.push("URL-এর ফরম্যাট অস্বাভাবিক — এটি লিংক লুকানোর চেষ্টা হতে পারে।");
    }
    if (/(free|offer|win|gift|verify|login|otp|pin|bkash|nagad|claim|prize|bonus)/i.test(lower)) {
      score += 35;
      reasons.push("প্রতারণামূলক বা জরুরি শব্দ (Offer/OTP/bKash/Login) পাওয়া গেছে।");
    }
    if (/\.(xyz|top|tk|ml|ga|cf|gq|click|zip)(\/|$|\?)/i.test(lower)) {
      score += 25;
      reasons.push("সন্দেহজনক ফ্রি/উচ্চ-ঝুঁকিপূর্ণ ডোমেইন এক্সটেনশন ব্যবহৃত হয়েছে।");
    }
    if (/(\d{1,3}\.){3}\d{1,3}/.test(lower)) {
      score += 30;
      reasons.push("ডোমেইনের বদলে সরাসরি IP অ্যাড্রেস ব্যবহার করা হয়েছে।");
    }

    score = Math.min(100, score);
    const box = document.getElementById("phishResult");
    const badge = document.getElementById("riskBadge");
    const scoreText = document.getElementById("riskScoreText");
    const list = document.getElementById("riskReasons");

    box.style.display = "block";
    list.textContent = "";
    scoreText.textContent = "ঝুঁকি স্কোর: " + score + " / 100";

    if (score >= 55) {
      badge.className = "risk-badge risk-high";
      badge.textContent = "উচ্চ ঝুঁকি — ক্লিক করবেন না!";
    } else if (score >= 25) {
      badge.className = "risk-badge risk-warn";
      badge.textContent = "মাঝারি ঝুঁকি — সতর্ক থাকুন";
    } else {
      badge.className = "risk-badge risk-safe";
      badge.textContent = "প্রাথমিকভাবে নিরাপদ (কম ঝুঁকি)";
      if (reasons.length === 0) reasons.push("সাধারণ প্যাটার্ন পরীক্ষায় কোনো সন্দেহজনক চিহ্ন পাওয়া যায়নি।");
    }

    reasons.forEach(r => {
      const li = document.createElement("li");
      li.textContent = r;
      list.appendChild(li);
    });
  }

  document.getElementById("scanBtn").addEventListener("click", () => scanUrlText(document.getElementById("urlInput").value));
  document.getElementById("clearUrlBtn").addEventListener("click", () => {
    document.getElementById("urlInput").value = "";
    document.getElementById("phishResult").style.display = "none";
  });
  document.getElementById("demoSafeBtn").addEventListener("click", () => {
    document.getElementById("urlInput").value = "https://google.com";
    scanUrlText("https://google.com");
  });
  document.getElementById("demoScamBtn").addEventListener("click", () => {
    const scam = "http://free-bkash-offer-login-verify.xyz/claim";
    document.getElementById("urlInput").value = scam;
    scanUrlText(scam);
  });

  // Universal QR Scanner & Generator
  let html5Qr = null;
  function handleDecodedQr(decodedText) {
    document.getElementById("urlInput").value = decodedText;
    document.querySelector('nav button[data-tab="phishing"]').click();
    scanUrlText(decodedText);
  }
  document.getElementById("startCamBtn").addEventListener("click", async () => {
    if (!window.Html5Qrcode) return;
    if (!html5Qr) html5Qr = new Html5Qrcode("qr-reader");
    try {
      await html5Qr.start({ facingMode: "environment" }, { fps: 10, qrbox: 220 }, text => {
        html5Qr.stop();
        handleDecodedQr(text);
      });
    } catch (err) {
      alert("ক্যামেরা চালু করা যায়নি। পারমিশন চেক করুন বা ছবি আপলোড করুন।");
    }
  });
  document.getElementById("stopCamBtn").addEventListener("click", () => {
    if (html5Qr) html5Qr.stop().catch(() => {});
  });
  document.getElementById("qrFileInput").addEventListener("change", async e => {
    const file = e.target.files[0];
    if (!file || !window.Html5Qrcode) return;
    const tempQr = new Html5Qrcode("qr-reader");
    try {
      const text = await tempQr.scanFile(file, true);
      handleDecodedQr(text);
    } catch (err) {
      alert("এই ছবিতে কোনো স্পষ্ট QR কোড পাওয়া যায়নি।");
    }
  });
  document.getElementById("qrGenBtn").addEventListener("click", () => {
    const val = document.getElementById("qrGenInput").value.trim();
    const out = document.getElementById("qr-output");
    if (!val || !window.QRCode) return;
    out.textContent = "";
    out.style.display = "flex";
    new QRCode(out, { text: val, width: 180, height: 180 });
  });

  // SSH / Server Log Monitor
  let lastCsvRows = [];
  document.getElementById("demoLogBtn").addEventListener("click", () => {
    document.getElementById("logInput").value =
      "Dec 29 10:15:01 server sshd[1234]: Failed password for root from 192.168.1.50 port 44322 ssh2\n" +
      "Dec 29 10:15:03 server sshd[1234]: Failed password for root from 192.168.1.50 port 44324 ssh2\n" +
      "Dec 29 10:15:05 server sshd[1234]: Failed password for admin from 10.0.0.99 port 51200 ssh2";
  });
  document.getElementById("analyzeLogBtn").addEventListener("click", () => {
    const lines = document.getElementById("logInput").value.split("\n").filter(Boolean);
    const counts = {};
    let totalFailed = 0;
    lines.forEach(line => {
      if (/failed password/i.test(line)) {
        totalFailed++;
        const match = line.match(/from\s+([\d.]+)/i);
        if (match) counts[match[1]] = (counts[match[1]] || 0) + 1;
      }
    });
    const box = document.getElementById("logResult");
    const summary = document.getElementById("logSummary");
    const list = document.getElementById("logList");
    box.style.display = "block";
    list.textContent = "";
    lastCsvRows = [["IP", "Failed_Attempts", "Firewall_Rule"]];
    summary.textContent = "মোট ব্যর্থ লগইন: " + totalFailed;
    Object.entries(counts).forEach(([ip, c]) => {
      const rule = "sudo ufw deny from " + ip;
      lastCsvRows.push([ip, c, rule]);
      const li = document.createElement("li");
      li.textContent = ip + " (" + c + " বার) → সাজেশন: " + rule;
      list.appendChild(li);
    });
  });
  document.getElementById("exportCsvBtn").addEventListener("click", () => {
    if (lastCsvRows.length <= 1) return;
    const csv = lastCsvRows.map(r => r.join(",")).join("\n");
    const blob = new Blob([csv], { type: "text/csv" });
    const a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = "shurokkha-log-report.csv";
    a.click();
  });

  // Password & Code Guard
  document.getElementById("checkPassBtn").addEventListener("click", () => {
    const p = document.getElementById("passInput").value;
    const box = document.getElementById("passResult");
    box.style.display = "block";
    let pts = 0;
    if (p.length >= 8) pts++;
    if (p.length >= 12) pts++;
    if (/[A-Z]/.test(p) && /[a-z]/.test(p)) pts++;
    if (/\d/.test(p)) pts++;
    if (/[^A-Za-z0-9]/.test(p)) pts++;
    box.textContent = pts >= 4 ? "ফলাফল: শক্তিশালী পাসওয়ার্ড (Strong)" : pts >= 2 ? "ফলাফল: মাঝারি পাসওয়ার্ড (Medium)" : "ফলাফল: খুবই দুর্বল পাসওয়ার্ড (Weak)";
  });
  document.getElementById("checkCodeBtn").addEventListener("click", () => {
    const code = document.getElementById("codeInput").value;
    const box = document.getElementById("codeResult");
    box.style.display = "block";
    const alerts = [];
    if (/password\s*=\s*["'][^"']+["']/i.test(code)) alerts.push("হার্ডকোডেড পাসওয়ার্ড পাওয়া গেছে!");
    if (/\beval\s*\(/.test(code)) alerts.push("অনিরাপদ eval() ফাংশন পাওয়া গেছে!");
    if (/innerHTML\s*=/.test(code)) alerts.push("XSS ঝুঁকিপূর্ণ innerHTML ব্যবহৃত হয়েছে—textContent ব্যবহার করুন।");
    box.textContent = alerts.length ? "সতর্কতা: " + alerts.join(" | ") : "কোনো সাধারণ নিরাপত্তা ত্রুটি পাওয়া যায়নি।";
  });

  // Checklist progress
  document.querySelectorAll(".sec-check").forEach(cb => {
    cb.addEventListener("change", () => {
      const all = document.querySelectorAll(".sec-check");
      const done = document.querySelectorAll(".sec-check:checked");
      document.getElementById("checkProgress").style.width = ((done.length / all.length) * 100) + "%";
    });
  });

  // Register Service Worker for PWA
  if ("serviceWorker" in navigator) {
    navigator.serviceWorker.register("service-worker.js").catch(() => {});
  }
</script>
</body>
</html>
