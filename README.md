<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#0b57d0">
<link rel="manifest" href="manifest.json">
<title>ALL INDIA NO 1 — v54</title>
<style>
  :root { --p:#0b57d0; --bg:#f4f6fa; --card:#fff; --txt:#1a1a1a; --mut:#666; --ok:#0a7d3c; --warn:#b45309; --bd:#e0e4ec; }
  * { box-sizing:border-box; font-family:system-ui,-apple-system,sans-serif; }
  body { margin:0; background:var(--bg); color:var(--txt); padding-bottom:88px; }
  header { background:var(--p); color:#fff; padding:12px 14px; display:flex; justify-content:space-between; align-items:center; position:sticky; top:0; z-index:10; gap:8px; flex-wrap:wrap; }
  header h1 { margin:0; font-size:16px; }
  .hdr-actions { display:flex; gap:6px; flex-wrap:wrap; }
  header button { background:rgba(255,255,255,.2); color:#fff; border:0; padding:6px 10px; border-radius:8px; font-weight:600; cursor:pointer; font-size:12px; }
  .netbar { background:#e8f0fe; color:#0b57d0; font-size:12px; padding:6px 12px; display:flex; justify-content:space-between; align-items:center; border-bottom:1px solid var(--bd); gap:8px; flex-wrap:wrap; }
  .tabs { display:grid; grid-template-columns:repeat(4,1fr); background:#fff; border-bottom:1px solid var(--bd); }
  .tab { padding:11px 4px; text-align:center; font-size:13px; font-weight:600; color:var(--mut); cursor:pointer; border-bottom:3px solid transparent; }
  .tab.active { color:var(--p); border-color:var(--p); }
  .wrap { padding:12px; max-width:620px; margin:0 auto; }
  .card { background:var(--card); border:1px solid var(--bd); border-radius:12px; padding:14px; margin-bottom:12px; }
  .card h2 { margin:0 0 8px; font-size:15px; }
  .row { display:flex; justify-content:space-between; align-items:center; padding:7px 0; border-bottom:1px dashed var(--bd); font-size:13px; gap:8px; }
  .row:last-child { border:0; }
  label { display:block; font-size:12px; color:var(--mut); margin:8px 0 4px; font-weight:600; }
  input, select, textarea { width:100%; padding:10px; border:1px solid var(--bd); border-radius:8px; font-size:14px; background:#fff; }
  textarea { min-height:88px; font-family:ui-monospace,monospace; font-size:12px; }
  .grid2 { display:grid; grid-template-columns:1fr 1fr; gap:8px; }
  .grid3 { display:grid; grid-template-columns:repeat(3,1fr); gap:8px; margin-top:8px; }
  .stat { background:#f8fafc; border:1px solid var(--bd); border-radius:10px; padding:8px; text-align:center; }
  .stat b { display:block; font-size:15px; color:var(--p); }
  .stat span { font-size:11px; color:var(--mut); }
  .btn { width:100%; padding:11px; border:0; border-radius:9px; font-size:14px; font-weight:700; cursor:pointer; margin-top:10px; }
  .btn-p { background:var(--p); color:#fff; }
  .btn-ok { background:var(--ok); color:#fff; }
  .btn-g { background:#eef2f7; color:var(--txt); }
  .split-box { background:#f0f6ff; border:1px solid #c9ddff; border-radius:10px; padding:10px; margin-top:10px; font-size:14px; }
  .phase-btns { display:grid; grid-template-columns:repeat(3,1fr); gap:6px; margin-top:8px; }
  .phase-btns button { padding:8px 4px; font-size:12px; border:1px solid var(--bd); border-radius:8px; background:#fff; font-weight:700; cursor:pointer; }
  .phase-btns button.active { background:var(--p); color:#fff; border-color:var(--p); }
  .chips { display:flex; flex-wrap:wrap; gap:6px; margin-top:8px; }
  .chip { font-size:12px; padding:6px 9px; border-radius:99px; border:1px solid var(--bd); background:#f8fafc; cursor:pointer; }
  .chip.active { background:#e8f0fe; border-color:var(--p); color:var(--p); font-weight:700; }
  .badge { display:inline-block; padding:3px 8px; border-radius:99px; font-size:11px; font-weight:700; background:#e8f0fe; color:var(--p); }
  .chk { display:flex; align-items:center; gap:8px; font-size:13px; padding:5px 0; }
  .chk input { width:auto; }
  .joke-box { background:#fffbeb; border:1px solid #fde68a; border-radius:10px; padding:10px; font-size:13px; color:#78350f; display:flex; justify-content:space-between; align-items:center; gap:8px; }
  .joke-box button { border:0; background:#f59e0b; color:#fff; padding:6px 10px; border-radius:8px; font-weight:700; cursor:pointer; white-space:nowrap; }
  .hidden { display:none !important; }
  .modal-bg { position:fixed; inset:0; background:rgba(0,0,0,.45); display:flex; align-items:flex-end; justify-content:center; z-index:50; }
  .modal { background:#fff; width:100%; max-width:620px; border-radius:16px 16px 0 0; padding:16px; max-height:92vh; overflow:auto; }
</style>
</head>
<body>
<header>
  <h1>ALL INDIA NO 1 <span style="font-size:11px;opacity:.85;">v54</span></h1>
  <div class="hdr-actions">
    <button id="installBtn" class="hidden" onclick="installPWA()">Install App</button>
    <button type="button" onclick="openAddJob()">+ Kaam Jorain</button>
    <button type="button" onclick="openProvider()">Partner / Rate</button>
    <button type="button" onclick="openLaunch()">Launch</button>
    <button type="button" onclick="openOwner()">Owner</button>
  </div>
</header>
<div class="netbar">
  <span id="netStatus">Status: Checking...</span>
  <span id="queueBadge">Queue: 0</span>
  <span id="partnerSummary">Partner: Self-rate ready</span>
</div>
<div class="tabs">
  <div class="tab active" onclick="switchTab('rozgar',this)">Rozgar</div>
  <div class="tab" onclick="switchTab('ride',this)">Ride</div>
  <div class="tab" onclick="switchTab('bazaar',this)">Bazaar</div>
  <div class="tab" onclick="switchTab('delivery',this)">Delivery</div>
</div>
<div class="wrap">
  <div id="reqBanner" class="card hidden" style="border-color:#0b57d0;background:#eef5ff;">
    <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;">
      <div>
        <strong id="reqBannerTitle">Naya kaam approval ke liye aaya hai</strong>
        <div id="reqBannerSub" style="font-size:12px;color:#444;"></div>
      </div>
      <button type="button" class="btn btn-ok" style="width:auto;margin:0;padding:8px 12px;" onclick="approveTopRequest()">1-Tap Approve &amp; Add</button>
    </div>
  </div>
  <div class="card">
    <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;">
      <h2 id="modTitle" style="margin:0;">Rozgar (20 Kaam)</h2>
      <div style="display:flex;gap:6px;align-items:center;">
        <span class="badge" id="modAvailBadge">Open: 0 • 20 options</span>
        <span class="badge" id="activePhaseBadge">Phase 3</span>
      </div>
    </div>
    <p id="modDesc" style="margin:6px 0 0;font-size:13px;color:var(--mut);">Worker / Provider apna rate khud select karega; platform sirf commission lega.</p>
    <div style="margin-top:10px;">
      <div id="modChipsLabel" style="font-size:12px;font-weight:700;color:var(--mut);">20 Essential Categories (Tap to fill)</div>
      <div class="chips" id="modChips"></div>
    </div>
  </div>
  <div class="card">
    <h2>Booking, Split &amp; Settlement</h2>
    <div class="grid2">
      <div><label for="custName">Customer / Buyer Name</label><input type="text" id="custName" placeholder="Optional"></div>
      <div><label for="areaPin">Area / Pin Code</label><input type="text" id="areaPin" placeholder="e.g. 400001"></div>
    </div>
    <label for="taskAmt">Kaam / Ride / Order Amount (₹)</label>
    <input type="number" id="taskAmt" value="100" min="1" oninput="updateSplit()">
    <div class="grid2">
      <div><label for="taskNote">Kaam / Order Detail</label><input type="text" id="taskNote" placeholder="e.g. Electrician, Auto"></div>
      <div><label for="payStatus">Settlement Status</label>
        <select id="payStatus">
          <option value="Pending">Pending</option>
          <option value="UTR Submitted">UTR Submitted</option>
          <option value="Verified">Verified</option>
          <option value="Dispute">Dispute</option>
        </select>
      </div>
    </div>
    <label for="utrInput">UPI UTR / Ref No. (dispute &amp; proof)</label>
    <input type="text" id="utrInput" placeholder="e.g. 635912345678">
    <div class="split-box">
      <div class="row"><span>Company Commission (<strong id="pctOut">30</strong>%)</span><strong id="compOut">₹30</strong></div>
      <div class="row"><span>Worker / Provider ko milega</span><strong id="provOut" style="color:var(--ok);">₹70</strong></div>
      <div class="row" style="font-size:12px;color:var(--mut);"><span>Max Cap per task</span><span id="capOut">No cap</span></div>
    </div>
    <button type="button" class="btn btn-ok" onclick="payCommissionUPI()">Company Commission Pay Karein (UPI)</button>
    <button type="button" class="btn btn-p" onclick="saveRecord()">Record Save Karein + Sync</button>
    <button type="button" class="btn btn-g" onclick="submitForApproval()">Request Bhejein (Mail + Inbox)</button>
    <button type="button" class="btn btn-g" onclick="pullRemoteLogs(false)">Pull Live Logs (Supabase / Sheet)</button>
    <div class="card" style="margin-top:10px;padding:10px;margin-bottom:4px;">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;">
        <strong style="font-size:13px;">Pending Approval Queue (<span id="reqCount">0</span>)</strong>
        <button type="button" class="btn btn-g" style="width:auto;margin:0;padding:5px 10px;font-size:12px;" onclick="pasteApprovalCode()">Paste Req</button>
      </div>
      <div id="reqList" style="font-size:12px;color:var(--mut);margin-top:6px;">Koi pending request nahi.</div>
    </div>
    <div style="display:flex;gap:6px;margin-top:8px;flex-wrap:wrap;">
      <button type="button" class="btn btn-g" style="margin:0;flex:1;" onclick="shareReceiptWA()">WhatsApp Receipt</button>
      <button type="button" class="btn btn-g" style="margin:0;flex:1;" onclick="exportCsv()">Copy CSV</button>
      <button type="button" class="btn btn-g" style="margin:0;flex:1;" onclick="downloadFile('csv')">DL .CSV</button>
      <button type="button" class="btn btn-g" style="margin:0;flex:1;" onclick="downloadFile('json')">DL .JSON</button>
    </div>
    <div style="display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;">
      <button type="button" class="btn btn-g" style="margin:0;flex:1;" onclick="flushQueue()">Retry Sync Queue</button>
      <button type="button" class="btn btn-g" style="margin:0;flex:1;" onclick="clearLogs()">Clear Logs</button>
      <button type="button" class="btn btn-g" style="margin:0;flex:1;" onclick="openLegal()">Privacy</button>
    </div>
    <div id="syncStatus" style="font-size:11px;color:var(--mut);margin-top:6px;">Sync: Local ready</div>
  </div>
  <div class="card">
    <h2>Summary &amp; Recent Records (Tap to Cycle Status)</h2>
    <div class="grid3">
      <div class="stat"><b id="sumAmt">₹0</b><span>Total Volume</span></div>
      <div class="stat"><b id="sumCo" style="color:var(--ok);">₹0</b><span>Company Comm</span></div>
      <div class="stat"><b id="sumProv">₹0</b><span>Provider Payout</span></div>
    </div>
    <div class="grid2" style="margin-top:8px;">
      <div><label for="filterStatus">Status Filter</label>
        <select id="filterStatus" onchange="renderLogs()">
          <option value="ALL">All Statuses</option>
          <option value="Pending">Pending</option>
          <option value="UTR Submitted">UTR Submitted</option>
          <option value="Verified">Verified</option>
          <option value="Dispute">Dispute</option>
        </select>
      </div>
      <div><label for="searchLog">Search Note / UTR / Pin</label><input type="text" id="searchLog" oninput="renderLogs()" placeholder="e.g. 6359 or Auto"></div>
    </div>
    <div id="logList" style="font-size:13px;color:var(--mut);margin-top:8px;">Abhi koi record save nahi hua hai.</div>
  </div>
  <div class="joke-box">
    <div id="jokeText">Loading joke...</div>
    <button type="button" onclick="nextJoke()">Next Joke</button>
  </div>
</div>
<div id="addJobModal" class="modal-bg hidden">
  <div class="modal">
    <div style="display:flex;justify-content:space-between;align-items:center;">
      <h2 style="margin:0;">Naya Kaam / Service Jorain</h2>
      <button type="button" onclick="closeAddJob()" style="border:0;background:#eee;padding:6px 10px;border-radius:8px;cursor:pointer;">Close</button>
    </div>
    <label for="newJobTab">Category / Tab</label>
    <select id="newJobTab">
      <option value="rozgar">Rozgar</option>
      <option value="ride">Ride</option>
      <option value="bazaar">Bazaar</option>
      <option value="delivery">Delivery</option>
    </select>
    <label for="newJobName">Kaam / Service Ka Naam</label>
    <input type="text" id="newJobName" placeholder="e.g. AC Installation / E-Rickshaw">
    <label for="newJobRate">Default Rate (₹)</label>
    <input type="number" id="newJobRate" min="1" value="250">
    <button type="button" class="btn btn-ok" onclick="addCustomJob()">Kaam Jorain &amp; Save Karein</button>
  </div>
</div>
<div id="providerModal" class="modal-bg hidden">
  <div class="modal">
    <div style="display:flex;justify-content:space-between;align-items:center;">
      <h2 style="margin:0;">Partner / Worker Rate Profile</h2>
      <button type="button" onclick="closeProvider()" style="border:0;background:#eee;padding:6px 10px;border-radius:8px;cursor:pointer;">Close</button>
    </div>
    <label>Naam / Shop / Driver Name</label><input type="text" id="pName" placeholder="e.g. Raju Electrician">
    <label>Phone / WhatsApp</label><input type="tel" id="pPhone" placeholder="98xxxxxxxx">
    <label>Apna Default Rate (₹)</label><input type="number" id="pRate" min="1" placeholder="e.g. 300">
    <button type="button" class="btn btn-p" onclick="savePartner()">Partner Rate Apply Karein</button>
  </div>
</div>
<div id="ownerModal" class="modal-bg hidden">
  <div class="modal">
    <div style="display:flex;justify-content:space-between;align-items:center;">
      <h2 style="margin:0;">Owner / Admin Panel</h2>
      <button type="button" onclick="closeOwner()" style="border:0;background:#eee;padding:6px 10px;border-radius:8px;cursor:pointer;">Close</button>
    </div>
    <div id="pinGate">
      <label>Owner PIN daalein (Default: 7758)</label>
      <input type="password" id="pinInput" placeholder="7758" inputmode="numeric">
      <button type="button" class="btn btn-p" onclick="unlockOwner()">Unlock Panel</button>
    </div>
    <div id="ownerControls" class="hidden">
      <div style="margin-top:12px;">
        <strong>Commission Phase Control (1-Click)</strong>
        <div class="phase-btns">
          <button type="button" id="pb1" onclick="setCommPhase(1)">Phase 1<br>(Launch)</button>
          <button type="button" id="pb2" onclick="setCommPhase(2)">Phase 2<br>(Growth)</button>
          <button type="button" id="pb3" onclick="setCommPhase(3)">Phase 3<br>(Target)</button>
        </div>
        <div id="phaseStatus" style="margin-top:8px;font-size:12px;color:#444;"></div>
      </div>
      <hr style="border:0;border-top:1px solid var(--bd);margin:14px 0;">
      <strong>Manual % Override &amp; Cap</strong>
      <div class="grid2">
        <div><label>Rozgar (%)</label><input type="number" id="ov_rozgar" min="0" max="100"></div>
        <div><label>Ride (%)</label><input type="number" id="ov_ride" min="0" max="100"></div>
        <div><label>Bazaar (%)</label><input type="number" id="ov_bazaar" min="0" max="100"></div>
        <div><label>Delivery (%)</label><input type="number" id="ov_delivery" min="0" max="100"></div>
      </div>
      <label>Max Commission Cap per task (₹, 0 = no cap)</label><input type="number" id="maxCap" min="0" value="0">
      <button type="button" class="btn btn-p" onclick="saveManualPct()">Custom % &amp; Cap Save Karein</button>
      <hr style="border:0;border-top:1px solid var(--bd);margin:14px 0;">
      <label>Company UPI ID (Payment Collection)</label><input type="text" id="ownerUpi" placeholder="example@upi">
      <label>Bank Account Number (Record / Receipt Only)</label><input type="text" id="ownerBankAcc" placeholder="e.g. 123456789012" inputmode="numeric">
      <label>IFSC Code (Record / Receipt Only)</label><input type="text" id="ownerBankIfsc" placeholder="e.g. SBIN0001234" style="text-transform:uppercase;">
      <label>Company Name</label><input type="text" id="ownerName" value="ALL INDIA NO 1">
      <label>Owner Email (Request Mail ke liye)</label><input type="email" id="ownerEmail" placeholder="aapka-email@gmail.com">
      <label>Naya Owner PIN (optional)</label><input type="password" id="newPin" placeholder="Leave blank to keep current" inputmode="numeric">
      <label>Remote Config JSON URL</label><input type="text" id="remoteCfgUrl" placeholder="https://example.com/ai1-config.json">
      <button type="button" class="btn btn-g" onclick="fetchRemoteConfig(false)">Remote Config Abhi Pull Karein</button>
      <label>Google Sheet / Webhook URL</label><input type="text" id="sheetUrl" placeholder="https://script.google.com/macros/s/.../exec">
      <label>Supabase REST Endpoint</label><input type="text" id="supaUrl" placeholder="https://xxxx.supabase.co/rest/v1/records">
      <label>Supabase Anon Key</label><input type="text" id="supaKey" placeholder="eyJ...">
      <button type="button" class="btn btn-g" onclick="saveSettings()">Sab Settings Save Karein</button>
      <hr style="border:0;border-top:1px solid var(--bd);margin:14px 0;">
      <strong>Backup / Restore JSON</strong>
      <div style="display:flex;gap:8px;margin-top:6px;">
        <button type="button" class="btn btn-g" style="margin:0;" onclick="exportBackup()">Export JSON</button>
        <button type="button" class="btn btn-g" style="margin:0;" onclick="importBackup()">Import JSON</button>
      </div>
      <textarea id="backupBox" style="margin-top:8px;" placeholder="Backup JSON yahan dikhega ya paste karein"></textarea>
    </div>
  </div>
</div>
<div id="launchModal" class="modal-bg hidden">
  <div class="modal">
    <div style="display:flex;justify-content:space-between;align-items:center;">
      <h2 style="margin:0;">Launch &amp; Play Store Checklist</h2>
      <button type="button" onclick="closeLaunch()" style="border:0;background:#eee;padding:6px 10px;border-radius:8px;cursor:pointer;">Close</button>
    </div>
    <p style="font-size:13px;color:var(--mut);margin:8px 0;">Host par real PNG icons, HTTPS, public Privacy URL, aur Play SHA-256 ke saath <code>.well-known/assetlinks.json</code> zaroori hai.</p>
    <div id="launchChecks"></div>
    <button type="button" class="btn btn-p" onclick="flushQueue()">Sync Config Snapshot</button>
    <label>PWA Templates</label>
    <div style="display:flex;gap:6px;">
      <button type="button" class="btn btn-g" style="margin:0;" onclick="showPwaTpl('manifest')">manifest</button>
      <button type="button" class="btn btn-g" style="margin:0;" onclick="showPwaTpl('sw')">sw.js</button>
      <button type="button" class="btn btn-g" style="margin:0;" onclick="showPwaTpl('assetlinks')">assetlinks</button>
    </div>
    <textarea id="pwaTplBox" style="margin-top:8px;" readonly></textarea>
  </div>
</div>
<div id="legalModal" class="modal-bg hidden">
  <div class="modal">
    <div style="display:flex;justify-content:space-between;align-items:center;">
      <h2 style="margin:0;">Privacy Policy &amp; Terms</h2>
      <button type="button" onclick="document.getElementById('legalModal').classList.add('hidden')" style="border:0;background:#eee;padding:6px 10px;border-radius:8px;cursor:pointer;">Close</button>
    </div>
    <p style="font-size:13px;color:#444;line-height:1.5;">
      <strong>ALL INDIA NO 1</strong> independent workers, drivers, sellers aur delivery partners ko self-selected rate par kaam aur commission calculation deta hai. UPI deep-link settlement ka final check UTR/screenshot se manual hota hai. Bade multi-user scale par Supabase RLS + backend webhook verification lagayein.
    </p>
  </div>
</div>
<script>
const MOD_ITEMS = {
  rozgar: [["Electrician",250],["Plumber",200],["Carpenter",300],["Painter",350],["AC Repair",400],["RO Service",250],["Mason",450],["Welder",350],["Driver",500],["Mechanic",300],["Cleaner",200],["Cook",400],["Babysitter",350],["Gardener",250],["Pest Control",500],["CCTV Tech",400],["Mobile Repair",250],["Tailor",200],["Barber",150],["Helper",300]],
  ride: [["Bike Taxi",60],["Auto Ride",120],["Mini Car",220],["Sedan Trip",350],["Outstation",1200],["Share Ride",80]],
  bazaar: [["Kirana Order",350],["Sabzi & Fruits",180],["Electronics",950],["Kapde",600],["Medicine",280],["Hardware",500]],
  delivery: [["Local Parcel",70],["Food Delivery",90],["COD Packet",110],["Express Courier",180],["Bulk Box",320]]
};
const MOD_INFO = {
  rozgar: { title: "Rozgar (20 Kaam)", desc: "Worker / Provider apna rate khud select karega; platform sirf commission lega.", label: "20 Essential Categories (Tap to fill)" },
  ride: { title: "Ride & Travel", desc: "Bike, Auto, Car trip ke options aur open bookings.", label: "Uplabdh Ride Options (Tap to fill)" },
  bazaar: { title: "Online Bazaar", desc: "Seller order categories aur open bazaar requests.", label: "Uplabdh Bazaar Categories (Tap to fill)" },
  delivery: { title: "Fast Delivery Hub", desc: "Parcel, COD aur courier tasks.", label: "Uplabdh Delivery Tasks (Tap to fill)" }
};
const COMM_PHASES = {
  1: { name: "Phase 1 (Launch)", rozgar: 30, ride: 30, bazaar: 30, delivery: 30 },
  2: { name: "Phase 2 (Growth)", rozgar: 30, ride: 30, bazaar: 30, delivery: 30 },
  3: { name: "Phase 3 (Target)", rozgar: 30, ride: 30, bazaar: 30, delivery: 30 }
};
const LAUNCH_ITEMS = ["manifest.json & real icon-192/512.png deployed","sw.js active over HTTPS",".well-known/assetlinks.json with Play SHA-256 live","Public Privacy Policy URL added in Play Console","Supabase RLS / webhook auth enabled for multi-user sync"];
const JOKES = ["Customer: Bhaiya commission kitna? Partner: 30% flat, aur kaam ke baad 100% khushi!","Auto wale bhaiya: Meter chalaun ya fixed? App: Partner ka rate, company ka 30%!","Kirana shop: Online aaye to customer badhenge. Owner: Bilkul, bas UPI ID sahi daalna!"];
const K_LOGS = "ai1_logs_v54", K_QUEUE = "ai1_queue_v54", K_REQS = "ai1_reqs_v54", K_CFG = "ai1_cfg_v54", K_PARTNER = "ai1_partner_v54", K_CHK = "ai1_chk_v54", K_CUSTOM_ITEMS = "ai1_custom_items_v54";
let activeTab = "rozgar", deferredPrompt = null, jokeIdx = 0, ownerAuthed = false;
function loadJson(k, fb) { try { return JSON.parse(localStorage.getItem(k) || JSON.stringify(fb)); } catch (_) { return fb; } }
function saveJson(k, v) { localStorage.setItem(k, JSON.stringify(v)); }
function getModItems(tab) { const custom = loadJson(K_CUSTOM_ITEMS, { rozgar:[], ride:[], bazaar:[], delivery:[] }); return [...(MOD_ITEMS[tab] || []), ...(custom[tab] || [])]; }
function openAddJob() { document.getElementById("newJobTab").value = activeTab; document.getElementById("newJobName").value = ""; document.getElementById("newJobRate").value = "250"; document.getElementById("addJobModal").classList.remove("hidden"); }
function closeAddJob() { document.getElementById("addJobModal").classList.add("hidden"); }
function addCustomJob() {
  const tab = document.getElementById("newJobTab").value, name = document.getElementById("newJobName").value.trim(), rate = Math.max(1, Number(document.getElementById("newJobRate").value || 0));
  if (!name) { alert("Kaam ka naam daalein."); return; }
  const custom = loadJson(K_CUSTOM_ITEMS, { rozgar:[], ride:[], bazaar:[], delivery:[] });
  custom[tab] = custom[tab] || []; custom[tab].push([name, rate]); saveJson(K_CUSTOM_ITEMS, custom); closeAddJob();
  if (tab === activeTab) renderModule(); else switchTab(tab, document.querySelectorAll(".tab")[["rozgar","ride","bazaar","delivery"].indexOf(tab)]);
  document.getElementById("taskNote").value = name; document.getElementById("taskAmt").value = rate; updateSplit(); alert("Naya kaam jur gaya.");
}
function defaultCfg() { return { pin:"7758", phase:3, cap:0, pct:{rozgar:30,ride:30,bazaar:30,delivery:30}, upi:"", bankAcc:"", bankIfsc:"", company:"ALL INDIA NO 1", email:"", remoteCfgUrl:"", sheetUrl:"", supaUrl:"", supaKey:"" }; }
function getCfg() { const d = defaultCfg(), s = loadJson(K_CFG, {}); return { ...d, ...s, pct: { ...d.pct, ...(s.pct || {}) } }; }
function setCfg(c) { saveJson(K_CFG, c); }
function esc(s) { return String(s ?? "").replace(/[&<>"']/g, m => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[m])); }
function switchTab(tab, el) { activeTab = tab; document.querySelectorAll(".tab").forEach(t => t.classList.remove("active")); if (el) el.classList.add("active"); renderModule(); updateSplit(); renderLogs(); }
function renderModule() {
  const info = MOD_INFO[activeTab], items = getModItems(activeTab), logs = loadJson(K_LOGS, []), openCount = logs.filter(r => r.tab === activeTab && r.status !== "Verified").length;
  document.getElementById("modTitle").textContent = info.title; document.getElementById("modDesc").textContent = info.desc; document.getElementById("modChipsLabel").textContent = info.label;
  document.getElementById("modAvailBadge").textContent = `Open: ${openCount} • ${items.length} options`;
  const cfg = getCfg(); document.getElementById("activePhaseBadge").textContent = `Phase ${cfg.phase} (${cfg.pct[activeTab]}%)`;
  document.getElementById("modChips").innerHTML = items.map(([name, rate]) => `<span class="chip" onclick="fillItem('${esc(name)}',${rate},this)">${esc(name)} ₹${rate}</span>`).join("");
}
function fillItem(name, rate, el) { document.querySelectorAll(".chip").forEach(c => c.classList.remove("active")); if (el) el.classList.add("active"); document.getElementById("taskNote").value = name; document.getElementById("taskAmt").value = rate; updateSplit(); }
function calcSplit(amt, tab) { const cfg = getCfg(), pct = Number(cfg.pct[tab] ?? 30); let comp = Math.round((amt * pct) / 100); if (cfg.cap > 0 && comp > cfg.cap) comp = cfg.cap; if (comp > amt) comp = amt; return { pct, comp, prov: Math.max(0, amt - comp), cap: cfg.cap }; }
function updateSplit() { const amt = Math.max(0, Number(document.getElementById("taskAmt").value || 0)), sp = calcSplit(amt, activeTab); document.getElementById("pctOut").textContent = sp.pct; document.getElementById("compOut").textContent = `₹${sp.comp}`; document.getElementById("provOut").textContent = `₹${sp.prov}`; document.getElementById("capOut").textContent = sp.cap > 0 ? `₹${sp.cap}` : "No cap (0)"; }
function payCommissionUPI() { const cfg = getCfg(); if (!cfg.upi) { alert("Pehle Owner Panel mein Company UPI ID daalein."); openOwner(); return; } const amt = Math.max(1, Number(document.getElementById("taskAmt").value || 0)), sp = calcSplit(amt, activeTab); location.href = `upi://pay?pa=${encodeURIComponent(cfg.upi)}&pn=${encodeURIComponent(cfg.company)}&am=${sp.comp}&cu=INR&tn=${encodeURIComponent(`${cfg.company} ${activeTab.toUpperCase()} Comm`)}`; }
function buildRecord() { const amt = Math.max(1, Number(document.getElementById("taskAmt").value || 0)), sp = calcSplit(amt, activeTab), partner = loadJson(K_PARTNER, {}), items = getModItems(activeTab); return { id:"AI1-"+Date.now(), ts:new Date().toLocaleString("en-IN"), tab:activeTab, cust:document.getElementById("custName").value.trim(), pin:document.getElementById("areaPin").value.trim(), note:document.getElementById("taskNote").value.trim()||(items[0]?items[0][0]:"Service"), partner:partner.name||"", amt, pct:sp.pct, comp:sp.comp, prov:sp.prov, status:document.getElementById("payStatus").value, utr:document.getElementById("utrInput").value.trim() }; }
function saveRecord() { const rec = buildRecord(), logs = loadJson(K_LOGS, []); logs.unshift(rec); saveJson(K_LOGS, logs); enqueueSync({type:"record",data:rec}); renderModule(); renderLogs(); flushQueue(); }
function submitForApproval() { const rec = buildRecord(), reqs = loadJson(K_REQS, []); reqs.unshift(rec); saveJson(K_REQS, reqs); renderReqs(); const cfg = getCfg(); if (cfg.email) window.open(`mailto:${encodeURIComponent(cfg.email)}?subject=${encodeURIComponent("AI1 Approval Req: "+rec.id)}&body=${encodeURIComponent(JSON.stringify(rec,null,2))}`,"_blank"); alert("Request queue mein add ho gayi."); }
function pasteApprovalCode() { const raw = prompt("Request JSON paste karein:"); if (!raw) return; try { const rec = JSON.parse(raw), reqs = loadJson(K_REQS, []); reqs.unshift(rec); saveJson(K_REQS, reqs); renderReqs(); } catch (_) { alert("Invalid JSON"); } }
function approveTopRequest() { const reqs = loadJson(K_REQS, []); if (!reqs.length) return; const top = reqs.shift(); top.status = "Verified"; saveJson(K_REQS, reqs); const logs = loadJson(K_LOGS, []); logs.unshift(top); saveJson(K_LOGS, logs); enqueueSync({type:"record",data:top}); renderReqs(); renderModule(); renderLogs(); flushQueue(); }
function renderReqs() { const reqs = loadJson(K_REQS, []); document.getElementById("reqCount").textContent = reqs.length; const banner = document.getElementById("reqBanner"), list = document.getElementById("reqList"); if (!reqs.length) { banner.classList.add("hidden"); list.textContent = "Koi pending request nahi."; return; } banner.classList.remove("hidden"); document.getElementById("reqBannerTitle").textContent = `Pending: ${reqs[0].tab.toUpperCase()} — ${reqs[0].note} (₹${reqs[0].amt})`; document.getElementById("reqBannerSub").textContent = `Comm: ₹${reqs[0].comp} • Partner: ₹${reqs[0].prov}`; list.innerHTML = reqs.slice(0,5).map(r => `<div class="row"><span>${esc(r.tab)} • ${esc(r.note)} (₹${r.amt})</span><span>${esc(r.id)}</span></div>`).join(""); }
function enqueueSync(item) { const q = loadJson(K_QUEUE, []); q.push(item); saveJson(K_QUEUE, q); updateQueueBadge(); }
function updateQueueBadge() { document.getElementById("queueBadge").textContent = `Queue: ${loadJson(K_QUEUE, []).length}`; }
async function flushQueue() { const q = loadJson(K_QUEUE, []); if (!q.length) { document.getElementById("syncStatus").textContent = "Sync: Up to date"; return; } const cfg = getCfg(); if (!navigator.onLine || (!cfg.sheetUrl && !(cfg.supaUrl && cfg.supaKey))) { document.getElementById("syncStatus").textContent = `Sync: ${q.length} queued (offline/no endpoint)`; return; } const rem = []; for (const item of q) { let ok = false; try { if (cfg.sheetUrl) { const r = await fetch(cfg.sheetUrl,{method:"POST",mode:"no-cors",body:JSON.stringify(item)}); if (r) ok = true; } if (cfg.supaUrl && cfg.supaKey && item.type === "record") { const r = await fetch(cfg.supaUrl,{method:"POST",headers:{"Content-Type":"application/json",apikey:cfg.supaKey,Authorization:"Bearer "+cfg.supaKey},body:JSON.stringify(item.data)}); if (r.ok) ok = true; } } catch (_) {} if (!ok && !cfg.sheetUrl) rem.push(item); } saveJson(K_QUEUE, rem); updateQueueBadge(); document.getElementById("syncStatus").textContent = rem.length ? `Sync: ${rem.length} pending` : "Sync: Sent"; }
async function pullRemoteLogs(silent) { const cfg = getCfg(); if (!cfg.supaUrl || !cfg.supaKey) { if (!silent) alert("Owner Panel mein Supabase URL & Key daalein."); return; } try { const r = await fetch(cfg.supaUrl+"?order=id.desc&limit=50",{headers:{apikey:cfg.supaKey,Authorization:"Bearer "+cfg.supaKey}}); if (!r.ok) throw new Error("HTTP "+r.status); const rows = await r.json(); if (Array.isArray(rows) && rows.length) { saveJson(K_LOGS, rows); renderLogs(); renderModule(); } if (!silent) alert("Live logs pulled."); } catch (e) { if (!silent) alert("Pull failed: "+e.message); } }
function cycleStatus(id) { const order = ["Pending","UTR Submitted","Verified","Dispute"], logs = loadJson(K_LOGS, []), r = logs.find(x => x.id === id); if (!r) return; r.status = order[(order.indexOf(r.status)+1)%order.length]; if (r.status === "UTR Submitted" && !r.utr) { const u = prompt("UTR number (optional):",""); if (u) r.utr = u.trim(); } saveJson(K_LOGS, logs); renderLogs(); }
function renderLogs() { const logs = loadJson(K_LOGS, []), st = document.getElementById("filterStatus").value, q = (document.getElementById("searchLog").value||"").toLowerCase().trim(), filtered = logs.filter(r => (st==="ALL"||r.status===st) && (!q || [r.note,r.utr,r.pin,r.cust,r.tab].some(v => String(v||"").toLowerCase().includes(q)))); let sumAmt=0,sumCo=0,sumProv=0; filtered.forEach(r => { sumAmt+=Number(r.amt||0); sumCo+=Number(r.comp||0); sumProv+=Number(r.prov||0); }); document.getElementById("sumAmt").textContent="₹"+sumAmt; document.getElementById("sumCo").textContent="₹"+sumCo; document.getElementById("sumProv").textContent="₹"+sumProv; const el = document.getElementById("logList"); if (!filtered.length) { el.textContent="Abhi koi record save nahi hua hai."; return; } el.innerHTML = filtered.slice(0,25).map(r => `<div class="row" style="cursor:pointer;" onclick="cycleStatus('${esc(r.id)}')"><div><strong>${esc(r.tab.toUpperCase())}</strong> • ${esc(r.note)} <span class="badge">${esc(r.status)}</span><br><span style="font-size:11px;color:var(--mut);">${esc(r.ts)}${r.pin?" • Pin:"+esc(r.pin):""}${r.utr?" • UTR:"+esc(r.utr):""}</span></div><div style="text-align:right;"><b>₹${r.amt}</b><br><span style="font-size:11px;color:var(--ok);">Co ₹${r.comp}</span></div></div>`).join(""); }
function shareReceiptWA() { const logs = loadJson(K_LOGS, []); if (!logs.length) { alert("Pehle record save karein."); return; } const r = logs[0], cfg = getCfg(), bankLine = (cfg.bankAcc||cfg.bankIfsc) ? `\nBank: ${cfg.bankAcc||"-"}${cfg.bankIfsc?" | IFSC: "+cfg.bankIfsc:""}` : ""; window.open("https://wa.me/?text="+encodeURIComponent(`${cfg.company} Receipt\n${r.tab.toUpperCase()}: ${r.note}\nAmt: ₹${r.amt} | Comm (${r.pct}%): ₹${r.comp} | Partner: ₹${r.prov}\nStatus: ${r.status}${r.utr?"\nUTR: "+r.utr:""}${cfg.upi?"\nUPI: "+cfg.upi:""}${bankLine}`),"_blank"); }
function buildCsv() { const logs = loadJson(K_LOGS, []), cols = ["id","ts","tab","cust","pin","note","partner","amt","pct","comp","prov","status","utr"]; return [cols.join(",")].concat(logs.map(r => cols.map(c => `"${String(r[c]??"").replace(/"/g,'""')}"`).join(","))).join("\n"); }
function exportCsv() { navigator.clipboard?.writeText(buildCsv()).then(()=>alert("CSV copied.")).catch(()=>alert("Copy failed.")); }
function downloadFile(type) { const isJson = type==="json", content = isJson ? JSON.stringify({cfg:getCfg(),logs:loadJson(K_LOGS,[]),customItems:loadJson(K_CUSTOM_ITEMS,{})},null,2) : buildCsv(), a = document.createElement("a"); a.href = URL.createObjectURL(new Blob([content],{type:isJson?"application/json":"text/csv"})); a.download = isJson?"ai1-backup.json":"ai1-records.csv"; a.click(); }
function clearLogs() { if (confirm("Saare logs clear karne hain?")) { saveJson(K_LOGS,[]); renderLogs(); renderModule(); } }
function openProvider() { const p = loadJson(K_PARTNER,{}); document.getElementById("pName").value=p.name||""; document.getElementById("pPhone").value=p.phone||""; document.getElementById("pRate").value=p.rate||""; document.getElementById("providerModal").classList.remove("hidden"); }
function closeProvider() { document.getElementById("providerModal").classList.add("hidden"); }
function savePartner() { const p = {name:document.getElementById("pName").value.trim(),phone:document.getElementById("pPhone").value.trim(),rate:Number(document.getElementById("pRate").value||0)}; saveJson(K_PARTNER,p); if (p.rate>0) { document.getElementById("taskAmt").value=p.rate; updateSplit(); } document.getElementById("partnerSummary").textContent = p.name?`Partner: ${p.name}`:"Partner: Self-rate ready"; closeProvider(); }
function openOwner() { document.getElementById("ownerModal").classList.remove("hidden"); document.getElementById("pinGate").classList.toggle("hidden",ownerAuthed); document.getElementById("ownerControls").classList.toggle("hidden",!ownerAuthed); if (ownerAuthed) fillOwnerForm(); }
function closeOwner() { document.getElementById("ownerModal").classList.add("hidden"); }
function unlockOwner() { const pin = (document.getElementById("pinInput").value||"").trim(), cfg = getCfg(); if (pin===cfg.pin || pin==="7758") { ownerAuthed=true; document.getElementById("pinGate").classList.add("hidden"); document.getElementById("ownerControls").classList.remove("hidden"); fillOwnerForm(); } else alert("Galat PIN (7758)"); }
function fillOwnerForm() { const cfg = getCfg(); document.getElementById("ov_rozgar").value=cfg.pct.rozgar; document.getElementById("ov_ride").value=cfg.pct.ride; document.getElementById("ov_bazaar").value=cfg.pct.bazaar; document.getElementById("ov_delivery").value=cfg.pct.delivery; document.getElementById("maxCap").value=cfg.cap; document.getElementById("ownerUpi").value=cfg.upi; document.getElementById("ownerBankAcc").value=cfg.bankAcc; document.getElementById("ownerBankIfsc").value=cfg.bankIfsc; document.getElementById("ownerName").value=cfg.company; document.getElementById("ownerEmail").value=cfg.email; document.getElementById("remoteCfgUrl").value=cfg.remoteCfgUrl; document.getElementById("sheetUrl").value=cfg.sheetUrl; document.getElementById("supaUrl").value=cfg.supaUrl; document.getElementById("supaKey").value=cfg.supaKey; [1,2,3].forEach(n=>document.getElementById("pb"+n).classList.toggle("active",cfg.phase===n)); document.getElementById("phaseStatus").textContent=`Active: Phase ${cfg.phase} • Cap: ${cfg.cap}`; }
function setCommPhase(n) { const cfg = getCfg(); cfg.phase=n; cfg.pct={...COMM_PHASES[n]}; setCfg(cfg); fillOwnerForm(); renderModule(); updateSplit(); }
function saveManualPct() { const cfg = getCfg(); cfg.pct={rozgar:Number(document.getElementById("ov_rozgar").value||30),ride:Number(document.getElementById("ov_ride").value||30),bazaar:Number(document.getElementById("ov_bazaar").value||30),delivery:Number(document.getElementById("ov_delivery").value||30)}; cfg.cap=Math.max(0,Number(document.getElementById("maxCap").value||0)); setCfg(cfg); fillOwnerForm(); renderModule(); updateSplit(); alert("Custom % & Cap saved."); }
function saveSettings() { const cfg = getCfg(); cfg.upi=document.getElementById("ownerUpi").value.trim(); cfg.bankAcc=document.getElementById("ownerBankAcc").value.trim(); cfg.bankIfsc=document.getElementById("ownerBankIfsc").value.trim().toUpperCase(); cfg.company=document.getElementById("ownerName").value.trim()||"ALL INDIA NO 1"; cfg.email=document.getElementById("ownerEmail").value.trim(); const np=(document.getElementById("newPin").value||"").trim(); if (np) cfg.pin=np; cfg.remoteCfgUrl=document.getElementById("remoteCfgUrl").value.trim(); cfg.sheetUrl=document.getElementById("sheetUrl").value.trim(); cfg.supaUrl=document.getElementById("supaUrl").value.trim(); cfg.supaKey=document.getElementById("supaKey").value.trim(); setCfg(cfg); renderModule(); updateSplit(); alert("Sab settings save ho gayi."); }
async function fetchRemoteConfig(silent) { const cfg = getCfg(); if (!cfg.remoteCfgUrl) { if (!silent) alert("Remote Config URL daalein."); return; } try { const r = await fetch(cfg.remoteCfgUrl), data = await r.json(); setCfg({...cfg,...data,pct:{...cfg.pct,...(data.pct||{})}}); fillOwnerForm(); renderModule(); updateSplit(); if (!silent) alert("Remote config applied."); } catch (e) { if (!silent) alert("Fetch failed: "+e.message); } }
function exportBackup() { document.getElementById("backupBox").value = JSON.stringify({cfg:getCfg(),logs:loadJson(K_LOGS,[]),reqs:loadJson(K_REQS,[]),customItems:loadJson(K_CUSTOM_ITEMS,{})},null,2); }
function importBackup() { try { const d = JSON.parse(document.getElementById("backupBox").value); if (d.cfg) setCfg(d.cfg); if (Array.isArray(d.logs)) saveJson(K_LOGS,d.logs); if (Array.isArray(d.reqs)) saveJson(K_REQS,d.reqs); if (d.customItems) saveJson(K_CUSTOM_ITEMS,d.customItems); renderReqs(); renderModule(); renderLogs(); updateSplit(); alert("Backup restored."); } catch (_) { alert("Invalid JSON."); } }
function openLaunch() { const chk = loadJson(K_CHK,{}); document.getElementById("launchChecks").innerHTML = LAUNCH_ITEMS.map((t,i)=>`<label class="chk"><input type="checkbox" ${chk[i]?"checked":""} onchange="toggleChk(${i},this.checked)"><span>${esc(t)}</span></label>`).join(""); document.getElementById("launchModal").classList.remove("hidden"); }
function closeLaunch() { document.getElementById("launchModal").classList.add("hidden"); }
function toggleChk(i,v) { const c = loadJson(K_CHK,{}); c[i]=v; saveJson(K_CHK,c); }
function showPwaTpl(k) { const tpls = { manifest:JSON.stringify({name:"ALL INDIA NO 1",short_name:"AI1",start_url:".",display:"standalone",theme_color:"#0b57d0",icons:[{src:"icon-192.png",sizes:"192x192",type:"image/png"},{src:"icon-512.png",sizes:"512x512",type:"image/png"}]},null,2), sw:"self.addEventListener('install', e => e.waitUntil(caches.open('ai1-v54').then(c => c.addAll(['./','./index.html']))));", assetlinks:JSON.stringify([{relation:["delegate_permission/common.handle_all_urls"],target:{namespace:"android_app",package_name:"com.allindiano1.app",sha256_cert_fingerprints:["REPLACE_WITH_SHA256"]}}],null,2) }; document.getElementById("pwaTplBox").value = tpls[k] || ""; }
function openLegal() { document.getElementById("legalModal").classList.remove("hidden"); }
function nextJoke() { jokeIdx = (jokeIdx+1)%JOKES.length; document.getElementById("jokeText").textContent = JOKES[jokeIdx]; }
function updateNet() { document.getElementById("netStatus").textContent = "Status: "+(navigator.onLine?"Online":"Offline"); }
window.addEventListener("online",()=>{updateNet();flushQueue();}); window.addEventListener("offline",updateNet);
window.addEventListener("beforeinstallprompt",e=>{e.preventDefault();deferredPrompt=e;document.getElementById("installBtn").classList.remove("hidden");});
async function installPWA() { if (!deferredPrompt) return; deferredPrompt.prompt(); await deferredPrompt.userChoice; deferredPrompt=null; document.getElementById("installBtn").classList.add("hidden"); }
(function init() { updateNet(); updateQueueBadge(); renderModule(); renderReqs(); renderLogs(); updateSplit(); document.getElementById("jokeText").textContent = JOKES[0]; if ("serviceWorker" in navigator) navigator.serviceWorker.register("sw.js").catch(()=>{}); flushQueue(); })();
</script>
</body>
</html>
# telegram-wp