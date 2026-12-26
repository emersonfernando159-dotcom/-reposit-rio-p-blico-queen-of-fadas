FROM node:20-alpine
WORKDIR /app
COPY . .
RUN cat > server.js <<'EOF'
// workspace/queen-of-fadas-hosting/online-v1070-build/main.ts
import * as http from "http";
import * as fs from "fs";
import * as path from "path";
import * as zlib from "zlib";
import * as crypto from "crypto";

// workspace/queen-of-fadas-hosting/online-v1070-build/stubs.ts
var defineAction = (def) => def;
var zProxy = new Proxy(function() {}, {
  get: (_t, prop) => {
    if (prop === "infer")
      return;
    return zProxy;
  },
  apply: () => zProxy
});
var z = zProxy;
var col = (table, key) => ({ table, key });
var eq = (c, v) => (row) => row[c.key] === v;
var ne = (c, v) => (row) => row[c.key] !== v;
var lt = (c, v) => (row) => row[c.key] < v;
var isNull = (c) => (row) => row[c.key] == null;
var and = (...ps) => (row) => ps.every((p) => p(row));
var asc = (c) => c;
var sql = (strings, ...vals) => strings.reduce((acc, s, i) => acc + s + (vals[i] ?? ""), "");
function table(name, cols) {
  const t = { __name: name, __rows: [] };
  for (const c of cols)
    t[c] = col(name, c);
  return t;
}
var schema = {
  rooms: table("rooms", ["code", "phase", "p1Id", "p1Name", "p1Char", "p2Id", "p2Name", "p2Char", "state", "p1Seen", "p2Seen", "createdAt", "updatedAt"]),
  tournaments: table("tournaments", ["code", "phase", "state", "createdAt", "updatedAt"]),
  onlineResults: table("onlineResults", ["matchKey", "p1Char", "p2Char", "winnerChar", "winnerSide", "arena", "createdAt"]),
  matchQueue: table("matchQueue", ["playerId", "name", "roomCode", "createdAt", "seenAt", "proposalWith", "proposalAt", "accepted", "declined", "notice"]),
  storyRecords: table("storyRecords", ["id", "name", "char", "totalMs", "createdAt"]),
  charPicks: table("charPicks", ["char", "picks", "updatedAt"]),
  stagePicks: table("stagePicks", ["stage", "picks", "updatedAt"])
};
function makeDb() {
  return {
    select() {
      let tbl, pred = () => true, order = [], lim = Infinity;
      const q = {
        from(t) {
          tbl = t;
          return q;
        },
        where(p) {
          pred = p;
          return q;
        },
        orderBy(...cs) {
          order = cs;
          return q;
        },
        limit(n) {
          lim = n;
          let rows = tbl.__rows.filter(pred);
          if (order.length)
            rows = [...rows].sort((a, b) => {
              for (const c of order) {
                if (a[c.key] < b[c.key])
                  return -1;
                if (a[c.key] > b[c.key])
                  return 1;
              }
              return 0;
            });
          return rows.slice(0, lim);
        },
        then(res, rej) {
          try {
            let rows = tbl.__rows.filter(pred);
            if (order.length)
              rows = [...rows].sort((a, b) => {
                for (const c of order) {
                  if (a[c.key] < b[c.key])
                    return -1;
                  if (a[c.key] > b[c.key])
                    return 1;
                }
                return 0;
              });
            res(rows.slice(0, lim));
          } catch (e) {
            rej(e);
          }
        }
      };
      return q;
    },
    insert(tbl) {
      return {
        values(v) {
          let inserted = false;
          const doInsert = () => {
            if (!inserted) {
              inserted = true;
              tbl.__rows.push({ ...v });
            }
          };
          const pk0 = tbl.__name === "onlineResults" ? "matchKey" : tbl.__name === "matchQueue" ? "playerId" : tbl.__name === "charPicks" ? "char" : tbl.__name === "stagePicks" ? "stage" : "code";
          const existing0 = tbl.__rows.find((r) => r[pk0] === v[pk0]);
          if (!existing0 || tbl.__name !== "onlineResults" && tbl.__name !== "charPicks" && tbl.__name !== "stagePicks")
            doInsert();
          return {
            onConflictDoUpdate(opts) {
              if (existing0) {
                for (const k of Object.keys(opts.set)) {
                  const val = opts.set[k];
                  if (typeof val === "string" && /\+ 1/.test(val))
                    existing0[k] = (existing0[k] ?? 0) + 1;
                  else
                    existing0[k] = val;
                }
              } else
                doInsert();
              return Promise.resolve();
            },
            onConflictDoNothing() {
              const pk = tbl.__name === "onlineResults" ? "matchKey" : tbl.__name === "matchQueue" ? "playerId" : "code";
              if (!tbl.__rows.some((r) => r[pk] === v[pk]))
                doInsert();
              return Promise.resolve();
            },
            then(res) {
              doInsert();
              res(undefined);
            }
          };
        }
      };
    },
    update(tbl) {
      return {
        set(patch) {
          return {
            where(pred) {
              const hit = [];
              for (const r of tbl.__rows)
                if (pred(r)) {
                  Object.assign(r, patch);
                  hit.push(r);
                }
              return {
                returning(cols) {
                  return Promise.resolve(hit.map((r) => {
                    const o = {};
                    for (const k of Object.keys(cols))
                      o[k] = r[cols[k].key];
                    return o;
                  }));
                },
                then(res) {
                  res(undefined);
                }
              };
            }
          };
        }
      };
    },
    delete(tbl) {
      return {
        where(pred) {
          tbl.__rows = tbl.__rows.filter((r) => !pred(r));
          return Promise.resolve();
        }
      };
    },
    all(query) {
      if (/FROM story_records/.test(query)) {
        const srows = schema.storyRecords.__rows;
        const dup = query.match(/WHERE name = (.+) AND char = (\S+) AND total_ms = (\d+)/);
        if (dup) {
          return [{ n: srows.filter((r) => r.name === dup[1] && r.char === dup[2] && Number(r.totalMs) === Number(dup[3])).length }];
        }
        const m = query.match(/total_ms < (\d+)/);
        return [{ n: m ? srows.filter((r) => r.totalMs < Number(m[1])).length : srows.length }];
      }
      const rows = schema.onlineResults.__rows;
      if (/SELECT arena/.test(query)) {
        const byArena = new Map;
        for (const r of rows)
          if (r.arena != null)
            byArena.set(r.arena, (byArena.get(r.arena) ?? 0) + 1);
        return [...byArena.entries()].map(([arena, n]) => ({ arena, n }));
      }
      if (/COUNT\(\*\) AS n/.test(query))
        return [{ n: rows.length }];
      const by = new Map;
      for (const r of rows) {
        for (const [char, won] of [[r.p1Char, r.winnerSide === 0 ? 1 : 0], [r.p2Char, r.winnerSide === 1 ? 1 : 0]]) {
          const e = by.get(char) ?? { char, matches: 0, wins: 0 };
          e.matches++;
          e.wins += won;
          by.set(char, e);
        }
      }
      return [...by.values()];
    }
  };
}

