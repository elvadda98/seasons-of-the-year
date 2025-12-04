<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Seasons – Practice Games</title>

<style>
  * { box-sizing: border-box; font-family: "Comic Sans MS", system-ui, sans-serif; }
  html { scroll-behavior: smooth; }
  body {
    margin: 0; padding: 0;
    background: linear-gradient(135deg, #ffefd5, #e0f7fa);
    color: #333;
  }

  header { text-align: center; padding: 20px 10px 10px; }
  h1 { margin: 0; font-size: 2.4rem; color: #2e7d32; text-shadow: 1px 1px 0 #fff; }
  .subtitle { margin-top: 8px; font-size: 1.1rem; }

  .container { max-width: 900px; margin: 0 auto 40px; padding: 0 15px 30px; }

  .game-menu {
    margin: 15px auto 30px; padding: 15px; border-radius: 12px;
    background: rgba(255,255,255,0.9); display: flex; flex-wrap: wrap;
    justify-content: center; gap: 10px; box-shadow: 0 2px 4px rgba(0,0,0,0.15);
  }

  .game-menu button {
    border: none; border-radius: 20px; padding: 8px 15px;
    font-size: 0.95rem; cursor: pointer; background: #ffb74d;
    transition: transform .1s, box-shadow .1s, background .2s;
  }
  .game-menu button:hover {
    transform: translateY(-1px); box-shadow: 0 3px 6px rgba(0,0,0,0.2);
    background: #ffa726;
  }

  .game-section {
    margin-bottom: 30px; padding: 20px;
    border-radius: 16px; background: rgba(255,255,255,0.95);
    box-shadow: 0 3px 8px rgba(0,0,0,0.18);
  }
  .game-section h2 { margin-top: 0; font-size: 1.5rem; color: #1565c0; }
  .game-description { margin-bottom: 15px; font-size: 0.98rem; }

  .btn {
    border: none; border-radius: 18px; padding: 8px 14px; font-size: 0.95rem;
    cursor: pointer; margin: 5px 4px;
    transition: transform .1s, box-shadow .1s, background .2s;
  }
  .btn-primary { background: #42a5f5; color: #fff; }
  .btn-primary:hover { background: #1e88e5; transform: translateY(-1px); }

  .btn-secondary { background: #ab47bc; color: #fff; }
  .btn-secondary:hover { background: #8e24aa; }

  .feedback { margin-top: 10px; min-height: 20px; font-weight: bold; }
  .correct { color: #2e7d32; }
  .incorrect { color: #c62828; }

  /* Cards for Game 1 */
  .season-card {
    border-radius: 12px; padding: 12px 15px; margin: 10px 0;
    background: #fff8e1; border: 2px solid #fbc02d;
    box-shadow: 0 3px 6px rgba(0,0,0,0.15);
  }
  .season-card h3 { margin: 0 0 5px; color: #e65100; }

  /* Game 2 */
  .option-btn { background: #fff59d; }
  .option-btn:hover { background: #fff176; }

  /* Game 3 order */
  .order-list { list-style: none; padding: 0; margin: 10px 0; }
  .order-list li {
    background: #bbdefb; margin-bottom: 6px; padding: 8px 10px;
    border-radius: 10px; cursor: pointer; border: 2px solid transparent;
    display: flex; justify-content: space-between;
  }
  .order-list li.selected { border-color: #f9a825; background: #fff8e1; }
  .order-list li.correct-order { border-color: #2e7d32; }
  .order-list li.wrong-order { border-color: #c62828; }

  /* Game 4 match */
  .g4-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 10px;
  }
  .g4-select {
    width: 100%; padding: 4px 6px; border-radius: 8px;
    border: 2px solid #ce93d8; font-size: 0.95rem;
  }

  .back-top { margin-top: 15px; text-align: right; }
  .back-top a { text-decoration: none; color: #1565c0; }

  @media(max-width:600px){ .g4-grid{ grid-template-columns: 1fr; } }
</style>
</head>

<body>
<a id="top"></a>

<header>
  <h1>Seasons – Practice Games</h1>
  <p class="subtitle">Learn and practice the 4 seasons in English!</p>
</header>

<div class="container">

  <!-- MENU -->
  <nav class="game-menu">
    <button onclick="document.getElementById('game1').scrollIntoView()">Game 1 – Learn the Seasons</button>
    <button onclick="document.getElementById('game2').scrollIntoView()">Game 2 – Italian to English</button>
    <button onclick="document.getElementById('game3').scrollIntoView()">Game 3 – Put in Order</button>
    <button onclick="document.getElementById('game4').scrollIntoView()">Game 4 – Match Translations</button>
  </nav>

  <!-- GAME 1 -->
  <section id="game1" class="game-section">
    <h2>Game 1 – Learn the Seasons</h2>
    <p class="game-description">Read the English and Italian names. Then try the games below!</p>

    <div class="season-card">
      <h3>Spring – Primavera 🌸</h3>
      Flowers begin to grow. The weather becomes warmer.
    </div>
    <div class="season-card">
      <h3>Summer – Estate ☀️</h3>
      Hot weather, holidays, swimming!
    </div>
    <div class="season-card">
      <h3>Autumn (Fall) – Autunno 🍂</h3>
      Leaves fall from the trees.
    </div>
    <div class="season-card">
      <h3>Winter – Inverno ❄️</h3>
      Cold, snow (sometimes!), and Christmas.
    </div>

    <p class="back-top"><a href="#top">⬆ Back to top</a></p>
  </section>

  <!-- GAME 2 -->
  <section id="game2" class="game-section">
    <h2>Game 2 – Multiple Choice (Italian → English)</h2>
    <p class="game-description">Choose the correct English season!</p>

    <div id="g2-question"></div>
    <div id="g2-options"></div>
    <div id="g2-feedback" class="feedback"></div>
    <button class="btn btn-primary" id="g2-next">Next ➜</button>

    <p class="back-top"><a href="#top">⬆ Back to top</a></p>
  </section>

  <!-- GAME 3 -->
  <section id="game3" class="game-section">
    <h2>Game 3 – Put the Seasons in Order</h2>
    <p class="game-description">Click two seasons to swap. Correct order: Spring → Summer → Autumn → Winter.</p>

    <ul id="g3-list" class="order-list"></ul>

    <button class="btn btn-primary" id="g3-check">Check order</button>
    <button class="btn btn-secondary" id="g3-reset">Shuffle / Reset</button>
    <div id="g3-feedback" class="feedback"></div>

    <p class="back-top"><a href="#top">⬆ Back to top</a></p>
  </section>

  <!-- GAME 4 -->
  <section id="game4" class="game-section">
    <h2>Game 4 – Match the Translation</h2>
    <p class="game-description">Match each English season with the correct Italian translation!</p>

    <div id="g4-grid" class="g4-grid"></div>

    <button class="btn btn-primary" id="g4-check">Check matches</button>
    <button class="btn btn-secondary" id="g4-reset">Reset</button>
    <div id="g4-feedback" class="feedback"></div>

    <p class="back-top"><a href="#top">⬆ Back to top</a></p>
  </section>

</div>

<script>
/* DATA */
const engSeasons = ["Spring", "Summer", "Autumn", "Winter"];
const itaSeasons = ["Primavera", "Estate", "Autunno", "Inverno"];

function shuffle(a){
  const arr=a.slice();
  for(let i=arr.length-1;i>0;i--){
    const j=Math.floor(Math.random()*(i+1));
    [arr[i],arr[j]]=[arr[j],arr[i]];
  }
  return arr;
}

/* GAME 2 – Multiple Choice */
(function(){
  const q=document.getElementById("g2-question");
  const opts=document.getElementById("g2-options");
  const fb=document.getElementById("g2-feedback");
  const next=document.getElementById("g2-next");
  let correct=null;

  function newQ(){
    fb.textContent="";
    opts.innerHTML="";
    const idx=Math.floor(Math.random()*4);
    q.innerHTML=`<strong>Italian:</strong> ${itaSeasons[idx]} ➜ ?`;
    correct=engSeasons[idx];

    let choices=shuffle(engSeasons.filter(s=>s!==correct)).slice(0,2);
    choices.push(correct);
    choices=shuffle(choices);

    choices.forEach(c=>{
      const b=document.createElement("button");
      b.className="btn option-btn";
      b.textContent=c;
      b.onclick=()=>{
        if(c===correct){ fb.textContent="Correct! 😊"; fb.className="feedback correct";}
        else { fb.textContent="Try again! 😅"; fb.className="feedback incorrect";}
      };
      opts.appendChild(b);
    });
  }
  next.onclick=newQ;
  newQ();
})();

/* GAME 3 – Order Seasons */
(function(){
  const list=document.getElementById("g3-list");
  const check=document.getElementById("g3-check");
  const reset=document.getElementById("g3-reset");
  const fb=document.getElementById("g3-feedback");

  let selected=null;

  function build(){
    list.innerHTML="";
    fb.textContent="";
    const shuffled=shuffle(engSeasons);
    shuffled.forEach(s=>{
      const li=document.createElement("li");
      li.textContent=s;
      li.dataset.season=s;
      li.onclick=()=>select(li);
      list.appendChild(li);
    });
  }

  function select(li){
    const items=[...list.children];
    const i=items.indexOf(li);

    if(selected===null){
      selected=i;
      li.classList.add("selected");
    } else if(selected===i){
      li.classList.remove("selected");
      selected=null;
    } else {
      const first=items[selected];
      const tmp=first.dataset.season;
      first.dataset.season=li.dataset.season;
      li.dataset.season=tmp;

      first.textContent=first.dataset.season;
      li.textContent=li.dataset.season;

      first.classList.remove("selected");
      selected=null;
    }
  }

  check.onclick=()=>{
    const items=[...list.children];
    let all=true;
    items.forEach((li,i)=>{
      li.classList.remove("correct-order","wrong-order","selected");
      if(li.dataset.season===engSeasons[i]){
        li.classList.add("correct-order");
      } else {
        li.classList.add("wrong-order");
        all=false;
      }
    });
    if(all){ fb.textContent="Perfect order! 🎉"; fb.className="feedback correct";}
    else { fb.textContent="Not yet, try again!"; fb.className="feedback incorrect"; }
  };

  reset.onclick=build;
  build();
})();

/* GAME 4 – Match English to Italian */
(function(){
  const grid=document.getElementById("g4-grid");
  const check=document.getElementById("g4-check");
  const reset=document.getElementById("g4-reset");
  const fb=document.getElementById("g4-feedback");

  engSeasons.forEach((eng,i)=>{
    const d1=document.createElement("div");
    d1.textContent=eng;

    const d2=document.createElement("div");
    const sel=document.createElement("select");
    sel.className="g4-select";
    sel.dataset.answer=itaSeasons[i];

    sel.innerHTML=`<option value="">-- choose --</option>`+
      itaSeasons.map(x=>`<option>${x}</option>`).join("");

    d2.appendChild(sel);
    grid.appendChild(d1); grid.appendChild(d2);
  });

  check.onclick=()=>{
    let correct=0;
    document.querySelectorAll(".g4-select").forEach(s=>{
      if(s.value===s.dataset.answer){
        s.style.borderColor="#2e7d32"; s.style.background="#c8e6c9"; correct++;
      } else {
        s.style.borderColor="#c62828"; s.style.background="#ffcdd2";
      }
    });
    if(correct===4){ fb.textContent="All correct! 🎉"; fb.className="feedback correct";}
    else { fb.textContent=`You got ${correct}/4 correct`; fb.className="feedback incorrect"; }
  };

  reset.onclick=()=>{
    document.querySelectorAll(".g4-select").forEach(s=>{
      s.value=""; s.style.borderColor="#ce93d8"; s.style.background="white";
    });
    fb.textContent="";
  };
})();
</script>

</body>
</html>
