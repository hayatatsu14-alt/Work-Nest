**<!doctype html>**

**<html lang="ja">**

**<head>**

**<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">**

**<title>WorkNest v0.8.0 Cloud｜仕事を整える</title>**

**<style>**

**:root{--bg:#f5f7fa;--panel:#fff;--ink:#263445;--muted:#718096;--line:#e5eaf0;--blue:#426b9a;--blue2:#eaf1f8;--green:#e8f4ee;--amber:#fff4df;--red:#fff0ed}**

**\*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.55 system-ui,-apple-system,"Segoe UI",sans-serif}**

**button,input,textarea,select{font:inherit}button{cursor:pointer;border:0;border-radius:10px;padding:10px 14px;background:var(--blue);color:#fff}button.secondary{background:#eef2f6;color:#344256}button.ghost{background:transparent;color:var(--blue);padding:6px 8px}button.danger{background:#fff0ed;color:#a34b3e}**

**header{min-height:66px;background:#fff;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;padding:10px 24px;position:sticky;top:0;z-index:3}**

**.brandwrap{display:flex;align-items:center;gap:10px;flex-wrap:wrap}**

**.brand{font-weight:750;font-size:18px;letter-spacing:.2px}.brand span{color:var(--blue)}.subbrand{font-size:12px;color:var(--muted)}**

**.header-right{display:flex;align-items:center;gap:10px;flex-wrap:wrap}**

**.save-status{font-size:12px;padding:5px 10px;border-radius:999px;background:#eef2f6;color:#465669;border:1px solid var(--line)}**

**.save-status.ok{background:#e8f4ee;color:#2f6849;border-color:#c8e3d5}**

**.save-status.warn{background:#fff4df;color:#8b6524;border-color:#f0dfb8}**

**.save-status.err{background:#fff0ed;color:#9c5144;border-color:#f2ccc4}**

**.layout{display:grid;grid-template-columns:220px 1fr;min-height:calc(100vh - 66px)}aside{padding:22px 14px;border-right:1px solid var(--line);background:#fbfcfd}.nav{display:grid;gap:6px}.nav button{background:transparent;color:#536174;text-align:left}.nav button.active{background:var(--blue2);color:#244e7a;font-weight:700}.nav .navhint{font-size:11px;color:var(--muted);padding:20px 10px 4px}**

**main{padding:28px;max-width:1250px;width:100%;margin:auto}.pagehead{display:flex;justify-content:space-between;align-items:flex-start;gap:14px;margin-bottom:22px}.pagehead h1{margin:0 0 5px;font-size:25px}.muted{color:var(--muted)}.small{font-size:12px}.grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px}.two{display:grid;grid-template-columns:1.25fr 1fr;gap:16px}.two.single{grid-template-columns:1fr}.card{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:18px;margin-bottom:16px}.stat{font-size:28px;font-weight:750;margin-top:4px}.sectiontitle{font-weight:700;margin:0 0 12px}.row{display:flex;align-items:center;justify-content:space-between;gap:10px}.item{padding:12px 0;border-top:1px solid var(--line)}.item:first-child{border-top:0}.itemtitle{font-weight:650}.nextstep{font-size:12px;color:var(--ink);background:var(--accent-soft);border-radius:8px;padding:5px 9px;margin-top:6px;display:inline-block;max-width:100%;white-space:pre-wrap}.tag{font-size:11px;border-radius:20px;padding:4px 8px;background:#eef2f6;color:#526174;white-space:nowrap}.tag.high{background:var(--red);color:#9c5144}.tag.wait{background:var(--amber);color:#8b6524}.tag.done{background:var(--green);color:#3e7758}**

**.actions{display:flex;gap:8px;flex-wrap:wrap}.field{display:grid;gap:5px;margin:10px 0}.field label{font-size:12px;color:#627084;font-weight:650}.field input,.field textarea,.field select,.search{border:1px solid var(--line);border-radius:9px;padding:10px;background:#fff;color:var(--ink);width:100%}.field textarea{min-height:90px;resize:vertical}.filters{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}.filters input{max-width:300px}.filters select{width:auto;min-width:125px}.empty{padding:22px 8px;text-align:center;color:var(--muted)}.focusbox{background:#f7faff;border:1px solid #dce7f2;border-radius:12px;padding:14px;margin:10px 0}.focusbox label{display:flex;align-items:center;gap:10px}.focusbox input{width:18px;height:18px}.progress{height:7px;background:#edf0f4;border-radius:8px;overflow:hidden}.progress span{display:block;height:100%;background:#7198bf}.modalbg{position:fixed;inset:0;background:#17263866;display:none;align-items:center;justify-content:center;padding:16px;z-index:5}.modal{background:#fff;border-radius:16px;padding:22px;width:min(560px,100%);max-height:90vh;overflow:auto}.modal h2{margin:0 0 12px}.footerhint{font-size:12px;color:var(--muted);margin-top:14px}.checkrow{display:flex;gap:8px;align-items:center;cursor:pointer}.pill{border-radius:20px;padding:5px 9px;background:#f0f3f7;font-size:12px}**

**.toggle-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:8px;margin-top:10px}**

**.toggle-pill{display:flex;align-items:center;gap:8px;padding:9px 12px;border:1px solid var(--line);border-radius:10px;background:var(--bg);cursor:pointer;font-size:13px}**

**.toggle-pill input{width:16px;height:16px;margin:0;accent-color:var(--accent)}**

**.calendar-toolbar{display:flex;align-items:center;gap:8px;flex-wrap:wrap;margin-bottom:14px}**

**.calendar-grid{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));border-top:1px solid var(--line);border-left:1px solid var(--line)}**

**.calendar-cell{min-height:112px;padding:7px;border-right:1px solid var(--line);border-bottom:1px solid var(--line);background:var(--panel);min-width:0}**

**.calendar-cell.outside{opacity:.45}.calendar-cell.today{background:var(--accent-soft)}**

**.calendar-day{font-size:12px;font-weight:700;margin-bottom:5px}**

**.calendar-entry{display:block;width:100%;text-align:left;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;padding:3px 6px;margin:3px 0;border-radius:6px;background:#eaf1f8;color:#244e7a;font-size:11px}**

**.calendar-entry.event{background:#e8f4ee;color:#286044}.calendar-entry.overdue{background:#fff0ed;color:#9c5144}**

**.calendar-weekday{padding:7px;text-align:center;font-size:12px;font-weight:700;background:var(--accent-soft);border:1px solid var(--line)}**

**.mini-cal-card{padding:14px 16px}**

**.mini-cal-head{display:flex;align-items:center;justify-content:space-between;gap:6px;margin-bottom:6px}**

**.mini-cal-title{font-size:14px;font-weight:700;margin:0}**

**.mini-cal-btn{padding:3px 8px;font-size:11px;border-radius:7px}**

**.mini-cal-grid{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:2px;text-align:center}**

**.mini-cal-dow{font-size:10px;color:var(--muted);font-weight:700;padding:2px 0}**

**.mini-cal-day{border:1px solid transparent;border-radius:6px;padding:2px 1px;background:transparent;color:var(--ink);font-size:11px;line-height:1.1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:1px;min-height:28px}**

**.mini-cal-day:hover{background:#eef2f6}**

**.mini-cal-day.outside{opacity:.32}**

**.mini-cal-day.today{background:var(--accent-soft);border-color:var(--accent);font-weight:700}**

**.mini-dots{display:flex;gap:2px;height:4px;align-items:center}**

**.mini-dot{width:4px;height:4px;border-radius:50%;background:var(--accent)}**

**.mini-dot.ev{background:#2d8a5b}**

**.mini-dot.od{background:#c25948}**

**.mini-cal-foot{display:flex;align-items:center;justify-content:space-between;gap:6px;margin-top:6px;font-size:11px}**

**.color-options{display:flex;gap:9px;flex-wrap:wrap}.color-dot{width:30px;height:30px;border-radius:50%;border:3px solid white;box-shadow:0 0 0 1px #aab4bf}.color-dot.selected{box-shadow:0 0 0 3px var(--ink)}**

**:root{--accent:var(--blue);--accent-soft:var(--blue2);--font-scale:1;--card-pad:18px}**

**body{font-size:calc(15px \* var(--font-scale))}**

**button{background:var(--accent)}**

**.nav button.active{background:var(--accent-soft);color:var(--accent)}**

**.card{padding:var(--card-pad)}**

**body.theme-dark{--bg:#18212b;--panel:#222e3a;--ink:#e7edf4;--muted:#aab7c5;--line:#394858;--blue:#83addb;--blue2:#2c4054}**

**body.theme-dark header,body.theme-dark aside,body.theme-dark .modal{background:#202b36}**

**body.theme-dark .field input,body.theme-dark .field textarea,body.theme-dark .field select,body.theme-dark .search{background:#18232e;color:var(--ink);border-color:var(--line)}**

**body.theme-dark button.secondary{background:#354453;color:#e7edf4}**

**body.theme-dark .mini-cal-day:hover{background:#2d3c4b}**

**body.theme-dark .focusbox{background:#1b2631;border-color:#334353}**

**body.high-contrast{--line:#8493a2;--muted:#4b5968}**

**body.theme-dark.high-contrast{--line:#a4b2c0;--muted:#d1dbe5}**

**body.density-compact .card{--card-pad:11px}body.density-compact .item{padding:7px 0}**

**body.density-roomy .card{--card-pad:24px}**

**@media(max-width:800px){.layout{grid-template-columns:1fr}aside{padding:8px;border-right:0;border-bottom:1px solid var(--line);position:sticky;top:66px;z-index:2}.nav{display:flex;overflow:auto}.nav button{white-space:nowrap;padding:9px 12px}.nav .navhint{display:none}main{padding:18px 14px}.grid{grid-template-columns:repeat(2,minmax(0,1fr))}.two{grid-template-columns:1fr}.pagehead{align-items:center}.pagehead h1{font-size:22px}}**

**@media(max-width:440px){header{padding:0 14px}.subbrand{display:none}.grid{grid-template-columns:1fr 1fr}.card{padding:14px}.stat{font-size:24px}.pagehead{align-items:flex-start;flex-direction:column}}**

**@media(max-width:600px){.calendar-cell{min-height:82px;padding:4px}.calendar-entry{font-size:10px;padding:2px 3px}.calendar-day{font-size:11px}}**

**</style>**

**</head>**

**<body>**

**<header>**

&#x20; **<div class="brandwrap">**

&#x20;   **<span class="brand">Work<span>Nest</span></span>**

&#x20;   **<span class="subbrand">仕事を、ひとつずつ整える（v0.8.0 Cloud）</span>**

&#x20; **</div>**

&#x20; **<div class="header-right">**

&#x20;   **<span id="saveStatus" class="save-status ok" role="status" aria-live="polite">保存済み</span>**

&#x20;   **<button class="secondary" id="syncBtn" onclick="syncFromCloud()" style="display:none">↻ 同期</button>**

&#x20;   **<button onclick="openTask()">＋ 追加する</button>**

&#x20; **</div>**

**</header>**

**<div class="layout">**

**<aside><nav class="nav">**

**<button data-page="home" class="active" onclick="show('home')">⌂ ホーム</button>**

**<button data-page="inbox" onclick="show('inbox')">↓ とりあえず入れる</button>**

**<button data-page="tasks" onclick="show('tasks')">✓ タスク</button>**

**<button data-page="notes" onclick="show('notes')">▤ メモ・記録</button>**

**<button data-page="projects" onclick="show('projects')">▦ プロジェクト</button>**

**<button data-page="done" onclick="show('done')">✓ 完了したこと</button>**

**<button data-page="calendar" onclick="show('calendar')">▦ カレンダー</button>**

**<button data-page="consult" onclick="show('consult')">✧ AIに相談</button>**

**<button data-page="settings" onclick="show('settings')">⚙ 設定・バックアップ</button>**

**<div class="navhint">まずは入力。整理はあとから。</div>**

**</nav></aside>**

**<main id="app"></main>**

**</div>**

**<div class="modalbg" id="modalbg" onclick="if(event.target===this)closeModal()"><div class="modal" id="modal"></div></div>**

**<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>**

**<script>**

**const KEY='worknest\_v2\_data';**

**const SETTINGS\_KEY='worknest\_v07\_settings';**

**const CLOUD\_CFG\_KEY='worknest\_v08\_supabase\_cfg';**

**const HOME\_BLOCK\_DEFS=\[**

&#x20; **{key:'stats',label:'状況サマリー（件数カード）'},**

&#x20; **{key:'upcoming',label:'直近7日間のタスク'},**

&#x20; **{key:'miniCal',label:'コンパクトカレンダー'},**

&#x20; **{key:'noDue',label:'期限未設定のタスク'},**

&#x20; **{key:'notes',label:'最近のメモ'},**

&#x20; **{key:'waiting',label:'返答待ち'},**

&#x20; **{key:'quick',label:'まずはここから（クイック操作）'}**

**];**

**const defaultHomeBlocks=()=>({stats:true,upcoming:true,miniCal:true,noDue:true,notes:true,waiting:true,quick:true});**

**const defaultDb=()=>({tasks:\[],notes:\[],projects:\[],focus:\[],events:\[],consultations:\[]});**

**const defaultSettings=()=>({theme:'light',accent:'#426b9a',textSize:'normal',contrast:'normal',density:'normal',lastBackupAt:'',homeBlocks:defaultHomeBlocks()});**

**const defaultCloudCfg=()=>({url:'',anonKey:''});**



**let cloudCfg=loadCloudCfgSafe();**

**let sbClient=null;**

**let currentUser=null;**

**let authMode='login';**

**let authMessage='';**

**let cloudSyncTimer=null;**

**let cloudSyncing=false;**



**function loadCloudCfgSafe(){**

&#x20; **try{**

&#x20;   **const raw=localStorage.getItem(CLOUD\_CFG\_KEY);**

&#x20;   **if(!raw)return defaultCloudCfg();**

&#x20;   **const p=JSON.parse(raw);**

&#x20;   **return {url:(p\&\&p.url||'').trim(),anonKey:(p\&\&p.anonKey||'').trim()};**

&#x20; **}catch(\_){return defaultCloudCfg()}**

**}**

**function initSupabaseClient(){**

&#x20; **sbClient=null;**

&#x20; **if(!cloudCfg.url||!cloudCfg.anonKey||!window.supabase||!window.supabase.createClient)return;**

&#x20; **try{sbClient=window.supabase.createClient(cloudCfg.url,cloudCfg.anonKey)}catch(\_){sbClient=null}**

**}**



**let saveState={status:'ok',text:'保存済み',detail:''};**

**function setSaveStatus(status,text,detail=''){**

&#x20; **saveState={status,text,detail};**

&#x20; **const el=document.getElementById('saveStatus');**

&#x20; **if(!el)return;**

&#x20; **el.className='save-status '+status;**

&#x20; **el.textContent=text;**

&#x20; **el.title=detail||text;**

**}**

**function updateSyncButton(){**

&#x20; **const btn=document.getElementById('syncBtn');**

&#x20; **if(!btn)return;**

&#x20; **btn.style.display=(sbClient\&\&currentUser)?'inline-flex':'none';**

**}**



**function loadDbSafe(){**

&#x20; **try{**

&#x20;   **const raw=localStorage.getItem(KEY);**

&#x20;   **if(!raw)return defaultDb();**

&#x20;   **const parsed=JSON.parse(raw);**

&#x20;   **return {...defaultDb(),...(parsed\&\&typeof parsed==='object'?parsed:{})};**

&#x20; **}catch(err){**

&#x20;   **setSaveStatus('warn','読み込み注意','保存データの読み取りに問題があったため、初期状態で起動しました。バックアップがあれば復元できます。');**

&#x20;   **return defaultDb();**

&#x20; **}**

**}**



**function loadSettingsSafe(){**

&#x20; **try{**

&#x20;   **const raw=localStorage.getItem(SETTINGS\_KEY);**

&#x20;   **if(!raw)return defaultSettings();**

&#x20;   **const parsed=JSON.parse(raw);**

&#x20;   **const merged={...defaultSettings(),...(parsed\&\&typeof parsed==='object'?parsed:{})};**

&#x20;   **merged.homeBlocks={...defaultHomeBlocks(),...(merged.homeBlocks\&\&typeof merged.homeBlocks==='object'?merged.homeBlocks:{})};**

&#x20;   **return merged;**

&#x20; **}catch(err){**

&#x20;   **return defaultSettings();**

&#x20; **}**

**}**



**let db=loadDbSafe();**

**db.tasks=Array.isArray(db.tasks)?db.tasks:\[];**

**db.notes=Array.isArray(db.notes)?db.notes:\[];**

**db.projects=Array.isArray(db.projects)?db.projects:\[];**

**db.focus=Array.isArray(db.focus)?db.focus:\[];**

**db.events=Array.isArray(db.events)?db.events:\[];**

**db.consultations=Array.isArray(db.consultations)?db.consultations:\[];**



**let settings=loadSettingsSafe();**

**let homeCustomizerOpen=false;**

**let calendarMode='month';**

**let calendarCursor=new Date(); calendarCursor.setDate(1);**

**let miniCalCursor=new Date(); miniCalCursor.setDate(1);**

**let consultPrompt='';**

**let page='home',filter='all',searchTerm='';**

**const $=s=>document.querySelector(s);**



**async function pushToCloudNow(){**

&#x20; **if(!sbClient||!currentUser)return true;**

&#x20; **cloudSyncing=true;**

&#x20; **setSaveStatus('warn','クラウド同期中...','クラウドにデータを保存しています');**

&#x20; **try{**

&#x20;   **const {error}=await sbClient.from('worknest\_user\_state').upsert({**

&#x20;     **user\_id:currentUser.id,**

&#x20;     **db\_json:db,**

&#x20;     **settings\_json:settings,**

&#x20;     **updated\_at:new Date().toISOString()**

&#x20;   **},{onConflict:'user\_id'});**

&#x20;   **if(error)throw error;**

&#x20;   **const now=new Date();**

&#x20;   **const hh=String(now.getHours()).padStart(2,'0');**

&#x20;   **const mm=String(now.getMinutes()).padStart(2,'0');**

&#x20;   **setSaveStatus('ok',`クラウド同期済み（${hh}:${mm}）`,`最終同期: ${now.toLocaleTimeString('ja-JP')}`);**

&#x20;   **return true;**

&#x20; **}catch(err){**

&#x20;   **setSaveStatus('err','同期エラー','クラウドへの保存に失敗しました。通信状況やSupabase設定を確認してください。');**

&#x20;   **return false;**

&#x20; **}finally{**

&#x20;   **cloudSyncing=false;**

&#x20; **}**

**}**



**function scheduleCloudPush(){**

&#x20; **if(!sbClient||!currentUser)return;**

&#x20; **if(cloudSyncTimer)clearTimeout(cloudSyncTimer);**

&#x20; **cloudSyncTimer=setTimeout(()=>{pushToCloudNow()},450);**

**}**



**async function syncFromCloud(){**

&#x20; **if(!sbClient||!currentUser)return;**

&#x20; **setSaveStatus('warn','読み込み中...','クラウドから最新データを取得しています');**

&#x20; **try{**

&#x20;   **const {data,error}=await sbClient.from('worknest\_user\_state')**

&#x20;     **.select('db\_json,settings\_json,updated\_at')**

&#x20;     **.eq('user\_id',currentUser.id)**

&#x20;     **.maybeSingle();**

&#x20;   **if(error)throw error;**

&#x20;   **if(data){**

&#x20;     **if(data.db\_json\&\&typeof data.db\_json==='object'){**

&#x20;       **db={...defaultDb(),...data.db\_json};**

&#x20;       **db.tasks=Array.isArray(db.tasks)?db.tasks:\[];**

&#x20;       **db.notes=Array.isArray(db.notes)?db.notes:\[];**

&#x20;       **db.projects=Array.isArray(db.projects)?db.projects:\[];**

&#x20;       **db.focus=Array.isArray(db.focus)?db.focus:\[];**

&#x20;       **db.events=Array.isArray(db.events)?db.events:\[];**

&#x20;       **db.consultations=Array.isArray(db.consultations)?db.consultations:\[];**

&#x20;     **}**

&#x20;     **if(data.settings\_json\&\&typeof data.settings\_json==='object'){**

&#x20;       **settings={...defaultSettings(),...data.settings\_json};**

&#x20;       **settings.homeBlocks={...defaultHomeBlocks(),...(settings.homeBlocks||{})};**

&#x20;     **}**

&#x20;     **localStorage.setItem(KEY,JSON.stringify(db));**

&#x20;     **localStorage.setItem(SETTINGS\_KEY,JSON.stringify(settings));**

&#x20;     **applySettings();**

&#x20;   **}else{**

&#x20;     **await pushToCloudNow();**

&#x20;   **}**

&#x20;   **const now=new Date();**

&#x20;   **const hh=String(now.getHours()).padStart(2,'0');**

&#x20;   **const mm=String(now.getMinutes()).padStart(2,'0');**

&#x20;   **setSaveStatus('ok',`クラウド同期済み（${hh}:${mm}）`,`最新データ取得: ${now.toLocaleTimeString('ja-JP')}`);**

&#x20;   **render();**

&#x20; **}catch(err){**

&#x20;   **setSaveStatus('err','同期失敗','クラウドからの読み込みに失敗しました。');**

&#x20;   **alert('クラウドからの読み込みに失敗しました。SQLテーブルやRLS設定を確認してください。');**

&#x20; **}**

**}**



**function save(){**

&#x20; **setSaveStatus('warn','保存中...','ブラウザにデータを保存しています');**

&#x20; **try{**

&#x20;   **localStorage.setItem(KEY,JSON.stringify(db));**

&#x20;   **localStorage.setItem(SETTINGS\_KEY,JSON.stringify(settings));**

&#x20;   **const now=new Date();**

&#x20;   **const hh=String(now.getHours()).padStart(2,'0');**

&#x20;   **const mm=String(now.getMinutes()).padStart(2,'0');**

&#x20;   **if(sbClient\&\&currentUser){**

&#x20;     **setSaveStatus('warn',`保存中（同期待ち ${hh}:${mm}）`,`ローカル保存済み／クラウドへ同期中`);**

&#x20;     **scheduleCloudPush();**

&#x20;   **}else{**

&#x20;     **setSaveStatus('ok',`保存済み（${hh}:${mm}）`,`最終保存: ${now.toLocaleTimeString('ja-JP')}`);**

&#x20;   **}**

&#x20;   **return true;**

&#x20; **}catch(err){**

&#x20;   **const msg='保存できませんでした。空き容量やブラウザの制限を確認し、バックアップを書き出してください。';**

&#x20;   **setSaveStatus('err','保存失敗',msg);**

&#x20;   **alert(msg);**

&#x20;   **return false;**

&#x20; **}**

**}**



**const esc=s=>String(s??'').replace(/\[\&<>"']/g,c=>({'\&':'\&amp;','<':'\&lt;','>':'\&gt;','"':'\&quot;',"'":'\&#39;'}\[c]));**

**const today=()=>{let d=new Date();return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`};**

**const ymd=d=>`${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;**

**const dateLabel=d=>d?new Date(d+'T00:00:00').toLocaleDateString('ja-JP',{month:'numeric',day:'numeric'}):'期限なし';**

**const projectName=id=>db.projects.find(p=>p.id===id)?.name||'未分類';**

**const statusName=s=>({todo:'未着手',doing:'進行中',wait:'返答待ち',done:'完了'}\[s]||'未着手');**



**function show(p){**

&#x20; **page=p;**

&#x20; **document.querySelectorAll('.nav button').forEach(b=>b.classList.toggle('active',b.dataset.page===p));**

&#x20; **render();**

**}**

**function render(){**

&#x20; **({home:home,inbox:inbox,tasks:tasks,notes:notes,projects:projects,done:done,calendar:calendar,consult:consult,settings:settingsPage,account:accountPage}\[page]||home)();**

&#x20; **setSaveStatus(saveState.status,saveState.text,saveState.detail);**

&#x20; **updateSyncButton();**

**}**

**function head(title,desc,btn=''){return `<div class="pagehead"><div><h1>${title}</h1><div class="muted">${desc}</div></div>${btn}</div>`}**

**function taskLine(t,compact=false){return `<div class="item"><div class="row"><div style="min-width:0"><div class="itemtitle">${esc(t.title)}</div><div class="small muted">${esc(projectName(t.project))} ${t.due?dateLabel(t.due):'期限なし'} ${t.due\&\&t.due<today()\&\&t.status!=='done'?'・期限超過':''}</div>${t.detail?`<div class="nextstep">次の一歩：${esc(t.detail)}</div>`:''}</div><div class="actions"><span class="tag ${t.priority==='高'?'high':''}">${esc(t.priority||'中')}</span><span class="tag ${t.status==='wait'?'wait':t.status==='done'?'done':''}">${statusName(t.status)}</span></div></div>${compact?'':`<div class="actions" style="margin-top:8px"><button class="ghost" onclick="editTask('${t.id}')">編集</button>${t.status!=='done'?`<button class="ghost" onclick="toggleDone('${t.id}')">完了にする</button>`:''}<button class="ghost" onclick="deleteTask('${t.id}')">削除</button></div>`}</div>`}**

**function addDays(date, n){**

&#x20; **const \[y,m,day]=date.split('-').map(Number);**

&#x20; **const d=new Date(y,(m||1)-1,(day||1)+n);**

&#x20; **return ymd(d);**

**}**

**function weekdayLabel(d){**

&#x20; **const \[y,m,day]=d.split('-').map(Number);**

&#x20; **return new Date(y,(m||1)-1,day||1).toLocaleDateString('ja-JP',{month:'numeric',day:'numeric',weekday:'short'});**

**}**



**function toggleHomeBlock(key,checked){**

&#x20; **settings.homeBlocks={...defaultHomeBlocks(),...(settings.homeBlocks||{})};**

&#x20; **settings.homeBlocks\[key]=!!checked;**

&#x20; **save();**

&#x20; **render();**

**}**

**function resetHomeBlocks(){**

&#x20; **settings.homeBlocks=defaultHomeBlocks();**

&#x20; **save();**

&#x20; **render();**

**}**

**function homeBlocksToggleHtml(){**

&#x20; **const hb=settings.homeBlocks||defaultHomeBlocks();**

&#x20; **return `<div class="toggle-grid">${HOME\_BLOCK\_DEFS.map(b=>`<label class="toggle-pill"><input type="checkbox" ${hb\[b.key]!==false?'checked':''} onchange="toggleHomeBlock('${b.key}',this.checked)"><span>${esc(b.label)}</span></label>`).join('')}</div>`;**

**}**



**function shiftMiniCal(n){**

&#x20; **miniCalCursor=new Date(miniCalCursor.getFullYear(),miniCalCursor.getMonth()+n,1);**

&#x20; **render();**

**}**

**function openCalendarOnDate(dateStr){**

&#x20; **const parts=dateStr.split('-').map(Number);**

&#x20; **calendarCursor=new Date(parts\[0],(parts\[1]||1)-1,parts\[2]||1);**

&#x20; **calendarMode='day';**

&#x20; **show('calendar');**

**}**

**function openDayQuickModal(dateStr){**

&#x20; **const dayTasks=db.tasks.filter(t=>t.due===dateStr\&\&t.status!=='done');**

&#x20; **const dayEvents=db.events.filter(e=>e.date===dateStr);**

&#x20; **const label=weekdayLabel(dateStr);**

&#x20; **const taskHtml=dayTasks.length**

&#x20;   **? dayTasks.map(t=>`<div class="item"><div class="row"><div style="min-width:0"><b>◆ ${esc(t.title)}</b><div class="small muted">${esc(projectName(t.project))} ・ ${statusName(t.status)}</div></div><div class="actions"><button class="ghost" onclick="editTask('${t.id}')">編集</button><button class="ghost" onclick="toggleDone('${t.id}');closeModal()">完了</button></div></div></div>`).join('')**

&#x20;   **: '<div class="small muted" style="padding:6px 0">期限のタスクはありません。</div>';**

&#x20; **const eventHtml=dayEvents.length**

&#x20;   **? dayEvents.map(e=>`<div class="item"><div class="row"><div style="min-width:0"><b>● ${esc(e.title)}</b>${e.detail?`<div class="small muted">${esc(e.detail)}</div>`:''}</div><button class="ghost" onclick="editEvent('${e.id}')">編集</button></div></div>`).join('')**

&#x20;   **: '<div class="small muted" style="padding:6px 0">予定はありません。</div>';**

&#x20; **openModal(`**

&#x20;   **<h2>${label} の予定・タスク</h2>**

&#x20;   **<div class="sectiontitle" style="margin-top:10px">タスク（期限）</div>**

&#x20;   **${taskHtml}**

&#x20;   **<div class="sectiontitle" style="margin-top:14px">予定</div>**

&#x20;   **${eventHtml}**

&#x20;   **<div class="actions" style="margin-top:16px">**

&#x20;     **<button onclick="openTaskWithDue('${dateStr}')">＋ この日にタスク追加</button>**

&#x20;     **<button class="secondary" onclick="openEvent('${dateStr}')">＋ 予定追加</button>**

&#x20;     **<button class="ghost" onclick="closeModal();openCalendarOnDate('${dateStr}')">カレンダー画面で開く</button>**

&#x20;     **<button type="button" class="secondary" onclick="closeModal()">閉じる</button>**

&#x20;   **</div>**

&#x20; **`);**

**}**

**function miniCalendarCard(){**

&#x20; **const base=new Date(miniCalCursor.getFullYear(),miniCalCursor.getMonth(),1);**

&#x20; **const first=new Date(base.getFullYear(),base.getMonth(),1);**

&#x20; **const start=new Date(first);**

&#x20; **start.setDate(first.getDate()-first.getDay());**

&#x20; **const dows=\['日','月','火','水','木','金','土'].map(x=>`<div class="mini-cal-dow">${x}</div>`).join('');**

&#x20; **const cells=\[];**

&#x20; **for(let i=0;i<42;i++){**

&#x20;   **const d=new Date(start);**

&#x20;   **d.setDate(start.getDate()+i);**

&#x20;   **const key=ymd(d);**

&#x20;   **const openTasks=db.tasks.filter(t=>t.due===key\&\&t.status!=='done');**

&#x20;   **const hasOverdue=openTasks.some(t=>key<today());**

&#x20;   **const hasTask=openTasks.length>0;**

&#x20;   **const hasEvent=db.events.some(e=>e.date===key);**

&#x20;   **const outside=d.getMonth()!==base.getMonth();**

&#x20;   **const isToday=key===today();**

&#x20;   **const dots=\[**

&#x20;     **hasTask?`<span class="mini-dot ${hasOverdue?'od':''}"></span>`:'',**

&#x20;     **hasEvent?`<span class="mini-dot ev"></span>`:''**

&#x20;   **].join('');**

&#x20;   **cells.push(`<button type="button" class="mini-cal-day ${outside?'outside':''} ${isToday?'today':''}" onclick="openDayQuickModal('${key}')" title="${key} の予定・タスクを見る"><span>${d.getDate()}</span><span class="mini-dots">${dots}</span></button>`);**

&#x20; **}**

&#x20; **return `<section class="card mini-cal-card">**

&#x20;   **<div class="mini-cal-head">**

&#x20;     **<h3 class="mini-cal-title">${base.getFullYear()}年${base.getMonth()+1}月</h3>**

&#x20;     **<div class="actions" style="gap:4px">**

&#x20;       **<button type="button" class="secondary mini-cal-btn" onclick="shiftMiniCal(-1)">‹</button>**

&#x20;       **<button type="button" class="secondary mini-cal-btn" onclick="miniCalCursor=new Date();miniCalCursor.setDate(1);render()">今月</button>**

&#x20;       **<button type="button" class="secondary mini-cal-btn" onclick="shiftMiniCal(1)">›</button>**

&#x20;     **</div>**

&#x20;   **</div>**

&#x20;   **<div class="mini-cal-grid">${dows}${cells.join('')}</div>**

&#x20;   **<div class="mini-cal-foot">**

&#x20;     **<span class="muted">● 期限 <span style="color:#2d8a5b">●</span> 予定（日付クリックで確認）</span>**

&#x20;     **<button type="button" class="ghost" style="padding:2px 6px;font-size:11px" onclick="show('calendar')">詳細表示 ›</button>**

&#x20;   **</div>**

&#x20; **</section>`;**

**}**



**function cloudBannerHtml(){**

&#x20; **if(sbClient\&\&currentUser){**

&#x20;   **return `<div class="focusbox" style="margin-top:0;margin-bottom:16px"><div class="row"><div><b>クラウド同期 有効</b><div class="small muted">ログイン中：${esc(currentUser.email||'')} ・ 最新状態が自動保存されます</div></div><button type="button" class="secondary" onclick="syncFromCloud()">今すぐ最新を取得</button></div></div>`;**

&#x20; **}**

&#x20; **return `<div class="focusbox" style="margin-top:0;margin-bottom:16px"><div class="row"><div><b>現在はブラウザ内保存モードです</b><div class="small muted">ログインしてクラウド保存したい場合は、「設定・バックアップ」からSupabaseを設定できます。</div></div><button type="button" class="secondary" onclick="show('settings')">同期・ログインを設定</button></div></div>`;**

**}**



**function home(){**

**const hb=settings.homeBlocks||defaultHomeBlocks();**

**let open=db.tasks.filter(t=>t.status!=='done'\&\&t.status!=='inbox');**

**let overdue=open.filter(t=>t.due\&\&t.due<today()).sort((a,b)=>a.due.localeCompare(b.due));**

**let weekEnd=addDays(today(),6);**

**let upcoming=open.filter(t=>t.due\&\&t.due>=today()\&\&t.due<=weekEnd).sort((a,b)=>a.due.localeCompare(b.due));**

**let noDue=open.filter(t=>!t.due);**

**let waiting=open.filter(t=>t.status==='wait');**

**let weekCount=overdue.length+upcoming.length;**

**let grouped={};**

**\[...overdue,...upcoming].forEach(t=>{let k=t.due; (grouped\[k] ||= \[]).push(t)});**

**let agenda=Object.keys(grouped).sort().map(d=>`<div class="item"><div class="row"><b>${d<today()?'期限超過：':' '}${weekdayLabel(d)}</b><span class="tag ${d<today()?'high':''}">${grouped\[d].length}件</span></div>${grouped\[d].map(t=>`<div class="row" style="padding:8px 0 2px 8px"><div style="min-width:0"><div class="itemtitle">${esc(t.title)}</div><div class="small muted">${esc(projectName(t.project))} ・ ${statusName(t.status)}</div>${t.detail?`<div class="nextstep">次の一歩：${esc(t.detail)}</div>`:''}</div><button class="ghost" onclick="editTask('${t.id}')">編集</button></div>`).join('')}</div>`).join('');**



**const customizerPanel=homeCustomizerOpen?`<section class="card" style="border-color:var(--accent)">**

&#x20; **<div class="row">**

&#x20;   **<div><h3 class="sectiontitle" style="margin-bottom:2px">ホームに表示するブロック</h3><div class="small muted">その日の気分や使い方に合わせて、必要なものだけ残せます。</div></div>**

&#x20;   **<div class="actions"><button type="button" class="ghost" onclick="resetHomeBlocks()">すべて表示に戻す</button><button type="button" class="secondary" onclick="homeCustomizerOpen=false;render()">閉じる</button></div>**

&#x20; **</div>**

&#x20; **${homeBlocksToggleHtml()}**

**</section>`:'';**



**const statsHtml=hb.stats!==false?`<div class="grid"><div class="card"><div class="muted small">未完了のタスク</div><div class="stat">${open.length}</div></div><div class="card"><div class="muted small">直近7日間の期限</div><div class="stat">${weekCount}</div></div><div class="card"><div class="muted small">返答待ち</div><div class="stat">${waiting.length}</div></div></div>`:'';**



**const upcomingCard=hb.upcoming!==false?`<section class="card"><div class="row"><h3 class="sectiontitle">直近7日間のタスク</h3><span class="pill">${weekdayLabel(today())}〜${weekdayLabel(weekEnd)}</span></div><div class="muted small">期限が近い順に表示しています。期限超過もここで確認できます。</div>**

**${agenda||'<div class="empty">直近7日間に期限があるタスクはありません。</div>'}**

**<div class="actions" style="margin-top:12px"><button class="secondary" onclick="openTask()">＋ タスクを追加</button><button class="ghost" onclick="show('tasks')">すべてのタスクを見る</button></div></section>`:'';**



**const noDueCard=hb.noDue!==false?`<section class="card"><h3 class="sectiontitle">期限未設定のタスク</h3><div class="muted small">期限が決まっていない仕事も、ここで見失わないように。</div>**

**${noDue.length?noDue.slice(0,7).map(t=>`<div class="item"><div class="row"><div style="min-width:0"><b>${esc(t.title)}</b><div class="small muted">${esc(projectName(t.project))} ・ ${statusName(t.status)}</div></div><button class="ghost" onclick="editTask('${t.id}')">編集</button></div></div>`).join(''):'<div class="empty">期限未設定のタスクはありません。</div>'}**

**${noDue.length>7?`<div class="small muted">ほか ${noDue.length-7}件</div>`:''}</section>`:'';**



**const rightCol=(hb.miniCal!==false||hb.noDue!==false)?`<div>${hb.miniCal!==false?miniCalendarCard():''}${noDueCard}</div>`:'';**

**const midRow=(upcomingCard||rightCol)?`<div class="two ${(!upcomingCard||!rightCol)?'single':''}">${upcomingCard}${rightCol}</div>`:'';**



**const notesCard=hb.notes!==false?`<section class="card"><h3 class="sectiontitle">最近のメモ</h3>${db.notes.slice().sort((a,b)=>b.created.localeCompare(a.created)).slice(0,4).map(n=>`<div class="item"><b>${esc(n.title)}</b><div class="small muted">${esc(n.category)} ・ ${dateLabel(n.created)}</div></div>`).join('')||'<div class="empty">メモはまだありません。</div>'}<button class="ghost" onclick="show('notes')">メモを見る</button></section>`:'';**

**const waitingCard=hb.waiting!==false?`<section class="card"><h3 class="sectiontitle">返答待ち</h3>${waiting.length?waiting.slice(0,5).map(t=>`<div class="item"><b>${esc(t.title)}</b><div class="small muted">${esc(projectName(t.project))}</div></div>`).join(''):'<div class="empty">返答待ちのタスクはありません。</div>'}<button class="ghost" onclick="show('tasks');filter='wait';render()">返答待ちを確認</button></section>`:'';**

**const bottomRow=(notesCard||waitingCard)?`<div class="two ${(!notesCard||!waitingCard)?'single':''}">${notesCard}${waitingCard}</div>`:'';**



**const quickCard=hb.quick!==false?`<div class="card"><h3 class="sectiontitle">まずはここから</h3><div class="actions"><button onclick="openQuick()">思いついたことを入力</button><button class="secondary" onclick="openNote()">メモを残す</button><button class="secondary" onclick="openProject()">プロジェクトを作る</button></div></div>`:'';**



**const anyVisible=HOME\_BLOCK\_DEFS.some(b=>hb\[b.key]!==false);**

**const emptyHome=!anyVisible?`<div class="card empty">現在、ホーム画面のブロックはすべて非表示になっています。<div style="margin-top:12px"><button class="secondary" onclick="homeCustomizerOpen=true;render()">表示項目を選ぶ</button></div></div>`:'';**



**$('#app').innerHTML=head('ホーム','今日だけでなく、これからの予定も先回りして確認。',`<button class="secondary" onclick="homeCustomizerOpen=!homeCustomizerOpen;render()">⚙ 表示項目</button>`)+cloudBannerHtml()+customizerPanel+statsHtml+midRow+bottomRow+quickCard+emptyHome;**

**}**



**function inbox(){let items=db.tasks.filter(t=>t.status==='inbox');$('#app').innerHTML=head('とりあえず入れる','分類や優先順位は後回し。思いついたことを置いておく場所です。',`<button onclick="openQuick()">＋ すぐ入力</button>`)+`<div class="card"><div class="muted small">ここに入れた内容は、あとからタスクとして整理できます。</div>${items.length?items.map(t=>`<div class="item"><div class="row"><b>${esc(t.title)}</b><div class="actions"><button class="secondary" onclick="organizeInbox('${t.id}')">タスクとして整理</button><button class="ghost" onclick="deleteTask('${t.id}')">削除</button></div></div></div>`).join(''):'<div class="empty">受け皿は空です。気になったことを気軽に追加してください。</div>'}</div>`}**

**function tasks(){let arr=db.tasks.filter(t=>t.status!=='done'\&\&t.status!=='inbox');if(filter!=='all')arr=arr.filter(t=>t.status===filter);if(searchTerm)arr=arr.filter(t=>(t.title+' '+(t.detail||'')).toLowerCase().includes(searchTerm.toLowerCase()));arr.sort((a,b)=>(a.due||'9999').localeCompare(b.due||'9999'));**

**$('#app').innerHTML=head('タスク','自分が動くこと、返答を待つことを分けて管理。',`<button onclick="openTask()">＋ タスク追加</button>`)+`<div class="card"><div class="filters"><input class="search" placeholder="タスクを検索" value="${esc(searchTerm)}" oninput="searchTerm=this.value;tasks()"><select onchange="filter=this.value;tasks()"><option value="all" ${filter==='all'?'selected':''}>すべて</option><option value="todo" ${filter==='todo'?'selected':''}>未着手</option><option value="doing" ${filter==='doing'?'selected':''}>進行中</option><option value="wait" ${filter==='wait'?'selected':''}>返答待ち</option></select></div>${arr.length?arr.map(t=>taskLine(t)).join(''):'<div class="empty">該当するタスクはありません。</div>'}</div>`}**

**function notes(){let arr=db.notes.slice().sort((a,b)=>b.created.localeCompare(a.created));if(searchTerm)arr=arr.filter(n=>(n.title+' '+n.body).toLowerCase().includes(searchTerm.toLowerCase()));$('#app').innerHTML=head('メモ・記録','会議、店舗訪問、アイデア、備忘録を一か所に。',`<button onclick="openNote()">＋ メモ追加</button>`)+`<div class="card"><div class="filters"><input class="search" placeholder="メモを検索" value="${esc(searchTerm)}" oninput="searchTerm=this.value;notes()"></div>${arr.length?arr.map(n=>`<div class="item"><div class="row"><div><b>${esc(n.title)}</b><div class="small muted">${esc(n.category)} ・ ${esc(projectName(n.project))} ・ ${dateLabel(n.created)}</div></div><div class="actions"><button class="ghost" onclick="noteToTask('${n.id}')">タスク化</button><button class="ghost" onclick="editNote('${n.id}')">編集</button><button class="ghost" onclick="deleteNote('${n.id}')">削除</button></div></div><div style="white-space:pre-wrap;margin-top:8px">${esc(n.body)}</div></div>`).join(''):'<div class="empty">メモはまだありません。</div>'}</div>`}**

**function projects(){ $('#app').innerHTML=head('プロジェクト','関連するタスクや記録をまとめる単位です。',`<button onclick="openProject()">＋ プロジェクト追加</button>`)+`<div class="grid">${db.projects.map(p=>{let count=db.tasks.filter(t=>t.project===p.id\&\&t.status!=='done').length;return `<div class="card"><div class="row"><b>${esc(p.name)}</b><span class="tag">${esc(p.category)}</span></div><p class="muted">${esc(p.detail||'説明はありません')}</p><div class="row"><span class="small muted">未完了タスク</span><b>${count}件</b></div><div class="actions" style="margin-top:12px"><button class="ghost" onclick="editProject('${p.id}')">編集</button><button class="ghost" onclick="deleteProject('${p.id}')">削除</button></div></div>`}).join('')||'<div class="card empty">プロジェクトはまだありません。</div>'}</div>`}**

**function done(){let arr=db.tasks.filter(t=>t.status==='done').sort((a,b)=>(b.completedAt||'').localeCompare(a.completedAt||''));$('#app').innerHTML=head('完了したこと','終わった仕事を振り返る場所です。')+`<div class="card">${arr.length?arr.map(t=>`<div class="item"><div class="row"><div><b>${esc(t.title)}</b><div class="small muted">${esc(projectName(t.project))} ・ 完了 ${dateLabel(t.completedAt)}</div></div><button class="ghost" onclick="restoreTask('${t.id}')">未完了に戻す</button></div></div>`).join(''):'<div class="empty">完了したタスクはまだありません。</div>'}</div>`}**

**function openModal(content){$('#modal').innerHTML=content;$('#modalbg').style.display='flex'}**

**function closeModal(){$('#modalbg').style.display='none'}**

**function projectOptions(sel=''){return `<option value="">未分類</option>`+db.projects.map(p=>`<option value="${p.id}" ${sel===p.id?'selected':''}>${esc(p.name)}</option>`).join('')}**

**function openQuick(){openModal(`<h2>とりあえず入力</h2><div class="muted small">あとで整理できるので、今は短い言葉だけでも大丈夫です。</div><form onsubmit="saveQuick(event)"><div class="field"><label>気になっていること・頼まれたこと</label><input name="title" required autofocus placeholder="例：千曲店の状況を確認する"></div><div class="actions"><button>受け皿に入れる</button><button type="button" class="secondary" onclick="closeModal()">閉じる</button></div></form>`)}**

**function saveQuick(e){e.preventDefault();let f=new FormData(e.target);db.tasks.unshift({id:crypto.randomUUID(),title:f.get('title'),status:'inbox',priority:'中',created:today()});if(save()){closeModal();show('inbox')}}**

**function openTaskWithDue(dueDate){openTask('',dueDate)}**

**function openTask(id,defaultDue=''){let t=db.tasks.find(x=>x.id===id)||{due:defaultDue};openModal(`<h2>${id?(t.status==='inbox'?'受け皿からタスクに整理':'タスクを編集'):'タスクを追加'}</h2><form onsubmit="saveTask(event,'${id||''}')"><div class="field"><label>タスク名</label><input name="title" required value="${esc(t.title||'')}" placeholder="例：上席向け資料の構成を考える"></div><div class="field"><label>状態</label><select name="status"><option value="todo" ${(t.status==='todo'||t.status==='inbox')?'selected':''}>未着手</option><option value="doing" ${t.status==='doing'?'selected':''}>進行中</option><option value="wait" ${t.status==='wait'?'selected':''}>返答待ち</option><option value="inbox" ${t.status==='inbox'?'selected':''}>あとで整理する</option></select></div><div class="grid"><div class="field"><label>優先度</label><select name="priority"><option ${t.priority==='高'?'selected':''}>高</option><option ${!t.priority||t.priority==='中'?'selected':''}>中</option><option ${t.priority==='低'?'selected':''}>低</option></select></div><div class="field"><label>期限</label><input type="date" name="due" value="${t.due||''}"></div></div><div class="field"><label>関連プロジェクト</label><select name="project">${projectOptions(t.project)}</select></div><div class="field"><label>補足・次の一歩</label><textarea name="detail" placeholder="最初に何をするか、メモしておくと取りかかりやすくなります。">${esc(t.detail||'')}</textarea></div><div class="actions"><button>保存する</button><button type="button" class="secondary" onclick="closeModal()">キャンセル</button></div></form>`)}**

**function saveTask(e,id){e.preventDefault();let f=new FormData(e.target),old=db.tasks.find(t=>t.id===id);let t={...(old||{id:crypto.randomUUID(),created:today()}),title:f.get('title'),status:f.get('status'),priority:f.get('priority'),due:f.get('due'),project:f.get('project'),detail:f.get('detail')};if(t.status==='done'\&\&!t.completedAt)t.completedAt=today();if(t.status!=='done')delete t.completedAt;if(old)db.tasks=db.tasks.map(x=>x.id===id?t:x);else db.tasks.unshift(t);if(save()){closeModal();render()}}**

**function organizeInbox(id){openTask(id)}**

**function editTask(id){openTask(id)}**

**function toggleDone(id){let t=db.tasks.find(t=>t.id===id);if(!t)return;t.status=t.status==='done'?'todo':'done';t.completedAt=t.status==='done'?today():'';db.focus=db.focus.filter(x=>x!==id);save();render()}**

**function restoreTask(id){toggleDone(id)}**

**function deleteTask(id){if(confirm('このタスクを削除しますか？')){db.tasks=db.tasks.filter(t=>t.id!==id);db.focus=db.focus.filter(x=>x!==id);save();render()}}**

**function openNote(id){let n=db.notes.find(x=>x.id===id)||{};openModal(`<h2>${id?'メモを編集':'メモを追加'}</h2><form onsubmit="saveNote(event,'${id||''}')"><div class="field"><label>タイトル</label><input name="title" required value="${esc(n.title||'')}" placeholder="例：千曲店訪問メモ"></div><div class="grid"><div class="field"><label>種類</label><select name="category">${\['会議・打ち合わせ','店舗訪問','アイデア','備忘録','相談記録','その他'].map(x=>`<option ${n.category===x?'selected':''}>${x}</option>`).join('')}</select></div><div class="field"><label>プロジェクト</label><select name="project">${projectOptions(n.project)}</select></div></div><div class="field"><label>内容</label><textarea name="body" placeholder="箇条書きでも大丈夫です。">${esc(n.body||'')}</textarea></div><div class="actions"><button>保存する</button><button type="button" class="secondary" onclick="closeModal()">キャンセル</button></div></form>`)}**

**function saveNote(e,id){e.preventDefault();let f=new FormData(e.target),old=db.notes.find(n=>n.id===id);let n={...(old||{id:crypto.randomUUID(),created:today()}),title:f.get('title'),category:f.get('category'),project:f.get('project'),body:f.get('body')};if(old)db.notes=db.notes.map(x=>x.id===id?n:x);else db.notes.unshift(n);if(save()){closeModal();render()}}**

**function editNote(id){openNote(id)}**

**function deleteNote(id){if(confirm('このメモを削除しますか？')){db.notes=db.notes.filter(n=>n.id!==id);save();render()}}**

**function noteToTask(id){let n=db.notes.find(n=>n.id===id);if(!n)return;openModal(`<h2>メモからタスクを作成</h2><form onsubmit="createFromNote(event,'${id}')"><div class="field"><label>タスク名</label><input name="title" required value="${esc(n.title)}"></div><div class="field"><label>次に行うこと・補足</label><textarea name="detail">${esc(n.body)}</textarea></div><div class="actions"><button>タスクを作成</button><button type="button" class="secondary" onclick="closeModal()">キャンセル</button></div></form>`)}**

**function createFromNote(e,id){e.preventDefault();let n=db.notes.find(n=>n.id===id),f=new FormData(e.target);db.tasks.unshift({id:crypto.randomUUID(),title:f.get('title'),detail:f.get('detail'),status:'todo',priority:'中',project:n?.project||'',created:today()});if(save()){closeModal();show('tasks')}}**

**function openProject(id){let p=db.projects.find(x=>x.id===id)||{};openModal(`<h2>${id?'プロジェクトを編集':'プロジェクトを追加'}</h2><form onsubmit="saveProject(event,'${id||''}')"><div class="field"><label>名前</label><input name="name" required value="${esc(p.name||'')}" placeholder="例：合の会・店舗支援"></div><div class="field"><label>分類</label><select name="category">${\['合の会','人事','店舗','その他'].map(x=>`<option ${p.category===x?'selected':''}>${x}</option>`).join('')}</select></div><div class="field"><label>概要</label><textarea name="detail">${esc(p.detail||'')}</textarea></div><div class="actions"><button>保存する</button><button type="button" class="secondary" onclick="closeModal()">キャンセル</button></div></form>`)}**

**function saveProject(e,id){e.preventDefault();let f=new FormData(e.target),old=db.projects.find(p=>p.id===id),p={...(old||{id:crypto.randomUUID()}),name:f.get('name'),category:f.get('category'),detail:f.get('detail')};if(old)db.projects=db.projects.map(x=>x.id===id?p:x);else db.projects.push(p);if(save()){closeModal();render()}}**

**function editProject(id){openProject(id)}**

**function deleteProject(id){if(db.tasks.some(t=>t.project===id)||db.notes.some(n=>n.project===id)){alert('このプロジェクトに紐づくタスク・メモがあります。先に関連付けを変更してください。');return}if(confirm('プロジェクトを削除しますか？')){db.projects=db.projects.filter(p=>p.id!==id);save();render()}}**



**function saveCloudConfigForm(e){**

&#x20; **e.preventDefault();**

&#x20; **const f=new FormData(e.target);**

&#x20; **cloudCfg={url:String(f.get('url')||'').trim(),anonKey:String(f.get('anonKey')||'').trim()};**

&#x20; **localStorage.setItem(CLOUD\_CFG\_KEY,JSON.stringify(cloudCfg));**

&#x20; **initSupabaseClient();**

&#x20; **authMessage=sbClient?'接続情報を保存しました。メールアドレスとパスワードでログインまたは新規登録してください。':'URLとAPIキーの両方を入力してください。';**

&#x20; **render();**

**}**

**function clearCloudConfig(){**

&#x20; **if(!confirm('クラウド接続設定を削除しますか？（ブラウザ内のデータは残ります）'))return;**

&#x20; **cloudCfg=defaultCloudCfg();**

&#x20; **localStorage.removeItem(CLOUD\_CFG\_KEY);**

&#x20; **sbClient=null;currentUser=null;authMessage='';**

&#x20; **updateSyncButton();**

&#x20; **render();**

**}**

**async function handleAuthSubmit(e){**

&#x20; **e.preventDefault();**

&#x20; **if(!sbClient){authMessage='先に上の「クラウド接続設定」でURLとAPIキーを保存してください。';render();return;}**

&#x20; **const f=new FormData(e.target);**

&#x20; **const email=String(f.get('email')||'').trim();**

&#x20; **const password=String(f.get('password')||'');**

&#x20; **if(!email||!password){authMessage='メールアドレスとパスワードを入力してください。';render();return;}**

&#x20; **authMessage='処理中...';render();**

&#x20; **try{**

&#x20;   **if(authMode==='signup'){**

&#x20;     **const {data,error}=await sbClient.auth.signUp({email,password});**

&#x20;     **if(error)throw error;**

&#x20;     **if(data.session){**

&#x20;       **currentUser=data.session.user;**

&#x20;       **authMessage='登録してログインしました！';**

&#x20;       **await syncFromCloud();**

&#x20;     **}else{**

&#x20;       **authMessage='確認メールを送信しました。メール内のリンクを開いたあと、ログインしてください。';**

&#x20;       **render();**

&#x20;     **}**

&#x20;   **}else{**

&#x20;     **const {data,error}=await sbClient.auth.signInWithPassword({email,password});**

&#x20;     **if(error)throw error;**

&#x20;     **currentUser=data.user;**

&#x20;     **authMessage='';**

&#x20;     **await syncFromCloud();**

&#x20;   **}**

&#x20; **}catch(err){**

&#x20;   **authMessage='ログインに失敗しました：'+(err\&\&err.message?err.message:'入力内容を確認してください。');**

&#x20;   **render();**

&#x20; **}**

**}**

**async function handleSignOut(){**

&#x20; **if(!sbClient)return;**

&#x20; **await sbClient.auth.signOut();**

&#x20; **currentUser=null;authMessage='ログアウトしました。';**

&#x20; **updateSyncButton();**

&#x20; **render();**

**}**



**function cloudSyncCardHtml(){**

&#x20; **const loggedIn=!!(sbClient\&\&currentUser);**

&#x20; **return `<section class="card"><h3 class="sectiontitle">クラウド同期・ログイン（Supabase）</h3>**

&#x20; **<p class="muted small">ログインして最新状態を保つための設定です。</p>**

&#x20; **${loggedIn?`**

&#x20;   **<div class="focusbox"><b>ログイン中</b><div class="small">${esc(currentUser.email||'')}</div></div>**

&#x20;   **<div class="actions"><button type="button" onclick="syncFromCloud()">↻ 今すぐ同期</button><button type="button" class="secondary" onclick="handleSignOut()">ログアウト</button><button type="button" class="ghost" onclick="clearCloudConfig()">接続設定を消去</button></div>**

&#x20; **`:`**

&#x20;   **<form onsubmit="saveCloudConfigForm(event)">**

&#x20;     **<div class="field"><label>Supabase Project URL</label><input name="url" required value="${esc(cloudCfg.url)}" placeholder="https://xxxxxxxxxxxx.supabase.co"></div>**

&#x20;     **<div class="field"><label>Publishable / anon public key</label><input name="anonKey" required value="${esc(cloudCfg.anonKey)}" placeholder="sb\_publishable\_... または eyJ..."></div>**

&#x20;     **<div class="actions"><button type="submit" class="secondary">接続設定を保存</button>${cloudCfg.url||cloudCfg.anonKey?`<button type="button" class="ghost" onclick="clearCloudConfig()">消去</button>`:''}</div>**

&#x20;   **</form>**

&#x20;   **<hr style="border:0;border-top:1px solid var(--line);margin:16px 0">**

&#x20;   **<div class="row" style="margin-bottom:8px"><b>${authMode==='login'?'ログイン':'新規アカウント作成'}</b><div class="actions"><button type="button" class="ghost" onclick="authMode='login';authMessage='';render()">ログイン</button><button type="button" class="ghost" onclick="authMode='signup';authMessage='';render()">新規登録</button></div></div>**

&#x20;   **<form onsubmit="handleAuthSubmit(event)">**

&#x20;     **<div class="field"><label>メールアドレス</label><input type="email" name="email" required placeholder="name@example.com"></div>**

&#x20;     **<div class="field"><label>パスワード（6文字以上）</label><input type="password" name="password" required minlength="6" placeholder="••••••••"></div>**

&#x20;     **<div class="actions"><button type="submit">${authMode==='login'?'ログインして同期':'アカウントを作成'}</button></div>**

&#x20;   **</form>**

&#x20;   **${authMessage?`<div class="focusbox"><div class="small">${esc(authMessage)}</div></div>`:''}**

&#x20; **`}</section>`;**

**}**



**function accountPage(){**

&#x20; **$('#app').innerHTML=head('アカウント・同期','クラウド同期の状態を確認できます。')+cloudSyncCardHtml();**

**}**



**function applySettings(){**

&#x20;**const natural=settings.theme==='natural',dark=settings.theme==='dark';**

&#x20;**document.body.classList.toggle('theme-dark',dark);**

&#x20;**document.body.classList.toggle('high-contrast',settings.contrast==='high');**

&#x20;**document.body.classList.toggle('density-compact',settings.density==='compact');**

&#x20;**document.body.classList.toggle('density-roomy',settings.density==='roomy');**

&#x20;**const root=document.documentElement;**

&#x20;**const palettes=natural?\['#f4f1e9','#fffdf8','#3f4039','#77766c','#e5e0d5']:dark?\['#18212b','#222e3a','#e7edf4','#aab7c5','#394858']:\['#f5f7fa','#fff','#263445','#718096','#e5eaf0'];**

&#x20;**\['--bg','--panel','--ink','--muted','--line'].forEach((v,i)=>root.style.setProperty(v,palettes\[i]));**

&#x20;**root.style.setProperty('--accent',settings.accent||'#426b9a');**

&#x20;**root.style.setProperty('--accent-soft',(settings.accent||'#426b9a')+'22');**

&#x20;**root.style.setProperty('--font-scale',settings.textSize==='small'?'0.92':settings.textSize==='large'?'1.12':'1');**

**}**

**function saveSettings(){save();applySettings();render()}**

**function backupStatusText(){**

&#x20;**if(!settings.lastBackupAt)return 'まだバックアップを書き出していません。大切なデータが増えたら保存しておくと安心です。';**

&#x20;**const last=new Date(settings.lastBackupAt);**

&#x20;**if(isNaN(last.getTime()))return 'バックアップ履歴を確認できませんでした。';**

&#x20;**const diffDays=Math.floor((Date.now()-last.getTime())/(1000\*60\*60\*24));**

&#x20;**const dateStr=last.toLocaleDateString('ja-JP',{year:'numeric',month:'numeric',day:'numeric'});**

&#x20;**if(diffDays>=7)return `前回のバックアップ：${dateStr}（${diffDays}日前）。そろそろ新しいバックアップを残しておくと安心です。`;**

&#x20;**return `前回のバックアップ：${dateStr}（${diffDays===0?'今日':diffDays+'日前'}）`;**

**}**

**function settingsPage(){**

&#x20;**const colors=\['#426b9a','#23856d','#8b6bb1','#c47a35','#c15d70','#3b8795','#596579'];**

&#x20;**$('#app').innerHTML=head('設定・バックアップ','WorkNestを自分の使いやすい形に整えます。')+**

&#x20;**`<div class="two"><section class="card"><h3 class="sectiontitle">デザインをカスタマイズ</h3>**

&#x20;**<div class="field"><label>画面テーマ</label><select onchange="settings.theme=this.value;saveSettings()"><option value="light" ${settings.theme==='light'?'selected':''}>ライト</option><option value="dark" ${settings.theme==='dark'?'selected':''}>ダーク</option><option value="natural" ${settings.theme==='natural'?'selected':''}>ナチュラル</option></select></div>**

&#x20;**<div class="field"><label>アクセントカラー</label><div class="color-options">${colors.map(c=>`<button type="button" class="color-dot ${settings.accent===c?'selected':''}" style="background:${c}" onclick="settings.accent='${c}';saveSettings()"></button>`).join('')}</div></div>**

&#x20;**<div class="field"><label>文字サイズ</label><select onchange="settings.textSize=this.value;saveSettings()"><option value="small" ${settings.textSize==='small'?'selected':''}>小さめ</option><option value="normal" ${settings.textSize==='normal'?'selected':''}>標準</option><option value="large" ${settings.textSize==='large'?'selected':''}>大きめ</option></select></div>**

&#x20;**<div class="field"><label>コントラスト</label><select onchange="settings.contrast=this.value;saveSettings()"><option value="normal" ${settings.contrast==='normal'?'selected':''}>標準</option><option value="high" ${settings.contrast==='high'?'selected':''}>高コントラスト</option></select></div>**

&#x20;**<div class="field"><label>表示密度</label><select onchange="settings.density=this.value;saveSettings()"><option value="compact" ${settings.density==='compact'?'selected':''}>コンパクト</option><option value="normal" ${settings.density==='normal'?'selected':''}>標準</option><option value="roomy" ${settings.density==='roomy'?'selected':''}>ゆったり</option></select></div>**

&#x20;**<hr style="border:0;border-top:1px solid var(--line);margin:16px 0">**

&#x20;**<div class="row"><h3 class="sectiontitle" style="margin:0">ホーム画面の表示項目</h3><button type="button" class="ghost" onclick="resetHomeBlocks()">すべて表示</button></div>**

&#x20;**<div class="small muted">チェックを外したブロックはホーム画面から隠せます。</div>**

&#x20;**${homeBlocksToggleHtml()}**

&#x20;**</section><div>${cloudSyncCardHtml()}<section class="card"><h3 class="sectiontitle">バックアップ・復元</h3><p class="muted small">タスク・メモ・プロジェクト・予定・相談履歴をJSONファイルに保存します。</p>**

&#x20;**<div class="focusbox" style="margin-bottom:12px"><div class="small">${esc(backupStatusText())}</div></div>**

&#x20;**<div class="actions"><button onclick="exportBackup()">バックアップを書き出す</button><button class="secondary" onclick="document.getElementById('restoreFile').click()">バックアップから復元</button><input id="restoreFile" type="file" accept=".json,application/json" style="display:none" onchange="importBackup(event)"></div>**

&#x20;**<p class="footerhint">復元すると現在のデータはバックアップ内の内容に置き換わります。先に現在のデータも保存してください。</p>**

&#x20;**<div class="focusbox"><b>データの保存先について</b><div class="small">クラウド連携時はSupabaseとブラウザの両方に保存されます。秘密情報や他人の個人情報は入力しないでください。</div></div></section></div></div>`;**

**}**

**function exportBackup(){**

&#x20;**const exportedAt=new Date().toISOString();**

&#x20;**settings.lastBackupAt=exportedAt;**

&#x20;**save();**

&#x20;**const payload={format:'WorkNest backup',version:'0.8.0',exportedAt,data:db,settings};**

&#x20;**const blob=new Blob(\[JSON.stringify(payload,null,2)],{type:'application/json'}),url=URL.createObjectURL(blob),a=document.createElement('a');**

&#x20;**a.href=url;a.download=`WorkNest\_backup\_${today()}.json`;a.click();URL.revokeObjectURL(url);**

&#x20;**if(page==='settings')render();**

**}**

**function importBackup(e){**

&#x20;**const file=e.target.files\&\&e.target.files\[0];if(!file)return;**

&#x20;**const reader=new FileReader();reader.onload=()=>{try{**

&#x20; **const payload=JSON.parse(reader.result),incoming=payload.data||payload;**

&#x20; **if(!incoming||!Array.isArray(incoming.tasks)||!Array.isArray(incoming.notes)||!Array.isArray(incoming.projects))throw 0;**

&#x20; **if(!confirm('現在のデータをバックアップ内容で置き換えます。よろしいですか？'))return;**

&#x20; **db={...defaultDb(),...incoming};**

&#x20; **if(payload.settings){**

&#x20;   **settings={...defaultSettings(),...payload.settings};**

&#x20;   **settings.homeBlocks={...defaultHomeBlocks(),...(settings.homeBlocks||{})};**

&#x20; **}**

&#x20; **if(save()){applySettings();alert('復元しました。');show('home')}**

&#x20;**}catch(err){alert('バックアップを読み込めませんでした。ファイル形式を確認してください。');}};**

&#x20;**reader.readAsText(file);e.target.value='';**

**}**

**function shiftCalendar(n){**

&#x20;**if(calendarMode==='month')calendarCursor.setMonth(calendarCursor.getMonth()+n);**

&#x20;**else if(calendarMode==='week')calendarCursor.setDate(calendarCursor.getDate()+7\*n);**

&#x20;**else calendarCursor.setDate(calendarCursor.getDate()+n);**

&#x20;**render();**

**}**

**function calendarItems(date){**

&#x20;**return \[...db.tasks.filter(t=>t.due===date\&\&t.status!=='done').map(t=>({kind:'task',id:t.id,title:t.title,status:t.status})),**

&#x20;**...db.events.filter(e=>e.date===date).map(e=>({kind:'event',id:e.id,title:e.title}))];**

**}**

**function calendarEntry(item,date){**

&#x20;**return `<button class="calendar-entry ${item.kind==='event'?'event':''} ${item.kind==='task'\&\&date<today()?'overdue':''}" title="${esc(item.title)}" onclick="${item.kind==='task'?`editTask('${item.id}')`:`editEvent('${item.id}')`}">${item.kind==='event'?'●':'◆'} ${esc(item.title)}</button>`;**

**}**

**function calendar(){**

&#x20;**const base=new Date(calendarCursor),days=\[];let label='';**

&#x20;**if(calendarMode==='month'){**

&#x20; **const first=new Date(base.getFullYear(),base.getMonth(),1),start=new Date(first);start.setDate(first.getDate()-first.getDay());**

&#x20; **for(let i=0;i<42;i++){let d=new Date(start);d.setDate(start.getDate()+i);days.push(d)}**

&#x20; **label=`${base.getFullYear()}年${base.getMonth()+1}月`;**

&#x20;**}else if(calendarMode==='week'){**

&#x20; **const start=new Date(base);start.setDate(base.getDate()-base.getDay());**

&#x20; **for(let i=0;i<7;i++){let d=new Date(start);d.setDate(start.getDate()+i);days.push(d)}**

&#x20; **label=`${ymd(days\[0])} 〜 ${ymd(days\[6])}`;**

&#x20;**}else{days.push(base);label=base.toLocaleDateString('ja-JP',{year:'numeric',month:'long',day:'numeric',weekday:'long'})}**

&#x20;**const heads=\['日','月','火','水','木','金','土'].map(x=>`<div class="calendar-weekday">${x}</div>`).join('');**

&#x20;**const cells=days.map(d=>{const key=ymd(d),items=calendarItems(key);return `<div class="calendar-cell ${d.getMonth()!==base.getMonth()\&\&calendarMode==='month'?'outside':''} ${key===today()?'today':''}"><div class="row"><span class="calendar-day">${d.getDate()}日</span><button class="ghost" style="font-size:11px;padding:1px 4px" onclick="openEvent('${key}')">＋</button></div>${items.slice(0,4).map(x=>calendarEntry(x,key)).join('')}${items.length>4?`<div class="small muted">ほか${items.length-4}件</div>`:''}</div>`}).join('');**

&#x20;**$('#app').innerHTML=head('カレンダー','タスクの期限と予定を日付ごとに確認できます。',`<button onclick="openEvent('${today()}')">＋ 予定を追加</button>`)+**

&#x20;**`<div class="card"><div class="calendar-toolbar"><button class="secondary" onclick="shiftCalendar(-1)">‹</button><button class="secondary" onclick="calendarCursor=new Date();calendarCursor.setDate(1);render()">今日</button><button class="secondary" onclick="shiftCalendar(1)">›</button><b>${label}</b><span style="flex:1"></span><select style="width:auto" onchange="calendarMode=this.value;render()"><option value="month" ${calendarMode==='month'?'selected':''}>月表示</option><option value="week" ${calendarMode==='week'?'selected':''}>週表示</option><option value="day" ${calendarMode==='day'?'selected':''}>日表示</option></select></div>**

&#x20;**<div class="calendar-grid" style="${calendarMode==='day'?'grid-template-columns:1fr;':''}">${calendarMode==='day'?'':heads}${cells}</div><div class="footerhint">◆ タスク（期限） ● 予定。タスクの期限を変更するとカレンダーにも反映されます。</div></div>`;**

**}**

**function openEvent(date,id){**

&#x20;**const item=db.events.find(x=>x.id===id)||{date:date||today()};**

&#x20;**openModal(`<h2>${id?'予定を編集':'予定を追加'}</h2><form onsubmit="saveEvent(event,'${id||''}')"><div class="field"><label>予定名</label><input name="title" required value="${esc(item.title||'')}" placeholder="例：定例ミーティング"></div><div class="field"><label>日付</label><input type="date" name="date" required value="${item.date||today()}"></div><div class="field"><label>内容・メモ</label><textarea name="detail">${esc(item.detail||'')}</textarea></div><div class="actions"><button>保存する</button><button type="button" class="secondary" onclick="closeModal()">キャンセル</button>${id?`<button type="button" class="danger" onclick="deleteEvent('${id}')">削除</button>`:''}</div></form>`);**

**}**

**function editEvent(id){openEvent('',id)}**

**function saveEvent(ev,id){ev.preventDefault();const f=new FormData(ev.target),old=db.events.find(x=>x.id===id),item={...(old||{id:crypto.randomUUID()}),title:f.get('title'),date:f.get('date'),detail:f.get('detail')};if(old)db.events=db.events.map(x=>x.id===id?item:x);else db.events.push(item);if(save()){closeModal();render()}}**

**function deleteEvent(id){if(confirm('この予定を削除しますか？')){db.events=db.events.filter(x=>x.id!==id);save();closeModal();render()}}**

**function consult(){**

&#x20;**const taskChecks=db.tasks.filter(t=>t.status!=='done'\&\&t.status!=='inbox').map(t=>`<label class="checkrow item"><input type="checkbox" class="ctx-task" value="${t.id}"> <span>${esc(t.title)} <span class="small muted">(${statusName(t.status)}・${t.due?dateLabel(t.due):'期限なし'})</span></span></label>`).join('');**

&#x20;**const noteChecks=db.notes.slice().sort((a,b)=>b.created.localeCompare(a.created)).map(n=>`<label class="checkrow item"><input type="checkbox" class="ctx-note" value="${n.id}"> <span>${esc(n.title)} <span class="small muted">(${dateLabel(n.created)})</span></span></label>`).join('');**

&#x20;**$('#app').innerHTML=head('AIに相談','WorkNestの情報を参考に、AIへ相談する文章を作ります。')+**

&#x20;**`<div class="two"><section class="card"><h3 class="sectiontitle">相談したいこと</h3><div class="field"><label>相談内容</label><textarea id="consultQuestion" placeholder="例：今抱えているタスクの優先順位を一緒に整理したい"></textarea></div><h3 class="sectiontitle">参考にする情報を選ぶ</h3><p class="small muted">選んだタスク・メモの内容を相談文に含めます。個人情報や社外秘情報は選ばないでください。</p><details open><summary>タスク</summary>${taskChecks||'<div class="empty">タスクはありません。</div>'}</details><details><summary>メモ・記録</summary>${noteChecks||'<div class="empty">メモはありません。</div>'}</details><button style="margin-top:14px" onclick="buildConsultPrompt()">相談文を作成</button></section>**

&#x20;**<section class="card"><h3 class="sectiontitle">AIに渡す文章</h3><textarea id="consultOutput" style="min-height:280px" placeholder="「相談文を作成」を押すと、ここに文章が表示されます。">${esc(consultPrompt)}</textarea><div class="actions" style="margin-top:10px"><button onclick="copyConsult()">文章をコピー</button><button class="secondary" onclick="window.open('https://gemini.google.com/','\_blank','noopener')">Geminiを開く</button><button class="secondary" onclick="window.open('https://chatgpt.com/','\_blank','noopener')">ChatGPTを開く</button></div><p class="footerhint">自動送信はされません。内容を確認・編集してからAIに貼り付けてください。</p><hr><h3 class="sectiontitle">相談の回答を保存</h3><div class="field"><label>AIからの回答</label><textarea id="consultAnswer" placeholder="AIの回答を貼り付けてください。"></textarea></div><button onclick="saveConsultAnswer()">回答をメモとして保存</button></section></div>`;**

**}**

**function buildConsultPrompt(){**

&#x20;**const q=document.getElementById('consultQuestion').value,taskIds=\[...document.querySelectorAll('.ctx-task:checked')].map(x=>x.value),noteIds=\[...document.querySelectorAll('.ctx-note:checked')].map(x=>x.value);**

&#x20;**const ts=db.tasks.filter(t=>taskIds.includes(t.id)),ns=db.notes.filter(n=>noteIds.includes(n.id));**

&#x20;**const lines=\['以下の内容を踏まえて、私の相談に乗ってください。状況を整理し、必要なら優先順位や具体的な次の一歩を提案してください。','',`【相談内容】\\n${q||'相談内容は未入力です。'}`];**

&#x20;**if(ts.length)lines.push('','【選択したタスク】',...ts.map(t=>`・${t.title}（${statusName(t.status)}／優先度:${t.priority||'中'}／期限:${t.due||'未設定'}）${t.detail?'\\n補足：'+t.detail:''}`));**

&#x20;**if(ns.length)lines.push('','【選択したメモ】',...ns.map(n=>`・${n.title}（${n.category||'メモ'}／${n.created||''}）\\n${n.body||''}`));**

&#x20;**lines.push('','※個人情報・機密情報が含まれていないか確認してから利用してください。');**

&#x20;**consultPrompt=lines.join('\\n');document.getElementById('consultOutput').value=consultPrompt;**

&#x20;**db.consultations.unshift({id:crypto.randomUUID(),created:today(),question:q,taskIds,noteIds,prompt:consultPrompt});db.consultations=db.consultations.slice(0,30);save();**

**}**

**async function copyConsult(){**

&#x20;**const val=document.getElementById('consultOutput').value;if(!val){alert('先に相談文を作成してください。');return}**

&#x20;**try{await navigator.clipboard.writeText(val);alert('相談文をコピーしました。AIに貼り付けてください。')}catch(e){document.getElementById('consultOutput').select();alert('文章を選択しました。コピーしてご利用ください。')}**

**}**

**function saveConsultAnswer(){**

&#x20;**const answer=document.getElementById('consultAnswer').value.trim();if(!answer){alert('保存する回答を貼り付けてください。');return}**

&#x20;**db.notes.unshift({id:crypto.randomUUID(),title:'AI相談の回答',category:'相談記録',project:'',body:answer,created:today()});if(save()){alert('メモに保存しました。');document.getElementById('consultAnswer').value=''}**

**}**



**async function bootAuthAndSync(){**

&#x20; **initSupabaseClient();**

&#x20; **if(!sbClient)return;**

&#x20; **try{**

&#x20;   **const {data}=await sbClient.auth.getSession();**

&#x20;   **if(data\&\&data.session\&\&data.session.user){**

&#x20;     **currentUser=data.session.user;**

&#x20;     **await syncFromCloud();**

&#x20;   **}**

&#x20;   **sbClient.auth.onAuthStateChange(async(\_event,session)=>{**

&#x20;     **const nextUser=session\&\&session.user?session.user:null;**

&#x20;     **const changed=(nextUser\&\&nextUser.id)!==(currentUser\&\&currentUser.id);**

&#x20;     **currentUser=nextUser;**

&#x20;     **updateSyncButton();**

&#x20;     **if(currentUser\&\&changed){**

&#x20;       **await syncFromCloud();**

&#x20;     **}else{**

&#x20;       **render();**

&#x20;     **}**

&#x20;   **});**

&#x20; **}catch(\_){}**

**}**



**applySettings();**

**render();**

**bootAuthAndSync();**

**</script>**

**</body>**

**</html>**