// workspace/queen-of-fadas-hosting/online-v1070-build/actions.ts
var CHARS = ["imperatriz", "maik", "mathrussa", "murix", "renee", "neitan", "fasha", "caos"];
var STAGE_CHOICES = ["rua", "bar", "halloween", "trono", "trono-caos", "suzano", "academia", "praia", "vila", "carnaval", "floresta", "random"];
var STAGE_IDS = ["rua", "bar", "halloween", "trono", "suzano", "academia", "praia", "vila", "carnaval", "floresta"];
var STAGE_PICK_IDS = [...STAGE_IDS, "trono-caos"];
var resolveArena = (choice) => choice === "random" ? STAGE_IDS[Math.floor(Math.random() * STAGE_IDS.length)] : choice;
var ATTACKS = {
  lp: { dmg: 4, cooldown: 380, range: 190, cost: 0 },
  lp2: { dmg: 4, cooldown: 200, range: 200, cost: 0 },
  lp3: { dmg: 6, cooldown: 240, range: 210, cost: 0 },
  hp: { dmg: 9, cooldown: 600, range: 205, cost: 0 },
  lk: { dmg: 5, cooldown: 450, range: 225, cost: 0 },
  hk: { dmg: 9, cooldown: 380, range: 165, cost: 0 },
  hk2: { dmg: 7, cooldown: 220, range: 178, cost: 0 },
  hk3: { dmg: 9, cooldown: 260, range: 188, cost: 0 },
  sweep: { dmg: 7, cooldown: 700, range: 155, cost: 0 },
  special: { dmg: 16, cooldown: 1400, range: 1e5, cost: 0 },
  freeze: { dmg: 8, cooldown: 1400, range: 1e5, cost: 0 },
  kissStart: { dmg: 0, cooldown: 3000, range: 1e5, cost: 100 },
  kiss: { dmg: 26, cooldown: 3000, range: 1e5, cost: 0 },
  kissBlock: { dmg: 2, cooldown: 3000, range: 1e5, cost: 0, chip: true },
  rainStart: { dmg: 0, cooldown: 3000, range: 1e5, cost: 100 },
  rain: { dmg: 3, cooldown: 100, range: 1e5, cost: 0 },
  rainBlock: { dmg: 1, cooldown: 100, range: 1e5, cost: 0, chip: true },
  gardenStart: { dmg: 0, cooldown: 3000, range: 1e5, cost: 100 },
  thorn: { dmg: 4, cooldown: 480, range: 1e5, cost: 0 },
  thornBlock: { dmg: 1, cooldown: 480, range: 1e5, cost: 0, chip: true },
  flake: { dmg: 10, cooldown: 1800, range: 1e5, cost: 0 },
  seed: { dmg: 3, cooldown: 180, range: 1e5, cost: 0 },
  maxStart: { dmg: 0, cooldown: 3000, range: 1e5, cost: 300 },
  sphere: { dmg: 4, cooldown: 120, range: 1e5, cost: 0 },
  sphereBoom: { dmg: 13, cooldown: 3000, range: 1e5, cost: 0 },
  rushHit: { dmg: 5, cooldown: 240, range: 1e5, cost: 0 },
  rushBoom: { dmg: 13, cooldown: 3000, range: 1e5, cost: 0 },
  rushBlock: { dmg: 3, cooldown: 3000, range: 1e5, cost: 0, chip: true },
  vineBite: { dmg: 6, cooldown: 300, range: 1e5, cost: 0 },
  vineSpit: { dmg: 7, cooldown: 3000, range: 1e5, cost: 0 },
  vineBlock: { dmg: 3, cooldown: 3000, range: 1e5, cost: 0, chip: true },
  teleportStart: { dmg: 0, cooldown: 800, range: 1e5, cost: 0 },
  mirrorLaunch: { dmg: 0, cooldown: 2600, range: 1e5, cost: 0 },
  gust: { dmg: 7, cooldown: 1400, range: 1e5, cost: 0 },
  whirlwind: { dmg: 2, cooldown: 560, range: 1e5, cost: 0 },
  whirlwindBlock: { dmg: 2, cooldown: 2600, range: 1e5, cost: 0, chip: true },
  channelStart: { dmg: 0, cooldown: 3000, range: 1e5, cost: 100 },
  beam1: { dmg: 16, cooldown: 3000, range: 1e5, cost: 0 },
  beam2: { dmg: 21, cooldown: 3000, range: 1e5, cost: 0 },
  beam3: { dmg: 26, cooldown: 3000, range: 1e5, cost: 0 },
  beam4: { dmg: 32, cooldown: 3000, range: 1e5, cost: 0 },
  beam5: { dmg: 40, cooldown: 3000, range: 1e5, cost: 0 },
  stormHit: { dmg: 4, cooldown: 300, range: 1e5, cost: 0 },
  stormBlock: { dmg: 1, cooldown: 300, range: 1e5, cost: 0, chip: true },
  stormReflect: { dmg: 16, cooldown: 3000, range: 1e5, cost: 0 },
  crystalPath: { dmg: 12, cooldown: 1400, range: 1e5, cost: 0 },
  pillar: { dmg: 11, cooldown: 240, range: 1e5, cost: 0 },
  pillarBlock: { dmg: 1, cooldown: 240, range: 1e5, cost: 0, chip: true },
  laserStart: { dmg: 0, cooldown: 3000, range: 1e5, cost: 100 },
  laserHit: { dmg: 24, cooldown: 3000, range: 1e5, cost: 0 },
  laserBlock: { dmg: 3, cooldown: 3000, range: 1e5, cost: 0, chip: true },
  dragonHit: { dmg: 9, cooldown: 300, range: 1e5, cost: 0 },
  dragonBlock: { dmg: 2, cooldown: 300, range: 1e5, cost: 0, chip: true },
  bubble1: { dmg: 5, cooldown: 1200, range: 1e5, cost: 0 },
  bubble2: { dmg: 5, cooldown: 1200, range: 1e5, cost: 0 },
  bubble3: { dmg: 5, cooldown: 1200, range: 1e5, cost: 0 },
  bigbubble: { dmg: 8, cooldown: 2600, range: 1e5, cost: 0 },
  icecream: { dmg: 9, cooldown: 2200, range: 1e5, cost: 0 },
  froppyStart: { dmg: 0, cooldown: 3000, range: 1e5, cost: 100 },
  slime: { dmg: 3, cooldown: 1600, range: 1e5, cost: 0 },
  slimePoison: { dmg: 1, cooldown: 600, range: 1e5, cost: 0 },
  froppyTornado: { dmg: 12, cooldown: 3400, range: 1e5, cost: 0 },
  chaosStart: { dmg: 0, cooldown: 3000, range: 1e5, cost: 100 },
  chaosSphere: { dmg: 14, cooldown: 1400, range: 1e5, cost: 0 },
  chaosSphereBlock: { dmg: 2, cooldown: 1400, range: 1e5, cost: 0, chip: true },
  chaosBoom: { dmg: 18, cooldown: 1400, range: 1e5, cost: 0 },
  chaosBoomBlock: { dmg: 3, cooldown: 1400, range: 1e5, cost: 0, chip: true },
  chaosServant: { dmg: 11, cooldown: 2200, range: 1e5, cost: 0 },
  chaosServantBlock: { dmg: 2, cooldown: 2200, range: 1e5, cost: 0, chip: true },
  chaosClone: { dmg: 13, cooldown: 700, range: 1e5, cost: 0 },
  chaosCloneBlock: { dmg: 3, cooldown: 700, range: 1e5, cost: 0, chip: true },
  chaosParalyze: { dmg: 6, cooldown: 3000, range: 1e5, cost: 0 },
  chaosDrag: { dmg: 4, cooldown: 3000, range: 1e5, cost: 0 },
  chaosSpecialSphere: { dmg: 15, cooldown: 3000, range: 1e5, cost: 0 },
  chaosSpecialBlock: { dmg: 3, cooldown: 3000, range: 1e5, cost: 0, chip: true },
  chaosMaxHit: { dmg: 1, cooldown: 60, range: 1e5, cost: 0 },
  chaosMaxBoom: { dmg: 13, cooldown: 3000, range: 1e5, cost: 0 },
  chaosMaxBlock: { dmg: 4, cooldown: 3000, range: 1e5, cost: 0, chip: true },
  fashaStart: { dmg: 0, cooldown: 3000, range: 1e5, cost: 100 },
  verri: { dmg: 12, cooldown: 1400, range: 1e5, cost: 0 },
  verriBlock: { dmg: 2, cooldown: 1400, range: 1e5, cost: 0, chip: true },
  darkorb: { dmg: 13, cooldown: 2000, range: 1e5, cost: 0 },
  darkorbBlock: { dmg: 2, cooldown: 2000, range: 1e5, cost: 0, chip: true },
  verriBoom: { dmg: 22, cooldown: 3000, range: 1e5, cost: 0 },
  verriBoomBlock: { dmg: 3, cooldown: 3000, range: 1e5, cost: 0, chip: true },
  fashaBeam: { dmg: 14, cooldown: 800, range: 1e5, cost: 0 },
  fashaBeamBlock: { dmg: 2, cooldown: 800, range: 1e5, cost: 0, chip: true },
  fashaBirdMeter: { dmg: 0, cooldown: 310, range: 1e5, cost: 0 },
  fashaParalyze: { dmg: 5, cooldown: 2400, range: 1e5, cost: 0 },
  fashaParalyzeBlock: { dmg: 1, cooldown: 2400, range: 1e5, cost: 0, chip: true }
};
var CHAIN = new Set(["lp", "lp2", "lp3", "hk", "hk2", "hk3"]);
var COMBO_SCALING = [1, 0.9, 0.8, 0.65, 0.55, 0.45];
var RANGED = new Set(["special", "freeze", "kissStart", "kiss", "kissBlock", "rainStart", "rain", "rainBlock", "gardenStart", "thorn", "thornBlock", "flake", "seed", "maxStart", "sphere", "sphereBoom", "rushHit", "rushBoom", "rushBlock", "vineBite", "vineSpit", "vineBlock", "gust", "whirlwind", "whirlwindBlock", "channelStart", "beam1", "beam2", "beam3", "beam4", "beam5", "stormHit", "stormBlock", "stormReflect", "crystalPath", "pillar", "pillarBlock", "laserStart", "laserHit", "laserBlock", "dragonHit", "dragonBlock", "bubble1", "bubble2", "bubble3", "bigbubble", "icecream", "froppyStart", "slime", "slimePoison", "froppyTornado", "chaosStart", "chaosSphere", "chaosSphereBlock", "chaosBoom", "chaosBoomBlock", "chaosServant", "chaosServantBlock", "chaosClone", "chaosCloneBlock", "chaosParalyze", "chaosDrag", "chaosSpecialSphere", "chaosSpecialBlock", "chaosMaxHit", "chaosMaxBoom", "chaosMaxBlock", "fashaStart", "verri", "verriBlock", "darkorb", "darkorbBlock", "verriBoom", "verriBoomBlock", "fashaBeam", "fashaBeamBlock", "fashaParalyze", "fashaParalyzeBlock", "fashaBirdMeter"]);
var HEAVY = new Set(["hp", "hk", "hk3", "sweep", "special", "freeze", "gust", "beam3", "beam4", "beam5", "crystalPath", "pillar", "laserHit", "dragonHit", "icecream"]);
var PHYSICAL = new Set(["lp", "lp2", "lp3", "hp", "lk", "hk", "hk2", "hk3", "sweep"]);
var DODGEABLE = new Set(["special", "freeze", "kiss", "kissBlock", "rain", "rainBlock", "thorn", "thornBlock", "flake", "seed", "sphere", "sphereBoom", "rushHit", "rushBoom", "rushBlock", "vineBite", "vineSpit", "vineBlock", "gust", "whirlwind", "whirlwindBlock", "beam1", "beam2", "beam3", "beam4", "beam5", "stormHit", "stormBlock", "crystalPath", "pillar", "pillarBlock", "laserHit", "laserBlock", "dragonHit", "dragonBlock", "bubble1", "bubble2", "bubble3", "bigbubble", "icecream", "slime", "froppyTornado", "chaosStart", "chaosSphere", "chaosSphereBlock", "chaosBoom", "chaosBoomBlock", "chaosServant", "chaosServantBlock", "chaosClone", "chaosCloneBlock", "chaosParalyze", "chaosDrag", "chaosSpecialSphere", "chaosSpecialBlock", "chaosMaxHit", "chaosMaxBoom", "chaosMaxBlock", "verri", "verriBlock", "darkorb", "darkorbBlock", "verriBoom", "verriBoomBlock", "fashaBeam", "fashaBeamBlock", "fashaParalyze", "fashaParalyzeBlock"]);
var ULT_START = new Set(["kissStart", "rainStart", "gardenStart", "maxStart", "channelStart", "laserStart", "froppyStart", "chaosStart", "fashaStart"]);
var ULT_DMG = new Set(["kiss", "kissBlock", "rain", "rainBlock", "thorn", "thornBlock", "sphere", "sphereBoom", "rushHit", "rushBoom", "rushBlock", "vineBite", "vineSpit", "vineBlock", "beam1", "beam2", "beam3", "beam4", "beam5", "stormHit", "stormBlock", "stormReflect", "whirlwind", "laserHit", "laserBlock", "dragonHit", "dragonBlock", "slime", "froppyTornado", "chaosStart", "chaosSphere", "chaosSphereBlock", "chaosBoom", "chaosBoomBlock", "chaosServant", "chaosServantBlock", "chaosClone", "chaosCloneBlock", "chaosParalyze", "chaosDrag", "chaosSpecialSphere", "chaosSpecialBlock", "chaosMaxHit", "chaosMaxBoom", "chaosMaxBlock", "verriBoom", "verriBoomBlock", "fashaBeam", "fashaBeamBlock"]);
var ROUND_MS = 60000;
var DISCONNECT_MS = 12000;
function freshState() {
  return {
    hp: [100, 100],
    meter: [0, 0],
    wins: [0, 0],
    round: 1,
    roundStartAt: 0,
    phaseEndsAt: 0,
    snap: [null, null],
    lastHitAt: [{}, {}],
    winner: null,
    roundWinner: null,
    endReason: null,
    rematch: [false, false],
    frozenUntil: [0, 0],
    slowedUntil: [0, 0],
    trappedUntil: [0, 0],
    paralyzedUntil: [0, 0],
    chainCount: [0, 0],
    chainAt: [0, 0],
    physCount: [0, 0],
    physAt: [0, 0],
    protectedUntil: [0, 0],
    protectedKind: [null, null],
    juggleUsed: [false, false],
    followUpUntil: [0, 0],
    dodgeUntil: [0, 0],
    dodgeSeq: [-1, -1],
    matchUid: null,
    resultRecorded: false,
    rtc: { v: 0, offer: null, answer: null, offerSid: null, answerSid: null },
    dialogueDone: [false, false],
    dialoguePending: false,
    outfits: [0, 0],
    stage: "random",
    arena: null,
    version: 1
  };
}
var snapSchema = z.object({
  x: z.number(),
  y: z.number(),
  vx: z.number(),
  vy: z.number(),
  facing: z.number(),
  action: z.string().max(16),
  actionSeq: z.number().int(),
  crouch: z.boolean(),
  block: z.boolean(),
  at: z.number(),
  seq: z.number().int().optional(),
  combo: z.number().int().min(0).max(999).optional(),
  aimX: z.number().optional(),
  aimSeq: z.number().int().optional()
});
var rtcSchema = z.object({
  v: z.number().int(),
  offer: z.string().nullable(),
  answer: z.string().nullable(),
  offerSid: z.string().nullable(),
  answerSid: z.string().nullable()
});
var emptyRtc = () => ({ v: 0, offer: null, answer: null, offerSid: null, answerSid: null });
var syncViewSchema = z.object({
  v: z.number().int(),
  now: z.number(),
  phase: z.string(),
  hp: z.array(z.number()),
  meter: z.array(z.number()),
  wins: z.array(z.number()),
  round: z.number().int(),
  start: z.number(),
  ends: z.number(),
  foe: snapSchema.nullable(),
  winner: z.number().nullable(),
  roundWinner: z.number().nullable(),
  endReason: z.string().nullable(),
  rematch: z.array(z.boolean()),
  frozen: z.array(z.number()),
  slowed: z.array(z.number()),
  trapped: z.array(z.number()),
  paralyzed: z.array(z.number()),
  prot: z.array(z.number()),
  protKind: z.array(z.string().nullable()),
  arena: z.string().nullable(),
  rtc: rtcSchema.nullable(),
  waited: z.number()
});
function syncView(row, state, you, now, opts = {}) {
  return {
    v: state.version,
    now,
    phase: row.phase,
    hp: state.hp,
    meter: state.meter,
    wins: state.wins,
    round: state.round,
    start: state.roundStartAt,
    ends: state.phaseEndsAt,
    foe: state.snap[1 - you] ?? null,
    winner: state.winner,
    roundWinner: state.roundWinner,
    endReason: state.endReason,
    rematch: state.rematch,
    frozen: state.frozenUntil,
    slowed: state.slowedUntil,
    trapped: state.trappedUntil ?? [0, 0],
    paralyzed: state.paralyzedUntil ?? [0, 0],
    prot: state.protectedUntil,
    protKind: state.protectedKind,
    arena: state.arena,
    rtc: opts.rtc ? state.rtc ?? emptyRtc() : null,
    waited: opts.waited ?? 0
  };
}
var roomViewSchema = z.object({
  code: z.string(),
  phase: z.string(),
  you: z.number().int(),
  serverNow: z.number(),
  players: z.array(z.object({
    name: z.string(),
    char: z.string().nullable(),
    outfit: z.number().int(),
    connected: z.boolean()
  }).nullable()),
  hp: z.array(z.number()),
  meter: z.array(z.number()),
  wins: z.array(z.number()),
  round: z.number().int(),
  roundStartAt: z.number(),
  phaseEndsAt: z.number(),
  snap: z.array(snapSchema.nullable()),
  winner: z.number().nullable(),
  roundWinner: z.number().nullable(),
  endReason: z.string().nullable(),
  rematch: z.array(z.boolean()),
  frozenUntil: z.array(z.number()),
  slowedUntil: z.array(z.number()),
  trappedUntil: z.array(z.number()),
  paralyzedUntil: z.array(z.number()),
  protectedUntil: z.array(z.number()),
  protectedKind: z.array(z.string().nullable()),
  stage: z.string(),
  arena: z.string().nullable(),
  rtc: rtcSchema,
  version: z.number().int()
});
function parseState(row) {
  try {
    return { ...freshState(), ...JSON.parse(row.state) };
  } catch {
    return freshState();
  }
}
function view(row, state, you, now) {
  const outfits = state.outfits ?? [0, 0];
  const player = (name, char, outfit, seen) => name == null ? null : { name, char, outfit, connected: seen != null && now - seen < DISCONNECT_MS };
  return {
    code: row.code,
    phase: row.phase,
    you,
    serverNow: now,
    players: [
      player(row.p1Name, row.p1Char, outfits[0] ?? 0, row.p1Seen),
      player(row.p2Name, row.p2Char, outfits[1] ?? 0, row.p2Seen)
    ],
    hp: state.hp,
    meter: state.meter,
    wins: state.wins,
    round: state.round,
    roundStartAt: state.roundStartAt,
    phaseEndsAt: state.phaseEndsAt,
    snap: state.snap,
    winner: state.winner,
    roundWinner: state.roundWinner,
    endReason: state.endReason,
    rematch: state.rematch,
    frozenUntil: state.frozenUntil,
    slowedUntil: state.slowedUntil,
    trappedUntil: state.trappedUntil ?? [0, 0],
    paralyzedUntil: state.paralyzedUntil ?? [0, 0],
    protectedUntil: state.protectedUntil,
    protectedKind: state.protectedKind,
    stage: state.stage,
    arena: state.arena,
    rtc: you === -1 ? emptyRtc() : state.rtc ?? emptyRtc(),
    version: state.version
  };
}
async function saveRoom(ctx, row, state, patch = {}, opts = {}) {
  const now = Date.now();
  state.version += 1;
  const serialized = JSON.stringify(state);
  await ctx.db().update(schema.rooms).set({ ...patch, state: serialized, updatedAt: now }).where(eq(schema.rooms.code, row.code));
  Object.assign(row, patch, { state: serialized, updatedAt: now });
  if (opts.invalidate !== false)
    ctx.invalidateQueries();
}
function makeMatchUid() {
  return `m-${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 10)}`;
}
async function recordOnlineResult(ctx, row, state) {
  if (state.resultRecorded || state.winner == null || !row.p1Char || !row.p2Char)
    return;
  const matchKey = state.matchUid ?? `legado:${row.code}:${row.createdAt}`;
  await ctx.db().insert(schema.onlineResults).values({
    matchKey,
    p1Char: row.p1Char,
    p2Char: row.p2Char,
    winnerChar: state.winner === 0 ? row.p1Char : row.p2Char,
    winnerSide: state.winner,
    arena: state.arena,
    createdAt: Date.now()
  }).onConflictDoNothing();
  state.resultRecorded = true;
}
async function evaluate(ctx, row, state) {
  const now = Date.now();
  if (row.phase === "round_end" && now >= state.phaseEndsAt) {
    state.hp = [100, 100];
    state.frozenUntil = [0, 0];
    state.slowedUntil = [0, 0];
    state.trappedUntil = [0, 0];
    state.paralyzedUntil = [0, 0];
    state.physCount = [0, 0];
    state.physAt = [0, 0];
    state.protectedUntil = [0, 0];
    state.protectedKind = [null, null];
    state.juggleUsed = [false, false];
    state.followUpUntil = [0, 0];
    state.chainCount = [0, 0];
    state.chainAt = [0, 0];
    if (state.endReason !== "draw")
      state.round += 1;
    state.roundWinner = null;
    state.endReason = null;
    state.snap = [null, null];
    state.roundStartAt = now + 2400;
    await saveRoom(ctx, row, state, { phase: "fight" });
    return;
  }
  if (row.phase === "fight" && state.roundStartAt > 0 && now > state.roundStartAt + ROUND_MS) {
    if (Math.abs((state.hp[0] ?? 0) - (state.hp[1] ?? 0)) < 0.01) {
      state.roundWinner = null;
      state.endReason = "draw";
      state.phaseEndsAt = now + 3400;
      await saveRoom(ctx, row, state, { phase: "round_end" });
    } else {
      const winner = (state.hp[0] ?? 0) > (state.hp[1] ?? 0) ? 0 : 1;
      await endRound(ctx, row, state, winner, "time");
    }
    return;
  }
  if ((row.phase === "select" || row.phase === "fight" || row.phase === "round_end") && row.p2Id) {
    const seen = [row.p1Seen, row.p2Seen ?? 0];
    for (const i of [0, 1]) {
      const other = 1 - i;
      if (now - (seen[i] ?? 0) > DISCONNECT_MS && now - (seen[other] ?? 0) < DISCONNECT_MS) {
        state.winner = other;
        state.endReason = "disconnect";
        if (row.phase === "fight" || row.phase === "round_end") {
          await recordOnlineResult(ctx, row, state);
        }
        await saveRoom(ctx, row, state, { phase: "finished" });
        return;
      }
    }
  }
}
async function endRound(ctx, row, state, winner, reason) {
  const now = Date.now();
  state.wins[winner] = (state.wins[winner] ?? 0) + 1;
  state.roundWinner = winner;
  state.endReason = reason;
  if ((state.wins[winner] ?? 0) >= 2) {
    state.winner = winner;
    await recordOnlineResult(ctx, row, state);
    await saveRoom(ctx, row, state, { phase: "finished" });
  } else {
    const perfect = reason === "ko" && (state.hp[winner] ?? 0) >= 99.99;
    state.phaseEndsAt = now + (perfect ? 6200 : 5100);
    await saveRoom(ctx, row, state, { phase: "round_end" });
  }
}
async function loadRoom(ctx, code, playerId, opts = {}) {
  const db = ctx.db();
  const rows = await db.select().from(schema.rooms).where(eq(schema.rooms.code, code)).limit(1);
  const row = rows[0];
  if (!row)
    throw new Error("Sala não encontrada. Confira o código.");
  const you = row.p1Id === playerId ? 0 : row.p2Id === playerId ? 1 : -1;
  if (you < 0)
    throw new Error("Você não está nesta sala.");
  const now = Date.now();
  const patch = you === 0 ? { p1Seen: now } : { p2Seen: now };
  if (opts.touch !== false) {
    await db.update(schema.rooms).set(patch).where(eq(schema.rooms.code, code));
  }
  Object.assign(row, patch);
  const state = parseState(row);
  await evaluate(ctx, row, state);
  return { row, state, you };
}
var sleep = (ms) => new Promise((r) => setTimeout(r, ms));
async function reloadRoom(ctx, code) {
  const rows = await ctx.db().select().from(schema.rooms).where(eq(schema.rooms.code, code)).limit(1);
  const row = rows[0];
  if (!row)
    return null;
  return { row, state: parseState(row) };
}
function makeCode() {
  const alphabet = "ABCDEFGHJKMNPQRSTUVWXYZ23456789";
  let code = "";
  for (let i = 0;i < 6; i++)
    code += alphabet[Math.floor(Math.random() * alphabet.length)];
  return code;
}
async function createRoomRow(ctx, p1Id, p1Name, p2, stage) {
  const db = ctx.db();
  const now = Date.now();
  await db.delete(schema.rooms).where(lt(schema.rooms.updatedAt, now - 2 * 60 * 60 * 1000));
  for (let attempt = 0;attempt < 8; attempt++) {
    const code = makeCode();
    const existing = await db.select().from(schema.rooms).where(eq(schema.rooms.code, code)).limit(1);
    if (existing.length)
      continue;
    const row = {
      code,
      phase: p2 ? "select" : "waiting",
      p1Id,
      p1Name,
      p1Char: null,
      p2Id: p2?.id ?? null,
      p2Name: p2?.name ?? null,
      p2Char: null,
      state: JSON.stringify({ ...freshState(), stage: stage ?? "random" }),
      p1Seen: now,
      p2Seen: p2 ? now : null,
      createdAt: now,
      updatedAt: now
    };
    await db.insert(schema.rooms).values(row);
    ctx.invalidateQueries();
    return row;
  }
  throw new Error("Não consegui criar a sala agora. Tente de novo.");
}
var TOURNAMENT_MAX = 12;
var MATCH_SELECT_TIMEOUT_MS = 180000;
function freshTState(hostId, hostName) {
  return {
    hostId,
    players: [{ id: hostId, name: hostName, seenAt: Date.now(), eliminated: false, left: false }],
    matches: [],
    size: 0,
    champion: null,
    championChar: null,
    version: 1
  };
}
function parseTState(row) {
  try {
    const raw = JSON.parse(row.state);
    return {
      hostId: raw.hostId ?? "",
      players: raw.players ?? [],
      matches: raw.matches ?? [],
      size: raw.size ?? 0,
      champion: raw.champion ?? null,
      championChar: raw.championChar ?? null,
      version: raw.version ?? 1
    };
  } catch {
    return freshTState("", "");
  }
}
var tournamentViewSchema = z.object({
  code: z.string(),
  phase: z.string(),
  you: z.number().int(),
  host: z.number().int(),
  serverNow: z.number(),
  players: z.array(z.object({
    name: z.string(),
    connected: z.boolean(),
    eliminated: z.boolean(),
    left: z.boolean()
  })),
  matches: z.array(z.object({
    id: z.string(),
    round: z.number().int(),
    slot: z.number().int(),
    p1: z.number().int().nullable(),
    p2: z.number().int().nullable(),
    roomCode: z.string().nullable(),
    winner: z.number().int().nullable(),
    winnerChar: z.string().nullable(),
    status: z.string(),
    roomPhase: z.string().nullable()
  })),
  size: z.number().int(),
  champion: z.number().int().nullable(),
  championChar: z.string().nullable(),
  version: z.number().int()
});
function tView(row, state, you, roomPhases, roomConnected) {
  const now = Date.now();
  return {
    code: row.code,
    phase: row.phase,
    you,
    host: state.players.findIndex((p) => p.id === state.hostId),
    serverNow: now,
    players: state.players.map((p, i) => ({
      name: p.name,
      connected: !p.left && (now - p.seenAt < 15000 || roomConnected.has(i)),
      eliminated: p.eliminated,
      left: p.left
    })),
    matches: state.matches.map((m) => ({
      id: m.id,
      round: m.round,
      slot: m.slot,
      p1: m.p1,
      p2: m.p2,
      roomCode: m.roomCode,
      winner: m.winner,
      winnerChar: m.winnerChar,
      status: m.status,
      roomPhase: roomPhases.get(m.id) ?? null
    })),
    size: state.size,
    champion: state.champion,
    championChar: state.championChar,
    version: state.version
  };
}
async function saveTournament(ctx, row, state, opts = {}) {
  state.version += 1;
  const now = Date.now();
  await ctx.db().update(schema.tournaments).set({ phase: row.phase, state: JSON.stringify(state), updatedAt: now }).where(eq(schema.tournaments.code, row.code));
  row.state = JSON.stringify(state);
  row.updatedAt = now;
  if (opts.invalidate !== false)
    ctx.invalidateQueries();
}
function completeTMatch(state, match, winner, winnerChar) {
  match.status = "done";
  match.winner = winner;
  match.winnerChar = winnerChar;
  const loser = match.p1 === winner ? match.p2 : match.p1;
  if (loser != null && state.players[loser])
    state.players[loser].eliminated = true;
}
async function evaluateTournament(ctx, row, state) {
  const roomPhases = new Map;
  const roomConnected = new Set;
  let changed = false;
  if (row.phase === "lobby")
    return { roomPhases, roomConnected, changed };
  const db = ctx.db();
  const totalRounds = state.size >= 2 ? Math.round(Math.log2(state.size)) : 0;
  for (let iter = 0;iter < 24; iter++) {
    let iterChanged = false;
    for (const match of state.matches) {
      if (match.status === "ready" && match.roomCode && match.p1 != null && match.p2 != null) {
        const rows = await db.select().from(schema.rooms).where(eq(schema.rooms.code, match.roomCode)).limit(1);
        const roomRow = rows[0];
        if (!roomRow) {
          match.roomCode = null;
          iterChanged = true;
        } else {
          const roomState = parseState(roomRow);
          await evaluate(ctx, roomRow, roomState);
          roomPhases.set(match.id, roomRow.phase);
          const now = Date.now();
          if (now - roomRow.p1Seen < DISCONNECT_MS)
            roomConnected.add(match.p1);
          if (roomRow.p2Seen != null && now - roomRow.p2Seen < DISCONNECT_MS)
            roomConnected.add(match.p2);
          const leftSide = state.players[match.p1]?.left ? 0 : state.players[match.p2]?.left ? 1 : -1;
          if (roomRow.phase === "finished" && roomState.winner != null) {
            const winner = roomState.winner === 0 ? match.p1 : match.p2;
            completeTMatch(state, match, winner, roomState.winner === 0 ? roomRow.p1Char : roomRow.p2Char);
            iterChanged = true;
          } else if (leftSide >= 0 && roomRow.phase !== "finished") {
            const winnerSide = 1 - leftSide;
            roomState.winner = winnerSide;
            roomState.endReason = "leave";
            if (roomRow.phase === "fight" || roomRow.phase === "round_end") {
              await recordOnlineResult(ctx, roomRow, roomState);
            }
            await saveRoom(ctx, roomRow, roomState, { phase: "finished" });
            roomPhases.set(match.id, "finished");
            completeTMatch(state, match, winnerSide === 0 ? match.p1 : match.p2, winnerSide === 0 ? roomRow.p1Char : roomRow.p2Char);
            iterChanged = true;
          } else if (roomRow.phase === "select" && now - roomRow.createdAt > MATCH_SELECT_TIMEOUT_MS) {
            const p1Ready = !!roomRow.p1Char;
            const p2Ready = !!roomRow.p2Char;
            const p1Here = now - roomRow.p1Seen < 30000;
            const p2Here = roomRow.p2Seen != null && now - roomRow.p2Seen < 30000;
            const winnerSide = p1Ready !== p2Ready ? p1Ready ? 0 : 1 : p1Here !== p2Here ? p1Here ? 0 : 1 : 0;
            roomState.winner = winnerSide;
            roomState.endReason = "disconnect";
            await saveRoom(ctx, roomRow, roomState, { phase: "finished" });
            roomPhases.set(match.id, "finished");
            completeTMatch(state, match, winnerSide === 0 ? match.p1 : match.p2, winnerSide === 0 ? roomRow.p1Char : roomRow.p2Char);
            iterChanged = true;
          }
        }
      }
      if (match.status === "ready" && !match.roomCode && match.p1 != null && match.p2 != null && (state.players[match.p1]?.left || state.players[match.p2]?.left)) {
        const winner = state.players[match.p1]?.left ? match.p2 : match.p1;
        completeTMatch(state, match, winner, null);
        iterChanged = true;
      }
      if ((match.status === "done" || match.status === "bye") && !match.placed && match.winner != null) {
        match.placed = true;
        iterChanged = true;
        if (match.round >= totalRounds - 1) {
          state.champion = match.winner;
          state.championChar = match.winnerChar;
          row.phase = "finished";
        } else {
          const next = state.matches.find((m) => m.round === match.round + 1 && m.slot === Math.floor(match.slot / 2));
          if (next) {
            if (match.slot % 2 === 0)
              next.p1 = match.winner;
            else
              next.p2 = match.winner;
            if (next.p1 != null && next.p2 != null && next.status === "waiting") {
              next.status = "ready";
            }
          }
        }
      }
      if (match.status === "waiting" && match.p1 != null && match.p2 != null) {
        match.status = "ready";
        iterChanged = true;
      }
    }
    for (const match of state.matches) {
      if (match.status === "ready" && !match.roomCode && match.p1 != null && match.p2 != null && !state.players[match.p1]?.left && !state.players[match.p2]?.left) {
        const a = state.players[match.p1];
        const b = state.players[match.p2];
        const roomRow = await createRoomRow(ctx, a.id, a.name, { id: b.id, name: b.name }, "random");
        match.roomCode = roomRow.code;
        roomPhases.set(match.id, roomRow.phase);
        iterChanged = true;
      }
    }
    if (iterChanged)
      changed = true;
    else
      break;
  }
  if (changed)
    await saveTournament(ctx, row, state);
  return { roomPhases, roomConnected, changed };
}
async function loadTournament(ctx, code, playerId) {
  const rows = await ctx.db().select().from(schema.tournaments).where(eq(schema.tournaments.code, code)).limit(1);
  const row = rows[0];
  if (!row)
    throw new Error("Campeonato não encontrado. Confira o código.");
  const state = parseTState(row);
  const you = state.players.findIndex((p) => p.id === playerId);
  if (you < 0)
    throw new Error("Você não está neste campeonato.");
  state.players[you].seenAt = Date.now();
  const { roomPhases, roomConnected, changed } = await evaluateTournament(ctx, row, state);
  if (!changed)
    await saveTournament(ctx, row, state, { invalidate: false });
  return { row, state, you, roomPhases, roomConnected };
}
function buildBracket(state) {
  const n = state.players.length;
  let size = 2;
  while (size < n)
    size *= 2;
  state.size = size;
  const order = state.players.map((_, i) => i);
  for (let i = order.length - 1;i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [order[i], order[j]] = [order[j], order[i]];
  }
  const totalRounds = Math.round(Math.log2(size));
  const matches = [];
  const byes = size - n;
  let cursor = 0;
  for (let slot = 0;slot < size / 2; slot++) {
    if (slot < byes) {
      const p = order[cursor++];
      matches.push({
        id: `r0m${slot}`,
        round: 0,
        slot,
        p1: p,
        p2: null,
        roomCode: null,
        winner: p,
        winnerChar: null,
        status: "bye",
        placed: false
      });
    } else {
      matches.push({
        id: `r0m${slot}`,
        round: 0,
        slot,
        p1: order[cursor++],
        p2: order[cursor++],
        roomCode: null,
        winner: null,
        winnerChar: null,
        status: "ready",
        placed: false
      });
    }
  }
  for (let round = 1;round < totalRounds; round++) {
    const count = size / 2 ** (round + 1);
    for (let slot = 0;slot < count; slot++) {
      matches.push({
        id: `r${round}m${slot}`,
        round,
        slot,
        p1: null,
        p2: null,
        roomCode: null,
        winner: null,
        winnerChar: null,
        status: "waiting",
        placed: false
      });
    }
  }
  state.matches = matches;
}
var playerArgs = {
  playerId: z.string().min(8).max(64),
  name: z.string().trim().min(1).max(18)
};
var PROPOSAL_TTL_MS = 20000;
var PROPOSAL_STALE_MS = 1e4;
var QUEUE_FRESH_MS = 12000;
var queueViewSchema = z.object({
  status: z.enum(["waiting", "found", "matched", "none"]),
  code: z.string().nullable(),
  opponentName: z.string().nullable(),
  youAccepted: z.boolean(),
  opponentAccepted: z.boolean(),
  expiresInMs: z.number().int().nullable(),
  notice: z.enum(["declined", "expired", "left"]).nullable()
});
var queueNone = () => ({
  status: "none",
  code: null,
  opponentName: null,
  youAccepted: false,
  opponentAccepted: false,
  expiresInMs: null,
  notice: null
});
function parseDeclined(row) {
  try {
    const raw = JSON.parse(row.declined);
    return Array.isArray(raw) ? raw.filter((v) => typeof v === "string") : [];
  } catch {
    return [];
  }
}
function declinedWith(row, otherId) {
  const list = parseDeclined(row).filter((id) => id !== otherId);
  list.push(otherId);
  return JSON.stringify(list.slice(-24));
}
async function getQueueRow(ctx, playerId) {
  const rows = await ctx.db().select().from(schema.matchQueue).where(eq(schema.matchQueue.playerId, playerId)).limit(1);
  return rows[0] ?? null;
}
async function clearProposal(ctx, me, other, mutualDecline, otherNotice = null) {
  const db = ctx.db();
  const myPatch = {
    proposalWith: null,
    proposalAt: null,
    accepted: 0,
    ...mutualDecline && other ? { declined: declinedWith(me, other.playerId) } : {}
  };
  await db.update(schema.matchQueue).set(myPatch).where(eq(schema.matchQueue.playerId, me.playerId));
  if (other && other.proposalWith === me.playerId) {
    await db.update(schema.matchQueue).set({
      proposalWith: null,
      proposalAt: null,
      accepted: 0,
      notice: otherNotice,
      ...mutualDecline ? { declined: declinedWith(other, me.playerId) } : {}
    }).where(and(eq(schema.matchQueue.playerId, other.playerId), eq(schema.matchQueue.proposalWith, me.playerId)));
  }
  return { ...me, ...myPatch };
}
async function dissolveBrokenProposal(ctx, me, now) {
  if (me.roomCode)
    return { me, notice: null };
  if (!me.proposalWith) {
    if (me.notice === "declined" || me.notice === "expired" || me.notice === "left") {
      const notice = me.notice;
      await ctx.db().update(schema.matchQueue).set({ notice: null }).where(eq(schema.matchQueue.playerId, me.playerId));
      return { me: { ...me, notice: null }, notice };
    }
    return { me, notice: null };
  }
  const other = await getQueueRow(ctx, me.proposalWith);
  if (!other) {
    return { me: await clearProposal(ctx, me, null, false), notice: "left" };
  }
  if (other.roomCode) {
    if (other.proposalWith === me.playerId) {
      await ctx.db().update(schema.matchQueue).set({ roomCode: other.roomCode, proposalWith: null, proposalAt: null }).where(eq(schema.matchQueue.playerId, me.playerId));
      return { me: { ...me, roomCode: other.roomCode, proposalWith: null, proposalAt: null }, notice: null };
    }
    return { me: await clearProposal(ctx, me, null, false), notice: "left" };
  }
  if (other.proposalWith !== me.playerId) {
    return { me: await clearProposal(ctx, me, null, true), notice: "declined" };
  }
  if (now - (me.proposalAt ?? 0) > PROPOSAL_TTL_MS) {
    return { me: await clearProposal(ctx, me, other, true, "expired"), notice: "expired" };
  }
  if (now - other.seenAt > PROPOSAL_STALE_MS) {
    return { me: await clearProposal(ctx, me, other, true, "left"), notice: "left" };
  }
  return { me, notice: null };
}
async function tryPair(ctx, me, now) {
  if (me.roomCode || me.proposalWith)
    return me;
  const db = ctx.db();
  const myDeclined = new Set(parseDeclined(me));
  const candidates = await db.select().from(schema.matchQueue).where(and(ne(schema.matchQueue.playerId, me.playerId), isNull(schema.matchQueue.roomCode), isNull(schema.matchQueue.proposalWith))).orderBy(asc(schema.matchQueue.createdAt)).limit(24);
  for (const other of candidates) {
    if (now - other.seenAt > QUEUE_FRESH_MS)
      continue;
    if (myDeclined.has(other.playerId))
      continue;
    if (parseDeclined(other).includes(me.playerId))
      continue;
    const claimed = await db.update(schema.matchQueue).set({ proposalWith: me.playerId, proposalAt: now, accepted: 0, notice: null }).where(and(eq(schema.matchQueue.playerId, other.playerId), isNull(schema.matchQueue.proposalWith), isNull(schema.matchQueue.roomCode))).returning({ playerId: schema.matchQueue.playerId });
    if (!claimed.length)
      continue;
    const mine = await db.update(schema.matchQueue).set({ proposalWith: other.playerId, proposalAt: now, accepted: 0, notice: null }).where(and(eq(schema.matchQueue.playerId, me.playerId), isNull(schema.matchQueue.proposalWith), isNull(schema.matchQueue.roomCode))).returning({ playerId: schema.matchQueue.playerId });
    if (!mine.length) {
      await db.update(schema.matchQueue).set({ proposalWith: null, proposalAt: null, accepted: 0 }).where(and(eq(schema.matchQueue.playerId, other.playerId), eq(schema.matchQueue.proposalWith, me.playerId)));
      return await getQueueRow(ctx, me.playerId) ?? me;
    }
    ctx.invalidateQueries();
    return { ...me, proposalWith: other.playerId, proposalAt: now, accepted: 0, notice: null };
  }
  return me;
}
async function maybeCreateMatchRoom(ctx, me, other) {
  if (me.roomCode)
    return me.roomCode;
  if (other.roomCode)
    return other.roomCode;
  if (!me.accepted || !other.accepted)
    return null;
  const host = me.createdAt <= other.createdAt ? me : other;
  const guest = host === me ? other : me;
  const row = await createRoomRow(ctx, host.playerId, host.name, { id: guest.playerId, name: guest.name });
  const db = ctx.db();
  const now = Date.now();
  await db.update(schema.matchQueue).set({ roomCode: row.code, proposalWith: null, proposalAt: null, notice: null, seenAt: now }).where(eq(schema.matchQueue.playerId, me.playerId));
  await db.update(schema.matchQueue).set({ roomCode: row.code, proposalWith: null, proposalAt: null, notice: null, seenAt: now }).where(eq(schema.matchQueue.playerId, other.playerId));
  ctx.invalidateQueries();
  return row.code;
}
async function queueView(ctx, me, now, notice) {
  if (me.roomCode) {
    return {
      status: "matched",
      code: me.roomCode,
      opponentName: null,
      youAccepted: true,
      opponentAccepted: true,
      expiresInMs: null,
      notice: null
    };
  }
  if (me.proposalWith) {
    const other = await getQueueRow(ctx, me.proposalWith);
    if (other) {
      return {
        status: "found",
        code: null,
        opponentName: other.name,
        youAccepted: me.accepted === 1,
        opponentAccepted: other.accepted === 1,
        expiresInMs: Math.max(0, (me.proposalAt ?? now) + PROPOSAL_TTL_MS - now),
        notice: null
      };
    }
  }
  return {
    status: "waiting",
    code: null,
    opponentName: null,
    youAccepted: false,
    opponentAccepted: false,
    expiresInMs: null,
    notice
  };
}
var rankingSnapshotSchema = z.object({
  version: z.literal(1),
  exportedAt: z.number().int().min(0),
  checksum: z.string().min(1).max(32),
  onlineResults: z.array(z.object({
    matchKey: z.string().min(1).max(80),
    p1Char: z.enum(CHARS),
    p2Char: z.enum(CHARS),
    winnerChar: z.enum(CHARS),
    winnerSide: z.union([z.literal(0), z.literal(1)]),
    arena: z.enum(STAGE_PICK_IDS).nullable(),
    createdAt: z.number().int().min(0)
  })).max(3000),
  storyRecords: z.array(z.object({
    name: z.string().trim().min(1).max(18),
    char: z.enum(CHARS),
    totalMs: z.number().int().min(5000).max(7200000),
    createdAt: z.number().int().min(0)
  })).max(500),
  charPicks: z.array(z.object({
    char: z.enum(CHARS),
    picks: z.number().int().min(0).max(1e5)
  })).max(16),
  stagePicks: z.array(z.object({
    stage: z.enum(STAGE_PICK_IDS),
    picks: z.number().int().min(0).max(1e5)
  })).max(16)
});
function rankingChecksum(s) {
  const text = JSON.stringify([s.version, s.onlineResults, s.storyRecords, s.charPicks, s.stagePicks]);
  let h = 2166136261;
  for (let i = 0;i < text.length; i++) {
    h ^= text.charCodeAt(i);
    h = Math.imul(h, 16777619) >>> 0;
  }
  return h.toString(16).padStart(8, "0");
}
function requireRankingOwner(ctx, adminToken) {
  if (ctx.viewer?.isOwner)
    return;
  const expected = ctx.rankingAdminToken;
  if (typeof expected === "string" && expected.length >= 8 && typeof adminToken === "string" && adminToken.length === expected.length) {
    let diff = 0;
    for (let i = 0;i < expected.length; i++) {
      diff |= expected.charCodeAt(i) ^ adminToken.charCodeAt(i);
    }
    if (diff === 0)
      return;
  }
  throw new Error("Só o dono do jogo pode gerar ou restaurar a cópia do ranking. Confira a senha do dono e tente de novo.");
}
var Actions = {
  createRoom: defineAction({
    description: "Cria uma sala online e devolve o código de 6 caracteres para compartilhar.",
    request: z.object({ ...playerArgs, stage: z.enum(STAGE_CHOICES).optional() }),
    response: z.object({ code: z.string() }),
    async handler(ctx, args) {
      const row = await createRoomRow(ctx, args.playerId, args.name, undefined, args.stage);
      return { code: row.code };
    }
  }),
  joinRoom: defineAction({
    description: "Entra numa sala online pelo código compartilhado.",
    request: z.object({ ...playerArgs, code: z.string().trim().min(4).max(8) }),
    response: roomViewSchema,
    async handler(ctx, args) {
      const db = ctx.db();
      const code = args.code.toUpperCase();
      const rows = await db.select().from(schema.rooms).where(eq(schema.rooms.code, code)).limit(1);
      const row = rows[0];
      if (!row)
        throw new Error("Sala não encontrada. Confira o código.");
      const now = Date.now();
      if (row.p1Id === args.playerId || row.p2Id === args.playerId) {
        const loaded = await loadRoom(ctx, code, args.playerId);
        return view(loaded.row, loaded.state, loaded.you, now);
      }
      if (row.p2Id)
        throw new Error("Esta sala já está cheia.");
      if (now - row.p1Seen > 60000)
        throw new Error("O dono da sala saiu. Peça um código novo.");
      const state = parseState(row);
      await saveRoom(ctx, row, state, {
        p2Id: args.playerId,
        p2Name: args.name,
        p2Seen: now,
        phase: "select"
      });
      return view(row, state, 1, now);
    }
  }),
  quickMatch: defineAction({
    description: "Busca rápida: entra na fila e, ao encontrar outro jogador, propõe a luta mostrando o nome dele — só pareia quando os dois aceitam.",
    request: z.object(playerArgs),
    response: queueViewSchema,
    async handler(ctx, args) {
      const db = ctx.db();
      const now = Date.now();
      let me = await getQueueRow(ctx, args.playerId);
      if (me?.roomCode)
        return queueView(ctx, me, now, null);
      await db.delete(schema.matchQueue).where(and(ne(schema.matchQueue.playerId, args.playerId), lt(schema.matchQueue.seenAt, now - 15000), isNull(schema.matchQueue.roomCode)));
      if (me && now - me.seenAt > 60000) {
        const fresh = {
          ...me,
          name: args.name,
          roomCode: null,
          createdAt: now,
          seenAt: now,
          proposalWith: null,
          proposalAt: null,
          accepted: 0,
          declined: "[]",
          notice: null
        };
        await db.update(schema.matchQueue).set(fresh).where(eq(schema.matchQueue.playerId, args.playerId));
        me = fresh;
      } else if (me) {
        await db.update(schema.matchQueue).set({ name: args.name, seenAt: now }).where(eq(schema.matchQueue.playerId, args.playerId));
        me = { ...me, name: args.name, seenAt: now };
      } else {
        me = {
          playerId: args.playerId,
          name: args.name,
          roomCode: null,
          createdAt: now,
          seenAt: now,
          proposalWith: null,
          proposalAt: null,
          accepted: 0,
          declined: "[]",
          notice: null
        };
        await db.insert(schema.matchQueue).values(me);
      }
      const dissolved = await dissolveBrokenProposal(ctx, me, now);
      me = await tryPair(ctx, dissolved.me, now);
      ctx.invalidateQueries();
      return queueView(ctx, me, now, dissolved.notice);
    }
  }),
  queueStatus: defineAction({
    description: "Consulta a busca rápida (heartbeat): avisa quando um oponente é encontrado, se ele já aceitou e quando os dois aceitam.",
    request: z.object({ playerId: z.string().min(8).max(64) }),
    response: queueViewSchema,
    async handler(ctx, args) {
      const now = Date.now();
      const row = await getQueueRow(ctx, args.playerId);
      if (!row)
        return queueNone();
      await ctx.db().update(schema.matchQueue).set({ seenAt: now }).where(eq(schema.matchQueue.playerId, args.playerId));
      let me = { ...row, seenAt: now };
      if (me.roomCode)
        return queueView(ctx, me, now, null);
      const dissolved = await dissolveBrokenProposal(ctx, me, now);
      me = dissolved.me;
      if (me.proposalWith && me.accepted) {
        const other = await getQueueRow(ctx, me.proposalWith);
        if (other?.accepted) {
          const code = await maybeCreateMatchRoom(ctx, me, other);
          if (code)
            return queueView(ctx, { ...me, roomCode: code }, now, null);
        }
      }
      me = await tryPair(ctx, me, now);
      return queueView(ctx, me, now, dissolved.notice);
    }
  }),
  respondMatch: defineAction({
    description: "Responde à proposta da busca rápida: aceitar a luta com o jogador encontrado ou continuar buscando outro.",
    request: z.object({
      playerId: z.string().min(8).max(64),
      accept: z.boolean()
    }),
    response: queueViewSchema,
    async handler(ctx, args) {
      const db = ctx.db();
      const now = Date.now();
      const row = await getQueueRow(ctx, args.playerId);
      if (!row)
        return queueNone();
      await db.update(schema.matchQueue).set({ seenAt: now }).where(eq(schema.matchQueue.playerId, args.playerId));
      let me = { ...row, seenAt: now };
      if (me.roomCode)
        return queueView(ctx, me, now, null);
      const dissolved = await dissolveBrokenProposal(ctx, me, now);
      me = dissolved.me;
      if (!me.proposalWith) {
        me = await tryPair(ctx, me, now);
        return queueView(ctx, me, now, dissolved.notice);
      }
      const other = await getQueueRow(ctx, me.proposalWith);
      if (!other) {
        me = await clearProposal(ctx, me, null, false);
        me = await tryPair(ctx, me, now);
        return queueView(ctx, me, now, "left");
      }
      if (!args.accept) {
        me = await clearProposal(ctx, me, other, true, "declined");
        me = await tryPair(ctx, me, now);
        ctx.invalidateQueries();
        return queueView(ctx, me, now, null);
      }
      await db.update(schema.matchQueue).set({ accepted: 1, seenAt: now }).where(and(eq(schema.matchQueue.playerId, me.playerId), eq(schema.matchQueue.proposalWith, other.playerId)));
      me = { ...me, accepted: 1, seenAt: now };
      const freshOther = await getQueueRow(ctx, other.playerId) ?? other;
      const code = await maybeCreateMatchRoom(ctx, me, freshOther);
      if (code)
        return queueView(ctx, { ...me, roomCode: code }, now, null);
      ctx.invalidateQueries();
      return queueView(ctx, me, now, null);
    }
  }),
  cancelQueue: defineAction({
    description: "Sai da fila de busca rápida (se havia proposta, o outro volta a buscar).",
    request: z.object({ playerId: z.string().min(8).max(64) }),
    response: z.object({ ok: z.literal(true) }),
    async handler(ctx, args) {
      const db = ctx.db();
      const me = await getQueueRow(ctx, args.playerId);
      if (me?.proposalWith && !me.roomCode) {
        await db.update(schema.matchQueue).set({ proposalWith: null, proposalAt: null, accepted: 0, notice: "left" }).where(and(eq(schema.matchQueue.playerId, me.proposalWith), eq(schema.matchQueue.proposalWith, args.playerId)));
      }
      await db.delete(schema.matchQueue).where(eq(schema.matchQueue.playerId, args.playerId));
      ctx.invalidateQueries();
      return { ok: true };
    }
  }),
  getRoom: defineAction({
    description: "Lê o estado atual da sala (também serve de heartbeat de presença); com sinceVersion, espera um pouco por mudança para os dois aparelhos trocarem de tela juntos.",
    request: z.object({
      code: z.string().min(4).max(8),
      playerId: z.string().min(8).max(64),
      sinceVersion: z.number().int().optional(),
      waitMs: z.number().int().min(0).max(700).optional()
    }),
    response: roomViewSchema,
    async handler(ctx, args) {
      const code = args.code.toUpperCase();
      let { row, state, you } = await loadRoom(ctx, code, args.playerId);
      const waitMs = args.waitMs ?? 0;
      if (waitMs > 0 && args.sinceVersion != null && state.version === args.sinceVersion) {
        const deadline = Date.now() + waitMs;
        while (Date.now() < deadline) {
          await sleep(35);
          const fresh = await reloadRoom(ctx, code);
          if (!fresh)
            break;
          row = fresh.row;
          state = fresh.state;
          await evaluate(ctx, row, state);
          if (state.version !== args.sinceVersion)
            break;
        }
      }
      return view(row, state, you, Date.now());
    }
  }),
  rtcSignal: defineAction({
    description: "Guarda a sinalização da conexão direta entre os dois aparelhos (oferta do anfitrião ou resposta do convidado) para a luta sincronizar sem passar pelo servidor a cada frame.",
    request: z.object({
      code: z.string().min(4).max(8),
      playerId: z.string().min(8).max(64),
      kind: z.enum(["offer", "answer"]),
      sid: z.string().min(4).max(64),
      data: z.string().min(10).max(16000)
    }),
    response: rtcSchema,
    async handler(ctx, args) {
      const { row, state, you } = await loadRoom(ctx, args.code.toUpperCase(), args.playerId);
      if (!state.rtc)
        state.rtc = emptyRtc();
      if (args.kind === "offer") {
        if (you !== 0)
          return state.rtc;
        if (state.rtc.offerSid === args.sid && state.rtc.offer === args.data)
          return state.rtc;
        state.rtc.offer = args.data;
        state.rtc.offerSid = args.sid;
        state.rtc.answer = null;
        state.rtc.answerSid = null;
      } else {
        if (you !== 1)
          return state.rtc;
        if (state.rtc.offerSid !== args.sid)
          return state.rtc;
        if (state.rtc.answerSid === args.sid && state.rtc.answer === args.data)
          return state.rtc;
        state.rtc.answer = args.data;
        state.rtc.answerSid = args.sid;
      }
      state.rtc.v += 1;
      await saveRoom(ctx, row, state, {}, { invalidate: false });
      return state.rtc;
    }
  }),
  setStage: defineAction({
    description: "Escolhe o cenário da sala (só quem criou a sala; aleatório é sorteado no servidor).",
    request: z.object({
      code: z.string().min(4).max(8),
      playerId: z.string().min(8).max(64),
      stage: z.enum(STAGE_CHOICES)
    }),
    response: roomViewSchema,
    async handler(ctx, args) {
      const { row, state, you } = await loadRoom(ctx, args.code.toUpperCase(), args.playerId);
      if (you !== 0)
        return view(row, state, you, Date.now());
      if (row.phase !== "waiting" && row.phase !== "select")
        return view(row, state, you, Date.now());
      state.stage = args.stage;
      await saveRoom(ctx, row, state);
      return view(row, state, you, Date.now());
    }
  }),
  selectChar: defineAction({
    description: "Escolhe o personagem e a cor da roupa na sala; quando os dois escolhem, a luta começa.",
    request: z.object({
      code: z.string().min(4).max(8),
      playerId: z.string().min(8).max(64),
      char: z.enum(CHARS),
      outfit: z.number().int().min(0).max(2).optional()
    }),
    response: roomViewSchema,
    async handler(ctx, args) {
      const { row, state, you } = await loadRoom(ctx, args.code.toUpperCase(), args.playerId);
      if (row.phase !== "select")
        return view(row, state, you, Date.now());
      const patch = you === 0 ? { p1Char: args.char } : { p2Char: args.char };
      Object.assign(row, patch);
      state.outfits = state.outfits ?? [0, 0];
      state.outfits[you] = args.outfit ?? 0;
      if (row.p1Char && row.p2Char) {
        const fresh = freshState();
        fresh.version = state.version;
        fresh.rtc = state.rtc ?? emptyRtc();
        fresh.stage = state.stage;
        fresh.arena = resolveArena(state.stage);
        fresh.matchUid = makeMatchUid();
        fresh.outfits = [...state.outfits ?? [0, 0]];
        if (row.p1Char === row.p2Char && fresh.outfits[0] === fresh.outfits[1]) {
          fresh.outfits[1] = (fresh.outfits[1] + 1) % 3;
        }
        fresh.dialoguePending = true;
        fresh.roundStartAt = Date.now() + 16000;
        await saveRoom(ctx, row, fresh, { ...patch, phase: "fight" });
        return view(row, fresh, you, Date.now());
      }
      await saveRoom(ctx, row, state, patch);
      return view(row, state, you, Date.now());
    }
  }),
  dialogueDone: defineAction({
    description: "Avisa que este jogador terminou ou pulou o diálogo de entrada; quando os dois terminam, o ROUND 1 começa logo.",
    request: z.object({
      code: z.string().min(4).max(8),
      playerId: z.string().min(8).max(64)
    }),
    response: roomViewSchema,
    async handler(ctx, args) {
      const { row, state, you } = await loadRoom(ctx, args.code.toUpperCase(), args.playerId);
      const now = Date.now();
      if (row.phase === "fight" && state.dialoguePending) {
        state.dialogueDone[you] = true;
        if (state.dialogueDone[0] && state.dialogueDone[1]) {
          state.dialoguePending = false;
          if (now < state.roundStartAt) {
            state.roundStartAt = Math.min(state.roundStartAt, now + 2000);
          }
        }
        await saveRoom(ctx, row, state);
      }
      return view(row, state, you, now);
    }
  }),
  sendState: defineAction({
    description: "Envia o snapshot do lutador e eventos de golpe; o servidor valida e aplica o dano.",
    request: z.object({
      code: z.string().min(4).max(8),
      playerId: z.string().min(8).max(64),
      snap: snapSchema,
      waitMs: z.number().int().min(0).max(450).optional(),
      rtcKnown: z.number().int().optional(),
      hits: z.array(z.enum(["lp", "lp2", "lp3", "hp", "lk", "hk", "hk2", "hk3", "sweep", "special", "freeze", "kissStart", "kiss", "kissBlock", "rainStart", "rain", "rainBlock", "gardenStart", "thorn", "thornBlock", "flake", "seed", "maxStart", "sphere", "sphereBoom", "rushHit", "rushBoom", "rushBlock", "vineBite", "vineSpit", "vineBlock", "teleportStart", "mirrorLaunch", "gust", "whirlwind", "whirlwindBlock", "channelStart", "beam1", "beam2", "beam3", "beam4", "beam5", "stormHit", "stormBlock", "stormReflect", "crystalPath", "pillar", "pillarBlock", "laserStart", "laserHit", "laserBlock", "dragonHit", "dragonBlock", "bubble1", "bubble2", "bubble3", "bigbubble", "icecream", "froppyStart", "slime", "slimePoison", "froppyTornado", "chaosStart", "chaosSphere", "chaosSphereBlock", "chaosBoom", "chaosBoomBlock", "chaosServant", "chaosServantBlock", "chaosClone", "chaosCloneBlock", "chaosParalyze", "chaosDrag", "chaosSpecialSphere", "chaosSpecialBlock", "chaosMaxHit", "chaosMaxBoom", "chaosMaxBlock", "fashaStart", "verri", "verriBlock", "darkorb", "darkorbBlock", "verriBoom", "verriBoomBlock", "fashaBeam", "fashaBeamBlock", "fashaParalyze", "fashaParalyzeBlock", "fashaBirdMeter"])).max(8)
    }),
    response: syncViewSchema,
    async handler(ctx, args) {
      const code = args.code.toUpperCase();
      let { row, state, you } = await loadRoom(ctx, code, args.playerId, { touch: false });
      const now = Date.now();
      const foe = 1 - you;
      const foeSnapAtEntry = state.snap[foe]?.at ?? 0;
      const phaseAtEntry = row.phase;
      const rtcOpts = () => ({ rtc: (args.rtcKnown ?? -1) !== (state.rtc?.v ?? 0) });
      const prevSeq = state.snap[you]?.seq ?? -1;
      if ((args.snap.seq ?? 0) >= prevSeq) {
        state.snap[you] = { ...args.snap, at: now };
      }
      if ((args.snap.action === "dodgeF" || args.snap.action === "dodgeB") && args.snap.actionSeq !== (state.dodgeSeq?.[you] ?? -1)) {
        if (!state.dodgeUntil)
          state.dodgeUntil = [0, 0];
        if (!state.dodgeSeq)
          state.dodgeSeq = [-1, -1];
        state.dodgeSeq[you] = args.snap.actionSeq;
        state.dodgeUntil[you] = now + 400;
      }
      let changed = true;
      if (row.phase === "fight" && now >= state.roundStartAt) {
        for (const hitType of args.hits) {
          if ((state.hp[you] ?? 0) <= 0 || (state.hp[foe] ?? 0) <= 0)
            break;
          const hit = { type: hitType };
          const atk = ATTACKS[hit.type];
          if (!atk)
            continue;
          const last = state.lastHitAt[you]?.[hit.type] ?? 0;
          if (now - last < atk.cooldown)
            continue;
          if ((state.meter[you] ?? 0) < atk.cost)
            continue;
          let pillarChainNext = 0;
          if (hit.type === "pillar" || hit.type === "pillarBlock") {
            const chainAt = state.lastHitAt[you]?.pillarChainAt ?? 0;
            const chainCount = state.lastHitAt[you]?.pillarChainCount ?? 0;
            if (chainCount >= 3 && now - chainAt < 2600)
              continue;
            pillarChainNext = now - chainAt > 2100 || chainCount >= 3 ? 1 : chainCount + 1;
          }
          if ((state.frozenUntil[you] ?? 0) > now && hit.type !== "rain" && hit.type !== "rainBlock" && hit.type !== "thorn" && hit.type !== "thornBlock")
            continue;
          if ((state.trappedUntil?.[you] ?? 0) > now && hit.type !== "thorn" && hit.type !== "thornBlock")
            continue;
          if ((state.paralyzedUntil?.[you] ?? 0) > now && hit.type !== "thorn" && hit.type !== "thornBlock")
            continue;
          if ((state.protectedUntil[you] ?? 0) > now && hit.type !== "thorn" && hit.type !== "thornBlock")
            continue;
          if (hit.type === "teleportStart") {
            const myChar = you === 0 ? row.p1Char : row.p2Char;
            if (myChar !== "imperatriz" && myChar !== "caos")
              continue;
            const lastTp = state.lastHitAt[you]?.[hit.type] ?? 0;
            if (now - lastTp < atk.cooldown)
              continue;
            if (!state.lastHitAt[you])
              state.lastHitAt[you] = {};
            state.lastHitAt[you][hit.type] = now;
            state.protectedUntil[you] = now + 540;
            state.protectedKind[you] = "teleport";
            state.juggleUsed[you] = true;
            continue;
          }
          if (hit.type === "mirrorLaunch") {
            const myChar = you === 0 ? row.p1Char : row.p2Char;
            if (myChar !== "imperatriz")
              continue;
            if ((state.protectedUntil[foe] ?? 0) > now)
              continue;
            const foeSnapM = state.snap[foe];
            if (foeSnapM) {
              if (Math.abs(args.snap.x - foeSnapM.x) > 320)
                continue;
              if (foeSnapM.y > 300)
                continue;
            }
            if (!state.lastHitAt[you])
              state.lastHitAt[you] = {};
            state.lastHitAt[you][hit.type] = now;
            state.protectedUntil[foe] = now + 1750;
            state.protectedKind[foe] = "corner";
            state.juggleUsed[foe] = true;
            continue;
          }
          if (hit.type === "fashaBirdMeter") {
            const myChar = you === 0 ? row.p1Char : row.p2Char;
            if (myChar !== "fasha" || args.snap.action !== "birdform" && args.snap.action !== "birdparalyze")
              continue;
            if (!state.lastHitAt[you])
              state.lastHitAt[you] = {};
            state.lastHitAt[you][hit.type] = now;
            state.meter[you] = Math.min(500, (state.meter[you] ?? 0) + 5);
            continue;
          }
          if (DODGEABLE.has(hit.type) && (state.dodgeUntil?.[foe] ?? 0) > now)
            continue;
          const foeProtected = (state.protectedUntil[foe] ?? 0) > now;
          let followUpMagic = false;
          if (foeProtected) {
            const launchWindow = state.protectedKind[foe] === "launch" && !state.juggleUsed[foe];
            if ((hit.type === "special" || hit.type === "freeze" || hit.type === "gust" || hit.type === "crystalPath" || hit.type === "verri" || hit.type === "darkorb") && launchWindow) {
              followUpMagic = true;
            } else if (ULT_START.has(hit.type) && launchWindow) {
              state.juggleUsed[foe] = true;
              state.followUpUntil[you] = now + 5200;
              state.protectedUntil[foe] = now + 5200;
              state.protectedKind[foe] = "down";
            } else if (ULT_DMG.has(hit.type) && ((state.followUpUntil[you] ?? 0) > now || hit.type === "whirlwind" || hit.type === "slime" || hit.type === "slimePoison" || hit.type === "froppyTornado")) {} else {
              continue;
            }
          }
          const foeSnap = state.snap[foe];
          const GROUND_HITS = ["thorn", "thornBlock", "vineBite", "vineSpit", "vineBlock", "chaosMaxHit", "chaosMaxBoom", "chaosMaxBlock", "crystalPath", "whirlwindBlock"];
          if (GROUND_HITS.includes(hit.type) && foeSnap && foeSnap.y >= 40 && !foeProtected && (state.frozenUntil[foe] ?? 0) <= now && (state.trappedUntil?.[foe] ?? 0) <= now && (state.paralyzedUntil?.[foe] ?? 0) <= now)
            continue;
          if (foeSnap && !RANGED.has(hit.type)) {
            const dist = Math.abs(args.snap.x - foeSnap.x);
            if (dist > atk.range + 90)
              continue;
            if (foeSnap.y > (hit.type === "sweep" ? 70 : 190))
              continue;
          }
          if (!state.lastHitAt[you])
            state.lastHitAt[you] = {};
          state.lastHitAt[you][hit.type] = now;
          if (pillarChainNext > 0) {
            state.lastHitAt[you].pillarChainCount = pillarChainNext;
            state.lastHitAt[you].pillarChainAt = now;
          }
          state.meter[you] = Math.max(0, (state.meter[you] ?? 0) - atk.cost);
          const foeFrozen = (state.frozenUntil[foe] ?? 0) > now;
          const foeTrapped = (state.trappedUntil?.[foe] ?? 0) > now || (state.paralyzedUntil?.[foe] ?? 0) > now;
          const blocking = !foeFrozen && !foeTrapped && foeSnap?.block === true && (foeSnap?.y ?? 0) < 10;
          const lowBeatsStand = (hit.type === "lk" || hit.type === "sweep") && foeSnap?.crouch === false;
          const overheadBeatsCrouch = hit.type === "hk3" && foeSnap?.crouch === true;
          const blocked = !followUpMagic && !atk.chip && blocking && !lowBeatsStand && !overheadBeatsCrouch && hit.type !== "slimePoison" && hit.type !== "fashaBeam";
          let baseDmg = atk.dmg;
          if (CHAIN.has(hit.type)) {
            if (blocked) {
              state.chainCount[you] = 0;
            } else {
              const pos = now - (state.chainAt[you] ?? 0) <= 1300 ? state.chainCount[you] ?? 0 : 0;
              baseDmg = atk.dmg * (COMBO_SCALING[Math.min(pos, 5)] ?? 0.45);
              state.chainCount[you] = pos + 1;
              state.chainAt[you] = now;
            }
          } else if (atk.dmg > 0) {
            state.chainCount[you] = 0;
          }
          let sixthLaunch = false;
          if (PHYSICAL.has(hit.type)) {
            if (blocked) {
              state.physCount[you] = 0;
            } else {
              const pos = now - (state.physAt[you] ?? 0) <= 1300 ? state.physCount[you] ?? 0 : 0;
              if (!CHAIN.has(hit.type) && pos > 0) {
                baseDmg = atk.dmg * (COMBO_SCALING[Math.min(pos, 5)] ?? 0.45);
              }
              state.physCount[you] = pos + 1;
              state.physAt[you] = now;
              sixthLaunch = state.physCount[you] >= 6;
              if (sixthLaunch) {
                state.physCount[you] = 0;
                state.chainCount[you] = 0;
                state.protectedUntil[foe] = now + 2350;
                state.protectedKind[foe] = "launch";
                state.juggleUsed[foe] = false;
                state.frozenUntil[foe] = 0;
              } else if (hit.type === "sweep") {
                state.physCount[you] = 0;
                state.protectedUntil[foe] = now + 1550;
                state.protectedKind[foe] = "down";
                state.juggleUsed[foe] = true;
              }
            }
          }
          if (followUpMagic) {
            state.juggleUsed[foe] = true;
            state.protectedKind[foe] = "down";
            state.protectedUntil[foe] = Math.max(state.protectedUntil[foe] ?? 0, now + 1350);
          } else if ((hit.type === "special" || hit.type === "gust" || hit.type === "crystalPath" || hit.type === "verri" || hit.type === "darkorb") && !blocked) {
            state.physCount[you] = 0;
            state.protectedUntil[foe] = now + 1650;
            state.protectedKind[foe] = "down";
            state.juggleUsed[foe] = true;
          } else if (hit.type === "freeze" && !blocked && !followUpMagic) {
            state.physCount[you] = 0;
          }
          if (!blocked && (["kiss", "sphereBoom", "rushBoom", "vineSpit", "laserHit", "stormReflect", "verriBoom", "fashaBeam"].includes(hit.type) || hit.type.startsWith("beam"))) {
            state.protectedUntil[foe] = Math.max(state.protectedUntil[foe] ?? 0, now + 1550);
            state.protectedKind[foe] = "down";
            state.juggleUsed[foe] = true;
          }
          if (!blocked && ["chaosBoom", "chaosClone", "chaosServant", "chaosSpecialSphere", "chaosMaxBoom"].includes(hit.type)) {
            state.protectedUntil[foe] = Math.max(state.protectedUntil[foe] ?? 0, now + 1750);
            state.protectedKind[foe] = "corner";
            state.juggleUsed[foe] = true;
          }
          let dmg = blocked ? Math.max(1, Math.ceil(baseDmg * 0.1)) : baseDmg;
          if (hit.type === "sphereBoom")
            dmg = blocking && !foeFrozen ? 3 : baseDmg;
          if (hit.type === "rushBlock" || hit.type === "vineBlock")
            dmg = 3;
          if (blocked || atk.chip)
            dmg = Math.min(dmg, Math.max(0, (state.hp[foe] ?? 0) - 1));
          if (foeFrozen && HEAVY.has(hit.type) && !blocked) {
            dmg += 6;
            state.frozenUntil[foe] = 0;
          }
          if (!blocked && ["rushHit", "kiss", "vineBite", "chaosParalyze", "chaosMaxHit", "stormHit"].includes(hit.type)) {
            state.frozenUntil[foe] = 0;
            if (state.trappedUntil)
              state.trappedUntil[foe] = 0;
            if (state.paralyzedUntil)
              state.paralyzedUntil[foe] = 0;
          }
          if (hit.type === "freeze" && !blocked && !followUpMagic && !foeFrozen) {
            state.frozenUntil[foe] = now + 2000;
          }
          if (hit.type === "whirlwind" && !blocked) {
            state.protectedUntil[foe] = Math.max(state.protectedUntil[foe] ?? 0, now + 1500);
            state.protectedKind[foe] = "down";
            state.juggleUsed[foe] = true;
          }
          if (hit.type === "flake" && !blocked) {
            state.slowedUntil[foe] = now + 2400;
          }
          if (hit.type === "icecream" && !blocked && !foeFrozen) {
            state.frozenUntil[foe] = now + 1000;
          }
          if (hit.type === "slime" && !blocked) {
            state.slowedUntil[foe] = Math.max(state.slowedUntil[foe] ?? 0, now + 3600);
          }
          if (hit.type === "fashaParalyze" && !blocked) {
            if (!state.paralyzedUntil)
              state.paralyzedUntil = [0, 0];
            state.paralyzedUntil[foe] = now + 1000;
          }
          if (hit.type === "bigbubble" && !blocked) {
            if (!state.trappedUntil)
              state.trappedUntil = [0, 0];
            state.paralyzedUntil = [0, 0];
            state.trappedUntil[foe] = now + 2000;
          }
          if (hit.type === "bubble3" && !blocked) {
            state.hp[you] = Math.min(100, (state.hp[you] ?? 0) + 4);
          }
          state.hp[foe] = Math.max(0, (state.hp[foe] ?? 0) - dmg);
          if (atk.dmg > 0) {
            const gainMul = ["kiss", "kissBlock", "rain", "rainBlock", "thorn", "thornBlock", "sphere", "sphereBoom", "rushHit", "rushBoom", "rushBlock", "vineBite", "vineSpit", "vineBlock", "beam1", "beam2", "beam3", "beam4", "beam5", "stormHit", "stormBlock", "stormReflect", "laserHit", "laserBlock", "dragonHit", "dragonBlock", "slime", "froppyTornado", "verriBoom", "verriBoomBlock", "fashaBeam", "fashaBeamBlock"].includes(hit.type) ? 0.3 : ["special", "freeze", "flake", "seed", "gust", "whirlwind", "whirlwindBlock", "crystalPath", "pillar", "pillarBlock", "bubble1", "bubble2", "bubble3", "icecream"].includes(hit.type) ? 0.7 : 1;
            const atkGain = baseDmg * (blocked || atk.chip ? 0.8 : 1.5) * gainMul;
            const foeGain = baseDmg * (blocked || atk.chip ? 1.2 : 0.95) * gainMul;
            state.meter[you] = Math.min(500, (state.meter[you] ?? 0) + atkGain);
            state.meter[foe] = Math.min(500, (state.meter[foe] ?? 0) + foeGain);
          }
          if ((state.hp[foe] ?? 0) <= 0) {
            await endRound(ctx, row, state, you, "ko");
            return syncView(row, state, you, Date.now(), rtcOpts());
          }
        }
      }
      if (changed) {
        const seenPatch = you === 0 ? { p1Seen: now } : { p2Seen: now };
        await saveRoom(ctx, row, state, seenPatch, { invalidate: false });
      }
      let waited = 0;
      const waitMs = args.waitMs ?? 0;
      if (waitMs > 0 && (row.phase === "fight" || row.phase === "round_end") && now - foeSnapAtEntry > 140) {
        const waitStart = Date.now();
        const deadline = waitStart + waitMs;
        while (Date.now() < deadline) {
          await sleep(30);
          const fresh = await reloadRoom(ctx, code);
          if (!fresh)
            break;
          row = fresh.row;
          state = fresh.state;
          await evaluate(ctx, row, state);
          if ((state.snap[foe]?.at ?? 0) > foeSnapAtEntry || row.phase !== phaseAtEntry)
            break;
        }
        waited = Date.now() - waitStart;
      }
      return syncView(row, state, you, Date.now(), { ...rtcOpts(), waited });
    }
  }),
  rematch: defineAction({
    description: "Pede revanche; quando os dois aceitam, uma nova luta começa com os mesmos personagens.",
    request: z.object({ code: z.string().min(4).max(8), playerId: z.string().min(8).max(64) }),
    response: roomViewSchema,
    async handler(ctx, args) {
      const { row, state, you } = await loadRoom(ctx, args.code.toUpperCase(), args.playerId);
      if (row.phase !== "finished")
        return view(row, state, you, Date.now());
      state.rematch[you] = true;
      if (state.rematch[0] && state.rematch[1]) {
        const fresh = freshState();
        fresh.version = state.version;
        fresh.rtc = state.rtc ?? emptyRtc();
        fresh.stage = state.stage;
        fresh.arena = resolveArena(state.stage);
        fresh.matchUid = makeMatchUid();
        fresh.outfits = [...state.outfits ?? [0, 0]];
        fresh.roundStartAt = Date.now() + 4600;
        await saveRoom(ctx, row, fresh, { phase: "fight" });
        return view(row, fresh, you, Date.now());
      }
      await saveRoom(ctx, row, state);
      return view(row, state, you, Date.now());
    }
  }),
  leaveRoom: defineAction({
    description: "Sai da sala; se a luta estava em andamento, o oponente vence.",
    request: z.object({ code: z.string().min(4).max(8), playerId: z.string().min(8).max(64) }),
    response: z.object({ ok: z.literal(true) }),
    async handler(ctx, args) {
      try {
        const { row, state, you } = await loadRoom(ctx, args.code.toUpperCase(), args.playerId);
        if (row.phase === "waiting") {
          await ctx.db().delete(schema.rooms).where(eq(schema.rooms.code, row.code));
        } else if (row.phase !== "finished") {
          state.winner = 1 - you;
          state.endReason = "leave";
          if (row.phase === "fight" || row.phase === "round_end") {
            await recordOnlineResult(ctx, row, state);
          }
          await saveRoom(ctx, row, state, { phase: "finished" });
        }
        ctx.invalidateQueries();
      } catch {}
      return { ok: true };
    }
  }),
  createTournament: defineAction({
    description: "Cria um campeonato online mata-mata (até 12) e devolve o código do lobby.",
    request: z.object(playerArgs),
    response: z.object({ code: z.string() }),
    async handler(ctx, args) {
      const db = ctx.db();
      const now = Date.now();
      await db.delete(schema.tournaments).where(lt(schema.tournaments.updatedAt, now - 6 * 60 * 60 * 1000));
      for (let attempt = 0;attempt < 8; attempt++) {
        const code = makeCode();
        const existing = await db.select().from(schema.tournaments).where(eq(schema.tournaments.code, code)).limit(1);
        if (existing.length)
          continue;
        const state = freshTState(args.playerId, args.name);
        await db.insert(schema.tournaments).values({
          code,
          phase: "lobby",
          state: JSON.stringify(state),
          createdAt: now,
          updatedAt: now
        });
        ctx.invalidateQueries();
        return { code };
      }
      throw new Error("Não consegui criar o campeonato agora. Tente de novo.");
    }
  }),
  joinTournament: defineAction({
    description: "Entra no lobby de um campeonato online pelo código (até 12 participantes).",
    request: z.object({ ...playerArgs, code: z.string().trim().min(4).max(8) }),
    response: tournamentViewSchema,
    async handler(ctx, args) {
      const code = args.code.toUpperCase();
      const rows = await ctx.db().select().from(schema.tournaments).where(eq(schema.tournaments.code, code)).limit(1);
      const row = rows[0];
      if (!row)
        throw new Error("Campeonato não encontrado. Confira o código.");
      const state = parseTState(row);
      const existing = state.players.findIndex((p) => p.id === args.playerId);
      if (existing >= 0) {
        state.players[existing].name = args.name;
        state.players[existing].seenAt = Date.now();
        state.players[existing].left = false;
        const { roomPhases, roomConnected, changed } = await evaluateTournament(ctx, row, state);
        if (!changed)
          await saveTournament(ctx, row, state, { invalidate: false });
        return tView(row, state, existing, roomPhases, roomConnected);
      }
      if (row.phase !== "lobby")
        throw new Error("Este campeonato já começou.");
      if (state.players.length >= TOURNAMENT_MAX) {
        throw new Error("Campeonato lotado (12 participantes).");
      }
      state.players.push({
        id: args.playerId,
        name: args.name,
        seenAt: Date.now(),
        eliminated: false,
        left: false
      });
      await saveTournament(ctx, row, state);
      return tView(row, state, state.players.length - 1, new Map, new Set);
    }
  }),
  getTournament: defineAction({
    description: "Lê o campeonato (participantes, chave, resultados) e avança a chave pelos resultados das partidas.",
    request: z.object({ code: z.string().min(4).max(8), playerId: z.string().min(8).max(64) }),
    response: tournamentViewSchema,
    async handler(ctx, args) {
      const { row, state, you, roomPhases, roomConnected } = await loadTournament(ctx, args.code.toUpperCase(), args.playerId);
      return tView(row, state, you, roomPhases, roomConnected);
    }
  }),
  startTournament: defineAction({
    description: "Começa o campeonato (só quem criou, com pelo menos 2 participantes): sorteia a chave mata-mata com byes.",
    request: z.object({ code: z.string().min(4).max(8), playerId: z.string().min(8).max(64) }),
    response: tournamentViewSchema,
    async handler(ctx, args) {
      const { row, state, you } = await loadTournament(ctx, args.code.toUpperCase(), args.playerId);
      if (state.hostId !== args.playerId)
        throw new Error("Só quem criou o campeonato pode começar.");
      if (row.phase !== "lobby")
        throw new Error("Este campeonato já começou.");
      if (state.players.length < 2)
        throw new Error("Precisa de pelo menos 2 participantes.");
      buildBracket(state);
      row.phase = "running";
      await saveTournament(ctx, row, state);
      const { roomPhases, roomConnected } = await evaluateTournament(ctx, row, state);
      return tView(row, state, you, roomPhases, roomConnected);
    }
  }),
  leaveTournament: defineAction({
    description: "Sai do campeonato: no lobby libera a vaga; durante a chave, perde a partida atual/próxima por W.O.",
    request: z.object({ code: z.string().min(4).max(8), playerId: z.string().min(8).max(64) }),
    response: z.object({ ok: z.literal(true) }),
    async handler(ctx, args) {
      try {
        const code = args.code.toUpperCase();
        const rows = await ctx.db().select().from(schema.tournaments).where(eq(schema.tournaments.code, code)).limit(1);
        const row = rows[0];
        if (!row)
          return { ok: true };
        const state = parseTState(row);
        const you = state.players.findIndex((p) => p.id === args.playerId);
        if (you < 0)
          return { ok: true };
        if (row.phase === "lobby") {
          state.players.splice(you, 1);
          if (state.players.length === 0) {
            await ctx.db().delete(schema.tournaments).where(eq(schema.tournaments.code, code));
            ctx.invalidateQueries();
            return { ok: true };
          }
          if (state.hostId === args.playerId)
            state.hostId = state.players[0].id;
          await saveTournament(ctx, row, state);
        } else if (row.phase === "running") {
          state.players[you].left = true;
          state.players[you].eliminated = true;
          await saveTournament(ctx, row, state);
          await evaluateTournament(ctx, row, state);
        }
      } catch {}
      return { ok: true };
    }
  }),
  reportPick: defineAction({
    description: "Contabiliza uma escolha de personagem nos modos off-line (História, Arcade, Versus, Treino) no ranking de mais escolhidos, somando todos os aparelhos.",
    request: z.object({ char: z.enum(CHARS) }),
    response: z.object({ ok: z.literal(true), picks: z.number().int() }),
    async handler(ctx, args) {
      const db = ctx.db();
      const now = Date.now();
      await db.insert(schema.charPicks).values({ char: args.char, picks: 1, updatedAt: now }).onConflictDoUpdate({
        target: schema.charPicks.char,
        set: { picks: sql`${schema.charPicks.picks} + 1`, updatedAt: now }
      });
      const rows = await db.select().from(schema.charPicks).where(eq(schema.charPicks.char, args.char)).limit(1);
      ctx.invalidateQueries();
      return { ok: true, picks: Number(rows[0]?.picks ?? 1) };
    }
  }),
  reportStagePick: defineAction({
    description: "Contabiliza o cenário de uma luta nos modos off-line (História, Arcade, Versus, Treino) no ranking de cenários mais escolhidos, somando todos os aparelhos.",
    request: z.object({ stage: z.enum(STAGE_PICK_IDS) }),
    response: z.object({ ok: z.literal(true), picks: z.number().int() }),
    async handler(ctx, args) {
      const db = ctx.db();
      const now = Date.now();
      await db.insert(schema.stagePicks).values({ stage: args.stage, picks: 1, updatedAt: now }).onConflictDoUpdate({
        target: schema.stagePicks.stage,
        set: { picks: sql`${schema.stagePicks.picks} + 1`, updatedAt: now }
      });
      const rows = await db.select().from(schema.stagePicks).where(eq(schema.stagePicks.stage, args.stage)).limit(1);
      ctx.invalidateQueries();
      return { ok: true, picks: Number(rows[0]?.picks ?? 1) };
    }
  }),
  getRanking: defineAction({
    description: "Ranking por personagem: partidas online, vitórias e % de vitórias (só partidas online concluídas) e total de escolhas somando online e modos off-line de todos os aparelhos; e ranking de cenários mais escolhidos somando lutas online e off-line.",
    request: z.object({}),
    response: z.object({
      totalMatches: z.number().int(),
      totalPicks: z.number().int(),
      chars: z.array(z.object({
        char: z.string(),
        matches: z.number().int(),
        wins: z.number().int(),
        winPct: z.number(),
        picks: z.number().int()
      })),
      totalStagePicks: z.number().int(),
      stages: z.array(z.object({
        stage: z.string(),
        picks: z.number().int()
      }))
    }),
    async handler(ctx) {
      const db = ctx.db();
      const rows = await db.all(sql`
        SELECT char, COUNT(*) AS matches, SUM(won) AS wins FROM (
          SELECT p1_char AS char, CASE WHEN winner_side = 0 THEN 1 ELSE 0 END AS won
            FROM online_results
          UNION ALL
          SELECT p2_char AS char, CASE WHEN winner_side = 1 THEN 1 ELSE 0 END AS won
            FROM online_results
        ) GROUP BY char
      `);
      const total = await db.all(sql`SELECT COUNT(*) AS n FROM online_results`);
      const pickRows = await db.select().from(schema.charPicks);
      const offlinePicks = new Map(pickRows.map((r) => [r.char, Number(r.picks)]));
      const byChar = new Map(rows.map((r) => [r.char, r]));
      const chars = CHARS.map((char) => {
        const r = byChar.get(char);
        const matches = Number(r?.matches ?? 0);
        const wins = Number(r?.wins ?? 0);
        return {
          char,
          matches,
          wins,
          winPct: matches > 0 ? Math.round(wins / matches * 1000) / 10 : 0,
          picks: matches + (offlinePicks.get(char) ?? 0)
        };
      }).sort((a, b) => b.winPct - a.winPct || b.wins - a.wins || b.matches - a.matches);
      const stagePickRows = await db.select().from(schema.stagePicks);
      const stageCounts = new Map(stagePickRows.map((r) => [r.stage, Number(r.picks)]));
      const onlineStageRows = await db.all(sql`
        SELECT arena, COUNT(*) AS n FROM online_results
        WHERE arena IS NOT NULL GROUP BY arena
      `);
      for (const r of onlineStageRows) {
        stageCounts.set(r.arena, (stageCounts.get(r.arena) ?? 0) + Number(r.n));
      }
      const stages = STAGE_PICK_IDS.map((stage) => ({ stage, picks: stageCounts.get(stage) ?? 0 })).sort((a, b) => b.picks - a.picks);
      return {
        totalMatches: Number(total[0]?.n ?? 0),
        totalPicks: chars.reduce((sum, c) => sum + c.picks, 0),
        chars,
        totalStagePicks: stages.reduce((sum, s) => sum + s.picks, 0),
        stages
      };
    }
  }),
  submitStoryRecord: defineAction({
    description: "Registra no ranking público da História quem derrotou a Imperatriz do Caos, com nome do jogador, personagem e tempo total de luta da jornada.",
    request: z.object({
      name: z.string().trim().min(1).max(18),
      char: z.enum(CHARS),
      totalMs: z.number().int().min(5000).max(7200000)
    }),
    response: z.object({
      position: z.number().int(),
      total: z.number().int()
    }),
    async handler(ctx, args) {
      const db = ctx.db();
      const rows = await db.select().from(schema.storyRecords);
      const alreadyThere = rows.some((r) => r.name === args.name && r.char === args.char && Number(r.totalMs) === args.totalMs);
      let total = rows.length;
      if (!alreadyThere) {
        await db.insert(schema.storyRecords).values({
          name: args.name,
          char: args.char,
          totalMs: args.totalMs,
          createdAt: Date.now()
        });
        total += 1;
      }
      const faster = rows.filter((r) => Number(r.totalMs) < args.totalMs).length;
      ctx.invalidateQueries();
      return {
        position: faster + 1,
        total
      };
    }
  }),
  getStoryRanking: defineAction({
    description: "Ranking público da História: quem chegou à Imperatriz e derrotou a forma Caos mais rápido (tempo total só de luta).",
    request: z.object({}),
    response: z.object({
      total: z.number().int(),
      records: z.array(z.object({
        name: z.string(),
        char: z.string(),
        totalMs: z.number().int(),
        createdAt: z.number().int()
      }))
    }),
    async handler(ctx) {
      const db = ctx.db();
      const rows = await db.select().from(schema.storyRecords).orderBy(asc(schema.storyRecords.totalMs), asc(schema.storyRecords.createdAt)).limit(20);
      const total = await db.all(sql`SELECT COUNT(*) AS n FROM story_records`);
      return {
        total: Number(total[0]?.n ?? 0),
        records: rows.map((r) => ({
          name: r.name,
          char: r.char,
          totalMs: r.totalMs,
          createdAt: r.createdAt
        }))
      };
    }
  }),
  exportRanking: defineAction({
    description: "Exporta uma cópia completa do ranking (partidas online, tempos da História, escolhas de personagem e de cenário) para guardar antes de atualizar o jogo e restaurar depois com importRanking, sem perder os registros.",
    request: z.object({ adminToken: z.string().max(200).optional() }),
    response: z.object({ snapshot: rankingSnapshotSchema }),
    async handler(ctx, args) {
      requireRankingOwner(ctx, args.adminToken);
      const db = ctx.db();
      const [matches, story, charPicks, stagePicks] = await Promise.all([
        db.select().from(schema.onlineResults),
        db.select().from(schema.storyRecords),
        db.select().from(schema.charPicks),
        db.select().from(schema.stagePicks)
      ]);
      const base = {
        version: 1,
        onlineResults: matches.map((r) => ({
          matchKey: r.matchKey,
          p1Char: r.p1Char,
          p2Char: r.p2Char,
          winnerChar: r.winnerChar,
          winnerSide: r.winnerSide === 1 ? 1 : 0,
          arena: r.arena ?? null,
          createdAt: Number(r.createdAt)
        })),
        storyRecords: story.map((r) => ({
          name: r.name,
          char: r.char,
          totalMs: Number(r.totalMs),
          createdAt: Number(r.createdAt)
        })),
        charPicks: charPicks.map((r) => ({
          char: r.char,
          picks: Number(r.picks)
        })),
        stagePicks: stagePicks.map((r) => ({
          stage: r.stage,
          picks: Number(r.picks)
        }))
      };
      return {
        snapshot: { ...base, exportedAt: Date.now(), checksum: rankingChecksum(base) }
      };
    }
  }),
  importRanking: defineAction({
    description: "Restaura uma cópia do ranking exportada com exportRanking, mesclando com os registros atuais: nada é apagado nem duplicado, então pode restaurar depois de atualizar o jogo (e até repetir a restauração) sem perder o ranking.",
    request: z.object({
      snapshot: rankingSnapshotSchema,
      adminToken: z.string().max(200).optional()
    }),
    response: z.object({
      ok: z.literal(true),
      addedMatches: z.number().int(),
      addedStoryRecords: z.number().int(),
      totalMatches: z.number().int(),
      totalStoryRecords: z.number().int()
    }),
    async handler(ctx, args) {
      requireRankingOwner(ctx, args.adminToken);
      const snap = args.snapshot;
      if (rankingChecksum(snap) !== snap.checksum) {
        throw new Error("Essa cópia do ranking está incompleta ou foi alterada. Copie o código inteiro de novo e tente outra vez.");
      }
      const futureLimit = Date.now() + 24 * 60 * 60 * 1000;
      if (snap.exportedAt > futureLimit || snap.onlineResults.some((m) => m.createdAt > futureLimit) || snap.storyRecords.some((r) => r.createdAt > futureLimit)) {
        throw new Error("Essa cópia do ranking tem registros com data no futuro e não foi aceita.");
      }
      const db = ctx.db();
      const now = Date.now();
      const existingMatches = await db.select().from(schema.onlineResults);
      const knownKeys = new Set(existingMatches.map((r) => r.matchKey));
      let addedMatches = 0;
      for (const m of snap.onlineResults) {
        if (knownKeys.has(m.matchKey))
          continue;
        if (m.winnerChar !== (m.winnerSide === 0 ? m.p1Char : m.p2Char))
          continue;
        knownKeys.add(m.matchKey);
        await db.insert(schema.onlineResults).values({
          matchKey: m.matchKey,
          p1Char: m.p1Char,
          p2Char: m.p2Char,
          winnerChar: m.winnerChar,
          winnerSide: m.winnerSide,
          arena: m.arena,
          createdAt: m.createdAt
        });
        addedMatches++;
      }
      const existingStory = await db.select().from(schema.storyRecords);
      const storyKey = (name, char, totalMs, createdAt) => `${name}|${char}|${totalMs}|${createdAt}`;
      const knownStory = new Set(existingStory.map((r) => storyKey(r.name, r.char, Number(r.totalMs), Number(r.createdAt))));
      let addedStoryRecords = 0;
      for (const rec of snap.storyRecords) {
        const key = storyKey(rec.name, rec.char, rec.totalMs, rec.createdAt);
        if (knownStory.has(key))
          continue;
        knownStory.add(key);
        await db.insert(schema.storyRecords).values({
          name: rec.name,
          char: rec.char,
          totalMs: rec.totalMs,
          createdAt: rec.createdAt
        });
        addedStoryRecords++;
      }
      const currentCharPicks = new Map((await db.select().from(schema.charPicks)).map((r) => [r.char, Number(r.picks)]));
      for (const p of snap.charPicks) {
        const current = currentCharPicks.get(p.char);
        if (current == null) {
          await db.insert(schema.charPicks).values({ char: p.char, picks: p.picks, updatedAt: now });
        } else if (p.picks > current) {
          await db.update(schema.charPicks).set({ picks: p.picks, updatedAt: now }).where(eq(schema.charPicks.char, p.char));
        }
      }
      const currentStagePicks = new Map((await db.select().from(schema.stagePicks)).map((r) => [r.stage, Number(r.picks)]));
      for (const p of snap.stagePicks) {
        const current = currentStagePicks.get(p.stage);
        if (current == null) {
          await db.insert(schema.stagePicks).values({ stage: p.stage, picks: p.picks, updatedAt: now });
        } else if (p.picks > current) {
          await db.update(schema.stagePicks).set({ picks: p.picks, updatedAt: now }).where(eq(schema.stagePicks.stage, p.stage));
        }
      }
      ctx.invalidateQueries();
      return {
        ok: true,
        addedMatches,
        addedStoryRecords,
        totalMatches: existingMatches.length + addedMatches,
        totalStoryRecords: existingStory.length + addedStoryRecords
      };
    }
  }),
  getSpectatorRoom: defineAction({
    description: "Leitura de espectador de uma partida: estado da sala sem ser um dos lutadores (para assistir ao vivo).",
    request: z.object({
      code: z.string().min(4).max(8),
      sinceVersion: z.number().int().optional()
    }),
    response: roomViewSchema,
    async handler(ctx, args) {
      const code = args.code.toUpperCase();
      const loaded = await reloadRoom(ctx, code);
      if (!loaded)
        throw new Error("Partida não encontrada.");
      let { row, state } = loaded;
      await evaluate(ctx, row, state);
      if (args.sinceVersion != null && state.version === args.sinceVersion && (row.phase === "fight" || row.phase === "round_end" || row.phase === "select")) {
        const deadline = Date.now() + 420;
        while (Date.now() < deadline) {
          await sleep(30);
          const fresh = await reloadRoom(ctx, code);
          if (!fresh)
            break;
          row = fresh.row;
          state = fresh.state;
          await evaluate(ctx, row, state);
          if (state.version !== args.sinceVersion)
            break;
        }
      }
      return view(row, state, -1, Date.now());
    }
  })
};

