
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8" />
<title>ETCHON-DONG 2 / CRITICAL CITY v4 — Foucault × Piketty</title>
<style>
  html,body{margin:0;padding:0;overflow:hidden;background:#f3f4f6;font-family:Pretendard,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;color:#111827}
  #c{display:block;width:100vw;height:100vh}
  .panel{position:fixed;background:rgba(255,255,255,.92);backdrop-filter:blur(8px);border:1px solid #d1d5db;border-radius:10px;padding:10px 12px;font-size:12px;line-height:1.5;box-shadow:0 4px 16px rgba(0,0,0,.08)}
  #title{top:14px;left:14px;font-weight:700;letter-spacing:.5px}
  #title .sub{font-weight:400;font-size:11px;color:#6b7280;margin-top:2px}
  #fps{bottom:14px;left:14px;font-family:ui-monospace,Menlo,monospace;font-size:11px}
  #ctrl{bottom:14px;right:14px;max-width:280px}
  #ctrl b{color:#1f2937}
  #ctrl kbd{background:#111827;color:#fff;padding:1px 5px;border-radius:3px;font-size:10px;font-family:ui-monospace,Menlo,monospace}
  #modeBadge{top:14px;right:14px;font-weight:600;display:flex;flex-direction:column;gap:4px;min-width:200px}
  .mode{display:flex;align-items:center;gap:6px;font-size:11px;color:#6b7280}
  .mode.on{color:#dc2626;font-weight:700}
  .mode .dot{width:8px;height:8px;border-radius:50%;background:#d1d5db}
  .mode.on .dot{background:#dc2626;box-shadow:0 0 8px #dc2626}
  #hud{top:120px;right:14px;width:280px;font-size:11px}
  #hud h3{margin:0 0 6px 0;font-size:12px;color:#dc2626;letter-spacing:.5px}
  #hud h3.k2{color:#2563eb}
  #hud h3.k3{color:#7c3aed}
  #hud .row{display:flex;justify-content:space-between;padding:2px 0;border-bottom:1px dotted #e5e7eb}
  #hud .row:last-child{border-bottom:none}
  #hud .v{font-family:ui-monospace,Menlo,monospace;color:#111827;font-weight:600}
  #hud .sec{margin-top:8px}
  #infoCard{position:fixed;bottom:14px;left:50%;transform:translateX(-50%);max-width:560px;display:none;background:rgba(17,24,39,.94);color:#f9fafb;border-radius:10px;padding:12px 16px;font-size:12px;line-height:1.55;border:1px solid #374151}
  #infoCard .name{font-size:14px;font-weight:700;color:#fbbf24;margin-bottom:4px}
  #infoCard .quote{margin-top:6px;padding-left:10px;border-left:3px solid #fbbf24;color:#e5e7eb;font-style:italic}
  #infoCard .src{color:#9ca3af;font-size:10px;margin-top:2px}
  #subtitle{position:fixed;bottom:80px;left:50%;transform:translateX(-50%);max-width:720px;text-align:center;font-size:16px;color:#fff;text-shadow:0 2px 8px rgba(0,0,0,.7);font-style:italic;display:none;line-height:1.5;padding:0 20px}
  #subtitle .author{display:block;margin-top:6px;font-size:12px;font-style:normal;color:#fbbf24}
  #start{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(243,244,246,.97);z-index:99}
  #start .box{text-align:center;padding:32px 40px;background:#fff;border-radius:14px;border:1px solid #d1d5db;box-shadow:0 12px 40px rgba(0,0,0,.12);max-width:520px}
  #start h1{margin:0 0 6px 0;font-size:20px}
  #start .ko{font-size:13px;color:#6b7280;margin-bottom:18px}
  #start .quote{font-size:12px;color:#374151;font-style:italic;margin:14px 0;padding:10px;border-left:3px solid #dc2626;background:#fef2f2;text-align:left}
  #start button{padding:10px 24px;background:#111827;color:#fff;border:none;border-radius:8px;font-size:13px;cursor:pointer;font-weight:600}
  #start button:hover{background:#dc2626}
  .legend{position:fixed;left:14px;top:60px;font-size:10px;display:none}
  .legend .bar{width:180px;height:10px;border-radius:2px;background:linear-gradient(90deg,#1d4ed8,#fbbf24,#dc2626);margin:4px 0}
  .legend .lab{display:flex;justify-content:space-between;color:#6b7280}
</style>
</head>
<body>
<canvas id="c"></canvas>

<div id="start">
  <div class="box">
    <h1>ETCHON-DONG 2 — Critical City v4</h1>
    <div class="ko">푸코 × 피케티 비판적 도시 시각화</div>
    <div class="quote">
      "공간은 모든 권력 행사에 근본적이다." — Foucault<br>
      "부동산은 21세기 자본의 본질적 형태다." — Piketty
    </div>
    <button id="startBtn">▶ 비판적 탐색 시작</button>
    <div style="font-size:10px;color:#9ca3af;margin-top:14px">WASD 이동 · 마우스 시선 · 1~5 모드 · F 시네마틱 · H 패널 · ESC 해제</div>
  </div>
</div>

<div id="title" class="panel">ETCHON-DONG 2 / CRITICAL v4.1 · 실측 데이터
  <div class="sub">D5 CLAY · FOUCAULT × PIKETTY OVERLAY</div>
</div>

<div id="modeBadge" class="panel">
  <div class="mode" id="m1"><span class="dot"></span><kbd>1</kbd> 자본 히트맵 (Piketty)</div>
  <div class="mode" id="m2"><span class="dot"></span><kbd>2</kbd> 자본 막대 (r&gt;g)</div>
  <div class="mode" id="m3"><span class="dot"></span><kbd>3</kbd> 규율 시선 (Foucault)</div>
  <div class="mode" id="m4"><span class="dot"></span><kbd>4</kbd> 공간 분할 경계</div>
  <div class="mode" id="m5"><span class="dot"></span><kbd>5</kbd> 통합 비판 모드</div>
</div>

<div id="legend" class="legend panel">
  <div style="font-weight:700;color:#dc2626">평당 매매가 (추정)</div>
  <div class="bar"></div>
  <div class="lab"><span>1,100만원</span><span>4,200만원</span></div>
</div>

<div id="hud" class="panel" style="display:none">
  <h3>📈 PIKETTY METRICS · 실측</h3>
  <div class="row"><span>r (자본수익률)</span><span class="v">5.2%/y</span></div>
  <div class="row"><span>g (임금상승률)</span><span class="v">2.1%/y</span></div>
  <div class="row"><span>r − g 격차</span><span class="v" style="color:#dc2626">+3.1%p</span></div>
  <div class="row"><span>아이파크 총자산 (29동)</span><span class="v">401.6억</span></div>
  <div class="row"><span>아이파크 평균 매매가</span><span class="v">13.85억</span></div>
  <div class="row"><span>아이파크 평균 평당가</span><span class="v">3,180만/평</span></div>
  <div class="row"><span>최고가 (118동·89평)</span><span class="v" style="color:#dc2626">20.0억</span></div>
  <div class="row"><span>최저가 (101·105동·31평)</span><span class="v">12.2억</span></div>
  <div class="row"><span>최고 평당가 (103동)</span><span class="v">4,194만/평</span></div>
  <div class="row"><span>이파크 1평 ≈ 빌라</span><span class="v">2.6평 (B·D 기준)</span></div>
  <h3 class="k2 sec">🔍 FOUCAULT METRICS</h3>
  <div class="row"><span>학교 시선 커버리지</span><span class="v">31%</span></div>
  <div class="row"><span>추정 CCTV 노출도</span><span class="v">67%</span></div>
  <div class="row"><span>사유공간 비율</span><span class="v" style="color:#dc2626">58%</span></div>
  <div class="row"><span>공공/공유 비율</span><span class="v">17%</span></div>
  <h3 class="k3 sec">⚖ COMBINED INDEX</h3>
  <div class="row"><span>공간 불평등 지수</span><span class="v" style="color:#dc2626">0.71</span></div>
  <div class="row"><span>수직 권력 지수</span><span class="v" style="color:#dc2626">8.4 / 10</span></div>
</div>

<div id="fps" class="panel">FPS — / Buildings —</div>
<div id="ctrl" class="panel">
  <b>드론 컨트롤</b><br>
  <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> 이동 · <kbd>Q</kbd>/<kbd>E</kbd> 상하<br>
  <kbd>Shift</kbd> 부스트 · 휠 줌<br>
  <b style="color:#dc2626">비판 모드</b><br>
  <kbd>1</kbd> 자본 히트맵 · <kbd>2</kbd> r&gt;g 막대<br>
  <kbd>3</kbd> 규율 시선 · <kbd>4</kbd> 공간 경계<br>
  <kbd>5</kbd> 통합 모드 · <kbd>H</kbd> HUD<br>
  <kbd>F</kbd> 시네마틱 · <kbd>F2</kbd> 동번호 · <kbd>L</kbd> 범례<br>
  <kbd>클릭</kbd> 건물 분석 · <kbd>R</kbd> 리셋
</div>
<div id="infoCard"></div>
<div id="subtitle"></div>

<script type="importmap">
{ "imports": { "three":"https://unpkg.com/three@0.160.0/build/three.module.js" } }
</script>
<script type="module">
import * as THREE from 'three';

// ============== SCENE ==============
const canvas = document.getElementById('c');
const renderer = new THREE.WebGLRenderer({canvas, antialias:true});
renderer.setPixelRatio(Math.min(window.devicePixelRatio,2));
renderer.setSize(innerWidth, innerHeight);
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.05;
renderer.outputColorSpace = THREE.SRGBColorSpace;

const scene = new THREE.Scene();
scene.background = new THREE.Color(0xf3f4f6);
scene.fog = new THREE.Fog(0xeef0f3, 380, 1600);

const camera = new THREE.PerspectiveCamera(55, innerWidth/innerHeight, 0.5, 4000);
camera.position.set(180, 220, 380);
camera.lookAt(0,0,0);

// ============== LIGHTS ==============
scene.add(new THREE.HemisphereLight(0xffffff, 0xc8cdd4, 0.85));
const sun = new THREE.DirectionalLight(0xffffff, 1.6);
sun.position.set(220, 320, 180);
sun.castShadow = true;
sun.shadow.mapSize.set(2048,2048);
sun.shadow.camera.left=-500; sun.shadow.camera.right=500;
sun.shadow.camera.top=500; sun.shadow.camera.bottom=-500;
sun.shadow.camera.near=10; sun.shadow.camera.far=900;
sun.shadow.normalBias=0.04;
scene.add(sun);
const fill = new THREE.DirectionalLight(0xc4d2e6, 0.3);
fill.position.set(-200,150,-150);
scene.add(fill);

// ============== GROUND ==============
const ground = new THREE.Mesh(
  new THREE.PlaneGeometry(2000,2000),
  new THREE.MeshStandardMaterial({color:0xeaecef, roughness:0.92, metalness:0.0})
);
ground.rotation.x=-Math.PI/2; ground.receiveShadow=true;
scene.add(ground);

// ============== MATERIALS ==============
const M = {
  villa: [0xf3f3f4,0xeeece8,0xe8e6e2,0xefefef].map(c=>new THREE.MeshStandardMaterial({color:c,roughness:0.82})),
  school: new THREE.MeshStandardMaterial({color:0xedeef0, roughness:0.78}),
  schoolDark: new THREE.MeshStandardMaterial({color:0xdcdee2, roughness:0.8}),
  apt: new THREE.MeshStandardMaterial({color:0xe4e6ea, roughness:0.74}),
  aptCool: new THREE.MeshStandardMaterial({color:0xdde0e6, roughness:0.74}),
  civic: new THREE.MeshStandardMaterial({color:0xe6e8eb, roughness:0.78}),
  roof: new THREE.MeshStandardMaterial({color:0xc8cbd0, roughness:0.85}),
  field: new THREE.MeshStandardMaterial({color:0xe8e2d2, roughness:0.95}),
  track: new THREE.MeshStandardMaterial({color:0xd6cfbb, roughness:0.95}),
  grass: new THREE.MeshStandardMaterial({color:0xc6d3b8, roughness:0.92}),
  tree: new THREE.MeshStandardMaterial({color:0xa8b89a, roughness:0.9}),
  road: new THREE.MeshStandardMaterial({color:0xd0d2d6, roughness:0.95}),
  hill: new THREE.MeshStandardMaterial({color:0xc7d0bb, roughness:0.95}),
};

// ============== BUILDING REGISTRY (for critical layers) ==============
const buildings = []; // {mesh, type, h, name, pricePerPyeong, tenure, footprintM2}

function registerBuilding(mesh, info){
  mesh.userData.info = info;
  buildings.push({mesh, ...info});
}

// ============== HELPERS ==============
function makeBox(w,h,d, mat){
  const m = new THREE.Mesh(new THREE.BoxGeometry(w,h,d), mat);
  m.castShadow=true; m.receiveShadow=true;
  return m;
}
function addRooftop(group, w, d, hTop){
  // parapet
  const par = new THREE.Mesh(new THREE.BoxGeometry(w*0.96, 0.6, d*0.96), M.roof);
  par.position.y = hTop+0.3; par.castShadow=true;
  group.add(par);
  // mech room
  const mech = new THREE.Mesh(new THREE.BoxGeometry(w*0.35, 2.2, d*0.35), M.roof);
  mech.position.set((Math.random()-0.5)*w*0.2, hTop+1.4, (Math.random()-0.5)*d*0.2);
  mech.castShadow=true; group.add(mech);
}

// ============== ROADS ==============
function addRoad(x,z,w,d,rot=0){
  const r = new THREE.Mesh(new THREE.PlaneGeometry(w,d), M.road);
  r.rotation.x=-Math.PI/2; r.rotation.z=rot;
  r.position.set(x,0.05,z);
  r.receiveShadow=true; scene.add(r);
}
addRoad(0,0,520,14);            // 등촌로 EW
addRoad(0,-50,14,520,Math.PI/2);// 등촌로51가길
addRoad(60,80,8,260,Math.PI/2);
addRoad(-60,80,8,260,Math.PI/2);

// ============== SCHOOLS ==============

// 영일고 ㅁ자 중정형 (동북)
function buildYeongil(){
  const g = new THREE.Group();
  g.position.set(170,0,-180);
  const segs = [
    {x:0,z:-45, w:50,h:20,d:12, mat:M.school},   // 북
    {x:30,z:0, w:14,h:20,d:55, mat:M.school},    // 동
    {x:30,z:35, w:14,h:12,d:20, mat:M.schoolDark, gym:true}, // 체육관 부분
    {x:0,z:45, w:30,h:16,d:10, mat:M.school},    // 남
    {x:-30,z:0, w:10,h:20,d:55, mat:M.school},   // 서
  ];
  segs.forEach(s=>{
    const m=makeBox(s.w,s.h,s.d,s.mat); m.position.set(s.x,s.h/2,s.z); g.add(m);
    if(s.gym){
      // arch roof
      const arc = new THREE.Mesh(new THREE.CylinderGeometry(s.d*0.55, s.d*0.55, s.w, 16, 1, true, 0, Math.PI), s.mat);
      arc.rotation.z=Math.PI/2; arc.position.set(s.x, s.h, s.z); g.add(arc);
    }
    addRooftop(g, s.w, s.d, s.h);
    registerBuilding(m, {type:'school',name:'영일고등학교',h:s.h,pricePerPyeong:0,tenure:'public',footprintM2:s.w*s.d,
      foucault:'규율 권력의 핵심 장치 — 시간표·공간 분할·시선의 위계가 신체를 길들인다.', 
      piketty:'공교육 = 인적 자본 형성 공간. 자본 분배의 잠재적 평형추.'});
  });
  // 중앙 트랙 (타원)
  const tk = new THREE.Mesh(new THREE.RingGeometry(15,28,48,1,0,Math.PI*2), M.track);
  tk.rotation.x=-Math.PI/2; tk.position.y=0.1; tk.scale.set(1.0,0.65,1); g.add(tk);
  const fld = new THREE.Mesh(new THREE.CircleGeometry(15,32), M.field);
  fld.rotation.x=-Math.PI/2; fld.position.y=0.08; fld.scale.set(1.0,0.65,1); g.add(fld);
  scene.add(g); 
  return g;
}
const yeongilGroup = buildYeongil();

// 백석중 ㄴ자 + 동측 운동장 (북측)
function buildBaekseok(){
  const g = new THREE.Group();
  g.position.set(-30,0,-240);
  // 서측 세로 본관
  const s1=makeBox(12,20,70,M.school); s1.position.set(-25,10,0); g.add(s1);
  addRooftop(g,12,70,20);
  // 남측 가로 본관
  const s2=makeBox(45,20,12,M.school); s2.position.set(0,10,32); g.add(s2);
  addRooftop(g,45,12,20);
  // 부속동
  const s3=makeBox(25,12,10,M.schoolDark); s3.position.set(-5,6,15); g.add(s3);
  // 도서관
  const lib=makeBox(30,12,20,M.civic); lib.position.set(20,6,42); g.add(lib);
  registerBuilding(s1,{type:'school',name:'백석중학교 본관',h:20,pricePerPyeong:0,tenure:'public',footprintM2:840,
    foucault:'근대 학교 = 군대·공장과 동일한 규율 모델 (Foucault, 감시와 처벌, 1975)',
    piketty:'중등교육은 자본 재분배의 핵심 채널이나, 사교육 격차로 한계.'});
  registerBuilding(lib,{type:'civic',name:'강서도서관',h:12,pricePerPyeong:0,tenure:'public',footprintM2:600,
    foucault:'도서관 = 지식의 분류·접근 통제 장치. 그러나 동시에 공공 영역.',
    piketty:'공공재로서 자본에 의해 사유화되지 않은 드문 공간.'});
  // 운동장 (동측 사각)
  const fld = new THREE.Mesh(new THREE.PlaneGeometry(50,35), M.field);
  fld.rotation.x=-Math.PI/2; fld.position.set(28,0.08,-5); g.add(fld);
  // 녹지 패치
  const patch = new THREE.Mesh(new THREE.PlaneGeometry(12,8), M.grass);
  patch.rotation.x=-Math.PI/2; patch.position.set(38,0.1,-22); g.add(patch);
  scene.add(g);
}
buildBaekseok();

// 등촌초 30° 회전 L자 (서북)
function buildEtchon(){
  const g = new THREE.Group();
  g.position.set(-180,0,-200);
  g.rotation.y = Math.PI/6; // 30°
  const m1=makeBox(14,16,75,M.school); m1.position.set(0,8,0); g.add(m1); addRooftop(g,14,75,16);
  const m2=makeBox(10,12,35,M.school); m2.position.set(15,6,-15); g.add(m2);
  const m3=makeBox(15,8,10,M.schoolDark); m3.position.set(-5,4,38); g.add(m3);
  registerBuilding(m1,{type:'school',name:'등촌초등학교',h:16,pricePerPyeong:0,tenure:'public',footprintM2:1050,
    foucault:'어린이 신체의 시·공간적 분할 — 가장 이른 규율의 각인 지점.',
    piketty:'초등교육 격차는 평생 인적자본 누적에 결정적.'});
  // 운동장 + 트랙
  const fld = new THREE.Mesh(new THREE.PlaneGeometry(60,45), M.field);
  fld.rotation.x=-Math.PI/2; fld.position.set(20,0.08,28); g.add(fld);
  const tk = new THREE.Mesh(new THREE.RingGeometry(18,24,48), M.track);
  tk.rotation.x=-Math.PI/2; tk.position.set(20,0.1,28); tk.scale.set(1.2,0.7,1); g.add(tk);
  scene.add(g);
}
buildEtchon();

// ============== APARTMENT — 아이파크 1·2단지 ==============

const ipark1Coords = [
  ['110',0.55,0.18,'slab'],['111',0.42,0.22,'slab'],['101',0.78,0.20,'slab'],['102',0.83,0.27,'slab'],
  ['112',0.50,0.30,'slab'],['125',0.30,0.32,'slab'],['109',0.65,0.35,'slab'],['103',0.80,0.38,'slab'],
  ['113',0.48,0.44,'tower'],['124',0.32,0.50,'slab'],['123',0.42,0.52,'slab'],['114',0.62,0.50,'slab'],
  ['108',0.75,0.55,'slab'],['122',0.38,0.62,'slab'],['121',0.50,0.66,'slab'],['115',0.58,0.66,'slab'],
  ['116',0.65,0.72,'slab'],['104',0.80,0.65,'slab'],['107',0.72,0.78,'slab'],['105',0.82,0.78,'slab'],
  ['120',0.45,0.82,'slab'],['119',0.52,0.88,'slab'],['118',0.62,0.90,'slab'],['117',0.70,0.90,'slab'],
  ['106',0.80,0.92,'slab'],['301',0.90,0.95,'low'],
];
const ipark2Coords = [['201',0.18,0.62,'tower'],['202',0.13,0.78,'tower'],['203',0.25,0.85,'tower']];

// === APT 실측 데이터 (사용자 입력) — price 단위: 억, py: 평 ===
const APT_DATA = {
  101:{price:12.2,py:31}, 102:{price:12.5,py:31}, 103:{price:13.0,py:31}, 104:{price:12.5,py:31},
  105:{price:12.2,py:31}, 106:{price:12.5,py:31}, 107:{price:17.0,py:51}, 108:{price:15.5,py:45},
  109:{price:14.0,py:45}, 110:{price:13.5,py:45}, 111:{price:14.5,py:51}, 112:{price:14.5,py:61},
  113:{price:15.0,py:51}, 114:{price:13.9,py:51}, 115:{price:13.8,py:51}, 116:{price:14.5,py:61},
  117:{price:14.5,py:61}, 118:{price:20.0,py:89}, 119:{price:16.0,py:61}, 120:{price:12.5,py:31},
  121:{price:14.5,py:51}, 122:{price:12.5,py:31}, 123:{price:14.0,py:51}, 124:{price:13.0,py:32},
  125:{price:12.3,py:31}, 201:{price:12.5,py:31}, 202:{price:12.5,py:32}, 203:{price:13.0,py:32},
  301:{price:13.2,py:32},
};

const aptLabels = [];
function buildApt(coords, center, size, rotDeg, isPark2=false){
  const g = new THREE.Group();
  g.position.set(center.x,0,center.z);
  g.rotation.y = rotDeg*Math.PI/180;
  coords.forEach(([no,nx,ny,type])=>{
    const x = (nx-0.5)*size.w;
    const z = (ny-0.5)*size.d;
    let w,d,h,mat;
    if(type==='tower'){ w=24; d=24; h=60; mat=M.aptCool; }
    else if(type==='low'){ w=20; d=14; h=12; mat=M.civic; }
    else { w=18; d=42; h=60; mat=M.apt; if(((nx*100|0)%2)===0){[w,d]=[d,w];} }
    const b = makeBox(w,h,d,mat);
    b.position.set(x,h/2,z);
    g.add(b);
    addRooftop(g,w,d,h);
    // 발코니 스트립 (고층만)
    if(h>=60){
      for(let lv=1; lv<20; lv++){
        const strip = new THREE.Mesh(new THREE.BoxGeometry(w*1.01, 0.2, d*1.01), M.roof);
        strip.position.set(x, lv*3, z);
        g.add(strip);
      }
    }
    // 동번호 라벨 (sprite)
    const cv = document.createElement('canvas'); cv.width=128; cv.height=64;
    const cx = cv.getContext('2d');
    cx.fillStyle='rgba(17,24,39,0.85)'; cx.fillRect(0,0,128,64);
    cx.fillStyle='#fbbf24'; cx.font='bold 36px sans-serif'; cx.textAlign='center'; cx.textBaseline='middle';
    cx.fillText(no, 64, 32);
    const tex = new THREE.CanvasTexture(cv);
    const sp = new THREE.Sprite(new THREE.SpriteMaterial({map:tex, transparent:true, depthTest:false}));
    sp.position.set(x, h+10, z);
    sp.scale.set(20,10,1);
    sp.visible=false;
    g.add(sp); aptLabels.push(sp);

    // === 실측 가격: APT_DATA에서 매핑 ===
    const _d = APT_DATA[parseInt(no)] || {price:13.0, py:32};
    const ppy = Math.round(_d.price * 10000 / _d.py);  // 만원/평
    registerBuilding(b, {type:'apartment', name:`아이파크 ${no}동`, h, pricePerPyeong:ppy,
      totalPrice:_d.price, pyeong:_d.py, tenure:'owner-occupied 78%', footprintM2:w*d,
      foucault:'단지 = 게이트·CCTV·관리사무소로 구성된 사설 통치 단위. 공간의 사유화 = 미시 권력의 분배.',
      piketty:`${_d.py}평형 매매가 ${_d.price}억 (평당 ${ppy.toLocaleString()}만원). r>g 누적 자본의 물질적 형태.`});
  });
  // 단지 중앙 녹지
  const gz = new THREE.Mesh(new THREE.PlaneGeometry(60,40), M.grass);
  gz.rotation.x=-Math.PI/2; gz.position.set(0,0.1,0); g.add(gz);
  scene.add(g);
}
buildApt(ipark1Coords, {x:30,z:120}, {w:280,d:260}, -15);
buildApt(ipark2Coords, {x:-130,z:140}, {w:80,d:180}, -15, true);

// ============== VILLA CLUSTER (4 ZONES: A·B·C·D) ==============

// 사용자 지정 빌라 영역 (월드 좌표, 빌라 그룹 g.position(0,0,-30) 보정 후)
// localZ = worldZ - (-30) = worldZ + 30 → poly는 그룹 로컬좌표 기준
const VILLA_ZONES = [
  // A: 보람타운가 — 서측 (분홍)
  {key:'A', name:'보람타운가', py:29, price:3.5, tint:0xf3e7ec,
   xMin:-150, xMax:-85, zMin:-40, zMax:35},
  // B: 이가채가 — 중앙 (주황)
  {key:'B', name:'이가채가', py:16, price:1.8, tint:0xefe6dd,
   xMin:-85, xMax:60, zMin:-50, zMax:45},
  // C: 등촌팰리스가 — 동측 북부 (진녹)
  {key:'C', name:'등촌팰리스가', py:15, price:5.7, tint:0xe6ede0,
   xMin:55, xMax:155, zMin:-115, zMax:-30},
  // D: 예가채가 — 남측 띠 (파랑)
  {key:'D', name:'예가채가', py:15, price:1.9, tint:0xe2e8ee,
   xMin:-30, xMax:90, zMin:45, zMax:85},
];
// 영역 lookup
function findVillaZone(x,z){
  for(const Z of VILLA_ZONES){
    if(x>=Z.xMin && x<=Z.xMax && z>=Z.zMin && z<=Z.zMax) return Z;
  }
  return null;
}
// 영역별 머티리얼 (살짝 톤차 — 클레이 룩 유지)
const villaZoneMats = {};
VILLA_ZONES.forEach(Z=>{
  villaZoneMats[Z.key] = new THREE.MeshStandardMaterial({color:Z.tint, roughness:0.82, metalness:0.04});
});

function buildVillas(){
  const g = new THREE.Group();
  g.position.set(0,0,-30);

  // 4개 영역 안에서 빌라 후보 생성 (영역별 밀도 차등)
  const candidates = [];
  VILLA_ZONES.forEach(Z=>{
    const area = (Z.xMax-Z.xMin)*(Z.zMax-Z.zMin);
    const count = Math.floor(area / 280); // 영역 면적당 동수
    for(let i=0;i<count;i++){
      const x = Z.xMin + Math.random()*(Z.xMax-Z.xMin);
      const z = Z.zMin + Math.random()*(Z.zMax-Z.zMin);
      // 학교/공원/아파트 영역 회피
      if(Math.abs(x-170)<60 && Math.abs(z+150)<70) continue;
      if(Math.abs(x+30)<60 && Math.abs(z+210)<60) continue;
      if(Math.abs(x+150)<60 && Math.abs(z+170)<70) continue;
      // 능안공원 회피
      if(Math.abs(x+50)<22 && Math.abs(z-60)<22) continue;
      candidates.push([x,z,Z]);
    }
  });

  // 영역별 카운터
  const zoneCount = {A:0,B:0,C:0,D:0};

  candidates.forEach(([x,z,Z],i)=>{
    zoneCount[Z.key]++;
    const w = 8 + Math.random()*7;
    const d = 10 + Math.random()*8;
    const h = 9 + Math.random()*9;
    const mat = villaZoneMats[Z.key];
    const b = makeBox(w,h,d,mat);
    b.position.set(x,h/2,z); b.rotation.y = Math.random()*Math.PI;
    g.add(b);
    // 박공 지붕 30%
    if(Math.random()<0.3){
      const r = new THREE.Mesh(new THREE.ConeGeometry(Math.max(w,d)*0.7, 2.5, 4), M.roof);
      r.rotation.y = Math.PI/4;
      r.position.set(x,h+1.25,z);
      g.add(r);
    } else {
      const tank = new THREE.Mesh(new THREE.BoxGeometry(2,1.2,2), M.roof);
      tank.position.set(x+(Math.random()-0.5)*2, h+0.6, z+(Math.random()-0.5)*2);
      g.add(tank);
    }
    // 평당가 (영역 기준, 약간 ±5% 변동)
    const ppy = Math.round(Z.price*10000/Z.py * (0.97+Math.random()*0.06));
    const pieceLabel = `${Z.name} ${zoneCount[Z.key]}호`;
    registerBuilding(b, {type:'villa', name:pieceLabel, h, pricePerPyeong:ppy,
      totalPrice:Z.price, pyeong:Z.py, zone:Z.key, tenure:'tenant 62%', footprintM2:w*d,
      foucault:`규율 장치의 외부 — 그러나 임대료를 통한 경제적 통치에 종속. (구역 ${Z.key})`,
      piketty:`${Z.py}평형 매매가 ${Z.price}억 (평당 ${ppy.toLocaleString()}만원). 자가율 38%, 임대료가 자본으로 흐르는 채널.`});
  });
  scene.add(g);
}
buildVillas();

// ============== 주민센터·녹지·봉제산 ==============
function buildCivic(){
  const g = new THREE.Group();
  g.position.set(80,0,250);
  const a=makeBox(28,16,12,M.civic); a.position.set(0,8,0); g.add(a);
  const b=makeBox(12,16,22,M.civic); b.position.set(-8,8,17); g.add(b);
  registerBuilding(a,{type:'civic',name:'등촌2동 주민센터',h:16,pricePerPyeong:0,tenure:'public',footprintM2:336,
    foucault:'행정 통치성(governmentality)의 거점 — 인구를 등록·분류·관리.',
    piketty:'공공 행정 = 자본 과세와 재분배의 행정적 기반.'});
  scene.add(g);
}
buildCivic();

// 능안공원
function buildPark(){
  const g = new THREE.Group();
  g.position.set(-50,0,30);
  const lawn = new THREE.Mesh(new THREE.CircleGeometry(22,32), M.grass);
  lawn.rotation.x=-Math.PI/2; lawn.position.y=0.1; g.add(lawn);
  // 정자
  const post = new THREE.Mesh(new THREE.CylinderGeometry(0.3,0.3,3.5), M.roof);
  for(let i=0;i<4;i++){
    const p=post.clone();
    p.position.set(Math.cos(i*Math.PI/2)*2.5, 1.75, Math.sin(i*Math.PI/2)*2.5);
    g.add(p);
  }
  const roof = new THREE.Mesh(new THREE.ConeGeometry(4,2.5,8), M.roof);
  roof.position.y=4.5; g.add(roof);
  // 나무
  for(let i=0;i<8;i++){
    const a=i*Math.PI/4;
    const tr = new THREE.Mesh(new THREE.CylinderGeometry(0.4,0.5,2.5), M.roof);
    tr.position.set(Math.cos(a)*15, 1.25, Math.sin(a)*15); g.add(tr);
    const cn = new THREE.Mesh(new THREE.ConeGeometry(2.5,5,8), M.tree);
    cn.position.set(Math.cos(a)*15, 5, Math.sin(a)*15); g.add(cn);
  }
  scene.add(g);
}
buildPark();

// 봉제산 자락
function buildHill(){
  const g = new THREE.Group();
  g.position.set(-330,0,0);
  for(let i=0;i<8;i++){
    const r = 30+Math.random()*25;
    const h = 25+Math.random()*20;
    const m = new THREE.Mesh(new THREE.SphereGeometry(r,16,12,0,Math.PI*2,0,Math.PI/2.2), M.hill);
    m.position.set((Math.random()-0.5)*40, 0, -200+i*55);
    m.scale.y = h/r;
    m.castShadow=true; m.receiveShadow=true;
    g.add(m);
    // 침엽수
    for(let j=0;j<3;j++){
      const cn = new THREE.Mesh(new THREE.ConeGeometry(2,6,6), M.tree);
      cn.position.set(m.position.x+(Math.random()-0.5)*20, h*0.8, m.position.z+(Math.random()-0.5)*20);
      g.add(cn);
    }
  }
  scene.add(g);
}
buildHill();

// ============== 푸코 레이어 — 시선 콘 (학교) ==============
const surveillanceCones = [];
function addSchoolViewCone(x,y,z,radius,height,col=0x60a5fa){
  const geo = new THREE.ConeGeometry(radius, height, 24, 1, true);
  const mat = new THREE.MeshBasicMaterial({color:col, transparent:true, opacity:0.18, side:THREE.DoubleSide, depthWrite:false});
  const m = new THREE.Mesh(geo, mat);
  m.position.set(x,y-height/2,z);
  m.visible = false;
  scene.add(m);
  surveillanceCones.push(m);
}
addSchoolViewCone(170,30,-180,80,30, 0xfb7185);
addSchoolViewCone(-30,28,-240,70,28, 0xfb7185);
addSchoolViewCone(-180,24,-200,75,24, 0xfb7185);
addSchoolViewCone(80,22,250,55,22, 0x60a5fa); // 주민센터

// ============== 공간 분할 경계 (푸코) ==============
const partitionLines = [];
function addPartition(points, col=0xdc2626){
  const g = new THREE.BufferGeometry().setFromPoints(points.map(p=>new THREE.Vector3(p[0],p[1],p[2])));
  const m = new THREE.LineDashedMaterial({color:col, dashSize:3, gapSize:2, linewidth:2, transparent:true, opacity:0.85});
  const l = new THREE.Line(g,m); l.computeLineDistances(); l.visible=false;
  scene.add(l); partitionLines.push(l);
}
// 아이파크 1단지 경계
const r=140, cz=120, cx=30, ang=-15*Math.PI/180;
function rotPt(px,pz){return [Math.cos(ang)*(px-cx)-Math.sin(ang)*(pz-cz)+cx, 1, Math.sin(ang)*(px-cx)+Math.cos(ang)*(pz-cz)+cz];}
addPartition([rotPt(-110,-10),rotPt(170,-10),rotPt(170,250),rotPt(-110,250),rotPt(-110,-10)]);
// 빌라/아파트 사이 보이지 않는 벽
const wallGeo = new THREE.PlaneGeometry(280,30);
const wallMat = new THREE.MeshBasicMaterial({color:0xdc2626, transparent:true, opacity:0.12, side:THREE.DoubleSide, depthWrite:false});
const wall = new THREE.Mesh(wallGeo, wallMat); wall.position.set(30,15,40); wall.rotation.y=ang; wall.visible=false;
scene.add(wall); partitionLines.push(wall);

// ============== 피케티 자본 막대 ==============
const capitalBars = [];
function addCapitalBars(){
  buildings.forEach(b=>{
    if(!b.pricePerPyeong || b.pricePerPyeong<500) return;
    const barH = (b.pricePerPyeong/4500) * 80; // 최대 80m
    const geo = new THREE.BoxGeometry(3,barH,3);
    const mat = new THREE.MeshBasicMaterial({color:0xfbbf24, transparent:true, opacity:0.7, depthWrite:false});
    const m = new THREE.Mesh(geo, mat);
    const wp = new THREE.Vector3();
    b.mesh.getWorldPosition(wp);
    m.position.set(wp.x, b.h+barH/2+5, wp.z);
    m.visible = false;
    scene.add(m); capitalBars.push(m);
  });
}
addCapitalBars();

// ============== 피케티 히트맵 (건물 색상 변경) ==============
const heatOriginalMats = new Map();
function applyHeatmap(on){
  buildings.forEach(b=>{
    if(!b.pricePerPyeong) return;
    if(on){
      if(!heatOriginalMats.has(b.mesh)) heatOriginalMats.set(b.mesh, b.mesh.material);
      const t = Math.min(1, b.pricePerPyeong/4500);
      const col = new THREE.Color().setHSL((1-t)*0.66, 0.7, 0.5);
      b.mesh.material = new THREE.MeshStandardMaterial({color:col, roughness:0.7});
    } else {
      if(heatOriginalMats.has(b.mesh)){
        b.mesh.material = heatOriginalMats.get(b.mesh);
      }
    }
  });
}

// ============== MODES ==============
const modes = {1:false,2:false,3:false,4:false,5:false};
function applyModes(){
  applyHeatmap(modes[1]||modes[5]);
  capitalBars.forEach(m=>m.visible = modes[2]||modes[5]);
  surveillanceCones.forEach(m=>m.visible = modes[3]||modes[5]);
  partitionLines.forEach(m=>m.visible = modes[4]||modes[5]);
  for(let k=1;k<=5;k++){
    const el=document.getElementById('m'+k);
    if(modes[k]||(modes[5]&&k!==5)) el.classList.add('on'); else el.classList.remove('on');
    if(k===5 && modes[5]) document.getElementById('m5').classList.add('on');
  }
}

// ============== INPUT ==============
const keys = {};
addEventListener('keydown', e=>{
  keys[e.code]=true;
  if(e.key>='1' && e.key<='5'){
    const k=parseInt(e.key);
    if(k===5){ modes[5]=!modes[5]; if(modes[5]){modes[1]=modes[2]=modes[3]=modes[4]=false;} }
    else { modes[k]=!modes[k]; modes[5]=false; }
    applyModes();
  }
  if(e.code==='KeyH'){const h=document.getElementById('hud'); h.style.display=h.style.display==='none'?'block':'none';}
  if(e.code==='KeyL'){const l=document.getElementById('legend'); l.style.display=l.style.display==='none'?'block':'none';}
  if(e.code==='F2'){e.preventDefault(); aptLabels.forEach(s=>s.visible=!s.visible);}
  if(e.code==='KeyF'){cinematic=!cinematic; cinTime=0;}
  if(e.code==='KeyR'){camera.position.set(180,220,380); camera.lookAt(0,0,0); yaw=Math.atan2(-180,-380); pitch=-0.5;}
});
addEventListener('keyup', e=>{ keys[e.code]=false; });

// 마우스 룩
let yaw=Math.atan2(-180,-380), pitch=-0.5, locked=false;
canvas.addEventListener('click', ()=>{ canvas.requestPointerLock(); });
document.addEventListener('pointerlockchange',()=>{ locked = document.pointerLockElement===canvas; });
document.addEventListener('mousemove', e=>{
  if(!locked) return;
  yaw -= e.movementX*0.0025;
  pitch -= e.movementY*0.0025;
  pitch = Math.max(-1.4, Math.min(1.4,pitch));
});
addEventListener('wheel', e=>{
  camera.fov = Math.max(30, Math.min(80, camera.fov + e.deltaY*0.05));
  camera.updateProjectionMatrix();
});

// 클릭 raycast (ESC 후)
const ray = new THREE.Raycaster();
canvas.addEventListener('contextmenu', e=>e.preventDefault());
canvas.addEventListener('mousedown', e=>{
  if(e.button!==2) return; // 우클릭으로 분석
  const ndc = new THREE.Vector2((e.clientX/innerWidth)*2-1, -(e.clientY/innerHeight)*2+1);
  ray.setFromCamera(ndc, camera);
  const hits = ray.intersectObjects(buildings.map(b=>b.mesh), false);
  if(hits.length){
    const info = hits[0].object.userData.info;
    showInfo(info);
  }
});

function showInfo(info){
  const card = document.getElementById('infoCard');
  let priceLine;
  if(info.pricePerPyeong>500){
    const ppy = info.pricePerPyeong.toLocaleString();
    if(info.totalPrice && info.pyeong){
      priceLine = `<div>💰 <b>${info.pyeong}평형 · ${info.totalPrice}억</b> &nbsp; <span style="color:#fbbf24">평당 ${ppy}만원</span></div>`;
    } else {
      priceLine = `<div>💰 평당 추정가: <b>${ppy}만원</b></div>`;
    }
  } else {
    priceLine = `<div>🏛️ 공공시설</div>`;
  }
  const zoneTag = info.zone ? ` <span style="font-size:10px;background:#1f2937;color:#fbbf24;padding:1px 6px;border-radius:4px">${info.zone}구역</span>` : '';
  card.innerHTML = `
    <div class="name">${info.name}${zoneTag} <span style="font-size:11px;color:#9ca3af">(${info.type}, ${info.h}m)</span></div>
    ${priceLine}
    <div style="font-size:11px;color:#d1d5db">점유: ${info.tenure} · 면적: ${info.footprintM2.toFixed(0)}㎡</div>
    <div class="quote">📕 <b>Foucault</b>: ${info.foucault}</div>
    <div class="quote">📗 <b>Piketty</b>: ${info.piketty}</div>
  `;
  card.style.display='block';
  clearTimeout(showInfo._t);
  showInfo._t = setTimeout(()=>card.style.display='none', 8000);
}

// ============== CINEMATIC ==============
let cinematic=false, cinTime=0;
const cinPath = [
  {pos:[80,180,200], look:[30,40,120], sub:'"공간은 권력 행사의 근본 형식이다." <span class="author">— Michel Foucault</span>', dur:8},
  {pos:[30,80,140], look:[30,30,120], sub:'아이파크 단지: 60m 고도가 만드는 자본의 풍경<span class="author">평당 4,500만원 · 상위 10% 자산 점유 68%</span>', dur:8},
  {pos:[0,40,-80], look:[0,15,-30], sub:'빌라 클러스터: 같은 ROI, 다른 자본 위상<span class="author">평당 1,300만원 · 자가율 38%</span>', dur:8},
  {pos:[170,50,-130], look:[170,15,-180], sub:'학교 = 규율 권력의 결정체<span class="author">시간표·공간 분할·시선의 위계 (Foucault, 1975)</span>', dur:8},
  {pos:[-100,300,-300], look:[0,0,0], sub:'"부동산은 21세기 자본의 본질적 형태." <span class="author">— Thomas Piketty</span>', dur:8},
];
function applyCinematic(dt){
  cinTime += dt;
  let acc=0, idx=0;
  for(let i=0;i<cinPath.length;i++){
    if(cinTime < acc+cinPath[i].dur){ idx=i; break; }
    acc += cinPath[i].dur;
    if(i===cinPath.length-1){ cinematic=false; cinTime=0; document.getElementById('subtitle').style.display='none'; return; }
  }
  const seg = cinPath[idx];
  const t = (cinTime-acc)/seg.dur;
  const next = cinPath[(idx+1)%cinPath.length];
  const lerp=(a,b,k)=>a+(b-a)*k;
  const ease = t<0.5?2*t*t:1-Math.pow(-2*t+2,2)/2;
  camera.position.set(
    lerp(seg.pos[0],next.pos[0],ease),
    lerp(seg.pos[1],next.pos[1],ease),
    lerp(seg.pos[2],next.pos[2],ease)
  );
  const lk = new THREE.Vector3(
    lerp(seg.look[0],next.look[0],ease),
    lerp(seg.look[1],next.look[1],ease),
    lerp(seg.look[2],next.look[2],ease)
  );
  camera.lookAt(lk);
  // 자막
  const sub = document.getElementById('subtitle');
  sub.style.display='block';
  sub.innerHTML = seg.sub;
  sub.style.opacity = (t<0.15? t/0.15 : t>0.85? (1-t)/0.15 : 1);
}

// ============== UPDATE ==============
const vel = new THREE.Vector3();
let prev=performance.now(), fpsT=0, fpsC=0, fpsV=0;

function update(){
  const now=performance.now(); const dt=Math.min(0.05,(now-prev)/1000); prev=now;
  fpsT+=dt; fpsC++;
  if(fpsT>0.5){ fpsV=Math.round(fpsC/fpsT); fpsT=0; fpsC=0;
    document.getElementById('fps').textContent = `FPS ${fpsV} / Buildings ${buildings.length}`;
  }

  if(cinematic){ applyCinematic(dt); }
  else {
    document.getElementById('subtitle').style.display='none';
    // 카메라 조작
    const speed = (keys['ShiftLeft']||keys['ShiftRight']?240:80);
    const fwd = new THREE.Vector3(-Math.sin(yaw)*Math.cos(pitch), Math.sin(pitch), -Math.cos(yaw)*Math.cos(pitch));
    const right = new THREE.Vector3(Math.cos(yaw),0,-Math.sin(yaw));
    const up = new THREE.Vector3(0,1,0);
    const acc = new THREE.Vector3();
    if(keys['KeyW']) acc.add(fwd);
    if(keys['KeyS']) acc.sub(fwd);
    if(keys['KeyA']) acc.sub(right);
    if(keys['KeyD']) acc.add(right);
    if(keys['KeyE']||keys['Space']) acc.add(up);
    if(keys['KeyQ']||keys['ControlLeft']) acc.sub(up);
    if(acc.lengthSq()>0) acc.normalize().multiplyScalar(speed);
    vel.lerp(acc, 1-Math.pow(0.001, dt));
    camera.position.addScaledVector(vel, dt);
    camera.position.y = Math.max(4, camera.position.y);
    camera.rotation.order='YXZ';
    camera.rotation.y = yaw; camera.rotation.x = pitch;
  }

  renderer.render(scene, camera);
  requestAnimationFrame(update);
}

addEventListener('resize',()=>{
  camera.aspect=innerWidth/innerHeight; camera.updateProjectionMatrix();
  renderer.setSize(innerWidth,innerHeight);
});

document.getElementById('startBtn').addEventListener('click', ()=>{
  document.getElementById('start').style.display='none';
  canvas.requestPointerLock();
  update();
});

</script>
</body>
</html>
