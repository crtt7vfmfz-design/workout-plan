# workout-plan
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Red Valor · Training Log</title>
<style>
  :root {
    --bg: #0d0d0d;
    --surface: #161616;
    --surface2: #1e1e1e;
    --border: #2a2a2a;
    --red: #c0392b;
    --red-dim: #7a1f17;
    --text: #e8e8e8;
    --text-muted: #666;
    --text-dim: #999;
    --input-bg: #111;
    --success: #2ecc71;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, 'SF Pro Text', system-ui, sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* ── SCREENS ── */
  .screen { display: none; min-height: 100vh; }
  .screen.active { display: block; }

  /* ── HOME ── */
  #home {
    display: none;
    flex-direction: column;
    padding: 0 0 40px;
  }
  #home.active { display: flex; }

  .home-header {
    padding: 56px 24px 32px;
    border-bottom: 1px solid var(--border);
  }
  .home-header .eyebrow {
    font-size: 10px;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--red);
    font-weight: 600;
    margin-bottom: 8px;
  }
  .home-header h1 {
    font-size: 28px;
    font-weight: 700;
    letter-spacing: -0.5px;
    line-height: 1.1;
  }
  .home-header .subtitle {
    margin-top: 6px;
    font-size: 13px;
    color: var(--text-muted);
  }

  .week-label {
    padding: 20px 24px 10px;
    font-size: 10px;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--text-muted);
    font-weight: 600;
  }

  .day-list { padding: 0 16px; display: flex; flex-direction: column; gap: 8px; }

  .day-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 18px 20px;
    display: flex;
    align-items: center;
    gap: 16px;
    cursor: pointer;
    transition: background 0.15s, border-color 0.15s;
    -webkit-user-select: none;
  }
  .day-card:active { background: var(--surface2); border-color: var(--red-dim); }

  .day-tag {
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--text-muted);
    width: 28px;
    flex-shrink: 0;
  }
  .day-info { flex: 1; }
  .day-info .day-name {
    font-size: 16px;
    font-weight: 600;
    letter-spacing: -0.2px;
  }
  .day-info .day-focus {
    font-size: 12px;
    color: var(--text-muted);
    margin-top: 2px;
  }
  .day-count {
    font-size: 11px;
    color: var(--text-muted);
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 3px 9px;
  }
  .day-arrow { color: var(--text-muted); font-size: 16px; }

  .day-card.rest-day { opacity: 0.45; cursor: default; pointer-events: none; }

  /* ── WORKOUT SCREEN ── */
  #workout {
    display: none;
    flex-direction: column;
    padding-bottom: 100px;
  }
  #workout.active { display: flex; }

  .workout-header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: var(--bg);
    border-bottom: 1px solid var(--border);
    padding: 16px 20px 14px;
    display: flex;
    align-items: center;
    gap: 14px;
  }
  .back-btn {
    background: none;
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 8px;
    padding: 6px 12px;
    font-size: 13px;
    cursor: pointer;
    flex-shrink: 0;
  }
  .back-btn:active { background: var(--surface); }
  .workout-title { flex: 1; }
  .workout-title .wt-day { font-size: 10px; letter-spacing: 0.14em; text-transform: uppercase; color: var(--red); font-weight: 600; }
  .workout-title h2 { font-size: 18px; font-weight: 700; letter-spacing: -0.3px; }

  .date-badge {
    font-size: 11px;
    color: var(--text-muted);
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 4px 8px;
    flex-shrink: 0;
  }
