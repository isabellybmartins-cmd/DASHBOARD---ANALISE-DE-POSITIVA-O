<!DOCTYPE html>
<html lang="pt-BR" data-theme="dark">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Cofema · Positivação</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@600;700;800&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/chartjs-plugin-datalabels/2.2.0/chartjs-plugin-datalabels.min.js"></script>
<style>
[data-theme="dark"]{
  --bg:#070a12;--bg2:#0c1020;--bg3:#111827;--bg4:#1a2236;
  --border:rgba(255,255,255,.07);--border2:rgba(255,255,255,.13);
  --t1:#e8edf8;--t2:#7b88a0;--t3:#3d4a60;
  --card:#0f1525;--card2:#161e30;
  --sh:0 2px 16px rgba(0,0,0,.5);
}
[data-theme="light"]{
  --bg:#eef1f8;--bg2:#fff;--bg3:#f4f6fb;--bg4:#e6eaf4;
  --border:rgba(0,0,0,.07);--border2:rgba(0,0,0,.13);
  --t1:#0f172a;--t2:#4b5563;--t3:#9ca3af;
  --card:#fff;--card2:#f4f6fb;
  --sh:0 2px 12px rgba(0,0,0,.07);
}
:root{
  --blue:#2563eb;--blue2:#3b82f6;--blue3:#60a5fa;
  --green:#059669;--green2:#10b981;--yellow:#d97706;--red:#dc2626;--red2:#ef4444;
  --ga:rgba(5,150,105,.1);--ba:rgba(37,99,235,.1);--ya:rgba(217,119,6,.1);--ra:rgba(220,38,38,.1);
  --r:12px;--rs:8px;
}
*{box-sizing:border-box;margin:0;padding:0;-webkit-font-smoothing:antialiased}
body{background:var(--bg);color:var(--t1);font-family:'Inter',sans-serif;font-size:14px;min-height:100vh;transition:background .2s,color .2s}
h1,h2,h3{font-family:'Syne',sans-serif}

/* TOP */
.topbar{background:var(--bg2);border-bottom:1px solid var(--border);padding:0 28px;display:flex;align-items:center;gap:14px;height:54px;position:sticky;top:0;z-index:300}
.logo{font-family:'Syne',sans-serif;font-size:17px;font-weight:800;color:var(--blue2);letter-spacing:-.3px}
.vline{width:1px;height:24px;background:var(--border2);flex-shrink:0}
.top-sub{font-size:12px;color:var(--t2)}
.theme-btn{margin-left:auto;background:var(--bg3);border:1px solid var(--border2);color:var(--t2);padding:5px 13px;border-radius:99px;cursor:pointer;font-size:12px;font-family:'Inter',sans-serif;transition:all .15s}
.theme-btn:hover{color:var(--t1)}

