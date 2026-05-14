<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Clima e Vegetação</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --dark-green: #1B4332;
    --mid-green: #2D6A4F;
    --light-green: #52B788;
    --pale-green: #D8F3DC;
    --tan: #E9C46A;
    --orange: #F4A261;
    --brown: #7C4F2F;
    --dark-brown: #4A2C1A;
    --off-white: #F8F9FA;
    --white: #ffffff;
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Lato', sans-serif;
    background: #111;
    color: var(--dark-brown);
    overflow-x: hidden;
  }

  /* ── NAVIGATION ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    justify-content: center;
    gap: 6px;
    padding: 10px 20px;
    background: rgba(27,67,50,0.92);
    backdrop-filter: blur(8px);
  }
  nav button {
    background: none;
    border: 1px solid rgba(255,255,255,0.25);
    color: var(--pale-green);
    padding: 5px 14px;
    border-radius: 20px;
    font-size: 12px;
    font-family: 'Lato', sans-serif;
    cursor: pointer;
    transition: all .25s;
    white-space: nowrap;
  }
  nav button:hover, nav button.active {
    background: var(--light-green);
    border-color: var(--light-green);
    color: white;
  }

  /* ── SLIDES ── */
  .slide {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 80px 60px 50px;
    position: relative;
    overflow: hidden;
    opacity: 0;
    transform: translateY(30px);
    transition: opacity .7s ease, transform .7s ease;
  }
  .slide.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* ── SLIDE 1: CAPA ── */
  #slide1 {
    background: var(--dark-green);
    min-height: 100vh;
  }
  #slide1 .accent-bar {
    position: absolute;
    left: 0; top: 0; bottom: 0;
    width: 8px;
    background: var(--light-green);
  }
  #slide1 .circle1 {
    position: absolute;
    right: -80px; top: -80px;
    width: 420px; height: 420px;
    border-radius: 50%;
    background: rgba(82,183,136,0.18);
  }
  #slide1 .circle2 {
    position: absolute;
    right: 40px; top: 40px;
    width: 280px; height: 280px;
    border-radius: 50%;
    background: rgba(82,183,136,0.1);
  }
  #slide1 .content { position: relative; z-index: 2; max-width: 900px; }
  #slide1 h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(48px, 7vw, 90px);
    font-weight: 900;
    color: var(--white);
    line-height: 1.1;
    margin-bottom: 20px;
    letter-spacing: -1px;
  }
  #slide1 .subtitle {
    font-size: 20px;
    color: var(--pale-green);
    font-weight: 300;
    margin-bottom: 50px;
    letter-spacing: 1px;
  }
  .topic-pills { display: flex; gap: 12px; flex-wrap: wrap; }
  .topic-pills span {
    background: var(--mid-green);
    border: 1px solid var(--light-green);
    color: white;
    padding: 8px 20px;
    border-radius: 30px;
    font-size: 13px;
    font-weight: 700;
    letter-spacing: .5px;
  }
  #slide1 .footer {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    background: var(--mid-green);
    padding: 12px 60px;
    color: var(--pale-green);
    font-size: 13px;
    letter-spacing: 2px;
    text-transform: uppercase;
  }

  /* ── SLIDE 2: RELAÇÃO ── */
  #slide2 { background: var(--off-white); }
  #slide2 .top-bar, #slide3 .top-bar, #slide4 .top-bar, #slide5 .top-bar, #slide6 .top-bar {
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 70px;
    display: flex;
    align-items: center;
    padding: 0 40px;
  }
  #slide2 .top-bar { background: var(--dark-green); }
  #slide3 .top-bar { background: var(--brown); }
  #slide4 .top-bar { background: var(--orange); }
  #slide5 .top-bar { background: var(--mid-green); }
  #slide6 .top-bar { background: var(--dark-green); }
  .top-bar h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(20px, 2.5vw, 26px);
    color: white;
    font-weight: 700;
  }
  .intro-text {
    font-size: 15px;
    color: var(--dark-brown);
    line-height: 1.7;
    margin-bottom: 30px;
    max-width: 900px;
  }
  .cards-row { display: flex; gap: 20px; flex-wrap: wrap; }
  .card {
    flex: 1 1 200px;
    background: white;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 4px 16px rgba(0,0,0,0.08);
    border: 1.5px solid var(--light-green);
  }
  .card-header {
    background: var(--mid-green);
    color: white;
    padding: 12px 16px;
    font-family: 'Playfair Display', serif;
    font-size: 16px;
    font-weight: 700;
  }
  .card-body {
    padding: 16px;
    font-size: 13.5px;
    line-height: 1.65;
    color: var(--dark-brown);
  }
  .tip-box {
    background: var(--pale-green);
    border: 1px solid var(--light-green);
    border-radius: 10px;
    padding: 14px 20px;
    font-size: 13px;
    color: var(--dark-green);
    margin-top: 24px;
    line-height: 1.6;
  }

  /* ── SLIDE 3: FALTA DE CHUVA ── */
  #slide3 { background: var(--off-white); }
  .two-col { display: flex; gap: 30px; align-items: flex-start; flex-wrap: wrap; }
  .col-left { flex: 1.2 1 300px; }
  .col-right { flex: 0.8 1 220px; }
  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: 18px;
    font-weight: 700;
    color: var(--brown);
    margin-bottom: 14px;
  }
  .effect-row {
    padding: 12px 16px;
    font-size: 13px;
    color: var(--dark-brown);
    line-height: 1.5;
    border: 0.5px solid #E8D5C0;
  }
  .effect-row:nth-child(odd) { background: #FFF8F0; }
  .effect-row:nth-child(even) { background: white; }
  .stat-box {
    background: rgba(233,196,106,0.25);
    border: 1px solid var(--tan);
    border-radius: 10px;
    padding: 20px;
  }
  .stat-box h4 {
    font-family: 'Playfair Display', serif;
    font-size: 16px;
    color: var(--brown);
    margin-bottom: 16px;
  }
  .stat-item { margin-bottom: 18px; }
  .stat-num {
    font-family: 'Playfair Display', serif;
    font-size: 38px;
    font-weight: 700;
    color: var(--brown);
    line-height: 1;
  }
  .stat-label { font-size: 12px; color: var(--dark-brown); margin-top: 4px; line-height: 1.4; }

  /* ── SLIDE 4: ADAPTAÇÕES ── */
  #slide4 { background: var(--off-white); }
  .adapt-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
  }
  .adapt-card {
    background: white;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 3px 12px rgba(0,0,0,0.07);
    border: 1px solid var(--orange);
  }
  .adapt-header {
    background: #FEF3E2;
    padding: 10px 14px;
    font-family: 'Playfair Display', serif;
    font-size: 14px;
    font-weight: 700;
    color: var(--brown);
  }
  .adapt-body {
    padding: 12px 14px;
    font-size: 12.5px;
    color: var(--dark-brown);
    line-height: 1.6;
  }

  /* ── SLIDE 5: CICLOS ── */
  #slide5 { background: var(--off-white); }
  .cycle-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
  }
  .cycle-card {
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 3px 12px rgba(0,0,0,0.07);
  }
  .cycle-header {
    padding: 12px 16px;
    font-family: 'Playfair Display', serif;
    font-size: 15px;
    font-weight: 700;
    color: white;
  }
  .cycle-body {
    background: white;
    padding: 14px 16px;
    font-size: 13px;
    color: var(--dark-brown);
    line-height: 1.65;
    border: 2px solid transparent;
  }
  .cycle-card:nth-child(1) .cycle-header { background: var(--mid-green); }
  .cycle-card:nth-child(1) .cycle-body   { border-color: var(--mid-green); border-top: none; }
  .cycle-card:nth-child(2) .cycle-header { background: var(--light-green); }
  .cycle-card:nth-child(2) .cycle-body   { border-color: var(--light-green); border-top: none; }
  .cycle-card:nth-child(3) .cycle-header { background: var(--orange); }
  .cycle-card:nth-child(3) .cycle-body   { border-color: var(--orange); border-top: none; }
  .cycle-card:nth-child(4) .cycle-header { background: var(--tan); color: var(--dark-brown); }
  .cycle-card:nth-child(4) .cycle-body   { border-color: var(--tan); border-top: none; }
  .cycle-arrow {
    text-align: center;
    font-size: 24px;
    color: #aaa;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  /* ── SLIDE 6: CAATINGA ── */
  #slide6 { background: var(--off-white); }
  .caatinga-grid { display: flex; gap: 30px; flex-wrap: wrap; }
  .caatinga-left { flex: 1 1 300px; }
  .caatinga-right { flex: 1 1 300px; }
  .caatinga-text {
    font-size: 13.5px;
    color: var(--dark-brown);
    line-height: 1.75;
    margin-bottom: 20px;
  }
  .stats-row { display: flex; gap: 10px; }
  .stat-badge {
    flex: 1;
    background: var(--dark-green);
    border-radius: 8px;
    padding: 14px 10px;
    text-align: center;
  }
  .stat-badge .num {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
    font-weight: 700;
    color: var(--tan);
    display: block;
  }
  .stat-badge .lbl {
    font-size: 10px;
    color: var(--pale-green);
    margin-top: 4px;
    display: block;
    line-height: 1.3;
  }
  .importance-row {
    padding: 11px 14px;
    font-size: 13px;
    color: var(--dark-brown);
    line-height: 1.5;
    border: 0.5px solid var(--light-green);
  }
  .importance-row:nth-child(odd) { background: var(--pale-green); }
  .importance-row:nth-child(even) { background: white; }

  /* ── SLIDE 7: CONCLUSÃO ── */
  #slide7 {
    background: var(--dark-green);
    justify-content: center;
    align-items: flex-start;
  }
  #slide7 .accent-bar {
    position: absolute;
    left: 0; top: 0; bottom: 0;
    width: 8px;
    background: var(--light-green);
  }
  #slide7 .circle1 {
    position: absolute;
    right: -60px; bottom: -60px;
    width: 380px; height: 380px;
    border-radius: 50%;
    background: rgba(82,183,136,0.15);
    pointer-events: none;
  }
  #slide7 .content { position: relative; z-index: 2; max-width: 860px; }
  #slide7 h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(36px, 5vw, 56px);
    font-weight: 900;
    color: var(--tan);
    margin-bottom: 28px;
  }
  #slide7 p {
    font-size: 16px;
    color: var(--pale-green);
    line-height: 1.8;
    margin-bottom: 20px;
    font-weight: 300;
  }
  .takeaways {
    display: flex;
    gap: 14px;
    flex-wrap: wrap;
    margin-top: 30px;
  }
  .takeaway {
    background: var(--mid-green);
    border: 1px solid var(--light-green);
    color: white;
    padding: 10px 22px;
    border-radius: 30px;
    font-size: 13px;
    font-weight: 700;
  }
  #slide7 .footer-bar {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    background: var(--mid-green);
    padding: 12px 60px;
    color: var(--pale-green);
    font-size: 13px;
    font-style: italic;
  }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  .slide.visible .card,
  .slide.visible .adapt-card,
  .slide.visible .cycle-card,
  .slide.visible .effect-row,
  .slide.visible .importance-row {
    animation: fadeUp .5s ease both;
  }
  .slide.visible .card:nth-child(1)  { animation-delay: .1s; }
  .slide.visible .card:nth-child(2)  { animation-delay: .2s; }
  .slide.visible .card:nth-child(3)  { animation-delay: .3s; }
  .slide.visible .adapt-card:nth-child(1) { animation-delay: .05s; }
  .slide.visible .adapt-card:nth-child(2) { animation-delay: .1s; }
  .slide.visible .adapt-card:nth-child(3) { animation-delay: .15s; }
  .slide.visible .adapt-card:nth-child(4) { animation-delay: .2s; }
  .slide.visible .adapt-card:nth-child(5) { animation-delay: .25s; }
  .slide.visible .adapt-card:nth-child(6) { animation-delay: .3s; }
  .slide.visible .cycle-card:nth-child(1) { animation-delay: .1s; }
  .slide.visible .cycle-card:nth-child(2) { animation-delay: .2s; }
  .slide.visible .cycle-card:nth-child(3) { animation-delay: .3s; }
  .slide.visible .cycle-card:nth-child(4) { animation-delay: .4s; }

  @media (max-width: 700px) {
    .slide { padding: 80px 20px 40px; }
    .adapt-grid { grid-template-columns: 1fr 1fr; }
    .cycle-grid { grid-template-columns: 1fr; }
    nav button { font-size: 10px; padding: 4px 10px; }
    #slide7 .footer-bar { padding: 12px 20px; }
    #slide1 .footer { padding: 12px 20px; }
  }
  @media (max-width: 480px) {
    .adapt-grid { grid-template-columns: 1fr; }
    .stats-row { flex-direction: column; }
  }