/* ── WARM UP BLOCK ── */
  .warmup-block {
    margin: 16px 16px 0;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    overflow: hidden;
  }
  .warmup-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 14px 16px;
    cursor: pointer;
    border-bottom: 1px solid var(--border);
  }
  .warmup-title {
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .warmup-badge {
    font-size: 9px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--text-muted);
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 2px 7px;
    font-weight: 600;
  }
  .warmup-label { font-size: 14px; font-weight: 600; }
  .warmup-toggle { color: var(--text-muted); font-size: 12px; transition: transform 0.2s; }
  .warmup-toggle.open { transform: rotate(180deg); }

  .warmup-body { padding: 14px 16px; }
  .warmup-exercises { margin-bottom: 14px; }
  .wu-item {
    display: flex;
    align-items: baseline;
    gap: 10px;
    padding: 6px 0;
    border-bottom: 1px solid var(--border);
  }
  .wu-item:last-child { border-bottom: none; }
  .wu-num { font-size: 10px; color: var(--red); font-weight: 700; width: 16px; flex-shrink: 0; }
  .wu-name { font-size: 13px; color: var(--text); flex: 1; }
  .wu-reps { font-size: 12px; color: var(--text-muted); flex-shrink: 0; }

  .warmup-time-row {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-top: 14px;
    padding-top: 14px;
    border-top: 1px solid var(--border);
  }
  .warmup-time-label { font-size: 13px; color: var(--text-dim); flex: 1; }
  .warmup-time-input {
    background: var(--input-bg);
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 8px;
    padding: 8px 12px;
    font-size: 14px;
    width: 90px;
    text-align: center;
    -webkit-appearance: none;
  }
  .warmup-time-input:focus { outline: none; border-color: var(--red); }

  /* ── EXERCISE BLOCK ── */
  .exercise-block {
    margin: 10px 16px 0;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    overflow: hidden;
  }

  .exercise-header {
    padding: 14px 16px 12px;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 10px;
  }
  .ex-num-name { display: flex; align-items: baseline; gap: 8px; flex: 1; }
  .ex-num { font-size: 10px; color: var(--red); font-weight: 700; flex-shrink: 0; }
  .ex-name { font-size: 14px; font-weight: 600; line-height: 1.3; }
  .ex-scheme { font-size: 11px; color: var(--text-muted); margin-top: 2px; }
  .ex-target { font-size: 11px; color: var(--text-muted); flex-shrink: 0; text-align: right; }

  /* ── SET TABLE ── */
  .set-table { width: 100%; }

  .set-table-head {
    display: grid;
    grid-template-columns: 28px 1fr 1fr 1fr 1fr;
    gap: 4px;
    padding: 8px 14px 6px;
    border-bottom: 1px solid var(--border);
  }
  .set-table-head span {
    font-size: 9px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--text-muted);
    font-weight: 600;
    text-align: center;
  }
  .set-table-head span:first-child { text-align: left; }

  .set-row {
    display: grid;
    grid-template-columns: 28px 1fr 1fr 1fr 1fr;
    gap: 4px;
    padding: 6px 14px;
    border-bottom: 1px solid var(--border);
    align-items: center;
    transition: background 0.1s;
  }
  .set-row:last-child { border-bottom: none; }
  .set-row.completed { background: rgba(192,57,43,0.05); }

  .set-label {
    font-size: 11px;
    color: var(--red);
    font-weight: 700;
  }

  .set-input {
    background: var(--input-bg);
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 6px;
    padding: 7px 4px;
    font-size: 14px;
    text-align: center;
    width: 100%;
    -webkit-appearance: none;
    font-family: inherit;
    transition: border-color 0.15s;
  }
  .set-input:focus { outline: none; border-color: var(--red); background: #1a1a1a; }
  .set-input::placeholder { color: #444; font-size: 12px; }
  .set-input.filled { border-color: #2a2a2a; color: var(--text); }

  .rir-badge {
    font-size: 11px;
    color: var(--text-muted);
    text-align: center;
    padding: 7px 4px;
  }

  /* ── NOTES ── */
  .session-notes-wrap { margin: 10px 16px 0; }
  .session-notes {
    width: 100%;
    background: var(--surface);
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 12px;
    padding: 14px 16px;
    font-size: 14px;
    font-family: inherit;
    resize: none;
    min-height: 70px;
  }
  .session-notes:focus { outline: none; border-color: var(--red); }
  .session-notes::placeholder { color: var(--text-muted); }

  /* ── SUBMIT ── */
  .submit-area { margin: 16px 16px 0; }
  .submit-btn {
    width: 100%;
    background: var(--red);
    border: none;
    color: #fff;
    font-size: 15px;
    font-weight: 700;
    letter-spacing: 0.04em;
    padding: 16px;
    border-radius: 12px;
    cursor: pointer;
    font-family: inherit;
    transition: background 0.15s, transform 0.1s;
  }
  .submit-btn:active { background: #a93226; transform: scale(0.98); }
  .submit-btn:disabled { background: #3a3a3a; color: #666; cursor: not-allowed; transform: none; }

  .submit-hint {
    text-align: center;
    font-size: 11px;
    color: var(--text-muted);
    margin-top: 8px;
  }

  /* ── HISTORY SCREEN ── */
  #history {
    display: none;
    flex-direction: column;
    padding-bottom: 80px;
  }
  #history.active { display: flex; }

  .history-header {
    padding: 56px 24px 24px;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
  }
  .history-header h2 { font-size: 24px; font-weight: 700; letter-spacing: -0.4px; }
  .history-header .hist-sub { font-size: 12px; color: var(--text-muted); margin-top: 4px; }

  .export-btn {
    background: none;
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 8px;
    padding: 8px 14px;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    font-family: inherit;
    letter-spacing: 0.04em;
  }
  .export-btn:active { background: var(--surface); }

  .history-list { padding: 16px; display: flex; flex-direction: column; gap: 10px; }

  .hist-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 16px;
  }
  .hist-card-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 10px; }
  .hist-day-name { font-size: 15px; font-weight: 600; }
  .hist-date { font-size: 11px; color: var(--text-muted); }
  .hist-exercises { display: flex; flex-direction: column; gap: 6px; }
  .hist-ex { border-top: 1px solid var(--border); padding-top: 8px; }
  .hist-ex-name { font-size: 12px; color: var(--text-dim); margin-bottom: 4px; }
  .hist-sets { display: flex; flex-wrap: wrap; gap: 4px; }
  .hist-set-chip {
    font-size: 11px;
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 3px 7px;
    color: var(--text-muted);
  }
  .empty-history {
    text-align: center;
    padding: 60px 24px;
    color: var(--text-muted);
    font-size: 14px;
    line-height: 1.6;
  }
  .empty-history strong { display: block; font-size: 16px; color: var(--text-dim); margin-bottom: 8px; }

  /* ── BOTTOM NAV ── */
  .bottom-nav {
    position: fixed;
    bottom: 0; left: 0; right: 0;
    background: rgba(13,13,13,0.95);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border-top: 1px solid var(--border);
    display: flex;
    z-index: 200;
    padding-bottom: env(safe-area-inset-bottom);
  }
  .nav-btn {
    flex: 1;
    background: none;
    border: none;
    color: var(--text-muted);
    padding: 12px 8px 10px;
    font-size: 10px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    font-weight: 600;
    cursor: pointer;
    font-family: inherit;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
    transition: color 0.15s;
  }
  .nav-btn.active { color: var(--red); }
  .nav-icon { font-size: 18px; line-height: 1; }
/* ── TOAST ── */
  .toast {
    position: fixed;
    bottom: 80px;
    left: 50%;
    transform: translateX(-50%) translateY(20px);
    background: var(--surface2);
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 10px;
    padding: 11px 18px;
    font-size: 13px;
    font-weight: 500;
    opacity: 0;
    transition: opacity 0.25s, transform 0.25s;
    pointer-events: none;
    z-index: 500;
    white-space: nowrap;
    max-width: 90vw;
    text-align: center;
  }
  .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
  .toast.success { border-color: var(--success); color: var(--success); }
  .toast.error { border-color: var(--red); color: #e74c3c; }

  /* ── SETTINGS ── */
  #settings {
    display: none;
    flex-direction: column;
    padding-bottom: 80px;
  }
  #settings.active { display: flex; }
  .settings-header {
    padding: 56px 24px 24px;
    border-bottom: 1px solid var(--border);
  }
  .settings-header h2 { font-size: 24px; font-weight: 700; letter-spacing: -0.4px; }
  .settings-body { padding: 24px 16px; display: flex; flex-direction: column; gap: 16px; }
  .settings-label {
    font-size: 11px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--text-muted);
    font-weight: 600;
    margin-bottom: 8px;
  }
  .settings-desc {
    font-size: 13px;
    color: var(--text-muted);
    line-height: 1.6;
    margin-bottom: 12px;
  }
  .settings-input {
    width: 100%;
    background: var(--input-bg);
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 10px;
    padding: 12px 14px;
    font-size: 13px;
    font-family: inherit;
  }
  .settings-input:focus { outline: none; border-color: var(--red); }
  .settings-save-btn {
    width: 100%;
    background: var(--red);
    border: none;
    color: #fff;
    font-size: 14px;
    font-weight: 700;
    padding: 14px;
    border-radius: 10px;
    cursor: pointer;
    font-family: inherit;
    margin-top: 4px;
  }
  .settings-save-btn:active { background: #a93226; }
  .setup-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 18px;
  }
  .setup-steps {
    counter-reset: step;
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 12px;
  }
  .setup-step {
    display: flex;
    gap: 12px;
    align-items: flex-start;
  }
  .step-num {
    background: var(--red);
    color: #fff;
    font-size: 10px;
    font-weight: 700;
    width: 20px;
    height: 20px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    margin-top: 1px;
  }
  .step-text { font-size: 13px; color: var(--text-dim); line-height: 1.5; }
  .step-text a { color: var(--red); text-decoration: none; }
  .script-box {
    background: #0a0a0a;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 12px;
    font-size: 11px;
    font-family: 'SF Mono', monospace;
    color: #ccc;
    white-space: pre-wrap;
    word-break: break-all;
    margin-top: 10px;
    line-height: 1.6;
  }
  .copy-script-btn {
    width: 100%;
    background: var(--surface2);
    border: 1px solid var(--border);
    color: var(--text);
    font-size: 12px;
    font-weight: 600;
    padding: 10px;
    border-radius: 8px;
    cursor: pointer;
    font-family: inherit;
    margin-top: 8px;
    letter-spacing: 0.04em;
  }
  .copy-script-btn:active { background: #2a2a2a; }

  .status-dot {
    display: inline-block;
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #444;
    margin-right: 6px;
    vertical-align: middle;
  }
  .status-dot.connected { background: var(--success); }
  .conn-status {
    font-size: 12px;
    color: var(--text-muted);
    display: flex;
    align-items: center;
    margin-top: 10px;
  }

  /* scrollbar */
  ::-webkit-scrollbar { width: 0; }
</style>
</head>
<body>

<!-- HOME -->
<div id="home" class="screen">
  <div class="home-header">
    <div class="eyebrow">Red Valor</div>
    <h1>Training Log</h1>
    <div class="subtitle">PPL Split · Select today's session</div>
  </div>
  <div class="week-label">This Week</div>
  <div class="day-list">
    <div class="day-card" onclick="openWorkout('push')">
      <div class="day-tag">MON</div>
      <div class="day-info">
        <div class="day-name">Push</div>
        <div class="day-focus">Chest · Shoulders · Triceps</div>
      </div>
      <div class="day-count">7 ex</div>
      <div class="day-arrow">›</div>
    </div>
    <div class="day-card" onclick="openWorkout('pull')">
      <div class="day-tag">TUE</div>
      <div class="day-info">
        <div class="day-name">Pull</div>
        <div class="day-focus">Back · Biceps · Grip</div>
      </div>
      <div class="day-count">8 ex</div>
      <div class="day-arrow">›</div>
    </div>
    <div class="day-card" onclick="openWorkout('legs')">
      <div class="day-tag">WED</div>
      <div class="day-info">
        <div class="day-name">Legs + Abs</div>
        <div class="day-focus">Quads · Hamstrings · Calves · Core</div>
      </div>
      <div class="day-count">8 ex</div>
      <div class="day-arrow">›</div>
    </div>
    <div class="day-card rest-day">
      <div class="day-tag">THU</div>
      <div class="day-info">
        <div class="day-name">Rest</div>
        <div class="day-focus">Recovery</div>
      </div>
      <div class="day-count">—</div>
    </div>
    <div class="day-card" onclick="openWorkout('upper')">
      <div class="day-tag">FRI</div>
      <div class="day-info">
        <div class="day-name">Upper</div>
        <div class="day-focus">Chest · Back · Shoulders · Arms</div>
      </div>
      <div class="day-count">8 ex</div>
      <div class="day-arrow">›</div>
    </div>
    <div class="day-card" onclick="openWorkout('delts')">
      <div class="day-tag">SAT</div>
      <div class="day-info">
        <div class="day-name">Delts + Arms + Traps</div>
        <div class="day-focus">Shoulders · Biceps · Triceps · Traps</div>
      </div>
      <div class="day-count">9 ex</div>
      <div class="day-arrow">›</div>
    </div>
    <div class="day-card rest-day">
      <div class="day-tag">SUN</div>
      <div class="day-info">
        <div class="day-name">Rest</div>
        <div class="day-focus">Recovery</div>
      </div>
      <div class="day-count">—</div>
    </div>
  </div>
</div>

<!-- WORKOUT -->
<div id="workout" class="screen">
  <div class="workout-header">
    <button class="back-btn" onclick="goHome()">← Back</button>
    <div class="workout-title">
      <div class="wt-day" id="wt-day-label"></div>
      <h2 id="wt-day-name"></h2>
    </div>
    <div class="date-badge" id="wt-date"></div>
  </div>
  <div id="workout-content"></div>
  <div class="session-notes-wrap">
    <textarea class="session-notes" id="session-notes" placeholder="Session notes… how you felt, anything notable" rows="2"></textarea>
  </div>
  <div class="submit-area">
    <button class="submit-btn" id="submit-btn" onclick="submitSession()">Log Session → Sheets</button>
    <div class="submit-hint" id="submit-hint">Saves to Google Sheets + local history</div>
  </div>
</div>
<!-- HISTORY -->
<div id="history" class="screen">
  <div class="history-header">
    <div>
      <h2>History</h2>
      <div class="hist-sub">All logged sessions</div>
    </div>
    <button class="export-btn" onclick="exportCSV()">Export CSV</button>
  </div>
  <div class="history-list" id="history-list"></div>
</div>

<!-- SETTINGS -->
<div id="settings" class="screen">
  <div class="settings-header">
    <h2>Setup</h2>
  </div>
  <div class="settings-body">

    <div class="setup-card">
      <div class="settings-label">Google Sheets Webhook URL</div>
      <div class="settings-desc">Paste your Apps Script Web App URL below. Set it up once and all sessions sync automatically.</div>
      <input class="settings-input" id="sheets-url-input" type="url" placeholder="https://script.google.com/macros/s/…/exec">
      <div class="conn-status" id="conn-status">
        <span class="status-dot" id="status-dot"></span>
        <span id="status-text">Not connected</span>
      </div>
      <button class="settings-save-btn" onclick="saveWebhookUrl()">Save & Test Connection</button>
    </div>

    <div class="setup-card">
      <div class="settings-label">How to Set Up Google Sheets (3 min)</div>
      <div class="setup-steps">
        <div class="setup-step">
          <div class="step-num">1</div>
          <div class="step-text">Open <a href="https://sheets.new" target="_blank">sheets.new</a> — a new blank Google Sheet will open. Name it <strong>Red Valor Training Log</strong>.</div>
        </div>
        <div class="setup-step">
          <div class="step-num">2</div>
          <div class="step-text">In the Sheet, click <strong>Extensions → Apps Script</strong>. Delete any existing code.</div>
        </div>
        <div class="setup-step">
          <div class="step-num">3</div>
          <div class="step-text">Paste this script, then click <strong>Deploy → New Deployment → Web App</strong>. Set "Who has access" to <strong>Anyone</strong>. Copy the URL.</div>
        </div>
      </div>
      <div class="script-box" id="apps-script-code"></div>
      <button class="copy-script-btn" onclick="copyScript()">Copy Script to Clipboard</button>
    </div>

  </div>
</div>

<!-- BOTTOM NAV -->
<div class="bottom-nav">
  <button class="nav-btn active" id="nav-home" onclick="showScreen('home')">
    <span class="nav-icon">⊞</span>Days
  </button>
  <button class="nav-btn" id="nav-history" onclick="showScreen('history')">
    <span class="nav-icon">◷</span>History
  </button>
  <button class="nav-btn" id="nav-settings" onclick="showScreen('settings')">
    <span class="nav-icon">⚙</span>Setup
  </button>
</div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<script>
// ────────────────────────────────────────────
//  DATA
// ────────────────────────────────────────────

const WARMUP = [
  { name: 'Scapula Push-Ups', reps: '24 reps' },
  { name: 'Cat and Camel', reps: '10–12 slow reps' },
  { name: 'Cross Body Toe Touches', reps: '100 reps' },
  { name: 'Bodyweight Squats', reps: '100 reps' },
  { name: 'Push-Ups', reps: '20 reps' },
  { name: 'Toe Touch Stretch', reps: '1 min hold' },
  { name: 'Greatest Hip Stretch', reps: '2 min each side' },
  { name: 'Hanging Leg Raises', reps: '30 reps' },
];

const DAYS = {
  push: {
    label: 'Monday', name: 'Push', focus: 'Chest · Shoulders · Triceps',
    exercises: [
      { name: 'Barbell Bench Press', scheme: '4 × 5–8', sets: 4, rirs: [2,2,1,1] },
      { name: 'Incline Dumbbell Press', scheme: '3 × 6–10', sets: 3, rirs: [2,1,1] },
      { name: 'Smith Seated Overhead Press', scheme: '3 × 6–10', sets: 3, rirs: [2,1,1] },
      { name: 'Machine Chest Press', scheme: '2 × 10–15', sets: 2, rirs: [1,0] },
      { name: 'Cable Lateral Raise', scheme: '4 × 12–20', sets: 4, rirs: [2,1,1,0] },
      { name: 'Rope Pushdown', scheme: '3 × 10–15', sets: 3, rirs: [1,1,0] },
      { name: 'Overhead Cable Triceps Extension', scheme: '2 × 12–15', sets: 2, rirs: [1,0] },
    ]
  },
  pull: {
    label: 'Tuesday', name: 'Pull', focus: 'Back · Biceps · Grip',
    exercises: [
      { name: 'Lat Pulldown — Wide Grip', scheme: '4 × 8–12', sets: 4, rirs: [2,1,1,1] },
      { name: 'Lat Pulldown — Close / Neutral Grip', scheme: '2 × 8–12', sets: 2, rirs: [2,1] },
      { name: 'Chest-Supported Row / Seated Cable Row', scheme: '4 × 8–12', sets: 4, rirs: [2,1,1,1] },
      { name: 'Single-Arm Dumbbell Row', scheme: '2 × 10–15 · each side', sets: 2, rirs: [1,1] },
      { name: 'Reverse Pec Deck', scheme: '4 × 15–20', sets: 4, rirs: [2,1,1,0] },
      { name: 'Incline Dumbbell Curl', scheme: '3 × 8–12', sets: 3, rirs: [1,1,0] },
      { name: 'Hammer Curl', scheme: '2 × 10–15', sets: 2, rirs: [1,0] },
      { name: 'Dead Hang / Static Hold', scheme: '2 rounds · max effort', sets: 2, rirs: [null,null], isTime: true },
    ]
  },
  legs: {
    label: 'Wednesday', name: 'Legs + Abs', focus: 'Quads · Hamstrings · Calves · Core',
    exercises: [
      { name: 'Smith Squat', scheme: '4 × 6–8', sets: 4, rirs: [2,2,1,1] },
      { name: 'Romanian Deadlift', scheme: '4 × 6–10', sets: 4, rirs: [2,2,1,1] },
      { name: 'Leg Press / Bulgarian Split Squat', scheme: '3 × 8–12', sets: 3, rirs: [2,1,1] },
      { name: 'Leg Extension', scheme: '3 × 12–15', sets: 3, rirs: [1,1,0] },
      { name: 'Leg Curl', scheme: '4 × 10–15', sets: 4, rirs: [2,1,1,0] },
      { name: 'Standing Calf Raise', scheme: '4 × 10–15', sets: 4, rirs: [2,1,1,0] },
      { name: 'Hanging Leg Raise', scheme: '3 × 8–15', sets: 3, rirs: [1,1,0], isBW: true },
      { name: 'Cable Crunch / Weighted Plank', scheme: '3 sets · hard effort', sets: 3, rirs: [null,null,null] },
    ]
  },
  upper: {
    label: 'Friday', name: 'Upper', focus: 'Chest · Back · Shoulders · Arms',
    exercises: [
      { name: 'Incline Dumbbell Press', scheme: '4 × 8–10', sets: 4, rirs: [2,1,1,1] },
      { name: 'Lat Pulldown', scheme: '3 × 8–12', sets: 3, rirs: [2,1,1] },
      { name: 'Machine Chest Press', scheme: '3 × 10–15', sets: 3, rirs: [1,1,0] },
      { name: 'Seated Cable Row', scheme: '3 × 8–12', sets: 3, rirs: [2,1,1] },
      { name: 'Smith Overhead Press', scheme: '2 × 8–10', sets: 2, rirs: [2,1] },
      { name: 'Cable Lateral Raise', scheme: '3 × 15–20', sets: 3, rirs: [1,1,0] },
      { name: 'EZ Curl / Preacher Curl', scheme: '2 × 10–15', sets: 2, rirs: [1,0] },
      { name: 'Rope Pushdown', scheme: '2 × 10–15', sets: 2, rirs: [1,0] },
    ]
  },
  delts: {
    label: 'Saturday', name: 'Delts + Arms + Traps', focus: 'Shoulders · Biceps · Triceps · Traps',
    exercises: [
      { name: 'Machine / Smith Shoulder Press', scheme: '3 × 6–8', sets: 3, rirs: [2,1,1] },
      { name: 'Cable Lateral Raise', scheme: '5 × 12–20', sets: 5, rirs: [2,1,1,1,0] },
      { name: 'Rear Delt Fly', scheme: '4 × 15–20', sets: 4, rirs: [2,1,1,0] },
      { name: 'Dumbbell / Smith Shrug', scheme: '4 × 10–15', sets: 4, rirs: [1,1,1,0] },
      { name: 'Preacher Curl', scheme: '3 × 8–12', sets: 3, rirs: [1,1,0] },
      { name: 'Hammer Curl', scheme: '3 × 10–15', sets: 3, rirs: [1,1,0] },
      { name: 'Rope Pushdown', scheme: '3 × 10–15', sets: 3, rirs: [1,1,0] },
      { name: 'Overhead Cable Extension', scheme: '3 × 12–15', sets: 3, rirs: [1,1,0] },
      { name: 'Wrist Curl + Reverse Wrist Curl', scheme: '2 sets each', sets: 2, rirs: [1,0] },
    ]
  }
};

const APPS_SCRIPT = `function doPost(e) {
  try {
    var data = JSON.parse(e.postData.contents);
    var ss = SpreadsheetApp.getActiveSpreadsheet();
    
    // Get or create sheet for this day
    var sheetName = data.day;
    var sheet = ss.getSheetByName(sheetName);
    if (!sheet) {
      sheet = ss.insertSheet(sheetName);
      // Header row
      sheet.appendRow([
        'Date', 'Exercise', 'Set',
        'Reps', 'Weight (kg)', 'Rest (s)',
        'RIR Target', 'Notes'
      ]);
      sheet.getRange(1,1,1,8).setFontWeight('bold')
           .setBackground('#1a1a1a').setFontColor('#ffffff');
    }
    
    // Append each set as a row
    data.sets.forEach(function(s) {
      sheet.appendRow([
        data.date, s.exercise, s.set,
        s.reps, s.weight, s.rest,
        s.rir, data.notes || ''
      ]);
    });
    
    return ContentService
      .createTextOutput(JSON.stringify({status:'ok'}))
      .setMimeType(ContentService.MimeType.JSON);
  } catch(err) {
    return ContentService
      .createTextOutput(JSON.stringify({status:'error',message:err.toString()}))
      .setMimeType(ContentService.MimeType.JSON);
  }
}`;

// ────────────────────────────────────────────
//  STATE
// ────────────────────────────────────────────
let currentDay = null;
let warmupOpen = true;

function getWebhookUrl() { return localStorage.getItem('rv_webhook_url') || ''; }
function getHistory() { return JSON.parse(localStorage.getItem('rv_history') || '[]'); }
function saveHistory(h) { localStorage.setItem('rv_history', JSON.stringify(h)); }

// ────────────────────────────────────────────
//  NAVIGATION
// ────────────────────────────────────────────
function showScreen(name) {
  ['home','history','settings'].forEach(id => {
    document.getElementById(id).classList.remove('active');
    document.getElementById('nav-'+id)?.classList.remove('active');
  });
  document.getElementById('workout').classList.remove('active');

  document.getElementById(name).classList.add('active');
  document.getElementById('nav-'+name)?.classList.add('active');

  if (name === 'history') renderHistory();
  if (name === 'settings') initSettings();
}

function openWorkout(dayKey) {
  currentDay = dayKey;
  const day = DAYS[dayKey];

  document.getElementById('wt-day-label').textContent = day.label;
  document.getElementById('wt-day-name').textContent = day.name;
  document.getElementById('wt-date').textContent = formatDate(new Date());
  document.getElementById('session-notes').value = '';

  buildWorkoutContent(day);

  ['home','history','settings'].forEach(id => {
    document.getElementById(id).classList.remove('active');
    document.getElementById('nav-'+id)?.classList.remove('active');
  });
  document.getElementById('workout').classList.add('active');
  window.scrollTo(0,0);
}

function goHome() {
  document.getElementById('workout').classList.remove('active');
  showScreen('home');
}
// ────────────────────────────────────────────
//  BUILD WORKOUT HTML
// ────────────────────────────────────────────
function buildWorkoutContent(day) {
  let html = '';

  // WARM UP
  html += `<div class="warmup-block">
    <div class="warmup-header" onclick="toggleWarmup()">
      <div class="warmup-title">
        <span class="warmup-badge">Warm-Up</span>
        <span class="warmup-label">Daily Activation</span>
      </div>
      <span class="warmup-toggle open" id="wu-toggle">▾</span>
    </div>
    <div class="warmup-body" id="warmup-body">
      <div class="warmup-exercises">`;

  WARMUP.forEach((ex, i) => {
    html += `<div class="wu-item">
      <span class="wu-num">${String(i+1).padStart(2,'0')}</span>
      <span class="wu-name">${ex.name}</span>
      <span class="wu-reps">${ex.reps}</span>
    </div>`;
  });

  html += `</div>
      <div class="warmup-time-row">
        <span class="warmup-time-label">Time to complete warm-up</span>
        <input class="warmup-time-input" id="warmup-time" type="number" inputmode="numeric" placeholder="min" min="1" max="60">
      </div>
    </div>
  </div>`;

  // EXERCISES
  day.exercises.forEach((ex, ei) => {
    html += `<div class="exercise-block">
      <div class="exercise-header">
        <div>
          <div class="ex-num-name">
            <span class="ex-num">${String(ei+1).padStart(2,'0')}</span>
            <span class="ex-name">${ex.name}</span>
          </div>
          <div class="ex-scheme">${ex.scheme}</div>
        </div>
      </div>
      <div class="set-table">
        <div class="set-table-head">
          <span>Set</span>
          <span>${ex.isTime ? 'Time (s)' : 'Reps'}</span>
          <span>${ex.isBW ? 'BW' : 'kg'}</span>
          <span>Rest (s)</span>
          <span>RIR</span>
        </div>`;

    for (let s = 0; s < ex.sets; s++) {
      const rir = ex.rirs[s];
      const rirLabel = rir === null ? '—' : rir;
      const exId = `ex${ei}`;
      html += `<div class="set-row" id="${exId}-row${s}">
        <span class="set-label">S${s+1}</span>
        <input class="set-input" id="${exId}-reps${s}" type="number" inputmode="decimal"
               placeholder="${ex.isTime ? 'sec' : '—'}"
               oninput="markFilled(this,'${exId}-row${s}')">
        <input class="set-input" id="${exId}-wt${s}" type="number" inputmode="decimal"
               placeholder="${ex.isBW ? 'bw' : '—'}"
               oninput="markFilled(this,'${exId}-row${s}')">
        <input class="set-input" id="${exId}-rest${s}" type="number" inputmode="numeric"
               placeholder="—"
               oninput="markFilled(this,'${exId}-row${s}')">
        <span class="rir-badge">${rirLabel}</span>
      </div>`;
    }

    html += `</div></div>`;
  });

  document.getElementById('workout-content').innerHTML = html;
}

function toggleWarmup() {
  warmupOpen = !warmupOpen;
  document.getElementById('warmup-body').style.display = warmupOpen ? '' : 'none';
  const t = document.getElementById('wu-toggle');
  t.textContent = warmupOpen ? '▾' : '▸';
  t.classList.toggle('open', warmupOpen);
}

function markFilled(input, rowId) {
  const row = document.getElementById(rowId);
  if (!row) return;
  const inputs = row.querySelectorAll('.set-input');
  const anyFilled = [...inputs].some(i => i.value.trim() !== '');
  row.classList.toggle('completed', anyFilled);
}

// ────────────────────────────────────────────
//  SUBMIT
// ────────────────────────────────────────────
async function submitSession() {
  const day = DAYS[currentDay];
  const date = formatDate(new Date());
  const warmupTime = document.getElementById('warmup-time')?.value || '';
  const notes = document.getElementById('session-notes')?.value || '';

  const sets = [];

  // Warmup row
  if (warmupTime) {
    sets.push({ exercise: 'WARM-UP', set: 'S1', reps: warmupTime + ' min', weight: '', rest: '', rir: '' });
  }

  day.exercises.forEach((ex, ei) => {
    for (let s = 0; s < ex.sets; s++) {
      const reps = document.getElementById(`ex${ei}-reps${s}`)?.value || '';
      const wt   = document.getElementById(`ex${ei}-wt${s}`)?.value || '';
      const rest = document.getElementById(`ex${ei}-rest${s}`)?.value || '';
      const rir  = ex.rirs[s] !== null ? ex.rirs[s] : '';
      if (reps || wt || rest) {
        sets.push({ exercise: ex.name, set: `S${s+1}`, reps, weight: wt, rest, rir });
      }
    }
  });

  if (sets.length === 0) {
    showToast('No data entered yet', 'error'); return;
  }

  // Save to local history
  const session = { id: Date.now(), day: day.name, dayKey: currentDay, date, warmupTime, notes, sets };
  const hist = getHistory();
  hist.unshift(session);
  if (hist.length > 100) hist.pop();
  saveHistory(hist);

  // Push to Sheets
  const webhookUrl = getWebhookUrl();
  const btn = document.getElementById('submit-btn');
  btn.disabled = true;
  btn.textContent = 'Saving…';

  if (webhookUrl) {
    try {
      await fetch(webhookUrl, {
        method: 'POST',
        mode: 'no-cors',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ day: day.name, date, notes, sets })
      });
      showToast('Session logged ✓ Sheets updated', 'success');
    } catch (err) {
      showToast('Saved locally · Sheets unreachable', '');
    }
  } else {
    showToast('Saved locally · Add Sheets URL in Setup', '');
  }

  btn.disabled = false;
  btn.textContent = 'Log Session → Sheets';
}
// ────────────────────────────────────────────
//  HISTORY
// ────────────────────────────────────────────
function renderHistory() {
  const hist = getHistory();
  const el = document.getElementById('history-list');

  if (hist.length === 0) {
    el.innerHTML = `<div class="empty-history">
      <strong>No sessions yet</strong>
      Complete a workout and hit "Log Session" — it'll appear here.
    </div>`;
    return;
  }

  el.innerHTML = hist.map(s => {
    const byEx = {};
    s.sets.forEach(r => {
      if (!byEx[r.exercise]) byEx[r.exercise] = [];
      byEx[r.exercise].push(r);
    });
    const exHtml = Object.entries(byEx).map(([name, rows]) => {
      const chips = rows.map(r => {
        const parts = [];
        if (r.reps) parts.push(r.reps + (r.reps.includes('min') ? '' : ' reps'));
        if (r.weight) parts.push(r.weight + 'kg');
        return `<span class="hist-set-chip">${r.set} ${parts.join(' · ')}</span>`;
      }).join('');
      return `<div class="hist-ex">
        <div class="hist-ex-name">${name}</div>
        <div class="hist-sets">${chips}</div>
      </div>`;
    }).join('');

    return `<div class="hist-card">
      <div class="hist-card-header">
        <div class="hist-day-name">${s.day}</div>
        <div class="hist-date">${s.date}</div>
      </div>
      ${s.notes ? `<div style="font-size:12px;color:var(--text-muted);margin-bottom:8px;font-style:italic">"${s.notes}"</div>` : ''}
      <div class="hist-exercises">${exHtml}</div>
    </div>`;
  }).join('');
}

