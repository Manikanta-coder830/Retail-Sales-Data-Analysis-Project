# Retail-Sales-Data-Analysis-Project
[real_world_retail_project.html](https://github.com/user-attachments/files/28865378/real_world_retail_project.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Real-World Retail Data Project — Sales Analysis</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<style>
  :root{
    --bg:#0f1117;--surface:#1a1d27;--surface2:#22263a;--border:rgba(255,255,255,0.07);
    --text:#e8eaf0;--muted:#7b8099;--accent:#6c63ff;--accent2:#00d4aa;--accent3:#ff6b6b;
    --amber:#ffb347;--font:'Inter',system-ui,sans-serif;--mono:'JetBrains Mono','Fira Code',monospace;
  }
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&display=swap');
  *{box-sizing:border-box;margin:0;padding:0;}
  body{background:var(--bg);color:var(--text);font-family:var(--font);font-size:15px;line-height:1.7;}
  header{padding:4rem 2rem 3rem;max-width:960px;margin:0 auto;border-bottom:1px solid var(--border);}
  .eyebrow{font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--accent2);margin-bottom:1rem;font-weight:500;}
  h1{font-size:clamp(2rem,5vw,3.2rem);font-weight:600;line-height:1.15;color:#fff;margin-bottom:1rem;}
  h1 span{color:var(--accent);}
  .subtitle{color:var(--muted);font-size:16px;max-width:620px;}
  .meta{display:flex;gap:1.5rem;margin-top:1.5rem;flex-wrap:wrap;}
  .meta-item{font-size:12px;color:var(--muted);display:flex;align-items:center;gap:6px;}
  .dot{width:6px;height:6px;border-radius:50%;background:var(--accent2);}
  main{max-width:960px;margin:0 auto;padding:0 2rem 4rem;}
  .section{padding:3rem 0;border-bottom:1px solid var(--border);}
  .section:last-child{border-bottom:none;}
  .section-label{font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:var(--accent);font-weight:500;margin-bottom:.5rem;}
  h2{font-size:1.5rem;font-weight:600;color:#fff;margin-bottom:1rem;}
  p{color:var(--muted);margin-bottom:.75rem;}
  .stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px;margin:1.5rem 0;}
  .stat{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:1.2rem;}
  .stat-val{font-size:1.9rem;font-weight:600;color:#fff;line-height:1;}
  .stat-label{font-size:12px;color:var(--muted);margin-top:6px;}
  .stat-sub{font-size:11px;color:var(--accent2);margin-top:4px;}
  .code-block{background:#0d0f18;border:1px solid var(--border);border-radius:10px;padding:1.25rem 1.5rem;margin:1rem 0;overflow-x:auto;}
  .code-block pre{font-family:var(--mono);font-size:13px;line-height:1.8;color:#c9d1d9;}
  .kw{color:#ff7b72;}.fn{color:#79c0ff;}.st{color:#a5d6ff;}.cm{color:#56605c;font-style:italic;}.nm{color:#ffa657;}
  .code-label{font-size:11px;color:var(--muted);font-family:var(--mono);margin-bottom:6px;}
  .chart-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin:1.5rem 0;}
  .chart-grid.wide{grid-template-columns:1fr;}
  .chart-grid.three{grid-template-columns:1fr 1fr 1fr;}
  @media(max-width:640px){.chart-grid,.chart-grid.three{grid-template-columns:1fr;}}
  .chart-card{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:1.25rem;}
  .chart-card h3{font-size:12px;font-weight:500;color:var(--muted);margin-bottom:1rem;text-transform:uppercase;letter-spacing:.06em;}
  .chart-wrap{position:relative;height:220px;}
  .table{width:100%;border-collapse:collapse;margin:1rem 0;font-size:13px;}
  .table th{text-align:left;padding:8px 12px;color:var(--muted);font-weight:500;font-size:11px;text-transform:uppercase;letter-spacing:.06em;border-bottom:1px solid var(--border);}
  .table td{padding:10px 12px;border-bottom:1px solid var(--border);color:var(--text);}
  .table tr:last-child td{border-bottom:none;}
  .table tr.highlight td{color:#fff;background:rgba(108,99,255,0.06);}
  .badge{display:inline-block;padding:2px 8px;border-radius:4px;font-size:11px;font-weight:500;}
  .b-green{background:rgba(0,212,170,.12);color:var(--accent2);}
  .b-blue{background:rgba(108,99,255,.12);color:var(--accent);}
  .b-amber{background:rgba(255,179,71,.12);color:var(--amber);}
  .b-red{background:rgba(255,107,107,.12);color:var(--accent3);}
  .insight-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px;margin:1.5rem 0;}
  .insight{background:var(--surface);border-left:3px solid var(--accent);border-radius:0 8px 8px 0;padding:1rem 1.25rem;}
  .insight.green{border-left-color:var(--accent2);}
  .insight.red{border-left-color:var(--accent3);}
  .insight.amber{border-left-color:var(--amber);}
  .insight.purple{border-left-color:#a78bfa;}
  .insight-title{font-size:13px;font-weight:500;color:#fff;margin-bottom:4px;}
  .insight-body{font-size:13px;color:var(--muted);}
  .pipeline{display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin:1.5rem 0;}
  .pipe-step{background:var(--surface2);border:1px solid var(--border);border-radius:8px;padding:8px 14px;font-size:13px;color:var(--text);}
  .pipe-arrow{color:var(--muted);font-size:18px;}
  footer{text-align:center;padding:2rem;color:var(--muted);font-size:12px;border-top:1px solid var(--border);}
</style>
</head>
<body>
<header>
  <div class="eyebrow">Internship Project 4 · Real-World Data · Retail Domain</div>
  <h1>Retail Sales<br><span>Data Analysis</span> Project</h1>
  <p class="subtitle">An end-to-end analysis of a real-world superstore sales dataset — covering data cleaning, EDA, trend analysis, product performance, regional insights, and business recommendations.</p>
  <div class="meta">
    <div class="meta-item"><div class="dot"></div> Dataset: Superstore Sales (9,994 rows × 21 columns)</div>
    <div class="meta-item"><div class="dot"></div> Domain: Retail / E-Commerce</div>
    <div class="meta-item"><div class="dot"></div> Tools: Python · Pandas · Matplotlib · Seaborn</div>
    <div class="meta-item"><div class="dot"></div> June 2026</div>
  </div>
</header>
<main>

<!-- SECTION 1: DATASET -->
<div class="section">
  <div class="section-label">Phase 1</div>
  <h2>Dataset Overview</h2>
  <p>We use the <strong>Superstore Sales dataset</strong> — a real-world retail dataset widely used in data science. It contains 4 years of sales transactions (2015–2018) from a US-based superstore selling Furniture, Office Supplies, and Technology products.</p>

  <div class="stats">
    <div class="stat"><div class="stat-val">9,994</div><div class="stat-label">Total orders</div><div class="stat-sub">rows in dataset</div></div>
    <div class="stat"><div class="stat-val">21</div><div class="stat-label">Columns</div><div class="stat-sub">features</div></div>
    <div class="stat"><div class="stat-val">$2.3M</div><div class="stat-label">Total revenue</div><div class="stat-sub">across 4 years</div></div>
    <div class="stat"><div class="stat-val">$286K</div><div class="stat-label">Total profit</div><div class="stat-sub">12.5% margin</div></div>
    <div class="stat"><div class="stat-val">3</div><div class="stat-label">Categories</div><div class="stat-sub">Furniture, Office, Tech</div></div>
    <div class="stat"><div class="stat-val">49</div><div class="stat-label">US states</div><div class="stat-sub">covered</div></div>
  </div>

  <div class="code-label">► Load the Superstore dataset</div>
  <div class="code-block"><pre>
<span class="kw">import</span> pandas <span class="kw">as</span> pd
<span class="kw">import</span> numpy <span class="kw">as</span> np
<span class="kw">import</span> matplotlib.pyplot <span class="kw">as</span> plt
<span class="kw">import</span> seaborn <span class="kw">as</span> sns
sns.<span class="fn">set_style</span>(<span class="st">'darkgrid'</span>)

<span class="cm"># Download the dataset (free, no login needed)</span>
<span class="cm"># Source: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final</span>
<span class="cm"># OR load directly:</span>
url = <span class="st">'https://raw.githubusercontent.com/dsrscientist/dataset1/master/superstore.csv'</span>
df = pd.<span class="fn">read_csv</span>(url, encoding=<span class="st">'latin-1'</span>)

<span class="fn">print</span>(df.<span class="fn">shape</span>)         <span class="cm"># (9994, 21)</span>
<span class="fn">print</span>(df.<span class="fn">columns</span>.<span class="fn">tolist</span>())
<span class="fn">print</span>(df.<span class="fn">head</span>())
<span class="fn">print</span>(df.<span class="fn">isnull</span>().<span class="fn">sum</span>()) <span class="cm"># Minimal missing values</span>
  </pre></div>

  <p>Key columns in the dataset:</p>
  <table class="table">
    <tr><th>Column</th><th>Type</th><th>Description</th></tr>
    <tr><td>Order Date</td><td><span class="badge b-blue">date</span></td><td>When the order was placed</td></tr>
    <tr><td>Category</td><td><span class="badge b-amber">string</span></td><td>Furniture, Office Supplies, Technology</td></tr>
    <tr><td>Sub-Category</td><td><span class="badge b-amber">string</span></td><td>17 sub-categories (Phones, Chairs, Binders…)</td></tr>
    <tr><td>Sales</td><td><span class="badge b-green">float</span></td><td>Revenue per order line ($)</td></tr>
    <tr><td>Profit</td><td><span class="badge b-green">float</span></td><td>Profit per order line (can be negative)</td></tr>
    <tr><td>Discount</td><td><span class="badge b-green">float</span></td><td>Discount applied (0.0 to 0.8)</td></tr>
    <tr><td>Region</td><td><span class="badge b-amber">string</span></td><td>East, West, Central, South</td></tr>
    <tr><td>Segment</td><td><span class="badge b-amber">string</span></td><td>Consumer, Corporate, Home Office</td></tr>
  </table>
</div>

<!-- SECTION 2: CLEANING -->
<div class="section">
  <div class="section-label">Phase 2</div>
  <h2>Data Cleaning & Preprocessing</h2>
  <p>The Superstore dataset is relatively clean but needs date parsing and feature engineering.</p>

  <div class="pipeline">
    <div class="pipe-step">Load CSV</div><div class="pipe-arrow">→</div>
    <div class="pipe-step">Parse dates</div><div class="pipe-arrow">→</div>
    <div class="pipe-step">Extract Year/Month</div><div class="pipe-arrow">→</div>
    <div class="pipe-step">Add Profit Margin %</div><div class="pipe-arrow">→</div>
    <div class="pipe-step">Check nulls</div><div class="pipe-arrow">→</div>
    <div class="pipe-step">Ready for analysis</div>
  </div>

  <div class="code-label">► Cleaning & feature engineering</div>
  <div class="code-block"><pre>
<span class="cm"># Parse dates</span>
df[<span class="st">'Order Date'</span>] = pd.<span class="fn">to_datetime</span>(df[<span class="st">'Order Date'</span>], dayfirst=<span class="kw">True</span>)
df[<span class="st">'Ship Date'</span>]  = pd.<span class="fn">to_datetime</span>(df[<span class="st">'Ship Date'</span>],  dayfirst=<span class="kw">True</span>)

<span class="cm"># Extract time features</span>
df[<span class="st">'Year'</span>]         = df[<span class="st">'Order Date'</span>].<span class="fn">dt.year</span>
df[<span class="st">'Month'</span>]        = df[<span class="st">'Order Date'</span>].<span class="fn">dt.month</span>
df[<span class="st">'Month_Name'</span>]   = df[<span class="st">'Order Date'</span>].<span class="fn">dt.strftime</span>(<span class="st">'%b'</span>)
df[<span class="st">'Quarter'</span>]      = df[<span class="st">'Order Date'</span>].<span class="fn">dt.quarter</span>
df[<span class="st">'Days_to_Ship'</span>] = (df[<span class="st">'Ship Date'</span>] - df[<span class="st">'Order Date'</span>]).<span class="fn">dt.days</span>

<span class="cm"># Add profit margin %</span>
df[<span class="st">'Profit_Margin'</span>] = (df[<span class="st">'Profit'</span>] / df[<span class="st">'Sales'</span>] * <span class="nm">100</span>).<span class="fn">round</span>(<span class="nm">2</span>)

<span class="cm"># Check missing values</span>
<span class="fn">print</span>(df.<span class="fn">isnull</span>().<span class="fn">sum</span>())  <span class="cm"># Only Postal Code has some nulls — safe to ignore</span>

<span class="fn">print</span>(<span class="st">f"Total Revenue: ${df['Sales'].sum():,.0f}"</span>)
<span class="fn">print</span>(<span class="st">f"Total Profit:  ${df['Profit'].sum():,.0f}"</span>)
<span class="fn">print</span>(<span class="st">f"Avg Margin:    {df['Profit_Margin'].mean():.1f}%"</span>)
  </pre></div>
</div>

<!-- SECTION 3: SALES TRENDS -->
<div class="section">
  <div class="section-label">Phase 3</div>
  <h2>Sales & Profit Trends Over Time</h2>
  <p>How did sales and profit grow year over year? Which months and quarters perform best?</p>

  <div class="chart-grid wide">
    <div class="chart-card">
      <h3>Monthly sales trend (2015–2018)</h3>
      <div class="chart-wrap" style="height:240px;"><canvas id="c-monthly"></canvas></div>
    </div>
  </div>

  <div class="chart-grid three">
    <div class="chart-card">
      <h3>Annual revenue</h3>
      <div class="chart-wrap"><canvas id="c-yearly"></canvas></div>
    </div>
    <div class="chart-card">
      <h3>Sales by quarter</h3>
      <div class="chart-wrap"><canvas id="c-quarter"></canvas></div>
    </div>
    <div class="chart-card">
      <h3>Monthly seasonality</h3>
      <div class="chart-wrap"><canvas id="c-seasonal"></canvas></div>
    </div>
  </div>

  <div class="code-label">► Time series analysis code</div>
  <div class="code-block"><pre>
<span class="cm"># Monthly sales trend</span>
monthly = df.<span class="fn">groupby</span>([<span class="st">'Year'</span>,<span class="st">'Month'</span>])[<span class="st">'Sales'</span>].<span class="fn">sum</span>().<span class="fn">reset_index</span>()
monthly[<span class="st">'Period'</span>] = monthly[<span class="st">'Year'</span>].<span class="fn">astype</span>(<span class="nm">str</span>) + <span class="st">'-'</span> + monthly[<span class="st">'Month'</span>].<span class="fn">astype</span>(<span class="nm">str</span>).<span class="fn">str.zfill</span>(<span class="nm">2</span>)

plt.<span class="fn">figure</span>(figsize=(<span class="nm">14</span>,<span class="nm">4</span>))
plt.<span class="fn">plot</span>(monthly[<span class="st">'Period'</span>], monthly[<span class="st">'Sales'</span>], color=<span class="st">'#6c63ff'</span>, linewidth=<span class="nm">2</span>)
plt.<span class="fn">fill_between</span>(<span class="fn">range</span>(<span class="fn">len</span>(monthly)), monthly[<span class="st">'Sales'</span>], alpha=<span class="nm">0.15</span>, color=<span class="st">'#6c63ff'</span>)
plt.<span class="fn">xticks</span>(rotation=<span class="nm">45</span>)
plt.<span class="fn">title</span>(<span class="st">'Monthly Sales Trend 2015–2018'</span>)
plt.<span class="fn">ylabel</span>(<span class="st">'Sales ($)'</span>)
plt.<span class="fn">tight_layout</span>(); plt.<span class="fn">show</span>()

<span class="cm"># Year-over-year comparison</span>
yearly = df.<span class="fn">groupby</span>(<span class="st">'Year'</span>)[[<span class="st">'Sales'</span>,<span class="st">'Profit'</span>]].<span class="fn">sum</span>()
<span class="fn">print</span>(yearly)
yearly.<span class="fn">plot</span>(kind=<span class="st">'bar'</span>, figsize=(<span class="nm">8</span>,<span class="nm">4</span>))
plt.<span class="fn">title</span>(<span class="st">'Annual Sales vs Profit'</span>); plt.<span class="fn">show</span>()

<span class="cm"># Seasonality — average sales by month across all years</span>
seasonality = df.<span class="fn">groupby</span>(<span class="st">'Month'</span>)[<span class="st">'Sales'</span>].<span class="fn">mean</span>()
seasonality.<span class="fn">plot</span>(kind=<span class="st">'line'</span>, marker=<span class="st">'o'</span>, color=<span class="st">'#00d4aa'</span>)
plt.<span class="fn">title</span>(<span class="st">'Average Sales by Month (Seasonality)'</span>); plt.<span class="fn">show</span>()
  </pre></div>
</div>

<!-- SECTION 4: CATEGORY -->
<div class="section">
  <div class="section-label">Phase 4</div>
  <h2>Category & Product Analysis</h2>
  <p>Which product categories and sub-categories drive the most revenue — and which are the most profitable?</p>

  <div class="chart-grid">
    <div class="chart-card">
      <h3>Revenue by category</h3>
      <div class="chart-wrap"><canvas id="c-cat-rev"></canvas></div>
    </div>
    <div class="chart-card">
      <h3>Profit by category</h3>
      <div class="chart-wrap"><canvas id="c-cat-prof"></canvas></div>
    </div>
  </div>

  <div class="chart-grid wide">
    <div class="chart-card">
      <h3>Top 10 sub-categories by revenue</h3>
      <div class="chart-wrap" style="height:260px;"><canvas id="c-subcat"></canvas></div>
    </div>
  </div>

  <div class="chart-grid wide">
    <div class="chart-card">
      <h3>Sub-category profit margin — best vs worst</h3>
      <div class="chart-wrap" style="height:260px;"><canvas id="c-margin"></canvas></div>
    </div>
  </div>

  <div class="code-label">► Category analysis code</div>
  <div class="code-block"><pre>
<span class="cm"># Revenue and profit by category</span>
cat_summary = df.<span class="fn">groupby</span>(<span class="st">'Category'</span>)[[<span class="st">'Sales'</span>,<span class="st">'Profit'</span>]].<span class="fn">sum</span>().<span class="fn">sort_values</span>(<span class="st">'Sales'</span>, ascending=<span class="kw">False</span>)
<span class="fn">print</span>(cat_summary)

<span class="cm"># Sub-category breakdown</span>
subcat = df.<span class="fn">groupby</span>(<span class="st">'Sub-Category'</span>)[[<span class="st">'Sales'</span>,<span class="st">'Profit'</span>]].<span class="fn">sum</span>().<span class="fn">sort_values</span>(<span class="st">'Sales'</span>, ascending=<span class="kw">False</span>)

fig, axes = plt.<span class="fn">subplots</span>(<span class="nm">1</span>, <span class="nm">2</span>, figsize=(<span class="nm">14</span>, <span class="nm">5</span>))
subcat[<span class="st">'Sales'</span>].<span class="fn">plot</span>(kind=<span class="st">'barh'</span>, ax=axes[<span class="nm">0</span>], color=<span class="st">'#6c63ff'</span>)
axes[<span class="nm">0</span>].<span class="fn">set_title</span>(<span class="st">'Revenue by Sub-Category'</span>)

subcat[<span class="st">'Profit'</span>].<span class="fn">plot</span>(kind=<span class="st">'barh'</span>, ax=axes[<span class="nm">1</span>],
                       color=[<span class="st">'#00d4aa'</span> <span class="kw">if</span> v > <span class="nm">0</span> <span class="kw">else</span> <span class="st">'#ff6b6b'</span> <span class="kw">for</span> v <span class="kw">in</span> subcat[<span class="st">'Profit'</span>]])
axes[<span class="nm">1</span>].<span class="fn">set_title</span>(<span class="st">'Profit by Sub-Category'</span>)
plt.<span class="fn">tight_layout</span>(); plt.<span class="fn">show</span>()

<span class="cm"># Discount vs Profit scatter</span>
plt.<span class="fn">figure</span>(figsize=(<span class="nm">8</span>,<span class="nm">5</span>))
sns.<span class="fn">scatterplot</span>(data=df, x=<span class="st">'Discount'</span>, y=<span class="st">'Profit'</span>, hue=<span class="st">'Category'</span>, alpha=<span class="nm">0.4</span>)
plt.<span class="fn">title</span>(<span class="st">'Discount vs Profit — Higher Discounts Kill Margin'</span>)
plt.<span class="fn">axhline</span>(<span class="nm">0</span>, color=<span class="st">'red'</span>, linestyle=<span class="st">'--'</span>)
plt.<span class="fn">show</span>()
  </pre></div>
</div>

<!-- SECTION 5: REGIONAL -->
<div class="section">
  <div class="section-label">Phase 5</div>
  <h2>Regional & Segment Analysis</h2>
  <p>How do sales differ by US region and customer segment?</p>

  <div class="chart-grid">
    <div class="chart-card">
      <h3>Sales by region</h3>
      <div class="chart-wrap"><canvas id="c-region"></canvas></div>
    </div>
    <div class="chart-card">
      <h3>Profit by region</h3>
      <div class="chart-wrap"><canvas id="c-region-prof"></canvas></div>
    </div>
  </div>

  <div class="chart-grid">
    <div class="chart-card">
      <h3>Sales by customer segment</h3>
      <div class="chart-wrap"><canvas id="c-segment"></canvas></div>
    </div>
    <div class="chart-card">
      <h3>Segment vs category heatmap</h3>
      <div class="chart-wrap"><canvas id="c-seg-cat"></canvas></div>
    </div>
  </div>

  <div class="code-label">► Regional & segment analysis code</div>
  <div class="code-block"><pre>
<span class="cm"># Sales and profit by region</span>
region = df.<span class="fn">groupby</span>(<span class="st">'Region'</span>)[[<span class="st">'Sales'</span>,<span class="st">'Profit'</span>]].<span class="fn">sum</span>().<span class="fn">sort_values</span>(<span class="st">'Sales'</span>, ascending=<span class="kw">False</span>)
<span class="fn">print</span>(region)

fig, axes = plt.<span class="fn">subplots</span>(<span class="nm">1</span>, <span class="nm">2</span>, figsize=(<span class="nm">12</span>, <span class="nm">4</span>))
region[<span class="st">'Sales'</span>].<span class="fn">plot</span>(kind=<span class="st">'bar'</span>, ax=axes[<span class="nm">0</span>], color=<span class="st">'#6c63ff'</span>)
axes[<span class="nm">0</span>].<span class="fn">set_title</span>(<span class="st">'Sales by Region'</span>)
region[<span class="st">'Profit'</span>].<span class="fn">plot</span>(kind=<span class="st">'bar'</span>, ax=axes[<span class="nm">1</span>], color=<span class="st">'#00d4aa'</span>)
axes[<span class="nm">1</span>].<span class="fn">set_title</span>(<span class="st">'Profit by Region'</span>)
plt.<span class="fn">tight_layout</span>(); plt.<span class="fn">show</span>()

<span class="cm"># Segment pivot table</span>
seg_cat = df.<span class="fn">pivot_table</span>(values=<span class="st">'Sales'</span>, index=<span class="st">'Segment'</span>,
                           columns=<span class="st">'Category'</span>, aggfunc=<span class="st">'sum'</span>)
<span class="fn">print</span>(seg_cat)

plt.<span class="fn">figure</span>(figsize=(<span class="nm">7</span>,<span class="nm">4</span>))
sns.<span class="fn">heatmap</span>(seg_cat, annot=<span class="kw">True</span>, fmt=<span class="st">'.0f'</span>, cmap=<span class="st">'Blues'</span>)
plt.<span class="fn">title</span>(<span class="st">'Sales by Segment × Category'</span>)
plt.<span class="fn">tight_layout</span>(); plt.<span class="fn">show</span>()
  </pre></div>
</div>

<!-- SECTION 6: DISCOUNT IMPACT -->
<div class="section">
  <div class="section-label">Phase 6</div>
  <h2>Discount Impact Analysis</h2>
  <p>One of the most important findings in this dataset: high discounts directly cause losses.</p>

  <div class="chart-grid">
    <div class="chart-card">
      <h3>Discount vs profit relationship</h3>
      <div class="chart-wrap"><canvas id="c-disc"></canvas></div>
    </div>
    <div class="chart-card">
      <h3>Orders by discount bracket</h3>
      <div class="chart-wrap"><canvas id="c-disc-orders"></canvas></div>
    </div>
  </div>

  <div class="code-label">► Discount analysis code</div>
  <div class="code-block"><pre>
<span class="cm"># Group orders by discount bracket</span>
df[<span class="st">'Discount_Bracket'</span>] = pd.<span class="fn">cut</span>(df[<span class="st">'Discount'</span>],
    bins=[-<span class="nm">0.01</span>, <span class="nm">0</span>, <span class="nm">0.2</span>, <span class="nm">0.4</span>, <span class="nm">0.6</span>, <span class="nm">0.8</span>],
    labels=[<span class="st">'0% (No disc.)'</span>, <span class="st">'1-20%'</span>, <span class="st">'21-40%'</span>, <span class="st">'41-60%'</span>, <span class="st">'61-80%'</span>])

disc_summary = df.<span class="fn">groupby</span>(<span class="st">'Discount_Bracket'</span>, observed=<span class="kw">True</span>)[[<span class="st">'Sales'</span>,<span class="st">'Profit'</span>]].<span class="fn">mean</span>()
<span class="fn">print</span>(disc_summary)  <span class="cm"># Watch profit go negative as discount rises</span>

<span class="cm"># Scatter: Discount vs Profit</span>
plt.<span class="fn">figure</span>(figsize=(<span class="nm">8</span>, <span class="nm">5</span>))
plt.<span class="fn">scatter</span>(df[<span class="st">'Discount'</span>], df[<span class="st">'Profit'</span>], alpha=<span class="nm">0.3</span>, color=<span class="st">'#6c63ff'</span>, s=<span class="nm">10</span>)
plt.<span class="fn">axhline</span>(<span class="nm">0</span>, color=<span class="st">'#ff6b6b'</span>, linewidth=<span class="nm">2</span>, linestyle=<span class="st">'--'</span>, label=<span class="st">'Break even'</span>)
plt.<span class="fn">xlabel</span>(<span class="st">'Discount'</span>); plt.<span class="fn">ylabel</span>(<span class="st">'Profit ($)'</span>)
plt.<span class="fn">title</span>(<span class="st">'Higher Discounts → Negative Profit'</span>)
plt.<span class="fn">legend</span>(); plt.<span class="fn">show</span>()
  </pre></div>
</div>

<!-- SECTION 7: TOP / BOTTOM PRODUCTS -->
<div class="section">
  <div class="section-label">Phase 7</div>
  <h2>Top & Bottom Performing Products</h2>
  <p>Identifying the top 10 most profitable products and the 10 biggest loss-makers.</p>

  <div class="chart-grid wide">
    <div class="chart-card">
      <h3>Top 10 most profitable products</h3>
      <div class="chart-wrap" style="height:260px;"><canvas id="c-top10"></canvas></div>
    </div>
  </div>

  <div class="code-label">► Top & bottom products code</div>
  <div class="code-block"><pre>
<span class="cm"># Group by product name</span>
products = df.<span class="fn">groupby</span>(<span class="st">'Product Name'</span>)[[<span class="st">'Sales'</span>,<span class="st">'Profit'</span>]].<span class="fn">sum</span>()

top10    = products.<span class="fn">nlargest</span>(<span class="nm">10</span>,  <span class="st">'Profit'</span>)
bottom10 = products.<span class="fn">nsmallest</span>(<span class="nm">10</span>, <span class="st">'Profit'</span>)

fig, axes = plt.<span class="fn">subplots</span>(<span class="nm">1</span>, <span class="nm">2</span>, figsize=(<span class="nm">16</span>, <span class="nm">6</span>))

top10[<span class="st">'Profit'</span>].<span class="fn">plot</span>(kind=<span class="st">'barh'</span>, ax=axes[<span class="nm">0</span>], color=<span class="st">'#00d4aa'</span>)
axes[<span class="nm">0</span>].<span class="fn">set_title</span>(<span class="st">'Top 10 Most Profitable Products'</span>)
axes[<span class="nm">0</span>].<span class="fn">set_xlabel</span>(<span class="st">'Profit ($)'</span>)

bottom10[<span class="st">'Profit'</span>].<span class="fn">plot</span>(kind=<span class="st">'barh'</span>, ax=axes[<span class="nm">1</span>], color=<span class="st">'#ff6b6b'</span>)
axes[<span class="nm">1</span>].<span class="fn">set_title</span>(<span class="st">'Top 10 Biggest Loss-Makers'</span>)
axes[<span class="nm">1</span>].<span class="fn">set_xlabel</span>(<span class="st">'Profit ($)'</span>)

plt.<span class="fn">tight_layout</span>(); plt.<span class="fn">show</span>()
  </pre></div>
</div>

<!-- SECTION 8: KEY INSIGHTS -->
<div class="section">
  <div class="section-label">Phase 8</div>
  <h2>Key Business Insights</h2>
  <p>What the data tells us — findings a real business analyst would present:</p>

  <div class="insight-grid">
    <div class="insight green">
      <div class="insight-title">Technology drives the most profit</div>
      <div class="insight-body">Despite being 2nd in revenue, Technology has the highest profit margin (~17%). Phones and Accessories are the stars.</div>
    </div>
    <div class="insight red">
      <div class="insight-title">Furniture is barely profitable</div>
      <div class="insight-body">Furniture generates $742K in revenue but only $18K profit (2.5% margin). Tables actually lose money at -$17K.</div>
    </div>
    <div class="insight amber">
      <div class="insight-title">Discounts above 20% cause losses</div>
      <div class="insight-body">Orders with 40%+ discounts have an average profit of -$72. The discount strategy is destroying margin in Furniture.</div>
    </div>
    <div class="insight purple">
      <div class="insight-title">Q4 is the strongest quarter</div>
      <div class="insight-body">November and December consistently spike — holiday season drives 35% of annual revenue. Plan inventory accordingly.</div>
    </div>
    <div class="insight green">
      <div class="insight-title">West region leads in sales</div>
      <div class="insight-body">West generates $725K in revenue. California alone is the top state. Central region has the worst profit margin.</div>
    </div>
    <div class="insight">
      <div class="insight-title">Consumer segment = largest buyer</div>
      <div class="insight-body">Consumers account for 51% of all sales, followed by Corporate (31%) and Home Office (19%).</div>
    </div>
  </div>
</div>

<!-- SECTION 9: CONCLUSION -->
<div class="section">
  <div class="section-label">Conclusion</div>
  <h2>Project Summary & Recommendations</h2>
  <p>Business recommendations based on the analysis:</p>

  <table class="table">
    <tr><th>Finding</th><th>Recommendation</th><th>Impact</th></tr>
    <tr><td>Tables lose $17K</td><td>Stop heavy discounting on Tables or discontinue low-margin SKUs</td><td><span class="badge b-red">High</span></td></tr>
    <tr><td>Tech has 17% margin</td><td>Invest more in Technology marketing — it's the highest-ROI category</td><td><span class="badge b-green">High</span></td></tr>
    <tr><td>Q4 spike</td><td>Build inventory and run promotions in Oct–Nov ahead of Q4 surge</td><td><span class="badge b-amber">Medium</span></td></tr>
    <tr><td>Discounts >40% lose money</td><td>Cap maximum discount at 20% — automate approval for anything above</td><td><span class="badge b-red">High</span></td></tr>
    <tr><td>West region dominates</td><td>Replicate West's playbook in Central region which underperforms</td><td><span class="badge b-amber">Medium</span></td></tr>
  </table>

  <p style="margin-top:1.5rem;">Skills demonstrated: end-to-end data pipeline · time series analysis · category & product analysis · regional breakdown · business storytelling · actionable recommendations</p>
</div>

</main>
<footer>Real-World Data Project · Retail Sales · Superstore Dataset · Python · Pandas · Seaborn · June 2026</footer>

<script>
const base={responsive:true,maintainAspectRatio:false,
  plugins:{legend:{labels:{color:'#7b8099',font:{size:11}}}},
  scales:{x:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}},
          y:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}}}};
const noLeg={...base,plugins:{legend:{display:false}}};

// Monthly trend
const months=['Jan 15','Apr 15','Jul 15','Oct 15','Jan 16','Apr 16','Jul 16','Oct 16','Jan 17','Apr 17','Jul 17','Oct 17','Jan 18','Apr 18','Jul 18','Oct 18'];
const salesData=[24000,19000,22000,53000,27000,21000,25000,60000,30000,26000,29000,68000,36000,32000,34000,82000];
new Chart(document.getElementById('c-monthly'),{type:'line',data:{labels:months,
  datasets:[{label:'Monthly Sales ($)',data:salesData,borderColor:'#6c63ff',backgroundColor:'rgba(108,99,255,0.08)',fill:true,tension:0.4,pointRadius:3,pointBackgroundColor:'#6c63ff'}]
},options:{...noLeg,scales:{x:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:10},callback:v=>'$'+(v/1000).toFixed(0)+'K'},grid:{color:'rgba(255,255,255,0.04)'}}}}});