</style>
</head>
<body>

<nav id="navbar">
  <button onclick="goTo(0)" class="active">Capa</button>
  <button onclick="goTo(1)">Clima & Veg.</button>
  <button onclick="goTo(2)">Falta de Chuva</button>
  <button onclick="goTo(3)">Adaptações</button>
  <button onclick="goTo(4)">Ciclos</button>
  <button onclick="goTo(5)">Caatinga</button>
  <button onclick="goTo(6)">Conclusão</button>
</nav>

<!-- SLIDE 1 -->
<section class="slide" id="slide1">
  <div class="accent-bar"></div>
  <div class="circle1"></div>
  <div class="circle2"></div>
  <div class="content">
    <h1>Clima e<br>Vegetação</h1>
    <p class="subtitle">Como o ambiente molda a vida das plantas</p>
    <div class="topic-pills">
      <span>🌧️ Chuva e vegetação</span>
      <span>🌵 Seca e adaptações</span>
      <span>🔄 Ciclos vegetais</span>
      <span>🌿 A Caatinga</span>
    </div>
  </div>
  <div class="footer">Geografia &nbsp;|&nbsp; Biologia &nbsp;|&nbsp; Meio Ambiente</div>
</section>

<!-- SLIDE 2 -->
<section class="slide" id="slide2">
  <div class="top-bar"><h2>🌿 Relação entre Clima e Vegetação</h2></div>
  <p class="intro-text" style="margin-top:20px;">
    O clima é o principal fator que determina o tipo de vegetação em cada região do planeta.
    Temperatura, chuva e umidade definem quais plantas conseguem sobreviver e prosperar.
  </p>
  <div class="cards-row">
    <div class="card">
      <div class="card-header">🌡️ Temperatura</div>
      <div class="card-body">Determina o ritmo de crescimento, floração e frutificação das plantas. Regiões mais quentes favorecem florestas densas e tropicais.</div>
    </div>
    <div class="card">
      <div class="card-header">💧 Precipitação</div>
      <div class="card-body">Quantidade e distribuição das chuvas define a densidade e diversidade da vegetação. Áreas com mais chuva têm maior biodiversidade.</div>
    </div>
    <div class="card">
      <div class="card-header">☀️ Luminosidade</div>
      <div class="card-body">A duração da luz solar influencia a fotossíntese e o ciclo das estações. Dias mais longos aceleram o crescimento das plantas.</div>
    </div>
  </div>
  <div class="tip-box">
    💡 Biomas diferentes surgem de combinações únicas de clima — desde a floresta tropical úmida até os desertos áridos.
  </div>
