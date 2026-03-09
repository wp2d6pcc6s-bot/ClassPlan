[classplan (2).html](https://github.com/user-attachments/files/25848571/classplan.2.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ClassPlan</title>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#F2F2F7;--bg2:#E5E5EA;--panel:#fff;
  --b1:rgba(0,0,0,.07);--b2:rgba(0,0,0,.12);--b3:rgba(0,0,0,.18);
  --t1:#1C1C1E;--t2:#48484A;--t3:#8E8E93;--t4:#AEAEB2;
  --blue:#007AFF;--blue-bg:rgba(0,122,255,.09);
  --red:#FF3B30;--red-bg:rgba(255,59,48,.08);
  --orange:#FF9F0A;--orange-bg:rgba(255,159,10,.1);
  --green:#30D158;
  --font:-apple-system,BlinkMacSystemFont,'Segoe UI','Helvetica Neue',Arial,sans-serif;
  --nav:48px;--lw:234px;--rw:216px;
  --r1:6px;--r2:10px;--r3:14px;--r4:20px;
}
html,body{height:100%;overflow:hidden;font-family:var(--font);color:var(--t1);-webkit-font-smoothing:antialiased}
body{display:flex;flex-direction:column;background:var(--bg)}
::-webkit-scrollbar{width:4px}::-webkit-scrollbar-thumb{background:var(--b3);border-radius:4px}

/* NAV */
nav{height:var(--nav);display:flex;align-items:center;gap:8px;padding:0 14px;flex-shrink:0;
  background:rgba(255,255,255,.9);backdrop-filter:blur(20px);border-bottom:1px solid var(--b1);z-index:300}
.brand{font-size:15px;font-weight:700;letter-spacing:-.3px;display:flex;align-items:center;gap:7px;user-select:none;flex-shrink:0}
.bmark{width:24px;height:24px;border-radius:7px;background:var(--blue);display:flex;align-items:center;justify-content:center}
.vsep{width:1px;height:18px;background:var(--b2);flex-shrink:0;margin:0 2px}
.tabs{display:flex;align-items:center;gap:2px;flex:1;min-width:0;overflow-x:auto;scrollbar-width:none}
.tabs::-webkit-scrollbar{display:none}
.tab{display:flex;align-items:center;gap:5px;padding:4px 10px;border-radius:var(--r1);font-size:12.5px;font-weight:500;
  color:var(--t3);cursor:pointer;border:1px solid transparent;transition:.13s;user-select:none;white-space:nowrap}
.tab:hover{background:rgba(0,0,0,.04);color:var(--t2)}
.tab.on{background:var(--blue-bg);color:var(--blue);border-color:rgba(0,122,255,.15)}
.tab-x{width:13px;height:13px;border-radius:50%;display:flex;align-items:center;justify-content:center;
  font-size:8px;opacity:0;transition:.12s;flex-shrink:0}
.tab:hover .tab-x{opacity:1}
.tab-x:hover{background:rgba(0,0,0,.1);color:var(--red)}
.tab-add{width:24px;height:24px;border-radius:var(--r1);border:1.5px dashed var(--b2);background:none;cursor:pointer;
  display:flex;align-items:center;justify-content:center;color:var(--t4);font-size:16px;line-height:1;transition:.13s;flex-shrink:0}
.tab-add:hover{border-color:var(--blue);color:var(--blue);background:var(--blue-bg)}
.nav-r{display:flex;gap:6px;margin-left:auto;flex-shrink:0}
.btn{display:inline-flex;align-items:center;gap:5px;padding:6px 12px;border-radius:99px;border:1px solid var(--b2);
  background:var(--panel);font-family:var(--font);font-size:12.5px;font-weight:500;color:var(--t1);cursor:pointer;
  white-space:nowrap;transition:.13s;user-select:none}