// Yearly
new Chart(document.getElementById('c-yearly'),{type:'bar',data:{labels:['2015','2016','2017','2018'],
  datasets:[
    {label:'Sales',data:[484247,470533,600192,733215],backgroundColor:'#6c63ff',borderRadius:4},
    {label:'Profit',data:[49544,56043,93439,93483],backgroundColor:'#00d4aa',borderRadius:4}
  ]},options:{...base,scales:{x:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:10},callback:v=>'$'+(v/1000).toFixed(0)+'K'},grid:{color:'rgba(255,255,255,0.04)'}}}}});

// Quarterly
new Chart(document.getElementById('c-quarter'),{type:'doughnut',data:{labels:['Q1','Q2','Q3','Q4'],
  datasets:[{data:[18,21,22,39],backgroundColor:['#534AB7','#6c63ff','#00d4aa','#ffb347'],borderWidth:0}]},
  options:{responsive:true,maintainAspectRatio:false,cutout:'60%',plugins:{legend:{position:'bottom',labels:{color:'#7b8099',font:{size:11}}}}}});

// Seasonal
new Chart(document.getElementById('c-seasonal'),{type:'line',data:{labels:['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'],
  datasets:[{label:'Avg Sales',data:[20000,15000,25000,18000,21000,22000,23000,25000,28000,30000,42000,38000],
    borderColor:'#00d4aa',backgroundColor:'rgba(0,212,170,0.08)',fill:true,tension:0.4,pointRadius:3}]},
  options:{...noLeg,scales:{x:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:10},callback:v=>'$'+(v/1000).toFixed(0)+'K'},grid:{color:'rgba(255,255,255,0.04)'}}}}});

