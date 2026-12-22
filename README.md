
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Pour Lilou ♡</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;
 background:radial-gradient(ellipse at top,#592942,#211426 65%,#100b16);
 color:#ffe8ef;font-family:Georgia,serif;
}
main{padding:30px 14px}
.card{
 max-width:650px;margin:auto;padding:35px 22px;
 background:#381d32dc;border:1px solid #e8a9c044;
 border-radius:27px;box-shadow:0 15px 70px #0006;
 animation:appear 1.5s ease;
}
@keyframes appear{
 from{opacity:0;transform:translateY(20px)}
 to{opacity:1;transform:translateY(0)}
}
.subtitle{text-align:center;color:#d9a8b9;letter-spacing:3px;font-size:10px}
h1{text-align:center;font-size:clamp(38px,9vw,55px);color:#ffd2e0;font-weight:normal;text-shadow:0 0 25px #e58eae}
.heart{text-align:center;font-size:30px;color:#ffb5ce}
.letter{font-size:17px;line-height:1.9;margin-top:35px}
.letter p{margin-bottom:22px;animation:fade 1.2s both}
.letter p:nth-child(2){animation-delay:.5s}
.letter p:nth-child(3){animation-delay:1s}
.letter p:nth-child(4){animation-delay:1.5s}
.letter p:nth-child(5){animation-delay:2s}
.letter p:nth-child(6){animation-delay:2.5s}
@keyframes fade{from{opacity:0}to{opacity:1}}
.signature{text-align:right;font-style:italic;font-size:21px;color:#ffd2df}
.qr-area{
 display:flex;justify-content:center;align-items:center;
 gap:18px;margin:38px auto 15px;flex-wrap:wrap;
}
.qr-area img{
 width:145px;height:145px;object-fit:contain;
 background:white;padding:7px;border-radius:15px;
 box-shadow:0 0 25px #f4a8c833;
}
.bottom{
 text-align:center;margin-top:25px;padding:20px;
 border:1px solid #ffffff20;border-radius:16px;
 color:#e7c4d0;line-height:1.8;font-size:14px;
}
footer{text-align:center;color:#bb91a2;font-size:11px;letter-spacing:3px;margin-top:28px}
#petals{position:fixed;inset:0;width:100%;height:100%;pointer-events:none}
</style>
</head>
<body>

<canvas id="petals"></canvas>

<main>
<div class="card">

<div class="subtitle">QUELQUES MOTS DU CŒUR</div>
<h1>Pour Lilou</h1>
<div class="heart">♡</div>

<div class="letter">
<p>Je ne sais pas si tu as envie de lire un message de moi en ce moment. Alors je vais simplement te parler avec sincérité.</p>

<p>Quand tu m'as dit que je te saoulais et que tu ne voulais plus de moi, j'ai mal réagi. Au lieu de prendre du recul, j'ai prononcé une phrase sexuelle qui n'avait absolument pas sa place dans cette conversation.</p>

<p><strong>Je suis désolé, Lilou.</strong> C'était déplacé et irrespectueux. Le fait que j'aie été blessé ne justifie pas mes paroles.</p>

<p>Je ne veux pas minimiser mon erreur avec une blague ou faire comme si quelques jolies phrases pouvaient tout réparer. Je dois apprendre à mieux gérer mes émotions et à respecter tes limites.</p>

<p>Tu comptes pour moi. Je me souviens de nos petits moments, de nos conversations, de nos projets et de ce futur que j'avais parfois imaginé avec toi.</p>

<p>Mais je ne veux pas que cette lettre te fasse culpabiliser. Tu as le droit d'être fâchée, de prendre du recul et de décider de ce que tu souhaites pour nous.</p>
</div>

<div class="signature">Pardon, Lilou. ♡</div>

<!-- LES DEUX QR CODES -->
<div class="qr-area">
<img src="qr-whatsapp.png" alt="QR code WhatsApp">
<img src="qr-instagram.png" alt="QR code Instagram">
</div>

<div class="bottom">
Tu n'as pas besoin de répondre immédiatement.<br>
Prends le temps dont tu as besoin. ❤️
</div>

<footer>AVEC SINCÉRITÉ · SANS ATTENTE</footer>

</div>
</main>

<script>
const c=document.getElementById("petals");
const ctx=c.getContext("2d");
let w,h,flowers=[];

function resize(){
 w=c.width=innerWidth;
 h=c.height=innerHeight;
 flowers=Array.from({length:35},()=>({
  x:Math.random()*w,y:Math.random()*h,
  s:3+Math.random()*4,v:.4+Math.random(),
  r:Math.random()*6
 }));
}
function animate(){
 ctx.clearRect(0,0,w,h);
 flowers.forEach(p=>{
  p.y+=p.v;p.r+=.01;
  if(p.y>h){p.y=-10;p.x=Math.random()*w}
  ctx.save();
  ctx.translate(p.x,p.y);
  ctx.rotate(p.r);
  ctx.fillStyle="#efa9c0aa";
  ctx.beginPath();
  ctx.ellipse(0,0,p.s,p.s*.5,0,0,Math.PI*2);
  ctx.fill();
  ctx.restore();
 });
 requestAnimationFrame(animate);
}
if(!matchMedia("(prefers-reduced-motion: reduce)").matches){
 resize();addEventListener("resize",resize);animate();
}
</script>
</body>
</html>

