<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Nandini & Shekar — Wedding Invitation</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;1,300;1,400&family=Cinzel:wght@400;500&family=Jost:wght@200;300;400&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}

:root{
  --gold:#D4A853;
  --gold2:#F0CFA0;
  --gold3:#8B6914;
  --rose:#C47B8A;
  --deep:#0D0A06;
  --dark:#1A1208;
  --cream:#FAF3E8;
  --text:#E8D9C0;
  --muted:rgba(212,168,83,0.5);
}

html,body{height:100%;overflow:hidden;background:var(--deep);font-family:'Jost',sans-serif}

/* ── CANVAS ── */
#canvas{position:fixed;inset:0;z-index:0;pointer-events:none}

/* ── PETALS ── */
.petal-layer{position:fixed;inset:0;z-index:1;pointer-events:none;overflow:hidden}
.petal{
  position:absolute;top:-60px;opacity:0;
  animation:petalFall linear infinite;
}
@keyframes petalFall{
  0%{opacity:0;transform:translateY(0) rotate(0deg) scale(0.8)}
  8%{opacity:0.65}
  92%{opacity:0.35}
  100%{opacity:0;transform:translateY(105vh) rotate(540deg) scale(1.1)}
}

/* ── AMBIENT ORBS ── */
.orb{position:fixed;border-radius:50%;filter:blur(90px);pointer-events:none;z-index:1;animation:orbDrift ease-in-out infinite alternate}
.orb1{width:clamp(250px,45vw,600px);height:clamp(250px,45vw,600px);background:rgba(180,100,80,0.07);top:-15%;left:-10%;animation-duration:9s}
.orb2{width:clamp(200px,38vw,480px);height:clamp(200px,38vw,480px);background:rgba(212,168,83,0.06);bottom:-15%;right:-8%;animation-duration:12s}
.orb3{width:clamp(150px,25vw,350px);height:clamp(150px,25vw,350px);background:rgba(196,123,138,0.05);top:40%;left:40%;animation-duration:7s}
@keyframes orbDrift{from{transform:translate(0,0)}to{transform:translate(4%,6%)}}

/* ── PAGES ── */
.pages{display:flex;width:300vw;height:100vh;transition:transform 0.9s cubic-bezier(0.77,0,0.175,1)}
.page{width:100vw;height:100vh;position:relative;overflow:hidden;flex-shrink:0;z-index:2}

/* decorative corner frame */
.frame{position:absolute;inset:clamp(12px,2vw,22px);border:1px solid rgba(212,168,83,0.2);pointer-events:none;z-index:10}
.frame::before{content:'';position:absolute;inset:5px;border:1px solid rgba(212,168,83,0.08)}
.fc{position:absolute;width:28px;height:28px;border-color:var(--gold);border-style:solid;opacity:0.5}
.fc.tl{top:-1px;left:-1px;border-width:2px 0 0 2px}
.fc.tr{top:-1px;right:-1px;border-width:2px 2px 0 0}
.fc.bl{bottom:-1px;left:-1px;border-width:0 0 2px 2px}
.fc.br{bottom:-1px;right:-1px;border-width:0 2px 2px 0}

/* ── PAGE 1: HERO ── */
#p1{display:flex;align-items:center;justify-content:center}

/* centered hero panel */
.hero-panel{
  position:relative;z-index:5;
  width:100%;max-width:640px;
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  text-align:center;
  padding:clamp(1rem,3vh,2rem) clamp(1.5rem,5vw,3rem);
}

.scripture{
  font-family:'Playfair Display',serif;font-style:italic;font-weight:300;
  font-size:clamp(10px,1.1vw,13px);color:var(--gold2);
  letter-spacing:0.08em;line-height:1.7;
  opacity:0;animation:riseIn 1s ease 0.3s forwards;margin-bottom:0.3rem;
}
.scripture-ref{
  font-family:'Cinzel',serif;font-size:clamp(8px,0.85vw,10px);
  letter-spacing:0.3em;color:var(--gold);opacity:0;
  animation:riseIn 0.9s ease 0.5s forwards;margin-bottom:clamp(1.5rem,4vh,2.5rem);
}

.orn{display:flex;align-items:center;gap:10px;margin:0 auto clamp(1rem,2.5vh,1.5rem)}
.orn-line{height:1px;width:clamp(25px,4vw,55px);background:linear-gradient(to right,transparent,var(--muted))}
.orn-line.r{background:linear-gradient(to left,transparent,var(--muted))}
.orn-sym{color:var(--gold);font-size:9px;opacity:0.7;letter-spacing:4px}

