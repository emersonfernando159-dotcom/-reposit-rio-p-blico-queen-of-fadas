FROM node:20-alpine
WORKDIR /app
COPY . .
RUN cat > server.js <<'EOF'
const http=require('http'),fs=require('fs'),path=require('path'),zlib=require('zlib'),crypto=require('crypto');
const PORT=process.env.PORT||3000;
const rooms=new Map(),tours=new Map(),ranking={};let queue=[];
const CHARS=['imperatriz','maik','mathrussa','murix','renee','neitan','caos'];
const DMG={lp:4,hp:9,lk:5,hk:11,special:16,sweep:8,freeze:8,kiss:22,kissBlock:2,rain:7,rainBlock:1,garden:14};
const code6=()=>crypto.randomBytes(3).toString('hex').toUpperCase();
const now=()=>Date.now();
const json=(res,o,c=200)=>{res.writeHead(c,{'Content-Type':'application/json'});res.end(JSON.stringify(o))};
const body=req=>new Promise(r=>{let d='';req.on('data',c=>d+=c);req.on('end',()=>{try{r(JSON.parse(d||'{}'))}catch{r({})}})});
function newRoom(players){let c;do{c=code6()}while(rooms.has(c));
 const r={code:c,players:players.map(p=>({id:p.id||null,name:String(p.name||'Jogador').slice(0,18),char:null,lastSeen:now()})),
 phase:'lobby',hp:[100,100],meter:[0,0],wins:[0,0],snap:[null,null],frozenUntil:[0,0],round:1,roundWinner:null,
 winner:null,endReason:null,roundStartAt:0,phaseUntil:0,rematch:[false,false],ranked:false,created:now()};
 rooms.set(c,r);return r}
function view(r,pid){let you=r.players.findIndex(p=>p.id&&p.id===pid);if(you<0)you=0;
 return{code:r.code,you,players:r.players.map(p=>({name:p.name,char:p.char})),phase:r.phase,hp:r.hp,meter:r.meter,
 wins:r.wins,snap:r.snap,frozenUntil:r.frozenUntil,round:r.round,roundWinner:r.roundWinner,winner:r.winner,
 endReason:r.endReason,roundStartAt:r.roundStartAt,rematch:r.rematch,serverNow:now()}}
function record(r){if(r.ranked||r.winner==null)return;r.ranked=true;
 const w=r.players[r.winner].char,l=r.players[1-r.winner].char;if(!w||!l)return;
 for(const[n,win]of[[w,1],[l,0]]){ranking[n]=ranking[n]||{wins:0,games:0};ranking[n].games++;ranking[n].wins+=win}}
function startRound(r,delay){r.phase='fight';r.hp=[100,100];r.snap=[null,null];r.frozenUntil=[0,0];
 r.roundWinner=null;r.endReason=null;r.roundStartAt=now()+(delay==null?2600:delay)}
function endRound(r,w,reason){r.wins[w]++;r.roundWinner=w;r.endReason=reason;
 if(r.wins[w]>=2){r.phase='finished';r.winner=w;record(r)}else{r.phase='round_end';r.phaseUntil=now()+4500}}
function tick(r){const t=now();
 if(r.phase==='round_end'&&t>=r.phaseUntil){r.round++;startRound(r,1800)}
 if(r.phase==='fight'&&r.roundStartAt&&t>r.roundStartAt+60000&&r.players.length>1)
   endRound(r,r.hp[0]>=r.hp[1]?0:1,'time');
 if((r.phase==='fight'||r.phase==='round_end')&&r.players.length>1){
   for(let i=0;i<2;i++){const p=r.players[i],o=r.players[1-i];
     if(p.id&&t-p.lastSeen>20000&&t-o.lastSeen<20000){r.phase='finished';r.winner=1-i;r.endReason='disconnect';record(r);break}}}}
