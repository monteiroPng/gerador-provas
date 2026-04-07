<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gerador de Provas</title>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;500;600&family=Lora:ital,wght@0,400;0,500&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#f5f4f0;--surface:#fff;--surface2:#f0ede6;--border:#e2ddd5;--border2:#c8c3ba;
  --text:#1a1916;--text2:#6b6760;--text3:#9e9b95;
  --green:#2d5a3d;--green-l:#e8f2eb;
  --purple:#4a3f7a;--purple-l:#eeedf8;
  --blue:#1a4fa0;--blue-l:#e8f0fb;
  --amber:#7a5c1e;--amber-l:#fdf4e0;
  --red:#a33030;--red-l:#fdeaea;
  --r:10px;--rlg:14px;
  --sh:0 1px 4px rgba(0,0,0,.07),0 4px 14px rgba(0,0,0,.05);
}
*{box-sizing:border-box;margin:0;padding:0;}
body{font-family:'Sora',sans-serif;background:var(--bg);color:var(--text);min-height:100vh;}

/* LAYOUT */
.shell{display:flex;min-height:100vh;}
.sidebar{width:230px;background:var(--text);color:#fff;display:flex;flex-direction:column;position:fixed;top:0;left:0;bottom:0;z-index:200;transition:transform .25s;}
.sidebar-logo{padding:1.5rem 1.25rem 1.1rem;border-bottom:1px solid rgba(255,255,255,.1);}
.logo-mark{font-family:'Lora',serif;font-size:21px;font-weight:500;line-height:1.2;}
.logo-tag{font-size:10.5px;color:rgba(255,255,255,.4);margin-top:3px;text-transform:uppercase;letter-spacing:.06em;}
.sidebar-nav{flex:1;padding:.75rem 0;overflow-y:auto;}
.ni{display:flex;align-items:center;gap:10px;padding:10px 1.25rem;font-size:13.5px;color:rgba(255,255,255,.6);cursor:pointer;border-left:3px solid transparent;transition:all .15s;user-select:none;}
.ni:hover{color:#fff;background:rgba(255,255,255,.06);}
.ni.active{color:#fff;border-left-color:#6dbe8c;background:rgba(255,255,255,.09);font-weight:500;}
.ni-ico{font-size:16px;width:22px;text-align:center;flex-shrink:0;}
.sidebar-footer{padding:.9rem 1.25rem;border-top:1px solid rgba(255,255,255,.1);font-size:11px;color:rgba(255,255,255,.3);}
.main{margin-left:230px;flex:1;padding:2rem 2.25rem;max-width:900px;}

/* HAMBURGER mobile */
.hamburger{display:none;position:fixed;top:12px;left:12px;z-index:300;background:var(--text);color:#fff;border:none;border-radius:8px;padding:8px 10px;font-size:18px;cursor:pointer;}
@media(max-width:700px){
  .sidebar{transform:translateX(-100%);}
  .sidebar.open{transform:translateX(0);}
  .main{margin-left:0;padding:1rem;}
  .hamburger{display:block;}
  .r3{grid-template-columns:1fr 1fr!important;}
  .stats-grid{grid-template-columns:repeat(2,1fr)!important;}
}

/* PAGE HEADER */
.ph{margin-bottom:1.75rem;}
.pt{font-family:'Lora',serif;font-size:26px;font-weight:500;}
.ps{font-size:14px;color:var(--text2);margin-top:4px;}

/* PANELS */
.panel{display:none;animation:fadein .2s ease;}
.panel.active{display:block;}
@keyframes fadein{from{opacity:0;transform:translateY(5px)}to{opacity:1;transform:translateY(0)}}

/* CARDS */
.card{background:var(--surface);border:1px solid var(--border);border-radius:var(--rlg);padding:1.25rem 1.5rem;margin-bottom:1.25rem;box-shadow:var(--sh);}
.card-title{font-size:15px;font-weight:600;margin-bottom:1rem;}

/* STATS */
.stats-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:1.75rem;}
.stat{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:1rem;text-align:center;box-shadow:var(--sh);}
.stat-n{font-size:30px;font-weight:600;color:var(--green);font-family:'Lora',serif;}
.stat-l{font-size:12px;color:var(--text2);margin-top:3px;}

/* FORMS */
.fg{margin-bottom:1rem;}
.fg label{font-size:12px;font-weight:500;color:var(--text2);display:block;margin-bottom:5px;text-transform:uppercase;letter-spacing:.04em;}
input[type=text],textarea,select{width:100%;padding:9px 12px;font-size:14px;font-family:'Sora',sans-serif;background:var(--surface);border:1px solid var(--border);border-radius:var(--r);color:var(--text);outline:none;transition:border .15s,box-shadow .15s;}
input[type=text]:focus,textarea:focus,select:focus{border-color:var(--green);box-shadow:0 0 0 3px rgba(45,90,61,.1);}
textarea{resize:vertical;min-height:80px;line-height:1.6;}
.r2{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
.r3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px;}

/* BUTTONS */
.btn{cursor:pointer;font-family:'Sora',sans-serif;font-size:13px;font-weight:500;padding:8px 16px;border-radius:var(--r);border:1px solid var(--border2);background:var(--surface);color:var(--text);transition:all .15s;}
.btn:hover{background:var(--surface2);}
.btn:active{transform:scale(.98);}
.btn-p{background:var(--green);color:#fff;border-color:var(--green);}
.btn-p:hover{background:#245033;border-color:#245033;}
.btn-d{color:var(--red);border-color:#f0c0c0;}
.btn-d:hover{background:var(--red-l);}
.btn-ai{background:var(--purple-l);color:var(--purple);border-color:#c0bae0;}
.btn-ai:hover{background:#dddaf5;}
.btn-sm{font-size:12px;padding:5px 10px;}
.btn-group{display:flex;gap:8px;flex-wrap:wrap;align-items:center;}

/* BADGES */
.badge{font-size:11px;padding:3px 9px;border-radius:20px;font-weight:500;display:inline-block;}
.bg{background:var(--green-l);color:var(--green);}
.ba{background:var(--amber-l);color:var(--amber);}
.bb{background:var(--blue-l);color:var(--blue);}
.bp{background:var(--purple-l);color:var(--purple);}
.bai{background:#f3e8ff;color:#6b21a8;}

/* HINT */
.hint{font-size:13px;color:var(--text2);padding:.65rem .9rem;background:var(--surface2);border-radius:var(--r);border-left:3px solid var(--green);margin-bottom:1rem;line-height:1.65;}
.hint-p{border-left-color:var(--purple);background:var(--purple-l);color:var(--purple);}
.hint-b{border-left-color:var(--blue);background:var(--blue-l);color:var(--blue);}
.hint-r{border-left-color:var(--red);background:var(--red-l);color:var(--red);}

/* QUESTION ITEMS */
.qi{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:.9rem 1rem;margin-bottom:8px;display:flex;align-items:flex-start;gap:10px;transition:border .15s;}
.qi:hover{border-color:var(--border2);}
.qw{flex:1;min-width:0;}
.qt{font-size:14px;line-height:1.6;word-break:break-word;}
.qm{font-size:12px;color:var(--text3);margin-top:5px;display:flex;gap:8px;flex-wrap:wrap;align-items:center;}
.qa{display:flex;gap:6px;align-items:center;flex-shrink:0;}

/* FILTER ROW */
.frow{display:flex;gap:8px;margin-bottom:1.25rem;flex-wrap:wrap;}
.frow input,.frow select{flex:1;min-width:110px;font-size:13px;}

/* DIVIDER */
.divider{height:1px;background:var(--border);margin:1.25rem 0;}
.no-r{text-align:center;padding:2.5rem;color:var(--text2);font-size:14px;}

/* ENEM ITEMS */
.eq{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:.9rem 1rem;margin-bottom:8px;cursor:pointer;transition:all .15s;}
.eq:hover{border-color:var(--purple);background:#faf9ff;}
.eq.added{border-color:var(--green);background:var(--green-l);}
.eq-text{font-size:13.5px;line-height:1.65;margin-bottom:6px;}
.eq-meta{font-size:12px;color:var(--text3);display:flex;gap:10px;flex-wrap:wrap;align-items:center;}
.pagination{display:flex;gap:8px;justify-content:center;align-items:center;margin-top:1rem;}
.page-info{font-size:13px;color:var(--text2);}

/* LOADING / SPINNER */
.loading-box{text-align:center;padding:3rem;color:var(--text2);font-size:14px;}
.spinner{display:inline-block;width:20px;height:20px;border:2px solid var(--border2);border-top-color:var(--green);border-radius:50%;animation:spin .7s linear infinite;vertical-align:middle;margin-right:8px;}
.spinner-sm{width:14px;height:14px;border-width:2px;border-top-color:var(--purple);}
@keyframes spin{to{transform:rotate(360deg)}}

/* STATUS BAR */
.status-bar{display:flex;align-items:center;gap:8px;padding:.5rem .9rem;border-radius:var(--r);font-size:13px;margin-bottom:1rem;}
.status-online{background:#e8f2eb;color:var(--green);border:1px solid #b8dfc5;}
.status-offline{background:var(--red-l);color:var(--red);border:1px solid #f0c0c0;}
.status-dot{width:8px;height:8px;border-radius:50%;background:currentColor;flex-shrink:0;}

/* PROVA PREVIEW */
.prova-wrap{background:var(--surface);border:1px solid var(--border);border-radius:var(--rlg);overflow:hidden;margin-top:1.25rem;box-shadow:var(--sh);}
.prova-head{background:var(--green);color:#fff;padding:1.25rem 1.5rem;}
.prova-head h2{font-family:'Lora',serif;font-size:20px;font-weight:500;}
.prova-head p{font-size:13px;opacity:.75;margin-top:4px;}
.prova-body{padding:1.5rem;}
.pq{margin-bottom:1.5rem;padding-bottom:1.5rem;border-bottom:1px dashed var(--border);}
.pq:last-child{border-bottom:none;margin-bottom:0;padding-bottom:0;}
.pq-num{font-size:12px;font-weight:600;color:var(--text2);margin-bottom:6px;display:flex;gap:8px;align-items:center;text-transform:uppercase;letter-spacing:.04em;}
.pq-text{font-size:14.5px;line-height:1.8;font-family:'Lora',serif;}
.pq-alt{font-size:14px;padding:5px 0;border-bottom:1px solid var(--border);}
.pq-line{height:30px;border-bottom:1px solid var(--border2);margin-bottom:6px;}
.gab-bar{background:var(--surface2);border-top:1px solid var(--border);padding:1.25rem 1.5rem;}
.gab-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(100px,1fr));gap:8px;margin-top:.75rem;}
.gab-item{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:8px 10px;}
.gab-q{font-size:11px;color:var(--text3);font-weight:500;margin-bottom:3px;}
.gab-r{font-size:13px;}
.prova-footer{display:flex;gap:8px;justify-content:flex-end;padding:1rem 1.5rem;border-top:1px solid var(--border);flex-wrap:wrap;}

/* EDITOR */
.editor-wrap{background:var(--surface);border:1px solid var(--border);border-radius:var(--rlg);overflow:hidden;box-shadow:var(--sh);}
.editor-toolbar{display:flex;gap:6px;padding:.75rem 1rem;background:var(--surface2);border-bottom:1px solid var(--border);flex-wrap:wrap;align-items:center;}
.editor-canvas{padding:2rem;background:#fff;min-height:500px;}
.ed-header{display:flex;gap:1.25rem;align-items:center;margin-bottom:2rem;padding-bottom:1.25rem;border-bottom:2px solid var(--text);}
.ed-logo{width:80px;height:80px;border:2px dashed var(--border2);border-radius:var(--r);display:flex;align-items:center;justify-content:center;cursor:pointer;overflow:hidden;flex-shrink:0;}
.ed-logo img{width:100%;height:100%;object-fit:contain;}
.ed-logo span{font-size:11px;color:var(--text3);text-align:center;padding:6px;line-height:1.4;}
.ed-fields{flex:1;}
.ef{border:none;outline:none;font-family:'Sora',sans-serif;background:transparent;color:var(--text);width:100%;display:block;margin-bottom:3px;}
.ef.title{font-family:'Lora',serif;font-size:20px;font-weight:500;}
.ef.sub{font-size:13px;color:var(--text2);}
.eq-block{border:1.5px solid transparent;border-radius:var(--r);padding:.9rem 1rem;margin-bottom:10px;position:relative;transition:border .15s;}
.eq-block:hover{border-color:var(--border2);}
.eq-block.sel{border-color:var(--green);background:var(--green-l);}
.eq-num{font-size:12px;font-weight:600;color:var(--text2);margin-bottom:6px;text-transform:uppercase;letter-spacing:.04em;display:flex;gap:8px;align-items:center;}
.eq-text-ed{font-size:14px;line-height:1.7;font-family:'Lora',serif;outline:none;min-height:20px;}
.eq-alt-ed{font-size:14px;padding:4px 0;border-bottom:1px solid var(--border);outline:none;}
.eq-line-ed{height:28px;border-bottom:1px solid var(--border2);margin-bottom:5px;}
.eq-img{max-width:100%;max-height:200px;border-radius:var(--r);border:1px solid var(--border);margin-top:8px;display:block;}
.block-actions{position:absolute;top:8px;right:8px;display:flex;gap:4px;opacity:0;transition:opacity .15s;}
.eq-block:hover .block-actions{opacity:1;}

/* AI PANEL */
.ai-box{background:linear-gradient(135deg,#f3e8ff,#ede9fe);border:1px solid #c4b5fd;border-radius:var(--rlg);padding:1.5rem;margin-bottom:1.25rem;}
.ai-title{font-size:16px;font-weight:600;color:#4c1d95;margin-bottom:.2rem;display:flex;align-items:center;gap:8px;}
.ai-sub{font-size:13px;color:#6d28d9;margin-bottom:1.25rem;}
.ai-result{background:var(--surface);border:1px solid var(--border);border-radius:var(--rlg);padding:1.25rem;margin-top:1rem;}
.ai-q{background:var(--surface2);border:1px solid var(--border);border-radius:var(--r);padding:.9rem 1rem;margin-bottom:8px;}
.ai-q-text{font-size:14px;line-height:1.6;margin-bottom:6px;font-family:'Lora',serif;}
.ai-q-meta{font-size:12px;color:var(--text3);display:flex;gap:8px;flex-wrap:wrap;align-items:center;}

/* PRINT */
@media print{
  .sidebar,.hamburger,.editor-toolbar,.prova-footer,.frow,.stats-grid,.btn,.block-actions,.ai-box{display:none!important;}
  .main{margin-left:0!important;padding:0!important;}
  .editor-canvas{padding:1.5cm!important;}
  .prova-body{padding:.5cm 1cm!important;}
}
</style>
</head>
<body>

<button class="hamburger" onclick="toggleSidebar()">☰</button>

<div class="shell">
<!-- SIDEBAR -->
<nav class="sidebar" id="sidebar">
  <div class="sidebar-logo">
    <div class="logo-mark">Gerador<br>de Provas</div>
    <div class="logo-tag">Para professores · Online</div>
  </div>
  <div class="sidebar-nav">
    <div class="ni active" onclick="goPanel('banco')"><span class="ni-ico">📚</span> Banco de questões</div>
    <div class="ni" onclick="goPanel('enem')"><span class="ni-ico">🎓</span> Banco do ENEM</div>
    <div class="ni" onclick="goPanel('ia')"><span class="ni-ico">✨</span> Gerar com IA</div>
    <div class="ni" onclick="goPanel('adicionar')"><span class="ni-ico">✏️</span> Adicionar questão</div>
    <div class="ni" onclick="goPanel('gerar')"><span class="ni-ico">📄</span> Gerar prova</div>
    <div class="ni" onclick="goPanel('editor')"><span class="ni-ico">🖊️</span> Editar prova</div>
  </div>
  <div class="sidebar-footer">Gerador de Provas v5.0</div>
</nav>

<!-- MAIN -->
<main class="main">

<!-- ════════════ BANCO ════════════ -->
<div class="panel active" id="panel-banco">
  <div class="ph"><div class="pt">Banco de questões</div><div class="ps">Todas as suas questões salvas.</div></div>
  <div class="stats-grid">
    <div class="stat"><div class="stat-n" id="s-tot">0</div><div class="stat-l">Total</div></div>
    <div class="stat"><div class="stat-n" id="s-mat">0</div><div class="stat-l">Matérias</div></div>
    <div class="stat"><div class="stat-n" id="s-gab">0</div><div class="stat-l">Com gabarito</div></div>
    <div class="stat"><div class="stat-n" id="s-enem">0</div><div class="stat-l">Do ENEM</div></div>
  </div>
  <div class="frow">
    <input type="text" id="b-search" placeholder="🔍  Buscar questão..." oninput="renderBanco()">
    <select id="b-mat" onchange="renderBanco()"><option value="">Todas as matérias</option></select>
    <select id="b-dif" onchange="renderBanco()"><option value="">Todas as dificuldades</option><option>Fácil</option><option>Médio</option><option>Difícil</option></select>
    <select id="b-sort" onchange="renderBanco()">
      <option value="rec">Mais recente</option>
      <option value="da">Fácil → Difícil</option>
      <option value="dd">Difícil → Fácil</option>
      <option value="mat">Matéria A-Z</option>
    </select>
  </div>
  <div id="banco-list"></div>
</div>

<!-- ════════════ ENEM ════════════ -->
<div class="panel" id="panel-enem">
  <div class="ph"><div class="pt">Banco do ENEM</div><div class="ps">2.700+ questões de 2009 a 2023 — API pública enem.dev.</div></div>
  <div id="enem-status"></div>
  <div class="frow">
    <select id="e-ano" onchange="buscarEnem(1)">
      <option value="">Todos os anos</option>
      <option>2023</option><option>2022</option><option>2021</option><option>2020</option>
      <option>2019</option><option>2018</option><option>2017</option><option>2016</option>
      <option>2015</option><option>2014</option><option>2013</option><option>2012</option>
      <option>2011</option><option>2010</option><option>2009</option>
    </select>
    <select id="e-area" onchange="buscarEnem(1)">
      <option value="">Todas as áreas</option>
      <option value="linguagens">Linguagens e Códigos</option>
      <option value="humanas">Ciências Humanas</option>
      <option value="natureza">Ciências da Natureza</option>
      <option value="matematica">Matemática</option>
    </select>
    <input type="text" id="e-busca" placeholder="🔍  Filtrar pelo texto..." oninput="filtrarEnem()">
  </div>
  <div id="enem-list"><div class="loading-box"><span class="spinner"></span>Carregando questões do ENEM...</div></div>
  <div class="pagination" id="e-pag" style="display:none;">
    <button class="btn btn-sm" onclick="buscarEnem(ePage-1)">← Anterior</button>
    <span class="page-info" id="e-pi"></span>
    <button class="btn btn-sm" onclick="buscarEnem(ePage+1)">Próxima →</button>
  </div>
</div>

<!-- ════════════ IA ════════════ -->
<div class="panel" id="panel-ia">
  <div class="ph"><div class="pt">Gerar questões com IA</div><div class="ps">A IA cria questões originais no estilo que você escolher.</div></div>
  <div class="ai-box">
    <div class="ai-title">✨ Gerador inteligente</div>
    <div class="ai-sub">Escolha estilo, tema e quantidade — a IA gera questões completas com gabarito.</div>
    <div class="r2">
      <div class="fg"><label style="color:#4c1d95;">Matéria / disciplina</label><input type="text" id="ai-mat" placeholder="Ex: História do Brasil, Filosofia..."></div>
      <div class="fg"><label style="color:#4c1d95;">Tema específico</label><input type="text" id="ai-tema" placeholder="Ex: Revolução Francesa, Globalização..."></div>
    </div>
    <div class="r3">
      <div class="fg"><label style="color:#4c1d95;">Estilo da prova</label>
        <select id="ai-estilo">
          <option value="enem">Estilo ENEM</option>
          <option value="fuvest">Estilo FUVEST / USP</option>
          <option value="unicamp">Estilo UNICAMP</option>
          <option value="concurso">Concurso público</option>
          <option value="fundamental">Ensino Fundamental</option>
          <option value="medio">Ensino Médio</option>
        </select>
      </div>
      <div class="fg"><label style="color:#4c1d95;">Tipo de questão</label>
        <select id="ai-tipo">
          <option value="multipla">Múltipla escolha</option>
          <option value="dissertativa">Dissertativa</option>
          <option value="vf">Verdadeiro ou Falso</option>
          <option value="mista">Mista (variado)</option>
        </select>
      </div>
      <div class="fg"><label style="color:#4c1d95;">Quantidade</label>
        <select id="ai-qtd"><option value="3">3 questões</option><option value="5" selected>5 questões</option><option value="8">8 questões</option><option value="10">10 questões</option></select>
      </div>
    </div>
    <div class="r2">
      <div class="fg"><label style="color:#4c1d95;">Dificuldade</label>
        <select id="ai-dif"><option value="Fácil">Fácil</option><option value="Médio" selected>Médio</option><option value="Difícil">Difícil</option><option value="mista">Mista</option></select>
      </div>
      <div class="fg"><label style="color:#4c1d95;">Instruções extras (opcional)</label><input type="text" id="ai-extra" placeholder="Ex: foque no período colonial, linguagem simples..."></div>
    </div>
    <button class="btn btn-ai" id="ai-btn" onclick="gerarIA()">✨ Gerar questões com IA</button>
  </div>
  <div id="ai-out"></div>
</div>

<!-- ════════════ ADICIONAR ════════════ -->
<div class="panel" id="panel-adicionar">
  <div class="ph"><div class="pt">Adicionar questão</div><div class="ps">Manualmente ou colando texto em bloco.</div></div>
  <div class="card">
    <div class="card-title">Digitar manualmente</div>
    <div class="fg"><label>Enunciado *</label><textarea id="q-tex" placeholder="Digite o enunciado da questão..."></textarea></div>
    <div class="r2">
      <div class="fg"><label>Matéria</label><input type="text" id="q-mat" placeholder="Ex: História, Filosofia..."></div>
      <div class="fg"><label>Dificuldade</label><select id="q-dif"><option>Fácil</option><option selected>Médio</option><option>Difícil</option></select></div>
    </div>
    <div class="fg"><label>Tipo</label>
      <select id="q-tipo" onchange="toggleAlt()">
        <option value="dissertativa">Dissertativa</option>
        <option value="multipla">Múltipla escolha</option>
        <option value="vf">Verdadeiro ou Falso</option>
      </select>
    </div>
    <div id="alt-area" style="display:none;">
      <div class="fg"><label>Alternativas (uma por linha)</label><textarea id="q-alts" placeholder="A) Opção 1&#10;B) Opção 2&#10;C) Opção 3&#10;D) Opção 4"></textarea></div>
      <div class="fg"><label>Gabarito (letra correta)</label><input type="text" id="q-gm" placeholder="Ex: A"></div>
    </div>
    <div id="vf-area" style="display:none;"><div class="fg"><label>Gabarito</label><select id="q-gvf"><option>Verdadeiro</option><option>Falso</option></select></div></div>
    <div id="dis-area"><div class="fg"><label>Gabarito / resposta esperada (opcional)</label><textarea id="q-gd" style="min-height:55px;" placeholder="Pontos principais da resposta..."></textarea></div></div>
    <button class="btn btn-p" onclick="addQ()">+ Adicionar questão</button>
  </div>
  <div class="divider"></div>
  <div class="card">
    <div class="card-title">Colar texto com várias questões</div>
    <div class="hint">Separe as questões por linha em branco ou numeração (1. 2. 3.). O app detecta automaticamente.</div>
    <div class="fg"><textarea id="paste-tx" placeholder="1. Qual foi a causa da Revolução Francesa?&#10;&#10;2. O que foi o Iluminismo?&#10;&#10;3. Cite as regiões do Brasil." style="min-height:110px;"></textarea></div>
    <div class="r2">
      <div class="fg"><label>Matéria para todas</label><input type="text" id="paste-mat" placeholder="Ex: História"></div>
      <div class="fg"><label>Dificuldade para todas</label><select id="paste-dif"><option>Fácil</option><option selected>Médio</option><option>Difícil</option></select></div>
    </div>
    <button class="btn btn-p" onclick="parseColar()">Importar questões do texto</button>
    <div id="paste-fb" style="margin-top:8px;font-size:13px;color:var(--green);"></div>
  </div>
</div>

<!-- ════════════ GERAR ════════════ -->
<div class="panel" id="panel-gerar">
  <div class="ph"><div class="pt">Gerar prova</div><div class="ps">Configure e gere sua prova com questões do banco.</div></div>
  <div class="card">
    <div class="card-title">Configurações da prova</div>
    <div class="fg"><label>Título da prova</label><input type="text" id="p-tit" placeholder="Ex: Avaliação Bimestral — 9º Ano"></div>
    <div class="r2">
      <div class="fg"><label>Escola / turma</label><input type="text" id="p-esc" placeholder="Ex: Turma A — 2026"></div>
      <div class="fg"><label>Data</label><input type="text" id="p-dat" placeholder="Ex: 15/04/2026"></div>
    </div>
    <div class="r3">
      <div class="fg"><label>Nº de questões</label><input type="text" id="p-nq" value="5"></div>
      <div class="fg"><label>Filtrar matéria</label><select id="p-mat"><option value="">Todas</option></select></div>
      <div class="fg"><label>Filtrar dificuldade</label><select id="p-dif"><option value="">Todas</option><option>Fácil</option><option>Médio</option><option>Difícil</option></select></div>
    </div>
    <div class="fg"><label>Ordenar questões por</label>
      <select id="p-ord">
        <option value="aleatorio">Aleatório</option>
        <option value="da">Crescente: Fácil → Difícil</option>
        <option value="dd">Decrescente: Difícil → Fácil</option>
        <option value="mat">Matéria A-Z</option>
      </select>
    </div>
    <div style="display:flex;align-items:center;gap:8px;margin-bottom:1rem;">
      <input type="checkbox" id="p-gab" checked style="width:auto;cursor:pointer;">
      <label for="p-gab" style="font-size:13px;color:var(--text2);cursor:pointer;text-transform:none;letter-spacing:0;">Incluir gabarito ao final da prova</label>
    </div>
    <div class="btn-group">
      <button class="btn btn-p" onclick="gerarProva(false)">Gerar prova</button>
      <button class="btn" onclick="gerarProva(true)">Gerar e abrir no editor →</button>
    </div>
  </div>
  <div id="prova-out"></div>
</div>

<!-- ════════════ EDITOR ════════════ -->
<div class="panel" id="panel-editor">
  <div class="ph"><div class="pt">Editor de prova</div><div class="ps">Edite textos, adicione logo e imagens, reorganize questões.</div></div>
  <div class="hint">Clique em qualquer texto para editar diretamente. Use ↑↓ para reordenar questões.</div>
  <div id="ed-container"><div class="no-r">Gere uma prova e clique em "Gerar e abrir no editor →"</div></div>
</div>

</main>
</div>

<!-- FILE INPUTS -->
<input type="file" id="logo-inp" accept="image/*" style="display:none;" onchange="processLogo(this)">
<input type="file" id="img-inp"  accept="image/*" style="display:none;" onchange="processImgQ(this)">

<script>
// ════════════ STATE ════════════
let questions = [];
let provaAtual = null;
let logoUrl    = null;
let qImgs      = {};
let uploadIdx  = -1;
let ePage      = 1;
let eTotal     = 0;
let eQs        = [];
const DO = { Fácil:0, Médio:1, Difícil:2 };
const ENEM_API = 'https://enem.dev/v1';
const AI_MODEL = 'claude-sonnet-4-20250514';

// ════════════ PERSIST ════════════
function save() { try { localStorage.setItem('gp5', JSON.stringify(questions)); } catch(e) {} }
function load() { try { const d = localStorage.getItem('gp5'); if (d) questions = JSON.parse(d); } catch(e) {} }

load();
if (!questions.length) {
  questions = [
    { id:1, texto:"Qual foi a principal causa econômica da Revolução Francesa?", materia:"História", dificuldade:"Médio", tipo:"dissertativa", alts:[], gabarito:"Crise financeira do Estado e má distribuição de renda entre as classes sociais.", fonte:"manual" },
    { id:2, texto:"O Iluminismo foi um movimento intelectual que valorizou a razão e a ciência como base do conhecimento. ( )", materia:"História", dificuldade:"Fácil", tipo:"vf", alts:[], gabarito:"Verdadeiro", fonte:"manual" },
    { id:3, texto:"Quais são as 5 regiões geográficas do Brasil?", materia:"Geografia", dificuldade:"Fácil", tipo:"multipla", alts:["A) Norte, Nordeste, Centro-Oeste, Sudeste, Sul","B) Norte, Sul, Leste, Oeste, Centro","C) Amazônia, Sertão, Cerrado, Mata Atlântica, Pampa","D) Nenhuma das anteriores"], gabarito:"A", fonte:"manual" },
    { id:4, texto:"Explique o conceito de globalização e seus principais impactos culturais.", materia:"Geografia", dificuldade:"Difícil", tipo:"dissertativa", alts:[], gabarito:"A globalização é a integração econômica, cultural e política entre países.", fonte:"manual" },
    { id:5, texto:"O Brasil foi o último país das Américas a abolir oficialmente a escravidão. ( )", materia:"História", dificuldade:"Médio", tipo:"vf", alts:[], gabarito:"Verdadeiro", fonte:"manual" },
  ];
  save();
}

// ════════════ SIDEBAR ════════════
function toggleSidebar() {
  document.getElementById('sidebar').classList.toggle('open');
}
document.addEventListener('click', e => {
  const sb = document.getElementById('sidebar');
  if (sb.classList.contains('open') && !sb.contains(e.target) && !e.target.closest('.hamburger')) {
    sb.classList.remove('open');
  }
});

// ════════════ NAVIGATION ════════════
const PANELS = ['banco','enem','ia','adicionar','gerar','editor'];
function goPanel(p) {
  PANELS.forEach(n => document.getElementById('panel-'+n).classList.toggle('active', n===p));
  document.querySelectorAll('.ni').forEach((el,i) => el.classList.toggle('active', PANELS[i]===p));
  document.getElementById('sidebar').classList.remove('open');
  if (p==='banco') renderBanco();
  if (p==='gerar') updateSelects();
  if (p==='enem')  { renderEnemStatus(); buscarEnem(ePage); }
}

// ════════════ HELPERS ════════════
function getMats() { return [...new Set(questions.map(q=>q.materia).filter(Boolean))].sort(); }
function updateSelects() {
  const mats = getMats();
  ['b-mat','p-mat'].forEach(id => {
    const s = document.getElementById(id); if (!s) return;
    const prev = s.value;
    s.innerHTML = '<option value="">' + (id==='b-mat'?'Todas as matérias':'Todas') + '</option>';
    mats.forEach(m => s.innerHTML += `<option${m===prev?' selected':''}>${m}</option>`);
  });
}
function sortQs(qs, m) {
  if (m==='da')  return [...qs].sort((a,b)=>DO[a.dificuldade]-DO[b.dificuldade]);
  if (m==='dd')  return [...qs].sort((a,b)=>DO[b.dificuldade]-DO[a.dificuldade]);
  if (m==='mat') return [...qs].sort((a,b)=>(a.materia||'').localeCompare(b.materia||''));
  if (m==='rec') return [...qs].reverse();
  return [...qs].sort(()=>Math.random()-.5);
}
function bc(d) { return d==='Fácil'?'bg':d==='Difícil'?'ba':'bb'; }

// ════════════ BANCO ════════════
function renderBanco() {
  updateSelects();
  const s  = (document.getElementById('b-search')?.value||'').toLowerCase();
  const m  = document.getElementById('b-mat')?.value||'';
  const d  = document.getElementById('b-dif')?.value||'';
  const so = document.getElementById('b-sort')?.value||'rec';
  let qs = questions.filter(q => {
    if (s && !q.texto.toLowerCase().includes(s)) return false;
    if (m && q.materia !== m) return false;
    if (d && q.dificuldade !== d) return false;
    return true;
  });
  qs = sortQs(qs, so);
  document.getElementById('s-tot').textContent  = questions.length;
  document.getElementById('s-mat').textContent  = getMats().length;
  document.getElementById('s-gab').textContent  = questions.filter(q=>q.gabarito&&q.gabarito.trim()).length;
  document.getElementById('s-enem').textContent = questions.filter(q=>q.fonte==='enem').length;
  const list = document.getElementById('banco-list');
  if (!qs.length) { list.innerHTML='<div class="no-r">Nenhuma questão encontrada.</div>'; return; }
  list.innerHTML = qs.map(q => {
    const tl  = q.tipo==='multipla'?'Múltipla':q.tipo==='vf'?'V/F':'Dissertativa';
    const txt = q.texto.length>130 ? q.texto.substring(0,130)+'…' : q.texto;
    const hg  = q.gabarito && q.gabarito.trim();
    return `<div class="qi">
      <div class="qw">
        <div class="qt">${txt}</div>
        <div class="qm">
          <span>${q.materia||'Sem matéria'}</span>
          <span class="badge ${bc(q.dificuldade)}">${q.dificuldade}</span>
          <span>${tl}</span>
          ${hg ? '<span style="color:var(--green)">✓ Gabarito</span>' : ''}
          ${q.fonte==='enem' ? `<span class="badge bp">ENEM ${q.ano||''}</span>` : ''}
          ${q.fonte==='ia'   ? '<span class="badge bai">✨ IA</span>' : ''}
        </div>
      </div>
      <div class="qa">
        <button class="btn btn-sm" onclick="editGab(${q.id})">Gabarito</button>
        <button class="btn btn-sm btn-d" onclick="remQ(${q.id})">Remover</button>
      </div>
    </div>`;
  }).join('');
}
function editGab(id) {
  const q = questions.find(x=>x.id===id); if (!q) return;
  const v = prompt(`Gabarito:\n"${q.texto.substring(0,80)}..."`, q.gabarito||'');
  if (v!==null) { q.gabarito=v; save(); renderBanco(); }
}
function remQ(id) {
  if (confirm('Remover esta questão?')) { questions = questions.filter(x=>x.id!==id); save(); renderBanco(); }
}

// ════════════ ADD MANUAL ════════════
function toggleAlt() {
  const t = document.getElementById('q-tipo').value;
  document.getElementById('alt-area').style.display  = t==='multipla'?'block':'none';
  document.getElementById('vf-area').style.display   = t==='vf'?'block':'none';
  document.getElementById('dis-area').style.display  = t==='dissertativa'?'block':'none';
}
function addQ() {
  const tex = document.getElementById('q-tex').value.trim();
  if (!tex) { alert('Digite o enunciado.'); return; }
  const tipo = document.getElementById('q-tipo').value;
  const alts = tipo==='multipla' ? (document.getElementById('q-alts').value||'').split('\n').map(l=>l.trim()).filter(Boolean) : [];
  const gab  = tipo==='multipla' ? document.getElementById('q-gm').value.trim()
             : tipo==='vf'       ? document.getElementById('q-gvf').value
                                 : document.getElementById('q-gd').value.trim();
  questions.push({ id:Date.now(), texto:tex, materia:document.getElementById('q-mat').value.trim(), dificuldade:document.getElementById('q-dif').value, tipo, alts, gabarito:gab, fonte:'manual' });
  save();
  ['q-tex','q-mat','q-alts','q-gm','q-gd'].forEach(id=>{ const el=document.getElementById(id); if(el) el.value=''; });
  goPanel('banco');
}
function parseColar() {
  const raw = document.getElementById('paste-tx').value.trim();
  const mat = document.getElementById('paste-mat').value.trim();
  const dif = document.getElementById('paste-dif').value;
  if (!raw) { document.getElementById('paste-fb').textContent='Cole algum texto primeiro.'; return; }
  const blocos = raw.split(/\n\s*\n+/).map(b=>b.replace(/^\d+[\.\)]\s*/,'').trim()).filter(b=>b.length>8);
  blocos.forEach(texto => questions.push({ id:Date.now()+Math.random(), texto, materia:mat, dificuldade:dif, tipo:'dissertativa', alts:[], gabarito:'', fonte:'manual' }));
  save();
  document.getElementById('paste-fb').textContent = blocos.length ? `✓ ${blocos.length} questão(ões) importada(s)!` : 'Nenhuma questão reconhecida.';
  if (blocos.length) { document.getElementById('paste-tx').value=''; setTimeout(()=>goPanel('banco'), 900); }
}

// ════════════ ENEM API ════════════
function renderEnemStatus() {
  const box = document.getElementById('enem-status');
  box.innerHTML = `<div class="status-bar status-online"><span class="status-dot"></span>Conectado à API enem.dev · Carregando questões automaticamente...</div>`;
}

async function buscarEnem(page=1) {
  if (page < 1) return;
  ePage = page;
  const ano  = document.getElementById('e-ano')?.value  || '';
  const area = document.getElementById('e-area')?.value || '';
  const list = document.getElementById('enem-list');
  const pag  = document.getElementById('e-pag');
  list.innerHTML = '<div class="loading-box"><span class="spinner"></span>Buscando no banco do ENEM...</div>';
  pag.style.display = 'none';

  try {
    let url = `${ENEM_API}/questoes?limit=12&page=${ePage}`;
    if (ano)  url += `&year=${ano}`;
    if (area) url += `&discipline=${area}`;

    const resp = await fetch(url);
    if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
    const data = await resp.json();

    eQs    = data.questions || data.data || (Array.isArray(data) ? data : []);
    eTotal = data.total || data.count || eQs.length;

    document.getElementById('enem-status').innerHTML =
      `<div class="status-bar status-online"><span class="status-dot"></span>
       Conectado · ${eTotal.toLocaleString('pt-BR')} questões disponíveis · API enem.dev</div>`;

    renderEnemList();
  } catch(e) {
    document.getElementById('enem-status').innerHTML =
      `<div class="status-bar status-offline"><span class="status-dot"></span>
       Sem conexão com a API do ENEM (enem.dev). Verifique sua internet e tente novamente.</div>`;
    list.innerHTML = `<div class="no-r">
      <div style="font-size:2rem;margin-bottom:8px;">📡</div>
      Não foi possível conectar à API do ENEM.<br>
      <small style="color:var(--text3);">Verifique sua conexão com a internet.</small><br><br>
      <button class="btn btn-p" onclick="buscarEnem(1)">Tentar novamente</button>
    </div>`;
  }
}

function filtrarEnem() { renderEnemList(); }

function renderEnemList() {
  const busca = (document.getElementById('e-busca')?.value||'').toLowerCase();
  let qs = eQs;
  if (busca) qs = qs.filter(q => (q.title||q.description||q.alternativesIntroduction||'').toLowerCase().includes(busca));

  const list = document.getElementById('enem-list');
  const pag  = document.getElementById('e-pag');

  if (!qs.length) {
    list.innerHTML = '<div class="no-r">Nenhuma questão encontrada com esses filtros.</div>';
    pag.style.display = 'none';
    return;
  }

  const adicionadas = new Set(questions.filter(q=>q.fonte==='enem').map(q=>q.enemId));

  list.innerHTML = qs.map((q, i) => {
    const texto = q.title || q.description || q.alternativesIntroduction || '(Sem enunciado)';
    const id    = String(q.id || q._id || i);
    const added = adicionadas.has(id);
    const ano   = q.year || q.exam?.year || '';
    const disc  = q.discipline || '';
    const nAlts = (q.alternatives||[]).length;
    return `<div class="eq${added?' added':''}" onclick="addEnem(${i})">
      <div class="eq-text">${texto.length>250 ? texto.substring(0,250)+'…' : texto}</div>
      <div class="eq-meta">
        ${ano  ? `<span class="badge bb">ENEM ${ano}</span>` : ''}
        ${disc ? `<span>${disc}</span>` : ''}
        ${nAlts ? `<span>${nAlts} alternativas</span>` : ''}
        <span style="margin-left:auto;color:${added?'var(--green)':'var(--purple)'}">
          ${added ? '✓ Já adicionada' : '+ Clique para adicionar'}
        </span>
      </div>
    </div>`;
  }).join('');

  const totalPages = Math.max(1, Math.ceil(eTotal/12));
  if (totalPages > 1) {
    pag.style.display = 'flex';
    document.getElementById('e-pi').textContent = `Página ${ePage} de ${totalPages}`;
    pag.querySelector('button:first-child').disabled = (ePage <= 1);
    pag.querySelector('button:last-child').disabled  = (ePage >= totalPages);
  } else {
    pag.style.display = 'none';
  }
}

function addEnem(i) {
  const q   = eQs[i]; if (!q) return;
  const id  = String(q.id || q._id || i);
  const txt = q.title || q.description || q.alternativesIntroduction || 'Questão ENEM';
  const alts= (q.alternatives||[]).map((a,ai) => `${String.fromCharCode(65+ai)}) ${a.text||a.description||String(a)}`);
  const gAlt= q.alternatives?.find(a=>a.isCorrect||a.correct);
  const gIdx= gAlt ? q.alternatives.indexOf(gAlt) : -1;
  const gab = gIdx >= 0 ? String.fromCharCode(65+gIdx) : '';
  const ano = q.year || q.exam?.year || '';
  const disc= q.discipline || 'ENEM';
  questions.push({ id:Date.now(), texto:txt, materia:disc, dificuldade:'Médio', tipo:alts.length?'multipla':'dissertativa', alts, gabarito:gab, fonte:'enem', enemId:id, ano });
  save();
  renderEnemList();
}

// ════════════ IA ════════════
async function gerarIA() {
  const mat   = document.getElementById('ai-mat').value.trim();
  const tema  = document.getElementById('ai-tema').value.trim();
  const estilo= document.getElementById('ai-estilo').value;
  const tipo  = document.getElementById('ai-tipo').value;
  const qtd   = document.getElementById('ai-qtd').value;
  const dif   = document.getElementById('ai-dif').value;
  const extra = document.getElementById('ai-extra').value.trim();
  if (!mat || !tema) { alert('Preencha a matéria e o tema.'); return; }

  const btn = document.getElementById('ai-btn');
  btn.innerHTML = '<span class="spinner spinner-sm"></span> Gerando...';
  btn.disabled = true;
  document.getElementById('ai-out').innerHTML = '';

  const estiloLabel = {
    enem:'ENEM (contextualizado, interdisciplinar, uso de textos de apoio)',
    fuvest:'FUVEST/USP (direto, analítico, de alta exigência)',
    unicamp:'UNICAMP (interpretativo, crítico, discursivo)',
    concurso:'Concurso público (objetivo, formal, baseado em legislação e conhecimentos gerais)',
    fundamental:'Ensino Fundamental (linguagem acessível, conteúdo básico)',
    medio:'Ensino Médio (aprofundado, conteúdo de vestibular)'
  }[estilo] || estilo;

  const tipoLabel = {
    multipla:'múltipla escolha com exatamente 4 alternativas (A, B, C, D)',
    dissertativa:'dissertativa com resposta esperada detalhada',
    vf:'verdadeiro ou falso com justificativa no gabarito',
    mista:'variado — misture os tipos entre as questões'
  }[tipo] || tipo;

  const difLabel = dif==='mista' ? 'variada (distribua entre fácil, médio e difícil)' : dif;

  const prompt = `Você é um professor especialista em ${mat}. Crie exatamente ${qtd} questões sobre "${tema}" no estilo ${estiloLabel}. Tipo: ${tipoLabel}. Dificuldade: ${difLabel}.${extra ? ' Instruções: '+extra : ''}

RETORNE APENAS JSON VÁLIDO, sem markdown, sem texto fora do JSON:
{"questoes":[{"texto":"enunciado","tipo":"multipla|dissertativa|vf","alternativas":["A) ...","B) ...","C) ...","D) ..."],"gabarito":"letra ou resposta","dificuldade":"Fácil|Médio|Difícil"}]}
dissertativa e vf: alternativas=[].`;

  try {
    const resp = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ model: AI_MODEL, max_tokens: 2000, messages: [{ role:'user', content:prompt }] })
    });
    const data = await resp.json();
    const txt  = (data.content||[]).map(x=>x.text||'').join('');
    const json = txt.replace(/```json|```/g,'').trim();
    const parsed = JSON.parse(json);
    const qs = parsed.questoes || [];
    if (!qs.length) throw new Error('Nenhuma questão retornada.');
    renderIAResult(qs, mat, dif);
  } catch(e) {
    document.getElementById('ai-out').innerHTML =
      `<div style="margin-top:1rem;padding:1rem;background:var(--red-l);border-radius:var(--r);color:var(--red);font-size:14px;">
        Erro ao gerar questões. Verifique sua conexão e tente novamente.<br><small>${e.message}</small>
      </div>`;
  }
  btn.innerHTML = '✨ Gerar questões com IA';
  btn.disabled = false;
}

function renderIAResult(qs, mat, difGlobal) {
  const out = document.getElementById('ai-out');
  let html = `<div class="ai-result">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1rem;">
      <div style="font-size:15px;font-weight:600;">${qs.length} questão(ões) geradas pela IA ✨</div>
      <button class="btn btn-p btn-sm" onclick="addAllIA()">+ Adicionar todas</button>
    </div>`;
  qs.forEach((q,i) => {
    const dif = q.dificuldade || difGlobal || 'Médio';
    const tl  = q.tipo==='multipla'?'Múltipla':q.tipo==='vf'?'V/F':'Dissertativa';
    html += `<div class="ai-q" id="aiq-${i}">
      <div class="ai-q-text">${q.texto}</div>
      ${q.alternativas?.length ? '<div style="margin-top:6px;">'+q.alternativas.map(a=>`<div style="font-size:13px;padding:3px 0;">${a}</div>`).join('')+'</div>' : ''}
      ${q.tipo==='vf' ? '<div style="font-size:13px;margin-top:6px;color:var(--text2);">( ) Verdadeiro &nbsp; ( ) Falso</div>' : ''}
      <div class="ai-q-meta">
        <span class="badge ${bc(dif)}">${dif}</span>
        <span class="badge bai">✨ IA</span>
        <span>${tl}</span>
        ${q.gabarito ? `<span style="color:var(--green)">Gabarito: ${q.gabarito.length>50?q.gabarito.substring(0,50)+'...':q.gabarito}</span>` : ''}
        <button class="btn btn-sm btn-p" style="margin-left:auto;" onclick="addOneIA(${i})">+ Adicionar</button>
      </div>
    </div>`;
  });
  html += '</div>';
  out.innerHTML = html;
  out._qs  = qs;
  out._mat = mat;
}
function addOneIA(i) {
  const out = document.getElementById('ai-out');
  const q   = out._qs[i];
  questions.push({ id:Date.now()+Math.random(), texto:q.texto, materia:out._mat, dificuldade:q.dificuldade||'Médio', tipo:q.tipo||'dissertativa', alts:q.alternativas||[], gabarito:q.gabarito||'', fonte:'ia' });
  save();
  const el = document.getElementById(`aiq-${i}`);
  if (el) { el.style.opacity='.45'; el.querySelector('button[onclick^="addOneIA"]').textContent='✓ Adicionada'; }
}
function addAllIA() {
  const out = document.getElementById('ai-out');
  const qs  = out._qs||[];
  qs.forEach(q => questions.push({ id:Date.now()+Math.random(), texto:q.texto, materia:out._mat, dificuldade:q.dificuldade||'Médio', tipo:q.tipo||'dissertativa', alts:q.alternativas||[], gabarito:q.gabarito||'', fonte:'ia' }));
  save();
  out.innerHTML = `<div style="margin-top:1rem;padding:1rem;background:var(--green-l);border-radius:var(--r);color:var(--green);font-size:14px;">✓ ${qs.length} questão(ões) adicionadas ao banco!</div>`;
  setTimeout(() => goPanel('banco'), 1200);
}

// ════════════ GERAR PROVA ════════════
function gerarProva(abrirEd=false) {
  const n   = parseInt(document.getElementById('p-nq').value)||5;
  const mat = document.getElementById('p-mat').value;
  const dif = document.getElementById('p-dif').value;
  const tit = document.getElementById('p-tit').value || 'Avaliação';
  const esc = document.getElementById('p-esc').value;
  const dat = document.getElementById('p-dat').value;
  const ord = document.getElementById('p-ord').value;
  const gab = document.getElementById('p-gab').checked;

  let pool = questions.filter(q => (!mat||q.materia===mat) && (!dif||q.dificuldade===dif));
  if (!pool.length) { document.getElementById('prova-out').innerHTML='<div class="no-r" style="margin-top:1rem;">Nenhuma questão com esses filtros.</div>'; return; }

  let qs = [...pool].sort(()=>Math.random()-.5).slice(0, Math.min(n, pool.length));
  qs = sortQs(qs, ord);
  provaAtual = { qs, tit, esc, dat, gab };

  if (abrirEd) { montarEditor(); goPanel('editor'); return; }
  renderPreview();
}
function renderPreview() {
  const { qs, tit, esc, dat, gab } = provaAtual;
  const meta = [esc,dat].filter(Boolean).join(' · ');
  let html = `<div class="prova-wrap">
    <div class="prova-head"><h2>${tit}</h2>${meta?`<p>${meta}</p>`:''}<p>${qs.length} questão(ões)</p></div>
    <div class="prova-body">`;
  qs.forEach((q,i) => {
    const tl = q.tipo==='multipla'?'Múltipla':q.tipo==='vf'?'V/F':'Dissertativa';
    html += `<div class="pq">
      <div class="pq-num"><span>Questão ${i+1}</span><span class="badge ${bc(q.dificuldade)}" style="font-size:10px;">${q.dificuldade}</span><span>${q.materia||''} · ${tl}</span></div>
      <div class="pq-text">${q.texto}</div>`;
    if (q.tipo==='multipla'&&q.alts.length) html += '<div style="margin-top:8px;">'+q.alts.map(a=>`<div class="pq-alt">${a}</div>`).join('')+'</div>';
    else if (q.tipo==='vf') html += `<div style="font-size:14px;margin-top:8px;color:var(--text2);">( ) Verdadeiro &nbsp;&nbsp; ( ) Falso</div>`;
    else html += '<div style="margin-top:8px;">'+'<div class="pq-line"></div>'.repeat(3)+'</div>';
    html += '</div>';
  });
  html += '</div>';
  if (gab) html += `<div class="gab-bar"><div style="font-size:12px;font-weight:600;text-transform:uppercase;letter-spacing:.05em;color:var(--text2);margin-bottom:.75rem;">Gabarito</div><div class="gab-grid">${qs.map((q,i)=>`<div class="gab-item"><div class="gab-q">Q${i+1}</div><div class="gab-r">${q.gabarito||'—'}</div></div>`).join('')}</div></div>`;
  html += `<div class="prova-footer">
    <button class="btn" onclick="gerarProva(false)">Regerar</button>
    <button class="btn" onclick="montarEditor();goPanel('editor')">Abrir no editor →</button>
    <button class="btn btn-p" onclick="window.print()">Imprimir 🖨️</button>
  </div></div>`;
  document.getElementById('prova-out').innerHTML = html;
}

// ════════════ EDITOR ════════════
const COR_HEADERS = ['#ffffff','#e8f2eb','#e8f0fb','#fdf4e0','#eeedf8','#fdeaea','#f0ede6'];
let corIdx = 0;

function montarEditor() {
  if (!provaAtual) return;
  const { qs, tit, esc, dat, gab } = provaAtual;
  const cont = document.getElementById('ed-container');

  const blocos = qs.map((q,i) => {
    const tl = q.tipo==='multipla'?'Múltipla escolha':q.tipo==='vf'?'V ou F':'Dissertativa';
    let corpo = '';
    if (q.tipo==='multipla'&&q.alts.length)
      corpo = `<div style="margin-top:8px;">${q.alts.map(a=>`<div class="eq-alt-ed" contenteditable="true">${a}</div>`).join('')}</div>`;
    else if (q.tipo==='vf')
      corpo = `<div style="font-size:14px;margin-top:8px;color:var(--text2);">( ) Verdadeiro &nbsp;&nbsp; ( ) Falso</div>`;
    else
      corpo = `<div id="lines-${i}" style="margin-top:8px;">${'<div class="eq-line-ed"></div>'.repeat(3)}</div>`;
    const imgH = qImgs[i]
      ? `<img src="${qImgs[i]}" class="eq-img">`
      : `<button class="btn btn-sm" style="margin-top:8px;" onclick="uploadImgQ(${i})">+ Adicionar imagem</button>`;
    return `<div class="eq-block" id="qb-${i}" onclick="selB(${i})">
      <div class="block-actions">
        <button class="btn btn-sm" onclick="mvB(${i},-1);event.stopPropagation()">↑</button>
        <button class="btn btn-sm" onclick="mvB(${i},1);event.stopPropagation()">↓</button>
        <button class="btn btn-sm btn-d" onclick="rmB(${i});event.stopPropagation()">✕</button>
      </div>
      <div class="eq-num"><span>Questão ${i+1}</span><span class="badge ${bc(q.dificuldade)}" style="font-size:10px;">${q.dificuldade}</span><span>${q.materia||''} · ${tl}</span></div>
      <div class="eq-text-ed" contenteditable="true">${q.texto}</div>
      ${corpo}
      ${imgH}
    </div>`;
  }).join('');

  const gabH = gab ? `<div class="gab-bar">
    <div style="font-size:12px;font-weight:600;text-transform:uppercase;letter-spacing:.05em;color:var(--text2);margin-bottom:.75rem;">Gabarito</div>
    <div class="gab-grid">${qs.map((q,i)=>`<div class="gab-item"><div class="gab-q">Q${i+1}</div><div class="gab-r" contenteditable="true">${q.gabarito||'—'}</div></div>`).join('')}</div>
  </div>` : '';

  cont.innerHTML = `<div class="editor-wrap">
    <div class="editor-toolbar">
      <button class="btn" onclick="document.getElementById('logo-inp').click()">+ Logo da escola</button>
      <button class="btn" onclick="trocarCor()">🎨 Cor do cabeçalho</button>
      <button class="btn" onclick="addLinha()">+ Linha de resposta</button>
      <button class="btn" onclick="addQEd()">+ Questão</button>
      <span style="flex:1;"></span>
      <button class="btn btn-p" onclick="window.print()">Imprimir 🖨️</button>
    </div>
    <div class="editor-canvas" id="ed-canvas">
      <div class="ed-header" id="ed-header">
        <div class="ed-logo" id="ed-logo" onclick="document.getElementById('logo-inp').click()">
          ${logoUrl ? `<img src="${logoUrl}" alt="Logo">` : '<span>Clique para adicionar logo da escola</span>'}
        </div>
        <div class="ed-fields">
          <input class="ef title" type="text" value="${tit}" placeholder="Título da prova">
          <input class="ef sub" type="text" value="${esc||''}" placeholder="Escola / turma">
          <input class="ef sub" type="text" value="${dat||''}" placeholder="Data">
          <input class="ef sub" type="text" value="Nome do aluno: _________________________" placeholder="Campo para nome">
        </div>
      </div>
      ${blocos}
    </div>
    ${gabH}
  </div>`;
}

function selB(i) { document.querySelectorAll('.eq-block').forEach(b=>b.classList.remove('sel')); document.getElementById('qb-'+i)?.classList.add('sel'); }
function mvB(i,d) { if(!provaAtual)return; const qs=provaAtual.qs,ni=i+d; if(ni<0||ni>=qs.length)return; [qs[i],qs[ni]]=[qs[ni],qs[i]]; montarEditor(); }
function rmB(i) { if(!provaAtual)return; if(confirm('Remover esta questão da prova?')){ provaAtual.qs.splice(i,1); montarEditor(); } }
function addQEd() { const t=prompt('Enunciado da nova questão:'); if(!t?.trim())return; provaAtual.qs.push({id:Date.now(),texto:t.trim(),materia:'',dificuldade:'Médio',tipo:'dissertativa',alts:[],gabarito:'',fonte:'manual'}); montarEditor(); }
function trocarCor() { corIdx=(corIdx+1)%COR_HEADERS.length; const h=document.getElementById('ed-header'); if(h){h.style.background=COR_HEADERS[corIdx];h.style.borderRadius='var(--r)';h.style.padding='1rem';} }
function addLinha() { const s=document.querySelector('.eq-block.sel'); if(!s){alert('Selecione uma questão primeiro.');return;} const l=s.querySelector('[id^="lines-"]'); if(l){const d=document.createElement('div');d.className='eq-line-ed';l.appendChild(d);} }

function processLogo(inp) { const f=inp.files[0]; if(!f)return; const r=new FileReader(); r.onload=e=>{logoUrl=e.target.result; const a=document.getElementById('ed-logo'); if(a)a.innerHTML=`<img src="${logoUrl}" alt="Logo">`;}; r.readAsDataURL(f); }
function uploadImgQ(i) { uploadIdx=i; document.getElementById('img-inp').click(); }
function processImgQ(inp) { const f=inp.files[0]; if(!f)return; const r=new FileReader(); r.onload=e=>{ qImgs[uploadIdx]=e.target.result; const blk=document.getElementById('qb-'+uploadIdx); if(blk){const btn=blk.querySelector('button[onclick^="uploadImgQ"]'); if(btn){const img=document.createElement('img');img.src=e.target.result;img.className='eq-img';btn.replaceWith(img);}}}; r.readAsDataURL(f); }

// ════════════ INIT ════════════
renderBanco();
updateSelects();
// Pré-carrega ENEM ao abrir o app
buscarEnem(1);
</script>
</body>
</html>