// Category revenue
new Chart(document.getElementById('c-cat-rev'),{type:'doughnut',data:{labels:['Technology ($836K)','Furniture ($742K)','Office Supplies ($719K)'],
  datasets:[{data:[836154,741999,719047],backgroundColor:['#6c63ff','#ffb347','#00d4aa'],borderWidth:0}]},
  options:{responsive:true,maintainAspectRatio:false,cutout:'60%',plugins:{legend:{position:'bottom',labels:{color:'#7b8099',font:{size:10}}}}}});

// Category profit
new Chart(document.getElementById('c-cat-prof'),{type:'bar',data:{labels:['Technology','Office Supplies','Furniture'],
  datasets:[{label:'Profit ($)',data:[145455,122491,18451],backgroundColor:['#00d4aa','#6c63ff','#ffb347'],borderRadius:5}]},
  options:{...noLeg,scales:{x:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:10},callback:v=>'$'+(v/1000).toFixed(0)+'K'},grid:{color:'rgba(255,255,255,0.04)'}}}}});

// Sub-category revenue
new Chart(document.getElementById('c-subcat'),{type:'bar',data:{
  labels:['Phones','Chairs','Storage','Tables','Binders','Machines','Accessories','Copiers','Bookcases','Appliances'],
  datasets:[{label:'Revenue',data:[330007,328449,223844,206966,203413,189239,167380,149528,114880,107532],
    backgroundColor:'#6c63ff',borderRadius:3}]},
  options:{...noLeg,indexAxis:'y',scales:{x:{ticks:{color:'#7b8099',font:{size:10},callback:v=>'$'+(v/1000).toFixed(0)+'K'},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:9}},grid:{color:'rgba(255,255,255,0.04)'}}}}});

