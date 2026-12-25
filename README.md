### Hi, I'm Jasmin 👋

BI developer and data engineer in Gothenburg, Sweden, working with Power BI and data since 2021. My work often starts where two systems describe the same thing in different ways, and ends with numbers people can make decisions on.

**Different sources. One answer.**

---

#### 📊 [sweden-bi-job-market](https://github.com/d3aniq/sweden-bi-job-market)

What do BI jobs in western Sweden ask for? All 7.7 million job ads in the Swedish Public Employment Service's Platsbanken from 2016 to 2026, in a medallion pipeline with dbt and DuckDB, answered in a Power BI report with the semantic model written as code (TMDL/PBIR), and 73 automated tests that also run on synthetic data in GitHub Actions on every push. Qlik has fallen from 22 to 7 percent of data ads, and the job board's own tagging never finds Databricks but counts therapy as dbt. Open data, rebuildable from source.

`dbt` `DuckDB` `Python` `Power BI` `DAX`

<a href="https://github.com/d3aniq/sweden-bi-job-market"><img src="https://raw.githubusercontent.com/d3aniq/sweden-bi-job-market/main/docs/images/02-verktygsskiftet.png" width="720" alt="Power BI report page &quot;Verktygsskiftet&quot;: share of data job ads per year 2016–2026 mentioning visualisation tools, platforms and transformation tools"></a>

#### ⚡ [sweden-power-lakehouse](https://github.com/d3aniq/sweden-power-lakehouse)

Reconciles Svenska kraftnät's hourly electricity production with Statistics Sweden's monthly figures across bronze, silver and gold on Databricks, with dbt models and 29 automated tests that also run on synthetic data in local Spark on every push. Three production types agree within 0.2 percent; solar and thermal deviate systematically, because the monthly statistics count production that never reaches the grid.

`Databricks` `PySpark` `Delta Lake` `dbt` `Unity Catalog`

```mermaid
flowchart LR
  subgraph Bronze
    mimer[bronze.mimer_production]
    seed[category_mapping<br/>seed]
  end
  subgraph Silver
    hourly[production_hourly]
  end
  subgraph Gold
    monthly[production_monthly]
    profile[hourly_profile]
    excluded[excluded_months]
    recon[source_reconciliation]
  end
  subgraph Tests
    solar{{solar_produces_at_night}}
    balance{{energy_balance_silver_to_gold}}
  end
  mimer --> hourly
  seed --> hourly
  seed --> recon
  hourly --> monthly
  hourly --> profile
  hourly --> excluded
  monthly --> recon
  hourly -.-> solar
  hourly -.-> balance
  monthly -.-> balance
```

#### <img src="assets/refstat.svg" width="24" height="24" align="top" alt=""> [RefStat](https://refstat.se/) · live since November 2025

Referee statistics for football, futsal, floorball and handball in Sweden and Norway. Fetches and parses match data from six federations' public match pages, one parser per source, and combines them into one view. API on Deno Deploy, site on Cloudflare Pages, 64 automated tests, used by active referees. Code available on request.

`Deno Deploy` `Cloudflare` `JavaScript` `Tailwind CSS` `PWA`

#### <img src="assets/fogizi.svg" width="24" height="24" align="top" alt=""> [FogiZi](https://fogizi.se/) · live since November 2026

Shows which open referee assignments in FOGIS and iBIS can be applied for without a clash, with match length per competition and travel time between venues, and applies for several at once. An application only counts as done once the federation's system confirms it, and passwords are never stored. Deno, 126 automated tests. Code available on request.

`Deno` `Deno Deploy` `JavaScript` `PWA`

---

#### Work

- **Copa Solar**, Fullstack Developer (internship), 2026: serverless AWS backend defined as code with CDK, six external data sources in one data model, CI/CD with around 100 tests. [copa-solar.github.io](https://copa-solar.github.io)
- **Captario**, BI Analyst (internship), 2024: automated manual Python ETL runs, built star schemas and Power BI dashboards used as a decision basis. [captario.com](https://captario.com/)
- **Securitas**, Team Leader with data responsibility, 2019–2023: from 2021, Power BI analysis of passenger flows across all Västtrafik lines, which steered planning for over 80 ticket inspectors. Inspections increased after it was introduced. At most, I led just over 30 people.

#### Team project

- [manufacturing-optimization-engine](https://github.com/LTU-2025-Team6/manufacturing-optimization-engine): a distributed system in C# and .NET with RabbitMQ, Docker and Google OR-Tools (Luleå University of Technology)

#### Tools

**Data and BI:** SQL, T-SQL, Python (Pandas, NumPy), Power BI, DAX, Power Query, dimensional modelling, Databricks, PySpark, Delta Lake, dbt, DuckDB  
**Cloud:** AWS (CDK, Lambda, DynamoDB, S3, API Gateway, Cognito), Azure, Deno Deploy, Cloudflare, Docker, GitHub Actions  
**Development:** C#, .NET, ASP.NET Core, Entity Framework Core, TypeScript, React, Node.js, xUnit, Vitest  
**Languages:** Swedish and English (fluent), Bosnian (native), German (good), Italian (basic)

---

Open to BI developer, data engineer and analytics engineer roles in the Gothenburg area, on-site, hybrid or remote. Available now.

[dzanic.se](https://dzanic.se/) · [d3aniq.com](https://d3aniq.com/) · [LinkedIn](https://www.linkedin.com/in/d3aniq/) · jasmin@dzanic.se