function getRoom(code){const r=rooms.get(String(code||'').toUpperCase());if(r)tick(r);return r}
function applyHits(r,idx,hits){if(r.phase!=='fight'||!Array.isArray(hits))return;const foe=1-idx;
 for(const h of hits.slice(0,6)){const type=h&&h.type;if(!(type in DMG))continue;
  if(type==='kiss'||type==='rain'||type==='garden')r.meter[idx]=Math.max(0,r.meter[idx]-100);
  const blocked=!!(r.snap[foe]&&r.snap[foe].block)&&type!=='kissBlock'&&type!=='rainBlock';
  let dmg=DMG[type];if(blocked)dmg=Math.max(1,Math.ceil(dmg*0.1));
  if(blocked)dmg=Math.min(dmg,Math.max(0,r.hp[foe]-1));
  r.hp[foe]=Math.max(0,r.hp[foe]-dmg);
  r.meter[idx]=Math.min(500,r.meter[idx]+DMG[type]*(blocked?0.8:1.5));
  r.meter[foe]=Math.min(500,r.meter[foe]+DMG[type]*(blocked?1.2:0.95));
  if(type==='freeze'&&!blocked)r.frozenUntil[foe]=now()+3000;
  if(r.hp[foe]<=0){endRound(r,idx,'ko');break}}}