.btn:hover{background:var(--bg2);border-color:var(--b3)}
.btn.pri{background:var(--blue);color:#fff;border-color:var(--blue)}
.btn.pri:hover{background:#0066DD}
.btn.sm{padding:4px 10px;font-size:12px}
.btn.ico{padding:5px;border-radius:var(--r1);width:28px;height:28px;justify-content:center}
.btn.ico:hover{background:var(--bg2)}

/* LAYOUT */
.app{display:flex;flex:1;overflow:hidden}

/* LEFT */
.left{width:var(--lw);flex-shrink:0;background:var(--panel);border-right:1px solid var(--b1);display:flex;flex-direction:column;overflow:hidden}
.psec{padding:13px 13px 10px;border-bottom:1px solid var(--b1)}
.slbl{font-size:10px;font-weight:700;letter-spacing:.07em;text-transform:uppercase;color:var(--t4);margin-bottom:9px}
.srow{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px}
.srow .slbl{margin-bottom:0}

/* FURNITURE ITEMS */
.fgrid{display:grid;grid-template-columns:1fr 1fr;gap:5px}
.fi{display:flex;flex-direction:column;align-items:center;gap:5px;padding:9px 6px 8px;
  border-radius:var(--r2);cursor:grab;border:1.5px solid var(--b1);background:var(--bg);
  transition:.13s;user-select:none;-webkit-user-drag:element}
.fi:hover{border-color:var(--blue);background:var(--blue-bg)}
.fi:active{cursor:grabbing}
.fi svg{display:block}
.fi-n{font-size:10.5px;font-weight:600;color:var(--t2);text-align:center;line-height:1.2}
.fi-s{font-size:9.5px;color:var(--t4);text-align:center}

/* ROSTER */
.si{position:relative;margin-bottom:6px}
.si input{width:100%;padding:6px 10px 6px 28px;border:1.5px solid var(--b2);border-radius:var(--r1);
  font-family:var(--font);font-size:12.5px;color:var(--t1);background:var(--bg);outline:none;transition:.13s}
.si input:focus{border-color:var(--blue);background:#fff;box-shadow:0 0 0 3px var(--blue-bg)}
.si-ico{position:absolute;left:9px;top:50%;transform:translateY(-50%);color:var(--t4);font-size:13px;pointer-events:none}
.rmeta{font-size:11px;color:var(--t4);margin-bottom:7px}
.roster{flex:1;overflow-y:auto;padding:0 13px 14px}
.stu{display:flex;align-items:center;gap:7px;padding:6px 8px;border-radius:var(--r1);
  cursor:grab;border:1px solid transparent;transition:.13s;margin-bottom:2px;user-select:none}
.stu:active{cursor:grabbing}
.stu:hover{background:rgba(0,0,0,.025);border-color:var(--b1)}
.stu.seated{opacity:.32}
.stu.flagged{border-color:rgba(255,159,10,.4);background:var(--orange-bg)}
.av{width:26px;height:26px;border-radius:50%;background:var(--bg2);font-size:9.5px;font-weight:700;
  display:flex;align-items:center;justify-content:center;color:var(--t3);flex-shrink:0}
.sn{font-size:12.5px;font-weight:500;flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.dot{width:7px;height:7px;border-radius:50%;flex-shrink:0}

/* CANVAS */
.cwrap{flex:1;position:relative;overflow:hidden;
  background:var(--bg);
  background-image:radial-gradient(circle,rgba(0,0,0,.09) 1px,transparent 1px);
  background-size:20px 20px}
.stage{position:absolute;inset:0;overflow:hidden}
.world{position:absolute;width:5000px;height:4000px;transform-origin:0 0}
.front-banner{position:absolute;top:20px;left:50%;transform:translateX(-50%);
  padding:5px 18px;border-radius:var(--r1);background:rgba(255,255,255,.65);border:1px solid var(--b2);
  font-size:10px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--t4);
  user-select:none;pointer-events:none}
.empty-hint{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);text-align:center;pointer-events:none}
.eh-ico{width:52px;height:52px;border-radius:var(--r3);background:rgba(255,255,255,.8);border:1px solid var(--b2);
  display:flex;align-items:center;justify-content:center;margin:0 auto 14px}
.empty-hint h3{font-size:14px;font-weight:600;color:var(--t2);margin-bottom:5px}
.empty-hint p{font-size:12.5px;color:var(--t4);max-width:190px;line-height:1.55}

/* TOOLBAR */
.ftb{position:absolute;top:13px;left:50%;transform:translateX(-50%);z-index:200;
  display:flex;align-items:center;gap:1px;
  background:rgba(255,255,255,.92);backdrop-filter:blur(20px);border:1px solid var(--b2);
  border-radius:99px;padding:4px;box-shadow:0 2px 14px rgba(0,0,0,.1)}
.tb{display:flex;align-items:center;gap:4px;padding:5px 11px;border-radius:99px;border:none;
  background:transparent;font-family:var(--font);font-size:12px;font-weight:500;color:var(--t3);
  cursor:pointer;transition:.13s;user-select:none}
.tb:hover{color:var(--t1);background:rgba(0,0,0,.04)}
.tb.on{background:var(--blue);color:#fff}
.tb.danger:hover{color:var(--red)}
.tb-sep{width:1px;height:16px;background:var(--b2);margin:0 2px}
.room-inp{position:absolute;top:13px;left:15px;z-index:100;font-size:12.5px;font-weight:700;
  color:var(--t3);border:none;background:transparent;outline:none;border-bottom:1.5px solid transparent;
  padding-bottom:1px;min-width:60px;transition:.13s;font-family:var(--font)}
.room-inp:focus{color:var(--t1);border-bottom-color:var(--blue)}
.zhud{position:absolute;bottom:13px;right:13px;z-index:200;display:flex;align-items:center;gap:2px;
  background:rgba(255,255,255,.88);backdrop-filter:blur(16px);border:1px solid var(--b2);
  border-radius:99px;padding:3px 8px;font-size:11.5px;color:var(--t3)}
.zb{width:21px;height:21px;border-radius:50%;border:none;background:transparent;cursor:pointer;
  font-size:15px;line-height:1;color:var(--t3);transition:.12s}
.zb:hover{background:rgba(0,0,0,.07);color:var(--t1)}

/* DESKS */
.desk{position:absolute;background:#fff;border:1.5px solid var(--b2);border-radius:var(--r2);
  box-shadow:0 1px 3px rgba(0,0,0,.08),0 4px 12px rgba(0,0,0,.06);
  user-select:none;z-index:10;cursor:grab}
.desk:hover{box-shadow:0 2px 8px rgba(0,0,0,.1),0 8px 24px rgba(0,0,0,.08);border-color:var(--b3)}
.desk.sel{border-color:var(--blue);box-shadow:0 0 0 2.5px var(--blue),0 4px 20px rgba(0,122,255,.2);z-index:20;cursor:grab}
.desk.round{border-radius:50%}
.desk.conflict{border-color:var(--orange)!important;box-shadow:0 0 0 2.5px var(--orange-bg),0 4px 12px rgba(0,0,0,.06)!important}

/* context menu bar above desk */
.dbar{position:absolute;top:-36px;left:50%;transform:translateX(-50%);
  display:none;align-items:center;gap:1px;
  background:rgba(255,255,255,.97);backdrop-filter:blur(16px);border:1px solid var(--b2);
  border-radius:99px;padding:3px;box-shadow:0 2px 10px rgba(0,0,0,.1);white-space:nowrap;z-index:999}
.desk.sel .dbar{display:flex}
.db{padding:3px 9px;border-radius:99px;border:none;background:transparent;
  font-family:var(--font);font-size:11.5px;font-weight:500;color:var(--t3);cursor:pointer;transition:.12s}
.db:hover{background:rgba(0,0,0,.05);color:var(--t1)}
.db.red:hover{background:var(--red-bg);color:var(--red)}
.db-sep{width:1px;height:13px;background:var(--b2)}

/* resize dot */
.rh{position:absolute;bottom:-5px;right:-5px;width:18px;height:18px;cursor:nwse-resize;z-index:30;
  display:flex;align-items:center;justify-content:center;opacity:0;transition:.13s}
.rh-dot{width:9px;height:9px;border-radius:50%;background:var(--blue);
  box-shadow:0 0 0 2.5px #fff,0 0 0 4px rgba(0,122,255,.3)}
.desk:hover .rh,.desk.sel .rh{opacity:1}
.dlbl{position:absolute;bottom:-19px;left:50%;transform:translateX(-50%);
  font-size:10px;color:var(--t4);white-space:nowrap;pointer-events:none;font-weight:500}

/* SEAT GRID */
.sgrid{position:absolute;inset:0;display:grid;gap:4px;padding:8px}
.desk.round .sgrid{padding:13px;border-radius:50%}
.seat{background:#F8F8FA;border:1.5px dashed rgba(0,0,0,.08);border-radius:var(--r1);
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  position:relative;overflow:hidden;min-width:0;min-height:0;transition:.12s}
.seat.filled{background:#fff;border-style:solid;border-color:rgba(0,0,0,.09)}
.seat.hi{border-color:var(--blue)!important;border-style:solid!important;background:var(--blue-bg)!important}
.seat-n{font-size:10px;font-weight:700;color:var(--t1);text-align:center;padding:2px 3px;line-height:1.3;word-break:break-word}
.seat-bar{position:absolute;bottom:0;left:0;right:0;height:2.5px}
.seat-pip{position:absolute;top:2px;left:2px;width:5px;height:5px;border-radius:50%;background:var(--orange)}
.seat-x{position:absolute;top:2px;right:2px;width:14px;height:14px;border-radius:50%;
  background:rgba(0,0,0,.06);border:none;cursor:pointer;font-size:8px;color:var(--t3);
  display:none;align-items:center;justify-content:center;transition:.12s}
.seat:hover .seat-x{display:flex}
.seat-x:hover{background:var(--red);color:#fff}

/* while a desk is being dragged, seats must not intercept mouse */
body.dragging .seat,.dragging .sgrid{pointer-events:none!important}
body.dragging{cursor:grabbing!important}

/* RIGHT */
.right{width:var(--rw);flex-shrink:0;background:var(--panel);border-left:1px solid var(--b1);
  display:flex;flex-direction:column;overflow-y:auto}
.rsec{padding:13px;border-bottom:1px solid var(--b1)}
.rsec:last-child{border-bottom:none;flex:1}
.pbar-wrap{height:4px;background:var(--bg2);border-radius:99px;margin:7px 0 2px;overflow:hidden}
.pbar{height:100%;background:var(--blue);border-radius:99px;transition:width .4s}
.sr{display:flex;justify-content:space-between;align-items:center;padding:4px 0;font-size:12px}
.sl{color:var(--t3)}.sv{font-weight:600;font-size:11.5px;color:var(--t1)}
.gi{display:flex;align-items:center;gap:7px;padding:6px 8px;border-radius:var(--r1);
  border:1px solid var(--b1);background:var(--bg);margin-bottom:4px}
.gd{width:9px;height:9px;border-radius:50%;flex-shrink:0}
.gn{font-size:12px;font-weight:500;flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.gc{font-size:10.5px;color:var(--t4)}
.gdel{font-size:9px;cursor:pointer;color:var(--t4);padding:2px 4px;border-radius:3px}
.gdel:hover{background:var(--red-bg);color:var(--red)}
.cfi{display:flex;align-items:center;gap:6px;padding:6px 8px;border-radius:var(--r1);
  border:1px solid rgba(255,159,10,.3);background:var(--orange-bg);margin-bottom:4px;font-size:11.5px;font-weight:500}
.cdel{margin-left:auto;cursor:pointer;font-size:9px;color:var(--t4);padding:2px 4px;border-radius:3px}
.cdel:hover{background:var(--red-bg);color:var(--red)}
.radd{display:flex;align-items:center;justify-content:center;gap:5px;width:100%;padding:7px;
  border-radius:var(--r1);border:1px dashed var(--b2);background:none;font-family:var(--font);
  font-size:11.5px;font-weight:500;color:var(--t4);cursor:pointer;margin-top:6px;transition:.13s}
.radd:hover{border-color:var(--blue);color:var(--blue);background:var(--blue-bg);border-style:solid}
.krow{display:flex;justify-content:space-between;align-items:center;padding:3px 0;font-size:11.5px;color:var(--t3)}
kbd{background:var(--bg2);border:1px solid var(--b2);border-radius:4px;padding:1px 5px;font-size:10px;color:var(--t3)}
.noitem{font-size:11.5px;color:var(--t4);font-style:italic;padding:2px 0}

/* OVERLAYS */
.ov{position:fixed;inset:0;z-index:1000;background:rgba(0,0,0,.22);
  backdrop-filter:blur(8px);display:flex;align-items:center;justify-content:center;
  opacity:0;pointer-events:none;transition:opacity .18s}
.ov.open{opacity:1;pointer-events:all}
.sheet{background:rgba(255,255,255,.97);border-radius:var(--r4);padding:26px;
  box-shadow:0 0 0 1px rgba(0,0,0,.07),0 24px 60px rgba(0,0,0,.16);
  transform:translateY(10px) scale(.98);transition:transform .2s cubic-bezier(.34,1.56,.64,1);
  max-height:85vh;overflow-y:auto;width:420px}
.sheet.sm{width:320px}
.ov.open .sheet{transform:none}
.sh-hd{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:18px}
.sh-ti{font-size:16px;font-weight:700;letter-spacing:-.3px}
.sh-su{font-size:12.5px;color:var(--t3);margin-top:3px;line-height:1.5}
.sh-x{width:24px;height:24px;border-radius:50%;background:rgba(0,0,0,.06);border:none;cursor:pointer;
  display:flex;align-items:center;justify-content:center;font-size:10px;color:var(--t3);transition:.12s;flex-shrink:0}
.sh-x:hover{background:rgba(0,0,0,.1);color:var(--t1)}
.fld{margin-bottom:13px}
.fld label{font-size:11.5px;font-weight:600;color:var(--t2);display:block;margin-bottom:5px}
.fld input,.fld select,.fld textarea{width:100%;padding:8px 11px;border:1.5px solid var(--b2);
  border-radius:var(--r1);font-family:var(--font);font-size:13px;color:var(--t1);background:var(--bg);outline:none;transition:.13s}
.fld input:focus,.fld select:focus,.fld textarea:focus{border-color:var(--blue);background:#fff;box-shadow:0 0 0 3px var(--blue-bg)}
.fld textarea{min-height:120px;resize:vertical;font-size:12.5px;line-height:1.7}
.seg{display:flex;background:var(--bg);border:1px solid var(--b2);border-radius:var(--r1);padding:3px;gap:2px;margin-bottom:15px}
.segb{flex:1;padding:6px;border-radius:5px;text-align:center;font-size:12px;font-weight:500;
  cursor:pointer;color:var(--t3);border:none;background:none;font-family:var(--font);transition:.12s}
.segb.on{background:#fff;color:var(--t1);box-shadow:0 1px 4px rgba(0,0,0,.1)}
.pane{display:none}.pane.on{display:block}
.dzone{border:2px dashed var(--b2);border-radius:var(--r2);padding:22px;text-align:center;cursor:pointer;transition:.13s}
.dzone:hover,.dzone.over{border-color:var(--blue);background:var(--blue-bg)}
.dzone input{display:none}
.dz-i{width:36px;height:36px;border-radius:var(--r1);background:var(--bg2);border:1px solid var(--b2);
  display:flex;align-items:center;justify-content:center;margin:0 auto 9px}
.dzone p{font-size:12.5px;color:var(--t3);line-height:1.5}
.dzone small{color:var(--t4);font-size:10.5px}
.clrs{display:flex;gap:5px;flex-wrap:wrap}
.clr{width:24px;height:24px;border-radius:50%;cursor:pointer;border:2px solid transparent;
  outline:2.5px solid transparent;outline-offset:2px;transition:.12s}
.clr:hover{transform:scale(1.15)}
.clr.on{outline-color:var(--t1)}
.sh-ft{display:flex;gap:8px;justify-content:flex-end;margin-top:18px}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.toast{position:fixed;bottom:22px;left:50%;transform:translateX(-50%) translateY(50px);
  background:rgba(28,28,30,.93);color:#fff;padding:9px 16px;border-radius:99px;
  font-size:12.5px;font-weight:500;z-index:9999;pointer-events:none;
  box-shadow:0 4px 16px rgba(0,0,0,.2);transition:transform .25s cubic-bezier(.34,1.56,.64,1);white-space:nowrap}
.toast.show{transform:translateX(-50%) translateY(0)}
</style>
</head>
<body>

<nav>
  <div class="brand">
    <div class="bmark">
      <svg width="13" height="13" viewBox="0 0 13 13" fill="none">
        <rect x="1" y="1" width="5" height="5" rx="1.2" fill="white" opacity=".95"/>
        <rect x="7" y="1" width="5" height="5" rx="1.2" fill="white" opacity=".7"/>
        <rect x="1" y="7" width="5" height="5" rx="1.2" fill="white" opacity=".7"/>
        <rect x="7" y="7" width="5" height="5" rx="1.2" fill="white" opacity=".45"/>
      </svg>
    </div>
    ClassPlan
  </div>
  <div class="vsep"></div>
  <div class="tabs" id="tabsEl"></div>
  <button class="tab-add" id="btnNewTab" title="New class">+</button>
  <div class="nav-r">
    <button class="btn sm" id="btnImport">&#8593; Import</button>
    <button class="btn sm pri" id="btnPDF">&#8595; Export PDF</button>
  </div>
</nav>

<div class="app">
  <div class="left">
    <div class="psec">
      <div class="slbl">Furniture — drag to canvas</div>
      <div class="fgrid" id="furnEl"></div>
    </div>
    <div class="psec" style="padding-bottom:8px">
      <div class="srow">
        <div class="slbl">Students</div>
        <button class="btn ico sm" id="btnAddStu" title="Add student">
          <svg width="11" height="11" viewBox="0 0 11 11" fill="none"><path d="M5.5 1v9M1 5.5h9" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/></svg>
        </button>
      </div>
      <div class="si">
        <span class="si-ico">&#9906;</span>
        <input id="srch" type="text" placeholder="Search students…" autocomplete="off">
      </div>
      <div class="rmeta" id="metaEl"></div>
    </div>
    <div class="roster" id="rosterEl"></div>
  </div>

  <div class="cwrap" id="cwrap">
    <input class="room-inp" id="roomEl" value="Room 101">
    <div class="ftb">
      <button class="tb on" id="tool-select" onclick="setTool('select')">&#8598; Select</button>
      <button class="tb" id="tool-pan" onclick="setTool('pan')">&#10022; Pan</button>
      <div class="tb-sep"></div>
      <button class="tb" onclick="doRand()">&#8652; Randomize</button>
      <div class="tb-sep"></div>
      <button class="tb" onclick="doUndo()">&#8617; Undo <span id="undoN" style="opacity:.45;font-size:10px"></span></button>
      <button class="tb danger" onclick="doClear()">&#10005; Clear</button>
    </div>
    <div class="stage" id="stageEl">
      <div class="world" id="worldEl">
        <div class="front-banner">Front of Room</div>
        <div class="empty-hint" id="emptyEl">
          <div class="eh-ico">
            <svg width="22" height="22" viewBox="0 0 22 22" fill="none">
              <rect x="3" y="4" width="16" height="14" rx="3" stroke="#8E8E93" stroke-width="1.5"/>
              <path d="M7 4V2M15 4V2" stroke="#8E8E93" stroke-width="1.5" stroke-linecap="round"/>
            </svg>
          </div>
          <h3>Classroom is empty</h3>
          <p>Drag furniture from the left panel onto this canvas</p>
        </div>
      </div>
    </div>
    <div class="zhud">
      <button class="zb" onclick="doZoom(-.1)">&#8722;</button>
      <span id="zoomLbl" style="min-width:34px;text-align:center">100%</span>
      <button class="zb" onclick="doZoom(.1)">+</button>
      <div style="width:1px;height:12px;background:var(--b2);margin:0 3px"></div>
      <button class="zb" onclick="resetView()" style="font-size:11px">&#8998;</button>
    </div>
  </div>

  <div class="right">
    <div class="rsec">
      <div class="slbl" style="margin-bottom:7px">Seating Progress</div>
      <div class="pbar-wrap"><div class="pbar" id="pbar" style="width:0%"></div></div>
      <div id="statsEl"></div>
    </div>
    <div class="rsec">
      <div class="srow" style="margin-bottom:8px"><div class="slbl">Color Groups</div></div>
      <div id="grpsEl"></div>
      <button class="radd" id="btnAddGrp">+ New Group</button>
    </div>
    <div class="rsec">
      <div class="srow" style="margin-bottom:8px"><div class="slbl">Conflicts</div></div>
      <div id="cfEl"></div>
      <button class="radd" id="btnAddCf">+ Flag Conflict</button>
    </div>
    <div class="rsec" style="border:none">
      <div class="slbl" style="margin-bottom:8px">Shortcuts</div>
      <div class="krow"><span>Select / Pan</span><span><kbd>V</kbd> <kbd>H</kbd></span></div>
      <div class="krow"><span>Undo / Redo</span><span><kbd>Cmd+Z</kbd> <kbd>Cmd+Shift+Z</kbd></span></div>
      <div class="krow"><span>Delete desk</span><kbd>Del</kbd></div>
      <div class="krow"><span>Deselect</span><kbd>Esc</kbd></div>
    </div>
  </div>
</div>

<!-- OVERLAYS -->
<div class="ov" id="ovImport">
  <div class="sheet">
    <div class="sh-hd">
      <div><div class="sh-ti">Import Students</div><div class="sh-su">Paste names or upload a CSV</div></div>
      <button class="sh-x" onclick="closeOv('ovImport')">&#10005;</button>
    </div>
    <div class="seg">
      <button class="segb on" onclick="swTab('text')">Paste Text</button>
      <button class="segb" onclick="swTab('csv')">CSV Upload</button>
    </div>
    <div class="pane on" id="pane-text">
      <div class="fld"><label>One name per line</label>
        <textarea id="imTA" placeholder="Alice Johnson&#10;Bob Smith&#10;Carol White"></textarea>
      </div>
    </div>
    <div class="pane" id="pane-csv">
      <div class="dzone" id="dzEl"
        onclick="document.getElementById('csvFi').click()"
        ondragover="event.preventDefault();this.classList.add('over')"
        ondragleave="this.classList.remove('over')"
        ondrop="event.preventDefault();this.classList.remove('over');doCSV(event.dataTransfer.files[0])">
        <input type="file" id="csvFi" accept=".csv,.txt" onchange="doCSV(this.files[0])">
        <div class="dz-i"><svg width="18" height="18" viewBox="0 0 18 18" fill="none"><path d="M9 12V3M5.5 6.5L9 3l3.5 3.5" stroke="#8E8E93" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 14h14" stroke="#8E8E93" stroke-width="1.5" stroke-linecap="round"/></svg></div>
        <p>Drop CSV here or click to browse</p><small>First column = names</small>
      </div>
      <div id="csvPrev" style="margin-top:8px;font-size:12px;color:var(--t3)"></div>
    </div>
    <div class="fld" style="margin-top:13px">
      <label style="display:flex;align-items:center;gap:8px;cursor:pointer;font-weight:500">
        <input type="checkbox" id="replCk" style="width:auto"> Replace existing list
      </label>
    </div>
    <div class="sh-ft">
      <button class="btn" onclick="closeOv('ovImport')">Cancel</button>
      <button class="btn pri" onclick="doImport()">Import</button>
    </div>
  </div>
</div>

<div class="ov" id="ovAddStu">
  <div class="sheet sm">
    <div class="sh-hd"><div class="sh-ti">Add Student</div><button class="sh-x" onclick="closeOv('ovAddStu')">&#10005;</button></div>
    <div class="fld"><label>Full Name</label><input id="newStuEl" type="text" placeholder="First Last" onkeydown="if(event.key==='Enter')subStu()"></div>
    <div class="fld"><label>Group</label><select id="newStuGrp"><option value="">No group</option></select></div>
    <div class="sh-ft"><button class="btn" onclick="closeOv('ovAddStu')">Cancel</button><button class="btn pri" onclick="subStu()">Add</button></div>
  </div>
</div>

<div class="ov" id="ovNewClass">
  <div class="sheet sm">
    <div class="sh-hd"><div class="sh-ti">New Class</div><button class="sh-x" onclick="closeOv('ovNewClass')">&#10005;</button></div>
    <div class="fld"><label>Class Name</label><input id="newCnEl" type="text" placeholder="e.g. Period 3 — Biology" onkeydown="if(event.key==='Enter')subClass()"></div>
    <div class="sh-ft"><button class="btn" onclick="closeOv('ovNewClass')">Cancel</button><button class="btn pri" onclick="subClass()">Create</button></div>
  </div>
</div>

<div class="ov" id="ovGrp">
  <div class="sheet sm">
    <div class="sh-hd"><div class="sh-ti">New Group</div><button class="sh-x" onclick="closeOv('ovGrp')">&#10005;</button></div>
    <div class="fld"><label>Name</label><input id="newGnEl" type="text" placeholder="e.g. Reading Group A"></div>
    <div class="fld"><label>Color</label><div class="clrs" id="clrsEl"></div></div>
    <div class="sh-ft"><button class="btn" onclick="closeOv('ovGrp')">Cancel</button><button class="btn pri" onclick="subGrp()">Create</button></div>
  </div>
</div>

<div class="ov" id="ovCf">
  <div class="sheet sm">
    <div class="sh-hd">
      <div><div class="sh-ti">Flag Conflict</div><div class="sh-su">Warning when seated together</div></div>
      <button class="sh-x" onclick="closeOv('ovCf')">&#10005;</button>
    </div>
    <div class="fld"><label>Student A</label><select id="cfA"></select></div>
    <div class="fld"><label>Student B</label><select id="cfB"></select></div>
    <div class="sh-ft"><button class="btn" onclick="closeOv('ovCf')">Cancel</button><button class="btn pri" onclick="subCf()">Flag Pair</button></div>
  </div>
</div>

<div class="ov" id="ovDesk">
  <div class="sheet sm">
    <div class="sh-hd"><div class="sh-ti">Edit Desk</div><button class="sh-x" onclick="closeOv('ovDesk')">&#10005;</button></div>
    <div class="fld"><label>Label (optional)</label><input id="deLbl" type="text" placeholder="e.g. Table A"></div>
    <div class="g2">
      <div class="fld"><label>Seats</label><input id="deSeats" type="number" min="1" max="12" value="1"></div>
      <div class="fld"><label>Columns</label><input id="deCols" type="number" min="1" max="8" value="1"></div>
    </div>
    <div class="sh-ft"><button class="btn" onclick="closeOv('ovDesk')">Cancel</button><button class="btn pri" onclick="subDesk()">Save</button></div>
  </div>
</div>

<div class="toast" id="toastEl"></div>

<script>
// ── CONSTANTS ──────────────────────────────────────────────────────
const PAL=['#FF3B30','#FF6B35','#FF9F0A','#FFD60A','#30D158','#34C3BE','#007AFF','#5856D6','#AF52DE','#FF2D55'];
const FT={
  single:{n:'Single Desk', s:'1 seat',  cols:1,rows:1,cnt:1, w:84, h:84, rnd:false},
  pair:  {n:'Pair Desks',  s:'2 seats', cols:2,rows:1,cnt:2, w:176,h:84, rnd:false},
  t2x2:  {n:'Group 2x2',  s:'4 seats', cols:2,rows:2,cnt:4, w:176,h:160,rnd:false},
  t2x3:  {n:'Group 2x3',  s:'6 seats', cols:3,rows:2,cnt:6, w:264,h:160,rnd:false},
  row4:  {n:'Row of 4',   s:'4 seats', cols:4,rows:1,cnt:4, w:348,h:84, rnd:false},
  rnd4:  {n:'Round (4)',  s:'4 seats', cols:2,rows:2,cnt:4, w:160,h:160,rnd:true},
  rnd6:  {n:'Round (6)',  s:'6 seats', cols:3,rows:2,cnt:6, w:210,h:210,rnd:true},
};
const FSVG={
  single:`<svg width="40" height="28"><rect x="4" y="3" width="32" height="22" rx="4" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.5"/></svg>`,
  pair:`<svg width="40" height="28"><rect x="1" y="4" width="17" height="20" rx="3" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.3"/><rect x="22" y="4" width="17" height="20" rx="3" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.3"/></svg>`,
  t2x2:`<svg width="40" height="28"><rect x="1" y="1" width="17" height="12" rx="2.5" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.3"/><rect x="22" y="1" width="17" height="12" rx="2.5" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.3"/><rect x="1" y="15" width="17" height="12" rx="2.5" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.3"/><rect x="22" y="15" width="17" height="12" rx="2.5" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.3"/></svg>`,
  t2x3:`<svg width="40" height="28"><rect x="1" y="1" width="11" height="12" rx="2" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.2"/><rect x="15" y="1" width="11" height="12" rx="2" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.2"/><rect x="28" y="1" width="11" height="12" rx="2" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.2"/><rect x="1" y="15" width="11" height="12" rx="2" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.2"/><rect x="15" y="15" width="11" height="12" rx="2" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.2"/><rect x="28" y="15" width="11" height="12" rx="2" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.2"/></svg>`,
  row4:`<svg width="40" height="28"><rect x="1" y="7" width="7" height="14" rx="2" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.2"/><rect x="11" y="7" width="7" height="14" rx="2" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.2"/><rect x="22" y="7" width="7" height="14" rx="2" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.2"/><rect x="32" y="7" width="7" height="14" rx="2" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.2"/></svg>`,
  rnd4:`<svg width="40" height="28"><circle cx="20" cy="14" r="12" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.5"/><circle cx="20" cy="14" r="4.5" fill="#E0E0EC" stroke="#C7C7D4" stroke-width="1"/></svg>`,
  rnd6:`<svg width="40" height="28"><circle cx="20" cy="14" r="12" fill="#EEEEF4" stroke="#C7C7D4" stroke-width="1.5"/><circle cx="20" cy="14" r="5" fill="#E0E0EC" stroke="#C7C7D4" stroke-width="1"/></svg>`,
};

// ── STATE ──────────────────────────────────────────────────────────
var classes=[], activeId=null;
var uStack=[], rStack=[];
var tool='select', sc=1, ox=0, oy=0;
var isPan=false, panO=null;
var movD=null, resD=null, selId=null;
var dragStuId=null, dragFromSeat=null;
var csvNames=[], pickedClr=PAL[6], editDeskId=null;

// ── HELPERS ────────────────────────────────────────────────────────
function uid(){return Math.random().toString(36).slice(2,9)}
function snapV(v){return Math.round(v/8)*8}
function C(){return classes.find(function(c){return c.id===activeId})}
function sname(n){var p=n.trim().split(' ');return p.length<2?p[0]:p[0]+' '+p[p.length-1][0]+'.'}
function h2r(h){return{r:parseInt(h.slice(1,3),16),g:parseInt(h.slice(3,5),16),b:parseInt(h.slice(5,7),16)}}

// ── PERSIST & UNDO ─────────────────────────────────────────────────
function persist(){try{localStorage.setItem('cp6',JSON.stringify({classes:classes,activeId:activeId}))}catch(e){}}
function hydrate(){try{var d=JSON.parse(localStorage.getItem('cp6')||'{}');if(d.classes)classes=d.classes;if(d.activeId)activeId=d.activeId}catch(e){}}
function pushState(){
  uStack.push(JSON.stringify({classes:classes,activeId:activeId}));
  if(uStack.length>60)uStack.shift();
  rStack=[];
  document.getElementById('undoN').textContent=uStack.length>1?'('+( uStack.length-1)+')':'';
  persist();
}
function doUndo(){
  if(uStack.length<2)return;
  rStack.push(uStack.pop());
  var s=JSON.parse(uStack[uStack.length-1]);
  classes=s.classes;activeId=s.activeId;
  document.getElementById('undoN').textContent=uStack.length>1?'('+(uStack.length-1)+')':'';
  renderAll();
}
function doRedo(){
  if(!rStack.length)return;
  var s=rStack.pop();uStack.push(s);
  var d=JSON.parse(s);classes=d.classes;activeId=d.activeId;renderAll();
}

// ── TABS ───────────────────────────────────────────────────────────
function renderTabs(){
  document.getElementById('tabsEl').innerHTML=classes.map(function(c){
    return '<div class="tab'+(c.id===activeId?' on':'')+'" onclick="setTab(\''+c.id+'\')">'
      +'<span>'+c.name+'</span>'
      +'<span class="tab-x" onclick="removeTab(\''+c.id+'\',event)">&#10005;</span>'
      +'</div>';
  }).join('');
}
function setTab(id){activeId=id;renderTabs();renderAll();}
function removeTab(id,e){
  e.stopPropagation();
  if(classes.length===1){toast('Need at least one class');return;}
  classes=classes.filter(function(c){return c.id!==id});
  if(activeId===id)activeId=classes[0].id;
  pushState();renderTabs();renderAll();
}
function subClass(){
  var name=document.getElementById('newCnEl').value.trim();if(!name)return;
  var c={id:uid(),name:name,roomLabel:name,desks:[],students:[],groups:[],conflicts:[]};
  classes.push(c);activeId=c.id;
  closeOv('ovNewClass');pushState();renderTabs();renderAll();toast('"'+name+'" created');
}

// ── FURNITURE PANEL ────────────────────────────────────────────────
function buildFurn(){
  document.getElementById('furnEl').innerHTML=Object.keys(FT).map(function(k){
    var v=FT[k];
    return '<div class="fi" draggable="true" id="fi_'+k+'">'
      +FSVG[k]
      +'<div class="fi-n">'+v.n+'</div>'
      +'<div class="fi-s">'+v.s+'</div>'
      +'</div>';
  }).join('');
  // Attach dragstart to each item
  Object.keys(FT).forEach(function(k){
    var el=document.getElementById('fi_'+k);
    el.addEventListener('dragstart',function(e){
      e.dataTransfer.effectAllowed='copy';
      e.dataTransfer.setData('text/plain','FURN:'+k);
    });
    el.addEventListener('dragend',function(e){
      // nothing needed — drop handler reads from dataTransfer
    });
  });
}

// ── CANVAS DROP ────────────────────────────────────────────────────
function handleDrop(e){
  e.preventDefault();e.stopPropagation();
  var data=e.dataTransfer.getData('text/plain');
  if(data && data.indexOf('FURN:')=== 0){
    var type=data.slice(5);
    var stageRect=document.getElementById('stageEl').getBoundingClientRect();
    var wx=(e.clientX-stageRect.left-ox)/sc;
    var wy=(e.clientY-stageRect.top-oy)/sc;
    placeDesk(type,wx,wy);
  } else if(data && data.indexOf('STU:')=== 0){
    // dropped on canvas but not on a seat — ignore
  }
}
function handleDragOver(e){
  e.preventDefault();
  e.dataTransfer.dropEffect='copy';
}
function placeDesk(type,wx,wy){
  var t=FT[type];if(!t){return;}
  var desk={
    id:uid(),type:type,
    x:snapV(Math.max(0,wx-t.w/2)),
    y:snapV(Math.max(80,wy-t.h/2)),
    w:t.w,h:t.h,cols:t.cols,rows:t.rows,
    seats:new Array(t.cnt).fill(null),
    rnd:t.rnd,label:''
  };
  C().desks.push(desk);
  pushState();renderCanvas();
  document.getElementById('emptyEl').style.display='none';
  toast('Desk added');
}

// Attach drop to stage and world
var stageEl=document.getElementById('stageEl');
var worldEl=document.getElementById('worldEl');
stageEl.addEventListener('dragover',handleDragOver);
stageEl.addEventListener('drop',handleDrop);
worldEl.addEventListener('dragover',handleDragOver);
worldEl.addEventListener('drop',handleDrop);

// ── CANVAS RENDER ──────────────────────────────────────────────────
function renderCanvas(){
  var world=document.getElementById('worldEl');
  var old=world.querySelectorAll('.desk');
  for(var i=0;i<old.length;i++)old[i].remove();
  var c=C();if(!c)return;
  document.getElementById('emptyEl').style.display=c.desks.length?'none':'';
  c.desks.forEach(function(d){mountDesk(d);});
  checkConflicts();
}

function mountDesk(desk){
  var c=C();
  var el=document.createElement('div');
  el.className='desk'+(desk.rnd?' round':'')+(selId===desk.id?' sel':'');
  el.id='dk_'+desk.id;
  el.style.left=desk.x+'px';el.style.top=desk.y+'px';
  el.style.width=desk.w+'px';el.style.height=desk.h+'px';

  // Context bar
  var bar=document.createElement('div');bar.className='dbar';
  bar.innerHTML='<button class="db" onclick="openEditDesk(\''+desk.id+'\')">Edit</button>'
    +'<div class="db-sep"></div>'
    +'<button class="db" onclick="dupeDesk(\''+desk.id+'\')">Copy</button>'
    +'<div class="db-sep"></div>'
    +'<button class="db red" onclick="delDesk(\''+desk.id+'\')">Remove</button>';
  el.appendChild(bar);

  // Seat grid
  var grid=document.createElement('div');grid.className='sgrid';
  grid.style.gridTemplateColumns='repeat('+desk.cols+',1fr)';
  grid.style.gridTemplateRows='repeat('+desk.rows+',1fr)';

  desk.seats.forEach(function(sid,i){
    var seat=document.createElement('div');
    seat.className='seat'+(sid?' filled':'');

    if(sid){
      var stu=null,grp=null;
      for(var j=0;j<c.students.length;j++)if(c.students[j].id===sid){stu=c.students[j];break;}
      if(stu&&stu.group)for(var j=0;j<c.groups.length;j++)if(c.groups[j].id===stu.group){grp=c.groups[j];break;}
      if(stu){
        var nm=document.createElement('div');nm.className='seat-n';nm.textContent=sname(stu.name);seat.appendChild(nm);
        if(grp){var b=document.createElement('div');b.className='seat-bar';b.style.background=grp.color;seat.appendChild(b);}
        // conflict pip
        var hasCf=false;
        for(var j=0;j<c.conflicts.length;j++){
          var cf=c.conflicts[j];
          if((cf[0]===sid||cf[1]===sid)&&desk.seats.some(function(s2){return s2&&s2!==sid&&(cf[0]===s2||cf[1]===s2);})){hasCf=true;break;}
        }
        if(hasCf){var pip=document.createElement('div');pip.className='seat-pip';seat.appendChild(pip);}
      }
      var xb=document.createElement('button');xb.className='seat-x';xb.innerHTML='&#10005;';
      xb.addEventListener('click',(function(deskId,idx){
        return function(ev){ev.stopPropagation();unassign(deskId,idx);};
      })(desk.id,i));
      seat.appendChild(xb);
      seat.setAttribute('draggable','true');
      seat.addEventListener('dragstart',(function(stuId,deskId,idx){
        return function(ev){
          dragStuId=stuId;dragFromSeat={did:deskId,idx:idx};
          ev.dataTransfer.effectAllowed='move';
          ev.dataTransfer.setData('text/plain','STU:'+stuId);
          ev.stopPropagation();
        };
      })(sid,desk.id,i));
    }

    seat.addEventListener('dragover',function(ev){ev.preventDefault();ev.stopPropagation();this.classList.add('hi');});
    seat.addEventListener('dragleave',function(){this.classList.remove('hi');});
    seat.addEventListener('drop',(function(deskId,idx){
      return function(ev){
        ev.preventDefault();ev.stopPropagation();this.classList.remove('hi');
        dropOnSeat(deskId,idx,ev);
      };
    })(desk.id,i));

    grid.appendChild(seat);
  });
  el.appendChild(grid);

  if(desk.label){
    var lbl=document.createElement('div');lbl.className='dlbl';lbl.textContent=desk.label;el.appendChild(lbl);
  }

  // Resize handle
  var rh=document.createElement('div');rh.className='rh';
  rh.innerHTML='<div class="rh-dot"></div>';
  rh.addEventListener('mousedown',(function(deskId){
    return function(ev){ev.stopPropagation();ev.preventDefault();startResize(ev,deskId);};
  })(desk.id));
  el.appendChild(rh);

  // Mousedown to move — capture on the desk element itself
  el.addEventListener('mousedown',(function(deskId){
    return function(ev){
      if(ev.target.closest('.dbar'))return;
      if(ev.target.closest('.rh'))return;
      if(ev.target.closest('.seat-x'))return;
      if(tool!=='select')return;
      ev.preventDefault();ev.stopPropagation();
      selId=deskId;refreshSel();
      startMove(ev,deskId);
    };
  })(desk.id));

  document.getElementById('worldEl').appendChild(el);
}

function refreshSel(){
  var desks=document.querySelectorAll('.desk');
  for(var i=0;i<desks.length;i++){
    var did=desks[i].id.slice(3);
    desks[i].classList.toggle('sel',did===selId);
    desks[i].style.zIndex=did===selId?20:10;
  }
}

// ── DESK CRUD ──────────────────────────────────────────────────────
function delDesk(id){
  C().desks=C().desks.filter(function(d){return d.id!==id;});
  if(selId===id)selId=null;
  pushState();renderAll();toast('Desk removed');
}
function dupeDesk(id){
  var src=null;for(var i=0;i<C().desks.length;i++)if(C().desks[i].id===id){src=C().desks[i];break;}
  var nd=JSON.parse(JSON.stringify(src));nd.id=uid();nd.x=src.x+20;nd.y=src.y+20;
  nd.seats=new Array(src.seats.length).fill(null);
  C().desks.push(nd);pushState();renderCanvas();toast('Duplicated');
}
function openEditDesk(id){
  editDeskId=id;
  var d=null;for(var i=0;i<C().desks.length;i++)if(C().desks[i].id===id){d=C().desks[i];break;}
  document.getElementById('deLbl').value=d.label||'';
  document.getElementById('deSeats').value=d.seats.length;
  document.getElementById('deCols').value=d.cols;
  openOv('ovDesk');
}
function subDesk(){
  var d=null;for(var i=0;i<C().desks.length;i++)if(C().desks[i].id===editDeskId){d=C().desks[i];break;}
  d.label=document.getElementById('deLbl').value.trim();
  var ns=Math.max(1,Math.min(12,parseInt(document.getElementById('deSeats').value)||1));
  var nc=Math.max(1,Math.min(8,parseInt(document.getElementById('deCols').value)||1));
  var old=d.seats.slice();
  d.seats=new Array(ns).fill(null).map(function(_,i){return old[i]||null;});
  d.cols=nc;d.rows=Math.ceil(ns/nc);
  closeOv('ovDesk');pushState();renderAll();toast('Desk updated');
}

// ── MOVE & RESIZE ──────────────────────────────────────────────────
function startMove(e,id){
  var d=null;for(var i=0;i<C().desks.length;i++)if(C().desks[i].id===id){d=C().desks[i];break;}
  if(!d)return;
  movD={id:id,sx:d.x,sy:d.y,mx:e.clientX,my:e.clientY};
  document.body.classList.add('dragging');
}
function startResize(e,id){
  var d=null;for(var i=0;i<C().desks.length;i++)if(C().desks[i].id===id){d=C().desks[i];break;}
  if(!d)return;
  resD={id:id,sw:d.w,sh:d.h,mx:e.clientX,my:e.clientY};
  document.body.classList.add('dragging');
}
document.addEventListener('mousemove',function(e){
  if(isPan&&panO){ox=e.clientX-panO.x;oy=e.clientY-panO.y;applyTx();return;}
  if(movD){
    var dx=(e.clientX-movD.mx)/sc,dy=(e.clientY-movD.my)/sc;
    var c=C();if(!c)return;
    var d=null;for(var i=0;i<c.desks.length;i++)if(c.desks[i].id===movD.id){d=c.desks[i];break;}
    if(!d)return;
    d.x=snapV(movD.sx+dx);d.y=snapV(movD.sy+dy);
    var el=document.getElementById('dk_'+d.id);
    if(el){el.style.left=d.x+'px';el.style.top=d.y+'px';}
    return;
  }
  if(resD){
    var dx=(e.clientX-resD.mx)/sc,dy=(e.clientY-resD.my)/sc;
    var c=C();if(!c)return;
    var d=null;for(var i=0;i<c.desks.length;i++)if(c.desks[i].id===resD.id){d=c.desks[i];break;}
    if(!d)return;
    d.w=Math.max(60,snapV(resD.sw+dx));d.h=Math.max(60,snapV(resD.sh+dy));
    var el=document.getElementById('dk_'+d.id);
    if(el){el.style.width=d.w+'px';el.style.height=d.h+'px';}
  }
});
document.addEventListener('mouseup',function(e){
  if(isPan){isPan=false;panO=null;stageEl.style.cursor=tool==='pan'?'grab':'';}
  var changed=movD||resD;
  movD=null;resD=null;
  document.body.classList.remove('dragging');
  if(changed)pushState();
});
stageEl.addEventListener('mousedown',function(e){
  if(tool==='pan'){isPan=true;panO={x:e.clientX-ox,y:e.clientY-oy};stageEl.style.cursor='grabbing';e.preventDefault();return;}
  if(!e.target.closest('.desk')){selId=null;refreshSel();}
});

// ── ZOOM ───────────────────────────────────────────────────────────
function doZoom(d){sc=Math.min(2.5,Math.max(.2,sc+d));applyTx();document.getElementById('zoomLbl').textContent=Math.round(sc*100)+'%';}
function applyTx(){document.getElementById('worldEl').style.transform='translate('+ox+'px,'+oy+'px) scale('+sc+')';}
function resetView(){sc=1;ox=0;oy=0;applyTx();document.getElementById('zoomLbl').textContent='100%';}
stageEl.addEventListener('wheel',function(e){e.preventDefault();doZoom(e.deltaY<0?.07:-.07);},{passive:false});

// ── TOOL ───────────────────────────────────────────────────────────
function setTool(t){
  tool=t;
  ['select','pan'].forEach(function(n){var b=document.getElementById('tool-'+n);if(b)b.classList.remove('on');});
  var btn=document.getElementById('tool-'+t);if(btn)btn.classList.add('on');
  stageEl.style.cursor=t==='pan'?'grab':'';
}

// ── STUDENTS ───────────────────────────────────────────────────────
function dropOnSeat(deskId,idx,ev){
  var data=ev.dataTransfer.getData('text/plain');
  var sid=dragStuId;
  if(!sid&&data&&data.indexOf('STU:')===0)sid=data.slice(4);
  if(!sid)return;
  var c=C();
  if(dragFromSeat){
    var fd=null;for(var i=0;i<c.desks.length;i++)if(c.desks[i].id===dragFromSeat.did){fd=c.desks[i];break;}
    if(fd){
      var displaced=fd.seats[dragFromSeat.idx];
      fd.seats[dragFromSeat.idx]=null;
      var td=null;for(var i=0;i<c.desks.length;i++)if(c.desks[i].id===deskId){td=c.desks[i];break;}
      if(td&&td.seats[idx]&&displaced!==null)fd.seats[dragFromSeat.idx]=td.seats[idx];
    }
  } else {
    c.desks.forEach(function(d){d.seats=d.seats.map(function(s){return s===sid?null:s;});});
  }
  var td=null;for(var i=0;i<c.desks.length;i++)if(c.desks[i].id===deskId){td=c.desks[i];break;}
  if(td)td.seats[idx]=sid;
  dragStuId=null;dragFromSeat=null;
  pushState();renderAll();
}
function unassign(deskId,idx){
  var d=null;for(var i=0;i<C().desks.length;i++)if(C().desks[i].id===deskId){d=C().desks[i];break;}
  if(d)d.seats[idx]=null;
  pushState();renderAll();toast('Unassigned');
}

// ── ROSTER ─────────────────────────────────────────────────────────
function renderRoster(){
  var c=C();if(!c)return;
  var q=document.getElementById('srch').value.toLowerCase();
  var seated={};
  c.desks.forEach(function(d){d.seats.forEach(function(s){if(s)seated[s]=true;});});
  var vis=c.students.filter(function(s){return s.name.toLowerCase().indexOf(q)>=0;});
  document.getElementById('metaEl').textContent=c.students.length+' student'+(c.students.length!==1?'s':'')+' \u00b7 '+Object.keys(seated).length+' seated';
  document.getElementById('rosterEl').innerHTML=vis.map(function(s){
    var grp=null;if(s.group)for(var i=0;i<c.groups.length;i++)if(c.groups[i].id===s.group){grp=c.groups[i];break;}
    var cf=c.conflicts.some(function(p){return p[0]===s.id||p[1]===s.id;});
    var init=s.name.trim().split(' ').map(function(p){return p[0];}).slice(0,2).join('').toUpperCase();
    return '<div class="stu'+(seated[s.id]?' seated':'')+(cf?' flagged':'')+'"'
      +' draggable="true"'
      +' ondragstart="dragStuId=\''+s.id+'\';dragFromSeat=null;event.dataTransfer.effectAllowed=\'move\';event.dataTransfer.setData(\'text/plain\',\'STU:'+s.id+'\')"'
      +' title="'+s.name+'">'
      +'<div class="av" style="'+(grp?'background:'+grp.color+'22;color:'+grp.color:'')+'">'
      +init+'</div>'
      +'<span class="sn">'+s.name+'</span>'
      +(grp?'<div class="dot" style="background:'+grp.color+'"></div>':'')
      +(cf?'<div class="dot" style="background:var(--orange)"></div>':'')
      +'</div>';
  }).join('');
}

// ── IMPORT ─────────────────────────────────────────────────────────
function swTab(t){
  document.querySelectorAll('.seg .segb').forEach(function(b,i){b.classList.toggle('on',i===(t==='text'?0:1));});
  document.getElementById('pane-text').classList.toggle('on',t==='text');
  document.getElementById('pane-csv').classList.toggle('on',t==='csv');
}
function doCSV(file){
  if(!file)return;
  var r=new FileReader();
  r.onload=function(ev){
    var lines=ev.target.result.split('\n').map(function(l){return l.trim();}).filter(Boolean);
    var st=0;if(lines[0]&&/name|student/i.test(lines[0]))st=1;
    csvNames=lines.slice(st).map(function(l){return l.split(',')[0].replace(/"/g,'').trim();}).filter(Boolean);
    document.getElementById('csvPrev').textContent='Found '+csvNames.length+' names \u2014 '+csvNames.slice(0,4).join(', ')+(csvNames.length>4?'\u2026':'');
  };r.readAsText(file);
}
function doImport(){
  var c=C();
  var isText=document.getElementById('pane-text').classList.contains('on');
  var names=isText?document.getElementById('imTA').value.split('\n').map(function(n){return n.trim();}).filter(Boolean):csvNames;
  if(!names.length){toast('No names found');return;}
  if(document.getElementById('replCk').checked){c.students=[];c.desks.forEach(function(d){d.seats=d.seats.map(function(){return null;});});}
  var ex={};c.students.forEach(function(s){ex[s.name.toLowerCase()]=true;});
  var added=0;
  names.forEach(function(name){if(!ex[name.toLowerCase()]){c.students.push({id:uid(),name:name,group:null});added++;}});
  closeOv('ovImport');pushState();renderAll();toast('Imported '+added+' student'+(added!==1?'s':''));
}
function openAddStu(){
  var sel=document.getElementById('newStuGrp');
  sel.innerHTML='<option value="">No group</option>'+(C()&&C().groups||[]).map(function(g){return '<option value="'+g.id+'">'+g.name+'</option>';}).join('');
  document.getElementById('newStuEl').value='';
  document.getElementById('ovAddStu').classList.add('open');
  setTimeout(function(){document.getElementById('newStuEl').focus();},120);
}
function subStu(){
  var name=document.getElementById('newStuEl').value.trim();if(!name)return;
  C().students.push({id:uid(),name:name,group:document.getElementById('newStuGrp').value||null});
  closeOv('ovAddStu');pushState();renderAll();toast('Added '+name);
}

// ── RANDOMIZE / CLEAR ──────────────────────────────────────────────
function doRand(){
  var c=C();
  c.desks.forEach(function(d){d.seats=d.seats.map(function(){return null;});});
  var slots=[];c.desks.forEach(function(d){d.seats.forEach(function(_,i){slots.push({did:d.id,idx:i});});});
  var stus=c.students.slice();
  for(var i=stus.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1));var t=stus[i];stus[i]=stus[j];stus[j]=t;}
  stus.forEach(function(s,i){
    if(i<slots.length){
      var d=null;for(var j=0;j<c.desks.length;j++)if(c.desks[j].id===slots[i].did){d=c.desks[j];break;}
      if(d)d.seats[slots[i].idx]=s.id;
    }
  });
  pushState();renderAll();toast('Seats randomized!');
}
function doClear(){
  if(!confirm('Clear all seat assignments?'))return;
  C().desks.forEach(function(d){d.seats=d.seats.map(function(){return null;});});
  pushState();renderAll();toast('Seats cleared');
}

// ── GROUPS ─────────────────────────────────────────────────────────
function openGrp(){
  document.getElementById('clrsEl').innerHTML=PAL.map(function(c,i){
    return '<div class="clr'+(i===6?' on':'')+'" style="background:'+c+'" onclick="pickedClr=\''+c+'\';document.querySelectorAll(\'.clr\').forEach(function(e){e.classList.remove(\'on\')});this.classList.add(\'on\')"></div>';
  }).join('');
  pickedClr=PAL[6];document.getElementById('newGnEl').value='';
  document.getElementById('ovGrp').classList.add('open');
}
function subGrp(){
  var name=document.getElementById('newGnEl').value.trim();if(!name)return;
  C().groups.push({id:uid(),name:name,color:pickedClr});
  closeOv('ovGrp');pushState();renderAll();toast('Group "'+name+'" created');
}
function delGrp(id){
  var c=C();c.groups=c.groups.filter(function(g){return g.id!==id;});
  c.students.forEach(function(s){if(s.group===id)s.group=null;});
  pushState();renderAll();
}

// ── CONFLICTS ──────────────────────────────────────────────────────
function openCf(){
  var c=C();
  var opts=c.students.map(function(s){return '<option value="'+s.id+'">'+s.name+'</option>';}).join('');
  document.getElementById('cfA').innerHTML=opts;
  document.getElementById('cfB').innerHTML=opts;
  document.getElementById('ovCf').classList.add('open');
}
function subCf(){
  var a=document.getElementById('cfA').value,b=document.getElementById('cfB').value;
  if(!a||!b||a===b){toast('Select two different students');return;}
  var c=C();
  if(c.conflicts.some(function(p){return(p[0]===a&&p[1]===b)||(p[0]===b&&p[1]===a);})){toast('Already flagged');return;}
  c.conflicts.push([a,b]);closeOv('ovCf');pushState();renderAll();toast('Conflict flagged');
}
function delCf(a,b){
  C().conflicts=C().conflicts.filter(function(p){return!((p[0]===a&&p[1]===b)||(p[0]===b&&p[1]===a));});
  pushState();renderAll();
}
function checkConflicts(){
  var c=C();if(!c)return;
  c.desks.forEach(function(d){
    var el=document.getElementById('dk_'+d.id);if(!el)return;
    var seated=d.seats.filter(Boolean);
    var hit=c.conflicts.some(function(p){return seated.indexOf(p[0])>=0&&seated.indexOf(p[1])>=0;});
    el.classList.toggle('conflict',hit);
  });
}

// ── RIGHT PANEL ────────────────────────────────────────────────────
function renderPanel(){
  var c=C();if(!c)return;
  var seated={};c.desks.forEach(function(d){d.seats.forEach(function(s){if(s)seated[s]=true;});});
  var seatCount=Object.keys(seated).length;
  var total=c.desks.reduce(function(a,d){return a+d.seats.length;},0);
  var pct=c.students.length?Math.round(seatCount/c.students.length*100):0;
  document.getElementById('pbar').style.width=pct+'%';
  document.getElementById('statsEl').innerHTML=
    '<div class="sr"><span class="sl">Students</span><span class="sv">'+c.students.length+'</span></div>'
    +'<div class="sr"><span class="sl">Seated</span><span class="sv">'+seatCount+' / '+c.students.length+'</span></div>'
    +'<div class="sr"><span class="sl">Available seats</span><span class="sv">'+total+'</span></div>'
    +'<div class="sr"><span class="sl">Desks</span><span class="sv">'+c.desks.length+'</span></div>'
    +(c.conflicts.length?'<div class="sr"><span class="sl" style="color:var(--orange)">Conflicts</span><span class="sv" style="color:var(--orange)">'+c.conflicts.length+'</span></div>':'');

  document.getElementById('grpsEl').innerHTML=c.groups.length
    ?c.groups.map(function(g){
        var cnt=c.students.filter(function(s){return s.group===g.id;}).length;
        return '<div class="gi"><div class="gd" style="background:'+g.color+'"></div>'
          +'<span class="gn">'+g.name+'</span><span class="gc">'+cnt+'</span>'
          +'<span class="gdel" onclick="delGrp(\''+g.id+'\')">&#10005;</span></div>';
      }).join('')
    :'<div class="noitem">No groups yet</div>';

  document.getElementById('cfEl').innerHTML=c.conflicts.length
    ?c.conflicts.map(function(p){
        var sA=null,sB=null;
        for(var i=0;i<c.students.length;i++){if(c.students[i].id===p[0])sA=c.students[i];if(c.students[i].id===p[1])sB=c.students[i];}
        if(!sA||!sB)return'';
        return '<div class="cfi"><div class="dot" style="background:var(--orange)"></div>'
          +sname(sA.name)+' \u2194 '+sname(sB.name)
          +'<span class="cdel" onclick="delCf(\''+p[0]+'\',\''+p[1]+'\')">&#10005;</span></div>';
      }).join('')
    :'<div class="noitem">No conflicts flagged</div>';
}

// ── ROOM LABEL ─────────────────────────────────────────────────────
document.getElementById('roomEl').addEventListener('input',function(){
  var c=C();if(!c)return;c.roomLabel=this.value;c.name=this.value;renderTabs();persist();
});

// ── OVERLAYS ───────────────────────────────────────────────────────
function openOv(id){
  if(id==='ovAddStu'){openAddStu();return;}
  if(id==='ovGrp'){openGrp();return;}
  if(id==='ovCf'){openCf();return;}
  if(id==='ovImport'){csvNames=[];document.getElementById('csvPrev').textContent='';document.getElementById('imTA').value='';}
  if(id==='ovNewClass'){
    document.getElementById('newCnEl').value='';
    document.getElementById(id).classList.add('open');
    setTimeout(function(){document.getElementById('newCnEl').focus();},120);return;
  }
  document.getElementById(id).classList.add('open');
}
function closeOv(id){document.getElementById(id).classList.remove('open');}
document.querySelectorAll('.ov').forEach(function(o){
  o.addEventListener('mousedown',function(e){if(e.target===o)o.classList.remove('open');});
});

// ── TOAST ──────────────────────────────────────────────────────────
var _tt;
function toast(msg){
  var el=document.getElementById('toastEl');el.textContent=msg;el.classList.add('show');
  clearTimeout(_tt);_tt=setTimeout(function(){el.classList.remove('show');},2500);
}

// ── PDF EXPORT ─────────────────────────────────────────────────────
function doPDF(){
  var c=C();if(!c||!c.desks.length){toast('No desks to export');return;}
  var seated={};c.desks.forEach(function(d){d.seats.forEach(function(s){if(s)seated[s]=true;});});
  var unseated=c.students.filter(function(s){return!seated[s.id];});
  var mx=9999,my=9999,Mx=0,My=0;
  c.desks.forEach(function(d){mx=Math.min(mx,d.x);my=Math.min(my,d.y);Mx=Math.max(Mx,d.x+d.w);My=Math.max(My,d.y+d.h);});
  var pad=30,cW=Mx-mx+pad*2,cH=My-my+pad*2;
  var sc2=Math.min(900/cW,540/cH,1);
  var deskHTML='';
  c.desks.forEach(function(desk){
    var dx=(desk.x-mx+pad)*sc2,dy=(desk.y-my+pad)*sc2,dw=desk.w*sc2,dh=desk.h*sc2;
    var br=desk.rnd?'50%':'8px';
    var sw=(dw-14)/desk.cols-3,sh=(dh-14)/desk.rows-3;
    var seatsH='';
    desk.seats.forEach(function(sid,i){
      var col=i%desk.cols,row=Math.floor(i/desk.cols);
      var sx=7+col*(sw+3),sy=7+row*(sh+3);
      var stu=null;if(sid)for(var j=0;j<c.students.length;j++)if(c.students[j].id===sid){stu=c.students[j];break;}
      var grp=null;if(stu&&stu.group)for(var j=0;j<c.groups.length;j++)if(c.groups[j].id===stu.group){grp=c.groups[j];break;}
      var bg=grp?grp.color+'18':'#F8F8FA',bc=grp?grp.color+'44':'#ddd';
      seatsH+='<div style="position:absolute;left:'+sx+'px;top:'+sy+'px;width:'+sw+'px;height:'+sh+'px;background:'+(stu?bg:'#F8F8FA')+';border:1px solid '+bc+';border-radius:5px;display:flex;align-items:center;justify-content:center;flex-direction:column;overflow:hidden">'
        +(stu?'<div style="font-size:'+Math.min(sw/7,sh/3,9)+'px;font-weight:700;text-align:center;padding:2px;line-height:1.2">'+sname(stu.name)+'</div>'+(grp?'<div style="position:absolute;bottom:0;left:0;right:0;height:2.5px;background:'+grp.color+'"></div>':''):'')
        +'</div>';
    });
    deskHTML+='<div style="position:absolute;left:'+dx+'px;top:'+dy+'px;width:'+dw+'px;height:'+dh+'px;background:#fff;border:1.5px solid #ddd;border-radius:'+br+';box-shadow:0 1px 4px rgba(0,0,0,.1)">'+seatsH+(desk.label?'<div style="position:absolute;bottom:-16px;left:50%;transform:translateX(-50%);font-size:9px;color:#aaa;white-space:nowrap">'+desk.label+'</div>':'')+'</div>';
  });
  var html='<!DOCTYPE html><html><head><meta charset="UTF-8"><title>'+(c.roomLabel||c.name)+' Seating</title>'
    +'<style>*{box-sizing:border-box;margin:0;padding:0}body{font-family:-apple-system,BlinkMacSystemFont,\'Segoe UI\',Arial,sans-serif;padding:24px;color:#1c1c1e;background:#fff}@media print{body{padding:12px}@page{margin:8mm}}</style>'
    +'</head><body>'
    +'<div style="display:flex;justify-content:space-between;margin-bottom:16px;border-bottom:2px solid #007AFF;padding-bottom:10px">'
    +'<div><div style="font-size:20px;font-weight:700">ClassPlan</div><div style="font-size:13px;color:#888;margin-top:2px">'+(c.roomLabel||c.name)+'</div></div>'
    +'<div style="text-align:right;font-size:12px;color:#aaa"><div>'+new Date().toLocaleDateString()+'</div><div>'+Object.keys(seated).length+' / '+c.students.length+' seated</div></div>'
    +'</div>'
    +'<div style="position:relative;width:'+(cW*sc2)+'px;height:'+(cH*sc2)+'px;margin:0 auto">'+deskHTML+'</div>';
  if(c.groups.length){html+='<div style="margin-top:12px;display:flex;gap:12px;flex-wrap:wrap">'+c.groups.map(function(g){return'<div style="display:flex;align-items:center;gap:5px;font-size:11px"><div style="width:10px;height:10px;border-radius:50%;background:'+g.color+'"></div>'+g.name+'</div>';}).join('')+'</div>';}
  if(unseated.length){html+='<div style="margin-top:16px;padding-top:14px;border-top:1px solid #eee"><div style="font-size:11px;font-weight:700;color:#aaa;letter-spacing:.06em;text-transform:uppercase;margin-bottom:8px">Unseated ('+unseated.length+')</div><div style="display:flex;flex-wrap:wrap;gap:6px">'+unseated.map(function(s){return'<span style="font-size:11px;padding:3px 8px;background:#f5f5f7;border-radius:99px">'+s.name+'</span>';}).join('')+'</div></div>';}
  html+='<script>window.onload=function(){window.print();};<\/script></body></html>';
  var w=window.open('','_blank','width=1000,height=700');
  if(w){w.document.write(html);w.document.close();}else{toast('Allow popups to export PDF');}
}

// ── KEYBOARD ───────────────────────────────────────────────────────
document.addEventListener('keydown',function(e){
  var t=e.target.tagName;
  if(t==='INPUT'||t==='TEXTAREA'||t==='SELECT')return;
  if((e.metaKey||e.ctrlKey)&&!e.shiftKey&&e.key==='z'){e.preventDefault();doUndo();}
  if((e.metaKey||e.ctrlKey)&&(e.key==='y'||(e.shiftKey&&e.key==='z'))){e.preventDefault();doRedo();}
  if((e.key==='Delete'||e.key==='Backspace')&&selId)delDesk(selId);
  if(e.key==='Escape'){
    selId=null;refreshSel();
    document.querySelectorAll('.ov.open').forEach(function(o){o.classList.remove('open');});
  }
  if(e.key==='v'||e.key==='V')setTool('select');
  if(e.key==='h'||e.key==='H')setTool('pan');
});

// ── WIRE BUTTONS ───────────────────────────────────────────────────
document.getElementById('btnNewTab').addEventListener('click',function(){openOv('ovNewClass');});
document.getElementById('btnImport').addEventListener('click',function(){openOv('ovImport');});
document.getElementById('btnPDF').addEventListener('click',doPDF);
document.getElementById('btnAddStu').addEventListener('click',function(){openOv('ovAddStu');});
document.getElementById('btnAddGrp').addEventListener('click',function(){openOv('ovGrp');});
document.getElementById('btnAddCf').addEventListener('click',function(){openOv('ovCf');});
document.getElementById('srch').addEventListener('input',renderRoster);

// ── RENDER ALL ─────────────────────────────────────────────────────
function renderAll(){
  renderCanvas();renderRoster();renderPanel();
  var c=C();if(c)document.getElementById('roomEl').value=c.roomLabel||c.name;
}

// ── BOOT ───────────────────────────────────────────────────────────
(function(){
  hydrate();
  if(!classes.length){var def={id:uid(),name:'Period 1',roomLabel:'Period 1',desks:[],students:[],groups:[],conflicts:[]};classes=[def];activeId=def.id;}
  if(!activeId||!classes.find(function(c){return c.id===activeId;}))activeId=classes[0].id;
  uStack=[JSON.stringify({classes:classes,activeId:activeId})];
  buildFurn();renderTabs();renderAll();
})();
</script>
</body>
</html>