</section>

<!-- SLIDE 3 -->
<section class="slide" id="slide3">
  <div class="top-bar"><h2>🌵 Como a Falta de Chuva Afeta as Plantas?</h2></div>
  <div class="two-col" style="margin-top:20px;">
    <div class="col-left">
      <p class="section-title">Efeitos da Seca nas Plantas</p>
      <div class="effect-row">🍂 Desidratação celular — as células perdem água e a planta murcha</div>
      <div class="effect-row">🌿 Fechamento dos estômatos — reduz a fotossíntese para conservar água</div>
      <div class="effect-row">🌾 Queda das folhas — reduz a perda de água por transpiração</div>
      <div class="effect-row">🌱 Crescimento lento — falta de água limita a absorção de nutrientes do solo</div>
      <div class="effect-row">💀 Morte da planta — se a seca for prolongada, sem adaptações, a planta não sobrevive</div>
    </div>
    <div class="col-right">
      <div class="stat-box">
        <h4>Sabia que...</h4>
        <div class="stat-item">
          <div class="stat-num">70%</div>
          <div class="stat-label">do peso fresco de uma planta é água</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">30%</div>
          <div class="stat-label">de queda na chuva já causa estresse hídrico em muitas espécies</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">6 meses</div>
          <div class="stat-label">é o período seco que a Caatinga suporta anualmente</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SLIDE 4 -->
