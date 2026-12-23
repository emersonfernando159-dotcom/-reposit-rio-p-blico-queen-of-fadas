FROM node:20-alpine
WORKDIR /app
COPY . .
RUN cat > server.js <<'EOF'
const http=require('http'),fs=require('fs'),path=require('path'),zlib=require('zlib'),crypto=require('crypto');
const PORT=process.env.PORT||3000, rooms=new Map(), tours=new Map(), queue=[], ranking={};
const code=()=>crypto.randomBytes(3).toString('hex').toUpperCase();
const json=(res,o,c=200)=>{res.writeHead(c,{'Content-Type':'application/json'});res.end(JSON.stringify(o))};
const body=req=>new Promise(r=>{let d='';req.on('data',c=>d+=c);req.on('end',()=>{try{r(JSON.parse(d||'{}'))}catch{r({})}})});
http.createServer(async(req,res)=>{
 const u=new URL(req.url,'http://x'),p=u.pathname;
 if(p==='/health')return json(res,{ok:true,rooms:rooms.size});
 if(p==='/api/ranking')return json(res,Object.entries(ranking).map(([name,v])=>({name,...v,pct:v.games?Math.round(100*v.wins/v.games):0})).sort((a,b)=>b.pct-a.pct));
 if(req.method==='POST'&&p==='/api/results'){const b=await body(req);for(const[n,w]of[[b.winner,1],[b.loser,0]]){if(!n)continue;ranking[n]=ranking[n]||{wins:0,games:0};ranking[n].games++;ranking[n].wins+=w}return json(res,{ok:true})}
 if(req.method==='POST'&&p==='/api/rooms'){const b=await body(req),c=code();rooms.set(c,{code:c,stage:b.stage||'random',players:[b.nick||'P1'],state:null,at:Date.now()});return json(res,rooms.get(c))}
 let m=p.match(/^\/api\/rooms\/(\w+)(\/join|\/state)?$/);
 if(m){const r=rooms.get(m[1]);if(!r)return json(res,{error:'sala nao encontrada'},404);
  if(req.method==='POST'&&m[2]==='/join'){const b=await body(req);if(r.players.length<2)r.players.push(b.nick||'P2')}
  if(req.method==='POST'&&m[2]==='/state'){r.state=await body(req);r.at=Date.now()}
  return json(res,r)}
 if(req.method==='POST'&&p==='/api/queue'){const b=await body(req);queue.push(b.nick||'P');return json(res,{waiting:queue.length})}
 if(req.method==='POST'&&p==='/api/tournaments'){const b=await body(req),c=code();tours.set(c,{code:c,players:[b.nick||'P1'],max:12});return json(res,tours.get(c))}
 m=p.match(/^\/api\/tournaments\/(\w+)(\/join)?$/);
 if(m){const t=tours.get(m[1]);if(!t)return json(res,{error:'campeonato nao encontrado'},404);
  if(req.method==='POST'&&m[2]){const b=await body(req);if(t.players.length<12)t.players.push(b.nick||'P')}return json(res,t)}
 if(!global._html){const parts=fs.readdirSync(__dirname).filter(f=>f.startsWith('jogo-parte')).sort();global._html=Buffer.concat(parts.map(f=>fs.readFileSync(path.join(__dirname,f))));global._gz=zlib.gzipSync(global._html)}
 if((req.headers['accept-encoding']||'').includes('gzip')){res.writeHead(200,{'Content-Type':'text/html; charset=utf-8','Content-Encoding':'gzip','Cache-Control':'public, max-age=3600'});res.end(global._gz)}
 else{res.writeHead(200,{'Content-Type':'text/html; charset=utf-8'});res.end(global._html)}
}).listen(PORT,()=>console.log('Queen of Fadas em',PORT));

EOF
CMD ["node","server.js"]
