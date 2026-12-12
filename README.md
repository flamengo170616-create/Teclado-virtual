# Teclado-virtual 
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#07110d">
<title>Lorenzo Virtual Mouse PRO</title>
<style>
:root{--bg:#07110d;--panel:#101d17;--neon:#5cff9a;--muted:#9ab6a4;--line:#244332}
*{box-sizing:border-box} html,body{margin:0;width:100%;height:100%;overflow:hidden;background:radial-gradient(circle at 50% 0,#153524,var(--bg) 60%);color:#effff4;font-family:system-ui,Arial;touch-action:none}
.app{height:100dvh;display:flex;flex-direction:column;padding:12px;gap:9px;max-width:900px;margin:auto}
header{display:flex;justify-content:space-between;align-items:center;gap:10px}
h1{font-size:23px;margin:0;letter-spacing:.5px} .sub{font-size:13px;color:var(--muted);margin-top:3px}
.pill{border:1px solid var(--line);border-radius:999px;padding:9px 13px;color:var(--neon);font-size:11px}
.status{background:#0d1912;border:1px solid var(--line);border-radius:16px;padding:13px 15px;font-size:14px;color:var(--muted)}
.status b{color:var(--neon)}
.stage{flex:0.55;min-height:90px;border:1px solid var(--line);border-radius:20px;background:linear-gradient(145deg,#0d1d14,#09120d);position:relative;overflow:hidden;display:grid;place-items:center}
.cross{width:46px;height:46px;border:1px solid #5cff9a55;border-radius:50%;position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);pointer-events:none}
.cross:before,.cross:after{content:"";position:absolute;background:#5cff9a88}
.cross:before{width:1px;height:64px;left:22px;top:-10px}.cross:after{height:1px;width:64px;top:22px;left:-10px}
#cursor{position:absolute;width:12px;height:12px;border-radius:50%;background:var(--neon);box-shadow:0 0 16px var(--neon);left:50%;top:50%;transform:translate(-50%,-50%);pointer-events:none}
.stageLabel{position:absolute;top:14px;left:14px;font-size:13px;color:#8cb39a}
.controls{display:grid;grid-template-columns:1fr 1fr;gap:10px;flex:1;min-height:0}
.card{background:#0d1912;border:1px solid var(--line);border-radius:20px;padding:12px;min-width:0;display:flex;flex-direction:column;justify-content:center}
.card h2{font-size:14px;margin:0 0 10px;color:var(--muted);font-weight:600;text-transform:uppercase;letter-spacing:.8px}
.joyArea{height:auto;flex:1;min-height:150px;display:grid;place-items:center}
.joy{width:min(38vw,230px);height:min(38vw,230px);border-radius:50%;background:radial-gradient(circle,#1b3425,#0a140e);border:2px solid #2d6844;position:relative;box-shadow:inset 0 0 20px #0008}
.knob{width:min(16vw,82px);height:min(16vw,82px);border-radius:50%;position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);background:linear-gradient(145deg,#76ffab,#1a9e55);box-shadow:0 0 18px #3cff8a77;border:2px solid #b4ffce}
.dpad{display:grid;grid-template-columns:repeat(3,1fr);grid-template-rows:repeat(3,minmax(42px,1fr));gap:7px;width:100%;max-width:260px;flex:1;min-height:150px;margin:auto}
.key{border:1px solid #326447;background:#14251a;color:#eaffef;border-radius:12px;font-weight:700;font-size:clamp(18px,4vw,26px);display:grid;place-items:center;user-select:none}
.key.active{background:#45d87d;color:#062010;box-shadow:0 0 14px #45d87d66}
.blank{visibility:hidden}
.actions{display:flex;gap:8px;margin-top:10px}
.action{flex:1;padding:clamp(11px,2.5vh,18px) 5px;border:1px solid #326447;background:#14251a;color:#eaffef;border-radius:12px;font-weight:700}
.action.active{background:#45d87d;color:#062010}
footer{display:flex;gap:8px}
footer button{flex:1;border:1px solid var(--line);border-radius:14px;background:#122219;color:#dfffea;padding:14px;font-weight:600}
.note{font-size:11px;line-height:1.45;color:#91aa99;text-align:center}
.keyboardCard .dpad{margin-top:8px}
.keyboardCard .actions .action{min-height:48px}
.mouseCard .note{padding:0 4px}
@media(max-height:650px){.app{gap:6px;padding:8px}.joy{width:min(32vw,170px);height:min(32vw,170px)}.knob{width:52px;height:52px}.dpad{grid-template-rows:repeat(3,minmax(34px,1fr));min-height:120px}.stage{min-height:65px}.card{padding:8px}}
</style>
</head>
<body>
<div class="app">
<header><div><h1>LORENZO VIRTUAL MOUSE <span style="color:#5cff9a">PRO</span></h1><div class="sub">Protótipo de controles touch • versão de teste</div></div><div class="pill">● LOCAL</div></header>
<div class="status">Estado: <b id="state">Pronto para testar</b> · Joystick: <b id="vector">0, 0</b></div>
<div class="stage" id="stage"><div class="stageLabel">ÁREA DE TESTE DO CURSOR (não controla outros apps)</div><div class="cross"></div><div id="cursor"></div></div>
<div class="controls">
<section class="card"><h2>TECLADO · 50%</h2><div class="dpad">
<div class="blank"></div><div class="key" data-key="w">W</div><div class="blank"></div>
<div class="key" data-key="a">A</div><div class="key" data-key="s">S</div><div class="key" data-key="d">D</div>
<div class="blank"></div><div class="key" data-key=" ">␣</div><div class="blank"></div>
</div><div class="actions"><button class="action" data-key="shift">SHIFT</button><button class="action" id="clickBtn">CLIQUE</button></div></section>
<section class="card"><h2>MOUSE · 50%</h2><div class="joyArea"><div class="joy" id="joy"><div class="knob" id="knob"></div></div></div><div class="note">Arraste o joystick para mover o cursor de teste.</div></section>
</div>
<footer><button id="reset">Centralizar</button><button id="help">Como usar</button></footer>
<div class="note">Este protótipo funciona dentro desta página. Uma página web comum não consegue desenhar sobre o Morrowplay nem enviar comandos para outro aplicativo.</div>
</div>
<script>
const joy=document.getElementById('joy'),knob=document.getElementById('knob'),cursor=document.getElementById('cursor'),stage=document.getElementById('stage');
const vector=document.getElementById('vector'),state=document.getElementById('state');
let dragging=false,dx=0,dy=0,px=0,py=0;
function move(e){const r=joy.getBoundingClientRect(),cx=r.left+r.width/2,cy=r.top+r.height/2;let x=e.clientX-cx,y=e.clientY-cy;const max=r.width*.31,dist=Math.hypot(x,y);if(dist>max){x=x/dist*max;y=y/dist*max}dx=x/max;dy=y/max;knob.style.left=`calc(50% + ${x}px)`;knob.style.top=`calc(50% + ${y}px)`;vector.textContent=`${dx.toFixed(1)}, ${dy.toFixed(1)}`;const sr=stage.getBoundingClientRect();px=Math.max(8,Math.min(sr.width-8,px+dx*5));py=Math.max(8,Math.min(sr.height-8,py+dy*5));cursor.style.left=px+'px';cursor.style.top=py+'px';state.textContent='Joystick em movimento'}
function center(){const sr=stage.getBoundingClientRect();px=sr.width/2;py=sr.height/2;cursor.style.left=px+'px';cursor.style.top=py+'px';dx=dy=0;knob.style.left='50%';knob.style.top='50%';vector.textContent='0, 0';state.textContent='Pronto para testar'}
joy.addEventListener('pointerdown',e=>{dragging=true;joy.setPointerCapture(e.pointerId);move(e)});
joy.addEventListener('pointermove',e=>{if(dragging)move(e)});
function end(){dragging=false;knob.style.left='50%';knob.style.top='50%';dx=dy=0;vector.textContent='0, 0';state.textContent='Pronto para testar'}
joy.addEventListener('pointerup',end);joy.addEventListener('pointercancel',end);
document.querySelectorAll('[data-key]').forEach(el=>{const k=el.dataset.key;el.addEventListener('pointerdown',e=>{e.preventDefault();el.classList.add('active');state.textContent='Tecla '+(k===' '?'ESPAÇO':k.toUpperCase())+' pressionada'});['pointerup','pointercancel','pointerleave'].forEach(ev=>el.addEventListener(ev,()=>el.classList.remove('active')))});
document.getElementById('clickBtn').addEventListener('click',()=>{state.textContent='Clique de teste acionado';document.getElementById('clickBtn').classList.add('active');setTimeout(()=>document.getElementById('clickBtn').classList.remove('active'),180)});
document.getElementById('reset').addEventListener('click',center);
document.getElementById('help').addEventListener('click',()=>alert('Arraste o joystick para mover o cursor na área de teste. Toque nas teclas para testar os botões. Isto ainda não controla o Morrowplay.'));
window.addEventListener('resize',center);center();
</script>
</body></html>