@keyframes gentlePulse{0%,100%{transform:scale(1)}50%{transform:scale(1.08)}}

.bride-name{
  font-family:'Playfair Display',serif;font-style:italic;font-weight:300;
  font-size:clamp(2.2rem,6vw,5rem);color:var(--cream);
  line-height:1;letter-spacing:0.02em;display:block;
  opacity:0;animation:riseIn 1.1s ease 0.8s forwards;
}
.weds-row{
  display:flex;align-items:center;gap:clamp(0.6rem,1.5vw,1.2rem);
  margin:clamp(0.5rem,1.2vh,0.8rem) 0;
  opacity:0;animation:riseIn 0.9s ease 1s forwards;
}
.weds-line{flex:1;height:1px;max-width:clamp(30px,5vw,70px);background:linear-gradient(to right,transparent,var(--muted))}
.weds-line.r{background:linear-gradient(to left,transparent,var(--muted))}
.weds-word{font-family:'Cinzel',serif;font-size:clamp(7px,1vw,10px);letter-spacing:0.4em;color:var(--gold);text-transform:uppercase}
.groom-name{
  font-family:'Playfair Display',serif;font-style:italic;font-weight:300;
  font-size:clamp(2.2rem,6vw,5rem);color:var(--cream);
  line-height:1;letter-spacing:0.02em;display:block;
  opacity:0;animation:riseIn 1.1s ease 1.1s forwards;
}

.date-pill{
  margin:clamp(1.2rem,3vh,2rem) auto 0;
  border:1px solid rgba(212,168,83,0.3);padding:clamp(8px,1.5vh,11px) clamp(18px,3.5vw,36px);
  display:inline-block;position:relative;
  opacity:0;animation:riseIn 1s ease 1.3s forwards;
}
.date-pill::before,.date-pill::after{content:'✦';position:absolute;top:50%;transform:translateY(-50%);color:var(--gold);font-size:7px;opacity:0.55}
.date-pill::before{left:8px}.date-pill::after{right:8px}
.date-pill span{font-family:'Cinzel',serif;font-size:clamp(9px,1.1vw,12px);letter-spacing:0.3em;color:var(--gold2);text-transform:uppercase}

/* ── PAGE 2: FAMILY ── */
#p2{display:flex;align-items:center;justify-content:center}
.family-content{
  position:relative;z-index:5;text-align:center;
  padding:clamp(2rem,5vh,4rem) clamp(1.5rem,5vw,3rem);
  max-width:780px;width:100%;
}

.page-eyebrow{font-family:'Cinzel',serif;font-size:clamp(8px,1vw,10px);letter-spacing:0.45em;color:var(--gold);text-transform:uppercase;display:block;margin-bottom:0.5rem}
.page-heading{font-family:'Playfair Display',serif;font-style:italic;font-weight:300;font-size:clamp(1.8rem,5vw,3.5rem);color:var(--cream);margin-bottom:0.4rem;line-height:1.1}
.page-sub{font-family:'Jost',sans-serif;font-weight:200;font-size:clamp(11px,1.3vw,14px);color:rgba(240,207,160,0.5);margin-bottom:clamp(1.8rem,4vh,3rem);letter-spacing:0.1em}

.families-grid{display:grid;grid-template-columns:1fr 50px 1fr;gap:0;align-items:center;margin-bottom:clamp(1.5rem,4vh,2.5rem)}

.fam-card{
  border:1px solid rgba(212,168,83,0.18);
  background:rgba(255,255,255,0.025);
  padding:clamp(1.2rem,3vh,2rem) clamp(1rem,3vw,1.8rem);
  position:relative;
  transition:background 0.35s,border-color 0.35s;
}
.fam-card::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(to right,transparent,var(--gold),transparent);opacity:0.5}
.fam-card:hover{background:rgba(212,168,83,0.04);border-color:rgba(212,168,83,0.35)}

.fam-role{font-family:'Cinzel',serif;font-size:clamp(7px,0.8vw,9px);letter-spacing:0.4em;color:var(--gold);text-transform:uppercase;display:block;margin-bottom:0.8rem}
.fam-names{font-family:'Playfair Display',serif;font-style:italic;font-weight:300;font-size:clamp(1rem,2vw,1.4rem);color:var(--cream);line-height:1.5;margin-bottom:0.8rem}
.fam-addr{font-family:'Jost',sans-serif;font-weight:200;font-size:clamp(10px,1.1vw,13px);color:rgba(240,207,160,0.45);line-height:1.7;font-style:italic}

