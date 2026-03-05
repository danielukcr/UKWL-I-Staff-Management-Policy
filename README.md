
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>West London Role Play Staff Management — Staff Management Policy</title>
  <style>
    :root{
      --bg:#0b1220;
      --card:#101a2e;
      --card2:#0e1730;
      --text:#e8eefc;
      --muted:#b9c6e6;
      --accent:#7aa6ff;
      --accent2:#a9ffcf;
      --warn:#ffcc66;
      --danger:#ff6b7a;
      --border:rgba(255,255,255,.10);
      --shadow: 0 10px 30px rgba(0,0,0,.35);
      --radius:18px;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      --sans: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji","Segoe UI Emoji";
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:var(--sans);
      color:var(--text);
      background:
        radial-gradient(1200px 600px at 10% 0%, rgba(122,166,255,.25), transparent 60%),
        radial-gradient(900px 500px at 90% 10%, rgba(169,255,207,.18), transparent 60%),
        radial-gradient(800px 500px at 40% 100%, rgba(255,204,102,.10), transparent 60%),
        var(--bg);
      line-height:1.55;
    }
    a{color:var(--accent)}
    header{
      padding:38px 18px 22px;
      max-width:1100px;
      margin:0 auto;
    }
    .title{
      display:flex;
      flex-wrap:wrap;
      gap:14px;
      align-items:baseline;
      justify-content:space-between;
    }
    h1{
      margin:0;
      font-size:clamp(22px, 3vw, 34px);
      letter-spacing:.2px;
    }
    .subtitle{
      margin:6px 0 0;
      color:var(--muted);
      max-width:70ch;
    }
    .meta{
      margin-top:14px;
      display:flex;
      flex-wrap:wrap;
      gap:10px;
    }
    .pill{
      border:1px solid var(--border);
      background:rgba(255,255,255,.04);
      padding:7px 10px;
      border-radius:999px;
      font-size:13px;
      color:var(--muted);
    }
    main{
      max-width:1100px;
      margin:0 auto;
      padding:0 18px 56px;
      display:grid;
      grid-template-columns: 1fr;
      gap:16px;
    }
    @media(min-width: 960px){
      main{grid-template-columns: 340px 1fr; align-items:start}
      .sticky{position:sticky; top:16px}
    }
    .card{
      background:linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,.02));
      border:1px solid var(--border);
      border-radius:var(--radius);
      box-shadow:var(--shadow);
      overflow:hidden;
    }
    .card h2, .card h3{
      margin:0;
      padding:16px 18px 0;
    }
    .card .content{
      padding:14px 18px 18px;
      color:var(--muted);
    }
    nav ul{
      list-style:none;
      padding:0;
      margin:10px 0 0;
    }
    nav li{
      margin:8px 0;
    }
    nav a{
      text-decoration:none;
      display:block;
      padding:10px 12px;
      border-radius:12px;
      border:1px solid rgba(255,255,255,.08);
      background:rgba(255,255,255,.03);
      color:var(--text);
      font-weight:600;
    }
    nav a:hover{border-color:rgba(122,166,255,.45); box-shadow:0 0 0 3px rgba(122,166,255,.12)}
    section{
      padding:18px 18px 6px;
      border-top:1px solid var(--border);
    }
    section:first-child{border-top:none}
    section h2{
      padding:0;
      margin:0 0 8px;
      font-size:20px;
    }
    .note{
      margin:10px 0;
      padding:12px 12px;
      border-radius:14px;
      border:1px solid rgba(255,255,255,.10);
      background:rgba(255,255,255,.04);
      color:var(--muted);
    }
    .note strong{color:var(--text)}
    .note.warn{border-color:rgba(255,204,102,.35); background:rgba(255,204,102,.10)}
    .note.danger{border-color:rgba(255,107,122,.35); background:rgba(255,107,122,.10)}
    .quote{
      margin:12px 0;
      padding:14px 14px;
      border-left:4px solid rgba(122,166,255,.75);
      background:rgba(122,166,255,.08);
      border-radius:12px;
      color:var(--text);
    }
    .grid2{
      display:grid;
      gap:12px;
    }
    @media(min-width: 780px){
      .grid2{grid-template-columns:1fr 1fr}
    }
    .mini{
      background:rgba(0,0,0,.20);
      border:1px solid rgba(255,255,255,.10);
      border-radius:14px;
      padding:14px;
    }
    code, pre{
      font-family:var(--mono);
    }
    pre{
      margin:12px 0;
      padding:12px 12px;
      border-radius:14px;
      background:rgba(0,0,0,.30);
      border:1px solid rgba(255,255,255,.10);
      overflow:auto;
      color:var(--text);
    }
    .list{
      margin:10px 0 0;
      padding-left:18px;
    }
    .list li{margin:6px 0}
    footer{
      max-width:1100px;
      margin:0 auto;
      padding:0 18px 30px;
      color:rgba(255,255,255,.55);
      font-size:13px;
    }

    /* Print */
    @media print{
      body{background:#fff; color:#000}
      .card, nav a, pre, .note, .quote{box-shadow:none}
      .card{border:1px solid #ccc}
      nav{display:none}
      a{color:#000; text-decoration:none}
      .pill{border:1px solid #ccc; background:#f3f3f3; color:#000}
      .note, .quote, pre{background:#f7f7f7; color:#000; border-color:#ddd}
    }
  </style>
</head>

<body>
  <header>
    <div class="title">
      <h1>West London Role Play Staff Management</h1>
      <div class="pill">Document: Staff Management Policy</div>
    </div>
    <p class="subtitle">
      This document outlines staff promotion rules, trial periods, and the infraction process to keep moderation consistent and fair.
    </p>
    <div class="meta">
      <div class="pill">Applies to: All Staff Ranks</div>
      <div class="pill">Authority: Directorship+</div>
      <div class="pill">Version: 1.0</div>
    </div>
  </header>

  <main>
    <!-- Sidebar / Contents -->
    <aside class="card sticky">
      <h2>Contents</h2>
      <div class="content">
        <nav aria-label="Policy Contents">
          <ul>
            <li><a href="#promotion">Promotion Policy</a></li>
            <li><a href="#trial">Trial Period</a></li>
            <li><a href="#infractions">Infraction Policy</a></li>
          </ul>
        </nav>
        <div class="note" style="margin-top:14px">
          Tip: Use your browser’s <strong>Print</strong> option to export as PDF.
        </div>
      </div>
    </aside>

    <!-- Main Content -->
    <div class="card">
      <section id="promotion">
        <h2>Promotion Policy</h2>
        <div class="quote">
          To keep it all fair a staff member will have a cool-down that will last anytime from <strong>24–48 hours</strong>.
        </div>
        <div class="note warn">
          <strong>Reminder:</strong> Cool-downs are intended to prevent rushed decisions and keep promotions consistent.
        </div>
      </section>

      <section id="trial">
        <h2>Trial Period</h2>
        <div class="quote">
          Trial periods in staff can go anything from <strong>1–2 weeks</strong> depending if you are deemed fit by <strong>Directorship+</strong>.
        </div>
        <div class="grid2">
          <div class="mini">
            <h3 style="margin:0 0 8px">Typical Goals</h3>
            <ul class="list">
              <li>Reliable activity and good conduct</li>
              <li>Correct use of staff tools and permissions</li>
              <li>Professional communication</li>
              <li>Fair, evidence-based actions</li>
            </ul>
          </div>
          <div class="mini">
            <h3 style="margin:0 0 8px">Trial Review</h3>
            <ul class="list">
              <li>Reviewed by Directorship+</li>
              <li>Outcome: pass / extend / fail</li>
              <li>Feedback should be clear and constructive</li>
            </ul>
          </div>
        </div>
      </section>

      <section id="infractions">
        <h2>Infraction Policy</h2>

        <div class="note danger">
          <strong>Important:</strong> It does not matter what rank you are — you still need to meet these requirements or the infraction will be avoided.
        </div>

        <pre><code>1 - reliable evidence.
2 - a case file must be made.
3 - fully explained to the person why they're being infracted.
4 - all infractions expire in 10 days, blacklists and terminations do not expire.</code></pre>

        <div class="note">
          <em>If you infract somebody without sufficient evidence the infraction will be avoided, continuing to infract members without sufficient evidence will result in a disciplinary action for yourself.</em>
        </div>

        <div class="note warn">
          <em>Being biassed with infractions such as going straight to strike two for a minor offence will result in disciplinary action, getting your infraction permissions revoked.</em>
        </div>

        <div class="mini" style="margin-top:12px">
          <h3 style="margin:0 0 8px">Quick Checklist (before issuing an infraction)</h3>
          <ul class="list">
            <li>Do I have reliable evidence saved?</li>
            <li>Have I created a case file?</li>
            <li>Have I clearly explained the reason to the staff member?</li>
            <li>Have I recorded the date (expires in 10 days)?</li>
          </ul>
        </div>
      </section>
    </div>
  </main>

  <footer>
    © West London Role Play — Staff Management Policy. Keep this document updated as procedures evolve.
  </footer>
</body>
</html>
