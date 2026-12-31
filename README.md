<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#f9eaf4">
<title>Happy New Year 2027 · For Lingjelthoibi</title>
<link href="https://fonts.googleapis.com/css2?family=Gloock&family=Nunito:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#f9eaf4;--paper:#fffafd;--ink:#3d2142;--soft:#765a7a;--rose:#b83c73;--gold:#c98a1b}
@media (prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#21122a;--paper:#2e1b38;--ink:#fbeaf5;--soft:#cdb0cf;--rose:#f08ab8;--gold:#f2bd55}}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--ink);font:1.05rem/1.75 Nunito,system-ui,sans-serif;text-align:center;overflow-x:hidden}
h1,h2,h3{font-family:Gloock,Georgia,serif;font-weight:400;line-height:1.1}
h2{font-size:2rem;margin-bottom:.5rem}
section{max-width:40rem;margin:auto;padding:4.5rem 1.25rem}
.hero{min-height:100svh;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:1.25rem}
h1{font-size:clamp(2.6rem,12vw,5rem)}
h1 span{display:block;font-size:2.2em;color:var(--rose)}
.soft{color:var(--soft)}
.to{font-family:Gloock,Georgia,serif;font-size:1.3rem;overflow-wrap:anywhere}
a,button{font:600 1rem Nunito,system-ui,sans-serif;cursor:pointer}
.btn{display:inline-block;border:0;border-radius:2rem;padding:.8rem 1.6rem;background:var(--ink);color:var(--bg);text-decoration:none}
:focus-visible{outline:3px solid var(--gold);outline-offset:3px}
.envelope{width:min(100%,19rem);aspect-ratio:3/2;margin:2rem auto;display:block;position:relative;border:0;border-radius:.6rem;background:var(--paper);box-shadow:0 1rem 2.5rem #6b255033;color:var(--ink);overflow:hidden;transition:transform .2s}
.envelope:hover{transform:translateY(-4px)}
.envelope::before{content:"";position:absolute;inset:0 0 40%;background:var(--rose);opacity:.22;clip-path:polygon(0 0,100% 0,50% 100%)}
.seal{position:absolute;top:60%;left:50%;translate:-50% -50%;width:3.4rem;height:3.4rem;border-radius:50%;background:var(--rose);color:var(--paper);display:grid;place-items:center;font-size:1.5rem}
.envelope small{position:absolute;bottom:.7rem;left:0;right:0}
.letter{display:none;text-align:left;background:var(--paper);padding:2rem 1.5rem;margin-top:2rem;border-radius:.4rem;box-shadow:0 1rem 2.5rem #6b255026}
.letter.open{display:block;animation:rise .8s ease both}
.letter p{margin-top:1rem}
.letter .sign{text-align:right;font-family:Gloock,Georgia,serif;color:var(--rose)}
@keyframes rise{from{opacity:0;transform:translateY(2rem)}}
.photos{display:flex;flex-wrap:wrap;justify-content:center;gap:1.5rem;margin-top:2rem}
figure{background:#fff;color:#3d2142;padding:.6rem .6rem .8rem;width:min(80%,17rem);box-shadow:0 .6rem 1.5rem #0003;rotate:-2deg}
figure:nth-child(2){rotate:2deg}
figure img{width:100%;aspect-ratio:4/5;object-fit:cover;display:block;margin-bottom:.5rem}
iframe{width:100%;aspect-ratio:16/9;border:0;border-radius:.8rem;margin-top:1rem}
.spark{position:fixed;pointer-events:none;color:var(--gold);animation:fly 1.4s ease-out forwards}
@keyframes fly{to{transform:translate(var(--x),var(--y)) rotate(180deg);opacity:0}}
#chime{position:fixed;right:1rem;bottom:calc(1rem + env(safe-area-inset-bottom,0px));padding:.6rem 1rem;border-radius:2rem;border:1px solid var(--rose);background:var(--paper);color:var(--ink)}
footer{padding:2rem 1rem 6rem;color:var(--soft)}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}*{animation:none!important;transition:none!important}.spark{display:none}}
</style>
</head>
<body>
<main>
<section class="hero">
  <p class="soft">A little wish for a new beginning</p>
  <h1>Happy New Year <span>2027</span></h1>
  <p>May the year ahead bring gentle days, bright moments, and beautiful new beginnings.</p>
  <p class="to">For LINGJELTHOIBI ♡</p>
  <a class="btn" href="#note">Read your note</a>
</section>

<section id="note">
  <h2>A New Year Letter</h2>
  <p class="soft">A small message, with no expectations.</p>
  <button class="envelope" id="env" aria-expanded="false" aria-controls="letter">
    <span class="seal" aria-hidden="true">♡</span><small>Open your letter</small>
  </button>
  <article class="letter" id="letter" tabindex="-1">
    <h3>Dear LINGJELTHOIBI,</h3>
    <p>As this new year begins, I just wanted to wish you happiness, peace, and good things in every part of your life.</p>
    <p>Whatever the past has been, I'm grateful for the memories we shared and the moments that once made us smile. I hope this year brings you new opportunities, reasons to laugh, and people who make you feel appreciated.</p>
    <p>There's no expectation behind this message. I simply wanted to send you a sincere wish and say: take care of yourself, keep growing, and may 2027 be gentle and beautiful to you.</p>
    <p>Wishing you all the best.</p>
    <p class="sign">Happy New Year 2027 ✨</p>
  </article>
</section>

<section>
  <h2>A Few Memories</h2>
  <p class="soft">Little moments, softly remembered</p>
  <div class="photos">
    <figure><img src="memory1.jpg" alt="A moment to remember" loading="lazy"><figcaption>A moment to remember</figcaption></figure>
    <figure><img src="memory2.jpg" alt="A little piece of the past" loading="lazy"><figcaption>A little piece of the past</figcaption></figure>
    <figure><img src="memory3.jpg" alt="Something worth smiling about" loading="lazy"><figcaption>Something worth smiling about</figcaption></figure>
  </div>
</section>

<section>
  <h2>A song for you</h2>
  <iframe src="https://www.youtube.com/embed/tGv7CUutzqU" title="A song for you" loading="lazy" allow="encrypted-media; picture-in-picture" allowfullscreen></iframe>
</section>

<section>
  <h2>Here's to 2027</h2>
  <p>I hope you find happiness in the little things, courage for every new chapter, and success in everything you choose to pursue.</p>
  <p>May this year be kind to you. Always wishing you well. ✨</p>
</section>
</main>
<footer>Made with kind wishes · 2027</footer>
<button id="chime">♫ Play soft chimes</button>

<script>
const env=document.getElementById('env'),letter=document.getElementById('letter');
env.onclick=()=>{
  const r=env.getBoundingClientRect();
  for(let i=0;i<24;i++){
    const s=document.createElement('span');
    s.className='spark';s.textContent=i%3?'✦':'♡';
    s.style.left=r.left+r.width/2+'px';s.style.top=r.top+r.height/2+'px';
    s.style.setProperty('--x',(Math.random()-.5)*320+'px');
    s.style.setProperty('--y',(Math.random()-.7)*320+'px');
    document.body.append(s);setTimeout(()=>s.remove(),1500);
  }
  env.hidden=true;env.style.display='none';
  letter.classList.add('open');letter.focus({preventScroll:true});
};
let ctx;
document.getElementById('chime').onclick=()=>{
  ctx=ctx||new (window.AudioContext||window.webkitAudioContext)();
  ctx.resume();
  [523,659,784,1047].forEach((f,i)=>{
    const o=ctx.createOscillator(),g=ctx.createGain(),t=ctx.currentTime+i*.22;
    o.frequency.value=f;
    g.gain.setValueAtTime(.12,t);
    g.gain.exponentialRampToValueAtTime(.001,t+1.4);
    o.connect(g).connect(ctx.destination);o.start(t);o.stop(t+1.5);
  });
};
</script>
</body>
</html>


