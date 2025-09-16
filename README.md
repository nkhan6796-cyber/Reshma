<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Reshma Khan — About Me</title>
  <style>
    :root{
      --bg:#0f1724; --card:#0b1220; --accent:#ff7b72; --muted:#9aa4b2;
      --glass: rgba(255,255,255,0.04);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{
      margin:0; min-height:100vh; background:
      radial-gradient(1200px 600px at 10% 10%, rgba(255,123,114,0.06), transparent 8%),
      linear-gradient(180deg,#071024 0%, #071827 100%);
      color:#e6eef6; -webkit-font-smoothing:antialiased;
    }
    .container{max-width:920px; margin:48px auto; padding:28px;}
    header{display:flex; gap:20px; align-items:center;}
    .avatar{
      width:112px; height:112px; border-radius:18px; background:linear-gradient(135deg,var(--accent),#ffb199); display:flex;
      align-items:center; justify-content:center; font-weight:700; font-size:34px; color:#081023; box-shadow:0 8px 30px rgba(0,0,0,0.6);
    }
    h1{margin:0;font-size:28px}
    p.lead{margin:6px 0 0;color:var(--muted)}
    .card{margin-top:22px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:14px; padding:18px; box-shadow:0 6px 24px rgba(2,6,23,0.6); border:1px solid rgba(255,255,255,0.03);}
    .grid{display:grid; grid-template-columns: 1fr 320px; gap:18px;}
    .section{padding:14px 10px}
    h2{margin:0 0 10px; font-size:16px; color:#fff}
    ul{margin:8px 0 0; padding-left:18px; color:var(--muted)}
    .meta{font-size:14px;color:var(--muted); margin-top:8px}
    .tag{display:inline-block; background:var(--glass); padding:6px 10px; border-radius:999px; font-size:13px; margin-right:8px; color:var(--muted)}
    .toggle{
      display:flex; gap:8px; align-items:center; justify-content:flex-end;
    }
    .btn{
      background:transparent; border:1px solid rgba(255,255,255,0.06); color:var(--muted); padding:8px 12px; border-radius:10px; cursor:pointer;
    }
    .btn.active{border-color:var(--accent); color:var(--accent); box-shadow:0 6px 18px rgba(255,123,114,0.06)}
    footer{margin-top:18px; color:var(--muted); font-size:13px; text-align:center}
    /* smaller screens */
    @media (max-width:880px){
      .grid{grid-template-columns:1fr; }
      header{flex-direction:row}
      .toggle{justify-content:flex-start; margin-top:12px}
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="avatar">RK</div>
      <div>
        <h1>Reshma Khan</h1>
        <p class="lead">Married to Asif Khan • Homemaker • Proud of my unique sense of humor</p>
        <div class="meta">Location: India • Languages: Hindi, English • Education: Double MA</div>
      </div>
      <div style="margin-left:auto" class="toggle" aria-hidden="true">
        <button id="politeBtn" class="btn active">Polite</button>
        <button id="edgyBtn" class="btn">Edgy (safe)</button>
      </div>
    </header>

    <div class="card">
      <div class="grid">
        <div class="section">
          <h2>About Me</h2>
          <p style="color:var(--muted); margin:0 0 12px">
            Hello — I’m Reshma. I’m happily married to <strong>Asif Khan</strong> and I take pride in being the heart of our home.
            I love cooking, making mischief, and keeping life lively with a little bit of dramatic, playful humor.
          </p>

          <h2>Hobbies</h2>
          <div id="hobbiesPolite">
            <ul>
              <li>Keeping our home cozy and organized</li>
              <li>Cooking new recipes and experimenting in the kitchen</li>
              <li>Sharing jokes and playful banter with Asif</li>
            </ul>
          </div>
          <div id="hobbiesEdgy" style="display:none">
            <ul>
              <li>Playful mischief & dramatic, over-the-top jokes</li>
              <li>Vampire-style dark humor (all metaphorical — just for laughs)</li>
              <li>Teasing Asif until he can’t stop laughing</li>
            </ul>
          </div>

          <h2>Interests</h2>
          <div id="interestsPolite">
            <ul>
              <li>Warm family meals and lively conversation</li>
              <li>Reading (even if I sometimes call myself 'panpad' for fun)</li>
              <li>Discovering small joys in everyday life</li>
            </ul>
          </div>
          <div id="interestsEdgy" style="display:none">
            <ul>
              <li>Dark-humor one-liners (safe, theatrical, and always consensual)</li>
              <li>Making our home a stage for playful antics</li>
              <li>Roasting Asif lovingly — he knows I’m kidding!</li>
            </ul>
          </div>

          <h2>Education</h2>
          <p style="color:var(--muted)">I completed two M.A. degrees. I like to joke that I’m "dubble MA" — smart enough on paper, still delightfully human in life.</p>
        </div>

        <aside class="section" style="background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent); border-radius:10px">
          <h2>Quick facts</h2>
          <div style="margin-top:8px">
            <div class="tag">Married: Asif Khan</div>
            <div class="tag">Role: Housewife</div>
            <div class="tag">Education: Double MA</div>
          </div>

          <h2 style="margin-top:14px">Contact</h2>
          <p style="color:var(--muted); margin:6px 0 0">Want to say hi or collaborate on a playful project? Add your preferred contact method here.</p>

          <h2 style="margin-top:14px">Want to edit?</h2>
          <p style="color:var(--muted); margin:6px 0 0">Open this file in a text editor and change the text inside the &lt;div&gt; blocks. The "Edgy (safe)" view keeps the spirit of dark humor without violent language.</p>
        </aside>
      </div>

      <footer>
        © <span id="year"></span> Reshma Khan — Made with a wink and lots of tea.
      </footer>
    </div>
  </div>

  <script>
    // set year
    document.getElementById('year').textContent = new Date().getFullYear();

    const politeBtn = document.getElementById('politeBtn');
    const edgyBtn = document.getElementById('edgyBtn');

    function setMode(mode){
      const isPolite = mode === 'polite';
      document.getElementById('hobbiesPolite').style.display = isPolite ? '' : 'none';
      document.getElementById('interestsPolite').style.display = isPolite ? '' : 'none';
      document.getElementById('hobbiesEdgy').style.display = isPolite ? 'none' : '';
      document.getElementById('interestsEdgy').style.display = isPolite ? 'none' : '';
      politeBtn.classList.toggle('active', isPolite);
      edgyBtn.classList.toggle('active', !isPolite);
    }

    politeBtn.addEventListener('click', ()=> setMode('polite'));
    edgyBtn.addEventListener('click', ()=> setMode('edgy'));
  </script>
</body>
</html>
