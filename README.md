# Gta
Open horror world

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>Loafy Adventure</title>
<style>
*{box-sizing:border-box}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#101914;touch-action:none;user-select:none;font-family:Arial}
canvas{display:block;width:100%;height:100%;touch-action:none}
#hud{position:fixed;top:12px;left:12px;color:white;font-weight:bold;text-shadow:2px 2px 4px black;pointer-events:none}
#controls{position:fixed;bottom:20px;left:18px;right:18px;display:flex;justify-content:space-between;align-items:end;pointer-events:none}
#stick,#jump,#car{pointer-events:auto;touch-action:none;border:3px solid white;background:#ffffff35;color:white;border-radius:50%;font-weight:bold}
#stick{width:105px;height:105px;position:relative}
#knob{position:absolute;width:43px;height:43px;border-radius:50%;background:#eee9;left:28px;top:28px;pointer-events:none}
#jump,#car{width:75px;height:75px;font-size:14px}
#overlay{position:fixed;inset:0;background:#000d;display:flex;align-items:center;justify-content:center;flex-direction:column;color:white;text-align:center;z-index:5}
#overlay button{padding:15px 30px;border:0;border-radius:12px;color:white;background:#c52b26;font-size:19px;font-weight:bold}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud">🍞 LOAFY CITY<br><span id="keys">🔑 0 / 3</span><br><span id="mission">Find 3 keys</span></div>
<div id="controls">
<div id="stick"><div id="knob"></div></div>
<div style="display:flex;gap:12px">
<button id="car">🚗<br>CAR</button>
<button id="jump">JUMP</button>
</div>
</div>
<div id="overlay">
<h1>🍞 LOAFY ADVENTURE</h1>
<p>Find 3 keys and escape the monster!</p>
<button id="start">START GAME</button>
</div>
<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
let W,H;
function resize(){
W=innerWidth;H=innerHeight;
canvas.width=W*devicePixelRatio;
canvas.height=H*devicePixelRatio;
ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);
}
resize();addEventListener("resize",resize);

let player,monster,car,keys,found,playing,driving,jump;
let joy={x:0,y:0},camera={x:0,y:0},frame=0;
const keySpots=[{x:-200,y:-80},{x:220,y:-80},{x:0,y:340}];