<section class="slide" id="slide4">
  <div class="top-bar"><h2>🔥 Adaptações ao Calor e à Seca</h2></div>
  <p class="intro-text" style="margin-top:20px;">
    As plantas desenvolveram estratégias incríveis para sobreviver em climas áridos e quentes:
  </p>
  <div class="adapt-grid">
    <div class="adapt-card">
      <div class="adapt-header">🌵 Suculência</div>
      <div class="adapt-body">Cactos e suculentas armazenam água no caule ou nas folhas para usar nos períodos de seca.</div>
    </div>
    <div class="adapt-card">
      <div class="adapt-header">🍁 Folhas Reduzidas</div>
      <div class="adapt-body">Folhas menores ou transformadas em espinhos diminuem a perda de água por transpiração.</div>
    </div>
    <div class="adapt-card">
      <div class="adapt-header">🌿 Raízes Profundas</div>
      <div class="adapt-body">Raízes longas e ramificadas buscam água nas camadas mais profundas do solo.</div>
    </div>
    <div class="adapt-card">
      <div class="adapt-header">🌙 Metabolismo CAM</div>
      <div class="adapt-body">Abertura dos estômatos à noite, quando está mais fresco, para reduzir a evaporação.</div>
    </div>
    <div class="adapt-card">
      <div class="adapt-header">🛡️ Cutícula Espessa</div>
      <div class="adapt-body">Camada protetora sobre as folhas evita a perda de umidade para o ambiente seco.</div>
    </div>
    <div class="adapt-card">
      <div class="adapt-header">💤 Dormência</div>
      <div class="adapt-body">Algumas plantas "dormem" na seca: perdem folhas e reduzem o metabolismo ao mínimo.</div>
    </div>
  </div>
