<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>GIIS BATTLE TOURNAMENT</title>
<meta name="claude:search" content="ドット絵キャラクターで遊ぶ、ローカル2人対戦のターン制バトルゲーム。キャラクターを選び、SPを溜めて技を出し合う。灰色を基調にしたシンプルな画面で、ポケモン風のシングルバトルに近い。">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link href="https://fonts.googleapis.com/css2?family=Exo+2:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#b3b3b3;--panel:#c9d1db;--ink:#111;--card:#fff;--line:#888;--acc:#3a6ea5;--dt:#c8f3f5;--hp:#2f8f5b;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#2b2e33;--panel:#3c434d;--ink:#eee;--card:#22262b;--line:#666;--acc:#6aa4e0;--dt:#244a4d;--hp:#4cc27f;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#2b2e33;--panel:#3c434d;--ink:#eee;--card:#22262b;--line:#666;--acc:#6aa4e0;--dt:#244a4d;--hp:#4cc27f;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px);background:var(--bg)}
html,body{margin:0;min-height:100%}
*,*::before,*::after{box-sizing:border-box}
body{background:var(--bg);color:var(--ink);font-family:'Exo 2','Hiragino Sans','Noto Sans JP',sans-serif}
[hidden]{display:none!important}
.scr{display:none;max-width:880px;margin:0 auto;padding:12px 14px 32px;text-align:center}
.scr.on{display:block}
.hd{display:flex;align-items:center;gap:10px;font-size:34px;letter-spacing:2px}
.hd i{flex:1;height:2px;background:var(--ink)}
.ttl{font-size:clamp(40px,11vw,76px);line-height:1.05;margin:6px 0 2px;font-weight:400}
.sub{font-size:18px;margin-bottom:16px}
h2{font-weight:400;font-size:clamp(24px,6vw,40px);margin:14px 0}
.btn{display:block;width:min(430px,100%);margin:10px auto;padding:18px;border-radius:26px;border:0;background:var(--panel);color:var(--ink);font:inherit;font-size:clamp(20px,5vw,28px);cursor:pointer}
.btn.lock{position:relative;display:flex;align-items:center;justify-content:center;gap:10px;padding:26px 10px;cursor:not-allowed;overflow:hidden}
.btn.lock .gh{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-size:clamp(24px,6vw,34px);opacity:.3;pointer-events:none}
.pl{--pl:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 30'%3E%3Cpath d='M6 13V9a6 6 0 0 1 12 0v4' fill='none' stroke='black' stroke-width='3'/%3E%3Cpath fill-rule='evenodd' d='M5 12h14a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V15a3 3 0 0 1 3-3zm7 5a2 2 0 0 0-1 3.7V24h2v-3.3A2 2 0 0 0 12 17z'/%3E%3C/svg%3E");display:inline-block;position:relative;width:32px;height:40px;flex:none;background:var(--ink);-webkit-mask:var(--pl) center/contain no-repeat;mask:var(--pl) center/contain no-repeat}
.pl.big{width:96px;height:120px}
.btn.lock b{position:relative;background:var(--panel);font-size:14px;border:2px solid var(--ink);padding:3px 10px;font-weight:600}
.mini{border:1px solid var(--line);background:var(--panel);color:var(--ink);font:inherit;border-radius:10px;padding:8px 12px;cursor:pointer}
.ver{text-align:right;font-size:24px;margin-top:20px}
.gacha{text-align:left;font-size:26px;margin-top:8px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);max-width:440px;margin:8px auto;background:var(--card);border:1px solid var(--ink)}
.grid button{padding:16px 4px;border:1px solid var(--line);background:var(--card);color:var(--ink);font:inherit;font-size:clamp(15px,4vw,19px);cursor:pointer}
.grid button:disabled{color:var(--ink);opacity:.7}
.grid .a0{box-shadow:inset 0 0 0 3px #d33}.grid .a1{box-shadow:inset 0 0 0 3px #36c}.grid .a0.a1{box-shadow:inset 0 0 0 3px #d33,inset 0 0 0 6px #36c}
.sides{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:10px}
.side{background:var(--panel);border-radius:16px;padding:8px;border:3px solid transparent}
.side.act{border-color:var(--acc)}
.lab{font-size:clamp(30px,8vw,48px);cursor:pointer;line-height:1.1}
.row{display:flex;align-items:center;justify-content:center;gap:2px}
.ar{border:0;background:none;color:var(--ink);font:inherit;font-size:clamp(30px,8vw,52px);padding:0 4px;cursor:pointer}
.spr{aspect-ratio:1;object-fit:contain;image-rendering:pixelated;max-width:100%}
.ph{display:flex;align-items:center;justify-content:center;background:var(--card);border-radius:10px;font-size:13px}
.lk{border:0;background:none;color:var(--ink);font:inherit;font-size:clamp(16px,4vw,22px);text-decoration:underline;cursor:pointer;margin-top:4px}
.go{margin:16px auto 0}
.modal{display:none;position:fixed;inset:0;background:#0007;z-index:9;align-items:center;justify-content:center;padding:16px}
.modal.on{display:flex}
.card{background:var(--dt);color:var(--ink);border-radius:20px;padding:16px 18px;max-width:480px;max-height:82vh;overflow:auto;text-align:left;font-size:14px}
.card h3{text-align:center;text-decoration:underline;font-weight:400;font-size:22px;margin:0 0 8px}
.card h4{text-align:center;font-weight:400;font-size:20px;margin:8px 0 4px}
.card .md{font-weight:600;text-decoration:underline;margin-top:6px}
.pn{background:var(--panel);border-radius:14px;padding:10px;margin-top:10px;text-align:left}
.bar{height:8px;background:var(--line);border-radius:20px;overflow:hidden;margin:6px 0}.bar div{height:100%;background:var(--hp)}
.sm{font-size:12px}
.mv{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:8px;margin-top:8px}
.mv button,.qc button{border:1px solid var(--line);border-radius:10px;padding:10px;background:var(--card);color:var(--ink);font:inherit;text-align:left;cursor:pointer}
.mv button:disabled{opacity:.4}
.mv .ps{border-style:dashed}
.pri{background:var(--acc)!important;color:#fff!important;text-align:center!important;font-weight:600}
#lg{max-height:170px;overflow:auto;font-size:12px}
.hud{display:grid;grid-template-columns:1fr auto 1fr;gap:8px;align-items:start;text-align:left}
.hp{background:var(--panel);border-radius:12px;padding:8px 10px;border:3px solid transparent;cursor:pointer;min-width:0}
.hp.act{border-color:var(--acc)}
.hn{display:flex;justify-content:space-between;gap:6px;font-size:13px}
.hb{height:14px;margin:4px 0 2px}.sb{height:8px;margin:4px 0 2px}.sb div{background:var(--acc)}
#h1{text-align:right}#h1 .bar div{margin-left:auto}
.mid{text-align:center;min-width:104px;max-width:30vw}
.mid b{font-size:clamp(20px,6vw,32px);display:block}
.stage{display:flex;align-items:flex-end;justify-content:space-between;margin:14px 0 4px}
.stage .vs{font-size:clamp(22px,6vw,36px);opacity:.5}
#c1 .spr:not(.ph){transform:scaleX(-1)}
.orbs{display:flex;flex-wrap:wrap;gap:12px;justify-content:center;margin-top:10px}
.orb{width:92px;height:92px;border-radius:50%;border:3px solid var(--ink);background:var(--card);color:var(--ink);font:inherit;font-size:13px;font-weight:600;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;padding:6px;cursor:pointer;line-height:1.2;text-align:center}
.orb .sm{font-weight:400}
.orb.sub{width:64px;height:64px;font-size:11px;border-width:2px;border-style:dashed}
.orb:disabled{opacity:.35;cursor:not-allowed}
@media(max-width:520px){.orb{width:80px;height:80px;font-size:12px}.orb.sub{width:60px;height:60px}}
.pw{width:min(320px,100%);padding:12px;border-radius:12px;border:1px solid var(--line);background:var(--card);color:var(--ink);font:inherit;font-size:20px;text-align:center}
#c0,#c1{position:relative}
.fx{position:fixed;left:0;right:0;top:32%;text-align:center;font-size:clamp(28px,9vw,64px);font-weight:600;letter-spacing:2px;color:#fff;-webkit-text-stroke:2px #000;paint-order:stroke fill;pointer-events:none;opacity:0;z-index:8}
.fx.go{animation:bn 1s ease-out}
.fx.atk{color:#ff5a4d}.fx.heal{color:#5be08a}.fx.rage{color:#ffb040}.fx.mood{color:#c08bff}.fx.ult{color:#ffe14d;font-size:clamp(32px,11vw,84px)}
@keyframes bn{0%{opacity:0;transform:translateX(-60%) scale(.7)}15%{opacity:1;transform:none}75%{opacity:1}100%{opacity:0;transform:translateX(30%) scale(1.1)}}
.hit{animation:hit .5s}.up{animation:up .7s}
@keyframes hit{0%,100%{transform:none;filter:none}20%{transform:translateX(-12px);filter:brightness(2.2) saturate(0)}40%{transform:translateX(12px)}60%{transform:translateX(-8px)}80%{transform:translateX(6px)}}
@keyframes up{0%,100%{filter:none}50%{filter:brightness(1.5) drop-shadow(0 0 12px #5be08a)}}
.pop{position:absolute;left:50%;top:0;transform:translateX(-50%);font-size:30px;font-weight:600;color:#ff5a4d;-webkit-text-stroke:1px #000;pointer-events:none;animation:pp .65s ease-out forwards}
.pop.g{color:#5be08a}
@keyframes pp{from{opacity:1;top:25%}to{opacity:0;top:-25%}}
.flash{position:fixed;inset:0;background:#fff;opacity:0;pointer-events:none;z-index:7}.flash.go{animation:fl .5s}
@keyframes fl{0%{opacity:.8}100%{opacity:0}}
.gacha{display:flex;flex-direction:column;align-items:flex-start;gap:6px}
.stage{position:relative;padding:12px 8px 0;border-bottom:4px solid var(--ink);border-radius:16px 16px 0 0;background:radial-gradient(circle at 18% 100%,#d3343a55,transparent 50%),radial-gradient(circle at 82% 100%,#3a6ee055,transparent 50%),linear-gradient(180deg,transparent,#0002)}
#c0::after,#c1::after{content:'';display:block;height:16px;margin:-8px auto 0;width:92%;border-radius:50%;background:radial-gradient(ellipse at center,#0008,transparent 70%)}
.stage .spr:not(.ph){animation:bob 1.8s ease-in-out infinite}
@keyframes bob{50%{translate:0 -6px}}
.hp{border:0;border-top:5px solid var(--line);border-radius:0}
#h0{border-top-color:#d9443a;clip-path:polygon(0 0,100% 0,calc(100% - 14px) 100%,0 100%);padding-right:22px}
#h1{border-top-color:#3a6ee0;clip-path:polygon(14px 0,100% 0,100% 100%,0 100%);padding-left:22px}
.hp.act{box-shadow:inset 0 0 0 2px var(--acc);transform:translateY(-2px)}
.hb{height:16px}.hb div{transition:width .6s ease-out}.sb div{transition:width .4s}
.mid b{letter-spacing:3px;text-shadow:0 2px 0 var(--line)}
.orb{box-shadow:0 4px 0 var(--ink);transition:transform .12s}
.orb:hover:not(:disabled){transform:translateY(-3px) scale(1.06)}
.orb.r{border-color:#e0453a;box-shadow:0 4px 0 #e0453a}.orb.g{border-color:#2f9f5b;box-shadow:0 4px 0 #2f9f5b}.orb.o{border-color:#d98a1c;box-shadow:0 4px 0 #d98a1c}.orb.y{border-color:#d4b000;box-shadow:0 4px 0 #d4b000}
@media(prefers-reduced-motion:reduce){.fx.go,.hit,.up,.pop,.flash.go{animation-duration:.01s}.stage .spr{animation:none}.cut.go,.cut.go .cb,.cb::before{animation-duration:.01s}}
.cut{position:fixed;inset:0;z-index:9;pointer-events:none;visibility:hidden;background:#000a}
.cut.go{visibility:visible;animation:cbg 1.1s forwards}
.cb{position:absolute;left:-10%;right:-10%;top:28%;height:40%;transform:skewY(-6deg) translateX(-110%);background:linear-gradient(90deg,var(--c1),var(--c2));display:flex;align-items:center;justify-content:space-around;overflow:hidden;border-block:4px solid #fff}
.cut.p2 .cb{flex-direction:row-reverse}
.cut.go .cb{animation:cin 1.1s cubic-bezier(.2,.9,.3,1) forwards}
.cb::before{content:'';position:absolute;inset:0;background:repeating-linear-gradient(90deg,#fff3 0 6px,transparent 6px 46px);animation:sl .3s linear infinite}
.cs{position:relative;transform:skewY(6deg)}
.cs .spr{width:auto!important;height:min(34vh,60vw)}
.cut.p2 .cs .spr:not(.ph){transform:scaleX(-1)}
.cn{position:relative;font-size:clamp(26px,8vw,62px);font-weight:600;color:#fff;-webkit-text-stroke:2px #000;paint-order:stroke fill;text-shadow:0 4px 0 #0008;transform:skewY(6deg);max-width:60%;line-height:1.15}
@keyframes cbg{0%{opacity:0}10%{opacity:1}85%{opacity:1}100%{opacity:0}}
@keyframes cin{0%{transform:skewY(-6deg) translateX(-110%)}18%{transform:skewY(-6deg) translateX(0)}82%{transform:skewY(-6deg) translateX(0)}100%{transform:skewY(-6deg) translateX(110%)}}
@keyframes sl{to{background-position:46px 0}}
.snd{position:fixed;right:10px;top:calc(8px + env(safe-area-inset-top,0px));z-index:6;border:1px solid var(--line);background:var(--panel);color:var(--ink);font:inherit;font-size:13px;border-radius:20px;padding:6px 12px;cursor:pointer}
</style>
</head>
<body>

<section id="title" class="scr on">
 <div class="hd"><i></i>-GIIS-<i></i></div>
 <h1 class="ttl">BATTLE<br>TOURNAMENT</h1>
 <div class="sub">テストプレイバージョン</div>
 <button class="btn" onclick="go('mode')">バトルモード選択</button>
 <div class="btn lock"><span class="gh">キャラ一覧</span><i class="pl"></i><b>アップデートをお待ちください</b></div>
 <div class="btn lock"><span class="gh">その他設定</span><i class="pl"></i><b>アップデートをお待ちください</b></div>
 <div class="gacha">スキンガチャ<i class="pl big"></i></div>
 <div class="ver">ver.0.0</div>
</section>

<section id="mode" class="scr">
 <div class="hd"><i></i>-GIIS-<i></i></div>
 <h2>バトルモードを選択してください</h2>
 <button class="btn" onclick="go('select');rs()">シングルバトル</button>
 <div class="btn lock"><span class="gh">ダブルバトル</span><i class="pl"></i><b>アップデートをお待ちください</b></div>
 <button class="btn" onclick="olOpen()">オンライン対戦</button>
 <button class="mini" onclick="go('title')">戻る</button>
</section>

<section id="select" class="scr">
 <h2>キャラクターを選択してください</h2>
 <div class="grid" id="gr"></div>
 <div class="grid" style="border-top:0"><div style="grid-column:1/4;padding:12px;font-size:14px">🔒 新キャラクター実装をお待ちください</div></div>
 <div class="sides" id="sd"></div>
 <button class="btn pri go" id="st">バトル開始</button>
 <button class="mini" style="margin-top:10px" onclick="go('mode')">戻る</button>
</section>

<section id="lobby" class="scr">
 <h2>オンライン対戦</h2>
 <div class="pn" id="l1" style="text-align:center">
  <p class="sm">同じ合言葉を入力した2人が、同じ部屋で対戦します。</p>
  <input id="pw" class="pw" maxlength="20" placeholder="合言葉">
  <button class="btn pri" id="lenter" style="margin-top:10px;font-size:20px">入室する</button>
 </div>
 <div class="pn" id="l2" hidden style="text-align:center">
  <b id="lr"></b>
  <p id="ls" class="sm"></p>
  <p class="sm">自分のキャラクターを選んでください。</p>
  <div class="grid" id="lc"></div>
  <button class="btn pri" id="lgo" hidden style="font-size:20px">バトル開始</button>
 </div>
 <p id="lm" class="sm"></p>
 <button class="mini" onclick="olLeave()">戻る</button>
</section>

<section id="bt" class="scr">
 <div class="hud">
  <div class="hp" id="h0" onclick="dtl(P[0].name,P[0])"></div>
  <div class="mid"><b id="rd"></b><div id="fld" class="sm"></div><div id="ord" class="sm"></div></div>
  <div class="hp" id="h1" onclick="dtl(P[1].name,P[1])"></div>
 </div>
 <div class="stage"><div id="c0"></div><div class="vs">VS</div><div id="c1"></div></div>
 <div class="pn" id="ho" hidden style="text-align:center"><b id="ht"></b><p class="sm">画面を操作するプレイヤーに渡してください。</p><button class="btn pri" id="rdy" style="margin:0 auto;font-size:18px">準備完了・操作する</button></div>
 <div class="pn" id="ac" hidden>
  <b id="an"></b><div id="rn" class="sm" hidden></div>
  <div class="orbs" id="mv"></div>
  <div class="sm" style="margin-top:6px">技を選ぶと詳細が出ます。「発動」かダブルクリックで使用します。</div>
  <div id="dt" hidden class="pn" style="background:var(--card)"><b id="dn"></b> <span id="dc" class="sm"></span><p id="dd" style="margin:6px 0"></p><button class="mini pri" id="dg">発動</button></div>
  <div id="qz" hidden class="pn qc" style="background:var(--card)"><b>国語の問題</b><div id="qq" style="margin:6px 0"></div><div id="qa" class="mv"></div><div id="qr" class="sm"></div></div>
 </div>
 <div class="pn"><b>バトルログ</b><div id="lg"></div></div>
 <button class="mini" style="margin-top:10px" onclick="again()">最初からやり直す</button>
</section>

<section id="rs" class="scr">
 <h2 id="wn"></h2>
 <p>バトル終了！</p>
 <button class="btn pri" onclick="again()">もう一度対戦する</button>
</section>

<div class="fx" id="fx"></div><div class="flash" id="flash"></div>
<div class="cut" id="cut"><div class="cb"><div class="cs" id="cs"></div><div class="cn" id="cn"></div></div></div>
<button class="snd" id="snd">♪ BGM ON</button>
<div class="modal" id="md"><div class="card" id="mc"></div></div>

<script>
const $=s=>document.querySelector(s);
const IMG={Nisha:'data:image/gif;base64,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',Matsuura:'data:image/gif;base64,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'};
const G=['Nisha','Zean','Sosuke','Matsuura','Yusei'];
const D={'あつい脂肪':'受けるダメージを50％軽減する。','覚醒':'自分のターン開始時、15％の確率でSuper Zeanに変身する。','こらえる':'致死ダメージを受けたとき、1度だけHP1で耐える。','頭脳明晰':'20％の確率で相手の攻撃を回避する。','威圧感':'与えるダメージと受けるダメージが1.2倍。','狂気':'攻撃は1ターンおき。攻撃時30％で相手を混乱。HP1のとき50％で攻撃を回避（固定ダメージを除く）。','正論で論破':'ATが2倍になる。','オーマイガード状態です':'受けるダメージを50％軽減し、相手のスキル技を1度だけ無効化する。','回避':'相手の攻撃を15％の確率で回避する。','機嫌変更':'SP10を消費して明モードと暗モードを切り替える。','豊満な体':'明モード専用。受けるダメージを半減し、10％の確率で相手の通常攻撃を無効化する。相手のスキル技は無効化できない。','やつあたり':'暗モード専用。与えるダメージ2倍、受けるダメージ1.5倍。'};
const N=['通常攻撃',0,'AT分のダメージ。','n'];
const T={
 Zean:{k:'zean',at:2,hp:150,rg:1,sp:2,sk:['あつい脂肪','覚醒','こらえる'],mv:[N,['ドラえもんパンチ',10,'固定50ダメージ。','f50']]},
 'Super Zean':{k:'szean',at:150,hp:300,rg:10,sp:4,sk:['あつい脂肪','頭脳明晰','こらえる'],mv:[N,['感謝の正拳突き',20,'ATの2倍のダメージ。','dbl'],['ドラえもんパンチ・極',50,'相手を一撃で倒す。','ult']]},
 Yusei:{k:'yusei',at:100,hp:400,rg:5,sp:50,sk:['威圧感'],mv:[N,['パンチ',10,'固定150ダメージ。','f150'],['スパイクアタック',30,'ATの2倍のダメージ。','dbl']]},
 Sosuke:{k:'sosuke',at:100,hp:600,rg:20,sp:35,sk:['狂気','こらえる'],mv:[N,['暴走',50,'3ターンの間、与ダメージと被ダメージが1.5倍。','rage'],['黒閃',70,'ATにランダム倍率。','black']]},
 Matsuura:{k:'matsu',at:50,hp:200,rg:5,sp:100,sk:['正論で論破','オーマイガード状態です','回避'],mv:[['通常攻撃',0,'ATの2倍のダメージ。','n'],['言ってる意味わかるよね？',25,'固定150ダメージを与え、相手に国語フィールドを2ターン付与。','native']]},
 Nisha:{k:'nisha',at:30,hp:800,rg:20,sp:1,sk:['機嫌変更','豊満な体'],mv:[N],info:[
  ['機嫌変更（SP10）','明モードと暗モードを切り替える。'],['明モード',''],
  ['豊満な体（オート）','受けるダメージを半減し、10％の確率で相手の通常攻撃を無効化する。相手のスキル技は無効化できない。'],
  ['爆食（SP30）','自身の最大HPの15％を回復する。'],['至高の教育（必殺・SP50）','自身の最大HPの20％を回復し、2ターンの間、毎ターン最大HPの5％を回復する。'],['暗モード',''],
  ['やつあたり（オート）','与えるダメージが2倍になるが、受けるダメージも1.5倍になる。'],['爆音キレ芸（SP30）','スキルなどによる効果を無視して、固定100ダメージを与える。'],
  ['最悪な教育（必殺・SP50）','300ダメージを与えるが、与えたダメージの50％を自身も受ける。']]}
};
const Q=[['著しい','いちじるしい'],['促す','うながす'],['顕著','けんちょ'],['承る','うけたまわる'],['潔い','いさぎよい'],['趣旨','しゅし'],['妨げる','さまたげる'],['携わる','たずさわる'],['遂げる','とげる'],['貴重','きちょう'],['懸命','けんめい'],['緩やか','ゆるやか'],['著者','ちょしゃ'],['誠実','せいじつ']];
let sel=[0,3],side=0,P=[],rnd=1,ord=[],oi=0,cur=0,wait=0,end=0,logs=[],qd=null;
const go=id=>{document.querySelectorAll('.scr').forEach(e=>e.classList.toggle('on',e.id===id));scrollTo(0,0);bgmFor(id)};
const spr=(n,s)=>IMG[n]?`<img class="spr" style="width:${s}px" src="${IMG[n]}" alt="${n}">`:`<div class="spr ph" style="width:${s}px">${n}</div>`;
const log=s=>{logs.unshift(s);logs=logs.slice(0,50);$('#lg').innerHTML=logs.map(x=>'<div>• '+x+'</div>').join('')};

/* キャラ選択 */
function rs(){
 $('#gr').innerHTML=G.map((n,i)=>`<button data-i="${i}" class="${sel[0]===i?'a0 ':''}${sel[1]===i?'a1':''}">${n}</button>`).join('')+'<button disabled>🔒<br>追加予定</button>';
 $('#sd').innerHTML=[0,1].map(s=>`<div class="side ${side===s?'act':''}" data-s="${s}"><div class="lab">${s+1}P</div><div class="row"><button class="ar" data-s="${s}" data-d="-1" aria-label="前のキャラ">＜</button>${spr(G[sel[s]],170)}<button class="ar" data-s="${s}" data-d="1" aria-label="次のキャラ">＞</button></div><b>${G[sel[s]]}</b><br><button class="lk" data-s="${s}">＊キャラクター詳細</button></div>`).join('');
}
$('#gr').onclick=e=>{const b=e.target.closest('button[data-i]');if(!b)return;sel[side]=+b.dataset.i;side=1-side;rs()};
$('#sd').onclick=e=>{
 const a=e.target.closest('.ar'),l=e.target.closest('.lk'),s=e.target.closest('.side');
 if(a){const i=+a.dataset.s;sel[i]=(sel[i]+ +a.dataset.d+G.length)%G.length;side=i;rs()}
 else if(l)dtl(G[sel[+l.dataset.s]]);
 else if(s){side=+s.dataset.s;rs()}
};
function dtl(n,p){
 const t=T[n],info=t.info||[...t.sk.map(s=>[s,D[s]]),...t.mv.slice(1).map(m=>[`${m[0]}（SP${m[1]}）`,m[2]])];
 $('#mc').innerHTML=`<h3>キャラクター：${n}</h3><p style="text-align:center;margin:4px 0">HP：${p?p.hp+'/'+p.max:t.hp}　AT：${p?p.at:t.at}<br>SP回復：${p?p.rg:t.rg}　SPD：${p?Math.round(p.spd):t.sp}${p?'<br>状態：'+st(p):''}</p><h4>スキル一覧</h4>`+info.map(([a,b])=>b?`<p style="margin:4px 0"><b>${a}</b>：${b}</p>`:`<div class="md">${a}</div>`).join('');
 $('#md').classList.add('on');
}
$('#md').onclick=()=>$('#md').classList.remove('on');

/* バトル */
const mk=(n,i)=>{const t=T[n];return{i,name:n,k:t.k,at:t.at,hp:t.hp,max:t.hp,sp:0,rg:t.rg,spd:t.sp,sk:[...t.sk],mv:t.mv.map(m=>[...m]),brace:n==='Zean'||n==='Sosuke',bu:0,aw:0,n:0,rage:0,nf:0,vul:0,cf:0,sh:1,mood:'明',nr:0}};
const st=p=>[p.k==='nisha'?(p.mood==='明'?'機嫌いい（明）':'不機嫌（暗）'):'',p.rage?'暴走'+p.rage+'T':'',p.nf?'国語フィールド'+p.nf+'T':'',p.vul?'被ダメージ1.2倍':'',p.nr?'自然回復'+p.nr+'T':'',p.cf?'混乱':'',p.k==='matsu'&&p.sh?'ガード残り1回':''].filter(Boolean).join('・')||'なし';
function rf(){
 [0,1].forEach(i=>{
  const p=P[i];
  $('#h'+i).innerHTML=`<div class="hn"><b>${i+1}P ${p.name}</b><span class="sm">SPD ${Math.round(p.spd)}</span></div><div class="bar hb"><div style="width:${Math.max(0,p.hp/p.max*100)}%"></div></div><div class="sm">HP ${p.hp}/${p.max}</div><div class="bar sb"><div style="width:${p.sp}%"></div></div><div class="sm">SP ${p.sp}/100</div><div class="sm">状態：${st(p)}</div>`;
  $('#h'+i).classList.toggle('act',cur===i&&!end);
  const w=Math.max(0,p.hp/p.max*100),e=$('#h'+i).querySelector('.hb div');e.style.width=(PW[i]??100)+'%';e.style.background=w>50?'var(--hp)':w>25?'#e0a82e':'#d9443a';void e.offsetWidth;e.style.width=w+'%';PW[i]=w;
  $('#c'+i).innerHTML=spr(p.k==='szean'?'Zean':p.name,150);
 });
 const f=P.map((p,i)=>p.nf>0?`${i+1}P：国語フィールド${p.nf}T`:'').filter(Boolean);
 $('#fld').textContent='フィールド：'+(f.join('　')||'通常');
 if(FX&&FX.id!==shown){shown=FX.id;play(FX)}
 if(ON&&!ON.role){clearTimeout(ON.tm);ON.tm=setTimeout(wr,80)}
}
function start(){P=[mk(G[sel[0]],0),mk(G[sel[1]],1)];rnd=1;logs=[];end=0;FX=null;ON=null;$('#rdy').hidden=false;fight();go('bt');$('#ho').hidden=true;$('#ac').hidden=true;log('バトル開始！全キャラクターの初期SPは0。');br()}
$('#st').onclick=start;
function br(){if(end)return;ord=[0,1].filter(i=>P[i].hp>0).sort((a,b)=>P[b].spd-P[a].spd||Math.random()-.5);oi=0;$('#rd').textContent='TURN '+rnd;$('#ord').textContent='行動順：'+ord.map(i=>`${i+1}P ${P[i].name}`).join(' → ');log(`ROUND ${rnd}開始。`);na()}
function na(){if(end)return;if(oi>=ord.length){rnd++;br();return}cur=ord[oi];const p=P[cur];if(p.hp<=0){oi++;na();return}wait=1;$('#ac').hidden=true;$('#ho').hidden=false;$('#ht').textContent=`${cur+1}P の番（${p.name}）`;rf();if(ON)rdy()}
$('#rdy').onclick=rdy;
function rdy(){
 if(!wait||end)return;wait=0;const p=P[cur];p.sp=Math.min(100,p.sp+p.rg);
 if(p.name==='Zean'&&!p.aw&&Math.random()<.15){const t=T['Super Zean'];Object.assign(p,{name:'Super Zean',k:'szean',at:t.at,max:t.hp,hp:t.hp,rg:t.rg,spd:t.sp,sk:[...t.sk],mv:t.mv.map(m=>[...m]),aw:1});log('Zeanが超覚醒！HPが300に全回復！')}
 if(p.nr>0){const h=Math.min(Math.ceil(p.max*.05),p.max-p.hp);p.hp+=h;p.nr--;log(`${p.name}は自然回復でHPを${h}回復した。`)}
 if(ON&&cur!==ON.role){rt(p);return}
 $('#ho').hidden=true;$('#ac').hidden=false;$('#an').textContent=`${cur+1}P：${p.name} の行動（SP ${p.sp}/100）`;rf();
 if(p.nf>0)quiz();else moves();
}
function mvs(p){
 const a=p.k==='nisha'?[{n:'通常攻撃',c:0,d:'AT30の通常攻撃。暗モードではATが2倍（60ダメージ）。',t:'n'},{n:'機嫌変更',c:10,d:D['機嫌変更'],t:'mood'},...(p.mood==='明'?[{n:'爆食',c:30,d:'最大HPの15％を回復する。',t:'feast'},{n:'至高の教育',c:50,d:'最大HPの20％を回復し、2ターンの間、毎ターン最大HPの5％を回復する。',t:'heal'}]:[{n:'爆音キレ芸',c:30,d:'相手に固定100ダメージ。',t:'loud'},{n:'最悪な教育',c:50,d:'相手に固定300ダメージを与え、与えたダメージの50％を自身も受ける。',t:'worst'}])]:p.mv.map(m=>({n:m[0],c:m[1],d:m[2],t:m[3]}));
 return a.concat(p.sk.map(s=>({n:s,c:null,d:D[s]||'パッシブスキル。',t:'p',kind:'s'})));
}
function moves(){
 const p=P[cur],rest=p.k==='sosuke'&&p.n%2===1;
 $('#qz').hidden=true;$('#dt').hidden=true;$('#rn').hidden=!rest;$('#rn').textContent='狂気：このターンは休憩です。';
 $('#mv').innerHTML='';
 mvs(p).filter(m=>m.kind!=='s').forEach(m=>{
  const b=document.createElement('button');b.className='orb '+oc(m.t);if(m.n.length>8)b.style.fontSize='10px';
  b.innerHTML=`<b>${m.n}</b><span class="sm">SP ${m.c}</span>`;
  b.onclick=()=>dm(m,rest);b.ondblclick=()=>{if(m.kind!=='s'&&!rest)use(m)};
  if((m.c!==null&&p.sp<m.c)||(rest&&m.kind!=='s'))b.disabled=true;
  $('#mv').appendChild(b);
 });
 if(rest){const b=document.createElement('button');b.className='orb';b.textContent='休憩する';b.onclick=()=>{if(ON&&ON.role){gsend('rest');return}p.n++;fin('Sosukeは休憩した。')};$('#mv').appendChild(b)}
 [['自分の性能',cur],['相手の性能',1-cur]].forEach(([l,i])=>{const b=document.createElement('button');b.className='orb sub';b.textContent=l;b.onclick=()=>dtl(P[i].name,P[i]);$('#mv').appendChild(b)});
}
function dm(m,rest){
 const p=P[cur];$('#dt').hidden=false;$('#dn').textContent=m.n;$('#dc').textContent=m.c===null?'スキル':'SP '+m.c;$('#dd').textContent=m.d;
 $('#dg').hidden=m.kind==='s'||rest||p.sp<m.c;$('#dg').onclick=()=>use(m);
}
function quiz(){
 const q=Q[Math.floor(Math.random()*Q.length)],o=[q[1]];
 while(o.length<4){const v=Q[Math.floor(Math.random()*Q.length)][1];if(!o.includes(v))o.push(v)}
 o.sort(()=>Math.random()-.5);qd={q,o,done:0};
 $('#mv').innerHTML='';$('#dt').hidden=true;$('#qz').hidden=false;$('#qq').textContent=`「${q[0]}」の読み方は？`;$('#qr').textContent='';$('#qa').innerHTML='';
 o.forEach(x=>{const b=document.createElement('button');b.textContent=x;b.onclick=()=>aq(x);$('#qa').appendChild(b)});
}
function aq(a){
 if(!qd||qd.done)return;qd.done=1;const p=P[cur];
 if(a===qd.q[1]){$('#qr').textContent='正解！ペナルティなし。';log(`${p.name}は国語の問題に正解。`)}
 else{p.spd=Math.max(1,p.spd*.9);p.vul=2;$('#qr').textContent=`不正解！正解は${qd.q[1]}。SPEED低下・被ダメージ1.2倍。`;log(`${p.name}は国語の問題に不正解。`)}
 p.nf--;rf();$('#qa').innerHTML='';
 const b=document.createElement('button');b.className='pri';b.textContent='続ける';b.onclick=()=>{qd=null;moves()};$('#qa').appendChild(b);
}
function dmg(a,t,amt,fx,sk,ul){
 if(t.hp<=0)return 0;
 if(t.k==='matsu'&&Math.random()<.15){log('Matsuuraの回避！攻撃をかわした！');return 0}
 if(t.k==='szean'&&Math.random()<.2){log('頭脳明晰！攻撃を回避した！');return 0}
 if(t.k==='sosuke'&&t.hp===1&&!fx&&Math.random()<.5){log('Sosukeの狂気！攻撃を回避した！');return 0}
 if(t.k==='nisha'&&t.mood==='明'&&!sk&&Math.random()<.1){log('Nishaの豊満な体！通常攻撃を無効化した！');return 0}
 if(!ul&&sk&&a.k!=='matsu'&&t.k==='matsu'&&t.sh){t.sh=0;log('オーマイガード！相手の技を1度だけ無効化した！');return 0}
 let d=amt;
 if(t.k==='nisha')d*=t.mood==='明'?.5:1.5;
 if(!fx){if(t.sk.includes('あつい脂肪'))d*=.5;if(t.k==='matsu')d*=.5;if(t.k==='yusei')d*=1.2;if(t.rage>0)d*=1.5;if(t.vul>0)d*=1.2}
 d=Math.max(1,Math.floor(d));const b=t.hp;
 if(t.brace&&!t.bu&&t.hp-d<=0){t.hp=1;t.bu=1;log(`${t.name}のこらえる！HP1で耐えた！`)}else t.hp=Math.max(0,t.hp-d);
 const x=b-t.hp;lastD=x;log(`${t.name}に${x}ダメージ！`);return x;
}
function use(m){
 if(ON&&ON.role===1){gsend('use',m);return}
 const p=P[cur],t=P[1-cur];
 if(end||busy||p.sp<m.c||m.kind==='s'||(p.k==='sosuke'&&p.n%2===1))return;
 p.sp-=m.c;$('#dt').hidden=true;lastD=0;lastH=0;
 const y=m.t,heal=r=>{const h=Math.min(Math.ceil(p.max*r),p.max-p.hp);p.hp+=h;lastH=h;return h};
 let msg=m.n+'！';
 if(p.k==='sosuke')p.n++;
 if(y==='mood'){p.mood=p.mood==='明'?'暗':'明';p.sk=p.mood==='明'?['機嫌変更','豊満な体']:['機嫌変更','やつあたり'];log(`Nishaの機嫌が${p.mood==='明'?'いい（明）':'不機嫌（暗）'}モードに変わった！`)}
 else if(y==='feast')log(`NishaはHPを${heal(.15)}回復した。`);
 else if(y==='heal'){log(`NishaはHPを${heal(.2)}回復し、自然回復状態になった！`);p.nr=2}
 else if(y==='rage'){p.rage=3;msg='Sosukeは暴走状態になった！'}
 else{
  if(y==='loud'){const d=Math.min(100,t.hp);t.hp-=d;lastD=d;log(`${t.name}に固定${d}ダメージ！`)}
  else if(y==='worst'){const d=dmg(p,t,300,1,1,0),r=Math.floor(d/2);p.hp=Math.max(0,p.hp-r);log(`自分も${r}ダメージ！（与えたダメージの50％）`)}
  else if(y==='native'){t.nf=2;dmg(p,t,150,1,1,0)}
  else if(y==='f50')dmg(p,t,50,1,1,0);
  else if(y==='f150')dmg(p,t,150,1,1,0);
  else if(y==='ult')dmg(p,t,t.hp+t.max,1,1,1);
  else{
   let a=p.at*(p.k==='yusei'?1.2:1)*(p.rage>0?1.5:1);
   if(y==='n')a*=(p.k==='nisha'&&p.mood==='暗'?2:1)*(p.k==='matsu'?2:1);
   if(y==='dbl')a*=2;
   if(y==='black'){const r=Math.random()*100,u=r<10?1.5:r<35?2:r<70?2.5:r<90?3:r<98?4:5;a=p.at*u*(p.rage>0?1.5:1);msg+=` ${u}倍の攻撃！`}
   dmg(p,t,a,0,y!=='n',0);
   if(t.hp>0&&p.k==='sosuke'&&y!=='dbl'&&Math.random()<.3){t.cf=1;log(`${t.name}は混乱した！`)}
  }
 }
 FX={id:++fxId,n:m.n,y,from:cur,to:1-cur,d:y==='feast'||y==='heal'?lastH:lastD};
 $('#ac').hidden=true;rf();busy=1;
 setTimeout(()=>{busy=0;if(win())return;fin(msg)},y==='n'?700:1900);
}
function win(){
 const a=P[0].hp>0,b=P[1].hp>0;if(a&&b)return false;
 end=1;rf();$('#ac').hidden=true;$('#ho').hidden=true;
 $('#wn').textContent=!a&&!b?'引き分け！':a?'1P の勝利！':'2P の勝利！';log($('#wn').textContent);ko();return true;
}
function fin(msg){
 log(msg);const p=P[cur];
 if(p.rage>0)p.rage--;if(p.vul>0)p.vul--;if(p.cf>0)p.cf--;
 rf();if(win())return;oi++;na();
}
/* 演出 */
const PW=[100,100],oc=t=>t==='feast'||t==='heal'?'g':t==='rage'||t==='mood'?'o':t==='ult'?'y':'r';
let kod=0;
function fight(){PW[0]=PW[1]=100;kod=0;const b=$('#fx');b.className='fx ult';void b.offsetWidth;b.textContent='FIGHT!';b.className='fx ult go'}
function ko(){if(kod)return;kod=1;const b=$('#fx');b.className='fx ult';void b.offsetWidth;b.textContent='K.O.!';b.className='fx ult go';setTimeout(()=>go('rs'),1300)}
let ON=null,ph='',lastReq=0,rq=0,busy=0,FX=null,fxId=0,shown=0,lastD=0,lastH=0;
const kd=y=>y==='ult'?'ult':y==='feast'||y==='heal'?'heal':y==='rage'?'rage':y==='mood'?'mood':'atk';
const CC={atk:['#b3202a','#ff6a3d'],heal:['#1f8f50','#7be3a0'],rage:['#c96a10','#ffc04d'],mood:['#5a2fb0','#c08bff'],ult:['#b38f00','#fff07a']};
function play(f){
 if(f.y==='n'){fx2(f);return}
 const c=$('#cut'),p=P[f.from],k=kd(f.y);
 c.className='cut';c.style.setProperty('--c1',CC[k][0]);c.style.setProperty('--c2',CC[k][1]);
 $('#cs').innerHTML=spr(p.k==='szean'?'Zean':p.name,200);$('#cn').textContent=f.n;
 void c.offsetWidth;c.className='cut go p'+(f.from+1);sting();
 setTimeout(()=>fx2(f),900);
}
function fx2(f){
 const k=f.y==='ult'?'ult':f.y==='feast'||f.y==='heal'?'heal':f.y==='rage'?'rage':f.y==='mood'?'mood':'atk';
 if(f.y!=='n'){const b=$('#fx');b.className='fx '+k;void b.offsetWidth;b.textContent=f.n+'！';b.className='fx '+k+' go'}
 if(k==='ult'){const l=$('#flash');l.className='flash';void l.offsetWidth;l.className='flash go'}
 const g=k==='heal'||k==='rage'||k==='mood',el=$('#c'+(g?f.from:f.to));
 el.classList.remove('hit','up');void el.offsetWidth;el.classList.add(g?'up':'hit');
 if(k==='atk'||k==='ult'||k==='heal'){const p=document.createElement('div');p.className='pop'+(k==='heal'?' g':'');p.textContent=k==='heal'?'+'+f.d:f.d?'-'+f.d:'MISS';el.appendChild(p);setTimeout(()=>p.remove(),650)}
}
/* オンライン対戦（合言葉）: ホストがゲームを進行し、状態をdbで同期する */
const hex=s=>[...new TextEncoder().encode(s)].map(b=>b.toString(16).padStart(2,'0')).join('');
const lm=t=>{$('#lm').textContent=t};
const qw=(ref,d,m)=>{const o=ON;o.wp=(o.wp||Promise.resolve()).then(()=>ref[m](d)).catch(()=>{})};
function olOpen(){go('lobby');$('#l1').hidden=false;$('#l2').hidden=true;lm('')}
function olLeave(){
 if(ON){const o=ON;ON=null;o.us.forEach(f=>f());if(o.role)o.ref.update({guest:null,gc:null}).catch(()=>{});else{o.ref.delete().catch(()=>{});o.rr.delete().catch(()=>{})}}
 go('mode');
}
function again(){if(ON)olLeave();else{go('select');rs()}}
$('#lenter').onclick=async()=>{
 const w=$('#pw').value.trim();if(!w){lm('合言葉を入力してください。');return}
 let db=null;try{db=typeof claude!=='undefined'?await claude.use('db'):null}catch(e){}
 if(!db){lm('オンライン対戦には、claude.aiへのサインインと、このページをclaude.ai上で開いていることが必要です。');return}
 try{
  const k=hex(w),id=Math.random().toString(36).slice(2),ref=db.doc('rooms/'+k),rr=db.doc('reqs/'+k),s=await ref.get(),d=s.exists?s.data():null,now=Date.now();
  let role;
  if(!d||now-d.t>3600000){await rr.delete();await ref.set({host:id,guest:null,hc:null,gc:null,S:null,t:now});role=0}
  else if(!d.guest){await ref.update({guest:id,t:now});role=1}
  else{lm('この合言葉の部屋は満員です。別の合言葉にしてください。');return}
  ON={role,id,ref,rr,us:[],wp:null,tm:0,d:null};lastReq=0;rq=0;shown=0;busy=0;ph='';
  ON.us.push(ref.onSnapshot(sn=>{if(sn.exists)olSnap(sn.data())},()=>lm('接続が切れました。')));
  if(!role)ON.us.push(rr.onSnapshot(sn=>{if(sn.exists)hreq(sn.data().req)}));
  $('#l1').hidden=true;$('#l2').hidden=false;lm('');
  $('#lr').textContent=`合言葉「${w}」の部屋（あなたは ${role+1}P）`;
 }catch(e){lm(e&&e.code==='invalid_argument'?'このページに書き込む権限がありません。共有メニューで「Contributor」以上にしてもらってください。':'接続できませんでした。もう一度お試しください。')}
};
function olSnap(d){
 if(!ON)return;ON.d=d;const r=ON.role;
 if(d.S){if(r)gview(JSON.parse(d.S));return}
 const me=r?d.gc:d.hc,op=r?d.hc:d.gc;
 $('#lc').innerHTML=G.map((n,i)=>`<button data-i="${i}" class="${me===i?'a0':''}">${n}</button>`).join('');
 $('#ls').textContent=(!d.guest?'相手の入室を待っています…':`相手のキャラクター：${op==null?'選択中…':G[op]}`)+(r&&me!=null?'　ホストの開始を待っています。':'');
 $('#lgo').hidden=!(!r&&d.guest&&d.hc!=null&&d.gc!=null);
}
$('#lc').onclick=e=>{const b=e.target.closest('button');if(b&&ON&&!(ON.d&&ON.d.S))qw(ON.ref,{[ON.role?'gc':'hc']:+b.dataset.i,t:Date.now()},'update')};
$('#lgo').onclick=()=>{const d=ON.d;P=[mk(G[d.hc],0),mk(G[d.gc],1)];rnd=1;logs=[];end=0;FX=null;fight();go('bt');$('#ho').hidden=true;$('#ac').hidden=true;log('オンライン対戦開始！');br()};
function wr(){if(!ON||ON.role)return;qw(ON.ref,{S:JSON.stringify({P,rnd,ord,oi,cur,end,logs:logs.slice(0,30),ph,qd,FX,w:$('#wn').textContent}),t:Date.now()},'update')}
function rt(p){
 $('#ac').hidden=true;$('#ho').hidden=false;$('#rdy').hidden=true;$('#ht').textContent='相手の行動を待っています…';
 if(p.nf>0){quiz();ph='quiz'}else ph='moves';
 rf();
}
function hreq(r){
 if(!r||r.n<=lastReq)return;lastReq=r.n;
 if(end||busy||cur!==1)return;
 const p=P[1];
 if(r.t==='use'&&ph==='moves'){const m=mvs(p).filter(x=>x.kind!=='s')[r.i];if(m)use(m)}
 else if(r.t==='rest'&&ph==='moves'&&p.k==='sosuke'&&p.n%2===1){p.n++;fin('Sosukeは休憩した。')}
 else if(r.t==='ans'&&ph==='quiz'&&qd&&!qd.done){aq(r.a);qd=null;ph='moves';rf()}
}
function gsend(t,x){
 const q={n:++rq,t};
 if(t==='use')q.i=mvs(P[1]).filter(m=>m.kind!=='s').findIndex(m=>m.n===x.n);
 if(t==='ans')q.a=x;
 $('#ac').hidden=true;qw(ON.rr,{req:q},'set');
}
function gquiz(){
 $('#mv').innerHTML='';$('#dt').hidden=true;$('#rn').hidden=true;$('#qz').hidden=false;
 $('#qq').textContent=`「${qd.q[0]}」の読み方は？`;$('#qr').textContent='';$('#qa').innerHTML='';
 qd.o.forEach(x=>{const b=document.createElement('button');b.textContent=x;b.onclick=()=>gsend('ans',x);$('#qa').appendChild(b)});
}
function gview(s){
 ({P,rnd,ord,oi,cur,end,logs,ph,qd,FX}=s);
 $('#rd').textContent='TURN '+rnd;
 $('#ord').textContent='行動順：'+ord.map(i=>`${i+1}P ${P[i].name}`).join(' → ');
 $('#lg').innerHTML=logs.map(x=>'<div>• '+x+'</div>').join('');
 if(!$('#bt').classList.contains('on')&&!$('#rs').classList.contains('on')){go('bt');fight()}
 rf();
 if(end){$('#ac').hidden=true;$('#ho').hidden=true;$('#wn').textContent=s.w;ko();return}
 const mine=cur===1;
 $('#ho').hidden=mine;$('#rdy').hidden=true;$('#ht').textContent='相手の行動を待っています…';
 $('#ac').hidden=!mine;
 if(mine){$('#an').textContent=`2P：${P[1].name} の行動（SP ${P[1].sp}/100）`;if(ph==='quiz'&&qd)gquiz();else moves()}
}
/* BGM（Web Audioで生成したオリジナル曲） */
let AC=null,mg=null,bgm=null,want='menu',mute=0,nb=null;
const fq=n=>440*Math.pow(2,(n-69)/12);
function tn(t,n,d,ty,v){const o=AC.createOscillator(),g=AC.createGain();o.type=ty;o.frequency.value=fq(n);g.gain.setValueAtTime(.0001,t);g.gain.linearRampToValueAtTime(v,t+.012);g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g);g.connect(mg);o.start(t);o.stop(t+d+.05)}
function ns(t,d,v,f){if(!nb){nb=AC.createBuffer(1,AC.sampleRate,AC.sampleRate);const a=nb.getChannelData(0);for(let i=0;i<a.length;i++)a[i]=Math.random()*2-1}const s=AC.createBufferSource(),h=AC.createBiquadFilter(),g=AC.createGain();s.buffer=nb;h.type='highpass';h.frequency.value=f;g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.0001,t+d);s.connect(h);h.connect(g);g.connect(mg);s.start(t);s.stop(t+d+.02)}
function kick(t){const o=AC.createOscillator(),g=AC.createGain();o.frequency.setValueAtTime(150,t);o.frequency.exponentialRampToValueAtTime(40,t+.12);g.gain.setValueAtTime(.5,t);g.gain.exponentialRampToValueAtTime(.0001,t+.2);o.connect(g);g.connect(mg);o.start(t);o.stop(t+.22)}
function sting(){if(!AC||mute||!mg)return;const t=AC.currentTime;tn(t,64,.18,'sawtooth',.12);tn(t+.07,71,.18,'sawtooth',.12);tn(t+.14,76,.5,'square',.1)}
const CH={menu:[[60,64,67],[57,60,64],[53,57,60],[55,59,62]],bat:[[57,60,64],[53,57,60],[55,59,62],[52,55,59]]};
const SONG={
 menu:{bpm:84,step(i,t){
  const c=CH.menu[(i>>4)&3],s=i%16;
  if(s===0){c.forEach(n=>tn(t,n,2.6,'sine',.05));tn(t,c[0]-24,2.6,'sine',.12)}
  if(s%2===0)tn(t,c[(s/2)%3]+12,.6,'triangle',.07);
  if(s===6||s===14)tn(t,c[2]+24,.9,'sine',.045);
  if(s%4===2)ns(t,.05,.03,6000)}},
 bat:{bpm:152,step(i,t){
  const c=CH.bat[(i>>4)&3],s=i%16;
  if(s%4===0)kick(t);
  if(s%8===4)ns(t,.14,.22,1500);
  if(s%2===0){ns(t,.04,.06,7000);tn(t,c[0]-12+(s%4===2?12:0),.13,'square',.09)}
  tn(t,c[[0,1,2,1][s%4]]+12,.11,'sawtooth',.04);
  if(s===0)tn(t,c[2]+24,.5,'square',.05)}}
};
function bgmPlay(n){
 if(!AC||(bgm&&bgm.n===n))return;
 if(bgm){clearInterval(bgm.tm);bgm.g.gain.cancelScheduledValues(AC.currentTime);bgm.g.gain.setTargetAtTime(0,AC.currentTime,.15)}
 const g=AC.createGain();g.gain.value=mute?0:.5;g.connect(AC.destination);mg=g;
 const sg=SONG[n==='battle'?'bat':'menu'],dt=60/sg.bpm/4;let i=0,nx=AC.currentTime+.1;
 const tm=setInterval(()=>{while(nx<AC.currentTime+.25){sg.step(i++,nx);nx+=dt}},60);
 bgm={n,g,tm};
}
function bgmFor(id){want=id==='bt'?'battle':'menu';bgmPlay(want)}
document.addEventListener('pointerdown',()=>{
 if(!AC){try{AC=new(window.AudioContext||window.webkitAudioContext)()}catch(e){return}}
 if(AC.state==='suspended')AC.resume();bgmPlay(want);
});
document.addEventListener('visibilitychange',()=>{if(AC)document.hidden?AC.suspend():AC.resume()});
$('#snd').onclick=()=>{mute=mute?0:1;$('#snd').textContent=mute?'♪ BGM OFF':'♪ BGM ON';if(bgm)bgm.g.gain.value=mute?0:.5};
rs();
</script>
</body>
</html>