// workspace/queen-of-fadas-hosting/online-v1070-build/main.ts
var PORT = process.env.PORT || 3000;
var db = makeDb();
var ctx = {
  db: () => db,
  invalidateQueries: () => {},
  rankingAdminToken: process.env.RANKING_ADMIN_TOKEN || undefined
};
var RANKING_SEED = { version: 1, onlineResults: [], storyRecords: [{ name: "Ems", char: "imperatriz", totalMs: 716474, createdAt: 1798243389572 }], charPicks: [{ char: "imperatriz", picks: 18 }, { char: "maik", picks: 16 }, { char: "mathrussa", picks: 11 }, { char: "renee", picks: 2 }, { char: "fasha", picks: 21 }, { char: "caos", picks: 1 }], stagePicks: [{ stage: "trono", picks: 17 }, { stage: "floresta", picks: 16 }, { stage: "bar", picks: 6 }, { stage: "carnaval", picks: 6 }, { stage: "suzano", picks: 5 }, { stage: "academia", picks: 5 }, { stage: "praia", picks: 5 }, { stage: "halloween", picks: 4 }, { stage: "rua", picks: 2 }, { stage: "vila", picks: 2 }, { stage: "trono-caos", picks: 1 }], exportedAt: 1798257584630, checksum: "0aa2dcfa" };
var DATABASE_URL = process.env.DATABASE_URL || process.env.NEON_DATABASE_URL || "";
var rankingStatus = {
  persistence: DATABASE_URL ? "neon" : "memory",
  loaded: !DATABASE_URL,
  dirty: false,
  lastSavedAt: null,
  lastError: null
};
function rankingState() {
  return {
    version: 1,
    onlineResults: schema.onlineResults.__rows,
    storyRecords: schema.storyRecords.__rows,
    charPicks: schema.charPicks.__rows,
    stagePicks: schema.stagePicks.__rows
  };
}
function rankingFingerprint() {
  const sum = (rows) => rows.reduce((a, r) => a + (Number(r.picks) || 0), 0);
  return [
    schema.onlineResults.__rows.length,
    schema.storyRecords.__rows.length,
    schema.charPicks.__rows.length,
    sum(schema.charPicks.__rows),
    schema.stagePicks.__rows.length,
    sum(schema.stagePicks.__rows)
  ].join("|");
}
function mergeRanking(snap) {
  if (!snap || typeof snap !== "object")
    return false;
  let changed = false;
  const knownMatches = new Set(schema.onlineResults.__rows.map((r) => r.matchKey));
  for (const m of snap.onlineResults ?? []) {
    if (!m?.matchKey || knownMatches.has(m.matchKey))
      continue;
    knownMatches.add(m.matchKey);
    schema.onlineResults.__rows.push({ ...m });
    changed = true;
  }
  const storyKey = (r) => `${r.name}|${r.char}|${r.totalMs}|${r.createdAt}`;
  const knownStory = new Set(schema.storyRecords.__rows.map(storyKey));
  for (const rec of snap.storyRecords ?? []) {
    if (!rec?.name || knownStory.has(storyKey(rec)))
      continue;
    knownStory.add(storyKey(rec));
    schema.storyRecords.__rows.push({ ...rec });
    changed = true;
  }
  const mergePicks = (rows, picks, key) => {
    for (const p of picks ?? []) {
      if (!p?.[key])
        continue;
      const current = rows.find((r) => r[key] === p[key]);
      if (!current) {
        rows.push({ [key]: p[key], picks: Number(p.picks) || 0, updatedAt: Date.now() });
        changed = true;
      } else if ((Number(p.picks) || 0) > (Number(current.picks) || 0)) {
        current.picks = Number(p.picks);
        current.updatedAt = Date.now();
        changed = true;
      }
    }
  };
  mergePicks(schema.charPicks.__rows, snap.charPicks, "char");
  mergePicks(schema.stagePicks.__rows, snap.stagePicks, "stage");
  return changed;
}
function sanitizeError(e) {
  let msg = String(e?.message || e || "erro desconhecido");
  if (DATABASE_URL)
    msg = msg.split(DATABASE_URL).join("[DATABASE_URL]");
  msg = msg.replace(/postgres(?:ql)?:\/\/[^\s"']+/gi, "[connection string]");
  return msg.slice(0, 300);
}
async function neonSql(query, params = []) {
  const host = new URL(DATABASE_URL).host;
  const ctrl = new AbortController;
  const timer = setTimeout(() => ctrl.abort(), 1e4);
  try {
    const res = await fetch(`https://${host}/sql`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Neon-Connection-String": DATABASE_URL
      },
      body: JSON.stringify({ query, params }),
      signal: ctrl.signal
    });
    const text = await res.text();
    if (!res.ok)
      throw new Error(`Neon HTTP ${res.status}: ${text.slice(0, 200)}`);
    const body = JSON.parse(text);
    return body.rows ?? [];
  } finally {
    clearTimeout(timer);
  }
}
async function initRanking() {
  if (!DATABASE_URL) {
    mergeRanking(RANKING_SEED);
    console.log("Ranking em memória (sem DATABASE_URL):", rankingFingerprint());
    return;
  }
  try {
    await neonSql("CREATE TABLE IF NOT EXISTS queen_ranking_state (" + "id text PRIMARY KEY, data jsonb NOT NULL, " + "updated_at timestamptz NOT NULL DEFAULT now())");
    const rows = await neonSql("SELECT data FROM queen_ranking_state WHERE id = $1", ["ranking"]);
    const stored = rows[0]?.data;
    mergeRanking(typeof stored === "string" ? JSON.parse(stored) : stored);
    const seedChanged = mergeRanking(RANKING_SEED);
    rankingStatus.loaded = true;
    rankingStatus.lastError = null;
    console.log("Ranking carregado do Neon:", schema.onlineResults.__rows.length, "partidas,", schema.storyRecords.__rows.length, "tempos da História");
    if (!stored || seedChanged)
      await doPersist();
  } catch (e) {
    rankingStatus.loaded = false;
    rankingStatus.lastError = sanitizeError(e);
    mergeRanking(RANKING_SEED);
    console.error("Neon indisponível na subida (ranking NÃO será sobrescrito):", rankingStatus.lastError);
  }
}
async function doPersist() {
  if (!DATABASE_URL)
    return;
  {
    if (!rankingStatus.loaded) {
      await initRanking();
      if (!rankingStatus.loaded) {
        rankingStatus.dirty = true;
        return;
      }
    }
    try {
      await neonSql("INSERT INTO queen_ranking_state (id, data, updated_at) VALUES ($1, $2::jsonb, now()) " + "ON CONFLICT (id) DO UPDATE SET data = EXCLUDED.data, updated_at = now()", ["ranking", JSON.stringify(rankingState())]);
      rankingStatus.dirty = false;
      rankingStatus.lastSavedAt = Date.now();
      rankingStatus.lastError = null;
    } catch (e) {
      rankingStatus.dirty = true;
      rankingStatus.lastError = sanitizeError(e);
      console.error("Falha ao salvar ranking no Neon (tentará de novo):", rankingStatus.lastError);
    }
  }
}
var persistChain = Promise.resolve();
function persistRanking() {
  if (!DATABASE_URL)
    return Promise.resolve();
  persistChain = persistChain.then(doPersist, doPersist);
  return persistChain;
}
setInterval(() => {
  if (rankingStatus.dirty)
    persistRanking();
}, 20000).unref?.();
var shuttingDown = false;
for (const signal of ["SIGTERM", "SIGINT"]) {
  process.on(signal, () => {
    if (shuttingDown)
      return;
    shuttingDown = true;
    const done = () => process.exit(0);
    setTimeout(done, 5000).unref?.();
    persistRanking().then(done, done);
  });
}
function loadHtml() {
  const files = fs.readdirSync(process.cwd());
  const groups = new Map;
  for (const f of files) {
    const m = f.match(/^jogo-(.+)-p(\d+)-(\d+)\.txt$/);
    if (!m)
      continue;
    const key = m[1] + "|" + m[2];
    if (!groups.has(key))
      groups.set(key, { version: m[1], total: +m[2], parts: new Map });
    groups.get(key).parts.set(+m[3], f);
  }
  const candidates = [...groups.values()].filter((g) => g.parts.size === g.total && [...Array(g.total).keys()].every((i) => g.parts.has(i))).sort((a, b) => (parseInt(b.version.replace(/\D/g, ""), 10) || 0) - (parseInt(a.version.replace(/\D/g, ""), 10) || 0) || b.version.localeCompare(a.version));
  const legacy = files.filter((f) => /^jogo-parte\d+\.txt$/.test(f)).sort();
  if (legacy.length)
    candidates.push({ version: "legacy", total: legacy.length, parts: new Map(legacy.map((f, i) => [i, f])) });
  for (const g of candidates) {
    const html = Buffer.concat([...Array(g.total).keys()].map((i) => fs.readFileSync(path.join(process.cwd(), g.parts.get(i)))));
    const tail = html.subarray(html.length - 64).toString("utf8").trimEnd();
    if (tail.endsWith("</html>") && html.includes("Queen of Fadas")) {
      console.log("Jogo carregado:", g.version, g.total, "partes", html.length, "bytes");
      return { html, version: g.version, parts: g.total };
    }
    console.error("Conjunto rejeitado (incompleto/misturado):", g.version);
  }
  throw Error("Nenhum conjunto completo de partes do jogo encontrado.");
}
var loaded = loadHtml();
var HTML = loaded.html;
var HTML_MD5 = crypto.createHash("md5").update(HTML).digest("hex");
var HTML_ETAG = '"' + HTML_MD5 + '"';
var HTML_GZ = zlib.gzipSync(HTML);
console.log("HTML md5", HTML_MD5, "gzip", HTML_GZ.length, "bytes");
var CORS_HEADERS = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "POST, GET, OPTIONS",
  "Access-Control-Allow-Headers": "content-type, x-request-id",
  "Access-Control-Max-Age": "86400"
};
var json = (res, o, c = 200) => {
  res.writeHead(c, { "Content-Type": "application/json", ...CORS_HEADERS });
  res.end(JSON.stringify(o));
};
var readBody = (req) => new Promise((resolve) => {
  let d = "";
  req.on("data", (c) => d += c);
  req.on("end", () => resolve(d));
});
var server = http.createServer(async (req, res) => {
  const u = new URL(req.url, "http://x");
  const p = u.pathname;
  if (req.method === "OPTIONS") {
    res.writeHead(204, CORS_HEADERS);
    return res.end();
  }
  if (p === "/health")
    return json(res, {
      ok: true,
      version: loaded.version,
      bytes: HTML.length,
      md5: HTML_MD5,
      parts: loaded.parts,
      rooms: schema.rooms.__rows.length,
      tournaments: schema.tournaments.__rows.length,
      ranking: {
        persistence: rankingStatus.persistence,
        loaded: rankingStatus.loaded,
        dirty: rankingStatus.dirty,
        lastSavedAt: rankingStatus.lastSavedAt,
        lastError: rankingStatus.lastError,
        matches: schema.onlineResults.__rows.length,
        storyRecords: schema.storyRecords.__rows.length,
        charPicks: schema.charPicks.__rows.reduce((a, r) => a + (Number(r.picks) || 0), 0),
        stagePicks: schema.stagePicks.__rows.reduce((a, r) => a + (Number(r.picks) || 0), 0)
      }
    });
  if (req.method === "POST" && p === "/actions") {
    try {
      const { action, args } = JSON.parse(await readBody(req) || "{}");
      const def = Actions[action];
      if (!def)
        return json(res, { error: "Ação desconhecida: " + action }, 400);
      const before = rankingFingerprint();
      const data = await def.handler(ctx, args ?? {});
      if (rankingFingerprint() !== before)
        await persistRanking();
      return json(res, { data });
    } catch (e) {
      return json(res, { error: e?.message || "Erro no servidor." }, 400);
    }
  }
  if (req.headers["if-none-match"] === HTML_ETAG) {
    res.writeHead(304, { ETag: HTML_ETAG, "Cache-Control": "no-cache" });
    return res.end();
  }
  if ((req.headers["accept-encoding"] || "").includes("gzip")) {
    res.writeHead(200, {
      "Content-Type": "text/html; charset=utf-8",
      "Content-Encoding": "gzip",
      "Cache-Control": "no-cache",
      ETag: HTML_ETAG
    });
    res.end(HTML_GZ);
  } else {
    res.writeHead(200, {
      "Content-Type": "text/html; charset=utf-8",
      "Cache-Control": "no-cache",
      ETag: HTML_ETAG
    });
    res.end(HTML);
  }
});
initRanking().then(() => server.listen(PORT, () => console.log("Queen of Fadas online em", PORT)));

EOF
CMD ["node","server.js"]