</section>

<!-- SLIDE 5 -->
<section class="slide" id="slide5">
  <div class="top-bar"><h2>🔄 Ciclos: A Vegetação Seca e Renasce</h2></div>
  <p class="intro-text" style="margin-top:20px;">
    Muitas plantas passam por ciclos naturais de dormência e renascimento conforme as estações mudam:
  </p>
  <div class="cycle-grid">
    <div class="cycle-card">
      <div class="cycle-header">🌧️ Estação Chuvosa</div>
      <div class="cycle-body">Chuvas chegam • Solo se hidrata • Raízes absorvem água e nutrientes em abundância</div>
    </div>
    <div class="cycle-card">
      <div class="cycle-header">🌿 Florescimento</div>
      <div class="cycle-body">Brotos surgem • Folhas se abrem • Flores aparecem • Período de maior vitalidade</div>
    </div>
    <div class="cycle-card">
      <div class="cycle-header">☀️ Período de Seca</div>
      <div class="cycle-body">Calor intenso • Plantas perdem folhas • Dormência inicia • Solo resseca</div>
    </div>
    <div class="cycle-card">
      <div class="cycle-header">💧 Primeiras Chuvas</div>
      <div class="cycle-body">Sementes germinam • Galhos revivem • Paisagem se transforma • Ciclo se reinicia</div>
    </div>
  </div>
