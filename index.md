<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>PlayCrate | One Crate. One Game. Every Day.</title>
<meta name="description" content="PlayCrate reviews one mobile game every day with real gameplay, an honest rating and a download link.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@600;800&family=Poppins:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#07060f;--c1:#7c3aed;--c2:#06b6d4;--c3:#f472b6;--card:#110f26;--tx:#e9e7ff;--mu:#9a96c8}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--tx);font-family:Poppins,system-ui,sans-serif;overflow-x:hidden;line-height:1.6}
canvas{position:fixed;inset:0;z-index:-1}
.orb{position:fixed;border-radius:50%;filter:blur(90px);opacity:.35;z-index:-2;animation:float 14s ease-in-out infinite alternate}
.o1{width:420px;height:420px;background:var(--c1);top:-100px;left:-100px}
.o2{width:380px;height:380px;background:var(--c2);bottom:-120px;right:-80px;animation-delay:-6s}
@keyframes float{to{transform:translate(60px,80px) scale(1.2)}}
nav{display:flex;justify-content:space-between;align-items:center;padding:20px 6vw;position:sticky;top:0;backdrop-filter:blur(12px);background:#07060fb3;z-index:10;border-bottom:1px solid #ffffff10}
.logo{font-family:Orbitron,sans-serif;font-weight:800;font-size:1.3rem;letter-spacing:1px;background:linear-gradient(90deg,var(--c2),var(--c3));-webkit-background-clip:text;background-clip:text;color:transparent;text-decoration:none}
nav a{color:var(--mu);text-decoration:none;margin-left:22px;font-size:.92rem;transition:.2s}
nav a:hover{color:#fff}
.hero{min-height:88vh;display:grid;grid-template-columns:1.1fr .9fr;gap:30px;align-items:center;padding:40px 6vw}
.badge{display:inline-block;padding:6px 16px;border-radius:99px;border:1px solid #06b6d466;color:var(--c2);font-size:.8rem;letter-spacing:2px;background:#06b6d414;animation:pulse 2s infinite}
@keyframes pulse{50%{box-shadow:0 0 0 8px #06b6d400,0 0 20px #06b6d455}}
h1{font-family:Orbitron,sans-serif;font-size:clamp(2.2rem,5.5vw,4.4rem);line-height:1.1;margin:18px 0}
.grad{background:linear-gradient(90deg,var(--c1),var(--c2),var(--c3),var(--c1));background-size:300% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:slide 6s linear infinite}
@keyframes slide{to{background-position:-300% 0}}
.hero p{color:var(--mu);max-width:520px;font-size:1.05rem}
.today{margin-top:24px;font-size:1.05rem}
.today b{display:inline-block;min-width:130px;color:var(--c3);transition:.35s}
.today b.out{opacity:0;transform:translateY(10px)}
.chips{display:flex;flex-wrap:wrap;gap:12px;margin-top:28px}
.chip{padding:10px 18px;border-radius:14px;background:var(--card);border:1px solid #ffffff14;font-size:.9rem;transition:.25s}
.chip:hover{transform:translateY(-4px);border-color:var(--c2);box-shadow:0 8px 30px #06b6d433}
.stage{display:grid;place-items:center}
.crate{width:min(380px,80vw);filter:drop-shadow(0 0 40px #7c3aed88);animation:bob 4s ease-in-out infinite}
@keyframes bob{50%{transform:translateY(-16px)}}
.lid{transform-origin:32px 94px;animation:lid 4s ease-in-out infinite}
@keyframes lid{0%,15%{transform:rotate(0)}35%,75%{transform:rotate(-38deg)}95%,100%{transform:rotate(0)}}
.beam{animation:beam 4s ease-in-out infinite;opacity:0}
@keyframes beam{0%,15%{opacity:0}35%,75%{opacity:1}95%,100%{opacity:0}}
.pop{animation:pop 4s ease-in-out infinite;opacity:0}
@keyframes pop{0%,15%{opacity:0;transform:translateY(40px)}40%,75%{opacity:1;transform:translateY(-14px)}95%,100%{opacity:0;transform:translateY(40px)}}
.strip{overflow:hidden;border-block:1px solid #ffffff12;background:#0c0a1d;padding:14px 0}
.track{display:flex;gap:50px;width:max-content;animation:mq 28s linear infinite;font-family:Orbitron,sans-serif;color:var(--mu);font-size:.95rem}
.track span:nth-child(odd){color:var(--c2)}
@keyframes mq{to{transform:translateX(-50%)}}
section{padding:90px 6vw}
h2{font-family:Orbitron,sans-serif;font-size:clamp(1.6rem,3.5vw,2.4rem);text-align:center;margin-bottom:12px}
.sub{text-align:center;color:var(--mu);margin-bottom:48px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:24px;max-width:1050px;margin:auto}
.card{background:linear-gradient(160deg,#16133a,var(--card));border:1px solid #ffffff14;border-radius:22px;padding:30px;transition:transform .15s,border-color .3s;transform-style:preserve-3d}
.card:hover{border-color:var(--c1);box-shadow:0 20px 60px #7c3aed2e}
.card .n{font-family:Orbitron,sans-serif;font-size:2.6rem;font-weight:800;background:linear-gradient(135deg,var(--c1),var(--c2));-webkit-background-clip:text;background-clip:text;color:transparent}
.card h3{margin:6px 0;font-size:1.15rem}
.card p{color:var(--mu);font-size:.95rem}
.rate{display:flex;flex-wrap:wrap;gap:50px;justify-content:center;align-items:center;max-width:900px;margin:auto;background:var(--card);border:1px solid #ffffff14;border-radius:26px;padding:40px}
.ring{--p:0;width:170px;height:170px;border-radius:50%;background:conic-gradient(var(--c2) calc(var(--p)*1%),#1f1c42 0);display:grid;place-items:center;position:relative;box-shadow:0 0 50px #06b6d433}
.ring:after{content:"";position:absolute;inset:14px;border-radius:50%;background:var(--card)}
.ring span{position:relative;z-index:1;font-family:Orbitron,sans-serif;font-size:2.4rem;font-weight:800}
.bars{flex:1;min-width:240px}
.bars div{margin-bottom:16px;font-size:.9rem}
.bar{height:10px;border-radius:9px;background:#1f1c42;margin-top:6px;overflow:hidden}
.bar i{display:block;height:100%;width:0;border-radius:9px;background:linear-gradient(90deg,var(--c1),var(--c3));transition:width 1.6s cubic-bezier(.2,.8,.2,1)}
.in .bar i{width:var(--w)}
.note{text-align:center;color:var(--mu);font-size:.8rem;margin-top:16px}
.cta{text-align:center}
.pills{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;margin-top:24px}
.pill{padding:14px 28px;border-radius:99px;font-weight:600;background:linear-gradient(90deg,var(--c1),var(--c2));box-shadow:0 10px 40px #7c3aed55;transition:.25s}
.pill:hover{transform:translateY(-5px) scale(1.05)}
footer{text-align:center;padding:40px 6vw;color:var(--mu);font-size:.85rem;border-top:1px solid #ffffff12}
footer a{color:var(--c2);text-decoration:none;margin:0 8px}
.rv{opacity:0;transform:translateY(40px);transition:1s cubic-bezier(.2,.8,.2,1)}
.rv.in{opacity:1;transform:none}
@media(max-width:820px){.hero{grid-template-columns:1fr;text-align:center}.hero p{margin:auto}.chips{justify-content:center}.stage{order:-1}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}.rv{opacity:1;transform:none}.bar i{width:var(--w)}}
</style>
</head>
<body>
<div class="orb o1"></div><div class="orb o2"></div>
<canvas id="bg"></canvas>

<nav>
  <a class="logo" href="#">PLAYCRATE</a>
  <div><a href="#how">How it works</a><a href="#rating">Ratings</a><a href="privacy.html">Privacy</a></div>
</nav>

<header class="hero">
  <div>
    <span class="badge">NEW GAME EVERY DAY</span>
    <h1>One Crate.<br><span class="grad">One Game.</span><br>Every Day.</h1>
    <p>We open a fresh crate daily and review the best mobile game inside, with real gameplay, an honest rating and a download link.</p>
    <div class="today">Today’s crate: <b id="word">Action</b></div>
    <div class="chips">
      <div class="chip">🎮 1 new game daily</div>
      <div class="chip">📱 YouTube · Instagram · TikTok</div>
      <div class="chip">⭐ Rated out of 10</div>
    </div>
  </div>
  <div class="stage">
    <svg class="crate" viewBox="0 0 200 200" aria-label="Animated game crate">
      <defs><linearGradient id="g" x1="0" x2="1" y1="0" y2="1"><stop offset="0" stop-color="#7c3aed"/><stop offset="1" stop-color="#06b6d4"/></linearGradient></defs>
      <polygon class="beam" points="60,80 140,80 195,0 5,0" fill="url(#g)" opacity=".3"/>
      <text class="pop" id="emo" x="100" y="70" text-anchor="middle" font-size="46">🎮</text>
      <rect x="40" y="94" width="120" height="86" rx="10" fill="#14122b" stroke="url(#g)" stroke-width="4"/>
      <path d="M40 124h120M100 94v86" stroke="url(#g)" stroke-width="3" opacity=".55"/>
      <g class="lid"><rect x="32" y="72" width="136" height="22" rx="8" fill="#1b1840" stroke="url(#g)" stroke-width="4"/></g>
    </svg>
  </div>
</header>

<div class="strip"><div class="track" id="track"></div></div>

<section id="how">
  <h2 class="rv">How a crate works</h2>
  <p class="sub rv">Three quick steps, every single day.</p>
  <div class="cards">
    <div class="card rv"><div class="n">01</div><h3>We open the crate</h3><p>A new game is picked daily, from action and racing to puzzle and adventure.</p></div>
    <div class="card rv"><div class="n">02</div><h3>You watch real gameplay</h3><p>A strong hook, the best moments, and zero boring parts.</p></div>
    <div class="card rv"><div class="n">03</div><h3>Rating and download link</h3><p>An honest score out of 10, plus the official store link in the description.</p></div>
  </div>
</section>

<section id="rating">
  <h2 class="rv">How we rate games</h2>
  <p class="sub rv">Every game gets the same simple scorecard.</p>
  <div class="rate rv" id="rate">
    <div class="ring" id="ring"><span id="score">0.0</span></div>
    <div class="bars">
      <div>Graphics<div class="bar"><i style="--w:90%"></i></div></div>
      <div>Gameplay<div class="bar"><i style="--w:84%"></i></div></div>
      <div>Fun factor<div class="bar"><i style="--w:88%"></i></div></div>
    </div>
  </div>
  <p class="note">Sample scorecard for illustration.</p>
</section>

<section class="cta">
  <h2 class="rv">Ready for today’s crate?</h2>
  <p class="sub rv">Find PlayCrate on your favourite platform.</p>
  <div class="pills rv"><span class="pill">▶ YouTube</span><span class="pill">◎ Instagram</span><span class="pill">♪ TikTok</span></div>
</section>

<footer>
  <p>© PlayCrate (app name: gamecrate). Game names and logos belong to their respective owners.</p>
  <p style="margin-top:8px"><a href="privacy.html">Privacy Policy</a> · <a href="mailto:syedosamaali997@gmail.com">syedosamaali997@gmail.com</a></p>
</footer>

<script>
// genre strip
var g=["ACTION","RACING","PUZZLE","ADVENTURE","SPORTS","STRATEGY","SHOOTER","ARCADE","RPG","CASUAL"];
document.getElementById("track").innerHTML=g.concat(g,g,g).map(function(x){return "<span>"+x+"</span>"}).join("");

// rotating word
var w=document.getElementById("word"),i=0,list=["Action","Racing","Puzzle","Adventure","Sports","Arcade"];
setInterval(function(){w.classList.add("out");setTimeout(function(){i=(i+1)%list.length;w.textContent=list[i];w.classList.remove("out")},350)},2200);

// crate emoji cycle
var emo=["🎮","🏎️","⚔️","🧩","⚽","🚀"],e=0;
document.querySelector(".pop").addEventListener("animationiteration",function(){e=(e+1)%emo.length;this.textContent=emo[e]});

// scroll reveal + score animation
var io=new IntersectionObserver(function(es){es.forEach(function(x){if(x.isIntersecting){x.target.classList.add("in");if(x.target.id==="rate")count();io.unobserve(x.target)}})},{threshold:.2});
document.querySelectorAll(".rv").forEach(function(el,k){el.style.transitionDelay=(k%3)*.12+"s";io.observe(el)});
function count(){var t=8.7,s=null,r=document.getElementById("ring"),n=document.getElementById("score");
 function f(ts){s=s||ts;var p=Math.min((ts-s)/1600,1),v=t*(1-Math.pow(1-p,3));n.textContent=v.toFixed(1);r.style.setProperty("--p",v*10);if(p<1)requestAnimationFrame(f)}
 requestAnimationFrame(f)}

// card tilt
document.querySelectorAll(".card").forEach(function(c){
 c.addEventListener("mousemove",function(ev){var b=c.getBoundingClientRect(),x=(ev.clientX-b.left)/b.width-.5,y=(ev.clientY-b.top)/b.height-.5;c.style.transform="perspective(700px) rotateY("+x*10+"deg) rotateX("+-y*10+"deg) translateY(-6px)"});
 c.addEventListener("mouseleave",function(){c.style.transform=""})});

// floating pixel background
(function(){
 if(matchMedia("(prefers-reduced-motion:reduce)").matches)return;
 var cv=document.getElementById("bg"),x=cv.getContext("2d"),P=[],W,H,cols=["#7c3aed","#06b6d4","#f472b6"];
 function rs(){W=cv.width=innerWidth;H=cv.height=innerHeight}
 rs();addEventListener("resize",rs);
 for(var k=0;k<55;k++)P.push({x:Math.random()*1e4,y:Math.random()*1e4,s:Math.random()*5+2,v:Math.random()*.5+.15,c:cols[k%3],o:Math.random()*.5+.2});
 (function d(){x.clearRect(0,0,W,H);P.forEach(function(p){p.y-=p.v;if(p.y<-10){p.y=H+10;p.x=Math.random()*W}x.globalAlpha=p.o;x.fillStyle=p.c;x.shadowColor=p.c;x.shadowBlur=12;x.fillRect(p.x%W,p.y,p.s,p.s)});requestAnimationFrame(d)})();
})();
</script>
</body>
</html>