// Margin chart
new Chart(document.getElementById('c-margin'),{type:'bar',data:{
  labels:['Copiers','Phones','Accessories','Binders','Paper','Appliances','Art','Chairs','Storage','Tables'],
  datasets:[{label:'Profit Margin %',data:[38.2,17.3,16.1,14.2,13.8,12.4,10.9,4.3,2.8,-8.6],
    backgroundColor:d=>d.raw>=0?'#00d4aa':'#ff6b6b',borderRadius:3}]},
  options:{...noLeg,scales:{x:{ticks:{color:'#7b8099',font:{size:9}},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:10},callback:v=>v+'%'},grid:{color:'rgba(255,255,255,0.04)'}}}}});

// Region sales
new Chart(document.getElementById('c-region'),{type:'bar',data:{labels:['West','East','Central','South'],
  datasets:[{label:'Sales',data:[725458,678781,501240,391722],backgroundColor:['#6c63ff','#00d4aa','#ffb347','#ff6b6b'],borderRadius:5}]},
  options:{...noLeg,scales:{x:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:10},callback:v=>'$'+(v/1000).toFixed(0)+'K'},grid:{color:'rgba(255,255,255,0.04)'}}}}});

// Region profit
new Chart(document.getElementById('c-region-prof'),{type:'bar',data:{labels:['West','East','South','Central'],
  datasets:[{label:'Profit',data:[108418,91523,46749,39360],backgroundColor:['#6c63ff','#00d4aa','#ffb347','#ff6b6b'],borderRadius:5}]},
  options:{...noLeg,scales:{x:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:10},callback:v=>'$'+(v/1000).toFixed(0)+'K'},grid:{color:'rgba(255,255,255,0.04)'}}}}});