function exportCSV() {
  const hist = getHistory();
  if (!hist.length) { showToast('No sessions to export', ''); return; }

  const rows = [['Date','Day','Exercise','Set','Reps','Weight(kg)','Rest(s)','RIR','Notes']];
  hist.forEach(s => {
    s.sets.forEach(r => {
      rows.push([s.date, s.day, r.exercise, r.set, r.reps, r.weight, r.rest, r.rir, s.notes]);
    });
  });

  const csv = rows.map(r => r.map(c => `"${(c||'').toString().replace(/"/g,'""')}"`).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = `RedValor_Training_Export_${formatDate(new Date())}.csv`;
  a.click();
  showToast('CSV exported', 'success');
}

// ────────────────────────────────────────────
//  SETTINGS
// ────────────────────────────────────────────
function initSettings() {
  document.getElementById('sheets-url-input').value = getWebhookUrl();
  document.getElementById('apps-script-code').textContent = APPS_SCRIPT;
  updateConnStatus();
}

function updateConnStatus() {
  const url = getWebhookUrl();
  const dot = document.getElementById('status-dot');
  const txt = document.getElementById('status-text');
  if (url) {
    dot.classList.add('connected');
    txt.textContent = 'Connected · ' + url.substring(0,40) + '…';
  } else {
    dot.classList.remove('connected');
    txt.textContent = 'Not connected';
  }
}

async function saveWebhookUrl() {
  const url = document.getElementById('sheets-url-input').value.trim();
  if (!url) { showToast('Please enter a URL', 'error'); return; }
  localStorage.setItem('rv_webhook_url', url);

  showToast('URL saved · Testing…', '');

  try {
    await fetch(url, {
      method: 'POST',
      mode: 'no-cors',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ day: 'TEST', date: formatDate(new Date()), notes: 'Connection test', sets: [{ exercise: 'TEST', set: 'S1', reps: '0', weight: '0', rest: '0', rir: '' }] })
    });
    showToast('Connected ✓ Sheets ready', 'success');
  } catch(e) {
    showToast('URL saved · Could not verify', '');
  }
  updateConnStatus();
}

function copyScript() {
  navigator.clipboard.writeText(APPS_SCRIPT).then(() => {
    showToast('Script copied to clipboard', 'success');
  }).catch(() => {
    showToast('Select and copy the script manually', '');
  });
}

// ────────────────────────────────────────────
//  UTILS
// ────────────────────────────────────────────
function formatDate(d) {
  return d.toLocaleDateString('en-IN', { day:'2-digit', month:'short', year:'numeric' });
}

function showToast(msg, type) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.className = 'toast' + (type ? ' ' + type : '');
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 3000);
}

// ────────────────────────────────────────────
//  INIT
// ────────────────────────────────────────────
showScreen('home');
</script>
</body>
</html>