/* FILTER BAR */
.fbar{background:var(--bg2);border-bottom:1px solid var(--border);padding:8px 28px;display:flex;align-items:center;gap:8px;flex-wrap:wrap;position:sticky;top:54px;z-index:200}
.fl{font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:.08em;color:var(--t3);white-space:nowrap}
.cb{padding:4px 12px;border-radius:99px;font-size:12px;font-weight:500;border:1px solid var(--border2);background:transparent;color:var(--t2);cursor:pointer;transition:all .15s;font-family:'Inter',sans-serif;white-space:nowrap}
.cb:hover{color:var(--t1);border-color:rgba(59,130,246,.4)}
.cb.on{background:var(--blue2);color:#fff;border-color:transparent}
.msel{background:var(--bg3);border:1px solid var(--border2);color:var(--t1);padding:4px 10px;border-radius:var(--rs);font-size:12px;font-family:'Inter',sans-serif;cursor:pointer;outline:none}

/* TABS */
.tabbar{background:var(--bg2);border-bottom:1px solid var(--border);padding:0 28px;display:flex;position:sticky;top:102px;z-index:199}
.tb{padding:13px 20px;font-size:13px;font-weight:500;color:var(--t2);border:none;background:none;cursor:pointer;font-family:'Inter',sans-serif;border-bottom:2px solid transparent;transition:all .15s;white-space:nowrap}
.tb:hover{color:var(--t1)}.tb.on{color:var(--blue2);border-bottom-color:var(--blue2);font-weight:600}

/* MAIN */
.main{padding:22px 28px;display:flex;flex-direction:column;gap:18px;max-width:1600px}
.tab-page{display:none}.tab-page.on{display:flex;flex-direction:column;gap:18px}

/* CARD */
.card{background:var(--card);border:1px solid var(--border);border-radius:var(--r);padding:18px 20px;box-shadow:var(--sh)}
.ct{font-family:'Syne',sans-serif;font-size:13.5px;font-weight:700;color:var(--t1);margin-bottom:2px}
.cs{font-size:11.5px;color:var(--t3);margin-bottom:14px}

/* KPI STRIP */
.krow{display:grid;grid-template-columns:repeat(5,1fr);gap:12px}
.kpi{background:var(--card);border:1px solid var(--border);border-radius:var(--r);padding:14px 16px;position:relative;overflow:hidden;box-shadow:var(--sh)}
.kpi::after{content:'';position:absolute;top:0;left:0;right:0;height:3px}
.kpi.b::after{background:var(--blue2)}.kpi.g::after{background:var(--green2)}
.kpi.y::after{background:var(--yellow)}.kpi.r::after{background:var(--red2)}.kpi.b2::after{background:var(--blue3)}
.kl{font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:.07em;color:var(--t3);margin-bottom:7px}
.kv{font-family:'Syne',sans-serif;font-size:26px;font-weight:700;line-height:1;color:var(--t1)}
.kv2{font-size:13px;font-weight:500;color:var(--t2);margin-top:4px}
.ks{font-size:11px;color:var(--t2);margin-top:5px}
.bd{display:inline-flex;align-items:center;gap:3px;font-size:11px;font-weight:600;padding:2px 7px;border-radius:99px;margin-top:5px}
.bd.up{background:var(--ga);color:var(--green)}.bd.dn{background:var(--ra);color:var(--red)}.bd.ne{background:var(--ba);color:var(--blue3)}

/* GRIDS */
.g2{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.g3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px}
.g21{display:grid;grid-template-columns:2fr 1fr;gap:16px}

/* BIG KPI PAIR */
.bigkpi-pair{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.bigkpi{background:var(--card);border:1px solid var(--border);border-radius:var(--r);padding:22px 24px;box-shadow:var(--sh);display:flex;flex-direction:column;gap:10px}
.bigkpi-label{font-size:11px;font-weight:600;text-transform:uppercase;letter-spacing:.08em;color:var(--t3)}
.bigkpi-main{display:flex;align-items:baseline;gap:10px;flex-wrap:wrap}
.bigkpi-num{font-family:'Syne',sans-serif;font-size:42px;font-weight:800;line-height:1;color:var(--t1)}
.bigkpi-pct{font-family:'Syne',sans-serif;font-size:22px;font-weight:600;color:var(--t2)}
.bigkpi-sub{font-size:12px;color:var(--t2)}
.bigkpi-bar{height:6px;background:var(--bg4);border-radius:99px;overflow:hidden;margin-top:4px}
.bigkpi-fill{height:100%;border-radius:99px;transition:width .5s}
.bigkpi-meta{display:flex;gap:16px;flex-wrap:wrap;margin-top:6px}
.bigkpi-meta-item{font-size:12px;color:var(--t2)}
.bigkpi-meta-item strong{color:var(--t1);font-weight:600}
.bigkpi.fiel .bigkpi-fill{background:var(--blue2)}
.bigkpi.ocas .bigkpi-fill{background:var(--blue3)}
.bigkpi.fiel .bigkpi-num{color:var(--blue2)}
.bigkpi.ocas .bigkpi-num{color:var(--blue3)}

/* RANKING */
.rk{display:flex;align-items:center;gap:10px;padding:9px 0;border-bottom:1px solid var(--border)}
.rk:last-child{border-bottom:none;padding-bottom:0}
.rk-pos{font-family:'Syne',sans-serif;font-size:13px;font-weight:700;width:22px;flex-shrink:0;color:var(--t3);text-align:center}
.rk-pos.p1{color:#f59e0b}.rk-pos.p2{color:#94a3b8}.rk-pos.p3{color:#b45309}
.rk-nm{font-size:13px;font-weight:600;width:74px;flex-shrink:0;color:var(--t1)}
.rk-hl{background:rgba(37,99,235,.15);border-radius:4px;padding:1px 4px;color:var(--blue3)}
.rk-bar{flex:1;height:5px;background:var(--bg4);border-radius:99px;overflow:hidden}
.rk-fill{height:100%;border-radius:99px;background:var(--blue2);transition:width .5s}
.rk-val{font-family:'Syne',sans-serif;font-size:13px;font-weight:700;width:50px;text-align:right;flex-shrink:0;color:var(--t1)}
.rk-d{font-size:11px;font-weight:600;width:40px;text-align:right;flex-shrink:0}
.rk-d.up{color:var(--green2)}.rk-d.dn{color:var(--red2)}.rk-d.ne{color:var(--t3)}

/* ALERT */
.al{display:flex;gap:10px;padding:10px 13px;border-radius:var(--rs);margin-bottom:7px;align-items:flex-start}
.al:last-child{margin-bottom:0}
.al.dn{background:var(--ra);border:1px solid rgba(220,38,38,.2)}
.al.wa{background:var(--ya);border:1px solid rgba(217,119,6,.2)}
.al.ok{background:var(--ga);border:1px solid rgba(5,150,105,.2)}
.al.info{background:var(--ba);border:1px solid rgba(37,99,235,.2)}
.al-lbl{font-size:10px;font-weight:700;text-transform:uppercase;letter-spacing:.07em;margin-bottom:3px}
.al.dn .al-lbl{color:var(--red)}.al.wa .al-lbl{color:var(--yellow)}.al.ok .al-lbl{color:var(--green)}.al.info .al-lbl{color:var(--blue3)}
.al-tx{font-size:12.5px;color:var(--t1);line-height:1.5}
.al-tx strong{font-weight:600}

/* TABLE */
.tbl{width:100%;border-collapse:collapse;font-size:12.5px}
.tbl th{font-size:10.5px;text-transform:uppercase;letter-spacing:.05em;color:var(--t2);padding:8px 10px;text-align:left;border-bottom:1px solid var(--border);font-weight:600;cursor:pointer;user-select:none;white-space:nowrap}
.tbl th:hover{color:var(--t1)}
.tbl th .sort-ico{display:inline-block;margin-left:4px;opacity:.4;font-size:9px}
.tbl th.sort-asc .sort-ico::after{content:'▲';opacity:1}
.tbl th.sort-desc .sort-ico::after{content:'▼';opacity:1}
.tbl th:not(.sort-asc):not(.sort-desc) .sort-ico::after{content:'⇅'}
.tbl td{padding:9px 10px;border-bottom:1px solid var(--border);color:var(--t1);vertical-align:middle}
.tbl tr:last-child td{border-bottom:none}
.tbl tr:hover td{background:var(--card2)}
.tbl tr.row-hl td{background:rgba(37,99,235,.06)}
.tag{font-size:10px;font-weight:600;padding:2px 7px;border-radius:99px}
.tag.ext{background:var(--ga);color:var(--green)}.tag.int{background:var(--ba);color:var(--blue3)}.tag.tel{background:var(--ya);color:var(--yellow)}

/* DELTA CELLS */
.xl-up{background:rgba(5,150,105,.15);color:var(--green);font-weight:700;font-size:12px;padding:3px 7px;border-radius:5px;display:inline-flex;align-items:center;gap:3px}
.xl-dn{background:rgba(220,38,38,.15);color:var(--red);font-weight:700;font-size:12px;padding:3px 7px;border-radius:5px;display:inline-flex;align-items:center;gap:3px}
.xl-ne{background:var(--bg4);color:var(--t3);font-weight:600;font-size:12px;padding:3px 7px;border-radius:5px;display:inline-flex;align-items:center;gap:3px}
.dl{font-weight:600;font-size:12px}.dl.up{color:var(--green2)}.dl.dn{color:var(--red2)}.dl.ne{color:var(--t3)}

/* COORD HDR */
.chdr{border-radius:var(--r);padding:14px 18px;display:flex;align-items:center;gap:14px;flex-wrap:wrap}
.chdr.ext{background:var(--ga);border:1.5px solid rgba(5,150,105,.2)}
.chdr.int{background:var(--ba);border:1.5px solid rgba(37,99,235,.2)}
.chdr.tel{background:var(--ya);border:1.5px solid rgba(217,119,6,.2)}
.cname{font-family:'Syne',sans-serif;font-size:20px;font-weight:800}
.chdr.ext .cname{color:var(--green2)}.chdr.int .cname{color:var(--blue3)}.chdr.tel .cname{color:var(--yellow)}
.crole{font-size:12px;color:var(--t2);margin-top:2px}

/* SWOT */
.swot4{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.sq{border-radius:var(--r);overflow:hidden;border:1px solid var(--border)}
.sq-head{padding:14px 18px;display:flex;align-items:center;gap:10px}
.sq.S .sq-head{background:rgba(5,150,105,.12);border-bottom:1px solid rgba(5,150,105,.2)}
.sq.W .sq-head{background:rgba(220,38,38,.1);border-bottom:1px solid rgba(220,38,38,.18)}
.sq.O .sq-head{background:rgba(37,99,235,.1);border-bottom:1px solid rgba(37,99,235,.18)}
.sq.T .sq-head{background:rgba(217,119,6,.1);border-bottom:1px solid rgba(217,119,6,.18)}
.sq-marker{width:4px;height:36px;border-radius:2px;flex-shrink:0}
.sq.S .sq-marker{background:var(--green)}.sq.W .sq-marker{background:var(--red)}
.sq.O .sq-marker{background:var(--blue2)}.sq.T .sq-marker{background:var(--yellow)}
.sq-title{font-family:'Syne',sans-serif;font-size:13px;font-weight:700;letter-spacing:.04em}
.sq.S .sq-title{color:var(--green)}.sq.W .sq-title{color:var(--red)}
.sq.O .sq-title{color:var(--blue2)}.sq.T .sq-title{color:var(--yellow)}
.sq-cnt{margin-left:auto;font-size:10.5px;font-weight:600;padding:2px 8px;border-radius:99px;background:var(--bg4);color:var(--t2)}
.sq-body{padding:4px 0;background:var(--card)}
.sq-item{display:flex;gap:0;padding:10px 18px;border-bottom:1px solid var(--border);align-items:flex-start}
.sq-item:last-child{border-bottom:none}
.sq-num{flex-shrink:0;width:24px;height:24px;border-radius:6px;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;margin-top:1px;margin-right:10px}
.sq.S .sq-num{background:rgba(5,150,105,.15);color:var(--green)}
.sq.W .sq-num{background:rgba(220,38,38,.15);color:var(--red)}
.sq.O .sq-num{background:rgba(37,99,235,.15);color:var(--blue2)}
.sq.T .sq-num{background:rgba(217,119,6,.15);color:var(--yellow)}
.sq-text{font-size:13px;color:var(--t1);line-height:1.6;flex:1}

.swot-hdr-card{border-radius:var(--r);padding:18px 22px;border:1px solid var(--border);background:var(--card);box-shadow:var(--sh)}
.swot-coord-row{display:flex;align-items:flex-start;gap:16px;flex-wrap:wrap;margin-bottom:14px}
.swot-coord-name{font-family:'Syne',sans-serif;font-size:24px;font-weight:800;color:var(--t1)}
.swot-coord-type{display:inline-block;font-size:11px;font-weight:600;padding:3px 10px;border-radius:99px;margin-top:4px}
.swot-type-ext{background:var(--ga);color:var(--green)}.swot-type-int{background:var(--ba);color:var(--blue3)}.swot-type-tel{background:var(--ya);color:var(--yellow)}
.swot-chips{display:flex;gap:8px;flex-wrap:wrap}
.swot-metric{display:flex;flex-direction:column;gap:2px;padding:10px 14px;border-radius:var(--rs);border:1px solid var(--border);background:var(--bg3);min-width:140px}
.swot-metric-lbl{font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:.06em;color:var(--t3)}
.swot-metric-val{font-family:'Syne',sans-serif;font-size:17px;font-weight:700;color:var(--t1)}
.swot-metric-sub{font-size:11px;color:var(--t2)}
.swot-metric-trend{font-size:11px;font-weight:600;margin-top:2px}
.swot-metric-trend.up{color:var(--green2)}.swot-metric-trend.dn{color:var(--red2)}.swot-metric-trend.ne{color:var(--t3)}

/* YOY SECTION */
.yoy-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}
.yoy-card{background:var(--card);border:1px solid var(--border);border-radius:var(--r);padding:14px 16px;box-shadow:var(--sh)}
.yoy-label{font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:.07em;color:var(--t3);margin-bottom:8px}
.yoy-row{display:flex;align-items:center;gap:8px;margin-bottom:4px}
.yoy-year{font-size:10px;color:var(--t3);width:36px;flex-shrink:0}
.yoy-val{font-family:'Syne',sans-serif;font-size:15px;font-weight:700;color:var(--t1)}
.yoy-arrow{font-size:18px;color:var(--t3);margin:0 4px}
.yoy-delta{margin-top:6px}

::-webkit-scrollbar{width:4px;height:4px}::-webkit-scrollbar-thumb{background:var(--bg4);border-radius:99px}
@media(max-width:1100px){.krow,.yoy-grid{grid-template-columns:repeat(3,1fr)}.g3{grid-template-columns:1fr 1fr}.g21{grid-template-columns:1fr}}
@media(max-width:700px){.krow,.g2,.g3,.swot4,.bigkpi-pair,.yoy-grid{grid-template-columns:1fr}}
</style>
</head>
<body>
<div class="topbar">
  <div class="logo">COFEMA</div>
  <div class="vline"></div>
  <div class="top-sub">Dashboard de Positivação · Jan/25 – Abr/26</div>
  <button class="theme-btn" id="tbtn" onclick="toggleTheme()">☀ Modo Claro</button>
</div>

<div class="fbar">
  <span class="fl">Coordenador</span>
  <button class="cb on" onclick="setCoord('TODOS',this)">Todos</button>
  <button class="cb" onclick="setCoord('BRUNO',this)">BRUNO</button>
  <button class="cb" onclick="setCoord('RODRIGO',this)">RODRIGO</button>
  <button class="cb" onclick="setCoord('MARCOS',this)">MARCOS</button>
  <button class="cb" onclick="setCoord('FABIO',this)">FABIO</button>
  <button class="cb" onclick="setCoord('LUCAS',this)">LUCAS</button>
  <button class="cb" onclick="setCoord('GABRIEL',this)">GABRIEL</button>
  <button class="cb" onclick="setCoord('JULIANA',this)">JULIANA</button>
  <button class="cb" onclick="setCoord('CAMILA',this)">CAMILA</button>
  <button class="cb" onclick="setCoord('BEATRIZ',this)">BEATRIZ</button>
  <div class="vline" style="margin:0 4px"></div>
  <span class="fl">Mês</span>
  <select class="msel" id="msel" onchange="render()">
    <option value="Apr/26">Abr/26</option><option value="Mar/26">Mar/26</option>
    <option value="Feb/26">Fev/26</option><option value="Jan/26">Jan/26</option>
    <option value="Dec/25">Dez/25</option><option value="Nov/25">Nov/25</option>
    <option value="Oct/25">Out/25</option><option value="Sep/25">Set/25</option>
    <option value="Aug/25">Ago/25</option><option value="Jul/25">Jul/25</option>
    <option value="Jun/25">Jun/25</option><option value="May/25">Mai/25</option>
    <option value="Apr/25">Abr/25</option><option value="Mar/25">Mar/25</option>
    <option value="Feb/25">Fev/25</option><option value="Jan/25">Jan/25</option>
  </select>
</div>

<div class="tabbar">
  <button class="tb on" onclick="setTab('geral',this)">Visão Geral</button>
  <button class="tb" onclick="setTab('historico',this)">Histórico & Comparativo</button>
  <button class="tb" onclick="setTab('swot',this)">SWOT</button>
</div>

<div class="main">

  <!-- ═══ ABA GERAL ═══ -->
  <div class="tab-page on" id="tab-geral">
    <div class="krow" id="kpis-geral"></div>
    <div class="g21">
      <div class="card"><div class="ct" id="rk-title">Ranking — Positivados</div><div class="cs" id="rk-sub"></div><div id="rk-list"></div></div>
      <div class="card"><div class="ct">Pontos de Atenção</div><div class="cs" id="al-sub"></div><div id="al-list"></div></div>
    </div>
    <div id="geral-visual"></div>
    <div class="card"><div class="ct" id="tbl-title">Tabela do Período</div><div class="cs" id="tbl-sub"></div><table class="tbl" id="tbl-geral"></table></div>
  </div>

  <!-- ═══ ABA HISTÓRICO ═══ -->
  <div class="tab-page" id="tab-historico">
    <div id="hist-hdr"></div>
    <div class="krow" id="kpis-hist"></div>

    <div class="card">
      <div class="ct">Comparativo Abr/25 × Abr/26 — Mesmo Período Ano a Ano</div>
      <div class="cs" id="yoy-sub">Variação de cada indicador entre os dois meses de abril</div>
      <div class="yoy-grid" id="yoy-grid" style="margin-top:4px"></div>
    </div>

    <div class="card">
      <div class="ct" id="hist-tbl-title">Histórico Mês a Mês</div>
      <div class="cs" id="hist-tbl-sub"></div>
      <div style="overflow-x:auto"><table class="tbl" id="tbl-hist" style="margin-top:8px;min-width:860px"></table></div>
    </div>

    <div class="g2">
      <div class="card">
        <div class="ct">Média de Atend. Carteira Ativa — Semestral</div>
        <div class="cs" id="sem2-sub"></div>
        <table class="tbl" id="tbl-sem" style="margin-top:8px"></table>
      </div>
      <div class="card">
        <div class="ct">Carteira Ativa Atendida — Trimestral</div>
        <div class="cs" id="trim2-sub"></div>
        <table class="tbl" id="tbl-trim" style="margin-top:8px"></table>
      </div>
    </div>

    <div class="card">
      <div class="ct">Comparativo Completo — Abr/25 × Abr/26</div>
      <div class="cs" id="comp2-sub"></div>
      <div style="overflow-x:auto"><table class="tbl" id="tbl-comp2" style="margin-top:8px;min-width:1000px"></table></div>
    </div>
  </div>

  <!-- ═══ ABA SWOT ═══ -->
  <div class="tab-page" id="tab-swot">
    <div class="swot-hdr-card" id="swot-hdr"></div>
    <div class="swot4" id="swot-grid"></div>
  </div>

</div>

<script>
Chart.register(ChartDataLabels);

/* ── DADOS ATUALIZADOS COM NOVOS NOMES ─────────────────────────────── */
const RAW=[
  {m:'Jan/25',c:'MARCOS',a:266,p:291,at:1.094,f:273,fa:182,pf:.6667,o:196,oa:79,po:.4031,pd:62,tk:1335},
  {m:'Jan/25',c:'JULIANA',a:2785,p:2604,at:.935,f:2039,fa:1692,pf:.8298,o:1019,oa:638,po:.6261,pd:236,tk:1701},
  {m:'Jan/25',c:'CAMILA',a:1326,p:1200,at:.905,f:888,fa:826,pf:.9302,o:429,oa:295,po:.6876,pd:82,tk:1728},
  {m:'Jan/25',c:'BRUNO',a:278,p:251,at:.9029,f:213,fa:175,pf:.8216,o:110,oa:58,po:.5273,pd:20,tk:1511},
  {m:'Jan/25',c:'FABIO',a:291,p:261,at:.8969,f:218,fa:164,pf:.7523,o:174,oa:76,po:.4368,pd:42,tk:1335},
  {m:'Jan/25',c:'RODRIGO',a:354,p:306,at:.8644,f:254,fa:195,pf:.7677,o:193,oa:89,po:.4611,pd:40,tk:1737},
  {m:'Jan/25',c:'GABRIEL',a:316,p:273,at:.8639,f:206,fa:165,pf:.801,o:157,oa:71,po:.4522,pd:53,tk:1680},
  {m:'Jan/25',c:'LUCAS',a:315,p:270,at:.8571,f:211,fa:164,pf:.7773,o:173,oa:86,po:.4971,pd:50,tk:1795},
  {m:'Jan/25',c:'BEATRIZ',a:780,p:460,at:.5897,f:57,fa:19,pf:.3333,o:823,oa:230,po:.2795,pd:431,tk:1679},
  {m:'Feb/25',c:'MARCOS',a:273,p:310,at:1.1355,f:273,fa:190,pf:.696,o:196,oa:86,po:.4388,pd:62,tk:1257},
  {m:'Feb/25',c:'JULIANA',a:2802,p:2644,at:.9436,f:2039,fa:1693,pf:.8303,o:1019,oa:657,po:.6447,pd:236,tk:1670},
  {m:'Feb/25',c:'FABIO',a:296,p:276,at:.9324,f:218,fa:171,pf:.7844,o:174,oa:80,po:.4598,pd:42,tk:1257},
  {m:'Feb/25',c:'RODRIGO',a:372,p:336,at:.9032,f:254,fa:206,pf:.811,o:193,oa:96,po:.4974,pd:40,tk:1733},
  {m:'Feb/25',c:'CAMILA',a:1337,p:1203,at:.8998,f:888,fa:836,pf:.9414,o:429,oa:290,po:.676,pd:82,tk:1735},
  {m:'Feb/25',c:'LUCAS',a:315,p:283,at:.8984,f:211,fa:171,pf:.8104,o:173,oa:87,po:.5029,pd:50,tk:1826},
  {m:'Feb/25',c:'GABRIEL',a:321,p:284,at:.8847,f:206,fa:166,pf:.8058,o:157,oa:77,po:.4904,pd:53,tk:1678},
  {m:'Feb/25',c:'BRUNO',a:285,p:251,at:.8807,f:213,fa:179,pf:.8404,o:110,oa:55,po:.5,pd:20,tk:1444},
  {m:'Feb/25',c:'BEATRIZ',a:801,p:433,at:.5406,f:57,fa:16,pf:.2807,o:823,oa:201,po:.2442,pd:431,tk:1613},
  {m:'Mar/25',c:'MARCOS',a:281,p:318,at:1.1317,f:273,fa:196,pf:.7179,o:196,oa:82,po:.4184,pd:62,tk:1268},
  {m:'Mar/25',c:'JULIANA',a:2861,p:2604,at:.9102,f:2039,fa:1704,pf:.8357,o:1019,oa:618,po:.6065,pd:236,tk:1493},
  {m:'Mar/25',c:'FABIO',a:314,p:277,at:.8822,f:218,fa:176,pf:.8073,o:174,oa:76,po:.4368,pd:42,tk:1268},
  {m:'Mar/25',c:'BRUNO',a:290,p:255,at:.8793,f:213,fa:177,pf:.831,o:110,oa:58,po:.5273,pd:20,tk:1509},
  {m:'Mar/25',c:'CAMILA',a:1355,p:1190,at:.8782,f:888,fa:834,pf:.9392,o:429,oa:274,po:.6387,pd:82,tk:1733},
  {m:'Mar/25',c:'RODRIGO',a:398,p:335,at:.8417,f:254,fa:211,pf:.8307,o:193,oa:92,po:.4767,pd:40,tk:1692},
  {m:'Mar/25',c:'GABRIEL',a:341,p:280,at:.8211,f:206,fa:166,pf:.8058,o:157,oa:79,po:.5032,pd:53,tk:1749},
  {m:'Mar/25',c:'LUCAS',a:328,p:268,at:.8171,f:211,fa:164,pf:.7773,o:173,oa:82,po:.474,pd:50,tk:1716},
  {m:'Mar/25',c:'BEATRIZ',a:854,p:429,at:.5023,f:57,fa:19,pf:.3333,o:823,oa:202,po:.2454,pd:431,tk:1685},
  {m:'Apr/25',c:'MARCOS',a:307,p:324,at:1.0554,f:273,fa:201,pf:.7363,o:196,oa:86,po:.4388,pd:62,tk:1236},
  {m:'Apr/25',c:'JULIANA',a:2906,p:2715,at:.9343,f:2039,fa:1768,pf:.8671,o:1019,oa:626,po:.6143,pd:236,tk:1609},
  {m:'Apr/25',c:'FABIO',a:325,p:290,at:.8923,f:218,fa:178,pf:.8165,o:174,oa:84,po:.4828,pd:42,tk:1236},
  {m:'Apr/25',c:'CAMILA',a:1371,p:1186,at:.8651,f:888,fa:830,pf:.9347,o:429,oa:270,po:.6294,pd:82,tk:1686},
  {m:'Apr/25',c:'LUCAS',a:328,p:280,at:.8537,f:211,fa:168,pf:.7962,o:173,oa:86,po:.4971,pd:50,tk:1747},
  {m:'Apr/25',c:'RODRIGO',a:415,p:354,at:.853,f:254,fa:216,pf:.8504,o:193,oa:89,po:.4611,pd:40,tk:1643},
  {m:'Apr/25',c:'GABRIEL',a:354,p:291,at:.822,f:206,fa:169,pf:.8204,o:157,oa:67,po:.4268,pd:53,tk:1595},
  {m:'Apr/25',c:'BRUNO',a:295,p:211,at:.7153,f:213,fa:180,pf:.8451,o:110,oa:58,po:.5273,pd:20,tk:1470},
  {m:'Apr/25',c:'BEATRIZ',a:906,p:570,at:.6291,f:57,fa:21,pf:.3684,o:823,oa:196,po:.2382,pd:431,tk:1669},
  {m:'May/25',c:'MARCOS',a:321,p:329,at:1.0249,f:273,fa:205,pf:.7509,o:196,oa:83,po:.4235,pd:62,tk:1203},
  {m:'May/25',c:'JULIANA',a:2972,p:2788,at:.9381,f:2039,fa:1789,pf:.8774,o:1019,oa:664,po:.6516,pd:236,tk:1694},
  {m:'May/25',c:'BRUNO',a:304,p:280,at:.9211,f:213,fa:190,pf:.892,o:110,oa:68,po:.6182,pd:20,tk:1493},
  {m:'May/25',c:'FABIO',a:338,p:304,at:.8994,f:218,fa:179,pf:.8211,o:174,oa:94,po:.5402,pd:42,tk:1203},
  {m:'May/25',c:'CAMILA',a:1383,p:1217,at:.88,f:888,fa:850,pf:.9572,o:429,oa:286,po:.6667,pd:82,tk:1663},
  {m:'May/25',c:'LUCAS',a:341,p:285,at:.8358,f:211,fa:170,pf:.8057,o:173,oa:89,po:.5145,pd:50,tk:1734},
  {m:'May/25',c:'GABRIEL',a:372,p:298,at:.8011,f:206,fa:176,pf:.8544,o:157,oa:80,po:.5096,pd:53,tk:1789},
  {m:'May/25',c:'RODRIGO',a:437,p:333,at:.762,f:254,fa:203,pf:.7992,o:193,oa:86,po:.4456,pd:40,tk:1704},
  {m:'May/25',c:'BEATRIZ',a:1028,p:456,at:.4436,f:57,fa:21,pf:.3684,o:823,oa:172,po:.209,pd:431,tk:1834},
  {m:'Jun/25',c:'MARCOS',a:337,p:335,at:.9941,f:273,fa:212,pf:.7766,o:196,oa:84,po:.4286,pd:62,tk:1361},
  {m:'Jun/25',c:'JULIANA',a:3023,p:2716,at:.8984,f:2039,fa:1786,pf:.8759,o:1019,oa:626,po:.6143,pd:236,tk:1768},
  {m:'Jun/25',c:'BRUNO',a:320,p:280,at:.875,f:213,fa:188,pf:.8826,o:110,oa:67,po:.6091,pd:20,tk:1535},
  {m:'Jun/25',c:'CAMILA',a:1388,p:1176,at:.8473,f:888,fa:843,pf:.9493,o:429,oa:257,po:.5991,pd:82,tk:1768},
  {m:'Jun/25',c:'FABIO',a:356,p:300,at:.8427,f:218,fa:176,pf:.8073,o:174,oa:91,po:.523,pd:42,tk:1361},
  {m:'Jun/25',c:'LUCAS',a:348,p:271,at:.7787,f:211,fa:168,pf:.7962,o:173,oa:84,po:.4855,pd:50,tk:1911},
  {m:'Jun/25',c:'RODRIGO',a:452,p:342,at:.7566,f:254,fa:208,pf:.8189,o:193,oa:92,po:.4767,pd:40,tk:1716},
  {m:'Jun/25',c:'GABRIEL',a:382,p:287,at:.7513,f:206,fa:174,pf:.8447,o:157,oa:79,po:.5032,pd:53,tk:1753},
  {m:'Jun/25',c:'BEATRIZ',a:1096,p:485,at:.4425,f:57,fa:24,pf:.4211,o:823,oa:227,po:.2758,pd:431,tk:1874},
  {m:'Jul/25',c:'MARCOS',a:344,p:339,at:.9855,f:273,fa:223,pf:.8168,o:196,oa:82,po:.4184,pd:62,tk:1343},
  {m:'Jul/25',c:'JULIANA',a:3056,p:2824,at:.9241,f:2039,fa:1843,pf:.9039,o:1019,oa:662,po:.6497,pd:236,tk:1712},
  {m:'Jul/25',c:'FABIO',a:367,p:324,at:.8828,f:218,fa:193,pf:.8853,o:174,oa:96,po:.5517,pd:42,tk:1343},
  {m:'Jul/25',c:'CAMILA',a:1399,p:1221,at:.8728,f:888,fa:832,pf:.9369,o:429,oa:297,po:.6923,pd:82,tk:1725},
  {m:'Jul/25',c:'LUCAS',a:353,p:302,at:.8557,f:211,fa:181,pf:.8579,o:173,oa:88,po:.5116,pd:50,tk:1717},
  {m:'Jul/25',c:'BRUNO',a:331,p:274,at:.8278,f:213,fa:188,pf:.8826,o:110,oa:64,po:.5818,pd:20,tk:1503},
  {m:'Jul/25',c:'GABRIEL',a:389,p:290,at:.7455,f:206,fa:175,pf:.8495,o:157,oa:81,po:.5159,pd:53,tk:1650},
  {m:'Jul/25',c:'RODRIGO',a:458,p:339,at:.7402,f:254,fa:223,pf:.878,o:193,oa:80,po:.4145,pd:40,tk:1716},
  {m:'Jul/25',c:'BEATRIZ',a:1183,p:436,at:.3686,f:57,fa:33,pf:.5789,o:823,oa:223,po:.271,pd:431,tk:1660},
  {m:'Aug/25',c:'FABIO',a:382,p:330,at:.8639,f:218,fa:194,pf:.8899,o:174,oa:103,po:.592,pd:42,tk:1329},
  {m:'Aug/25',c:'CAMILA',a:1407,p:1171,at:.8323,f:888,fa:840,pf:.9459,o:429,oa:266,po:.62,pd:82,tk:1722},
  {m:'Aug/25',c:'JULIANA',a:3311,p:2701,at:.8158,f:2039,fa:1858,pf:.9112,o:1019,oa:615,po:.6035,pd:236,tk:1712},
  {m:'Aug/25',c:'MARCOS',a:416,p:338,at:.8125,f:273,fa:219,pf:.8022,o:196,oa:85,po:.4337,pd:62,tk:1329},
  {m:'Aug/25',c:'BRUNO',a:328,p:266,at:.811,f:213,fa:186,pf:.8732,o:110,oa:60,po:.5455,pd:20,tk:1530},
  {m:'Aug/25',c:'RODRIGO',a:438,p:348,at:.7945,f:254,fa:221,pf:.8701,o:193,oa:96,po:.4974,pd:40,tk:1673},
  {m:'Aug/25',c:'GABRIEL',a:375,p:269,at:.7173,f:206,fa:178,pf:.8641,o:157,oa:72,po:.4586,pd:53,tk:1582},
  {m:'Aug/25',c:'LUCAS',a:357,p:306,at:.8571,f:211,fa:180,pf:.8531,o:173,oa:96,po:.5549,pd:50,tk:1695},
  {m:'Aug/25',c:'BEATRIZ',a:1050,p:492,at:.4686,f:57,fa:33,pf:.5789,o:823,oa:270,po:.3281,pd:431,tk:1726},
  {m:'Sep/25',c:'MARCOS',a:416,p:374,at:.899,f:273,fa:236,pf:.8645,o:196,oa:93,po:.4745,pd:62,tk:1269},
  {m:'Sep/25',c:'FABIO',a:382,p:337,at:.8822,f:218,fa:196,pf:.8991,o:174,oa:106,po:.6092,pd:42,tk:1269},
  {m:'Sep/25',c:'LUCAS',a:357,p:306,at:.8571,f:211,fa:180,pf:.8531,o:173,oa:96,po:.5549,pd:50,tk:1695},
  {m:'Sep/25',c:'RODRIGO',a:438,p:372,at:.8493,f:254,fa:226,pf:.8898,o:193,oa:109,po:.5648,pd:40,tk:1746},
  {m:'Sep/25',c:'CAMILA',a:1407,p:1191,at:.8465,f:888,fa:844,pf:.9505,o:429,oa:280,po:.6527,pd:82,tk:1755},
  {m:'Sep/25',c:'BRUNO',a:328,p:272,at:.8293,f:213,fa:190,pf:.892,o:110,oa:64,po:.5818,pd:20,tk:1469},
  {m:'Sep/25',c:'GABRIEL',a:375,p:309,at:.824,f:206,fa:193,pf:.9369,o:157,oa:85,po:.5414,pd:53,tk:1734},
  {m:'Sep/25',c:'JULIANA',a:3311,p:2712,at:.8191,f:2039,fa:1889,pf:.9264,o:1019,oa:624,po:.6124,pd:236,tk:1767},
  {m:'Sep/25',c:'BEATRIZ',a:1050,p:520,at:.4952,f:57,fa:40,pf:.7018,o:823,oa:274,po:.3329,pd:431,tk:1759},
  {m:'Oct/25',c:'MARCOS',a:413,p:405,at:.9806,f:273,fa:243,pf:.8901,o:196,oa:114,po:.5816,pd:62,tk:1484},
  {m:'Oct/25',c:'LUCAS',a:355,p:339,at:.9549,f:211,fa:195,pf:.9242,o:173,oa:102,po:.5896,pd:50,tk:1863},
  {m:'Oct/25',c:'FABIO',a:386,p:351,at:.9093,f:218,fa:204,pf:.9358,o:174,oa:110,po:.6322,pd:42,tk:1857},
  {m:'Oct/25',c:'CAMILA',a:1340,p:1213,at:.9052,f:888,fa:866,pf:.9752,o:429,oa:291,po:.6783,pd:82,tk:2011},
  {m:'Oct/25',c:'GABRIEL',a:358,p:322,at:.8994,f:206,fa:194,pf:.9417,o:157,oa:91,po:.5796,pd:53,tk:1937},
  {m:'Oct/25',c:'BRUNO',a:304,p:269,at:.8849,f:213,fa:195,pf:.9155,o:110,oa:62,po:.5636,pd:20,tk:1702},
  {m:'Oct/25',c:'RODRIGO',a:436,p:375,at:.8601,f:254,fa:235,pf:.9252,o:193,oa:109,po:.5648,pd:40,tk:1873},
  {m:'Oct/25',c:'JULIANA',a:3138,p:2687,at:.8563,f:2039,fa:1917,pf:.9402,o:1019,oa:622,po:.6104,pd:236,tk:1998},
  {m:'Oct/25',c:'BEATRIZ',a:818,p:603,at:.7372,f:57,fa:38,pf:.6667,o:823,oa:335,po:.407,pd:431,tk:1818},
  {m:'Nov/25',c:'BRUNO',a:332,p:271,at:.8163,f:213,fa:188,pf:.8826,o:110,oa:62,po:.5636,pd:20,tk:1589},
  {m:'Nov/25',c:'CAMILA',a:1420,p:1125,at:.7923,f:888,fa:842,pf:.9482,o:429,oa:238,po:.5548,pd:82,tk:1997},
  {m:'Nov/25',c:'JULIANA',a:3298,p:2576,at:.7811,f:2039,fa:1890,pf:.9269,o:1019,oa:571,po:.5604,pd:236,tk:1987},
  {m:'Nov/25',c:'GABRIEL',a:394,p:301,at:.764,f:206,fa:188,pf:.9126,o:157,oa:75,po:.4777,pd:53,tk:1871},
  {m:'Nov/25',c:'LUCAS',a:415,p:314,at:.7566,f:211,fa:188,pf:.891,o:173,oa:89,po:.5145,pd:50,tk:1890},
  {m:'Nov/25',c:'FABIO',a:432,p:324,at:.75,f:218,fa:198,pf:.9083,o:174,oa:90,po:.5172,pd:42,tk:1865},
  {m:'Nov/25',c:'MARCOS',a:496,p:360,at:.7258,f:273,fa:230,pf:.8425,o:196,oa:90,po:.4592,pd:62,tk:1493},
  {m:'Nov/25',c:'RODRIGO',a:473,p:333,at:.704,f:254,fa:221,pf:.8701,o:193,oa:94,po:.487,pd:40,tk:1895},
  {m:'Nov/25',c:'BEATRIZ',a:1151,p:547,at:.4752,f:57,fa:40,pf:.7018,o:823,oa:250,po:.3038,pd:431,tk:1770},
  {m:'Dec/25',c:'LUCAS',a:429,p:323,at:.7529,f:211,fa:185,pf:.8768,o:173,oa:86,po:.4971,pd:50,tk:2041},
  {m:'Dec/25',c:'CAMILA',a:1410,p:1039,at:.7369,f:888,fa:801,pf:.902,o:429,oa:205,po:.4779,pd:82,tk:2028},
  {m:'Dec/25',c:'JULIANA',a:3295,p:2365,at:.7178,f:2039,fa:1815,pf:.8901,o:1019,oa:470,po:.4612,pd:236,tk:2045},
  {m:'Dec/25',c:'BRUNO',a:330,p:235,at:.7121,f:213,fa:180,pf:.8451,o:110,oa:40,po:.3636,pd:20,tk:1681},
  {m:'Dec/25',c:'GABRIEL',a:416,p:275,at:.6611,f:206,fa:177,pf:.8592,o:157,oa:66,po:.4204,pd:53,tk:1829},
  {m:'Dec/25',c:'FABIO',a:439,p:285,at:.6492,f:218,fa:187,pf:.8578,o:174,oa:73,po:.4195,pd:42,tk:1932},
  {m:'Dec/25',c:'RODRIGO',a:474,p:306,at:.6456,f:254,fa:218,pf:.8583,o:193,oa:69,po:.3575,pd:40,tk:1830},
  {m:'Dec/25',c:'MARCOS',a:509,p:328,at:.6444,f:273,fa:224,pf:.8205,o:196,oa:62,po:.3163,pd:62,tk:1563},
  {m:'Dec/25',c:'BEATRIZ',a:1234,p:452,at:.3663,f:57,fa:29,pf:.5088,o:823,oa:207,po:.2515,pd:431,tk:1746},
  {m:'Jan/26',c:'BRUNO',a:331,p:301,at:.9094,f:213,fa:213,pf:1,o:110,oa:68,po:.6182,pd:20,tk:1834},
  {m:'Jan/26',c:'RODRIGO',a:464,p:415,at:.8944,f:254,fa:254,pf:1,o:193,oa:115,po:.5959,pd:40,tk:1974},
  {m:'Jan/26',c:'CAMILA',a:1379,p:1162,at:.8426,f:888,fa:887,pf:.9989,o:429,oa:266,po:.62,pd:82,tk:2089},
  {m:'Jan/26',c:'JULIANA',a:3192,p:2651,at:.8305,f:2039,fa:2036,pf:.9985,o:1019,oa:590,po:.579,pd:236,tk:2034},
  {m:'Jan/26',c:'FABIO',a:424,p:340,at:.8019,f:218,fa:218,pf:1,o:174,oa:103,po:.592,pd:42,tk:1978},
  {m:'Jan/26',c:'MARCOS',a:518,p:407,at:.7857,f:273,fa:273,pf:1,o:196,oa:82,po:.4184,pd:62,tk:1686},
  {m:'Jan/26',c:'LUCAS',a:447,p:351,at:.7852,f:211,fa:211,pf:1,o:173,oa:100,po:.578,pd:50,tk:1898},
  {m:'Jan/26',c:'GABRIEL',a:422,p:307,at:.7275,f:206,fa:206,pf:1,o:157,oa:74,po:.4713,pd:53,tk:1908},
  {m:'Jan/26',c:'BEATRIZ',a:1249,p:612,at:.49,f:57,fa:57,pf:1,o:823,oa:406,po:.4933,pd:431,tk:1798},
  {m:'Feb/26',c:'MARCOS',a:531,p:486,at:.9153,f:273,fa:273,pf:1,o:196,oa:110,po:.5612,pd:62,tk:1664},
  {m:'Feb/26',c:'RODRIGO',a:491,p:420,at:.8554,f:254,fa:253,pf:.9961,o:193,oa:86,po:.4456,pd:40,tk:1879},
  {m:'Feb/26',c:'BRUNO',a:341,p:289,at:.8475,f:213,fa:213,pf:1,o:110,oa:46,po:.4182,pd:20,tk:1766},
  {m:'Feb/26',c:'JULIANA',a:3151,p:2583,at:.8197,f:2039,fa:2038,pf:.9995,o:1019,oa:505,po:.4956,pd:236,tk:1946},
  {m:'Feb/26',c:'CAMILA',a:1354,p:1108,at:.8183,f:888,fa:886,pf:.9977,o:429,oa:208,po:.4848,pd:82,tk:2121},
  {m:'Feb/26',c:'FABIO',a:417,p:338,at:.8106,f:218,fa:218,pf:1,o:174,oa:84,po:.4828,pd:42,tk:1945},
  {m:'Feb/26',c:'GABRIEL',a:417,p:323,at:.7746,f:206,fa:206,pf:1,o:157,oa:83,po:.5287,pd:53,tk:1865},
  {m:'Feb/26',c:'LUCAS',a:454,p:348,at:.7665,f:211,fa:210,pf:.9953,o:173,oa:86,po:.4971,pd:50,tk:1893},
  {m:'Feb/26',c:'BEATRIZ',a:1301,p:530,at:.4074,f:57,fa:57,pf:1,o:823,oa:325,po:.3949,pd:431,tk:1789},
  {m:'Mar/26',c:'RODRIGO',a:539,p:486,at:.9017,f:254,fa:254,pf:1,o:193,oa:101,po:.5233,pd:40,tk:1762},
  {m:'Mar/26',c:'BRUNO',a:353,p:308,at:.8725,f:213,fa:213,pf:1,o:110,oa:57,po:.5182,pd:20,tk:1816},
  {m:'Mar/26',c:'JULIANA',a:3119,p:2616,at:.8387,f:2039,fa:2035,pf:.998,o:1019,oa:520,po:.5103,pd:236,tk:1898},
  {m:'Mar/26',c:'CAMILA',a:1362,p:1134,at:.8326,f:888,fa:887,pf:.9989,o:429,oa:226,po:.5268,pd:82,tk:1972},
  {m:'Mar/26',c:'MARCOS',a:602,p:495,at:.8223,f:273,fa:273,pf:1,o:196,oa:98,po:.5,pd:62,tk:1550},
  {m:'Mar/26',c:'GABRIEL',a:422,p:335,at:.7938,f:206,fa:206,pf:1,o:157,oa:85,po:.5414,pd:53,tk:1712},
  {m:'Mar/26',c:'FABIO',a:449,p:352,at:.784,f:218,fa:218,pf:1,o:174,oa:86,po:.4943,pd:42,tk:1883},
  {m:'Mar/26',c:'LUCAS',a:460,p:357,at:.7761,f:211,fa:211,pf:1,o:173,oa:79,po:.4566,pd:50,tk:1889},
  {m:'Mar/26',c:'BEATRIZ',a:1297,p:598,at:.4611,f:57,fa:57,pf:1,o:823,oa:337,po:.4095,pd:431,tk:1765},
  {m:'Apr/26',c:'JULIANA',a:3132,p:2506,at:.8001,f:1975,fa:1968,pf:.9965,o:1019,oa:465,po:.4563,pd:212,tk:1733},
  {m:'Apr/26',c:'CAMILA',a:1355,p:1121,at:.8273,f:908,fa:907,pf:.9989,o:406,oa:215,po:.5296,pd:78,tk:2017},
  {m:'Apr/26',c:'MARCOS',a:656,p:485,at:.7393,f:262,fa:261,pf:.9962,o:200,oa:86,po:.43,pd:47,tk:1568},
  {m:'Apr/26',c:'RODRIGO',a:606,p:466,at:.769,f:246,fa:246,pf:1,o:188,oa:94,po:.5,pd:36,tk:1764},
  {m:'Apr/26',c:'LUCAS',a:477,p:371,at:.7778,f:220,fa:220,pf:1,o:165,oa:86,po:.5212,pd:43,tk:1820},
  {m:'Apr/26',c:'FABIO',a:468,p:349,at:.7457,f:218,fa:215,pf:.9862,o:163,oa:76,po:.4663,pd:44,tk:1862},
  {m:'Apr/26',c:'GABRIEL',a:429,p:322,at:.7506,f:204,fa:203,pf:.9951,o:154,oa:64,po:.4156,pd:42,tk:1753},
  {m:'Apr/26',c:'BRUNO',a:373,p:306,at:.8204,f:205,fa:204,pf:.9951,o:114,oa:66,po:.5789,pd:26,tk:1821},
  {m:'Apr/26',c:'BEATRIZ',a:1344,p:594,at:.442,f:78,fa:77,pf:.9872,o:698,oa:262,po:.3754,pd:402,tk:1815}
];

const TIPO={BRUNO:'ext',RODRIGO:'ext',LUCAS:'ext',FABIO:'ext',MARCOS:'ext',GABRIEL:'ext',JULIANA:'int',CAMILA:'int',BEATRIZ:'tel'};
const TLBL={ext:'Externo — Abertura de carteira',int:'Interno — Retenção de carteira',tel:'Televendas — Reativação de inativos'};
const MONTHS=['Jan/25','Feb/25','Mar/25','Apr/25','May/25','Jun/25','Jul/25','Aug/25','Sep/25','Oct/25','Nov/25','Dec/25','Jan/26','Feb/26','Mar/26','Apr/26'];
const MPT={Jan:'Jan',Feb:'Fev',Mar:'Mar',Apr:'Abr',May:'Mai',Jun:'Jun',Jul:'Jul',Aug:'Ago',Sep:'Set',Oct:'Out',Nov:'Nov',Dec:'Dez'};
const COORDS=['JULIANA','CAMILA','MARCOS','RODRIGO','LUCAS','FABIO','GABRIEL','BRUNO','BEATRIZ'];

const SEM={BRUNO:[86.2,81.4,86.2,84.6],RODRIGO:[86.0,76.6,85.5,82.7],CAMILA:[87.9,83.1,83.0,84.7],JULIANA:[92.7,81.9,82.2,85.6],MARCOS:[107.3,84.1,81.6,91.0],FABIO:[89.1,82.3,78.6,83.3],LUCAS:[84.0,83.9,77.6,81.8],GABRIEL:[82.4,76.9,76.2,78.5],BEATRIZ:[52.5,48.5,45.0,48.7]};
const TRIM={BRUNO:[88.8,83.7,82.3,80.4,87.6],RODRIGO:[87.0,79.1,79.5,73.7,88.4],CAMILA:[89.4,86.4,85.1,81.1,83.1],JULIANA:[93.0,92.4,85.3,78.5,83.0],MARCOS:[112.0,102.5,89.9,78.4,84.1],FABIO:[90.4,87.8,87.6,77.0,79.9],LUCAS:[85.8,82.3,85.6,82.1,77.6],GABRIEL:[85.7,79.1,76.2,77.5,76.5],BEATRIZ:[54.4,50.5,44.4,52.6,45.3]};

const SW={
  BRUNO:{s:['Atendimento semestral estável','Melhor recuperação trimestral da equipe externa','Fiéis saltaram de 84,5% para 99,5%'],w:['Queda trimestral contínua em 2025','Ocasionais em 57,9% em abr/26','Menor carteira ativa do grupo externo'],o:['114 clientes ocasionais com atendimento em 57,9%','Padrão de recuperação demonstrado no 1°T/26','Crescimento consistente da carteira'],t:['Ciclo de queda pode se repetir em 2026','Dependência elevada dos fiéis','Carteira menor que os pares']},
  RODRIGO:{s:['Fiéis 100% atendidos em abr/26','Maior recuperação trimestral da equipe','Positivados crescendo de forma consistente'],w:['Alta oscilação mensal','Ocasionais em 50% em abr/26','2°sem/25 foi o mais fraco do histórico'],o:['94 ocasionais não atendidos em abr/26','Crescimento da carteira ativa','Capacidade demonstrada em março/26'],t:['Oscilação mensal elevada','Manter atendimento dos ocasionais torna-se difícil','Padrão de queda no 2°sem pode se repetir']},
  LUCAS:{s:['Fiéis 100% atendidos em abr/26','2025 muito estável','Positivados crescendo'],w:['1°sem/26 é o pior semestre do histórico','1°T/26 ficou abaixo dos trimestres de 2025','Ocasionais em 52,1% em abr/26'],o:['165 clientes ocasionais com 52,1% atendidos','Histórico estável de 2025','Base fiel 100% libera foco operacional'],t:['Queda no 1°sem/26 precisa ser monitorada','Com carteira crescendo, manter fiéis exigirá mais','Ocasionais estagnados em 52%']},
  FABIO:{s:['Fiéis evoluíram para 98,6% em abr/26','Carteira ativa cresceu de 325 para 468 clientes','Base de perdidos zerada em abr/26'],w:['Atendimento semestral em queda por 3 semestres','Ocasionais em 46,6% em abr/26','Recuperação no 1°T/26 foi tímida'],o:['163 clientes ocasionais com 46,6% atendidos','Base fiel sólida','Crescimento da carteira aliado com melhora'],t:['3 semestres consecutivos em queda','Ocasionais estagnados em torno de 47%','Carteira maior exige mais capacidade']},
  MARCOS:{s:['Fiéis saltaram para 99,6% em abr/26','Carteira ativa cresceu +114%','Positivados crescendo'],w:['Queda ininterrupta por 4 trimestres consecutivos','Ocasionais com 43% em abr/26','Abr/26 ficou abaixo do resultado trimestral'],o:['200 clientes ocasionais com apenas 43% atendidos','Fidelização de 99,6% é base sólida','Leve recuperação no 1°T/26'],t:['Se a queda trimestral continuar no 2°sem/26','Carteira grande combinada com atendimento em queda','Ocasionais mal atendidos tendem a migrar']},
  GABRIEL:{s:['Fiéis saltaram para 99,5% em abr/26','Base de perdidos zerada em abr/26','Carteira ativa cresceu de 354 para 429 clientes'],w:['Queda de atendimento em 5 períodos consecutivos','Ocasionais em 41,6% em abr/26','Média semestral a mais baixa do grupo externo'],o:['154 clientes ocasionais com 41,6% atendidos','Fidelização de 99,5% cria espaço operacional','Qualquer reversão da tendência já representaria melhora'],t:['5 períodos seguidos em queda','Sem ação específica direcionada aos ocasionais','Ocasionais estagnados em 41-42%']},
  JULIANA:{s:['Gap de fiéis caiu para apenas 7 em abr/26','Maior carteira ativa da equipe com 3.132 clientes','Índices elevados alcançáveis'],w:['Ocasionais caíram de 61,4% para 45,6%','Queda ao longo de 2025','Recuperação no 1°T/26 ainda está 10 pontos abaixo'],o:['1.019 clientes ocasionais com 45,6% atendidos','Com carteira de 3.132 clientes, ganho é expressivo','Fiéis ~100% liberam foco operacional'],t:['Ocasionais em queda consistente','Com 3.132 clientes ativos, qualquer queda impacta','Se a queda de ocasionais não for revertida']},
  CAMILA:{s:['Fiéis em 99,9% em abr/26','Atendimento semestral estabilizado','Melhor atendimento semestral entre internos'],w:['Ocasionais caíram de 62,9% para 53,0%','Tendência de queda trimestral em 2025','Carteira ativa praticamente estagnada'],o:['406 clientes ocasionais','Fiéis ~100% bem geridos','Estabilização da positivação semestral'],t:['Queda de 10 pontos nos ocasionais','Se ocasionais continuarem caindo','Carteira estagnada não oferece volume novo']},
  BEATRIZ:{s:['Carteira ativa cresceu 48%','Fiéis saltaram de 36,8% para 98,7%','Ocasionais evoluíram para 37,5%'],w:['Atendimento semestral em queda consecutiva','698 clientes ocasionais com 37,5% atendidos','Índice estruturalmente baixo pelo perfil'],o:['698 clientes ocasionais que já retornaram','Fiéis em 98,7% demonstram recorrência','Crescimento da base ativa sustenta potencial'],t:['3 semestres consecutivos em queda de atendimento','Ocasionais reativados têm maior resistência','Comparação direta com outros não reflete dificuldade']}
};

/* ── HELPERS ─────────────────────────── */
const n=v=>v.toLocaleString('pt-BR');
const p=v=>Number.isFinite(v)?(v*100).toFixed(1)+'%':'—';
const pp=v=>Number.isFinite(v)?v.toFixed(1)+'%':'—';
const dc=v=>v>0?'up':v<0?'dn':'ne';
const ga=m=>RAW.filter(r=>r.m===m);
const gc=c=>RAW.filter(r=>r.c===c);
const gmc=(m,c)=>RAW.find(r=>r.m===m&&r.c===c)||null;
const mlab=m=>{const[mo,yr]=m.split('/');return(MPT[mo]||mo)+'/'+yr};
let charts={};
function dk(id){if(charts[id]){charts[id].destroy();delete charts[id]}}
function dAll(){Object.keys(charts).forEach(k=>{charts[k].destroy();delete charts[k]})}
const isDark=()=>document.documentElement.getAttribute('data-theme')==='dark';
const tc=()=>isDark()?'#7b88a0':'#6b7280';
const gc2=()=>isDark()?'rgba(255,255,255,0.05)':'rgba(0,0,0,0.05)';
const dlColor=()=>isDark()?'#e8edf8':'#0f172a';

const MACRO_RANK=ga('Apr/26').sort((a,b)=>b.p-a.p).map((r,i)=>({c:r.c,pos:i+1}));
const rankPos=c=>MACRO_RANK.find(r=>r.c===c)?.pos||'—';

function xlDelta(val,isGoodUp=true){
  if(val===null||val===undefined||isNaN(val)) return `<span class="xl-ne">— —</span>`;
  const num=parseFloat(val);
  const good=isGoodUp?num>0:num<0;
  const cls=num===0?'xl-ne':good?'xl-up':'xl-dn';
  const arrow=num>0?'▲':num<0?'▼':'—';
  return `<span class="${cls}">${arrow} ${Math.abs(num)}%</span>`;
}

let coord='TODOS', tab='geral';

function toggleTheme(){
  const dark=isDark();
  document.documentElement.setAttribute('data-theme',dark?'light':'dark');
  document.getElementById('tbtn').textContent=dark?'🌙 Modo Escuro':'☀ Modo Claro';
  dAll();render();
}

function setCoord(c,btn){
  coord=c;
  document.querySelectorAll('.cb').forEach(b=>b.classList.remove('on'));
  btn.classList.add('on');
  dAll();render();
}
function setTab(t,btn){
  tab=t;
  document.querySelectorAll('.tb').forEach(b=>b.classList.remove('on'));
  btn.classList.add('on');
  document.querySelectorAll('.tab-page').forEach(p=>p.classList.remove('on'));
  document.getElementById('tab-'+t).classList.add('on');
  dAll();render();
}
function render(){
  if(tab==='geral') renderGeral();
  else if(tab==='historico') renderHistorico();
  else if(tab==='swot') renderSwot();
}

function baseOpts(){
  return{
    responsive:true,
    plugins:{legend:{labels:{color:tc(),font:{size:11},boxWidth:10,padding:10}},datalabels:{display:false}},
    scales:{x:{ticks:{color:tc(),font:{size:10}},grid:{color:gc2()}},y:{ticks:{color:tc(),font:{size:10}},grid:{color:gc2()}}}
  };
}

let sortState={};
function makeTable(id,headers,rows,defaultSortCol=0){
  const el=document.getElementById(id);
  if(!el) return;
  const state=sortState[id]||{col:defaultSortCol,asc:false};
  sortState[id]=state;

  function sortRows(col,asc){
    return [...rows].sort((a,b)=>{
      const av=a[col],bv=b[col];
      const an=parseFloat(String(av).replace(/[^0-9.\-]/g,''));
      const bn=parseFloat(String(bv).replace(/[^0-9.\-]/g,''));
      if(!isNaN(an)&&!isNaN(bn)) return asc?an-bn:bn-an;
      return asc?String(av).localeCompare(String(bv)):String(bv).localeCompare(String(av));
    });
  }

  function render(){
    const sorted=sortRows(state.col,state.asc);
    const thRow=headers.map((h,i)=>{
      const cls=i===state.col?(state.asc?'sort-asc':'sort-desc'):'';
      return `<th class="${cls}" onclick="sortTable('${id}',${i})">${h}<span class="sort-ico"></span></th>`;
    }).join('');
    const tdRows=sorted.map(r=>`<tr>${r.map(c=>`<td>${c}</td>`).join('')}</tr>`).join('');
    el.innerHTML=`<thead><tr>${thRow}</tr></thead><tbody>${tdRows}</tbody>`;
  }
  render();
  window[`_tbl_${id}`]=render;
}
function sortTable(id,col){
  const s=sortState[id]||{col:0,asc:false};
  if(s.col===col) s.asc=!s.asc;
  else{s.col=col;s.asc=false;}
  sortState[id]=s;
  if(window[`_tbl_${id}`]) window[`_tbl_${id}`]();
}

function renderGeral(){
  const mes=document.getElementById('msel').value;
  const all=coord==='TODOS';
  const rows=all?ga(mes):ga(mes).filter(r=>r.c===coord);
  const ml=mlab(mes);
  const mi=MONTHS.indexOf(mes);
  const pm=mi>0?MONTHS[mi-1]:null;
  const pr=pm?(all?ga(pm):ga(pm).filter(r=>r.c===coord)):null;

  const tP=rows.reduce((s,r)=>s+r.p,0),tA=rows.reduce((s,r)=>s+r.a,0);
  const aAt=rows.length?rows.reduce((s,r)=>s+r.at,0)/rows.length:0;
  const aF=rows.length?rows.reduce((s,r)=>s+r.pf,0)/rows.length:0;
  const aO=rows.length?rows.reduce((s,r)=>s+r.po,0)/rows.length:0;
  const ppP=pr?pr.reduce((s,r)=>s+r.p,0):null;
  const ppA=pr?pr.reduce((s,r)=>s+r.a,0):null;
  const dP=ppP?((tP-ppP)/ppP*100).toFixed(1):null;
  const dA=ppA?((tA-ppA)/ppA*100).toFixed(1):null;

  const firstRow=rows[0];
  const kpiPosDetail=!all&&firstRow?`<div class="kv2">${n(firstRow.p)} de ${n(firstRow.a)} clientes</div>`:'';
  const kpiFielDetail=!all&&firstRow?`<div class="kv2">${n(firstRow.fa)} de ${n(firstRow.f)} fiéis</div>`:'';
  const kpiOcasDetail=!all&&firstRow?`<div class="kv2">${n(firstRow.oa)} de ${n(firstRow.o)} ocasionais</div>`:'';

  document.getElementById('kpis-geral').innerHTML=`
    <div class="kpi b">
      <div class="kl">Positivados · ${ml}</div>
      <div class="kv">${n(tP)}</div>
      ${kpiPosDetail}
      ${dP?`<span class="bd ${dc(parseFloat(dP))}">${dP>0?'▲':'▼'} ${Math.abs(dP)}% vs mês ant.</span>`:''}
    </div>
    <div class="kpi b2">
      <div class="kl">Carteira ativa · ${ml}</div>
      <div class="kv">${n(tA)}</div>
      ${dA?`<span class="bd ${dc(parseFloat(dA))}">${dA>0?'▲':'▼'} ${Math.abs(dA)}% vs mês ant.</span>`:''}
    </div>
    <div class="kpi g">
      <div class="kl">Atend. ativa · ${ml}</div>
      <div class="kv">${pp(aAt*100)}</div>
      <div class="ks">${all?'Média da equipe':'Coordenador selecionado'}</div>
    </div>
    <div class="kpi y">
      <div class="kl">Fiéis atendidos · ${ml}</div>
      <div class="kv">${pp(aF*100)}</div>
      ${kpiFielDetail}
    </div>
    <div class="kpi r">
      <div class="kl">Ocasionais atendidos · ${ml}</div>
      <div class="kv">${pp(aO*100)}</div>
      ${kpiOcasDetail}
    </div>
  `;

  const sorted=all?[...ga(mes)].sort((a,b)=>b.p-a.p):[gmc(mes,coord)].filter(Boolean);
  const maxP=ga(mes).sort((a,b)=>b.p-a.p)[0]?.p||1;
  const medals={1:'p1',2:'p2',3:'p3'};
  document.getElementById('rk-title').textContent=`Ranking Positivados — ${ml}`;
  document.getElementById('rk-sub').textContent=all?'Ordenado por positivados · variação vs mês anterior':'Posição real no ranking geral da equipe';
  document.getElementById('rk-list').innerHTML=sorted.map(r=>{
    const pos=rankPos(r.c);
    const pprev=pm?gmc(pm,r.c):null;
    const dd=pprev?((r.p-pprev.p)/pprev.p*100).toFixed(0):null;
    return`<div class="rk">
      <span class="rk-pos ${medals[pos]||''}">${pos}</span>
      <span class="rk-nm${!all?' rk-hl':''}">${r.c}</span>
      <div class="rk-bar"><div class="rk-fill" style="width:${(r.p/maxP*100).toFixed(0)}%"></div></div>
      <span class="rk-val">${n(r.p)}</span>
      ${dd!=null?`<span class="rk-d ${dc(parseFloat(dd))}">${dd>0?'+':''}${dd}%</span>`:''}
    </div>`;
  }).join('');

  const alerts=[];
  rows.forEach(r=>{
    if(r.po<0.43) alerts.push({t:'dn',lbl:'Alerta — Ocasionais',tx:`<strong>${r.c}</strong>: apenas ${n(r.oa)} de ${n(r.o)} ocasionais compraram (${p(r.po)}). ${n(r.o-r.oa)} clientes sem compra.`});
    else if(r.po<0.53) alerts.push({t:'wa',lbl:'Atenção — Ocasionais',tx:`<strong>${r.c}</strong>: ${n(r.oa)} de ${n(r.o)} ocasionais atendidos (${p(r.po)}). ${n(r.o-r.oa)} sem compra — oportunidade de crescimento.`});
    if(r.pf<0.92&&r.c!=='BEATRIZ') alerts.push({t:'wa',lbl:'Atenção — Fiéis',tx:`<strong>${r.c}</strong>: ${n(r.fa)} de ${n(r.f)} fiéis atendidos (${p(r.pf)}). ${n(r.f-r.fa)} clientes fiéis sem compra no período.`});
    if(r.pf>=0.99&&r.po>=0.55) alerts.push({t:'ok',lbl:'Bom desempenho',tx:`<strong>${r.c}</strong>: fiéis ${p(r.pf)} (${n(r.fa)}/${n(r.f)}) e ocasionais ${p(r.po)} (${n(r.oa)}/${n(r.o)}).`});
  });
  if(!alerts.length) alerts.push({t:'info',lbl:'Sem alertas',tx:'Nenhum ponto de atenção identificado para este período.'});
  document.getElementById('al-sub').textContent=`Leitura automática — ${ml}${!all?' · '+coord:''}`;
  document.getElementById('al-list').innerHTML=alerts.slice(0,5).map(a=>`
    <div class="al ${a.t}">
      <div><div class="al-lbl">${a.lbl}</div><span class="al-tx">${a.tx}</span></div>
    </div>`).join('');

  const viz=document.getElementById('geral-visual');
  if(all){
    viz.innerHTML=`<div class="g2">
      <div class="card"><div class="ct">Fiéis Atendidos por Coordenador</div><div class="cs">% de clientes fiéis atendidos em ${ml}</div><canvas id="ch-fiel" height="200"></canvas></div>
      <div class="card"><div class="ct">Ocasionais Atendidos por Coordenador</div><div class="cs">% de clientes ocasionais atendidos em ${ml}</div><canvas id="ch-ocas" height="200"></canvas></div>
    </div>`;
    dk('gfiel');dk('gocas');
    const bOpts={...baseOpts(),plugins:{...baseOpts().plugins,legend:{display:false},datalabels:{display:true,color:dlColor(),font:{size:11,weight:'600'},formatter:v=>v+'%',anchor:'end',align:'top'}}};
    charts['gfiel']=new Chart(document.getElementById('ch-fiel'),{type:'bar',data:{labels:rows.map(r=>r.c),datasets:[{data:rows.map(r=>+(r.pf*100).toFixed(1)),backgroundColor:'rgba(37,99,235,.65)',borderColor:'rgba(59,130,246,.9)',borderWidth:1,borderRadius:5}]},options:{...bOpts,scales:{...bOpts.scales,y:{...bOpts.scales.y,ticks:{...bOpts.scales.y.ticks,callback:v=>v+'%'},max:115}}}});
    charts['gocas']=new Chart(document.getElementById('ch-ocas'),{type:'bar',data:{labels:rows.map(r=>r.c),datasets:[{data:rows.map(r=>+(r.po*100).toFixed(1)),backgroundColor:'rgba(37,99,235,.4)',borderColor:'rgba(59,130,246,.7)',borderWidth:1,borderRadius:5}]},options:{...bOpts,scales:{...bOpts.scales,y:{...bOpts.scales.y,ticks:{...bOpts.scales.y.ticks,callback:v=>v+'%'},max:100}}}});
  } else {
    const r=firstRow;
    if(!r){viz.innerHTML='';return;}
    viz.innerHTML=`<div class="bigkpi-pair">
      <div class="bigkpi fiel">
        <div class="bigkpi-label">Fiéis Atendidos · ${ml}</div>
        <div class="bigkpi-main">
          <div class="bigkpi-num">${n(r.fa)}</div>
          <div class="bigkpi-pct">${p(r.pf)}</div>
        </div>
        <div class="bigkpi-bar"><div class="bigkpi-fill" style="width:${Math.min(r.pf*100,100).toFixed(1)}%"></div></div>
        <div class="bigkpi-meta">
          <div class="bigkpi-meta-item">Base fiel: <strong>${n(r.f)} clientes</strong></div>
          <div class="bigkpi-meta-item">Sem compra: <strong>${n(r.f-r.fa)} clientes</strong></div>
        </div>
      </div>
      <div class="bigkpi ocas">
        <div class="bigkpi-label">Ocasionais Atendidos · ${ml}</div>
        <div class="bigkpi-main">
          <div class="bigkpi-num">${n(r.oa)}</div>
          <div class="bigkpi-pct">${p(r.po)}</div>
        </div>
        <div class="bigkpi-bar"><div class="bigkpi-fill" style="width:${Math.min(r.po*100,100).toFixed(1)}%"></div></div>
        <div class="bigkpi-meta">
          <div class="bigkpi-meta-item">Base ocasional: <strong>${n(r.o)} clientes</strong></div>
          <div class="bigkpi-meta-item">Sem compra: <strong>${n(r.o-r.oa)} clientes</strong></div>
        </div>
      </div>
    </div>`;
  }

  document.getElementById('tbl-title').textContent=`Tabela Completa — ${ml}`;
  document.getElementById('tbl-sub').textContent=`Indicadores nominais e percentuais${!all?' · '+coord:''}`;
  const tblHeaders=['Coordenador','Tipo','Positivados','Carteira Ativa','Atend. Ativa','Fiéis (atend/base)','% Fiéis','Ocas. (atend/base)','% Ocasionais','Perdidos','Ticket Médio'];
  const tblRows=rows.map(r=>[
    `<strong>${r.c}</strong>`,
    `<span class="tag ${TIPO[r.c]}">${TIPO[r.c]==='ext'?'EXT':TIPO[r.c]==='int'?'INT':'TEL'}</span>`,
    `<strong>${n(r.p)}</strong>`,
    n(r.a),
    pp(r.at*100),
    `${n(r.fa)} / ${n(r.f)}`,
    `<span class="dl ${dc(r.pf-.85)}">${p(r.pf)}</span>`,
    `${n(r.oa)} / ${n(r.o)}`,
    `<span class="dl ${dc(r.po-.5)}">${p(r.po)}</span>`,
    n(r.pd),
    `R$${n(r.tk)}`
  ]);
  makeTable('tbl-geral',tblHeaders,tblRows,2);
}

function renderHistorico(){
  const all=coord==='TODOS';
  const coords=all?COORDS:[coord];
  const mes=document.getElementById('msel').value;

  document.getElementById('hist-hdr').innerHTML=!all
    ?`<div class="chdr ${TIPO[coord]}"><div><div class="cname">${coord}</div><div class="crole">${TLBL[TIPO[coord]]}</div></div></div>`
    :`<div style="font-family:Syne,sans-serif;font-size:14px;font-weight:700;color:var(--t1)">Histórico completo — <span style="color:var(--blue2)">Jan/25 → Abr/26</span> · Mês de referência: <span style="color:var(--blue2)">${mlab(mes)}</span></div>`;

  const r25all=ga('Apr/25').filter(r=>all||r.c===coord);
  const r26all=ga('Apr/26').filter(r=>all||r.c===coord);
  const s25P=r25all.reduce((s,r)=>s+r.p,0),s26P=r26all.reduce((s,r)=>s+r.p,0);
  const s25A=r25all.reduce((s,r)=>s+r.a,0),s26A=r26all.reduce((s,r)=>s+r.a,0);
  const dP=((s26P-s25P)/s25P*100).toFixed(1),dA=((s26A-s25A)/s25A*100).toFixed(1);
  const a25F=r25all.length?r25all.reduce((s,r)=>s+r.pf,0)/r25all.length:0;
  const a26F=r26all.length?r26all.reduce((s,r)=>s+r.pf,0)/r26all.length:0;
  const a25O=r25all.length?r25all.reduce((s,r)=>s+r.po,0)/r25all.length:0;
  const a26O=r26all.length?r26all.reduce((s,r)=>s+r.po,0)/r26all.length:0;

  document.getElementById('kpis-hist').innerHTML=`
    <div class="kpi b"><div class="kl">Positiv. Abr/25 → Abr/26</div><div class="kv">${n(s25P)} → ${n(s26P)}</div>${xlDelta(dP)}</div>
    <div class="kpi b2"><div class="kl">Cart. Ativa Abr/25 → Abr/26</div><div class="kv">${n(s25A)} → ${n(s26A)}</div>${xlDelta(dA)}</div>
    <div class="kpi g"><div class="kl">Fiéis médio Abr/25 → Abr/26</div><div class="kv">${pp(a25F*100)} → ${pp(a26F*100)}</div>${xlDelta(((a26F-a25F)/a25F*100).toFixed(1))}</div>
    <div class="kpi y"><div class="kl">Ocasionais médio Abr/25 → Abr/26</div><div class="kv">${pp(a25O*100)} → ${pp(a26O*100)}</div>${xlDelta(((a26O-a25O)/a25O*100).toFixed(1))}</div>
    <div class="kpi r"><div class="kl">Mês selecionado</div><div class="kv">${mlab(mes)}</div><div class="ks">Referência para histórico</div></div>
  `;

  document.getElementById('yoy-sub').textContent=all?'Comparativo Abr/25 × Abr/26 · equipe completa':'Comparativo Abr/25 × Abr/26 · '+coord;
  const yoyItems=[
    {lbl:'Positivados',v25:s25P,v26:s26P,fmt:v=>n(v),delta:dP,good:true},
    {lbl:'Carteira Ativa',v25:s25A,v26:s26A,fmt:v=>n(v),delta:dA,good:true},
    {lbl:'Fiéis atend. médio',v25:a25F,v26:a26F,fmt:v=>pp(v*100),delta:((a26F-a25F)/a25F*100).toFixed(1),good:true},
    {lbl:'Ocasionais atend. médio',v25:a25O,v26:a26O,fmt:v=>pp(v*100),delta:((a26O-a25O)/a25O*100).toFixed(1),good:true},
  ];
  document.getElementById('yoy-grid').innerHTML=yoyItems.map(item=>`
    <div class="yoy-card">
      <div class="yoy-label">${item.lbl}</div>
      <div class="yoy-row">
        <span class="yoy-year">Abr/25</span>
        <span class="yoy-val" style="color:var(--t2)">${item.fmt(item.v25)}</span>
      </div>
      <div class="yoy-row">
        <span class="yoy-year">Abr/26</span>
        <span class="yoy-val">${item.fmt(item.v26)}</span>
      </div>
      <div class="yoy-delta">${xlDelta(item.delta,item.good)}</div>
    </div>`).join('');

  document.getElementById('hist-tbl-title').textContent=all?'Histórico Mês a Mês — Equipe':'Histórico Mês a Mês — '+coord;
  document.getElementById('hist-tbl-sub').textContent='Clique no cabeçalho para ordenar · mês selecionado destacado';
  const histHeaders=['Mês','Positivados','Cart. Ativa','Atend. Ativa','Fiéis atend/base','% Fiéis','Ocas. atend/base','% Ocasionais','Δ vs ano ant.'];
  let histRows;
  if(all){
    histRows=MONTHS.map(m=>{
      const rs=ga(m); if(!rs.length) return null;
      const tP2=rs.reduce((s,r)=>s+r.p,0),tA2=rs.reduce((s,r)=>s+r.a,0);
      const aAt2=rs.reduce((s,r)=>s+r.at,0)/rs.length;
      const aF2=rs.reduce((s,r)=>s+r.pf,0)/rs.length;
      const aO2=rs.reduce((s,r)=>s+r.po,0)/rs.length;
      const mi2=MONTHS.indexOf(m);
      const prev12=mi2>=12?MONTHS[mi2-12]:null;
      const p12rs=prev12?ga(prev12):null;
      const p12P=p12rs?p12rs.reduce((s,r)=>s+r.p,0):null;
      const delt=p12P?((tP2-p12P)/p12P*100).toFixed(1):null;
      const isHL=m===mes;
      return[
        isHL?`<strong>${mlab(m)} ◀</strong>`:mlab(m),
        `<strong>${n(tP2)}</strong>`,n(tA2),pp(aAt2*100),
        '—',pp(aF2*100),'—',pp(aO2*100),
        delt!=null?xlDelta(delt):'—'
      ];
    }).filter(Boolean);
  } else {
    const cr=MONTHS.map(m=>({m,r:gmc(m,coord)})).filter(x=>x.r);
    histRows=cr.map(({m,r})=>{
      const mi2=MONTHS.indexOf(m);
      const prev12=mi2>=12?gmc(MONTHS[mi2-12],coord):null;
      const delt=prev12?((r.p-prev12.p)/prev12.p*100).toFixed(1):null;
      const isHL=m===mes;
      return[
        isHL?`<strong>${mlab(m)} ◀</strong>`:mlab(m),
        `<strong>${n(r.p)}</strong>`,n(r.a),pp(r.at*100),
        `${n(r.fa)}/${n(r.f)}`,`<span class="dl ${dc(r.pf-.85)}">${p(r.pf)}</span>`,
        `${n(r.oa)}/${n(r.o)}`,`<span class="dl ${dc(r.po-.5)}">${p(r.po)}</span>`,
        delt!=null?xlDelta(delt):'—'
      ];
    });
  }
  makeTable('tbl-hist',histHeaders,histRows,1);

  document.getElementById('sem2-sub').textContent=all?'Todos os coordenadores · clique para ordenar':'Coordenador selecionado';
  const semRows=coords.map(c=>{const s=SEM[c];const tc2=s[2]>s[0]?'up':s[2]<s[0]?'dn':'ne';return[
    `<strong>${c}</strong> <span class="tag ${TIPO[c]}">${TIPO[c]==='ext'?'EXT':TIPO[c]==='int'?'INT':'TEL'}</span>`,
    s[0]+'%',s[1]+'%',s[2]+'%',`<strong>${s[3]}%</strong>`,`<span class="dl ${tc2}">${s[2]>s[0]?'▲ sobe':s[2]<s[0]?'▼ cai':'→ estável'}</span>`
  ]});
  makeTable('tbl-sem',['Coordenador','1°sem/25','2°sem/25','1°sem/26','Média','Tendência'],semRows,3);

  document.getElementById('trim2-sub').textContent=all?'Todos os coordenadores · clique para ordenar':'Coordenador selecionado';
  const trimRows=coords.map(c=>{const t=TRIM[c];const tc2=t[4]>t[3]?'up':t[4]<t[3]?'dn':'ne';return[
    `<strong>${c}</strong>`,
    t[0]+'%',t[1]+'%',t[2]+'%',t[3]+'%',t[4]+'%',`<span class="dl ${tc2}">${t[4]>t[3]?'▲ recuperou':t[4]<t[3]?'▼ caiu':'→ estável'}</span>`
  ]});
  makeTable('tbl-trim',['Coordenador','1°T/25','2°T/25','3°T/25','4°T/25','1°T/26','Tendência'],trimRows,4);

  document.getElementById('comp2-sub').textContent=all?'Todos os indicadores · Abr/25 × Abr/26 · clique para ordenar':'Abr/25 × Abr/26 · '+coord;
  const compRows=coords.map(c=>{
    const r5=gmc('Apr/25',c),r6=gmc('Apr/26',c); if(!r5||!r6) return null;
    const da=((r6.a-r5.a)/r5.a*100).toFixed(1);
    const dp=((r6.p-r5.p)/r5.p*100).toFixed(1);
    const dat=((r6.at-r5.at)/r5.at*100).toFixed(1);
    const dpf=((r6.pf-r5.pf)*100).toFixed(1);
    const dpo=((r6.po-r5.po)*100).toFixed(1);
    return[
      `<strong>${c}</strong>`,
      `<span class="tag ${TIPO[c]}">${TIPO[c]==='ext'?'EXT':TIPO[c]==='int'?'INT':'TEL'}</span>`,
      n(r5.a),n(r6.a),xlDelta(da),
      n(r5.p),n(r6.p),xlDelta(dp),
      pp(r5.at*100),pp(r6.at*100),xlDelta(dat),
      `${n(r5.fa)}/${n(r5.f)}<br><small>${p(r5.pf)}</small>`,
      `${n(r6.fa)}/${n(r6.f)}<br><small>${p(r6.pf)}</small>`,
      xlDelta(dpf),
      `${n(r5.oa)}/${n(r5.o)}<br><small>${p(r5.po)}</small>`,
      `${n(r6.oa)}/${n(r6.o)}<br><small>${p(r6.po)}</small>`,
      xlDelta(dpo),
      `R$${n(r5.tk)}`,`R$${n(r6.tk)}`
    ];
  }).filter(Boolean);
  makeTable('tbl-comp2',['Coord.','Tipo','Ativa 25','Ativa 26','Δ Ativa','Positiv 25','Positiv 26','Δ Positiv','Atend. 25','Atend. 26','Δ Atend.','Fiéis 25','Fiéis 26','Δ Fiéis','Ocas. 25','Ocas. 26','Δ Ocas.','Ticket 25','Ticket 26'],compRows,5);
}

function renderSwot(){
  const c=coord==='TODOS'?'JULIANA':coord;
  const tipo=TIPO[c];
  const sw=SW[c];
  const last=gmc('Apr/26',c)||gc(c).slice(-1)[0];
  const prev=gmc('Apr/25',c);
  const sem=SEM[c];const trim=TRIM[c];

  const sfTrend=prev?(last.pf>prev.pf?'up':last.pf<prev.pf?'dn':'ne'):'ne';
  const soTrend=prev?(last.po>prev.po?'up':last.po<prev.po?'dn':'ne'):'ne';
  const stTrend=trim[4]>trim[3]?'up':trim[4]<trim[3]?'dn':'ne';
  const ssTrend=sem[2]>sem[0]?'up':sem[2]<sem[0]?'dn':'ne';

  const typeClass={'ext':'swot-type-ext','int':'swot-type-int','tel':'swot-type-tel'}[tipo];
  const typeLabel={'ext':'Externo — Abertura de carteira','int':'Interno — Retenção','tel':'Televendas — Reativação'}[tipo];

  const infoBox=coord==='TODOS'?`<div class="al info" style="margin-bottom:14px"><div><div class="al-lbl">Aviso</div><span class="al-tx">O SWOT é individual. Selecione um coordenador no filtro para ver a análise completa. Exibindo <strong>JULIANA</strong> como padrão.</span></div></div>`:'';

  document.getElementById('swot-hdr').innerHTML=`
    ${infoBox}
    <div class="swot-coord-row">
      <div>
        <div class="swot-coord-name">${c}</div>
        <span class="swot-coord-type ${typeClass}">${typeLabel}</span>
      </div>
    </div>
    <div class="swot-chips">
      <div class="swot-metric">
        <div class="swot-metric-lbl">Atend. semestral</div>
        <div class="swot-metric-val">${sem[2]}%</div>
        <div class="swot-metric-sub">1°sem/26</div>
        <div class="swot-metric-trend ${ssTrend}">${ssTrend==='up'?'▲':ssTrend==='dn'?'▼':'→'} vs 1°sem/25: ${sem[0]}%</div>
      </div>
      <div class="swot-metric">
        <div class="swot-metric-lbl">Atend. trimestral</div>
        <div class="swot-metric-val">${trim[4]}%</div>
        <div class="swot-metric-sub">1°T/26</div>
        <div class="swot-metric-trend ${stTrend}">${stTrend==='up'?'▲':stTrend==='dn'?'▼':'→'} vs 4°T/25: ${trim[3]}%</div>
      </div>
      <div class="swot-metric">
        <div class="swot-metric-lbl">Fiéis atendidos</div>
        <div class="swot-metric-val">${last?p(last.pf):'—'}</div>
        <div class="swot-metric-sub">${last?n(last.fa)+' / '+n(last.f)+' clientes':''} · Abr/26</div>
        <div class="swot-metric-trend ${sfTrend}">${sfTrend==='up'?'▲':sfTrend==='dn'?'▼':'→'} Abr/25: ${prev?p(prev.pf):'—'}</div>
      </div>
      <div class="swot-metric">
        <div class="swot-metric-lbl">Ocasionais atendidos</div>
        <div class="swot-metric-val">${last?p(last.po):'—'}</div>
        <div class="swot-metric-sub">${last?n(last.oa)+' / '+n(last.o)+' clientes':''} · Abr/26</div>
        <div class="swot-metric-trend ${soTrend}">${soTrend==='up'?'▲':soTrend==='dn'?'▼':'→'} Abr/25: ${prev?p(prev.po):'—'}</div>
      </div>
      <div class="swot-metric">
        <div class="swot-metric-lbl">Positivados Abr/26</div>
        <div class="swot-metric-val">${last?n(last.p):'—'}</div>
        <div class="swot-metric-sub">de ${last?n(last.a):''} na carteira ativa</div>
        <div class="swot-metric-trend ${prev&&last.p>prev.p?'up':prev&&last.p<prev.p?'dn':'ne'}">${prev?(last.p>prev.p?'▲':last.p<prev.p?'▼':'→')+' Abr/25: '+n(prev.p):'—'}</div>
      </div>
    </div>
  `;

  const sqMeta=[
    {k:'s',title:'FORÇAS',desc:'Pontos positivos identificados nos dados'},
    {k:'w',title:'FRAQUEZAS',desc:'Riscos e lacunas identificados nos dados'},
    {k:'o',title:'OPORTUNIDADES',desc:'Alavancas disponíveis para crescimento'},
    {k:'t',title:'AMEAÇAS',desc:'Riscos externos e tendências negativas'}
  ];
  document.getElementById('swot-grid').innerHTML=sqMeta.map(({k,title,desc})=>`
    <div class="sq ${k.toUpperCase()}">
      <div class="sq-head">
        <div class="sq-marker"></div>
        <div>
          <div class="sq-title">${title}</div>
          <div style="font-size:11px;color:var(--t2);margin-top:2px">${desc}</div>
        </div>
        <span class="sq-cnt">${sw[k].length} pontos</span>
      </div>
      <div class="sq-body">
        ${sw[k].map((item,i)=>`<div class="sq-item"><div class="sq-num">${i+1}</div><div class="sq-text">${item}</div></div>`).join('')}
      </div>
    </div>`).join('');
}

render();
</script>
</body>
</html>