.fam-sep{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px}
.sep-line{width:1px;height:45px;background:linear-gradient(to bottom,transparent,var(--muted),transparent)}
.sep-heart{color:var(--gold);font-size:16px;animation:gentlePulse 3s ease-in-out infinite}

.blessing{
  border-top:1px solid rgba(212,168,83,0.15);padding-top:clamp(1.2rem,3vh,2rem);
  font-family:'Playfair Display',serif;font-style:italic;font-weight:300;
  font-size:clamp(12px,1.3vw,16px);color:rgba(240,207,160,0.55);line-height:1.8;
}
.blessing strong{font-style:normal;color:var(--gold2)}

/* ── PAGE 3: EVENTS ── */
#p3{display:flex;align-items:center;justify-content:center}
.events-content{
  position:relative;z-index:5;text-align:center;
  padding:clamp(2rem,4vh,3.5rem) clamp(1.5rem,5vw,2.5rem);
  max-width:820px;width:100%;
}

.events-grid{
  display:grid;grid-template-columns:1fr 1px 1fr 1px 1fr;
  gap:0;margin:clamp(1.5rem,3vh,2.5rem) 0;align-items:start;
}
.ev-sep{background:rgba(212,168,83,0.15)}
.ev-col{padding:0 clamp(1rem,2.5vw,2rem)}

.ev-icon{font-size:clamp(22px,3vw,32px);margin-bottom:1rem;display:block;animation:gentlePulse 3.5s ease-in-out infinite}
.ev-type{font-family:'Cinzel',serif;font-size:clamp(7px,0.8vw,9px);letter-spacing:0.4em;color:var(--gold);text-transform:uppercase;display:block;margin-bottom:0.7rem}
.ev-name{font-family:'Playfair Display',serif;font-style:italic;font-weight:300;font-size:clamp(1rem,2vw,1.3rem);color:var(--cream);margin-bottom:1.2rem;line-height:1.3;display:block}
.ev-detail{font-family:'Jost',sans-serif;font-weight:200;font-size:clamp(11px,1.2vw,14px);color:rgba(240,207,160,0.6);line-height:2}
.ev-detail strong{font-weight:400;color:var(--gold2);display:block;font-size:clamp(12px,1.3vw,15px)}
.ev-note{font-family:'Jost',sans-serif;font-weight:200;font-style:italic;font-size:clamp(10px,1vw,12px);color:rgba(212,168,83,0.35);margin-top:0.8rem}

.loc-block{border-top:1px solid rgba(212,168,83,0.15);padding-top:clamp(1.2rem,3vh,2rem)}
.loc-label{font-family:'Cinzel',serif;font-size:clamp(7px,0.8vw,9px);letter-spacing:0.4em;color:var(--gold);text-transform:uppercase;display:block;margin-bottom:0.7rem}
.loc-name{font-family:'Playfair Display',serif;font-style:italic;font-weight:300;font-size:clamp(13px,1.5vw,18px);color:var(--cream);line-height:1.6;margin-bottom:1.2rem}
.map-btn{
  display:inline-flex;align-items:center;gap:8px;
  border:1px solid rgba(212,168,83,0.35);background:rgba(212,168,83,0.06);
  color:var(--gold2);font-family:'Cinzel',serif;font-size:clamp(8px,0.9vw,10px);
  letter-spacing:0.3em;padding:clamp(8px,1.3vh,11px) clamp(16px,3vw,32px);
  text-decoration:none;text-transform:uppercase;transition:all 0.3s ease;cursor:pointer;
}
.map-btn:hover{background:rgba(212,168,83,0.14);border-color:rgba(212,168,83,0.65);color:var(--gold)}
.sign-off{font-family:'Jost',sans-serif;font-weight:200;font-style:italic;font-size:clamp(10px,1vw,13px);color:rgba(212,168,83,0.35);margin-top:1rem}

/* ── NAV ── */
.nav-dots{position:fixed;bottom:clamp(20px,4vh,36px);left:50%;transform:translateX(-50%);display:flex;gap:12px;z-index:100}
.dot{width:7px;height:7px;border-radius:50%;border:1px solid var(--gold);cursor:pointer;transition:all 0.4s ease;background:transparent;opacity:0.6}
.dot.active{background:var(--gold);transform:scale(1.35);opacity:1}