</section>

<!-- SLIDE 6 -->
<section class="slide" id="slide6">
  <div class="top-bar"><h2>🌵 A Importância da Caatinga</h2></div>
  <div class="caatinga-grid" style="margin-top:20px;">
    <div class="caatinga-left">
      <p class="section-title">O Que é a Caatinga?</p>
      <p class="caatinga-text">
        A Caatinga é um bioma <strong>exclusivamente brasileiro</strong>, presente no Nordeste do país.
        Seu nome em tupi significa <em>"mata branca"</em> — referência à aparência das plantas na época seca,
        quando perdem as folhas.
      </p>
      <p class="caatinga-text">
        É o único bioma que existe apenas no Brasil, com uma biodiversidade surpreendente e única no mundo.
      </p>
      <div class="stats-row">
        <div class="stat-badge"><span class="num">11%</span><span class="lbl">do território brasileiro</span></div>
        <div class="stat-badge"><span class="num">27M</span><span class="lbl">pessoas vivem na região</span></div>
        <div class="stat-badge"><span class="num">+5.300</span><span class="lbl">espécies vegetais catalogadas</span></div>
      </div>
    </div>
    <div class="caatinga-right">
      <p class="section-title">Por Que é Importante?</p>
      <div class="importance-row">💧 Regulação hídrica — protege rios e nascentes do Nordeste</div>
      <div class="importance-row">🐦 Biodiversidade — lar de animais endêmicos como o preá e a ararinha-azul</div>
      <div class="importance-row">🌱 Plantas medicinais — mais de 300 espécies usadas na medicina popular</div>
      <div class="importance-row">🌾 Sustento — fonte de alimento e renda para populações do semiárido</div>
      <div class="importance-row">🌡️ Resistência ao calor — modelo natural de adaptação às mudanças climáticas</div>
    </div>
  </div>
</section>

<!-- SLIDE 7 -->
<section class="slide" id="slide7">
  <div class="accent-bar"></div>
  <div class="circle1"></div>
  <div class="content">
    <h2>Conclusão</h2>
    <p>
      O clima e a vegetação estão profundamente interligados. As plantas respondem e se adaptam às
      condições climáticas — seja armazenando água, perdendo folhas ou entrando em dormência.
    </p>
    <p>
      A Caatinga é um exemplo extraordinário dessa relação: um bioma que, apesar da seca extrema,
      abriga uma vida rica e resiliente — e que merece toda a nossa proteção.
    </p>
    <div class="takeaways">
      <span class="takeaway">🌿 Clima determina biomas</span>
      <span class="takeaway">💧 Seca exige adaptação</span>
      <span class="takeaway">🌵 Caatinga é única no mundo</span>
    </div>
  </div>
  <div class="footer-bar">Preservar a vegetação é preservar o equilíbrio do nosso planeta 🌍</div>
</section>

<script>
  const slides = document.querySelectorAll('.slide');
  const navBtns = document.querySelectorAll('nav button');

  // Intersection Observer for animations
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) e.target.classList.add('visible');
    });
  }, { threshold: 0.15 });
  slides.forEach(s => observer.observe(s));

  // Update active nav button on scroll
  const scrollObserver = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        const idx = Array.from(slides).indexOf(e.target);
        navBtns.forEach((b, i) => b.classList.toggle('active', i === idx));
      }
    });
  }, { threshold: 0.5 });
  slides.forEach(s => scrollObserver.observe(s));

  // Navigate to slide
  function goTo(idx) {
    slides[idx].scrollIntoView({ behavior: 'smooth' });
  }
</script>
</body>
</html>