const actions={
 createRoom:b=>view(newRoom([{id:b.playerId,name:b.name}]),b.playerId),
 joinRoom:b=>{const r=getRoom(b.code);if(!r)throw Error('Sala não encontrada. Confira o código.');
   let p=r.players.find(p=>p.id===b.playerId);
   if(!p)p=r.players.find(p=>!p.id&&p.name===String(b.name||'').slice(0,18));
   if(p){p.id=b.playerId;p.lastSeen=now()}
   else if(r.players.length<2)r.players.push({id:b.playerId,name:String(b.name||'Jogador').slice(0,18),char:null,lastSeen:now()});
   else throw Error('Essa sala já está cheia.');
   if(r.phase==='lobby'&&r.players.length>1)r.phase='select';
   return view(r,b.playerId)},
 getRoom:b=>{const r=getRoom(b.code);if(!r)throw Error('Sala não encontrada.');
   const p=r.players.find(p=>p.id===b.playerId);if(p)p.lastSeen=now();tick(r);return view(r,b.playerId)},
 leaveRoom:b=>{const r=getRoom(b.code);if(!r)return{ok:true};
   const i=r.players.findIndex(p=>p.id===b.playerId);
   if(i>=0&&(r.phase==='fight'||r.phase==='round_end')&&r.players.length>1){
     r.phase='finished';r.winner=1-i;r.endReason='leave';record(r)}
   else if(i>=0){r.players.splice(i,1);if(!r.players.length)rooms.delete(r.code);else r.phase='lobby'}
   return{ok:true}},
 selectChar:b=>{const r=getRoom(b.code);if(!r)throw Error('Sala não encontrada.');
   const p=r.players.find(p=>p.id===b.playerId);if(!p)throw Error('Você não está nessa sala.');
   p.char=CHARS.includes(b.char)?b.char:'imperatriz';p.lastSeen=now();
   if(r.players.length>1&&r.players.every(p=>p.char)&&r.phase!=='fight'){r.wins=[0,0];r.round=1;r.ranked=false;startRound(r)}
   return view(r,b.playerId)},
 rematch:b=>{const r=getRoom(b.code);if(!r)throw Error('Sala não encontrada.');
   const i=r.players.findIndex(p=>p.id===b.playerId);if(i<0)throw Error('Você não está nessa sala.');
   r.rematch[i]=true;
   if(r.rematch[0]&&r.rematch[1]){r.rematch=[false,false];r.wins=[0,0];r.meter=[0,0];r.round=1;r.winner=null;r.ranked=false;startRound(r)}
   return view(r,b.playerId)},
 sendState:b=>{const r=getRoom(b.code);if(!r)throw Error('Sala não encontrada.');
   const i=r.players.findIndex(p=>p.id===b.playerId);if(i<0)throw Error('Você não está nessa sala.');
   r.players[i].lastSeen=now();if(b.snap)r.snap[i]=b.snap;applyHits(r,i,b.hits);tick(r);return view(r,b.playerId)},
 quickMatch:b=>{queue=queue.filter(q=>now()-q.at<30000&&q.id!==b.playerId);
   const other=queue.shift();
   if(other){const r=newRoom([{id:other.id,name:other.name},{id:b.playerId,name:b.name}]);r.phase='select';
     return{status:'matched',code:r.code}}
   queue.push({id:b.playerId,name:String(b.name||'Jogador').slice(0,18),at:now()});
   return{status:'waiting'}},
 queueStatus:b=>{for(const r of rooms.values()){tick(r);
     if(r.players.some(p=>p.id===b.playerId)&&r.players.length>1&&r.phase!=='finished'&&now()-r.created<600000)
       return{status:'matched',code:r.code}}
   return{status:queue.some(q=>q.id===b.playerId)?'waiting':'none'}},
 cancelQueue:b=>{queue=queue.filter(q=>q.id!==b.playerId);return{ok:true}},
 ranking:()=>CHARS.map(name=>{const v=ranking[name]||{wins:0,games:0};
   return{name,wins:v.wins,games:v.games,pct:v.games?Math.round(100*v.wins/v.games):0}})
   .sort((a,b)=>b.pct-a.pct||b.wins-a.wins),
 createTournament:b=>{let c;do{c=code6()}while(tours.has(c));
   const t={code:c,host:b.playerId,phase:'lobby',round:1,champion:null,
     players:[{id:b.playerId,name:String(b.name||'Jogador').slice(0,18)}],matches:[]};
   tours.set(c,t);return t},
 joinTournament:b=>{const t=tours.get(String(b.code||'').toUpperCase());
   if(!t)throw Error('Campeonato não encontrado. Confira o código.');
   if(t.phase!=='lobby')throw Error('Esse campeonato já começou.');
   if(!t.players.some(p=>p.id===b.playerId)){
     if(t.players.length>=12)throw Error('Campeonato cheio (12 jogadores).');
     t.players.push({id:b.playerId,name:String(b.name||'Jogador').slice(0,18)})}
   return t},
 getTournament:b=>{const t=tours.get(String(b.code||'').toUpperCase());
   if(!t)throw Error('Campeonato não encontrado.');return t},
 startTournament:b=>{const t=tours.get(String(b.code||'').toUpperCase());
   if(!t)throw Error('Campeonato não encontrado.');
   if(t.host!==b.playerId)throw Error('Só quem criou pode começar.');
   if(t.players.length<2)throw Error('Precisa de pelo menos 2 jogadores.');
   t.phase='active';t.round=1;pairRound(t,t.players.map(p=>p.name));return t},
 reportTournament:b=>{const t=tours.get(String(b.code||'').toUpperCase());
   if(!t)throw Error('Campeonato não encontrado.');
   const m=t.matches.find(m=>m.round===t.round&&!m.winner&&(m.a===b.winner||m.b===b.winner));
   if(!m)throw Error('Partida não encontrada ou já encerrada.');
   m.winner=b.winner;
   const cur=t.matches.filter(m=>m.round===t.round);
   if(cur.every(m=>m.winner)){const winners=cur.map(m=>m.winner);
     if(winners.length===1){t.phase='finished';t.champion=winners[0]}
     else{t.round++;pairRound(t,winners)}}
   return t}
};
function pairRound(t,names){const list=[...names];
 for(let i=list.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[list[i],list[j]]=[list[j],list[i]]}
 for(let i=0;i<list.length;i+=2){const a=list[i],b=list[i+1]||null;
   if(!b){t.matches.push({round:t.round,a,b:null,code:null,winner:a})}
   else{const r=newRoom([{name:a},{name:b}]);r.phase='select';
     t.matches.push({round:t.round,a,b,code:r.code,winner:null})}}}