.nav-arr{
  position:fixed;top:50%;transform:translateY(-50%);
  width:clamp(36px,4vw,46px);height:clamp(36px,4vw,46px);border-radius:50%;
  border:1px solid rgba(212,168,83,0.3);background:rgba(13,10,6,0.5);
  color:var(--gold);display:flex;align-items:center;justify-content:center;
  cursor:pointer;z-index:100;transition:all 0.3s ease;font-size:clamp(14px,1.8vw,18px);
  backdrop-filter:blur(4px);
}
.nav-arr:hover{border-color:var(--gold);background:rgba(13,10,6,0.8)}
.nav-arr.hidden{opacity:0;pointer-events:none}
#arrL{left:clamp(10px,2vw,20px)}
#arrR{right:clamp(10px,2vw,20px)}

.pg-ind{position:fixed;top:clamp(18px,3vh,28px);right:clamp(20px,3vw,36px);font-family:'Cinzel',serif;font-size:9px;letter-spacing:0.3em;color:var(--gold);opacity:0.55;z-index:100}

/* ── ANIMATIONS ── */
@keyframes riseIn{from{opacity:0;transform:translateY(26px)}to{opacity:1;transform:translateY(0)}}

.p2-enter .page-eyebrow,.p2-enter .page-heading,.p2-enter .page-sub,
.p2-enter .fam-card,.p2-enter .fam-sep,.p2-enter .blessing{opacity:0;transform:translateY(18px);animation:riseIn 0.8s ease forwards}
.p2-enter .page-eyebrow{animation-delay:0.1s}
.p2-enter .page-heading{animation-delay:0.18s}
.p2-enter .page-sub{animation-delay:0.26s}
.p2-enter .fam-card:nth-child(1){animation-delay:0.38s}
.p2-enter .fam-sep{animation-delay:0.44s}
.p2-enter .fam-card:nth-child(3){animation-delay:0.5s}
.p2-enter .blessing{animation-delay:0.65s}

.p3-enter .page-eyebrow,.p3-enter .page-heading,.p3-enter .page-sub,
.p3-enter .ev-col,.p3-enter .loc-block{opacity:0;transform:translateY(18px);animation:riseIn 0.8s ease forwards}
.p3-enter .page-eyebrow{animation-delay:0.1s}
.p3-enter .page-heading{animation-delay:0.18s}
.p3-enter .page-sub{animation-delay:0.26s}
.p3-enter .ev-col:nth-child(1){animation-delay:0.38s}
.p3-enter .ev-col:nth-child(3){animation-delay:0.52s}
.p3-enter .ev-col:nth-child(5){animation-delay:0.66s}
.p3-enter .loc-block{animation-delay:0.82s}

/* ── RESPONSIVE STACKS ── */
@media(max-width:640px){
  .rings-svg{width:clamp(220px,80vw,340px);transform:translate(-50%,-60%)}
  .hero-panel{margin-top:clamp(160px,55vw,260px)}
  .bride-name,.groom-name{font-size:clamp(2rem,12vw,3.2rem)}
  .families-grid{grid-template-columns:1fr;gap:0.8rem}
  .fam-sep{flex-direction:row;padding:0}
  .sep-line{width:40px;height:1px}
  .events-grid{grid-template-columns:1fr;gap:1.5rem}
  .ev-sep{display:none}
  .ev-col{padding:0}
}
@media(max-width:400px){
  .bride-name,.groom-name{font-size:2rem}
}
</style>
</head>
<body>

<canvas id="canvas"></canvas>
<div class="petal-layer" id="petalLayer"></div>
<div class="orb orb1"></div>
<div class="orb orb2"></div>
<div class="orb orb3"></div>

