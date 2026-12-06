[iphone_svodka.html](https://github.com/user-attachments/files/35943804/iphone_svodka.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="ЦРиТ Сводка">
<title>ЦРиТ Когалым — Сводка</title>
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://w3.org' viewBox='0 0 180 180'%3E%3Crect width='180' height='180' rx='38' fill='%231e3a8a'/%3E%3Ctext x='90' y='88' font-family='Arial,sans-serif' font-size='44' font-weight='bold' fill='%23ffffff' text-anchor='middle'%3E%D0%A6%D0%A0%D0%B8%D0%A2%3C/text%3E%3Ctext x='90' y='132' font-family='Arial,sans-serif' font-size='22' fill='%2393c5fd' text-anchor='middle'%3E%D0%9A%D0%BE%D0%B3%D0%B0%D0%BB%D1%8B%D0%BC%3C/text%3E%3C/svg%3E">
<style>
  :root { --bg:#0f172a; --card:#1e293b; --border:#334155; --text:#f8fafc; --muted:#94a3b8; --blue:#3b82f6; --amber:#f59e0b; --green:#10b981; }
  * { box-sizing:border-box; font-family:-apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif; -webkit-tap-highlight-color:transparent; }
  body { margin:0; background:var(--bg); color:var(--text); padding:calc(env(safe-area-inset-top) + 14px) 14px calc(env(safe-area-inset-bottom) + 92px); }
  .top { display:flex; justify-content:space-between; align-items:center; margin-bottom:14px; }
  .top h1 { font-size:20px; margin:0; }
  .upd { font-size:12px; color:var(--muted); margin-top:3px; }
  .btn-rf { background:var(--card); border:1px solid var(--border); color:var(--text); padding:9px 13px; border-radius:12px; font-size:14px; font-weight:600; cursor:pointer; }
  .tabs { display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-bottom:14px; }
  .tab { background:var(--card); border:1px solid var(--border); color:var(--muted); padding:11px; border-radius:12px; font-weight:700; font-size:14px; text-align:center; cursor:pointer; }
  .tab.active { background:var(--blue); color:#fff; border-color:var(--blue); }
  .sec-title { font-size:12px; font-weight:700; text-transform:uppercase; letter-spacing:0.6px; margin:16px 0 8px; }
  .card { background:var(--card); border:1px solid var(--border); border-radius:14px; padding:13px 15px; margin-bottom:10px; }
  .row { display:flex; justify-content:space-between; align-items:center; padding:6px 0; border-bottom:1px solid rgba(255,255,255,0.06); font-size:14px; }
  .row:last-child { border-bottom:none; }
  .pbar { height:7px; background:#0f172a; border-radius:4px; overflow:hidden; margin:8px 0 6px; }
  .pbar-fill { height:100%; background:var(--blue); }
  .pbar-fill.done { background:var(--green); }
  .sub { display:flex; justify-content:space-between; font-size:12px; color:var(--muted); }
  .bottom-bar { position:fixed; left:0; right:0; bottom:0; background:rgba(15,23,42,0.92); backdrop-filter:blur(12px); -webkit-backdrop-filter:blur(12px); padding:10px 14px calc(env(safe-area-inset-bottom) + 10px); border-top:1px solid var(--border); display:flex; gap:8px; }
  .btn-main { flex:1; background:var(--green); color:#fff; border:none; padding:14px; border-radius:13px; font-size:15px; font-weight:700; cursor:pointer; }
  .btn-share { background:var(--blue); color:#fff; border:none; padding:14px 16px; border-radius:13px; font-size:15px; font-weight:700; cursor:pointer; }
  .modal { display:none; position:fixed; inset:0; background:rgba(0,0,0,0.78); z-index:50; padding:16px; align-items:center; justify-content:center; }
  .modal.open { display:flex; }
  .mbox { background:var(--card); border:1px solid var(--border); border-radius:16px; padding:16px; width:100%; max-width:460px; }
  textarea { width:100%; height:240px; background:#0f172a; color:#f8fafc; border:1px solid var(--border); border-radius:12px; padding:10px; font-size:13px; line-height:1.4; resize:none; margin:10px 0; }
  .chk-row { display:flex; gap:12px; flex-wrap:wrap; font-size:13px; margin-bottom:6px; }
</style>
</head>
<body>
  <div class="top">
    <div>
      <h1>🏭 ЦРиТ г. Когалым</h1>
      <div class="upd" id="upd-lbl">Загрузка данных с Яндекс.Диска...</div>
    </div>
    <button class="btn-rf" onclick="loadData()">🔄 Обновить</button>
  </div>

  <div class="tabs">
    <div class="tab active" id="t-day" onclick="sw('day')">📅 За сутки</div>
    <div class="tab" id="t-mon" onclick="sw('mon')">📈 План месяца</div>
  </div>

  <div id="v-day"></div>
  <div id="v-mon" style="display:none"></div>

  <div class="bottom-bar">
    <button class="btn-main" onclick="openReport()">📋 Мини-отчет в чат</button>
  </div>

  <div class="modal" id="rep-modal">
    <div class="mbox">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <b style="font-size:16px">Отчет для мессенджера</b>
        <button class="btn-rf" style="padding:5px 11px" onclick="document.getElementById('rep-modal').classList.remove('open')">✕</button>
      </div>
      <div class="chk-row" style="margin-top:10px">
        <label><input type="checkbox" id="c-sb" checked onchange="buildText()"> Сутки Сборка</label>
        <label><input type="checkbox" id="c-rz" checked onchange="buildText()"> Сутки Разборка</label>
        <label><input type="checkbox" id="c-pl" checked onchange="buildText()"> План месяца</label>
      </div>
      <textarea id="rep-txt"></textarea>
      <div style="display:flex;gap:8px">
        <button class="btn-main" onclick="copyText()">📋 Скопировать</button>
        <button class="btn-share" onclick="shareText()">📤 Поделиться</button>
      </div>
    </div>
  </div>


<script>
const YA_PUBLIC_URL = "https://yadi.sk";
let DATA = null;

function sw(tab) {
  document.getElementById('t-day').classList.toggle('active', tab==='day');
  document.getElementById('t-mon').classList.toggle('active', tab==='mon');
  document.getElementById('v-day').style.display = tab==='day' ? 'block' : 'none';
  document.getElementById('v-mon').style.display = tab==='mon' ? 'block' : 'none';
}

async function loadData() {
  document.getElementById('upd-lbl').innerText = 'Синхронизация с Яндекс.Диском...';
  try {
    const api = 'https://' + 'cloud-api.' + 'yandex.net' + '/v1/disk/public/resources/download?public_key=' + encodeURIComponent(YA_PUBLIC_URL);
    const r1 = await fetch(api);
    const j1 = await r1.json();
    if(!j1.href) throw new Error('Нет ссылки скачивания');
    const r2 = await fetch(j1.href);
    DATA = await r2.json();
    document.getElementById('upd-lbl').innerText = `Сутки: ${DATA.shift_date} • Обновлено: ${DATA.updated_at}`;
    renderDay();
    renderMonth();
  } catch(e) {
    document.getElementById('upd-lbl').innerText = 'Ошибка загрузки: ' + e.message;
  }
}

function renderDay() {
  const d = DATA.daily;
  const renderSec = (title, color, sec) => {
    const blocks = [
      ['ЭЦН', sec.ecn], ['ПЭД (ВДМ/ЭДМ)', sec.vdm], ['ГЗ (Гидрозащита)', sec.gz],
      ['ГС / Клапана', sec.gs], ['Текущий ремонт', sec.tek]
    ];
    let grandTotal = 0;
    let rowsHtml = '';
    blocks.forEach(([name, blk]) => {
      const g = Number(blk.grand || 0);
      grandTotal += g;
      if(g > 0) {
        const details = blk.rows.filter(r => !r.is_sub && Number(r.total) > 0)
          .map(r => `${r.label}: ${r.total}`).join(', ');
        rowsHtml += `<div class="row"><div><b>${name}</b><div style="font-size:12px;color:var(--muted)">${details}</div></div><b style="font-size:16px">${g} шт.</b></div>`;
      }
    });
    return `<div class="sec-title" style="color:${color}">${title} (Итого: ${grandTotal} шт.)</div>
      <div class="card">${rowsHtml || '<div style="color:var(--muted);font-size:13px">За эти сутки данных пока нет</div>'}</div>`;
  };
  document.getElementById('v-day').innerHTML =
    renderSec('🔵 Сборка за сутки', '#60a5fa', d.sborka) +
    renderSec('🟠 Разборка за сутки', '#f59e0b', d.razborka);
}

function renderMonth() {
  const dash = DATA.dashboard;
  let h = `<div class="sec-title" style="color:#60a5fa">Сборка — выполнение плана месяца</div>`;
  h += (dash.cards || []).map(c => `
    <div class="card">
      <div style="display:flex;justify-content:space-between;font-weight:700">
        <span>${c.title}</span><span style="color:${c.pct>=100?'var(--green)':'#60a5fa'}">${c.pct}%</span>
      </div>
      <div class="pbar"><div class="pbar-fill ${c.pct>=100?'done':''}" style="width:${Math.min(100,c.pct)}%"></div></div>
      <div class="sub">
        <span>Факт: <b style="color:#fff">${c.fact}</b> / ${c.plan} шт.</span>
        <span>Темп: <b style="color:${c.diff>=0?'var(--green)':'#ef4444'}">${c.diff>=0?'+':''}${c.diff}/сут</b></span>
      </div>
    </div>`).join('');

  h += `<div class="sec-title" style="color:#f59e0b">Разборка — факт за месяц</div><div class="card">`;
  h += (dash.razb_cards || []).map(c => `
    <div class="row"><span>${c.title}</span><span><b>${c.fact} шт.</b> <span style="color:var(--muted);font-size:12px">(${c.avg_day}/сут)</span></span></div>`
  ).join('');
  h += `</div>`;
  document.getElementById('v-mon').innerHTML = h;
}

function openReport() {
  if(!DATA) return;
  buildText();
  document.getElementById('rep-modal').classList.add('open');
}

function buildText() {
  if(!DATA) return;
  const d = DATA.daily;
  const dash = DATA.dashboard;
  let lines = [`📊 Сводка ЦРиТ г. Когалым (${DATA.shift_date})`, ``];

  const fmtSec = (hdr, sec) => {
    const blocks = [['ЭЦН', sec.ecn], ['ПЭД', sec.vdm], ['ГЗ', sec.gz], ['ГС/Клапана', sec.gs], ['Текущий', sec.tek]];
    let tot = 0, sub = [];
    blocks.forEach(([nm, blk]) => {
      const g = Number(blk.grand || 0);
      tot += g;
      if(g > 0) {
        const det = blk.rows.filter(r => !r.is_sub && Number(r.total) > 0).map(r => `${r.label} - ${r.total}`).join(', ');
        sub.push(`• ${nm}: ${g} шт. (${det})`);
      }
    });
    lines.push(`${hdr}: ${tot} шт.`);
    if(sub.length) lines.push(...sub);
    lines.push(``);
  };

  if(document.getElementById('c-sb').checked) fmtSec('🔵 СБОРКА за сутки', d.sborka);
  if(document.getElementById('c-rz').checked) fmtSec('🟠 РАЗБОРКА за сутки', d.razborka);

  if(document.getElementById('c-pl').checked) {
    lines.push(`📈 План месяца (Сборка):`);
    (dash.cards || []).forEach(c => {
      lines.push(`• ${c.title}: ${c.fact} / ${c.plan} (${c.pct}%)`);
    });
  }
  document.getElementById('rep-txt').value = lines.join('\n').trim();
}

function copyText() {
  const ta = document.getElementById('rep-txt');
  ta.select();
  navigator.clipboard.writeText(ta.value);
  alert('Отчет скопирован!');
}

function shareText() {
  const txt = document.getElementById('rep-txt').value;
  if(navigator.share) {
    navigator.share({ title: 'Сводка ЦРиТ', text: txt });
  } else {
    copyText();
  }
}

loadData();
</script>
</body>
</html>

