<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>각자의 능력으로 문제를 해결해요</title>
<style>
:root{--bg:#fff8e7;--fg:#2d2a26;--card:#fff;--line:#e9dcc0;--ac:#f08c00;--ac2:#2f9e44;--mute:#7a7367;--dk:#22252e;--dkf:#f1f3f5;--box:box-sizing;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1c1a16;--fg:#f3eee2;--card:#2a2721;--line:#463f33;--mute:#a79f8d;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#1c1a16;--fg:#f3eee2;--card:#2a2721;--line:#463f33;--mute:#a79f8d;color-scheme:dark}
*{box-sizing:border-box}html,body{margin:0}
body{background:var(--bg);color:var(--fg);font-family:"Noto Sans KR","Apple SD Gothic Neo","Malgun Gothic",sans-serif;font-size:17px;line-height:1.5}
#app{max-width:760px;margin:0 auto;padding:14px}
h1{font-size:1.5rem;margin:.2em 0}h2{font-size:1.2rem;margin:.3em 0}
.card{background:var(--card);border:2px solid var(--line);border-radius:18px;padding:14px;margin:12px 0}
.mute{color:var(--mute);font-size:.9rem}
button,input{font:inherit}
button{border:0;border-radius:14px;padding:12px 16px;background:var(--ac);color:#fff;font-weight:700;cursor:pointer}
button:disabled{opacity:.45;cursor:default}button.alt{background:var(--ac2)}button.ghost{background:var(--line);color:var(--fg)}
input{border:2px solid var(--line);border-radius:12px;padding:11px;background:var(--card);color:var(--fg);width:100%}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}.row>input{flex:1;min-width:120px}
.hd{display:flex;justify-content:space-between;flex-wrap:wrap;gap:6px;font-weight:700}
.badge{display:flex;gap:12px;align-items:center}.badge .e{font-size:2.6rem}
.dot{display:inline-block;width:1.1em;height:1.1em;border-radius:50%;vertical-align:-.15em;border:2px solid #0003}
.big{width:120px;height:120px;border-radius:50%;border:6px solid #0003;margin:8px auto;display:flex;align-items:center;justify-content:center;font-size:3rem}
.dark{background:var(--dk);color:var(--dkf);border-color:#000}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.grid button{background:#3b4252;font-size:1.2rem;padding:22px 8px}
.chat{height:210px;overflow:auto;border:2px solid var(--line);border-radius:12px;padding:8px;background:var(--bg)}
.msg{margin:4px 0}.msg.sys{color:var(--ac2);font-weight:700}
table{border-collapse:collapse;width:100%;text-align:center}td,th{border:2px solid var(--line);padding:6px}
.cards{display:flex;flex-wrap:wrap;gap:8px}.cards button{background:#7048e8;padding:9px 12px}
.ps{list-style:none;padding:0}.ps li{padding:6px 0}
</style>
</head>
<body>
<div id="app"></div>
<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
const ROLES={mouth:{n:"입마개 원숭이",e:"🐵",d:"말할 수 없어요 · 매뉴얼 담당",pw:"눈과 귀가 아주 밝아서 매뉴얼을 꼼꼼히 읽을 수 있어요."},eye:{n:"눈가리개 원숭이",e:"🙈",d:"볼 수 없어요 · 조작 담당",pw:"소리를 아주 잘 들어요. 소리를 듣고 버튼을 눌러요."},ear:{n:"귀마개 원숭이",e:"🙉",d:"들을 수 없어요 · 중계 담당",pw:"눈이 아주 밝아요. 보이는 것을 글로 친구들에게 알려줘요."}};
const RK=["mouth","eye","ear"];
const COLORS=[{n:"빨강",c:"#e5484d"},{n:"파랑",c:"#3b82f6"},{n:"노랑",c:"#f5c518"},{n:"초록",c:"#30a46c"}];
const MISSIONS=[
{t:"미술 시간 준비물 정리",e:"🎨",i:"🖍️",item:"크레파스",btn:"서랍",intro:"미술 시간이 끝났어요! 크레파스를 알맞은 서랍에 정리해요."},
{t:"도서관 책 반납하기",e:"📚",i:"📕",item:"책 표지",btn:"책장",intro:"도서관에 책을 반납해요. 표지 색깔에 맞는 책장에 꽂아요."},
{t:"급식실 식판 정리",e:"🍽️",i:"🍽️",item:"식판",btn:"수거함",intro:"급식이 끝났어요! 식판을 알맞은 수거함에 놓아요."}];
const CARDS=["1번이에요","2번이에요","3번이에요","4번이에요","맞아요 👍","아니에요 👎","다시 말해줘요 🙏","잠깐만요 ✋","무슨 색이에요? 🎨","소리가 몇 번이었어요? 🔔","표를 보고 있어요 📖","잘했어요! 👏"];
const $=s=>document.querySelector(s);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const shuffle=a=>{for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};
let R=null,S=null,P=null,conns={},roster={},me=null,isHost=false,code="",nick="",err="",heard={};

function fail(m){err=m;R=null;S=null;try{P&&P.destroy()}catch(e){}P=null;render()}
function connect(c,host){
  err="";nick=nick.trim().slice(0,10);
  if(!nick)return fail("이름을 먼저 적어주세요.");
  if(!/^\d{4}$/.test(c))return fail("방 번호는 숫자 4자리예요.");
  if(typeof Peer==="undefined")return fail("연결 도구(PeerJS)를 불러오지 못했어요. 인터넷 연결을 확인해주세요.");
  code=c;isHost=host;conns={};roster={};
  const pid="monkeymission-"+c;
  if(host){
    me="host";roster={host:nick};P=new Peer(pid);
    P.on("open",()=>{R=true;render()});
    P.on("error",e=>fail(e.type==="unavailable-id"?"이미 사용 중인 방 번호예요. 다시 만들어주세요.":"연결 오류: "+e.type));
    P.on("connection",cn=>{
      cn.on("data",d=>{
        if(!d)return;
        if(d.t==="hello"){conns[cn.peer]=cn;roster[cn.peer]=String(d.name||"친구").slice(0,10);bcLobby();if(S)cn.send({t:"state",s:S})}
        else if(d.t==="act")apply(cn.peer,d.a)});
      cn.on("close",()=>{delete conns[cn.peer];if(!S){delete roster[cn.peer];bcLobby()}});
    });
  }else{
    P=new Peer();
    P.on("open",id=>{
      me=id;const cn=P.connect(pid,{reliable:true});conns.h=cn;
      cn.on("open",()=>{cn.send({t:"hello",name:nick});R=true;render()});
      cn.on("data",d=>{if(!d)return;if(d.t==="state")S=d.s;else if(d.t==="lobby")roster=d.roster;render()});
      cn.on("close",()=>fail("방장과 연결이 끊겼어요."));
    });
    P.on("error",e=>fail(e.type==="peer-unavailable"?"그 방 번호를 찾을 수 없어요. 방장이 먼저 방을 만들었는지 확인해주세요.":"연결 오류: "+e.type));
  }
  render();
}
function send(o){Object.values(conns).forEach(c=>{try{c.open&&c.send(o)}catch(e){}})}
function bcLobby(){send({t:"lobby",roster});render()}
function bc(){S.v=(S.v||0)+1;send({t:"state",s:S});render()}
function act(a){if(isHost)apply(me,a);else if(conns.h&&conns.h.open)conns.h.send({t:"act",a})}
function newMission(){
  S.r=0;S.phase="play";
  S.table=COLORS.map(()=>[0,1,2].map(()=>1+Math.floor(Math.random()*4)));
  const all=[];COLORS.forEach((_,c)=>[1,2,3].forEach(b=>all.push([c,b])));
  S.rounds=shuffle(all).slice(0,3);
  S.chat=[{r:"sys",t:"미션 시작! "+MISSIONS[S.m].intro}];
}
function start(){
  const ids=Object.keys(roster);if(ids.length<3)return;
  const use=ids.slice(0,3),rs=shuffle(RK.slice());
  S={code,m:0,tries:0,players:{},names:{},v:0};
  use.forEach((id,i)=>{S.players[id]=rs[i];S.names[id]=roster[id]});
  newMission();bc();
}
function next(){
  if(!isHost)return;
  S.m++;
  Object.keys(S.players).forEach(k=>{S.players[k]=RK[(RK.indexOf(S.players[k])+1)%3]});
  newMission();bc();
}
function apply(peer,a){
  if(!isHost||!S||S.phase!=="play")return;
  const role=S.players[peer];if(!role||!a)return;
  if(a.k==="say"&&role!=="mouth"&&typeof a.t==="string"&&a.t.trim())S.chat.push({r:role,t:a.t.slice(0,80)});
  else if(a.k==="card"&&role==="mouth"&&CARDS.includes(a.t))S.chat.push({r:role,t:a.t});
  else if(a.k==="press"&&role==="eye"){
    const [c,b]=S.rounds[S.r],B=MISSIONS[S.m].btn;
    if(a.n===S.table[c][b-1]){
      S.chat.push({r:"sys",t:"✅ 성공! "+B+" "+a.n+"번이 맞아요."});S.r++;
      if(S.r>=3)S.phase=S.m>=2?"done":"between";
    }else{S.tries++;S.chat.push({r:"sys",t:"❌ 앗, "+B+" "+a.n+"번이 아니에요. 다시 의논해봐요!"})}
  }else return;
  S.chat=S.chat.slice(-60);bc();
}
function beep(n){
  try{const ac=new(window.AudioContext||window.webkitAudioContext)();let t=ac.currentTime;
  for(let i=0;i<n;i++){const o=ac.createOscillator(),g=ac.createGain();o.frequency.value=660;g.gain.value=.25;o.connect(g);g.connect(ac.destination);o.start(t);o.stop(t+.3);t+=.6}}catch(e){}
  const k=S.m+"-"+S.r;heard[k]=true;render();
}
function say(){const i=$("#ti");if(!i||!i.value.trim())return;act({k:"say",t:i.value});i.value="";i.focus()}

function render(){
  const old=$("#ti"),val=old?old.value:"",foc=old&&document.activeElement===old;
  const oc=$("#chat"),stick=!oc||oc.scrollTop+oc.clientHeight>=oc.scrollHeight-30;
  const A=$("#app");
  A.innerHTML=!R?home():(!S?lobby():S.phase==="play"?play():S.phase==="between"?between():done());
  const n=$("#ti");if(n){n.value=val;if(foc)n.focus()}
  const c=$("#chat");if(c&&stick)c.scrollTop=c.scrollHeight;
}
function home(){return `<h1>🐵 각자의 능력으로 문제를 해결해요</h1>
<div class="card"><p>세 친구는 각자 다른 어려움이 있어서, 혼자서는 학교 과제를 하기 어려웠어요. 하지만 서로의 <b>특별한 능력</b>을 합치면 해낼 수 있어요!</p>
<p class="mute">규칙: 실제로 말하거나 몸짓하지 않고, 이 화면 안에서만 대화해요. 3명이 각자 기기로 접속해요. 방장이 먼저 방을 만들어야 해요.</p></div>
<div class="card"><h2>1. 내 이름</h2><input id="nm" maxlength="10" placeholder="이름 (10자 이내)" value="${esc(nick)}" oninput="nick=this.value">
<h2>2. 방 만들기 또는 들어가기</h2>
<div class="row"><button onclick="connect(String(1000+Math.floor(Math.random()*9000)),true)">방 만들기</button></div>
<div class="row" style="margin-top:10px"><input id="rc" inputmode="numeric" maxlength="4" placeholder="친구가 알려준 방 번호 4자리"><button class="alt" onclick="connect($('#rc').value.trim(),false)">들어가기</button></div>
${err?`<p style="color:#e5484d">${esc(err)}</p>`:""}</div>`}
function lobby(){
  const ids=Object.keys(roster);
  return `<h1>🐵 대기실</h1><div class="card"><p>방 번호 <b style="font-size:1.8rem">${esc(code)}</b></p>
<p class="mute">친구 2명에게 이 번호를 알려주세요. 역할은 시작할 때 랜덤으로 정해져요.</p>
<ul class="ps">${ids.map(id=>`<li>🙂 ${esc(roster[id])}${id===me?" (나)":""}</li>`).join("")}</ul>
${isHost?`<button ${ids.length<3?"disabled":""} onclick="start()">${ids.length<3?"3명이 모이면 시작할 수 있어요 ("+ids.length+"/3)":"게임 시작!"}</button>`:`<p>방장이 시작하기를 기다려요…</p>`}</div>`}
function head(){const M=MISSIONS[S.m];return `<div class="card hd"><span>${M.e} 미션 ${S.m+1}/3 · ${M.t}</span><span>라운드 ${Math.min(S.r+1,3)}/3 · 다시 시도 ${S.tries}번</span></div>`}
function chatBox(canType){
  const nm={};Object.keys(S.players).forEach(k=>nm[S.players[k]]=S.names[k]);
  const log=S.chat.map(m=>m.r==="sys"?`<div class="msg sys">${esc(m.t)}</div>`:`<div class="msg"><b>${ROLES[m.r].e} ${esc(nm[m.r]||"")}</b> ${esc(m.t)}</div>`).join("");
  return `<div class="card"><h2>💬 우리끼리 대화</h2><div class="chat" id="chat">${log}</div>${canType?`<div class="row" style="margin-top:8px"><input id="ti" maxlength="80" placeholder="친구들에게 글로 알려줘요" onkeydown="if(event.key==='Enter')say()"><button onclick="say()">보내기</button></div>`:""}</div>`}
function play(){
  const role=S.players[me],M=MISSIONS[S.m],[c,b]=S.rounds[Math.min(S.r,2)],B=M.btn;
  if(!role)return head()+`<div class="card">👀 관찰자로 보고 있어요.</div>`+chatBox(false);
  const R_=ROLES[role];
  let h=head()+`<div class="card badge"><div class="e">${R_.e}</div><div><h2>나는 ${R_.n}!</h2><div>${R_.d}</div><div class="mute">💪 ${R_.pw}</div></div></div>`;
  if(role==="ear"){
    h+=`<div class="card"><h2>👀 지금 보이는 ${M.item}</h2><div class="big" style="background:${COLORS[c].c}">${M.i}</div><p style="text-align:center"><b>${COLORS[c].n}색</b> ${M.item}</p><p class="mute">이 색깔을 친구들에게 글로 알려주세요. 소리는 들을 수 없지만, 소리를 들을 수 있는 친구가 있어요!</p></div>`+chatBox(true);
  }else if(role==="eye"){
    const k=S.m+"-"+S.r;
    h+=`<div class="card dark"><h2>🔊 귀를 기울여요</h2><p>눈으로는 볼 수 없어요. ${M.t} 소리를 들어요.</p><button class="alt" onclick="beep(${b})">🔔 소리 듣기</button>${heard[k]?`<p>들은 종소리: <b>${b}번</b> ${"●".repeat(b)}</p>`:""}
<h2>✋ 손으로 더듬어 찾아요</h2><p class="mute" style="color:#adb5bd">어떤 ${B}인지는 친구들이 알려줘요.</p><div class="grid">${[1,2,3,4].map(n=>`<button onclick="act({k:'press',n:${n}})">${B} ${n}번</button>`).join("")}</div></div>`+chatBox(true);
  }else{
    h+=`<div class="card"><h2>📖 매뉴얼</h2><p class="mute">${M.item} 색깔과 종소리 횟수가 만나는 칸의 숫자가 눌러야 할 ${B} 번호예요. 친구들에게 색깔과 종소리 횟수를 물어보세요!</p>
<table><tr><th></th><th>🔔1번</th><th>🔔2번</th><th>🔔3번</th></tr>${COLORS.map((x,i)=>`<tr><th><span class="dot" style="background:${x.c}"></span> ${x.n}</th>${S.table[i].map(v=>`<td><b>${v}</b></td>`).join("")}</tr>`).join("")}</table></div>`+chatBox(false)+`<div class="card"><h2>🗨️ 말할 수 없어요. 카드로 알려줘요</h2><div class="cards">${CARDS.map((t,i)=>`<button onclick="act({k:'card',t:CARDS[${i}]})">${esc(t)}</button>`).join("")}</div></div>`;
  }
  return h;
}
function between(){
  return head()+`<div class="card"><h2>🎉 미션 ${S.m+1} 성공!</h2><p>잠깐 이야기해봐요 (소리 내어 말해도 좋아요).</p><ul><li>내 역할은 무엇이 어려웠나요?</li><li>친구가 어떻게 도와줘서 해결했나요?</li></ul><p class="mute">다음 미션에서는 역할이 바뀌어요. 모두가 세 가지 역할을 경험해요!</p>${isHost?`<button onclick="next()">다음 미션으로 →</button>`:`<p>방장이 다음 미션을 시작하기를 기다려요…</p>`}</div>`}
function done(){
  return `<h1>🏆 모든 미션 성공!</h1><div class="card"><p>다시 시도한 횟수: <b>${S.tries}번</b>. 실수해도 괜찮아요. 함께 다시 해보면 돼요!</p></div>
<div class="card"><h2>💭 생각해봐요</h2><ol><li>세 가지 역할 중 가장 어려웠던 건 무엇이었나요?</li><li>친구의 도움을 받았을 때 어떤 기분이었나요?</li><li>우리 반이나 학교에서 도움이 필요한 친구가 있다면, 어떻게 함께할 수 있을까요?</li></ol>
<p>장애는 부족함이 아니라 <b>다른 방식으로 세상을 만나는 것</b>이에요. 서로의 능력을 합치면 어려운 일도 함께 해결할 수 있어요. 😊</p></div>`}
render();
</script>
</body>
</html>