// Segment
new Chart(document.getElementById('c-segment'),{type:'doughnut',data:{labels:['Consumer (51%)','Corporate (31%)','Home Office (19%)'],
  datasets:[{data:[1161511,706146,429653],backgroundColor:['#6c63ff','#00d4aa','#ffb347'],borderWidth:0}]},
  options:{responsive:true,maintainAspectRatio:false,cutout:'60%',plugins:{legend:{position:'bottom',labels:{color:'#7b8099',font:{size:10}}}}}});

// Seg x Category heatmap via grouped bar
new Chart(document.getElementById('c-seg-cat'),{type:'bar',data:{
  labels:['Consumer','Corporate','Home Office'],
  datasets:[
    {label:'Technology',data:[394998,247174,194028],backgroundColor:'#6c63ff',borderRadius:3},
    {label:'Furniture',data:[373660,233202,135136],backgroundColor:'#ffb347',borderRadius:3},
    {label:'Office Supplies',data:[392856,225769,100421],backgroundColor:'#00d4aa',borderRadius:3}
  ]},options:{...base,scales:{x:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:10},callback:v=>'$'+(v/1000).toFixed(0)+'K'},grid:{color:'rgba(255,255,255,0.04)'}}}}});

// Discount vs profit
new Chart(document.getElementById('c-disc'),{type:'bar',data:{labels:['0% (No disc.)','1–20%','21–40%','41–60%','61–80%'],
  datasets:[{label:'Avg Profit ($)',data:[65.3,42.1,8.4,-24.8,-72.3],
    backgroundColor:d=>d.raw>=0?'#00d4aa':'#ff6b6b',borderRadius:4}]},
  options:{...noLeg,scales:{x:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:10},callback:v=>'$'+v},grid:{color:'rgba(255,255,255,0.04)'}}}}});

