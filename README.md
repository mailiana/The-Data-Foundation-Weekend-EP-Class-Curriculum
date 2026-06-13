<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EP Track Weekend Curriculum | The Data Foundation Class</title>
<link href="https://fonts.googleapis.com/css2?family=Alfa+Slab+One&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #f8d618;
    --navy: #111835;
    --white: #ffffff;
    --gold-light: #fef7c3;
    --gold-mid: #fde84a;
    --navy-light: #1e2d5a;
    --navy-mid: #1a2448;
    --text-muted: #6b7a99;
    --border: #e8ecf5;
    --excel-green: #217346;
    --pbi-yellow: #f2c811;
    --section-bg: #f5f7fc;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Inter', sans-serif;
    background: var(--white);
    color: var(--navy);
    line-height: 1.6;
  }

  /* COVER */
  .cover {
    background: var(--navy);
    color: var(--white);
    padding: 64px 48px 56px;
    position: relative;
    overflow: hidden;
  }
  .cover::before {
    content: ''; position: absolute; top: -60px; right: -60px;
    width: 340px; height: 340px; background: var(--gold);
    opacity: 0.08; border-radius: 50%;
  }
  .cover::after {
    content: ''; position: absolute; bottom: -80px; left: 30%;
    width: 220px; height: 220px; background: var(--gold);
    opacity: 0.05; border-radius: 50%;
  }
  .cover-top { display: flex; align-items: center; gap: 12px; margin-bottom: 48px; }
  .brand-dot { width: 10px; height: 10px; background: var(--gold); border-radius: 50%; }
  .brand-name {
    font-family: 'Alfa Slab One', serif; font-size: 13px; letter-spacing: 2px;
    color: var(--gold); text-transform: uppercase;
  }
  .cover-badge {
    display: inline-block; background: var(--gold); color: var(--navy);
    font-size: 11px; font-weight: 700; letter-spacing: 2px; text-transform: uppercase;
    padding: 6px 16px; border-radius: 2px; margin-bottom: 24px;
  }
  .cover h1 {
    font-family: 'Alfa Slab One', serif; font-size: 52px; line-height: 1.05;
    color: var(--white); margin-bottom: 8px;
  }
  .cover h1 span { color: var(--gold); }
  .cover-subtitle { font-size: 16px; color: rgba(255,255,255,0.6); margin-bottom: 48px; font-weight: 400; }
  .cover-meta {
    display: flex; gap: 40px; flex-wrap: wrap;
    border-top: 1px solid rgba(255,255,255,0.1); padding-top: 32px;
    position: relative; z-index: 1;
  }
  .meta-item label {
    display: block; font-size: 10px; letter-spacing: 2px; text-transform: uppercase;
    color: var(--gold); font-weight: 600; margin-bottom: 4px;
  }
  .meta-item span { font-size: 14px; color: var(--white); font-weight: 500; }

  /* TRACK OVERVIEW */
  .track-overview {
    padding: 56px 48px; background: var(--gold);
    display: grid; grid-template-columns: 1fr 1fr; gap: 48px; align-items: center;
  }
  .overview-left h2 {
    font-family: 'Alfa Slab One', serif; font-size: 32px; color: var(--navy);
    line-height: 1.15; margin-bottom: 16px;
  }
  .overview-left p { font-size: 15px; color: var(--navy); opacity: 0.8; line-height: 1.7; }
  .overview-right { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .stat-card { background: var(--navy); color: var(--white); padding: 24px; border-radius: 4px; }
  .stat-card .number {
    font-family: 'Alfa Slab One', serif; font-size: 36px; color: var(--gold);
    line-height: 1; margin-bottom: 6px;
  }
  .stat-card .label { font-size: 12px; color: rgba(255,255,255,0.6); letter-spacing: 1px; text-transform: uppercase; }

  /* PHASE DIVIDER */
  .phase-divider { display: flex; align-items: center; gap: 0; padding: 0 48px; margin: 48px 0 0; }
  .phase-label { padding: 14px 32px; font-family: 'Alfa Slab One', serif; font-size: 15px; letter-spacing: 1px; text-transform: uppercase; }
  .phase-excel .phase-label { background: var(--excel-green); color: var(--white); }
  .phase-pbi .phase-label { background: var(--navy); color: var(--gold); }
  .phase-line { flex: 1; height: 3px; }
  .phase-excel .phase-line { background: var(--excel-green); }
  .phase-pbi .phase-line { background: var(--navy); }
  .phase-days { padding: 14px 24px; font-size: 13px; font-weight: 700; letter-spacing: 1px; }
  .phase-excel .phase-days { background: #1a5c38; color: rgba(255,255,255,0.7); }
  .phase-pbi .phase-days { background: var(--navy-light); color: var(--gold); }

  /* WEEKEND BAND */
  .weekend-band {
    padding: 0 48px; margin: 28px 0 0;
    display: flex; align-items: center; gap: 14px;
  }
  .weekend-tag {
    font-family: 'Alfa Slab One', serif; font-size: 12px; letter-spacing: 2px;
    text-transform: uppercase; color: var(--navy);
    background: var(--gold); padding: 7px 16px; border-radius: 2px;
  }
  .weekend-sub { font-size: 12px; font-weight: 600; letter-spacing: 1px; text-transform: uppercase; color: var(--text-muted); }
  .weekend-rule { flex: 1; height: 1px; background: var(--border); }

  /* DAY CARDS GRID — 2 per weekend */
  .days-grid {
    display: grid; grid-template-columns: repeat(2, 1fr); gap: 24px;
    padding: 20px 48px 8px;
  }
  .days-grid.last { padding-bottom: 48px; }
  .day-card {
    border-radius: 4px; overflow: hidden; border: 1px solid var(--border);
    position: relative; transition: transform 0.2s ease, box-shadow 0.2s ease;
  }
  .day-card:hover { transform: translateY(-3px); box-shadow: 0 12px 32px rgba(17, 24, 53, 0.12); }
  .day-card.excel-card { border-top: 4px solid var(--excel-green); }
  .day-card.pbi-card { border-top: 4px solid var(--gold); }
  .day-header {
    padding: 20px 24px 16px; display: flex; align-items: flex-start;
    justify-content: space-between; gap: 12px;
  }
  .day-number { font-family: 'Alfa Slab One', serif; font-size: 11px; letter-spacing: 2px; text-transform: uppercase; color: var(--text-muted); }
  .day-tag { font-size: 10px; font-weight: 700; letter-spacing: 1.5px; text-transform: uppercase; padding: 4px 10px; border-radius: 2px; white-space: nowrap; }
  .excel-tag { background: #e8f5ee; color: var(--excel-green); }
  .pbi-tag { background: #fef9e6; color: #a37e00; }
  .day-title { padding: 0 24px 12px; font-size: 17px; font-weight: 700; color: var(--navy); line-height: 1.35; }
  .day-divider { height: 1px; background: var(--border); margin: 0 24px; }
  .day-body { padding: 16px 24px 20px; }
  .section-title { font-size: 10px; font-weight: 700; letter-spacing: 2px; text-transform: uppercase; color: var(--text-muted); margin-bottom: 10px; margin-top: 14px; }
  .section-title:first-child { margin-top: 0; }
  .objectives-list { list-style: none; padding: 0; }
  .objectives-list li { font-size: 13px; color: var(--navy); padding: 5px 0 5px 16px; position: relative; line-height: 1.5; }
  .objectives-list li::before { content: ''; position: absolute; left: 0; top: 11px; width: 6px; height: 6px; border-radius: 50%; }
  .excel-card .objectives-list li::before { background: var(--excel-green); }
  .pbi-card .objectives-list li::before { background: var(--gold); border: 1px solid #c9a800; }
  .tools-list { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 4px; }
  .tool-tag { font-size: 11px; font-weight: 600; padding: 3px 10px; border-radius: 2px; background: var(--section-bg); color: var(--navy); border: 1px solid var(--border); }
  .deliverable-box { background: var(--navy); color: var(--white); padding: 12px 16px; border-radius: 3px; margin-top: 14px; }
  .deliverable-box .del-label { font-size: 9px; letter-spacing: 2px; text-transform: uppercase; color: var(--gold); font-weight: 700; margin-bottom: 4px; }
  .deliverable-box p { font-size: 12px; color: rgba(255,255,255,0.85); line-height: 1.5; }

  /* CAPSTONE SUMMARY */
  .capstone-wrap { padding: 32px 48px 48px; }
  .capstone-inner {
    background: var(--navy); border-radius: 4px; padding: 40px 48px;
    display: grid; grid-template-columns: 1fr 2fr; gap: 48px; align-items: start;
  }
  .capstone-left h3 { font-family: 'Alfa Slab One', serif; font-size: 28px; color: var(--gold); line-height: 1.2; margin-bottom: 12px; }
  .capstone-left p { font-size: 14px; color: rgba(255,255,255,0.65); line-height: 1.7; }
  .capstone-right { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
  .capstone-item { background: rgba(255,255,255,0.06); border: 1px solid rgba(248,214,24,0.2); border-radius: 3px; padding: 20px; }
  .capstone-item .ci-label { font-size: 10px; letter-spacing: 2px; text-transform: uppercase; color: var(--gold); font-weight: 700; margin-bottom: 8px; }
  .capstone-item p { font-size: 13px; color: rgba(255,255,255,0.8); line-height: 1.6; }

  /* OUTCOMES STRIP */
  .outcomes { background: var(--gold); padding: 48px; }
  .outcomes h2 { font-family: 'Alfa Slab One', serif; font-size: 26px; color: var(--navy); margin-bottom: 24px; }
  .outcomes-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
  .outcome-pill { background: var(--navy); color: var(--white); border-radius: 4px; padding: 18px 20px; }
  .outcome-pill .op-num { font-family: 'Alfa Slab One', serif; font-size: 14px; color: var(--gold); margin-bottom: 4px; }
  .outcome-pill p { font-size: 13px; color: rgba(255,255,255,0.85); line-height: 1.4; }

  /* SKILLS OVERVIEW */
  .skills-section { background: var(--section-bg); padding: 56px 48px; }
  .skills-section h2 { font-family: 'Alfa Slab One', serif; font-size: 28px; color: var(--navy); margin-bottom: 8px; }
  .skills-section .sub { font-size: 14px; color: var(--text-muted); margin-bottom: 36px; }
  .skills-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; }
  .skill-block { background: var(--white); border: 1px solid var(--border); border-radius: 4px; padding: 24px; }
  .skill-block .sk-num { font-family: 'Alfa Slab One', serif; font-size: 32px; line-height: 1; margin-bottom: 8px; }
  .excel-num { color: var(--excel-green); }
  .pbi-num { color: var(--navy); }
  .skill-block h4 { font-size: 14px; font-weight: 700; color: var(--navy); margin-bottom: 6px; }
  .skill-block p { font-size: 12px; color: var(--text-muted); line-height: 1.6; }

  /* FOOTER */
  .footer { background: var(--navy); padding: 40px 48px; display: flex; align-items: center; justify-content: space-between; gap: 24px; flex-wrap: wrap; }
  .footer-brand { font-family: 'Alfa Slab One', serif; font-size: 16px; color: var(--white); }
  .footer-brand span { color: var(--gold); }
  .footer-note { font-size: 12px; color: rgba(255,255,255,0.4); }

  @media print { .day-card:hover { transform: none; box-shadow: none; } }
  @media (max-width: 900px) {
    .cover h1 { font-size: 36px; }
    .track-overview { grid-template-columns: 1fr; }
    .days-grid { grid-template-columns: 1fr; }
    .capstone-inner { grid-template-columns: 1fr; }
    .capstone-right { grid-template-columns: 1fr; }
    .skills-grid { grid-template-columns: 1fr 1fr; }
    .outcomes-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<!-- COVER -->
<div class="cover">
  <div class="cover-top">
    <div class="brand-dot"></div>
    <div class="brand-name">The Digital College &nbsp;/&nbsp; Data with Miss Mailiana</div>
  </div>
  <div class="cover-badge">EP Track &middot; Weekend Program</div>
  <h1>Excel &amp; <span>Power BI</span><br>Weekend Curriculum</h1>
  <p class="cover-subtitle">The Data Foundation Class &mdash; 8-Day Weekend Program &middot; Build your first data portfolio in 30 days</p>
  <div class="cover-meta">
    <div class="meta-item"><label>Duration</label><span>4 Weekends &middot; 8 Days</span></div>
    <div class="meta-item"><label>Schedule</label><span>Saturday &amp; Sunday</span></div>
    <div class="meta-item"><label>Session Length</label><span>3 Hours &nbsp;|&nbsp; 24 Total Hours</span></div>
    <div class="meta-item"><label>Prerequisite</label><span>No prior experience required</span></div>
  </div>
</div>

<!-- TRACK OVERVIEW -->
<div class="track-overview">
  <div class="overview-left">
    <h2>Fewer Sessions, More Outcomes</h2>
    <p>The weekend EP Track condenses the full 12-day program into 8 focused 3-hour sessions across 4 weekends. Weekends 1 &amp; 2 build Excel foundations through to a complete dashboard. Weekends 3 &amp; 4 carry those skills into Power BI and a published report. Every session ends with a deliverable students keep.</p>
  </div>
  <div class="overview-right">
    <div class="stat-card"><div class="number">4</div><div class="label">Excel Days</div></div>
    <div class="stat-card"><div class="number">4</div><div class="label">Power BI Days</div></div>
    <div class="stat-card"><div class="number">8</div><div class="label">Live Sessions</div></div>
    <div class="stat-card"><div class="number">24</div><div class="label">Learning Hours</div></div>
  </div>
</div>


<!-- EXCEL PHASE -->
<div class="phase-divider phase-excel">
  <div class="phase-label">Phase 1 &nbsp; Excel</div>
  <div class="phase-line"></div>
  <div class="phase-days">Weekends 1 &ndash; 2 &nbsp;&bull;&nbsp; Days 1 &ndash; 4</div>
</div>

<!-- WEEKEND 1 -->
<div class="weekend-band">
  <div class="weekend-tag">Weekend 1</div>
  <div class="weekend-sub">Saturday &amp; Sunday &middot; Foundations &amp; Analysis</div>
  <div class="weekend-rule"></div>
</div>

<div class="days-grid">

  <!-- DAY 1 -->
  <div class="day-card excel-card">
    <div class="day-header">
      <div class="day-number">Day 01 &middot; Saturday</div>
      <div class="day-tag excel-tag">Excel</div>
    </div>
    <div class="day-title">Excel Fundamentals &amp; Data Preparation</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Set up a clean, analysis-ready spreadsheet with proper headers and data types</li>
        <li>Sort, filter, and freeze panes; apply data validation rules</li>
        <li>Remove duplicates and standardize messy data with text functions</li>
        <li>Use Flash Fill to split, merge, and clean columns quickly</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Spreadsheet Structure</span>
        <span class="tool-tag">Data Types</span>
        <span class="tool-tag">Sort &amp; Filter</span>
        <span class="tool-tag">Freeze Panes</span>
        <span class="tool-tag">Data Validation</span>
        <span class="tool-tag">Remove Duplicates</span>
        <span class="tool-tag">Text Functions</span>
        <span class="tool-tag">Flash Fill</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A clean, formatted business dataset with consistent headers and data types, ready for analysis.</p>
      </div>
    </div>
  </div>

  <!-- DAY 2 -->
  <div class="day-card excel-card">
    <div class="day-header">
      <div class="day-number">Day 02 &middot; Sunday</div>
      <div class="day-tag excel-tag">Excel</div>
    </div>
    <div class="day-title">Excel Analysis &amp; Business Reporting</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Write core analytical formulas: SUM, COUNT, AVERAGE</li>
        <li>Segment data with conditional functions: IF, IFS, SUMIF, COUNTIF</li>
        <li>Look up values across tables with VLOOKUP, XLOOKUP, and INDEX/MATCH</li>
        <li>Solve real business analysis exercises end to end</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">SUM / COUNT / AVERAGE</span>
        <span class="tool-tag">IF / IFS</span>
        <span class="tool-tag">SUMIF / COUNTIF</span>
        <span class="tool-tag">VLOOKUP</span>
        <span class="tool-tag">XLOOKUP</span>
        <span class="tool-tag">INDEX / MATCH</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A formula-based analysis workbook solving business questions with conditional and lookup functions.</p>
      </div>
    </div>
  </div>

</div>

<!-- WEEKEND 2 -->
<div class="weekend-band">
  <div class="weekend-tag">Weekend 2</div>
  <div class="weekend-sub">Saturday &amp; Sunday &middot; Visualization &amp; Excel Capstone</div>
  <div class="weekend-rule"></div>
</div>

<div class="days-grid last">

  <!-- DAY 3 -->
  <div class="day-card excel-card">
    <div class="day-header">
      <div class="day-number">Day 03 &middot; Saturday</div>
      <div class="day-tag excel-tag">Excel</div>
    </div>
    <div class="day-title">Pivot Tables &amp; Data Visualization</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Build pivot tables and pivot charts from a raw dataset</li>
        <li>Group, slice, and filter pivot data to answer business questions</li>
        <li>Choose and format the right chart type for each data story</li>
        <li>Apply conditional formatting to highlight key metrics</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Pivot Tables</span>
        <span class="tool-tag">Pivot Charts</span>
        <span class="tool-tag">Slicers</span>
        <span class="tool-tag">Grouping</span>
        <span class="tool-tag">Chart Creation</span>
        <span class="tool-tag">Conditional Formatting</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>An interactive Excel report with pivot tables, charts, and slicers answering specific business questions.</p>
      </div>
    </div>
  </div>

  <!-- DAY 4 CAPSTONE -->
  <div class="day-card excel-card">
    <div class="day-header">
      <div class="day-number">Day 04 &middot; Sunday</div>
      <div class="day-tag excel-tag">Excel Capstone</div>
    </div>
    <div class="day-title">Excel Dashboard Capstone</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Design a single-page dashboard combining pivot tables and charts</li>
        <li>Add KPI cards and connect slicers to control multiple visuals</li>
        <li>Apply professional layout and storytelling principles</li>
        <li>Capture a LinkedIn-ready screenshot of the finished dashboard</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Dashboard Design</span>
        <span class="tool-tag">KPI Cards</span>
        <span class="tool-tag">Slicer Connections</span>
        <span class="tool-tag">Layout &amp; Storytelling</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A complete Excel dashboard on a real business dataset, plus a LinkedIn-ready screenshot. <strong>Portfolio Project 1.</strong></p>
      </div>
    </div>
  </div>

</div>


<!-- POWER BI PHASE -->
<div class="phase-divider phase-pbi">
  <div class="phase-label">Phase 2 &nbsp; Power BI</div>
  <div class="phase-line"></div>
  <div class="phase-days">Weekends 3 &ndash; 4 &nbsp;&bull;&nbsp; Days 5 &ndash; 8</div>
</div>

<!-- WEEKEND 3 -->
<div class="weekend-band">
  <div class="weekend-tag">Weekend 3</div>
  <div class="weekend-sub">Saturday &amp; Sunday &middot; Power BI Foundations &amp; Modeling</div>
  <div class="weekend-rule"></div>
</div>

<div class="days-grid">

  <!-- DAY 5 -->
  <div class="day-card pbi-card">
    <div class="day-header">
      <div class="day-number">Day 05 &middot; Saturday</div>
      <div class="day-tag pbi-tag">Power BI</div>
    </div>
    <div class="day-title">Power BI Foundations &amp; Data Transformation</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Navigate the Report, Data, and Model views; understand Desktop vs Service</li>
        <li>Connect to Excel or CSV sources using Get Data</li>
        <li>Clean and reshape data inside Power Query</li>
        <li>Build repeatable transformations with Applied Steps</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Power BI Interface</span>
        <span class="tool-tag">Get Data</span>
        <span class="tool-tag">Power Query</span>
        <span class="tool-tag">Data Cleaning</span>
        <span class="tool-tag">Data Transformation</span>
        <span class="tool-tag">Applied Steps</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A cleaned, transformed Power BI dataset with documented Applied Steps in Power Query.</p>
      </div>
    </div>
  </div>

  <!-- DAY 6 -->
  <div class="day-card pbi-card">
    <div class="day-header">
      <div class="day-number">Day 06 &middot; Sunday</div>
      <div class="day-tag pbi-tag">Power BI</div>
    </div>
    <div class="day-title">Data Modeling &amp; DAX</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Define table relationships and structure a star schema</li>
        <li>Create a Date table and connect it to your data</li>
        <li>Write basic DAX measures: SUM, COUNT, CALCULATE</li>
        <li>Test measures against known totals to confirm accuracy</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Relationships</span>
        <span class="tool-tag">Star Schema</span>
        <span class="tool-tag">Date Tables</span>
        <span class="tool-tag">DAX: SUM</span>
        <span class="tool-tag">DAX: COUNT</span>
        <span class="tool-tag">DAX: CALCULATE</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A working data model with related tables, a Date table, and at least 3 DAX measures.</p>
      </div>
    </div>
  </div>

</div>

<!-- WEEKEND 4 -->
<div class="weekend-band">
  <div class="weekend-tag">Weekend 4</div>
  <div class="weekend-sub">Saturday &amp; Sunday &middot; Dashboards, Publishing &amp; Capstone</div>
  <div class="weekend-rule"></div>
</div>

<div class="days-grid last">

  <!-- DAY 7 -->
  <div class="day-card pbi-card">
    <div class="day-header">
      <div class="day-number">Day 07 &middot; Saturday</div>
      <div class="day-tag pbi-tag">Power BI</div>
    </div>
    <div class="day-title">Interactive Dashboards &amp; Storytelling</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Build multi-visual pages with KPI cards, charts, and a table</li>
        <li>Add slicers, cross-filtering, and drill-through navigation</li>
        <li>Apply visual design principles and a consistent report theme</li>
        <li>Remove chart junk and use color with purpose</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">KPI Cards</span>
        <span class="tool-tag">Charts</span>
        <span class="tool-tag">Slicers</span>
        <span class="tool-tag">Drill Through</span>
        <span class="tool-tag">Visual Design Principles</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A multi-page interactive Power BI report with slicers, KPI cards, and drill-through navigation.</p>
      </div>
    </div>
  </div>

  <!-- DAY 8 CAPSTONE -->
  <div class="day-card pbi-card">
    <div class="day-header">
      <div class="day-number">Day 08 &middot; Sunday</div>
      <div class="day-tag pbi-tag">Power BI Capstone</div>
    </div>
    <div class="day-title">Power BI Capstone &amp; Portfolio Publishing</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Publish a report to the Power BI Service and share a link</li>
        <li>Export a PDF version for the portfolio</li>
        <li>Write a LinkedIn post showcasing the dashboard and insights</li>
        <li>Present final project findings to the cohort in under 5 minutes</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Publish to Service</span>
        <span class="tool-tag">Share Reports</span>
        <span class="tool-tag">Portfolio Building</span>
        <span class="tool-tag">LinkedIn Posting</span>
        <span class="tool-tag">Presentation Skills</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A published Power BI dashboard, a LinkedIn post, and a presented final project. <strong>Portfolio Project 2.</strong></p>
      </div>
    </div>
  </div>

</div>


<!-- FINAL CAPSTONE SUMMARY -->
<div class="capstone-wrap">
  <div class="capstone-inner">
    <div class="capstone-left">
      <h3>Final Project Brief</h3>
      <p>Students receive a raw business dataset on Day 1. By Day 8 they have cleaned it in Excel, built a pivot dashboard, transformed and modeled it in Power BI, and published an interactive report &mdash; the project they post to LinkedIn.</p>
    </div>
    <div class="capstone-right">
      <div class="capstone-item">
        <div class="ci-label">Excel Capstone (Day 4)</div>
        <p>A professional Excel dashboard with pivot tables, slicers, and KPI cards answering at least 3 business questions.</p>
      </div>
      <div class="capstone-item">
        <div class="ci-label">Power BI Capstone (Day 8)</div>
        <p>A published multi-page Power BI report with DAX measures, slicers, drill-through, and a shared link in the Service.</p>
      </div>
      <div class="capstone-item">
        <div class="ci-label">LinkedIn Post</div>
        <p>Each student posts a dashboard screenshot with a short write-up of the insights found &mdash; building a public portfolio.</p>
      </div>
      <div class="capstone-item">
        <div class="ci-label">Peer Presentation</div>
        <p>Students present their final project to the cohort. Teachers evaluate data accuracy, visual clarity, and insight quality.</p>
      </div>
    </div>
  </div>
</div>


<!-- OUTCOMES STRIP -->
<div class="outcomes">
  <h2>What Students Graduate With</h2>
  <div class="outcomes-grid">
    <div class="outcome-pill"><div class="op-num">01</div><p>2 completed portfolio projects (Excel + Power BI)</p></div>
    <div class="outcome-pill"><div class="op-num">02</div><p>A LinkedIn project post and growing public portfolio</p></div>
    <div class="outcome-pill"><div class="op-num">03</div><p>Confidence using Excel and Power BI on real datasets</p></div>
    <div class="outcome-pill"><div class="op-num">04</div><p>A Certificate of Completion</p></div>
    <div class="outcome-pill"><div class="op-num">05</div><p>A career roadmap for the data analyst path</p></div>
    <div class="outcome-pill"><div class="op-num">06</div><p>Ongoing community access</p></div>
  </div>
</div>


<!-- SKILLS OVERVIEW -->
<div class="skills-section">
  <h2>Skills Students Leave With</h2>
  <p class="sub">Verified by project work, not just attendance.</p>
  <div class="skills-grid">
    <div class="skill-block"><div class="sk-num excel-num">01</div><h4>Data Cleaning</h4><p>Students clean messy, real-world datasets using Excel functions and Power Query transformations.</p></div>
    <div class="skill-block"><div class="sk-num excel-num">02</div><h4>Analytical Formulas</h4><p>Students write IF, SUMIF, VLOOKUP, XLOOKUP, and INDEX/MATCH formulas without a reference sheet.</p></div>
    <div class="skill-block"><div class="sk-num excel-num">03</div><h4>Pivot Tables &amp; Charts</h4><p>Students build pivot tables from scratch and connect slicers across multiple summaries and charts.</p></div>
    <div class="skill-block"><div class="sk-num excel-num">04</div><h4>Excel Dashboards</h4><p>Students produce a single-page interactive Excel dashboard with consistent formatting.</p></div>
    <div class="skill-block"><div class="sk-num pbi-num">05</div><h4>Power Query</h4><p>Students transform and load data into Power BI using Power Query without writing code.</p></div>
    <div class="skill-block"><div class="sk-num pbi-num">06</div><h4>Data Modeling &amp; DAX</h4><p>Students build relationships, a Date table, and basic DAX measures in the Model view.</p></div>
    <div class="skill-block"><div class="sk-num pbi-num">07</div><h4>Power BI Reports</h4><p>Students build multi-page interactive reports with drill-through, slicers, and KPI cards.</p></div>
    <div class="skill-block"><div class="sk-num pbi-num">08</div><h4>Publishing &amp; Sharing</h4><p>Students publish to the Power BI Service, generate share links, and export reports to PDF.</p></div>
  </div>
</div>


<!-- FOOTER -->
<div class="footer">
  <div class="footer-brand">The Digital College &nbsp;<span>/</span>&nbsp; Data with Miss Mailiana</div>
  <div class="footer-note">EP Track &nbsp;&bull;&nbsp; Excel &amp; Power BI &nbsp;&bull;&nbsp; 8-Day Weekend Program &nbsp;&bull;&nbsp; The Data Foundation Class</div>
</div>

</body>
</html>
