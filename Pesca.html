<!DOCTYPE html>
<html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Pesca Brasil</title>
<style>
html,body{margin:0;height:100%;overflow:hidden;font-family:system-ui;background:#b7a6c8}
#ui{position:fixed;inset:0;pointer-events:none;color:#fff;text-shadow:0 1px 5px #000}
#msg{position:absolute;top:10px;left:0;right:0;text-align:center;font-size:19px;font-weight:800;padding:0 8px}
#info{position:absolute;top:42px;left:0;right:0;text-align:center;font-size:14px}
#baits{position:absolute;top:68px;left:0;right:0;display:flex;gap:5px;justify-content:center;flex-wrap:wrap;padding:0 6px}
#baits button,.small{pointer-events:auto;border:2px solid #fff;background:#0007;color:#fff;border-radius:99px;padding:6px 10px;font-weight:700;font-size:12px}
#baits button.on{background:#f59e0b;color:#111}
#tw{position:absolute;left:50%;transform:translateX(-50%);bottom:112px;width:min(430px,82vw);height:16px;background:#0008;border:2px solid #fff;border-radius:99px;overflow:hidden;display:none}
#tb{height:100%;width:0;background:linear-gradient(90deg,#3f3,#ff3,#f33)}
.big{pointer-events:auto;position:absolute;bottom:20px;width:92px;height:92px;border-radius:50%;border:3px solid #fff;background:#0006;color:#fff;font-weight:800}
#act{right:18px}#canoeBtn{left:18px;width:76px;height:76px}
#move{position:absolute;left:104px;bottom:24px;display:none;gap:5px}
#move button{pointer-events:auto;width:48px;height:48px;border-radius:50%;border:2px solid #fff;background:#0006;color:#fff;font-size:19px}
#topBtns{position:absolute;right:10px;top:112px;display:flex;flex-direction:column;gap:6px}
#feed{position:fixed;inset:0;background:#111e;color:#fff;display:none;overflow:auto;padding:16px;z-index:5}
.post{background:#222;border-radius:16px;padding:12px;margin:0 auto 14px;max-width:520px}
.post img{width:100%;border-radius:12px}.post button{border:0;border-radius:99px;padding:7px 13px;font-weight:800}
#closeFeed{position:sticky;top:0;float:right}
canvas{display:block}
</style>
<script type="importmap">{"imports":{"three":"https://unpkg.com/three@0.160.0/build/three.module.js"}}</script>
</head><body>
<div id="ui">
<div id="msg">Escolha a isca, segure e solte para arremessar</div><div id="info"></div>
<div id="baits"></div><div id="tw"><div id="tb"></div></div>
<button class="big" id="canoeBtn">CANOA</button>
<div id="move"><button data-k="a">◀</button><button data-k="w">▲</button><button data-k="s">▼</button><button data-k="d">▶</button></div>
<button class="big" id="act">SEGURAR</button>
<div id="topBtns"><button class="small" id="photoBtn">📸 FOTO</button><button class="small" id="feedBtn">FEED</button></div>
</div>
<div id="feed"><button id="closeFeed">✕ Fechar</button><h2>📱 Feed dos pescadores</h2><div id="posts"></div></div>

<script type="module">
import * as THREE from 'three';

/* ===== 50 PEIXES: 25 comuns + 25 famosos =====
nome|formato|cor1|cor2|kgMin|kgMax|força|iscas boas
formatos: alto=tilápia/pacu, longo=traíra/tucunaré, bagre=bigode, redondo=piranha, gigante */
const SPECIES=`Tilápia|alto|#6b7c5e|#d8d2a8|.2|3.5|.7|minhoca,racao,milho,massa
Traíra|longo|#5a4a2e|#a8894f|.3|4|1.25|lambari,artificial
Lambari|longo|#c9d4d8|#f2c94c|.02|.25|.25|minhoca,massa
Bagre|bagre|#6e6257|#cfc4ae|.3|5|1|minhoca,camarao
Mandi|bagre|#8a7a5a|#e8ddba|.2|2.5|.8|minhoca,camarao
Piau|alto|#9aa08e|#e6e0c0|.3|3|.85|milho,massa,minhoca
Pacu|alto|#7d8478|#e8d9a8|.5|8|1.15|fruta,racao,milho
Tambaqui|alto|#5e5a4e|#c9a86a|1|25|1.5|fruta,racao
Curimbatá|longo|#a8adb0|#e8ecec|.5|6|1|massa,milho
Cascudo|bagre|#4a4038|#9a8a70|.2|3|.7|minhoca,massa
Carpa|alto|#a8843c|#e8cf8a|.5|12|1.2|milho,massa,racao
Piranha|redondo|#7a8a8a|#e05252|.1|1.5|.9|camarao,lambari,minhoca
Tucunaré|longo|#7a8a3a|#e8c94c|.5|9|1.45|artificial,lambari
Dourado|longo|#c9972e|#ffe28a|1|18|1.7|artificial,lambari
Pintado|bagre|#8a8d84|#2e2e2e|1|35|1.7|lambari,camarao,minhoca
Cachara|bagre|#9a968a|#3a3a3a|1|25|1.6|lambari,camarao
Pirarara|bagre|#7a3a2e|#e86a3a|2|45|1.9|lambari,camarao
Jaú|bagre|#5e5648|#b8a888|2|60|2|lambari,camarao
Surubim|bagre|#8d8a7a|#333|1|30|1.65|lambari,minhoca
Matrinxã|longo|#b8c4c8|#f2a03c|.5|6|1.25|fruta,artificial,lambari
Piracanjuba|longo|#c4ccd0|#f28c3c|.5|8|1.3|fruta,artificial
Bicuda|longo|#9fb4ba|#e8f0f0|.3|4|1.15|artificial,lambari
Cachorra|longo|#aebfc4|#dfe8ea|.5|12|1.45|artificial,lambari
Corvina|longo|#b0a894|#e8e0c8|.3|6|1|camarao,minhoca,artificial
Robalo|longo|#8fa3a0|#eef2ee|.5|15|1.5|camarao,artificial,lambari
Tainha|longo|#9aa5a8|#e6ecec|.3|6|.95|massa,milho
Aruanã|longo|#b8a888|#e8dcc0|1|8|1.3|lambari,artificial
Pirarucu|gigante|#6e6250|#c94c3c|5|120|2.2|lambari,artificial
Black Bass|longo|#4e6e3e|#d8e0b8|.3|5|1.35|artificial,lambari,minhoca
Traírão|longo|#4e4028|#9a7c46|1|15|1.7|lambari,artificial
Piauçu|alto|#8d9484|#ddd6b8|.5|7|1.1|milho,fruta,massa
Piapara|alto|#a39a86|#e6dcc0|.4|5|1|milho,massa,minhoca
Jundiá|bagre|#6b5e4c|#cbb astonishing|.3|6|1.05|minhoca,camarao
Bagre Africano|bagre|#5c5c58|#a8a89c|.5|15|1.4|minhoca,racao,camarao
Tilápia Saint Peter|alto|#c47a6a|#f2c9a8|.2|3|.65|racao,minhoca,milho
Tucunaré Azul|longo|#5e7d5a|#7ac9e8|.5|7|1.4|artificial,lambari
Tucunaré Açu|longo|#6e7d36|#f2d24c|1|12|1.65|artificial,lambari
Dourada|bagre|#c9b88a|#f2e6c0|1|20|1.55|lambari,camarao
Piraíba|bagre|#7d7a72|#d8d4c8|5|100|2.2|lambari
Barbado|bagre|#8a7d68|#e0d4b8|.5|8|1.2|minhoca,camarao
Jurupoca|bagre|#9a8f7a|#e8dfc8|.3|4|.95|minhoca,camarao
Sardinha de Água Doce|longo|#c8d2d6|#f2e28a|.05|.4|.3|massa,minhoca
Saguiru|longo|#b9c2b8|#eef0d8|.05|.5|.35|massa,milho
Joaninha|alto|#7d6e4e|#c9a86a|.05|.6|.45|minhoca,lambari
Acará|alto|#6e7d6a|#d8c98a|.05|.8|.5|minhoca,massa
Apaiari|alto|#5e6e62|#c94c3c|.2|2|.75|lambari,minhoca,artificial
Tamoatá|bagre|#5a4c3a|#a88f68|.1|1|.55|minhoca
Muçum|longo|#6e5638|#b89a6a|.1|1.5|.7|minhoca,lambari
Xira|alto|#98a094|#e2ddc4|.2|2.5|.8|milho,massa
Sairu|longo|#aeb8ae|#e8ecd8|.1|1.2|.6|massa,milho,minhoca`
.split('\n').map(l=>{const[n,f,c1,c2,a,b,s,isc]=l.split('|');
return{n,f,c1,c2,min:+a,max:+b,str:+s,baits:isc.split(',')}});

const BAITS=[['minhoca','🪱 Minhoca'],['racao','🟤 Ração'],['lambari','🐟 Lambari vivo'],
['milho','🌽 Milho'],['massa','🍞 Massa'],['artificial','🎣 Artificial'],
['camarao','🦐 Camarão'],['fruta','🍌 Fruta']];
let bait='minhoca';
const baitsEl=document.getElementById('baits');
BAITS.forEach(([id,label])=>{const b=document.createElement('button');b.textContent=label;
if(id===bait)b.className='on';b.onclick=()=>{bait=id;
[...baitsEl.children].forEach(x=>x.className='');b.className='on';
say('Isca: '+label+'. Segure e solte para arremessar')};baitsEl.appendChild(b)});

// ---------- cena ----------
const R=new THREE.WebGLRenderer({antialias:true,preserveDrawingBuffer:true});
R.setSize(innerWidth,innerHeight);R.setPixelRatio(Math.min(devicePixelRatio,2));
R.shadowMap.enabled=true;R.shadowMap.type=THREE.PCFSoftShadowMap;
R.toneMapping=THREE.ACESFilmicToneMapping;R.toneMappingExposure=1.15;
R.outputColorSpace=THREE.SRGBColorSpace;document.body.appendChild(R.domElement);
const scene=new THREE.Scene();scene.fog=new THREE.FogExp2(0xdcc4d4,.01);
const camera=new THREE.PerspectiveCamera(68,innerWidth/innerHeight,.05,260);
const player=new THREE.Group();player.position.set(0,0,6.3);scene.add(player);
camera.position.set(0,2.15,0);player.add(camera);

let morning=0,caught=0,lastCatch=null;
const sun=new THREE.DirectionalLight(0xffc38a,2.4);sun.castShadow=true;
sun.shadow.mapSize.set(2048,2048);
Object.assign(sun.shadow.camera,{left:-30,right:30,top:30,bottom:-30,far:100});
scene.add(sun,new THREE.HemisphereLight(0xe6d4ff,0x2c4630,1));

const sky=new THREE.Mesh(new THREE.SphereGeometry(190,32,16),new THREE.ShaderMaterial({
side:THREE.BackSide,depthWrite:false,uniforms:{m:{value:0}},
vertexShader:`varying vec3 v;void main(){v=normalize(position);gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}`,
fragmentShader:`varying vec3 v;uniform float m;void main(){float h=clamp(v.y,0.,1.);
vec3 c=mix(mix(vec3(1.,.52,.24),vec3(1.,.82,.55),m),mix(vec3(.52,.42,.74),vec3(.32,.6,.95),m),pow(h,.55));
c+=vec3(1.,.45,.12)*pow(max(dot(v,normalize(vec3(-.45,.14+m*.35,-.88))),0.),90.)*1.7;
gl_FragColor=vec4(c,1.);}`}));
scene.add(sky);

const rnd=(a,b)=>a+Math.random()*(b-a);
function tex(w,h,fn,rx=1,ry=1){const c=document.createElement('canvas');c.width=w;c.height=h;
fn(c.getContext('2d'),w,h);const t=new THREE.CanvasTexture(c);
t.wrapS=t.wrapT=THREE.RepeatWrapping;t.repeat.set(rx,ry);t.anisotropy=8;
t.colorSpace=THREE.SRGBColorSpace;return t}
const woodTex=tex(512,512,(g,w,h)=>{g.fillStyle='#8a5a33';g.fillRect(0,0,w,h);
for(let i=0;i<220;i++){g.strokeStyle=`rgba(${rnd(45,95)|0},${rnd(25,55)|0},18,${rnd(.25,.7)})`;
g.lineWidth=rnd(.6,3);g.beginPath();let y=rnd(0,h);g.moveTo(0,y);
for(let x=0;x<=w;x+=32)g.lineTo(x,y+Math.sin(x*.02+i)*rnd(1,6));g.stroke()}
for(let i=0;i<14;i++){const x=rnd(0,w),y=rnd(0,h);
for(let r=12;r>1;r-=3){g.strokeStyle='rgba(60,35,15,.55)';g.beginPath();g.ellipse(x,y,r*1.8,r,0,0,7);g.stroke()}}},1,3);
const barkTex=tex(256,512,(g,w,h)=>{g.fillStyle='#5a4030';g.fillRect(0,0,w,h);
for(let i=0;i<600;i++){g.fillStyle=`hsl(${rnd(18,35)},${rnd(25,50)}%,${rnd(12,34)}%)`;
g.fillRect(rnd(0,w),rnd(0,h),rnd(3,10),rnd(25,110))}},2,2);
const leafTex=tex(512,512,(g,w,h)=>{g.clearRect(0,0,w,h);
for(let i=0;i<3200;i++){g.save();g.translate(rnd(0,w),rnd(0,h));g.rotate(rnd(0,6.3));
const s=rnd(7,19);g.fillStyle=`hsl(${rnd(82,148)},${rnd(38,68)}%,${rnd(14,43)}%)`;
g.beginPath();g.ellipse(0,0,s,s*.38,0,0,7);g.fill();g.restore()}});
const skinTex=tex(256,256,(g,w,h)=>{g.fillStyle='#c98a63';g.fillRect(0,0,w,h);
for(let i=0;i<9000;i++){g.fillStyle=`rgba(${rnd(130,225)|0},${rnd(75,145)|0},${rnd(45,95)|0},.25)`;
g.fillRect(rnd(0,w),rnd(0,h),1.6,1.6)}});
const normalTex=tex(512,512,(g,w,h)=>{g.fillStyle='#8080ff';g.fillRect(0,0,w,h);
for(let i=0;i<800;i++){const x=rnd(0,w),y=rnd(0,h),r=rnd(10,75);
const gr=g.createRadialGradient(x,y,0,x,y,r);
gr.addColorStop(0,`rgba(${rnd(100,160)|0},${rnd(100,160)|0},255,.55)`);
gr.addColorStop(1,'rgba(128,128,255,0)');g.fillStyle=gr;g.beginPath();g.arc(x,y,r,0,7);g.fill()}},16,16);
normalTex.colorSpace=THREE.NoColorSpace;
const mudTex=tex(512,512,(g,w,h)=>{g.fillStyle='#5f4129';g.fillRect(0,0,w,h);
for(let i=0;i<13000;i++){g.fillStyle=`hsl(${rnd(20,42)},${rnd(25,55)}%,${rnd(14,38)}%)`;
g.fillRect(rnd(0,w),rnd(0,h),rnd(1,4),rnd(1,4))}},20,20);
const envTex=tex(1024,512,(g,w,h)=>{const gr=g.createLinearGradient(0,0,0,h);
gr.addColorStop(0,'#9d86c4');gr.addColorStop(.47,'#ff8f3d');gr.addColorStop(.54,'#2e5b32');gr.addColorStop(1,'#10251a');
g.fillStyle=gr;g.fillRect(0,0,w,h)});
envTex.mapping=THREE.EquirectangularReflectionMapping;scene.environment=envTex;

const M=(c,r=.85,x={})=>new THREE.MeshStandardMaterial({color:c,roughness:r,...x});
const woodMat=M(0xffffff,.8,{map:woodTex,bumpMap:woodTex,bumpScale:.6});
const greyWood=M(0x9a948a,.82,{map:woodTex,bumpMap:woodTex,bumpScale:.5});
const barkMat=M(0xffffff,.95,{map:barkTex,bumpMap:barkTex,bumpScale:1.2});
const leafMat=M(0xffffff,.9,{map:leafTex,alphaTest:.28,side:THREE.DoubleSide});

const water=new THREE.Mesh(new THREE.PlaneGeometry(180,180,80,80),
new THREE.MeshPhysicalMaterial({color:0x1d5c60,roughness:.09,transparent:true,opacity:.91,
normalMap:normalTex,normalScale:new THREE.Vector2(.5,.5),clearcoat:.75,clearcoatRoughness:.12,envMapIntensity:1.6}));
water.rotation.x=-Math.PI/2;water.receiveShadow=true;scene.add(water);
const wPos=water.geometry.attributes.position,wBase=wPos.array.slice();
const shore=new THREE.Mesh(new THREE.CircleGeometry(90,48),M(0xffffff,.96,{map:mudTex,bumpMap:mudTex,bumpScale:1}));
shore.rotation.x=-Math.PI/2;shore.position.y=-.14;shore.receiveShadow=true;scene.add(shore);

function tree(x,z,s,parent=scene,op=1){const g=new THREE.Group();
g.position.set(x,-.1,z);g.scale.setScalar(s);parent.add(g);
const bm=op<1?barkMat.clone():barkMat,lm=op<1?leafMat.clone():leafMat;
if(op<1){bm.transparent=lm.transparent=true;bm.opacity=lm.opacity=op}
const trunk=new THREE.Mesh(new THREE.CylinderGeometry(.16,.36,3.4,9),bm);
trunk.position.y=1.7;trunk.castShadow=op===1;g.add(trunk);
for(let i=0;i<6;i++){const br=new THREE.Mesh(new THREE.CylinderGeometry(.035,.1,1.8,6),bm);
br.position.set(rnd(-.6,.6),rnd(2.5,3.8),rnd(-.6,.6));
br.rotation.set(rnd(-.9,.9),rnd(0,6),rnd(-.9,.9));g.add(br)}
for(let i=0;i<8;i++){const geo=new THREE.IcosahedronGeometry(rnd(.95,1.65),2);
const p=geo.attributes.position;
for(let j=0;j<p.count;j++){const v=new THREE.Vector3().fromBufferAttribute(p,j);
v.multiplyScalar(rnd(.8,1.22));p.setXYZ(j,v.x,v.y,v.z)}
geo.computeVertexNormals();const c=new THREE.Mesh(geo,lm);
c.position.set(rnd(-1.2,1.2),rnd(3.3,5.5),rnd(-1.2,1.2));c.scale.y=rnd(.72,1.15);
c.castShadow=op===1;g.add(c)}return g}
const reflect=new THREE.Group();scene.add(reflect);
for(let i=0;i<90;i++){const x=rnd(-58,58),z=rnd(-62,-24)-Math.abs(x)*.16;
tree(x,z,rnd(1,2.4));const m=tree(x,z,rnd(1,2.4),reflect,.15);m.scale.y*=-1;m.position.y=.05}
for(let i=0;i<34;i++)tree((i%2?1:-1)*rnd(19,42),rnd(-28,12),rnd(.9,2));
const hill=new THREE.Mesh(new THREE.SphereGeometry(46,32,16),M(0x2d5a34,1,{map:leafTex}));
hill.scale.set(1.65,.3,.55);hill.position.set(0,-3,-68);scene.add(hill);

function box(w,h,d,mat,x,y,z,p=scene){const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),mat);
m.position.set(x,y,z);m.castShadow=m.receiveShadow=true;p.add(m);return m}
for(let i=0;i<14;i++)box(2.45,.15,.5,Math.random()<.45?woodMat:greyWood,rnd(-.02,.02),.74,5.6-i*.57);
for(const x of[-1.08,1.08])for(let i=0;i<5;i++){
const p=new THREE.Mesh(new THREE.CylinderGeometry(.11,.15,1.9,10),barkMat);
p.position.set(x,.05,5.2-i*1.65);p.castShadow=true;scene.add(p)}

// canoa navegável
const canoe=new THREE.Group();canoe.position.set(3.4,.12,1.5);canoe.rotation.y=.25;scene.add(canoe);
const hullShape=new THREE.Shape();
hullShape.moveTo(0,-2.3);hullShape.quadraticCurveTo(.85,-1.2,.72,.6);
hullShape.quadraticCurveTo(.6,1.8,0,2.35);hullShape.quadraticCurveTo(-.6,1.8,-.72,.6);
hullShape.quadraticCurveTo(-.85,-1.2,0,-2.3);
const hull=new THREE.Mesh(new THREE.ExtrudeGeometry(hullShape,{depth:.5,bevelEnabled:true,bevelThickness:.12,bevelSize:.1,bevelSegments:3}),woodMat);
hull.rotation.x=Math.PI/2;hull.position.y=.55;hull.castShadow=true;canoe.add(hull);
box(1.15,.09,.4,woodMat,0,.52,-.7,canoe);box(1.15,.09,.4,woodMat,0,.52,.8,canoe);
const paddle=new THREE.Group();paddle.position.set(.75,.65,.2);paddle.rotation.z=.7;canoe.add(paddle);
const pShaft=new THREE.Mesh(new THREE.CylinderGeometry(.025,.025,1.5,8),woodMat);paddle.add(pShaft);
const pBlade=new THREE.Mesh(new THREE.SphereGeometry(.22,12,8),woodMat);
pBlade.scale.set(.65,1.5,.14);pBlade.position.y=-.85;paddle.add(pBlade);

// junco e vitória-régia
const reedMat=M(0x39733a,.65,{side:THREE.DoubleSide,emissive:0x163d14,emissiveIntensity:.28});
for(let i=0;i<260;i++){const side=i%2?1:-1,x=side*rnd(2.4,16),z=rnd(-22,4),h=rnd(.9,2.1);
const blade=new THREE.Mesh(new THREE.PlaneGeometry(.045,h,1,4),reedMat);
const p=blade.geometry.attributes.position;
for(let j=0;j<p.count;j++)p.setX(j,p.getX(j)+Math.pow(p.getY(j)/h+.5,2)*rnd(.05,.32));
blade.position.set(x,h/2,z);blade.rotation.y=rnd(0,6);blade.castShadow=true;scene.add(blade);
if(i%17===0){const cat=new THREE.Mesh(new THREE.CapsuleGeometry(.045,.3,4,8),M(0x6b3d1e,.9));
cat.position.set(x,h+.05,z);scene.add(cat)}}
for(let i=0;i<36;i++){const l=new THREE.Mesh(new THREE.CircleGeometry(rnd(.35,.85),24,0,Math.PI*1.84),
M(0x2e7d3d,.45,{side:THREE.DoubleSide,emissive:0x123f18,emissiveIntensity:.25}));
l.rotation.x=-Math.PI/2;l.rotation.z=rnd(0,6);l.position.set(rnd(-16,16),.04,rnd(-22,-3));scene.add(l)}

// vapor
const mistTex=tex(256,128,(g,w,h)=>{const gr=g.createRadialGradient(128,64,2,128,64,125);
gr.addColorStop(0,'rgba(255,238,215,.9)');gr.addColorStop(1,'rgba(255,238,215,0)');
g.fillStyle=gr;g.fillRect(0,0,w,h)});
const mists=[];
for(let i=0;i<28;i++){const s=new THREE.Sprite(new THREE.SpriteMaterial({map:mistTex,transparent:true,opacity:.3,depthWrite:false}));
s.scale.set(rnd(8,18),rnd(1.1,2.5),1);s.position.set(rnd(-28,28),rnd(.35,1.1),rnd(-32,-4));
scene.add(s);mists.push(s)}

// ---------- mãos, vara, molinete ----------
const rig=new THREE.Group();rig.position.set(.3,-.36,-.78);rig.rotation.set(.24,-.1,-.34);camera.add(rig);
const skinMat=M(0xffffff,.58,{map:skinTex,bumpMap:skinTex,bumpScale:.25});
function hand(z,flip){const g=new THREE.Group();g.position.z=z;rig.add(g);
const palm=new THREE.Mesh(new THREE.SphereGeometry(.095,20,14),skinMat);
palm.scale.set(.88,.62,1.35);g.add(palm);
for(let f=0;f<4;f++){let pos=new THREE.Vector3(-.052+f*.035,.045,-.045);
for(let s=0;s<3;s++){const seg=new THREE.Mesh(new THREE.CapsuleGeometry(.017-s*.002,.045,4,10),skinMat);
seg.position.copy(pos);seg.rotation.x=1.05+s*.55;g.add(seg);
if(s===2){const nail=new THREE.Mesh(new THREE.SphereGeometry(.016,10,6),M(0xe8c8bd,.28));
nail.scale.set(.8,.25,1.25);nail.position.copy(pos).add(new THREE.Vector3(0,.045,.035));g.add(nail)}
pos.y+=.035;pos.z+=.026}}
const thumb=new THREE.Mesh(new THREE.CapsuleGeometry(.021,.075,4,10),skinMat);
thumb.position.set(.085*flip,.025,.02);thumb.rotation.set(.7,0,-.8*flip);g.add(thumb)}
hand(.2,1);hand(-.24,-1);
const corkTex=tex(256,256,(g,w,h)=>{g.fillStyle='#c79d6b';g.fillRect(0,0,w,h);
for(let i=0;i<2600;i++){g.fillStyle=`rgba(${rnd(80,140)|0},${rnd(45,85)|0},25,${rnd(.25,.85)})`;
g.beginPath();g.ellipse(rnd(0,w),rnd(0,h),rnd(1,5),rnd(.6,2.5),rnd(0,3),0,7);g.fill()}});
const cork=new THREE.Mesh(new THREE.CylinderGeometry(.033,.038,.56,18),
M(0xffffff,.85,{map:corkTex,bumpMap:corkTex,bumpScale:.5}));
cork.rotation.x=Math.PI/2;rig.add(cork);
let rodMesh=null;const guides=[];
function drawRod(bend=0){if(rodMesh){rig.remove(rodMesh);rodMesh.geometry.dispose()}
guides.forEach(g=>rig.remove(g));guides.length=0;
const pts=[];for(let i=0;i<=20;i++){const t=i/20;pts.push(new THREE.Vector3(0,bend*t*t*.62,-.28-t*2.5))}
const curve=new THREE.CatmullRomCurve3(pts);
rodMesh=new THREE.Mesh(new THREE.TubeGeometry(curve,36,.013,9),
new THREE.MeshPhysicalMaterial({color:0x3d2a18,roughness:.3,clearcoat:.85}));
rodMesh.castShadow=true;rig.add(rodMesh);
for(let i=1;i<=6;i++){const guide=new THREE.Mesh(new THREE.TorusGeometry(.028-i*.0025,.0035,8,20),
M(0xcfd6dc,.18,{metalness:1}));guide.position.copy(curve.getPoint(i/6.5));guide.position.y-=.035;
rig.add(guide);guides.push(guide)}}
drawRod();
const reel=new THREE.Group();reel.position.set(0,-.12,-.1);rig.add(reel);
const metal=M(0xe2e8ee,.18,{metalness:1,envMapIntensity:1.8});
const spool=new THREE.Mesh(new THREE.CylinderGeometry(.082,.082,.06,28),metal);
spool.rotation.z=Math.PI/2;spool.position.set(0,.045,-.055);reel.add(spool);
const handle=new THREE.Group();handle.position.x=.075;reel.add(handle);
const arm=new THREE.Mesh(new THREE.BoxGeometry(.015,.15,.02),metal);arm.position.y=.06;handle.add(arm);
const knob=new THREE.Mesh(new THREE.CapsuleGeometry(.022,.055,4,10),M(0x17191c,.4));
knob.position.set(.035,.14,0);knob.rotation.z=Math.PI/2;handle.add(knob);

// boia + isca visível
const bobber=new THREE.Group();bobber.visible=false;scene.add(bobber);
const bobTex=tex(128,128,(g,w,h)=>{g.fillStyle='#f5f5f0';g.fillRect(0,0,w,h);
g.fillStyle='#d92323';g.fillRect(0,0,w,h*.48);g.fillStyle='#f7c948';g.fillRect(0,h*.46,w,5)});
const bobBody=new THREE.Mesh(new THREE.SphereGeometry(.09,24,16),M(0xffffff,.32,{map:bobTex}));
bobBody.scale.y=1.25;bobber.add(bobBody);
const antenna=new THREE.Mesh(new THREE.CylinderGeometry(.008,.008,.17,8),M(0xff3333,.4));
antenna.position.y=.17;bobber.add(antenna);
const baitMesh=new THREE.Group();baitMesh.position.y=-.28;bobber.add(baitMesh);
function drawBait(){baitMesh.clear();
const add=(geo,mat,x=0,y=0,z=0)=>{const m=new THREE.Mesh(geo,mat);m.position.set(x,y,z);baitMesh.add(m);return m};
if(bait==='minhoca'){for(let i=0;i<6;i++)add(new THREE.SphereGeometry(.025,10,8),M(0xb85c6e,.5),Math.sin(i)*.03,-i*.035,0)}
el