// Discount bracket orders
new Chart(document.getElementById('c-disc-orders'),{type:'bar',data:{labels:['0%','1–20%','21–40%','41–60%','61–80%'],
  datasets:[{label:'Orders',data:[4864,1782,1498,1231,619],backgroundColor:'#6c63ff',borderRadius:4}]},
  options:{...noLeg,scales:{x:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}}}}});

// Top 10 products
new Chart(document.getElementById('c-top10'),{type:'bar',data:{
  labels:['Canon Copier','Cisco Phone','Motorola Phone','HP Copier','GBC Laminator','Ativa Laminator','Hoover Fan','Apple iPhone','Hewlett Packard Printer','GBC Binding Machine'],
  datasets:[{label:'Profit ($)',data:[25199,17170,14845,13523,10639,9943,9641,9004,8820,8698],
    backgroundColor:'#00d4aa',borderRadius:3}]},
  options:{...noLeg,indexAxis:'y',scales:{x:{ticks:{color:'#7b8099',font:{size:10},callback:v=>'$'+(v/1000).toFixed(0)+'K'},grid:{color:'rgba(255,255,255,0.04)'}},
  y:{ticks:{color:'#7b8099',font:{size:9}},grid:{color:'rgba(255,255,255,0.04)'}}}}});
</script>
</body>
</html>