<div class="pages" id="pages">

  <!-- ══ PAGE 1: HERO ══ -->
  <div class="page" id="p1">
    <div class="hero-panel">
      <p class="scripture">"Surely Goodness and Mercy shall follow us<br>all the days of our life"</p>
      <p class="scripture-ref">— Psalm 23:6 &nbsp;·&nbsp; Jehovah Nissi</p>

      <div class="orn" style="opacity:0;animation:riseIn 0.9s ease 0.65s forwards">
        <div class="orn-line"></div>
        <span class="orn-sym">✦ ✦ ✦</span>
        <div class="orn-line r"></div>
      </div>

      <span class="bride-name">Nandini A.</span>
      <div class="weds-row">
        <div class="weds-line"></div>
        <span class="weds-word">weds</span>
        <div class="weds-line r"></div>
      </div>
      <span class="groom-name">Shekar G.</span>

      <div class="date-pill">
        <span>13 August 2026 &nbsp;·&nbsp; Davangere</span>
      </div>
    </div>

    <div class="frame">
      <div class="fc tl"></div><div class="fc tr"></div>
      <div class="fc bl"></div><div class="fc br"></div>
    </div>
  </div>

  <!-- ══ PAGE 2: FAMILY ══ -->
  <div class="page" id="p2">
    <div class="family-content" id="famContent">
      <span class="page-eyebrow">With joyful hearts</span>
      <h2 class="page-heading">Our Families</h2>
      <p class="page-sub">Two families, united in love and faith</p>

      <div class="families-grid">
        <div class="fam-card">
          <span class="fam-role">Bride's Parents</span>
          <p class="fam-names">Mrs. Lakshmi<br>&amp; Mr. S. Arjun</p>
          <p class="fam-addr">Shekharappa Nagar, 'B' Block<br>Davangere</p>
        </div>

        <div class="fam-sep">
          <div class="sep-line"></div>
          <span class="sep-heart">♡</span>
          <div class="sep-line"></div>
        </div>

        <div class="fam-card">
          <span class="fam-role">Groom's Parents</span>
          <p class="fam-names">Mrs. Lakshmi<br>&amp; Mr. Guruswamy</p>
          <p class="fam-addr">Hoysala Street, 1st Cross<br>Neharu Nagar, Belur Tq.<br>Hasan District</p>
        </div>
      </div>

      <div class="blessing">
        Solicit your esteemed presence &amp; blessings with family on this auspicious occasion<br>
        of the marriage of <strong>Nandini A.</strong> (B.Sc. AOTT) weds <strong>Shekar G.</strong> (MCA)
      </div>
    </div>

    <div class="frame">
      <div class="fc tl"></div><div class="fc tr"></div>
      <div class="fc bl"></div><div class="fc br"></div>
    </div>
  </div>

  <!-- ══ PAGE 3: EVENTS ══ -->
  <div class="page" id="p3">
    <div class="events-content" id="evContent">
      <span class="page-eyebrow">Join us to celebrate</span>
      <h2 class="page-heading">The Celebrations</h2>
      <p class="page-sub">Every moment is a blessing</p>

      <div class="events-grid">
        <div class="ev-col">
          <span class="ev-icon">💍</span>
          <span class="ev-type">Engagement</span>
          <span class="ev-name">Ring Ceremony</span>
          <p class="ev-detail">
            <strong>Wed, 12th August 2026</strong>
            7:30 PM onwards
          </p>
        </div>

        <div class="ev-sep"></div>

        <div class="ev-col">
          <span class="ev-icon">⛪</span>
          <span class="ev-type">Holy Matrimony</span>
          <span class="ev-name">Wedding Ceremony</span>
          <p class="ev-detail">
            <strong>Thu, 13th August 2026</strong>
            9:30 AM – 10:30 AM<br>
            Eternal Life Church
          </p>
          <p class="ev-note">Solemnized by Pastor Immanuel M.<br>&amp; Pastor Anand Kumar</p>
        </div>

        <div class="ev-sep"></div>

        <div class="ev-col">
          <span class="ev-icon">🥂</span>
          <span class="ev-type">Reception</span>
          <span class="ev-name">Wedding Reception</span>
          <p class="ev-detail">
            <strong>Thu, 13th August 2026</strong>
            12:30 PM onwards
          </p>
        </div>
      </div>

      <div class="loc-block">
        <span class="loc-label">📍 Venue</span>
        <p class="loc-name">
          Smt. Rajanahalli Jaanabhai Sri Rajanahalli<br>
          Sreenivasamurthy Choultry, P. B. Road, Davangere
        </p>
        <a class="map-btn" href="https://share.google/F6Uh9ynF11JBrfVmX" target="_blank" rel="noopener">
          ↗ &nbsp; Open in Google Maps
        </a>
        <p class="sign-off">Awaiting your presence &nbsp;·&nbsp; Nalini A. and Family Members</p>
      </div>
    </div>

    <div class="frame">
      <div class="fc tl"></div><div class="fc tr"></div>
      <div class="fc bl"></div><div class="fc br"></div>
    </div>
  </div>

</div>

