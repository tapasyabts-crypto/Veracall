<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VeraCall — Standalone App Prototype</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700;9..144,900&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --navy-950:#0a121d;
    --navy-900:#0e1826;
    --navy-800:#141f30;
    --navy-700:#1b2a3f;
    --line:rgba(255,255,255,0.08);
    --line-2:rgba(255,255,255,0.14);
    --teal:#2ec4b6;
    --teal-dim:#1c8c81;
    --alert:#e85d4b;
    --amber:#e0a339;
    --ink:#eef1f5;
    --muted:#8b95a5;
    --muted-2:#5c6678;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:#e9e6dc;
    font-family:'Inter',sans-serif;
    color:var(--ink);
    -webkit-font-smoothing:antialiased;
    display:flex;
    align-items:center;
    justify-content:center;
    min-height:100vh;
    padding:32px 16px;
  }
  h1,h2,h3{font-family:'Fraunces',serif; margin:0; letter-spacing:-0.01em;}

  /* ================= PHONE FRAME ================= */
  .device{
    width:360px;
    height:760px;
    background:#0a0f17;
    border-radius:46px;
    border:9px solid #171f2c;
    box-shadow:0 50px 100px -30px rgba(10,15,20,0.5), 0 0 0 1px rgba(255,255,255,0.04);
    position:relative;
    overflow:hidden;
  }
  .notch{
    position:absolute; top:9px; left:50%; transform:translateX(-50%);
    width:120px; height:22px; background:#0a0f17; border-radius:0 0 16px 16px; z-index:50;
  }
  .statusbar{
    height:40px;
    display:flex; align-items:center; justify-content:space-between;
    padding:0 22px;
    font-family:'JetBrains Mono',monospace;
    font-size:12px;
    color:#dfe4ea;
    background:var(--navy-950);
  }
  .screen{
    position:absolute; inset:0; top:40px;
    background:var(--navy-950);
    display:none;
    flex-direction:column;
    overflow-y:auto;
  }
  .screen.active{display:flex;}
  .screen::-webkit-scrollbar{display:none;}

  /* ================= APP HEADER (VeraCall dashboard) ================= */
  .dash-header{
    padding:20px 20px 16px;
    flex-shrink:0;
  }
  .dash-top{display:flex; align-items:center; justify-content:space-between; margin-bottom:18px;}
  .dash-brand{display:flex; align-items:center; gap:10px;}
  .dash-logo{
    width:32px;height:32px;border-radius:9px;
    background:linear-gradient(135deg, var(--teal), var(--teal-dim));
    display:flex;align-items:center;justify-content:center;
    font-family:'Fraunces',serif; font-weight:800; font-size:15px; color:var(--navy-950);
  }
  .dash-name{font-family:'Fraunces',serif; font-weight:700; font-size:19px;}
  .protected-pill{
    display:flex; align-items:center; gap:6px;
    font-size:11.5px; font-weight:600;
    padding:5px 10px; border-radius:999px;
    transition:all .2s ease;
  }
  .protected-pill.on{
    background:rgba(46,196,182,0.14);
    border:1px solid rgba(46,196,182,0.4);
    color:var(--teal);
  }
  .protected-pill.off{
    background:rgba(139,149,165,0.12);
    border:1px solid var(--line-2);
    color:var(--muted);
  }
  .protected-pill .dot{width:6px;height:6px;border-radius:50%;background:currentColor;}

  .status-banner{
    border-radius:14px;
    padding:14px 16px;
    display:flex; align-items:center; gap:12px;
    transition:all .2s ease;
  }
  .status-banner.off{background:rgba(224,163,57,0.1); border:1px solid rgba(224,163,57,0.3);}
  .status-banner.on{background:rgba(46,196,182,0.1); border:1px solid rgba(46,196,182,0.3);}
  .status-icon{font-size:18px; flex-shrink:0;}
  .status-text strong{display:block; font-size:13px; margin-bottom:1px;}
  .status-text span{font-size:11.5px; color:var(--muted);}

  /* ================= ICON ROW ================= */
  .icon-row{
    display:flex;
    gap:16px;
    padding:18px 20px 6px;
    overflow-x:auto;
    flex-shrink:0;
  }
  .icon-chip{
    display:flex; flex-direction:column; align-items:center; gap:7px;
    min-width:62px;
    cursor:pointer;
    position:relative;
  }
  .icon-circle{
    width:48px;height:48px;
    border-radius:14px;
    display:flex;align-items:center;justify-content:center;
    font-size:19px;
    background:var(--navy-800);
    border:1px solid var(--line);
    transition:transform .15s ease, border-color .15s ease;
  }
  .icon-chip:hover .icon-circle{transform:translateY(-2px); border-color:var(--line-2);}
  .icon-chip.priority .icon-circle{
    background:linear-gradient(135deg, rgba(224,163,57,0.22), rgba(224,163,57,0.08));
    border-color:rgba(224,163,57,0.4);
    color:var(--amber);
  }
  .icon-chip.priority.enabled .icon-circle{
    background:linear-gradient(135deg, var(--teal), var(--teal-dim));
    border-color:transparent;
    color:var(--navy-950);
  }
  .icon-label{font-size:10px; color:var(--muted); text-align:center; line-height:1.25; max-width:64px;}
  .pulse-dot{
    position:absolute; top:-3px; right:0px;
    width:9px;height:9px;border-radius:50%;
    background:var(--alert);
    border:2px solid var(--navy-950);
  }

  .section-label{
    padding:18px 20px 8px;
    font-family:'JetBrains Mono',monospace;
    font-size:10.5px;
    letter-spacing:0.1em;
    text-transform:uppercase;
    color:var(--muted-2);
    flex-shrink:0;
  }
  .activity-list{padding:0 20px 18px;}
  .activity-row{
    display:flex; align-items:center; gap:12px;
    padding:12px 0;
    border-bottom:1px solid var(--line);
  }
  .activity-avatar{
    width:40px;height:40px;border-radius:50%;
    background:var(--navy-700);
    display:flex;align-items:center;justify-content:center;
    font-size:16px;
    flex-shrink:0;
  }
  .activity-avatar.flagged{background:rgba(232,93,75,0.16);}
  .activity-info{flex-grow:1;}
  .activity-name{font-size:13.5px; font-weight:600;}
  .activity-meta{font-size:11.5px; color:var(--muted); margin-top:2px;}
  .flag-tag{
    display:inline-flex; align-items:center; gap:4px;
    background:rgba(232,93,75,0.14);
    color:var(--alert);
    font-size:9.5px; font-weight:700;
    padding:2px 7px; border-radius:6px;
    margin-left:6px;
    font-family:'JetBrains Mono',monospace;
  }
  .activity-time{font-size:11px; color:var(--muted-2); font-family:'JetBrains Mono',monospace; flex-shrink:0;}

  /* ================= PERMISSION SCREEN ================= */
  .app-subheader{
    padding:16px 20px;
    display:flex; align-items:center; gap:12px;
    border-bottom:1px solid var(--line);
    flex-shrink:0;
  }
  .back-btn{
    width:32px;height:32px;border-radius:50%;
    background:var(--navy-800); border:1px solid var(--line);
    display:flex;align-items:center;justify-content:center;
    cursor:pointer; color:#cbd3df; font-size:14px;
  }
  .app-subheader h3{font-size:15.5px; font-weight:600;}

  .perm-hero{padding:34px 26px 8px; text-align:center;}
  .perm-icon{
    width:70px;height:70px;
    margin:0 auto 20px;
    border-radius:19px;
    background:linear-gradient(135deg, var(--amber), #b57c1f);
    display:flex;align-items:center;justify-content:center;
    font-size:30px;
    box-shadow:0 0 0 8px rgba(224,163,57,0.1);
  }
  .perm-icon.on{
    background:linear-gradient(135deg, var(--teal), var(--teal-dim));
    box-shadow:0 0 0 8px rgba(46,196,182,0.1);
  }
  .perm-hero h2{font-size:21px; font-weight:600; margin-bottom:10px;}
  .perm-hero p{font-size:13px; color:var(--muted); line-height:1.6; max-width:270px; margin:0 auto;}

  .perm-list{padding:24px 22px; flex-grow:1;}
  .perm-item{display:flex; gap:14px; padding:15px 0; border-top:1px solid var(--line);}
  .perm-item:first-child{border-top:none;}
  .perm-item-icon{
    width:36px;height:36px;border-radius:10px;
    background:var(--navy-800); border:1px solid var(--line);
    display:flex;align-items:center;justify-content:center;
    font-size:15px; flex-shrink:0;
  }
  .perm-item h4{font-size:13px; font-weight:600; margin-bottom:3px;}
  .perm-item p{font-size:11.5px; color:var(--muted); line-height:1.5; margin:0;}

  .toggle-row{
    margin:0 22px 18px;
    padding:16px;
    background:var(--navy-800);
    border:1px solid var(--line);
    border-radius:14px;
    display:flex; align-items:center; justify-content:space-between;
  }
  .toggle-text strong{display:block; font-size:13.5px; margin-bottom:2px;}
  .toggle-text span{font-size:11.5px; color:var(--muted);}
  .switch{
    width:46px; height:26px; border-radius:999px;
    background:var(--navy-700); border:1px solid var(--line-2);
    position:relative; cursor:pointer; transition:background .2s ease; flex-shrink:0;
  }
  .switch.on{background:var(--teal-dim); border-color:var(--teal);}
  .switch-knob{width:20px;height:20px;border-radius:50%;background:#fff;position:absolute;top:2px;left:2px;transition:transform .2s ease;}
  .switch.on .switch-knob{transform:translateX(20px);}

  .perm-note{
    margin:0 22px 22px;
    font-size:11px;
    color:var(--muted-2);
    line-height:1.6;
    text-align:center;
  }
  .perm-actions{padding:0 22px 26px; margin-top:auto; flex-shrink:0;}

  .btn{
    width:100%; padding:14px; border-radius:12px; border:none;
    font-family:'Inter',sans-serif; font-weight:700; font-size:14px; cursor:pointer; text-align:center;
  }
  .btn-primary{background:var(--teal); color:var(--navy-950);}
  .btn-primary:hover{background:#3fd6c7;}
  .btn-primary:disabled{background:var(--navy-700); color:var(--muted-2); cursor:not-allowed;}
  .btn-text{background:transparent; color:var(--muted); font-weight:600; font-size:13px; padding:12px; margin-top:4px;}

  /* ================= CHECK RECORDING ================= */
  .vc-body{padding:20px 20px 4px; flex-shrink:0;}
  .vc-body h2{font-size:21px; font-weight:600; margin-bottom:8px;}
  .vc-body p.sub{font-size:13px; color:var(--muted); line-height:1.5; margin:0 0 18px;}
  .demo-label{font-family:'JetBrains Mono',monospace; font-size:10.5px; letter-spacing:0.1em; text-transform:uppercase; color:var(--teal-dim); margin-bottom:10px;}
  .demo-card{
    display:flex; align-items:center; gap:12px;
    background:var(--navy-800); border:1px solid var(--line); border-radius:14px;
    padding:14px 16px; margin-bottom:10px; cursor:pointer;
    transition:border-color .15s ease, transform .15s ease;
  }
  .demo-card:hover{border-color:var(--line-2); transform:translateY(-1px);}
  .demo-icon{width:38px;height:38px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:16px;flex-shrink:0;}
  .demo-icon.mic{background:rgba(61,139,255,0.14); color:#3d8bff;}
  .demo-icon.call{background:rgba(232,93,75,0.14); color:var(--alert);}
  .demo-text{flex-grow:1;}
  .demo-text strong{font-size:13.5px; font-weight:600; display:block;}
  .demo-dur{font-size:12px; color:var(--muted-2); font-family:'JetBrains Mono',monospace;}

  .or-divider{display:flex; align-items:center; gap:10px; margin:18px 0 14px; color:var(--muted-2); font-size:10.5px; font-family:'JetBrains Mono',monospace; letter-spacing:0.08em;}
  .or-divider::before, .or-divider::after{content:""; flex-grow:1; height:1px; background:var(--line);}

  .test-box{border:1.5px dashed var(--line-2); border-radius:16px; padding:22px 18px; text-align:center; margin-bottom:10px;}
  .beta-tag{display:inline-block; background:rgba(224,163,57,0.14); color:var(--amber); border:1px solid rgba(224,163,57,0.35); font-size:10px; font-weight:700; letter-spacing:0.06em; padding:4px 10px; border-radius:999px; margin-bottom:16px; font-family:'JetBrains Mono',monospace;}
  .test-actions{display:flex; gap:10px; justify-content:center; margin-bottom:12px; flex-wrap:wrap;}
  .test-btn{padding:11px 16px; border-radius:10px; font-size:13px; font-weight:600; cursor:pointer; display:flex; align-items:center; gap:7px;}
  .test-btn.record{background:transparent; border:1.5px solid var(--alert); color:var(--alert);}
  .test-btn.record.active{background:rgba(232,93,75,0.14);}
  .test-btn.file{background:var(--navy-800); border:1.5px solid var(--line-2); color:#dde3ec;}
  .test-hint{font-size:12px; color:var(--muted); margin:0;}

  .analysis-result{margin:14px 20px 0; padding:16px; border-radius:14px; display:none;}
  .analysis-result.show{display:block;}
  .analysis-result.safe{background:rgba(46,196,182,0.1); border:1px solid rgba(46,196,182,0.35);}
  .analysis-result.danger{background:rgba(232,93,75,0.1); border:1px solid rgba(232,93,75,0.4);}
  .ar-top{display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;}
  .ar-verdict{font-family:'Fraunces',serif; font-weight:700; font-size:16px;}
  .analysis-result.safe .ar-verdict{color:var(--teal);}
  .analysis-result.danger .ar-verdict{color:var(--alert);}
  .ar-pct{font-family:'JetBrains Mono',monospace; font-size:12px; color:var(--muted);}
  .ar-msg{font-size:12.5px; color:#c3cad6; line-height:1.5; margin:0;}

  .vc-cta-banner{
    margin:22px 20px 22px;
    background:linear-gradient(135deg, var(--navy-800), var(--navy-700));
    border:1px solid var(--line-2); border-radius:16px; padding:18px;
    display:flex; align-items:center; justify-content:space-between; gap:12px; cursor:pointer;
  }
  .vc-cta-banner:hover{border-color:var(--teal-dim);}
  .vc-cta-text strong{display:block; font-size:13.5px; margin-bottom:3px;}
  .vc-cta-text span{font-size:11.5px; color:var(--muted);}
  .vc-cta-arrow{color:var(--teal); font-size:18px; flex-shrink:0;}

  /* ================= PLANS SCREEN ================= */
  .plans-body{padding:20px 18px 8px;}
  .plans-body h2{font-size:20px; font-weight:600; margin-bottom:6px;}
  .plans-body p.sub{font-size:13px; color:var(--muted); margin:0 0 20px;}
  .plan-card{
    background:var(--navy-800); border:1.5px solid var(--line); border-radius:16px;
    padding:20px 18px; margin-bottom:14px; cursor:pointer; position:relative;
    transition:border-color .15s ease, transform .15s ease;
  }
  .plan-card:hover{transform:translateY(-2px); border-color:var(--line-2);}
  .plan-card.popular{border-color:var(--teal); background:linear-gradient(160deg, rgba(46,196,182,0.09), var(--navy-800) 55%);}
  .plan-card.current{border-color:var(--muted-2);}
  .popular-flag{position:absolute; top:-11px; left:18px; background:var(--teal); color:var(--navy-950); font-size:10px; font-weight:800; padding:4px 10px; border-radius:999px; font-family:'JetBrains Mono',monospace; letter-spacing:0.05em;}
  .current-flag{position:absolute; top:-11px; left:18px; background:var(--navy-700); color:#c3cad6; border:1px solid var(--line-2); font-size:10px; font-weight:700; padding:4px 10px; border-radius:999px; font-family:'JetBrains Mono',monospace; letter-spacing:0.05em;}
  .plan-card-top{display:flex; justify-content:space-between; align-items:baseline; margin-bottom:6px;}
  .plan-card-name{font-family:'Fraunces',serif; font-size:17px; font-weight:600;}
  .plan-card-price{font-family:'Fraunces',serif; font-size:20px; font-weight:700; color:var(--teal);}
  .plan-card-price span{font-size:11.5px; color:var(--muted); font-family:'Inter',sans-serif; font-weight:400;}
  .plan-card-desc{font-size:12.5px; color:var(--muted); line-height:1.5; margin:0 0 12px;}
  .plan-card-feats{display:flex; flex-wrap:wrap; gap:6px;}
  .feat-chip{font-size:10.5px; color:#c3cad6; background:rgba(255,255,255,0.05); border:1px solid var(--line); padding:4px 9px; border-radius:999px;}

  /* ================= BOTTOM NAV ================= */
  .bottom-nav{display:flex; border-top:1px solid var(--line); background:var(--navy-900); padding:10px 6px 14px; flex-shrink:0;}
  .nav-item{flex:1; display:flex; flex-direction:column; align-items:center; gap:4px; cursor:pointer; color:var(--muted-2); font-size:9.5px; padding:4px 0;}
  .nav-item .nav-icon{font-size:17px;}
  .nav-item.active{color:var(--teal);}

  /* ================= MODAL ================= */
  .modal-overlay{position:absolute; inset:0; background:rgba(6,10,16,0.6); display:flex; align-items:flex-end; justify-content:center; z-index:200; opacity:0; pointer-events:none; transition:opacity .2s ease;}
  .modal-overlay.open{opacity:1; pointer-events:all;}
  .modal{background:var(--navy-800); border-top:1px solid var(--line-2); width:100%; border-radius:22px 22px 0 0; padding:26px 22px 30px; transform:translateY(20px); transition:transform .25s ease; max-height:80%; overflow-y:auto;}
  .modal-overlay.open .modal{transform:translateY(0);}
  .modal-handle{width:36px;height:4px;background:var(--line-2);border-radius:999px;margin:0 auto 18px;}
  .modal-tag{display:inline-flex; align-items:center; gap:6px; background:rgba(46,196,182,0.14); border:1px solid rgba(46,196,182,0.35); color:var(--teal); font-family:'JetBrains Mono',monospace; font-size:10.5px; letter-spacing:0.06em; text-transform:uppercase; padding:5px 10px; border-radius:999px; margin-bottom:14px;}
  .modal h3{font-size:22px; font-weight:600; margin-bottom:4px;}
  .modal-price{font-family:'Fraunces',serif; font-size:27px; font-weight:700; color:var(--teal); margin-bottom:14px;}
  .modal-price span{font-size:12.5px; color:var(--muted); font-weight:400; font-family:'Inter',sans-serif;}
  .modal-desc{color:#b7c0cf; font-size:13px; line-height:1.6; margin-bottom:18px;}
  .modal-slots{display:flex; gap:7px; margin-bottom:18px; flex-wrap:wrap;}
  .slot{width:32px;height:32px;border-radius:9px; background:rgba(255,255,255,0.06); border:1px solid var(--line); display:flex;align-items:center;justify-content:center; font-size:13px; color:var(--muted-2);}
  .slot.filled{background:rgba(46,196,182,0.14); border-color:rgba(46,196,182,0.4); color:var(--teal);}
  .modal-feats{list-style:none; padding:0; margin:0 0 22px;}
  .modal-feats li{display:flex; gap:10px; padding:11px 0; border-top:1px solid var(--line); font-size:13px; color:#dde3ec; line-height:1.45;}
  .modal-feats li:first-child{border-top:none;}
  .modal-feats strong{display:block; font-weight:600; color:#fff; margin-bottom:1px; font-size:13px;}
  .modal-feats .fs{color:var(--muted); font-size:11.5px;}
  .modal-close-btn{position:absolute; top:22px; right:22px; width:28px;height:28px; border-radius:50%; background:rgba(255,255,255,0.08); border:none; color:#cbd3df; font-size:14px; cursor:pointer;}

  .caption{text-align:center; margin-top:16px; font-family:'JetBrains Mono',monospace; font-size:11px; color:#8b95a5;}
</style>
</head>
<body>

<div>
  <div class="device">
    <div class="notch"></div>
    <div class="statusbar"><span>9:41</span><span>●●●</span></div>

    <!-- ============ SCREEN 1: VERACALL DASHBOARD (HOME) ============ -->
    <div class="screen active" id="screen-home">
      <div class="dash-header">
        <div class="dash-top">
          <div class="dash-brand">
            <div class="dash-logo">V</div>
            <div class="dash-name">VeraCall</div>
          </div>
          <div class="protected-pill off" id="protectedPill"><span class="dot"></span><span id="protectedText">Not protected</span></div>
        </div>

        <div class="status-banner off" id="statusBanner">
          <div class="status-icon">🔓</div>
          <div class="status-text">
            <strong id="bannerTitle">Live protection is off</strong>
            <span id="bannerSub">Turn on permission to track calls in real time</span>
          </div>
        </div>
      </div>

      <div class="icon-row">
        <div class="icon-chip priority" id="permIconChip" onclick="showScreen('screen-permission')">
          <div class="icon-circle">🔐</div>
          <div class="icon-label">Permission to Track</div>
          <div class="pulse-dot" id="pulseDot"></div>
        </div>
        <div class="icon-chip" onclick="showScreen('screen-veracall')">
          <div class="icon-circle">🎧</div>
          <div class="icon-label">Check Recording</div>
        </div>
        <div class="icon-chip" onclick="showScreen('screen-plans')">
          <div class="icon-circle">💳</div>
          <div class="icon-label">Plans</div>
        </div>
        <div class="icon-chip">
          <div class="icon-circle">👥</div>
          <div class="icon-label">Trusted Contacts</div>
        </div>
      </div>

      <div class="section-label">Recent activity</div>
      <div class="activity-list">
        <div class="activity-row">
          <div class="activity-avatar">👤</div>
          <div class="activity-info">
            <div class="activity-name">Mom</div>
            <div class="activity-meta">Call checked · Human voice · Today</div>
          </div>
          <div class="activity-time">9:12 AM</div>
        </div>
        <div class="activity-row">
          <div class="activity-avatar flagged">⚠️</div>
          <div class="activity-info">
            <div class="activity-name">"Rohan" (Nephew) <span class="flag-tag">AI VOICE</span></div>
            <div class="activity-meta">Flagged mid-call · 96% confidence</div>
          </div>
          <div class="activity-time">Yesterday</div>
        </div>
        <div class="activity-row">
          <div class="activity-avatar">🎧</div>
          <div class="activity-info">
            <div class="activity-name">Manual check</div>
            <div class="activity-meta">voice_note_014.mp3 · Cleared</div>
          </div>
          <div class="activity-time">Dec 9</div>
        </div>
      </div>

      <div class="bottom-nav">
        <div class="nav-item active"><span class="nav-icon">🏠</span>Home</div>
        <div class="nav-item" onclick="showScreen('screen-veracall')"><span class="nav-icon">🎧</span>Check Recording</div>
        <div class="nav-item" onclick="showScreen('screen-plans')"><span class="nav-icon">💳</span>Plans</div>
        <div class="nav-item" onclick="showScreen('screen-permission')"><span class="nav-icon">🔐</span>Permissions</div>
      </div>
    </div>

    <!-- ============ SCREEN 2: PERMISSION TO TRACK ============ -->
    <div class="screen" id="screen-permission" style="display:none; flex-direction:column;">
      <div class="app-subheader">
        <div class="back-btn" onclick="showScreen('screen-home')">←</div>
        <h3>Permission to Track</h3>
      </div>

      <div class="perm-hero">
        <div class="perm-icon" id="permIconBig">🔐</div>
        <h2>Enable live call protection</h2>
        <p>Give VeraCall permission to listen to your calls in real time, so it can warn you the moment a voice looks AI-cloned — before you send any money.</p>
      </div>

      <div class="perm-list">
        <div class="perm-item">
          <div class="perm-item-icon">📞</div>
          <div>
            <h4>Live call audio</h4>
            <p>Analysed on-device while a call is active. Nothing is stored unless you choose to save a clip.</p>
          </div>
        </div>
        <div class="perm-item">
          <div class="perm-item-icon">👥</div>
          <div>
            <h4>Trusted contact alerts</h4>
            <p>On Family plans, a flagged call can quietly notify someone you trust — even mid-call.</p>
          </div>
        </div>
        <div class="perm-item">
          <div class="perm-item-icon">🔒</div>
          <div>
            <h4>Private by default</h4>
            <p>Turn this off any time. Nothing leaves your device without your consent.</p>
          </div>
        </div>
      </div>

      <div class="toggle-row">
        <div class="toggle-text">
          <strong>Permission to track live calls</strong>
          <span id="toggleStatus">Currently off</span>
        </div>
        <div class="switch" id="permSwitch" onclick="toggleSwitch()">
          <div class="switch-knob"></div>
        </div>
      </div>

      <p class="perm-note">You can revoke this permission any time from Settings.</p>

      <div class="perm-actions">
        <button class="btn btn-primary" onclick="confirmPermission()">Save &amp; return home</button>
        <button class="btn btn-text" onclick="showScreen('screen-home')">Not now</button>
      </div>
    </div>

    <!-- ============ SCREEN 3: CHECK A RECORDING ============ -->
    <div class="screen" id="screen-veracall" style="display:none; flex-direction:column;">
      <div class="app-subheader">
        <div class="back-btn" onclick="showScreen('screen-home')">←</div>
        <h3>Check a recording</h3>
      </div>

      <div class="vc-body">
        <h2>Check a recording</h2>
        <p class="sub">Run any call recording or voice memo through VeraCall's detection.</p>
        <div class="demo-label">GUIDED DEMO</div>

        <div class="demo-card" onclick="runAnalysis('safe')">
          <div class="demo-icon mic">🎙️</div>
          <div class="demo-text"><strong>Real voice memo</strong></div>
          <div class="demo-dur">0:14</div>
        </div>
        <div class="demo-card" onclick="runAnalysis('danger')">
          <div class="demo-icon call">📞</div>
          <div class="demo-text"><strong>Known AI-cloned call</strong></div>
          <div class="demo-dur">0:22</div>
        </div>

        <div class="or-divider">OR TEST A REAL FILE</div>

        <div class="test-box">
          <div class="beta-tag">BETA · REAL SIGNAL ANALYSIS</div>
          <div class="test-actions">
            <div class="test-btn record" id="recordBtn" onclick="toggleRecord()">
              <span id="recordIcon">⏺️</span><span id="recordLabel">Start recording</span>
            </div>
            <div class="test-btn file" onclick="runAnalysis('danger')">📁 Choose audio file</div>
          </div>
          <p class="test-hint" id="recordHint">Tap start, speak naturally for 8–10 seconds, then tap stop.</p>
        </div>
      </div>

      <div class="analysis-result" id="analysisResult">
        <div class="ar-top">
          <span class="ar-verdict" id="arVerdict"></span>
          <span class="ar-pct" id="arPct"></span>
        </div>
        <p class="ar-msg" id="arMsg"></p>
      </div>

      <div class="vc-cta-banner" onclick="showScreen('screen-plans')">
        <div class="vc-cta-text">
          <strong>You're on the Free plan</strong>
          <span>3 checks left this month — upgrade for unlimited &amp; live protection</span>
        </div>
        <div class="vc-cta-arrow">→</div>
      </div>

      <div class="bottom-nav">
        <div class="nav-item" onclick="showScreen('screen-home')"><span class="nav-icon">🏠</span>Home</div>
        <div class="nav-item active"><span class="nav-icon">🎧</span>Check Recording</div>
        <div class="nav-item" onclick="showScreen('screen-plans')"><span class="nav-icon">💳</span>Plans</div>
        <div class="nav-item" onclick="showScreen('screen-permission')"><span class="nav-icon">🔐</span>Permissions</div>
      </div>
    </div>

    <!-- ============ SCREEN 4: PLANS ============ -->
    <div class="screen" id="screen-plans" style="display:none; flex-direction:column;">
      <div class="app-subheader">
        <div class="back-btn" onclick="showScreen('screen-home')">←</div>
        <h3>VeraCall plans</h3>
      </div>

      <div class="plans-body">
        <h2>Choose your protection</h2>
        <p class="sub">Tap a plan to see exactly what it covers. All plans billed monthly.</p>

        <div class="plan-card current" onclick="openModal('free')">
          <div class="current-flag">YOUR PLAN</div>
          <div class="plan-card-top">
            <div class="plan-card-name">Free</div>
            <div class="plan-card-price">₹0<span>/mo</span></div>
          </div>
          <p class="plan-card-desc">Check a suspicious recording whenever you need to.</p>
          <div class="plan-card-feats">
            <span class="feat-chip">3 checks / month</span>
            <span class="feat-chip">Basic verdict</span>
          </div>
        </div>

        <div class="plan-card popular" onclick="openModal('plus')">
          <div class="popular-flag">MOST POPULAR</div>
          <div class="plan-card-top">
            <div class="plan-card-name">Plus</div>
            <div class="plan-card-price">₹199<span>/mo</span></div>
          </div>
          <p class="plan-card-desc">Unlimited checks and live call protection.</p>
          <div class="plan-card-feats">
            <span class="feat-chip">Unlimited checks</span>
            <span class="feat-chip">Live call protection</span>
            <span class="feat-chip">Full breakdown</span>
          </div>
        </div>

        <div class="plan-card" onclick="openModal('family')">
          <div class="plan-card-top">
            <div class="plan-card-name">Family</div>
            <div class="plan-card-price">₹349<span>/mo</span></div>
          </div>
          <p class="plan-card-desc">Everything in Plus, extended to who's most targeted.</p>
          <div class="plan-card-feats">
            <span class="feat-chip">Up to 5 phones</span>
            <span class="feat-chip">Trusted-contact alerts</span>
          </div>
        </div>
      </div>

      <div class="bottom-nav">
        <div class="nav-item" onclick="showScreen('screen-home')"><span class="nav-icon">🏠</span>Home</div>
        <div class="nav-item" onclick="showScreen('screen-veracall')"><span class="nav-icon">🎧</span>Check Recording</div>
        <div class="nav-item active"><span class="nav-icon">💳</span>Plans</div>
        <div class="nav-item" onclick="showScreen('screen-permission')"><span class="nav-icon">🔐</span>Permissions</div>
      </div>
    </div>

    <!-- ============ MODAL ============ -->
    <div class="modal-overlay" id="modalOverlay" onclick="if(event.target===this)closeModal()">
      <div class="modal" id="modalBody"></div>
    </div>

  </div>
  <div class="caption">VERACALL — STANDALONE APP PROTOTYPE · FOR PRESENTATION USE</div>
</div>

<script>
  function showScreen(id){
    document.querySelectorAll('.screen').forEach(s=>{
      s.classList.remove('active');
      s.style.display = 'none';
    });
    const target = document.getElementById(id);
    target.style.display = 'flex';
    target.classList.add('active');
    closeModal();
  }

  // ---------- Permission toggle ----------
  const permSwitch = document.getElementById('permSwitch');
  const toggleStatus = document.getElementById('toggleStatus');
  let switchOn = false;
  let permissionGranted = false;

  function toggleSwitch(){
    switchOn = !switchOn;
    permSwitch.classList.toggle('on', switchOn);
    toggleStatus.textContent = switchOn ? 'Enabled — analysing live calls' : 'Currently off';
    document.getElementById('permIconBig').classList.toggle('on', switchOn);
  }

  function confirmPermission(){
    permissionGranted = switchOn;
    updateHomeStatus();
    showScreen('screen-home');
  }

  function updateHomeStatus(){
    const pill = document.getElementById('protectedPill');
    const pillText = document.getElementById('protectedText');
    const banner = document.getElementById('statusBanner');
    const bannerTitle = document.getElementById('bannerTitle');
    const bannerSub = document.getElementById('bannerSub');
    const permChip = document.getElementById('permIconChip');
    const pulse = document.getElementById('pulseDot');

    if(permissionGranted){
      pill.classList.remove('off'); pill.classList.add('on');
      pillText.textContent = 'Protected';
      banner.classList.remove('off'); banner.classList.add('on');
      banner.querySelector('.status-icon').textContent = '🛡️';
      bannerTitle.textContent = 'Live protection is on';
      bannerSub.textContent = 'VeraCall is listening for cloned voices during calls';
      permChip.classList.add('enabled');
      pulse.style.display = 'none';
    } else {
      pill.classList.remove('on'); pill.classList.add('off');
      pillText.textContent = 'Not protected';
      banner.classList.remove('on'); banner.classList.add('off');
      banner.querySelector('.status-icon').textContent = '🔓';
      bannerTitle.textContent = 'Live protection is off';
      bannerSub.textContent = 'Turn on permission to track calls in real time';
      permChip.classList.remove('enabled');
      pulse.style.display = 'block';
    }
  }

  // ---------- Recording demo ----------
  let recording = false;
  function toggleRecord(){
    recording = !recording;
    const btn = document.getElementById('recordBtn');
    const icon = document.getElementById('recordIcon');
    const label = document.getElementById('recordLabel');
    const hint = document.getElementById('recordHint');
    if(recording){
      btn.classList.add('active');
      icon.textContent = '⏹️';
      label.textContent = 'Stop recording';
      hint.textContent = 'Recording… speak naturally for 8–10 seconds, then tap stop.';
    } else {
      btn.classList.remove('active');
      icon.textContent = '⏺️';
      label.textContent = 'Start recording';
      hint.textContent = 'Analysing your recording…';
      setTimeout(()=>{ runAnalysis(Math.random() > 0.5 ? 'safe':'danger'); hint.textContent='Tap start, speak naturally for 8–10 seconds, then tap stop.'; }, 900);
    }
  }

  function runAnalysis(type){
    const box = document.getElementById('analysisResult');
    const verdict = document.getElementById('arVerdict');
    const pct = document.getElementById('arPct');
    const msg = document.getElementById('arMsg');
    box.classList.remove('safe','danger','show');
    void box.offsetWidth;
    if(type === 'safe'){
      box.classList.add('safe','show');
      verdict.textContent = '✓ Likely human';
      pct.textContent = '94% confidence';
      msg.textContent = 'Natural pitch variation and breath patterns detected — consistent with a real human speaker.';
    } else {
      box.classList.add('danger','show');
      verdict.textContent = '⚠️ Likely AI-cloned';
      pct.textContent = '96% confidence';
      msg.textContent = 'Voice pattern shows synthetic artefacts inconsistent with natural speech. Verify identity before sending money.';
    }
    box.scrollIntoView({behavior:'smooth', block:'nearest'});
  }

  // ---------- Plans modal ----------
  const plans = {
    free: {
      tag: 'Free plan · Your current plan',
      name: 'Free',
      price: '₹0',
      per: '/mo — no card needed',
      desc: 'For occasionally checking a call or voice note that felt off.',
      slots: 1,
      features: [
        ['3 checks per month', 'Upload or record a clip and get a verdict on demand.'],
        ['Basic AI-voice verdict', 'A clear safe / suspicious / cloned reading — no live call protection.']
      ]
    },
    plus: {
      tag: 'Plus plan · Most popular',
      name: 'Plus',
      price: '₹199',
      per: '/mo · billed monthly',
      desc: 'Protection running in the background on every call.',
      slots: 1,
      features: [
        ['Unlimited recording checks', 'No monthly cap on checks.'],
        ['Live call protection', 'VeraCall listens in real time as the call happens, if permission is on.'],
        ['Full confidence breakdown', 'See exactly which acoustic markers triggered the verdict.']
      ]
    },
    family: {
      tag: 'Family plan',
      name: 'Family',
      price: '₹349',
      per: '/mo · covers the whole household',
      desc: 'Everything in Plus, extended to the people scammers target most.',
      slots: 5,
      features: [
        ['Everything in Plus', 'Unlimited checks and live protection on every covered phone.'],
        ['Protect up to 5 phones', 'Add parents, in-laws, or grandparents under one subscription.'],
        ['Trusted-contact alerts', 'A flagged call quietly notifies a second family member immediately.']
      ]
    }
  };

  function slotsHTML(filled, total){
    let h = '';
    for(let i=0;i<total;i++){
      h += <div class="slot ${i<filled?'filled':''}">${i<filled?'✓':'+'}</div>;
    }
    return h;
  }

  function openModal(key){
    const p = plans[key];
    const body = document.getElementById('modalBody');
    const filled = key === 'family' ? 2 : 1;
    body.innerHTML = `
      <div class="modal-handle"></div>
      <button class="modal-close-btn" onclick="closeModal()">✕</button>
      <div class="modal-tag">${p.tag}</div>
      <h3>${p.name}</h3>
      <div class="modal-price">${p.price}<span> ${p.per}</span></div>
      <div class="modal-desc">${p.desc}</div>
      ${p.slots > 1 ? <div class="modal-slots">${slotsHTML(filled, p.slots)}</div> : ''}
      <ul class="modal-feats">
        ${p.features.map(f => <li><span>🛡️</span><span><strong>${f[0]}</strong><span class="fs">${f[1]}</span></span></li>).join('')}
      </ul>
      <button class="btn btn-primary">${key==='free' ? 'Continue with Free' : 'Choose '+p.name+' — '+p.price+'/mo'}</button>
    `;
    document.getElementById('modalOverlay').classList.add('open');
  }
  function closeModal(){
    document.getElementById('modalOverlay').classList.remove('open');
  }
</script>

</body>
</html>