// --- Carrega o jogo uma vez, na subida, escolhendo só um conjunto COMPLETO de partes.
// Partes novas: jogo-<versao>-p<total>-<indice>.txt (ex.: jogo-v601-p6-00.txt).
// Durante uploads um a um no GitHub, conjuntos incompletos são ignorados e o
// conjunto completo anterior continua no ar (sem fundo escuro por mistura).
// Sem conjunto novo completo, cai para o formato antigo jogo-parteNN.txt.
function loadHtml(){
 const files=fs.readdirSync(__dirname);
 const groups=new Map();
 for(const f of files){
  const m=f.match(/^jogo-(.+)-p(\d+)-(\d+)\.txt$/);
  if(!m)continue;
  const key=m[1]+'|'+m[2];
  if(!groups.has(key))groups.set(key,{version:m[1],total:+m[2],parts:new Map()});
  groups.get(key).parts.set(+m[3],f);
 }
 const candidates=[...groups.values()]
  .filter(g=>g.parts.size===g.total&&[...Array(g.total).keys()].every(i=>g.parts.has(i)))
  .sort((a,b)=>b.version.localeCompare(a.version));
 const legacy=files.filter(f=>/^jogo-parte\d+\.txt$/.test(f)).sort();
 if(legacy.length)candidates.push({version:'legacy',total:legacy.length,
   parts:new Map(legacy.map((f,i)=>[i,f]))});
 for(const g of candidates){
  const html=Buffer.concat([...Array(g.total).keys()]
    .map(i=>fs.readFileSync(path.join(__dirname,g.parts.get(i)))));
  const tail=html.subarray(html.length-64).toString('utf8').trimEnd();
  if(tail.endsWith('</html>')&&html.includes('Queen of Fadas')){
   console.log('Jogo carregado:',g.version,g.total,'partes',html.length,'bytes');
   return{html,version:g.version,parts:g.total};
  }
  console.error('Conjunto rejeitado (incompleto/misturado):',g.version);
 }
 throw Error('Nenhum conjunto completo de partes do jogo encontrado.');
}
const _loaded=loadHtml();
const HTML=_loaded.html,HTML_VERSION=_loaded.version,HTML_PARTS=_loaded.parts;
const HTML_MD5=crypto.createHash('md5').update(HTML).digest('hex');
const HTML_ETAG='"'+HTML_MD5+'"';
const HTML_GZ=zlib.gzipSync(HTML);
console.log('HTML md5',HTML_MD5,'gzip',HTML_GZ.length,'bytes');
http.createServer(async(req,res)=>{
 const u=new URL(req.url,'http://x'),p=u.pathname;
 if(p==='/health')return json(res,{ok:true,version:HTML_VERSION,bytes:HTML.length,md5:HTML_MD5,parts:HTML_PARTS,rooms:rooms.size,tournaments:tours.size});
 if(p==='/api/ranking')return json(res,actions.ranking());
 const m=p.match(/^\/api\/(\w+)$/);
 if(req.method==='POST'&&m&&actions[m[1]]){try{return json(res,actions[m[1]](await body(req)))}
   catch(e){return json(res,{error:e.message||'Erro no servidor.'},400)}}
 if(req.headers['if-none-match']===HTML_ETAG){res.writeHead(304,{'ETag':HTML_ETAG,'Cache-Control':'no-cache'});return res.end()}
 if((req.headers['accept-encoding']||'').includes('gzip')){
   res.writeHead(200,{'Content-Type':'text/html; charset=utf-8','Content-Encoding':'gzip','Cache-Control':'no-cache','ETag':HTML_ETAG});
   res.end(HTML_GZ)}
 else{res.writeHead(200,{'Content-Type':'text/html; charset=utf-8','Cache-Control':'no-cache','ETag':HTML_ETAG});res.end(HTML)}
}).listen(PORT,()=>console.log('Queen of Fadas online em',PORT));

EOF
CMD ["node","server.js"]
