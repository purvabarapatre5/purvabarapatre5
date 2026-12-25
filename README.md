## Hi there 👋

<!--
**purvabarapatre5/purvabarapatre5** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
<!doctype html>
<html lang="en" data-theme="light">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Purva’s dev space</title>
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;600&family=Sora:wght@600;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#f7f8fc;--top:#e9edfb;--mid:#f3eefa;--panel:#fff;--ink:#2b3350;--soft:#626b85;--line:#e4e7f2;--accent:#4f63a8;--pink:#9a7fc4;--empty:#eceef6;--s1:#e6eefc;--s2:#fdeee4;--s3:#e4f4ec;--s4:#f0e9fb}
:root[data-theme=dark]{color-scheme:dark;--bg:#151a2e;--top:#242a4a;--mid:#1d2139;--panel:#222944;--ink:#eef0ff;--soft:#a9b1d4;--line:#343d63;--accent:#a9b0ff;--pink:#c5adff;--empty:#2b3356;--s1:#222944;--s2:#222944;--s3:#222944;--s4:#222944}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;background:linear-gradient(180deg,var(--top) 0,var(--mid) 180px,var(--bg) 420px);color:var(--ink);font:16px/1.55 Manrope,system-ui,sans-serif}
main{max-width:980px;margin:auto;padding:32px 20px 56px}
h1,h2,h3,.stats b{font-family:Sora,system-ui,sans-serif;line-height:1.15;letter-spacing:-.02em;margin:0}
h1{font-size:clamp(2rem,5vw,3rem)}
h2{font-size:1.5rem;margin:40px 0 14px}
header{display:flex;justify-content:space-between;align-items:start;gap:16px;flex-wrap:wrap}
p{margin:8px 0;color:var(--soft)}
a{color:var(--accent);font-weight:600}
button,input,select{font:inherit;color:var(--ink);background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:8px 16px}
button{cursor:pointer}
button[aria-pressed=true]{background:var(--accent);color:var(--bg)}
:focus-visible{outline:3px solid var(--pink);outline-offset:2px}
.panel,.stats>div{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:20px;box-shadow:0 4px 18px rgba(70,80,140,.06)}
.scroll{overflow-x:auto}
#map{display:grid;grid-auto-flow:column;grid-template-rows:repeat(7,13px);grid-auto-columns:13px;gap:3px;width:max-content;padding:4px}
#map button{padding:0;border:0;border-radius:4px;background:var(--empty)}
#map .l1,#map .l2,#map .l4{background:var(--accent)}
#map .l1{opacity:.4}
#map .l2{opacity:.65}
#map button.sel{outline:2px solid var(--pink);opacity:1}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:14px;margin-top:24px}
.stats b{display:block;font-size:2rem}
.stats span{color:var(--soft)}
.stats>div:nth-child(1){background:var(--s1)}
.stats>div:nth-child(2){background:var(--s2)}
.stats>div:nth-child(3){background:var(--s3)}
.stats>div:nth-child(4){background:var(--s4)}
.tools{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px}
#repos{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,300px),1fr));gap:14px}
.repo{border-top:4px solid var(--c)}
.repo h3{font-size:1.2rem;overflow-wrap:anywhere}
.more{border-top:1px solid var(--line);margin-top:12px}
#bar{display:flex;height:18px;border-radius:99px;overflow:hidden;gap:3px}
#bar button{flex:1;border:0;border-radius:0;padding:0;background:var(--c)}
</style>
</head>
<body>
<main>
<header>
  <div>
    <h1>Purva’s dev space</h1>
    <p>AI and data science student, building one commit at a time. <a href="https://github.com/purvabarapatre5" target="_blank" rel="noopener">Open GitHub profile</a></p>
  </div>
  <button id="theme">Switch theme</button>
</header>

<h2>39 contributions in the last year</h2>
<div class="panel">
  <div class="scroll" id="sc"><div id="map"></div></div>
  <p id="day" aria-live="polite">Tap a square to see that day. Brighter means busier.</p>
</div>

<div class="stats">
  <div><b>4</b><span>public repositories</span></div>
  <div><b>1</b><span>star earned</span></div>
  <div><b>10</b><span>active days</span></div>
  <div><b>6</b><span>days in a row, Dec 20–25</span></div>
</div>

<h2>Languages by repository</h2>
<div id="bar"></div>
<p>R, C and Python each lead one repository. Tap a color to filter.</p>

<h2>Repositories</h2>
<div class="tools">
  <input id="q" placeholder="Search repositories" aria-label="Search repositories">
  <select id="sort" aria-label="Sort">
    <option value="p">Recently updated</option>
    <option value="s">Most stars</option>
    <option value="n">Name</option>
  </select>
  <span id="chips" class="tools" style="margin:0"></span>
</div>
<div id="repos"></div>
<p style="margin-top:32px">Snapshot from December 25, 2026.</p>
</main>

<script>
const R=[
{n:"Shiney",l:"R",s:1,c:"2026-10-14",p:"2026-10-17",d:"Interactive web apps with R Shiny: dynamic interfaces, data visualization and real-time outputs."},
{n:"C-Programming-Workspace",l:"C",s:0,c:"2026-12-21",p:"2026-12-24",d:"C concepts, daily exercises, practical implementations and problem-solving, including data structures and algorithms."},
{n:"Python-Data-Science",l:"Python",s:0,c:"2026-12-23",p:"2026-12-23",d:"Python and data science learning journey with practical programs and projects."},
{n:"purvabarapatre5",l:"Profile",s:0,c:"2026-12-25",p:"2026-12-25",d:"Personal GitHub profile and developer portfolio."}
];
const C={R:"#9cc3ee",C:"#c3b5ea",Python:"#f5d08a",Profile:"#eeb4c8"};
const $=id=>document.getElementById(id);
const fmt=d=>d.toLocaleDateString("en-US",{month:"short",day:"numeric",year:"numeric",timeZone:"UTC"});

// Contribution levels: 1 light, 2 medium, 4 high
const lv={"2026-01-29":2,"2026-10-14":2,"2026-10-17":1,"2026-12-16":1,"2026-12-20":1,"2026-12-21":4,"2026-12-22":4,"2026-12-23":4,"2026-12-24":1,"2026-12-25":2};
const names=["none","light","medium","","high"];
for(let t=Date.UTC(2025,11,21);t<=Date.UTC(2026,11,25);t+=864e5){
  const d=new Date(t),k=d.toISOString().slice(0,10),v=lv[k]||0,b=document.createElement("button");
  b.className="l"+v;
  b.title=fmt(d);
  b.setAttribute("aria-label",fmt(d)+", activity "+names[v]);
  b.onclick=()=>{
    document.querySelector(".sel")?.classList.remove("sel");
    b.classList.add("sel");
    const made=R.filter(r=>r.c===k).map(r=>r.n);
    $("day").textContent=fmt(d)+": "+(v?names[v]+" activity":"no activity")+(made.length?". Created "+made.join(", "):"");
  };
  $("map").append(b);
}
$("sc").scrollLeft=2000;

let lang="All";
function chips(){
  $("chips").innerHTML="";
  ["All",...Object.keys(C)].forEach(x=>{
    const b=document.createElement("button");
    b.textContent=x;
    b.setAttribute("aria-pressed",x===lang);
    b.onclick=()=>{lang=x;chips();draw()};
    $("chips").append(b);
  });
}

function draw(){
  const q=$("q").value.toLowerCase(),s=$("sort").value;
  const L=R.filter(r=>(lang==="All"||r.l===lang)&&(r.n+r.d).toLowerCase().includes(q))
    .sort((a,b)=>s==="s"?b.s-a.s:s==="n"?a.n.localeCompare(b.n):b.p.localeCompare(a.p));
  $("repos").innerHTML=L.length?"":"<p>No repositories match. Clear the search or choose All.</p>";
  L.forEach(r=>{
    const e=document.createElement("article");
    e.className="panel repo";
    e.style.setProperty("--c",C[r.l]);
    e.innerHTML=`<h3>${r.n}</h3><p>${r.l}, ${r.s} ★</p><button aria-expanded="false">Show details</button><div class="more" hidden><p>${r.d}</p><p>Created ${fmt(new Date(r.c))}. Last push ${fmt(new Date(r.p))}.</p><a href="https://github.com/purvabarapatre5/${r.n}" target="_blank" rel="noopener">Open repository</a></div>`;
    const b=e.querySelector("button"),m=e.querySelector(".more");
    b.onclick=()=>{
      m.hidden=!m.hidden;
      b.setAttribute("aria-expanded",!m.hidden);
      b.textContent=m.hidden?"Show details":"Hide details";
    };
    $("repos").append(e);
  });
}

["R","C","Python"].forEach(x=>{
  const b=document.createElement("button");
  b.style.setProperty("--c",C[x]);
  b.title=x;
  b.setAttribute("aria-label",x);
  b.onclick=()=>{lang=x;chips();draw();$("repos").scrollIntoView({behavior:"smooth"})};
  $("bar").append(b);
});
$("q").oninput=$("sort").onchange=draw;
$("theme").onclick=()=>{
  const h=document.documentElement;
  h.dataset.theme=h.dataset.theme==="dark"?"light":"dark";
};
chips();
draw();
</script>
</body>
</html>
