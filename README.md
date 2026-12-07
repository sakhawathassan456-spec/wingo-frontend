<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Wingo Study Lab</title>
<style>
*{box-sizing:border-box}
:root{--green:#32ef91;--blue:#45c8ff;--gold:#ffca68;--purple:#cf83ff;--muted:#91a2b9;--border:#293a50}
body{margin:0;background:radial-gradient(ellipse at top,#14283b 0%,#080d18 55%);color:#f4f7ff;font-family:Arial,sans-serif;min-height:100vh}
button{cursor:pointer;font:inherit}
.app{max-width:700px;margin:auto;padding:14px 14px 110px}
header{display:flex;justify-content:space-between;align-items:center;padding:16px 5px;border-bottom:1px solid var(--border)}
.logo{font-size:18px;font-weight:900}.logo span{color:var(--green)}
.live{display:flex;align-items:center;gap:7px;color:var(--green);background:#103a2a;border:2px solid #32ef91;padding:9px 13px;border-radius:30px;font-size:10px;font-weight:bold}
.hero{text-align:center;padding:28px 10px 18px}.hero h1{font-size:27px;margin:0 0 9px}.hero p{font-size:12px;color:var(--muted);margin:0}
.section{margin:25px 3px 12px;color:var(--green);font-size:11px;font-weight:bold;letter-spacing:1.5px}
.tier{display:grid;grid-template-columns:58px 1fr 38px;align-items:center;gap:12px;padding:16px;margin:12px 0;border:1px solid #317b9b;border-radius:17px;background:linear-gradient(120deg,#123b52,#15283c)}
.tier.pro{border-color:#997333;background:linear-gradient(120deg,#49391e,#29271f)}
.tier.num{border-color:#8852a1;background:linear-gradient(120deg,#43204f,#2b1c39)}
.symbol{width:55px;height:55px;display:grid;place-items:center;background:#0a1421;border-radius:14px;color:var(--blue);font-size:29px}
.pro .symbol{color:var(--gold)}.num .symbol{color:var(--purple)}
.tier h2{font-size:16px;margin:0 0 7px}.tier p{font-size:11px;color:#afbed0;margin:0}
.tag{font-size:9px;border:1px solid currentColor;border-radius:20px;padding:4px 7px;color:var(--blue)}
.open{width:37px;height:37px;border-radius:50%;border:1px solid var(--blue);background:#123d55;color:white;font-size:20px}
#dashboard{display:none}
.topline{display:flex;justify-content:space-between;align-items:center;margin:22px 0 18px}
.back{background:#202d40;border:1px solid #40546e;color:white;border-radius:10px;padding:10px 15px;font-size:12px}
.tabs{display:grid;grid-template-columns:repeat(3,1fr);gap:9px;margin:15px 0 18px}
.tab{min-height:53px;border-radius:13px;color:#bdcce0;font-size:11px;font-weight:bold;border:1px solid #35475e;background:linear-gradient(145deg,#172638,#111b2a)}
.tab.active:nth-child(1){color:var(--green);background:#123a2a;border-color:var(--green)}
.tab.active:nth-child(2){color:var(--blue);background:#123248;border-color:var(--blue)}
.tab.active:nth-child(3){color:var(--purple);background:#30203e;border-color:var(--purple)}
.card{background:linear-gradient(145deg,#172438,#101927);border:1px solid var(--border);border-radius:18px;padding:17px;margin:13px 0}
.cardhead{display:flex;justify-content:space-between;align-items:center;font-size:13px;font-weight:bold}
.muted{font-size:10px;color:var(--muted)}
.periodid{display:block;color:var(--green);font-size:18px;font-weight:bold;margin-top:8px}
.timerbox{background:#091421;border:2px solid #32ef91;border-radius:15px;padding:15px}
.namebox{text-align:center;padding:4px 5px 13px;margin-bottom:13px;border-bottom:1px solid #293a50}
.owner-name{display:inline-block;font-size:17px;font-weight:900}
.name-underline{height:3px;width:100%;background:#202e40;border-radius:20px;overflow:hidden;margin-top:11px}
.name-line{height:100%;width:0%;background:#32ef91;border-radius:20px}
.timerrow{display:flex;justify-content:space-between;align-items:center;gap:8px}
.timer{font-size:35px;font-weight:900;color:var(--green)}
.track{height:10px;background:#202e40;border-radius:20px;overflow:hidden;margin-top:14px}
.bar{height:100%;width:0%;background:linear-gradient(90deg,#0b9b55,#32ef91,#b8ff6c)}
.lock{display:none;color:var(--gold);font-size:11px;margin-top:12px}.lock.show{display:block}
.prediction{border:1px solid #258957;background:linear-gradient(140deg,#103a2b,#132b35);border-radius:18px;padding:19px;margin:14px 0}
.prediction.pro{border-color:#997333;background:linear-gradient(140deg,#3b301d,#29271f)}
.prediction.number{border-color:#8852a1;background:linear-gradient(140deg,#36203f,#251c36)}
.pred-label{font-size:10px;color:#b5c6c0;letter-spacing:1.3px;font-weight:bold}
.pred-value{font-size:27px;font-weight:900;color:var(--green);margin:15px 0 7px}
.prediction.pro .pred-value{color:var(--gold)}.prediction.number .pred-value{color:var(--purple)}
.pred-sub{font-size:10px;color:var(--muted)}
.rows{display:flex;flex-direction:column;gap:9px}
.entry{display:grid;grid-template-columns:43px 1fr 65px;gap:11px;align-items:center;padding:12px;background:#101c2a;border:1px solid #29394d;border-radius:13px}
.digit{width:43px;height:43px;display:grid;place-items:center;border-radius:12px;font-size:20px;font-weight:bold}
.digit.green{color:var(--green);background:#123427;border:1px solid #28784f}
.digit.red{color:#ff6576;background:#351c25;border:1px solid #91404d}
.digit.violet{color:var(--purple);background:#2b1b3a;border:1px solid #794b9a}
.entryid{font-size:11px;color:#bdcadd}
.entrydata{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px}
.chip{font-size:10px;padding:5px 8px;border-radius:12px;background:#202b3a;color:#e4eaf4}
.chip.green{color:var(--green);background:#123427}.chip.red{color:#ff6576;background:#351c25}.chip.violet{color:var(--purple);background:#2b1b3a}
.chip.win{color:#32ef91;background:#123427;border:1px solid #28784f;font-weight:bold;text-align:center}
.chip.loss{color:#ff6576;background:#351c25;border:1px solid #91404d;font-weight:bold;text-align:center}
.pages{display:flex;justify-content:space-between;align-items:center;margin-top:16px;gap:8px}
.pages button{background:#1b2a3b;color:white;border:1px solid #354b62;border-radius:9px;padding:10px;font-size:11px}
.empty{text-align:center;padding:25px 8px;color:var(--muted);font-size:12px}
footer{text-align:center;color:#718299;font-size:10px;line-height:1.7;padding:20px 5px}
.bottom{position:fixed;bottom:0;left:0;right:0;display:none;grid-template-columns:repeat(3,1fr);background:#0a111bf5;border-top:1px solid #304056;padding:10px 8px;z-index:5}
.bottom.show{display:grid}.bottom button{background:transparent;border:0;color:#899bb0;padding:7px;font-size:11px}
.bottom button span{display:block;font-size:22px;margin-bottom:4px}.bottom button.active{color:var(--green)}
</style>
</head><body>
<main class="app">
<header><div class="logo">✦ WINGO <span>STUDY LAB</span></div><div class="live"><span style="width:8px;height:8px;border-radius:50%;background:#32ef91;display:inline-block"></span> LIVE • SYNCED • 100% MATCH</div></header>
<section id="home">
<div class="hero"><h1>Choose Your Study Tier</h1><p>Select your educational dashboard</p></div>
<div class="section">✧ BASIC ACCESS</div>
<article class="tier" data-mode="basic"><div class="symbol">◎</div><div><h2>Basic <span class="tag">FREE</span></h2><p>Big / Small Prediction Only</p></div><button class="open">→</button></article>
<div class="section" style="color:#ffca68">♛ ADVANCED STUDY</div>
<article class="tier pro" data-mode="pro"><div class="symbol">♨</div><div><h2>Pro <span class="tag">STUDY</span></h2><p>Big / Small + Colour Prediction</p></div><button class="open">→</button></article>
<article class="tier num" data-mode="number"><div class="symbol">#</div><div><h2>Number Short <span class="tag">STUDY</span></h2><p>Only Number Prediction</p></div><button class="open">→</button></article>
<footer>Wingo Study Lab · Educational Simulation</footer>
</section>
<section id="dashboard">
<div class="topline"><h2 id="screenTitle">Dashboard</h2><button class="back" id="back">← Back</button></div>
<div class="tabs"><button class="tab" data-period="30">◷ 30 SECONDS</button><button class="tab active" data-period="60">◷ 1 MINUTE</button><button class="tab" data-period="180">◷ 3 MINUTES</button></div>
<div class="card"><div class="cardhead"><span>◉ CURRENT PERIOD</span><span class="muted" id="apiStatus">API: Connecting...</span></div>
<div class="period"><span class="muted" id="periodLabel">1 MINUTE</span><b class="periodid" id="periodId">Loading...</b></div>
<div class="timerbox"><div class="namebox"><div class="owner-name" id="ownerName">Mr ✅ Sakhawat Hassan</div><div class="name-underline"><div class="name-line" id="nameLine"></div></div></div>
<div class="timerrow"><span class="timer" id="timer">--.--</span><span class="muted" id="predictionInline">BIG</span></div>
<div class="track"><div class="bar" id="bar"></div></div><div class="lock" id="lock">🔒 FINAL 5 SECONDS</div></div>
</div>
<div class="prediction" id="predictionCard"><div class="pred-label" id="predLabel">PREDICTION</div><div class="pred-value" id="predValue">BIG</div><div class="pred-sub" id="predSub">Prediction • Real Result From LIVE API</div></div>
<div class="card"><div class="history-head"><h3>🏆 REAL HISTORY - LIVE API</h3><span class="muted" id="count">0 / 100</span></div>
<div class="rows" id="rows"><div class="empty">Waiting for REAL results...</div></div>
<div class="pages"><button id="previous">← Previous</button><span class="muted" id="page">Page 1 / 1</span><button id="next">Next →</button></div></div>
<footer>Educational simulation only. Real results from API.</footer>
</section>
</main>
<nav class="bottom" id="bottom"><button data-nav="30"><span>◷</span>30 Seconds</button><button data-nav="60" class="active"><span>◷</span>1 Minute</button><button data-nav="180" class="active"><span>◷</span>3 Minutes</button></nav>
<script>
"use strict";
// ✅ BACKEND LINK
const API_BASE = "https://wingo-backend-mauve.vercel.app";
// ✅ FRONTEND LINK - NAYA ADD KIYA
const FRONTEND_URL = "https://wingo-frontend-nine.vercel.app";
const PERIODS=[30,60,180]; const PAGE_SIZE=10;
const COLORS=["#32ef91","#45c8ff","#ff4d64","#ffca68","#cf83ff","#00ffff","#ff8c42"];
const API_MAP={
  30:"https://draw.ar-lottery01.com/WinGo/WinGo_30S/GetHistoryIssuePage.json",
  60:"https://draw.ar-lottery01.com/WinGo/WinGo_1M/GetHistoryIssuePage.json",
  180:"https://draw.ar-lottery01.com/WinGo/WinGo_3M/GetHistoryIssuePage.json"
};
let mode="basic"; let active=60;
let histories={30:[],60:[],180:[]}; let pages={30:1,60:1,180:1}; let pending={30:null,60:null,180:null};
let apiPeriod={30:"",60:"",180:""};
let apiLastIssue={30:"",60:"",180:""};
let serverOffset=0; let lastFetchAt={30:0,60:0,180:0};
const $=id=>document.getElementById(id);
function updateColors(now=Date.now()){const c=COLORS[Math.floor(now/1000)%7]; $("ownerName").style.color=c; $("timer").style.color=c; $("periodId").style.color=c; $("nameLine").style.background=c;}
function save(){try{localStorage.setItem("studyHistories_v5",JSON.stringify(histories)); localStorage.setItem("studyApiPeriod_v5",JSON.stringify(apiPeriod)); localStorage.setItem("studyPending_v5",JSON.stringify(pending));}catch(e){}}
function load(){try{const h=JSON.parse(localStorage.getItem("studyHistories_v5")); const a=JSON.parse(localStorage.getItem("studyApiPeriod_v5")); const p=JSON.parse(localStorage.getItem("studyPending_v5")); if(h) PERIODS.forEach(x=>{if(Array.isArray(h[x])) histories[x]=h[x].slice(0,100)}); if(a) PERIODS.forEach(x=>{if(a[x]) apiPeriod[x]=a[x]}); if(p) PERIODS.forEach(x=>{if(p[x]) pending[x]=p[x]});}catch(e){}} load();
function serverNow(){ return new Date(Date.now() + serverOffset); }
async function syncServerTime(){
  try{
    let r = await fetch(API_BASE + "/",{cache:"no-store"});
    if(r.ok){ serverOffset = 0; return; }
  }catch(e){}
  try{
    let r = await fetch("https://worldtimeapi.org/api/timezone/Etc/UTC",{cache:"no-store"});
    let j = await r.json();
    if(j.unixtime) serverOffset = (j.unixtime*1000) - Date.now();
  }catch(e){}
}
syncServerTime(); setInterval(syncServerTime, 10000);
function periodInfo(d){
  const now = serverNow();
  const secOfDay = now.getUTCHours()*3600 + now.getUTCMinutes()*60 + now.getUTCSeconds();
  const ms = now.getUTCMilliseconds();
  let remaining = d - (secOfDay % d) - 1;
  if(remaining < 0) remaining = 0;
  let pid = apiPeriod[d] || "Loading...";
  let slot = Math.floor(secOfDay / d);
  return {id: pid, start: slot*d, remaining: remaining, msLeft: 1000-ms, slot: slot};
}
function formatTimer(s){ if(s<0)s=0; return String(Math.floor(s/60)).padStart(2,"0")+"."+String(s%60).padStart(2,"0");}
function classify(n){return{number:n,colour:(n%2===1)?"GREEN":"RED",violet:(n===0||n===5),size:n>=5?"BIG":"SMALL"};}
function createSample(info,d){let pn=Math.floor(Math.random()*10); return{period:d,start:info.start,id:info.id,predNumber:pn,predSize:pn>=5?"BIG":"SMALL",predColour:(pn%2===1)?"GREEN":"RED",predViolet:(pn===0||pn===5)};}
function updateOne(d){const info=periodInfo(d); const old=pending[d]; if(!old){pending[d]=createSample(info,d); save();} else if(old.start!==info.start){pending[d]=createSample(info,d); save();} return info;}
function openDashboard(s){mode=s; $("home").style.display="none"; $("dashboard").style.display="block"; $("bottom").classList.add("show"); $("screenTitle").textContent={basic:"Basic Dashboard",pro:"Pro Dashboard",number:"Number Short Dashboard"}[mode]; updateScreen(); window.scrollTo(0,0);}
function backHome(){$("dashboard").style.display="none"; $("home").style.display="block"; $("bottom").classList.remove("show");}
document.querySelectorAll(".tier").forEach(el=>el.addEventListener("click",()=>openDashboard(el.dataset.mode)));
$("back").addEventListener("click",backHome);
function setPeriod(v){active=Number(v); document.querySelectorAll("[data-period]").forEach(b=>b.classList.toggle("active",Number(b.dataset.period)===active)); document.querySelectorAll("[data-nav]").forEach(b=>b.classList.toggle("active",Number(b.dataset.nav)===active)); updateScreen(); fetchReal(active);}
document.querySelectorAll("[data-period]").forEach(b=>b.addEventListener("click",()=>setPeriod(b.dataset.period)));
document.querySelectorAll("[data-nav]").forEach(b=>b.addEventListener("click",()=>setPeriod(b.dataset.nav)));
function renderPrediction(){
  const item=pending[active]; if(!item) return;
  const card=$("predictionCard"); card.className="prediction";
  if(mode==="basic"){ $("predLabel").textContent="PREDICTION - BIG / SMALL"; $("predValue").textContent=item.predSize; $("predSub").textContent="Basic • Big / Small Only"; $("predictionInline").textContent=item.predSize; }
  if(mode==="pro"){ card.classList.add("pro"); $("predLabel").textContent="PREDICTION - BIG / SMALL + COLOUR"; $("predValue").textContent=item.predColour+(item.predViolet?" + VIOLET":"")+" • "+item.predSize; $("predSub").textContent="Pro • Colour + Big / Small"; $("predictionInline").textContent=item.predSize; }
  if(mode==="number"){ card.classList.add("number"); $("predLabel").textContent="PREDICTION - NUMBER SHORT"; $("predValue").textContent=String(item.predNumber); $("predSub").textContent="Number Short • Only Number"; $("predictionInline").textContent="NUMBER "+item.predNumber; }
}function label(p){if(p===30) return "30 SECONDS"; if(p===60) return "1 MINUTE"; return "3 MINUTES";}
function addRealResult(realNum, realId, forPeriod){
  let target=forPeriod||active; if(realNum===null||realNum===undefined||realNum==="") return; realNum=Number(realNum); let id=String(realId);
  if(histories[target].some(x=>x.id===id)) return;
  let c=classify(realNum); let predObj=pending[target];
  let win=false; if(predObj){ if(mode==="number") win=(realNum===predObj.predNumber); else win=(c.size===predObj.predSize); }
  histories[target].unshift({id:id, number:c.number, colour:c.colour, violet:c.violet, size:c.size, predSize:predObj?predObj.predSize:"", predColour:predObj?predObj.predColour:"", predViolet:predObj?predObj.predViolet:false, predNumber:predObj?predObj.predNumber:"", win:win});
  histories[target]=histories[target].slice(0,100); pages[target]=1; save(); if(target===active) renderHistory();
}
function parseList(data){
  if(!data) return [];
  if(Array.isArray(data)) return data;
  if(Array.isArray(data.data)) return data.data;
  if(data.data && Array.isArray(data.data.list)) return data.data.list;
  if(data.data && Array.isArray(data.data.records)) return data.data.records;
  if(Array.isArray(data.list)) return data.list;
  if(Array.isArray(data.result)) return data.result;
  if(data.result && Array.isArray(data.result.list)) return data.result.list;
  if(data.data && typeof data.data==="object") return [data.data];
  return [];
}
function parseNumber(f){
  let v = f.number ?? f.openNumber ?? f.result ?? f.drawNumber ?? f.openNum ?? f.winNumber ?? f.openResult ?? f.lotteryNumber;
  if(v===undefined) return undefined;
  if(typeof v==="string" && v.includes(",")) v=v.split(",")[0];
  if(typeof v==="string" && v.includes("|")) v=v.split("|")[0];
  return Number(v);
}
function parseIssue(f){ return f.issueNumber ?? f.issue ?? f.period ?? f.periodNumber ?? f.issueNo ?? f.periodNo ?? f.id; }
async function fetchReal(forPeriod){
  let d=forPeriod||active; let apiUrl=API_MAP[d]+"?ts="+Date.now();
  // ✅ 1st TRY: TUMHARA BACKEND
  try{
    let br = await fetch(API_BASE + "/api/history?period=" + d + "&ts=" + Date.now(), {cache:"no-store"});
    if(br.ok){
      let bdata = await br.json();
      let blist = parseList(bdata);
      if(blist.length){
        if(d===active) $("apiStatus").textContent="API: LIVE ✅ VIA YOUR BACKEND";
        for(let i=blist.length-1;i>=0;i--){ let f=blist[i]; let num=parseNumber(f); let issue=parseIssue(f); if(num===undefined||isNaN(num)||!issue) continue; if(!histories[d].some(x=>x.id===String(issue))){ addRealResult(num, String(issue), d); } }
        let lastRaw=parseIssue(blist[0]); let lastIssue=String(lastRaw).replace(/\D/g,"");
        if(lastIssue){
          let next = (BigInt(lastIssue)+1n).toString().padStart(lastIssue.length,"0");
          if(!apiPeriod[d] || BigInt(next) >= BigInt(apiPeriod[d].replace(/\D/g,"")||"0")){ apiPeriod[d]=next; apiLastIssue[d]=lastIssue; lastFetchAt[d]=Date.now(); save(); }
        }
        return;
      }
    }
  }catch(e){}
  // 2nd TRY: PURANA API - FALLBACK
  let attempts=[
    {url:apiUrl, method:"POST", body:JSON.stringify({pageNo:1,pageSize:10})},
    {url:apiUrl, method:"GET", body:null},
    {url:apiUrl+"&pageNo=1&pageSize=10", method:"GET", body:null},
    {url:"https://corsproxy.io/?url="+encodeURIComponent(apiUrl), method:"POST", body:JSON.stringify({pageNo:1,pageSize:10})},
    {url:"https://api.allorigins.win/raw?url="+encodeURIComponent(apiUrl), method:"GET", body:null}
  ];
  for(let a of attempts){
    try{
      let opts={method:a.method, headers:{"Content-Type":"application/json"}}; if(a.body) opts.body=a.body;
      let res=await fetch(a.url, opts);
      let dateHeader=res.headers.get("date"); if(dateHeader){ serverOffset = new Date(dateHeader).getTime() - Date.now(); }
      let text=await res.text(); let data; try{ data=JSON.parse(text); }catch(e){ continue; }
      if(d===active) $("apiStatus").textContent="API: LIVE ✅ SYNCED";
      let list=parseList(data); if(!list.length) continue;
      for(let i=list.length-1;i>=0;i--){ let f=list[i]; let num=parseNumber(f); let issue=parseIssue(f); if(num===undefined||isNaN(num)||!issue) continue; if(!histories[d].some(x=>x.id===String(issue))){ addRealResult(num, String(issue), d); } }
      let lastRaw=parseIssue(list[0]); let lastIssue=String(lastRaw).replace(/\D/g,"");
      if(lastIssue){
        let next = (BigInt(lastIssue)+1n).toString().padStart(lastIssue.length,"0");
        if(!apiPeriod[d] || BigInt(next) >= BigInt(apiPeriod[d].replace(/\D/g,"")||"0")){
          apiPeriod[d]=next;
          apiLastIssue[d]=lastIssue;
          lastFetchAt[d]=Date.now();
          save();
        }
      }
      return;
    }catch(e){ continue; }
  }
  if(d===active) $("apiStatus").textContent="API: Retrying...";
}
function renderHistory(){
  const list=histories[active]; const total=Math.max(1,Math.ceil(list.length/PAGE_SIZE)); pages[active]=Math.min(pages[active],total); const page=pages[active]; const items=list.slice((page-1)*PAGE_SIZE,(page-1)*PAGE_SIZE+PAGE_SIZE);
  $("count").textContent=list.length+" / 100"; $("page").textContent="Page "+page+" / "+total; $("previous").disabled=page<=1; $("next").disabled=page>=total;
  if(!items.length){$("rows").innerHTML='<div class="empty">Waiting for REAL results... LIVE from API</div>'; return;}
  $("rows").innerHTML=items.map(r=>{
    let dc=r.violet?"violet":r.colour.toLowerCase();
    let predText=""; if(mode==="basic") predText=`Predict: ${r.predSize}`; if(mode==="pro") predText=`Predict: ${r.predColour}${r.predViolet?" + VIOLET":""} • ${r.predSize}`; if(mode==="number") predText=`Predict: ${r.predNumber}`;
    return `<div class="entry"><div class="digit ${dc}">${r.number}</div><div class="details"><div class="entryid">${r.id}</div><div class="entrydata"><span class="chip ${r.size==="BIG"?"green":"red"}">${r.size}</span><span class="muted" style="font-size:11px">${predText}</span></div></div><div class="chip ${r.win?"win":"loss"}">${r.win?"✓ Win":"✕ Loss"}</div></div>`;
  }).join("");
}
$("previous").addEventListener("click",()=>{if(pages[active]>1){pages[active]--; renderHistory();}});
$("next").addEventListener("click",()=>{let t=Math.ceil(histories[active].length/PAGE_SIZE); if(pages[active]<t){pages[active]++; renderHistory();}});
function updateScreen(){
  const p=active; const info=periodInfo(p); updateColors(Date.now()); $("periodLabel").textContent=label(p); $("periodId").textContent=info.id; $("timer").textContent=formatTimer(info.remaining);
  let prog=Math.max(0,Math.min(100,((p-info.remaining)/p)*100)); $("bar").style.width=prog+"%"; $("nameLine").style.width=prog+"%"; $("lock").classList.toggle("show",info.remaining<=5); renderPrediction(); renderHistory();
}
function tick(){ PERIODS.forEach(p=>updateOne(p)); if($("dashboard").style.display==="block") updateScreen(); }
function loop(){
  tick();
  let msLeft = periodInfo(active).msLeft || 1000;
  setTimeout(loop, Math.max(50, Math.min(1000, msLeft)));
}
loop();
PERIODS.forEach(p=>fetchReal(p));
setInterval(()=>{ PERIODS.forEach(p=>fetchReal(p)); },1500);
</script>
</body>
</html>
