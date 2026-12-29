<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="Workouts">
<title>Workouts</title>
<style>
:root{--bg:#f2f2f7;--card:#fff;--text:#000;--sub:#6e6e73;--line:#d1d1d6;--accent:#007aff;--green:#34c759;--red:#ff3b30;--input:#f2f2f7}
@media (prefers-color-scheme:dark){:root{--bg:#000;--card:#1c1c1e;--text:#fff;--sub:#98989f;--line:#48484a;--accent:#0a84ff;--green:#30d158;--red:#ff453a;--input:#2c2c2e}}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;font-family:-apple-system,system-ui,sans-serif;background:var(--bg);color:var(--text);padding:env(safe-area-inset-top) 0 calc(150px + env(safe-area-inset-bottom))}
header{position:sticky;top:0;background:var(--bg);padding:12px 16px 8px;display:flex;align-items:center;gap:8px;z-index:5}
header h1{font-size:30px;margin:0;flex:1}
header.subhead h1{font-size:17px;text-align:center}
header.subhead .link{min-width:64px}
header.subhead .link:last-child{text-align:right}
main{padding:0 16px}
h3{font-size:13px;text-transform:uppercase;color:var(--sub);font-weight:500;margin:20px 4px 6px}
.card{background:var(--card);border-radius:12px;padding:14px;margin-bottom:10px}
button.card{width:100%;text-align:left;border:none;color:var(--text);font:inherit;display:block}
.row{display:flex;align-items:center;gap:8px}
.name{font-weight:600;font-size:17px}
.sub{color:var(--sub);font-size:14px;margin-top:2px}
.last{color:var(--accent);font-size:13px;margin-top:6px}
.badge{font-size:11px;font-weight:700;background:var(--accent);color:#fff;border-radius:999px;padding:2px 8px}
.set{display:flex;align-items:center;gap:8px;margin-top:10px}
.set .lbl{width:48px;font-size:15px;font-variant-numeric:tabular-nums}
.set.done input{opacity:.55}
input{font-size:17px;width:76px;padding:9px 6px;border-radius:8px;border:none;background:var(--input);color:var(--text);text-align:center}
input.reps{width:62px}
.chk{margin-left:auto;width:42px;height:42px;border-radius:50%;border:2px solid var(--line);background:none;color:transparent;font-size:20px;font-weight:700}
.chk.done{background:var(--green);border-color:var(--green);color:#fff}
.small{display:flex;justify-content:space-between;margin-top:10px}
.link{background:none;border:none;color:var(--accent);font-size:16px;padding:4px 0}
.link.red{color:var(--red)}
.btn{display:block;width:100%;padding:14px;border-radius:12px;border:none;font-size:17px;font-weight:600;background:var(--accent);color:#fff;margin-top:12px}
.btn.secondary{background:var(--card);color:var(--red)}
.btn.plain{background:var(--card);color:var(--accent)}
.line{display:flex;justify-content:space-between;gap:10px;padding:8px 0;border-bottom:1px solid var(--line);font-size:15px}
.line:last-child{border-bottom:none}
.line span:last-child{color:var(--sub);text-align:right}
select{font-size:16px;padding:6px;border-radius:8px;border:none;background:var(--input);color:var(--text)}
.empty{color:var(--sub);text-align:center;padding:40px 20px}
nav{position:fixed;bottom:0;left:0;right:0;display:flex;background:var(--card);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom);z-index:10}
nav button{flex:1;background:none;border:none;padding:8px 0 6px;color:var(--sub);font-size:11px}
nav button span{display:block;font-size:22px;filter:grayscale(1);opacity:.6}
nav button.on{color:var(--accent)}
nav button.on span{filter:none;opacity:1}
#rest{position:fixed;left:12px;right:12px;bottom:calc(66px + env(safe-area-inset-bottom));background:var(--card);border-radius:16px;box-shadow:0 4px 24px rgba(0,0,0,.3);padding:12px 14px;display:flex;align-items:center;gap:10px;z-index:11}
#rest[hidden]{display:none}
#restTime{font-size:22px;font-weight:700;font-variant-numeric:tabular-nums;flex:1}
.pill{border:none;border-radius:999px;padding:9px 16px;font-size:15px;background:var(--input);color:var(--text)}
.pill.primary{background:var(--accent);color:#fff}
</style>
</head>
<body>
<header></header>
<main id="app"></main>

<div id="rest" hidden>
  <span style="font-size:22px">⏱</span>
  <span id="restTime">Rest 1:30</span>
  <button class="pill" data-a="plus">+15s</button>
  <button class="pill primary" data-a="skip">Skip</button>
</div>

<nav>
  <button data-a="tab" data-tab="home"><span>🏋️</span>Workouts</button>
  <button data-a="tab" data-tab="history"><span>📅</span>History</button>
  <button data-a="tab" data-tab="notes"><span>📋</span>Notes</button>
</nav>

<script>
// ---------- Program (sets = 0 means cardio) ----------
const DAYS = [
  {id:1, title:'Push', focus:'Chest · Shoulders · Triceps', ex:[
    ['chest-press','Machine Chest Press','Chest',4,'10–12'],
    ['incline-press','Incline Chest Press Machine','Chest',3,'10–12'],
    ['pec-deck','Pec Deck (Chest Fly)','Chest',3,'12–15'],
    ['shoulder-press','Shoulder Press Machine','Shoulders',3,'10–12'],
    ['lateral-raise','Lateral Raise Machine','Shoulders',3,'12–15'],
    ['tricep-pushdown','Cable Tricep Pushdown','Triceps',3,'10–12'],
    ['overhead-tricep','Overhead Cable Tricep Extension','Triceps',3,'12'],
    ['d1-cardio','Treadmill Walk','Cardio',0,'15–20 min (incline if possible)'],
  ]},
  {id:2, title:'Pull', focus:'Back · Biceps', ex:[
    ['lat-pulldown','Lat Pulldown Machine','Back',4,'10–12'],
    ['seated-row','Seated Row Machine','Back',3,'10–12'],
    ['reverse-pec-deck','Reverse Pec Deck (Rear Delts)','Back',3,'12–15'],
    ['machine-curl','Machine Bicep Curl','Biceps',3,'10–12'],
    ['cable-curl','Cable Bicep Curl','Biceps',3,'12'],
    ['d2-cardio','Treadmill or Bike','Cardio',0,'15–20 min'],
  ]},
  {id:3, title:'Legs + Core', focus:'Legs · Core', ex:[
    ['leg-press','Leg Press Machine','Legs',4,'10–15'],
    ['leg-curl','Seated Leg Curl (Hamstrings)','Legs',3,'10–12'],
    ['leg-extension','Leg Extension (Quads)','Legs',3,'12–15'],
    ['calf-raise','Standing or Seated Calf Raise Machine','Legs',4,'12–15'],
    ['ab-crunch','Ab Crunch Machine','Core',3,'15–20'],
    ['cable-crunch','Cable Crunch','Core',3,'15'],
    ['d3-cardio','Treadmill Walk','Cardio',0,'15–25 min'],
  ]},
].map(d => ({...d, ex: d.ex.map(([id,name,group,sets,target]) => ({id,name,group,sets,target,cardio:sets===0}))}));

const NOTES = [
  'Rest 60–90 sec between sets',
  'Pick weight that makes last reps challenging',
  'Try to improve reps or weight each week',
  'Go 3 days per week (example: Mon / Wed / Fri)',
];

// ---------- Storage ----------
const KEY = 'workoutTracker.v1';
let S = load();
function load(){
  const base = {history:[], active:null, rest:90};
  try { return Object.assign(base, JSON.parse(localStorage.getItem(KEY))); } catch { return base; }
}
function save(){ localStorage.setItem(KEY, JSON.stringify(S)); }

// ---------- Helpers ----------
let view = 'home', detailId = null;
const $ = s => document.querySelector(s);
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&','<':'<','>':'>','"':'"',"'":'''}[c]));
const day = id => DAYS.find(d => d.id === id) || DAYS[0];
const exById = id => DAYS.flatMap(d => d.ex).find(e => e.id === id);
const groups = d => [...new Set(d.ex.map(e => e.group))];
const fmtDate = t => new Date(t).toLocaleDateString(undefined, {weekday:'short', month:'short', day:'numeric'});
const fmtTime = t => new Date(t).toLocaleTimeString([], {hour:'numeric', minute:'2-digit'});
const nextDay = () => S.history.length ? S.history[0].dayId % 3 + 1 : 1;
const lastDate = id => S.history.find(s => s.dayId === id)?.start;
const lastSets = exId => {
  const s = S.history.find(s => s.entries[exId]?.some(e => e.done));
  return s ? s.entries[exId].filter(e => e.done) : null;
};
const hintFor = (exId, i) => { const l = lastSets(exId); return l ? (l[i] || l[l.length-1]) : null; };
const count = s => { let d=0,t=0; for (const k in s.entries) for (const e of s.entries[k]) { t++; if (e.done) d++; } return {d,t}; };
const volume = s => { let v=0; for (const k in s.entries) for (const e of s.entries[k]) if (e.done) v += (parseFloat(e.w)||0) * (parseFloat(e.r)||0); return Math.round(v); };
const thisWeek = () => {
  const start = new Date(); start.setHours(0,0,0,0);
  start.setDate(start.getDate() - ((start.getDay() + 6) % 7)); // week starts Monday
  return S.history.filter(s => s.start >= start.getTime()).length;
};
function newSession(d){
  const entries = {};
  d.ex.forEach(e => entries[e.id] = Array.from({length: e.cardio ? 1 : e.sets}, () => ({w:'', r:'', done:false})));
  return {id:String(Date.now()), dayId:d.id, start:Date.now(), end:null, entries};
}

// ---------- Views ----------
function render(){
  if (view === 'session' && !S.active) view = 'home';
  const tab = view === 'session' ? 'home' : view === 'detail' ? 'history' : view;
  document.querySelectorAll('nav button').forEach(b => b.classList.toggle('on', b.dataset.tab === tab));
  const h = $('header'), app = $('#app');

  if (view === 'home') { h.className=''; h.innerHTML = '<h1>Workouts</h1>'; app.innerHTML = homeHTML(); }
  if (view === 'session') {
    const d = day(S.active.dayId);
    h.className = 'subhead';
    h.innerHTML = `<button class="link" data-a="back">‹ Back</button><h1>Day ${d.id} – ${d.title}</h1><button class="link" data-a="timer">⏱ Rest</button>`;
    app.innerHTML = sessionHTML();
  }
  if (view === 'history') { h.className=''; h.innerHTML = '<h1>History</h1>'; app.innerHTML = historyHTML(); }
  if (view === 'detail') {
    const s = S.history.find(x => x.id === detailId);
    if (!s) { view = 'history'; return render(); }
    h.className = 'subhead';
    h.innerHTML = `<button class="link" data-a="back">‹ History</button><h1>${fmtDate(s.start)}</h1><span class="link"></span>`;
    app.innerHTML = detailHTML(s);
  }
  if (view === 'notes') { h.className=''; h.innerHTML = '<h1>Plan & Notes</h1>'; app.innerHTML = notesHTML(); }
}

function homeHTML(){
  let html = '';
  if (S.active) {
    const {d,t} = count(S.active);
    html += `<h3>In progress</h3>
      <button class="card" data-a="resume">
        <div class="name">Day ${S.active.dayId} – ${day(S.active.dayId).title} ›</div>
        <div class="sub">${d}/${t} sets · started ${fmtTime(S.active.start)}</div>
      </button>`;
  }
  html += `<h3>This week: ${thisWeek()}/3 workouts</h3>`;
  for (const d of DAYS) {
    const ld = lastDate(d.id);
    html += `<button class="card" data-a="open" data-id="${d.id}">
      <div class="row"><div class="name">Day ${d.id} – ${d.title}</div>${!S.active && d.id === nextDay() ? '<span class="badge">NEXT</span>' : ''}</div>
      <div class="sub">${d.focus}</div>
      <div class="sub">${ld ? 'Last: ' + fmtDate(ld) : 'Not done yet'}</div>
    </button>`;
  }
  return html;
}

function sessionHTML(){
  const s = S.active, d = day(s.dayId);
  const card = e => {
    const sets = s.entries[e.id] || [];
    const last = lastSets(e.id);
    const lastTxt = last ? last.map(x => e.cardio ? `${x.r || '–'} min` : `${x.w || '–'}×${x.r || '–'}`).join(', ') : '';
    const rows = sets.map((x, i) => {
      const hint = hintFor(e.id, i);
      const inp = (f, mode, ph, cls='') => `<input class="${cls}" data-ex="${e.id}" data-i="${i}" data-f="${f}" inputmode="${mode}" value="${esc(x[f])}" placeholder="${esc(ph)}">`;
      const fields = e.cardio
        ? inp('r', 'numeric', hint?.r || 'min') + '<span class="sub">min</span>'
        : inp('w', 'decimal', hint?.w || 'lbs') + '<span class="sub">×</span>' + inp('r', 'numeric', hint?.r || 'reps', 'reps');
      return `<div class="set ${x.done ? 'done' : ''}">
        <span class="lbl">${e.cardio ? 'Time' : 'Set ' + (i+1)}</span>${fields}
        <button class="chk ${x.done ? 'done' : ''}" data-a="check" data-ex="${e.id}" data-i="${i}">✓</button>
      </div>`;
    }).join('');
    const edit = e.cardio ? '' : `<div class="small">
        <button class="link" data-a="add" data-ex="${e.id}">+ Add set</button>
        ${sets.length > 1 ? `<button class="link red" data-a="rm" data-ex="${e.id}">− Remove set</button>` : ''}
      </div>`;
    return `<div class="card">
      <div class="name">${e.name}</div>
      <div class="sub">${e.cardio ? e.target : `${e.sets} sets × ${e.target} reps`}</div>
      ${lastTxt ? `<div class="last">Last time: ${esc(lastTxt)}</div>` : ''}
      ${rows}${edit}
    </div>`;
  };
  return groups(d).map(g => `<h3>${g}</h3>` + d.ex.filter(e => e.group === g).map(card).join('')).join('')
    + `<button class="btn" data-a="finish">Finish Workout</button>
       <button class="btn secondary" data-a="discard">Discard Workout</button>`;
}

function historyHTML(){
  if (!S.history.length) return '<div class="empty">No workouts yet.<br>Finish a workout and it will show up here.</div>';
  return S.history.map(s => {
    const {d} = count(s);
    const mins = s.end ? ` · ${Math.round((s.end - s.start) / 60000)} min` : '';
    return `<button class="card" data-a="detail" data-id="${s.id}">
      <div class="name">Day ${s.dayId} – ${day(s.dayId).title}</div>
      <div class="sub">${fmtDate(s.start)} at ${fmtTime(s.start)}</div>
      <div class="sub">${d} sets · ${volume(s).toLocaleString()} lbs volume${mins}</div>
    </button>`;
  }).join('');
}

function detailHTML(s){
  const d = day(s.dayId);
  return groups(d).map(g => `<h3>${g}</h3>` + d.ex.filter(e => e.group === g).map(e => {
    const sets = (s.entries[e.id] || []).filter(x => x.done);
    const lines = sets.length
      ? sets.map((x, i) => `<div class="line"><span>${e.cardio ? 'Time' : 'Set ' + (i+1)}</span><span>${e.cardio ? esc(x.r || '–') + ' min' : esc(x.w || '–') + ' lbs × ' + esc(x.r || '–')}</span></div>`).join('')
      : '<div class="sub">Skipped</div>';
    return `<div class="card"><div class="name">${e.name}</div>${lines}</div>`;
  }).join('')).join('')
  + `<button class="btn secondary" data-a="del">Delete Workout</button>`;
}

function notesHTML(){
  const opts = [60, 75, 90, 120].map(n => `<option value="${n}" ${S.rest === n ? 'selected' : ''}>${n} sec</option>`).join('');
  return `<h3>Notes</h3><div class="card">${NOTES.map(n => `<div class="line"><span>✅ ${n}</span></div>`).join('')}</div>
    <h3>Rest timer</h3><div class="card row"><span style="flex:1">Rest between sets</span><select id="restSel">${opts}</select></div>
    ${DAYS.map(d => `<h3>Day ${d.id} – ${d.title}</h3><div class="card">${d.ex.map(e =>
      `<div class="line"><span>${e.name}</span><span>${e.cardio ? e.target : e.sets + '×' + e.target}</span></div>`).join('')}</div>`).join('')}
    <h3>Backup</h3>
    <button class="btn plain" data-a="export">Copy Backup</button>
    <button class="btn plain" data-a="import">Restore From Backup</button>`;
}

// ---------- Rest timer ----------
let restEnd = null, restTimer = null, audio = null;
function unlockAudio(){
  try { audio = audio || new (window.AudioContext || window.webkitAudioContext)(); if (audio.state === 'suspended') audio.resume(); } catch {}
}
function beep(){
  if (!audio) return;
  [0, 0.3, 0.6].forEach(t => {
    const o = audio.createOscillator(), g = audio.createGain();
    o.frequency.value = 880;
    g.gain.setValueAtTime(0.4, audio.currentTime + t);
    g.gain.exponentialRampToValueAtTime(0.001, audio.currentTime + t + 0.25);
    o.connect(g).connect(audio.destination);
    o.start(audio.currentTime + t); o.stop(audio.currentTime + t + 0.25);
  });
  if (navigator.vibrate) navigator.vibrate(300);
}
function startRest(){
  unlockAudio();
  restEnd = Date.now() + S.rest * 1000;
  $('#rest').hidden = false;
  clearInterval(restTimer); restTimer = setInterval(tick, 250); tick();
}
function stopRest(){ restEnd = null; clearInterval(restTimer); $('#rest').hidden = true; }
function tick(){
  if (!restEnd) return;
  const ms = restEnd - Date.now();
  if (ms <= 0) { stopRest(); beep(); return; }
  const s = Math.ceil(ms / 1000);
  $('#restTime').textContent = `Rest ${Math.floor(s / 60)}:${String(s % 60).padStart(2, '0')}`;
}

// ---------- Backup ----------
async function exportData(){
  const data = JSON.stringify({history: S.history, rest: S.rest});
  try { await navigator.clipboard.writeText(data); alert('Backup copied. Paste it into Notes or a message to keep it safe.'); }
  catch { prompt('Copy this backup text:', data); }
}
function importData(){
  const txt = prompt('Paste your backup text:');
  if (!txt) return;
  try {
    const d = JSON.parse(txt);
    if (!Array.isArray(d.history)) throw 0;
    if (!confirm(`Replace your history with ${d.history.length} workouts from the backup?`)) return;
    S.history = d.history; if (d.rest) S.rest = d.rest; save(); render();
  } catch { alert("That doesn't look like a valid backup."); }
}

// ---------- Events ----------
document.addEventListener('click', ev => {
  const b = ev.target.closest('[data-a]'); if (!b) return;
  const a = b.dataset.a, ex = b.dataset.ex, i = +b.dataset.i;
  switch (a) {
    case 'tab': view = b.dataset.tab; break;
    case 'open': {
      const d = day(+b.dataset.id);
      if (S.active && S.active.dayId !== d.id) {
        if (!confirm(`Day ${S.active.dayId} is still in progress. Discard it and start Day ${d.id}?`)) return;
        S.active = null; stopRest();
      }
      if (!S.active) S.active = newSession(d);
      save(); view = 'session'; break;
    }
    case 'resume': view = 'session'; break;
    case 'check': {
      const x = S.active.entries[ex][i];
      x.done = !x.done;
      if (x.done) {
        const hint = hintFor(ex, i); // blank fields reuse last time's numbers
        if (hint) { if (!x.w) x.w = hint.w; if (!x.r) x.r = hint.r; }
        if (!exById(ex).cardio) startRest();
      }
      save(); render(); return;
    }
    case 'add': S.active.entries[ex].push({w:'', r:'', done:false}); save(); render(); return;
    case 'rm': if (S.active.entries[ex].length > 1) S.active.entries[ex].pop(); save(); render(); return;
    case 'finish': {
      const {d, t} = count(S.active);
      if (!confirm(`Finish workout? ${d} of ${t} sets logged.`)) return;
      S.active.end = Date.now(); S.history.unshift(S.active); S.active = null;
      save(); stopRest(); view = 'history'; break;
    }
    case 'discard':
      if (!confirm('Discard this workout? Nothing will be saved.')) return;
      S.active = null; save(); stopRest(); view = 'home'; break;
    case 'back': view = view === 'detail' ? 'history' : 'home'; break;
    case 'detail': detailId = b.dataset.id; view = 'detail'; break;
    case 'del':
      if (!confirm('Delete this workout from history?')) return;
      S.history = S.history.filter(s => s.id !== detailId); save(); view = 'history'; break;
    case 'timer': startRest(); return;
    case 'plus': if (restEnd) { restEnd += 15000; tick(); } return;
    case 'skip': stopRest(); return;
    case 'export': exportData(); return;
    case 'import': importData(); return;
  }
  render(); window.scrollTo(0, 0);
});

document.addEventListener('input', ev => {
  const t = ev.target;
  if (t.dataset.f && S.active) { S.active.entries[t.dataset.ex][+t.dataset.i][t.dataset.f] = t.value; save(); }
});
document.addEventListener('change', ev => {
  if (ev.target.id === 'restSel') { S.rest = +ev.target.value; save(); }
});
document.addEventListener('visibilitychange', tick); // catch up the timer after unlocking the phone

render();
</script>
</body>
</html>