<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Haider Ali. A line chart of S&P 500 companies fanning out from one starting point.">
</picture>

<sub>Each line is one S&P 500 company, measured from 1 October 2026. The prices come from <a href="https://github.com/thehaiderali/dav-medallion-pipeline">my own pipeline</a>, and <a href="https://github.com/thehaiderali/thehaiderali/blob/main/scripts/draw_header.py">a small script</a> redraws the chart every week.</sub>

<br>

I'm a full-stack developer. I build web apps and the data pipelines behind charts like this one.

**[S&P 500 lakehouse](https://github.com/thehaiderali/dav-medallion-pipeline)**<br>
A scheduled job commits one more day of prices every night. Databricks takes them from raw files to tables ready for Power BI. Loading the same day twice changes nothing in the clean tables, and bad rows are set aside with a reason.<br>
<sub>Python, PySpark, Delta Lake, GitHub Actions</sub>

**[CONTREON](https://github.com/thehaiderali/contreon)**<br>
A membership platform where creators sell subscriptions and get paid through Stripe Connect. It has video, chat, audio transcription and creator analytics. I wrote frontend and backend code in a team of three.<br>
<sub>React, Node.js, MongoDB, Stripe, Mux</sub>

**[Tic-tac-toe over WebSockets](https://github.com/thehaiderali/game)**<br>
Two browsers, one board, and a server that does the refereeing. It pairs the players, rejects moves made out of turn and calls the winner.<br>
<sub>JavaScript, Node.js, ws</sub>

<br>

[thehaiderali.com](https://thehaiderali.com/) &nbsp;/&nbsp; [LinkedIn](https://www.linkedin.com/in/thehaideraly/)