function reset(){
player={x:0,y:60,angle:0};
monster={x:0,y:-300};
car={x:100,y:100,angle:0};
keys=0;found=[false,false,false];
playing=true;driving=false;jump=0;
joy={x:0,y:0};
document.getElementById("keys").textContent="🔑 0 / 3";
document.getElementById("mission").textContent="Find 3 keys";
document.getElementById("overlay").style.display="none";
}
function finish(win){
playing=false;
let o=document.getElementById("overlay");
o.style.display="flex";
o.innerHTML=`<h1>${win?"🏆 YOU ESCAPED!":"👹 CAUGHT!"}</h1><p>${win?"You escaped!":"The monster caught you!"}</p><button id="again">${win?"PLAY AGAIN":"RESPAWN"}</button>`;
document.getElementById("again").onclick=reset;
}
function rounded(x,y,w,h,r,color){
ctx.fillStyle=color;ctx.beginPath();ctx.roundRect(x,y,w,h,r);ctx.fill();
}
function building(x,y,w,h,i){
ctx.fillStyle="#0006";ctx.fillRect(x+10,y+12,w,h);
rounded(x,y,w,h,7,["#8c8375","#657b7b","#b09a78","#656d6b"][i%4]);
ctx.fillStyle="#495453";ctx.fillRect(x+8,y+8,w-16,12);
for(let wx=x+17;wx<x+w-12;wx+=34)
for(let wy=y+32;wy<y+h-15;wy+=33){
rounded(wx,wy,17,20,2,"#30494d");
ctx.fillStyle="#e7d29b";ctx.fillRect(wx+3,wy+3,3,13);
}
ctx.fillStyle="#353333";ctx.fillRect(x+w*.4,y+h-24,24,24);
}
function tree(x,y){
ctx.fillStyle="#503d2d";ctx.fillRect(x-5,y-3,10,25);
ctx.fillStyle="#204b2e";ctx.beginPath();ctx.arc(x,y-12,23,0,7);ctx.fill();
ctx.fillStyle="#3b7744";ctx.beginPath();ctx.arc(x-7,y-20,12,0,7);ctx.fill();
}
function drawCar(x,y,a,color){
ctx.save();ctx.translate(x,y);ctx.rotate(a);
ctx.fillStyle="#111";ctx.fillRect(-27,-18,54,36);
rounded(-32,-14,64,28,7,color);
rounded(-16,-11,32,22,5,"#8daeb5");
ctx.fillStyle="#27383c";ctx.fillRect(-11,-9,22,18);
ctx.fillStyle="#fff1bb";ctx.fillRect(27,-9,4,7);ctx.fillRect(27,4,4,7);
ctx.restore();
}
function loafy(){
ctx.save();ctx.translate(player.x,player.y-player.z);ctx.rotate(player.angle);
ctx.fillStyle="#0005";ctx.beginPath();ctx.ellipse(0,13,19,9,0,0,7);ctx.fill();
ctx.strokeStyle="#e5bd90";ctx.lineWidth=7;ctx.beginPath();
ctx.moveTo(-7,10);ctx.lineTo(-9,21);ctx.moveTo(7,10);ctx.lineTo(9,21);ctx.stroke();
ctx.fillStyle="#c78a47";ctx.beginPath();ctx.ellipse(0,-2,16,21,0,0,7);ctx.fill();
ctx.fillStyle="#f2ce91";ctx.beginPath();ctx.ellipse(-2,-7,10,13,0,0,7);ctx.fill();
ctx.fillStyle="#251a13";ctx.beginPath();ctx.arc(-5,-3,2,0,7);ctx.arc(5,-3,2,0,7);ctx.fill();
ctx.strokeStyle="#593326";ctx.beginPath();ctx.arc(0,2,4,0,Math.PI);ctx.stroke();
ctx.restore();
}
function monsterDraw(){
ctx.save();ctx.translate(monster.x,monster.y);
ctx.fillStyle="#0008";ctx.beginPath();ctx.ellipse(0,24,35,14,0,0,7);ctx.fill();
ctx.strokeStyle="#202226";ctx.lineWidth=14;ctx.lineCap="round";
ctx.beginPath();ctx.moveTo(-17,-5);ctx.lineTo(-37,20);ctx.moveTo(17,-5);ctx.lineTo(37,20);ctx.stroke();
ctx.fillStyle="#292b30";ctx.beginPath();ctx.ellipse(0,0,25,34,0,0,7);ctx.fill();
ctx.fillStyle="#393a40";ctx.beginPath();ctx.ellipse(0,-34,31,28,0,0,7);ctx.fill();
ctx.fillStyle="#090a0c";
ctx.beginPath();ctx.moveTo(-18,-51);ctx.lineTo(-34,-82);ctx.lineTo(-6,-54);ctx.fill();
ctx.beginPath();ctx.moveTo(18,-51);ctx.lineTo(34,-82);ctx.lineTo(6,-54);ctx.fill();
ctx.shadowColor="red";ctx.shadowBlur=24;ctx.fillStyle="#ff1515";
ctx.beginPath();ctx.ellipse(-13,-38,8,5,0,0,7);ctx.ellipse(13,-38,8,5,0,0,7);ctx.fill();ctx.shadowBlur=0;
rounded(-18,-26,36,16,4,"#080606");
ctx.fillStyle="#f5eee0";
for(let i=0;i<5;i++){ctx.beginPath();ctx.moveTo(-15+i*7,-26);ctx.lineTo(-12+i*7,-16);ctx.lineTo(-9+i*7,-26);ctx.fill();}
ctx.restore();
}
function world(){
ctx.fillStyle="#52644a";ctx.fillRect(-1200,-1200,2400,2400);
ctx.fillStyle="#b7b19c";
for(let x=-600;x<=600;x+=200)ctx.fillRect(x,-1200,14,2400);
for(let y=-600;y<=600;y+=200)ctx.fillRect(-1200,y,2400,14);
ctx.fillStyle="#343b3d";
ctx.fillRect(-1200,-90,2400,180);
ctx.fillRect(-90,-1200,180,2400);
ctx.fillRect(-1200,190,2400,85);
ctx.fillRect(190,-1200,85,2400);
ctx.strokeStyle="#e7d99c";ctx.lineWidth=3;ctx.setLineDash([24,19]);
ctx.beginPath();ctx.moveTo(-1200,0);ctx.lineTo(1200,0);ctx.moveTo(0,-1200);ctx.lineTo(0,1200);ctx.stroke();ctx.setLineDash([]);
const buildings=[[-340,-270,145,110],[-120,-280,135,120],[110,-270,150,115],[340,-260,155,105],[-350,0,130,130],[-150,5,120,125],[115,0,130,125],[345,10,140,120],[-330,240,155,110],[-105,250,145,100],[135,245,140,105],[355,245,130,105]];
buildings.forEach((b,i)=>building(...b,i));
for(let i=0;i<18;i++)tree(-450+(i%6)*175,-400+Math.floor(i/6)*390);
ctx.fillStyle="#66814d";ctx.fillRect(-500,400,1000,90);
}
function draw(){
ctx.clearRect(0,0,W,H);
let target=driving?car:player;
camera.x+=(target.x-camera.x)*.12;
camera.y+=(target.y-camera.y)*.12;
ctx.save();ctx.translate(W/2-camera.x,H/2-camera.y);
world();
keySpots.forEach((k,i)=>{
if(found[i])return;
ctx.save();ctx.translate(k.x,k.y);ctx.rotate(frame*.025);
ctx.shadowColor="#ffdc37";ctx.shadowBlur=20;ctx.fillStyle="#ffda35";
ctx.beginPath();ctx.arc(0,0,10,0,7);ctx.fill();ctx.fillRect(7,-3,19,6);ctx.restore();
});
drawCar(car.x,car.y,car.angle,"#c94e36");
if(!driving)loafy();
monsterDraw();
ctx.restore();
}
function update(){
if(playing){
let p=driving?car:player,speed=driving?3.6:2.3;
p.x+=joy.x*speed;p.y+=joy.y*speed;
p.x=Math.max(-480,Math.min(480,p.x));p.y=Math.max(-480,Math.min(480,p.y));
if(jump>0){jump--;player.z=Math.sin((20-jump)/20*Math.PI)*25;}else player.z=0;
keySpots.forEach((k,i)=>{
if(!found[i]&&Math.hypot(player.x-k.x,player.y-k.y)<30){
found[i]=true;keys++;
document.getElementById("keys").textContent="🔑 "+keys+" / 3";
}
});
let dx=player.x-monster.x,dy=player.y-monster.y,d=Math.hypot(dx,dy);
if(d>0){monster.x+=dx/d*.78;monster.y+=dy/d*.78;}
if(d<30&&!driving)finish(false);
if(keys===3&&player.y>390)finish(true);
document.getElementById("mission").textContent=keys===3?"Reach the exit!":"Find "+(3-keys)+" more key(s)";
}
frame++;draw();requestAnimationFrame(update);
}
const stick=document.getElementById("stick"),knob=document.getElementById("knob");
let active=false;
stick.addEventListener("pointerdown",e=>{e.preventDefault();active=true;stick.setPointerCapture(e.pointerId);moveStick(e);});
stick.addEventListener("pointermove",e=>{if(active){e.preventDefault();moveStick(e);}});
function moveStick(e){
const r=stick.getBoundingClientRect();let x=e.clientX-r.left-r.width/2,y=e.clientY-r.top-r.height/2,d=Math.hypot(x,y),m=31;
if(d>m){x=x/d*m;y=y/d*m;}
joy.x=x/m;joy.y=y/m;knob.style.left=28+x+"px";knob.style.top=28+y+"px";
}
function stopStick(){active=false;joy={x:0,y:0};knob.style.left="28px";knob.style.top="28px";}
stick.addEventListener("pointerup",stopStick);stick.addEventListener("pointercancel",stopStick);
document.getElementById("jump").addEventListener("pointerdown",e=>{e.preventDefault();if(playing&&!driving)jump=20;});
document.getElementById("car").addEventListener("click",()=>{
if(!playing)return;
if(driving){driving=false;document.getElementById("status").textContent="ON FOOT";}
else if(Math.hypot(player.x-car.x,player.y-car.y)<70){driving=true;document.getElementById("status").textContent="DRIVING";}
else document.getElementById("status").textContent="FIND CAR";
});
document.getElementById("start").onclick=reset;
document.addEventListener("touchmove",e=>e.preventDefault(),{passive:false});
document.addEventListener("gesturestart",e=>e.preventDefault());
update();
</script>
</body>
</html>