<!-- NAV -->
<div class="nav-dots">
  <div class="dot active" onclick="goTo(0)"></div>
  <div class="dot" onclick="goTo(1)"></div>
  <div class="dot" onclick="goTo(2)"></div>
</div>
<div class="nav-arr hidden" id="arrL" onclick="prev()">&#8592;</div>
<div class="nav-arr" id="arrR" onclick="next()">&#8594;</div>
<div class="pg-ind" id="pgInd">01 / 03</div>

<script>
// ── Particle shimmer ──
const cvs=document.getElementById('canvas');
const ctx=cvs.getContext('2d');
let W,H,pts=[];
function resize(){W=cvs.width=innerWidth;H=cvs.height=innerHeight}
resize();window.addEventListener('resize',resize);
for(let i=0;i<130;i++) pts.push({
  x:Math.random()*innerWidth,y:Math.random()*innerHeight,
  r:Math.random()*1.3+0.3,a:Math.random(),
  da:(Math.random()-0.5)*0.007,
  dx:(Math.random()-0.5)*0.12,dy:(Math.random()-0.5)*0.12,
  c:Math.random()<0.6?'rgba(212,168,83,':'rgba(196,123,138,'
});
(function tick(){
  ctx.clearRect(0,0,W,H);
  pts.forEach(p=>{
    p.a+=p.da;if(p.a<0||p.a>1)p.da*=-1;
    p.x+=p.dx;p.y+=p.dy;
    if(p.x<0)p.x=W;if(p.x>W)p.x=0;
    if(p.y<0)p.y=H;if(p.y>H)p.y=0;
    ctx.beginPath();ctx.arc(p.x,p.y,p.r,0,Math.PI*2);
    ctx.fillStyle=p.c+p.a.toFixed(2)+')';ctx.fill();
  });
  requestAnimationFrame(tick);
})();

// ── Petals ──
const pl=document.getElementById('petalLayer');
const pc=['rgba(196,123,138,0.55)','rgba(212,168,83,0.45)','rgba(240,207,160,0.5)','rgba(180,100,100,0.4)','rgba(220,180,140,0.45)'];
function spawnPetal(){
  const p=document.createElement('div');p.className='petal';
  const s=12+Math.random()*18;
  p.style.cssText=`left:${Math.random()*110-5}%;width:${s}px;height:${s*0.65}px;
    background:${pc[Math.floor(Math.random()*pc.length)]};
    animation-duration:${5+Math.random()*8}s;animation-delay:${Math.random()*2}s;
    border-radius:${40+Math.random()*20}% ${10+Math.random()*15}% ${40+Math.random()*20}% ${10+Math.random()*15}%;`;
  pl.appendChild(p);
  setTimeout(()=>p.remove(),(parseFloat(p.style.animationDuration)+parseFloat(p.style.animationDelay)+0.5)*1000);
}
setInterval(spawnPetal,300);
for(let i=0;i<12;i++) setTimeout(spawnPetal,i*100);

// ── Page navigation ──
let cur=0;const total=3;
const pages=document.getElementById('pages');
const dots=document.querySelectorAll('.dot');
const arrL=document.getElementById('arrL');
const arrR=document.getElementById('arrR');
const pgInd=document.getElementById('pgInd');
const famContent=document.getElementById('famContent');
const evContent=document.getElementById('evContent');

function goTo(n){
  cur=Math.max(0,Math.min(n,total-1));
  pages.style.transform=`translateX(-${cur*100}vw)`;
  dots.forEach((d,i)=>d.classList.toggle('active',i===cur));
  arrL.classList.toggle('hidden',cur===0);
  arrR.classList.toggle('hidden',cur===total-1);
  pgInd.textContent=['01','02','03'][cur]+' / 03';
  if(cur===1){famContent.classList.remove('p2-enter');void famContent.offsetWidth;famContent.classList.add('p2-enter')}
  if(cur===2){evContent.classList.remove('p3-enter');void evContent.offsetWidth;evContent.classList.add('p3-enter')}
}
function next(){goTo(cur+1)}
function prev(){goTo(cur-1)}

document.addEventListener('keydown',e=>{if(e.key==='ArrowRight')next();if(e.key==='ArrowLeft')prev()});
let tx=0;
document.addEventListener('touchstart',e=>{tx=e.touches[0].clientX});
document.addEventListener('touchend',e=>{const dx=tx-e.changedTouches[0].clientX;if(Math.abs(dx)>50){dx<0?next():prev()}});
</script>
</body>
</html>
