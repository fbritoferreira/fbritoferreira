# Filipe Brito Ferreira

> AI product engineer, 11 years across streaming, marketplaces, and real estate at Sky, Roku, and Property Finder. Ships LLM features to production end to end: built Roku's AI support chat with multi-LLM routing over knowledge-base retrieval, and architected PF Scout, Property Finder's public AI property assistant, with token-by-token streaming. Brings the platform depth that keeps those features fast and reliable: led the front-end side of Sky's 12-territory app consolidation, engineered Roku's design system for the web platform, and owned the performance and SEO platform behind Property Finder's core website. Promoted twice at Sky; co-founded the GraphQL BFF as a two-engineer innovation project and grew it into a dedicated team; mentor to 5 engineers.


---

## Contact Information

- me@fbritoferreira.com (mailto:me@fbritoferreira.com)
- fbritoferreira.com (https://www.fbritoferreira.com)
- github.com/fbritoferreira (https://github.com/fbritoferreira)
- linkedin.com/in/fbritoferreira (https://linkedin.com/in/fbritoferreira)

---

## Availability & Languages

- **Location:** Dubai Hills Estate, United Arab Emirates
- **Right to work:** United Arab Emirates, United Kingdom, Portugal
- **Relocation with visa sponsorship:** United States
- **Remote:** Yes  |  **Relocation:** Yes  |  **Travel:** Yes
- **Languages:** English, Portuguese, Spanish

---

## Skills

**AI Product Engineering:**

LLMs (GPT, Claude) _(3y)_, OpenAI & Anthropic APIs _(3y)_, Streaming LLM UX (SSE) _(1y)_, Multi-LLM Routing & Retrieval (RAG) _(3y)_, Chatbot Development _(3y)_

**Platform Engineering:**

Design Systems _(3y)_, Monorepo Tooling (pnpm, Turborepo) _(2y)_, CI/CD (GitHub Actions, GitLab) _(11y)_, Testing (Jest, Vitest, RTL, Playwright) _(8y)_, Developer Experience & Tooling _(8y)_

**Frontend:**

React _(11y)_, TypeScript _(8y)_, JavaScript _(11y)_, Next.js _(2y)_, Tailwind CSS _(2y)_

**Performance & Quality:**

Web Vitals _(6y)_, SEO Engineering _(1y)_, Web Performance _(8y)_

**Backend:**

Node.js _(11y)_, GraphQL & BFF _(8y)_, REST APIs _(11y)_, PostgreSQL _(11y)_, Redis _(8y)_

**Cloud & DevOps:**

AWS _(11y)_, Cloudflare (Pages, Workers) _(4y)_, Docker _(11y)_, Kubernetes _(11y)_

**Leadership:**

Technical Leadership _(8y)_, Team Building _(8y)_, Mentoring _(3y)_


---

## Work Experience

### Senior Front-End Engineer
_[Property Finder](https://www.propertyfinder.ae/) | Jul 2025 – Sep 2026_
Location: Dubai, UAE

Growth Engineering team at Property Finder, the largest real estate marketplace in the UAE. Shipped the PF Scout AI property assistant and owned SEO, performance, and feature development for user acquisition.

**Tech:** React, TypeScript, Web Performance, SEO, SEMrush, Node.js, Go, AWS

**Industries:** real estate, property technology, online marketplaces

**Responsibilities:**

- Architected and shipped PF Scout v4, Property Finder's public AI property assistant: moved its response layer to Server-Sent Events for token-by-token streaming at a **500ms p95**, lifting lead conversion **10%**.
- Rebuilt the shared CMS content layer behind every SEO-critical page on the core website: deduplicated upstream CMS calls and served them from a Redis-backed cache, cutting page response times from **500ms to 5ms**.
- Owned performance and SEO engineering across the core website: removed render-blocking resources, optimised images, added progressive loading; search page load time down **33%**, and organic share of voice reached company records at **52%** for rentals and **58%** for sales.
- Owned user-generated content features (agent Q&A, property reviews) end to end: content pipeline, moderation system, and frontend.
- Mentored **2** junior engineers and coordinated SEO initiatives with **5+** external stakeholders on third-party integrations.

**Achievements:**

- **Record Share of Voice SEO work took the company to record organic share of sessions and share of voice, pushing competitors further down the rankings. _Metrics: 52% share of voice for rentals, 58% for sales — company records_
- **UGC Feature Launch Led the User-Generated Content features (agent Q&A and property reviews) from early product discussions and technical design through implementation to production launch.
- **CMS API Performance Restructured how CMS content gets fetched and served on SEO-critical pages: deduplicated upstream calls, Redis-backed cache. _Metrics: Response time from 500ms to 5ms_
- **Search Page Speed Fixed render-blocking resources, optimized images, and added progressive loading. _Metrics: 33% reduction in search page load time_


### Senior Software Engineer
_[Roku](https://www.roku.com/) | Feb 2023 – Jun 2025_
Location: Manchester, UK

Built Roku's AI-powered customer support chat and the shared web frameworks and design system consumed across 10+ device platforms.

**Tech:** React, TypeScript, GraphQL, Web Performance, Node.js, AWS, LLMs, Python

**Industries:** streaming media, entertainment, technology

**Responsibilities:**

- Built the AI support chat front end and its integration with the vendor's platform, wiring multi-LLM routing (Claude, GPT-4) over knowledge-base retrieval; response times went from hours to seconds.
- Reached **48%** containment on the chat, documented in the vendor's published case study; chat share of contacts rose from **30% to 43%** while phone fell from **70% to 57%**.
- Led the engineering side of Roku's design system replatform, shipping component libraries across web, mobile, and TV for **5** business units.
- Built shared web frameworks adopted by teams across **10+** device platforms, cutting new-feature development time **30%**.
- Mentored **3** junior developers and worked with **12+** engineers across functions on platform reliability.

**Achievements:**

- **AI Chatbot Implementation AI-powered support chat for a major entertainment streaming platform; results documented in the vendor's published case study. _Metrics: 48% AI containment; chat share of contacts 30% to 43%, phone 70% to 57% (published case study)_
- **Web Core Framework Development Built reusable tools and frameworks that improved engineering productivity across multiple teams. _Metrics: 30% reduction in development time for new features_

**Projects:**

- **AI-Powered Customer Support Chatbot**
  Role: Technical Lead (front end & LLM integration)
  Chatbot system integrating multiple LLM providers
  _Tech: React, Node.js, OpenAI API, Claude API, AWS Lambda_
  - 48% AI containment per the vendor's published case study
  - Improved response time from hours to seconds
  - Chat share of support contacts rose from 30% to 43%


### Software Engineer (SD1 to SD3)
_[Sky UK](https://www.sky.com/) | Sep 2018 – Feb 2023_
Location: London, UK

Front-end engineer across five streaming products (Sky GO, NOW TV, NOW, Peacock TV, Sky Showtime) on web, desktop and TV devices. Owned the BFF / GraphQL middleware where the FE consumed it directly. Progressed through three engineering levels over the tenure, promoted from SD1 to SD2 to SD3.

**Tech:** React, TypeScript, Electron, Redux, GraphQL, Apollo, Web Performance, AWS, Kubernetes, Redis

**Industries:** telecommunications, streaming services, media

**Responsibilities:**

- Led the FE side of the European consolidation, collapsing **12** territory apps into **2** unified platforms: **83%** less code to maintain.
- Co-founded the GraphQL backend-for-frontend (BFF) layer as a two-engineer innovation project; built and owned it end to end at **99.9%** uptime, halving response times across **5** streaming products, and grew it into a team of **4** full-time engineers, a manager, a technical business analyst, and a returning engineer.
- Set up CI/CD pipelines and FE tooling adopted by **5** teams, cutting deployment time **60%**.
- Introduced performance budgets, error monitoring, and analytics across all **5** streaming platforms, giving every consolidation cutover a measurable definition of done.
- Shipped Sky GO, NOW TV, NOW, Peacock TV, and Sky Showtime across web, desktop, and TV devices.

**Achievements:**

- **Apple TV Launch Delivered NOW TV on the Apple TV platform ahead of schedule. _Metrics: Delivered ahead of schedule_
- **European Consolidation Project Reduced 12 separate territory apps to 2 unified applications. _Metrics: 83% reduction in codebases, 60% faster feature deployment_
- **GraphQL Middleware Co-founded the GraphQL BFF layer as a two-engineer innovation project; built it to 99.9% availability and grew it into a dedicated team of full-time engineers, a manager, and a technical business analyst. _Metrics: 99.9% uptime, 50% reduction in API response times_

**Projects:**

- **Sky GO Desktop Application**
  Role: Senior Engineer
  Cross-platform desktop streaming application for Mac and Windows
  _Tech: Electron, React, TypeScript, Redux_
  - Built automated code signing and deployment pipeline
  - Integrated with Akamai CDN for content delivery
  - Achieved 99.5% crash-free user sessions
- **NOW TV Multi-Territory Platform**
  Role: Technical Lead
  Unified platform supporting multiple European markets
  _Tech: React, Node.js, AWS, Concourse CI_
  - Consolidated 12 apps into 2 unified platforms
  - Implemented feature flagging for territory-specific functionality
  - Reduced maintenance overhead by 70%


### Junior Front-End Engineer
_[SCL Group (Data & Analytics Agency)](https://web.archive.org/web/20180324023135/https://sclgroup.cc/home) | Jun 2015 – May 2018_
Location: London, UK

Joined as a software apprentice and was promoted to junior front-end engineer. Built data-heavy analytics web apps and CMS-driven sites, picking up CI/CD and AWS where it unblocked FE delivery.

**Tech:** React, Redux, JavaScript, TypeScript, Drupal (FE templating), Node.js, MongoDB, AWS, Kubernetes, Scala, Go

**Industries:** data analytics, software development, machine learning

**Responsibilities:**

- Designed the UI for the Pangea data-matching platform, processing **10M+** records a day with sub-second interactions.
- Built the front end for **8+** data-heavy analytics apps as the sole web developer; promoted from apprentice to junior engineer.
- Ran CI/CD pipelines and Kubernetes/AWS infrastructure for FE delivery, cutting deployment time **80%**; led Drupal 8 migrations.

**Achievements:**

- **Pangea Data Platform Built a data-matching platform handling millions of records a day. _Metrics: Processing 10M+ records daily with sub-second response times_
- **Infrastructure Automation Implemented Kubernetes-based infrastructure for FE delivery. _Metrics: 80% reduction in deployment time, 99.9% uptime_

**Projects:**

- **Pangea Data Management Platform**
  Role: Front-End Lead (Full-stack delivery)
  Data matching and management system
  _Tech: Scala, React, PostgreSQL, AWS_
  - Processed millions of records daily
  - Built real-time data matching interfaces with sub-second interactions
  - Achieved 99.9% system uptime


---

## Professional Certificates

- **IBM AI Developer** _(June 2025)_ · Coursera via IBM (Credential: VAV59NDU8OFD) • [Verify](https://coursera.org/verify/professional-cert/VAV59NDU8OFD) • [PDF](https://cdn.fbritoferreira.com/courses/VAV59NDU8OFD.pdf)

---

## Education

### Post Graduate Program in AI & Machine Learning
_[University of Texas at Austin, McCombs School of Business](https://onlineexeced.mccombs.utexas.edu/online-ai-machine-learning-course) · 2025 – 2026_

**Field:** AI & Machine Learning: Business Applications

**GPA:** 4.09/4.33

**Location:** Austin, Texas, United States

**Relevant Coursework:** Machine Learning • Natural Language Processing • Generative AI • AI Agents

[Verify](https://la.utexas.edu/texasexeced/digitalVerification.html?key=lprnhazl) • [Certificate](https://cdn.fbritoferreira.com/courses/lprnhazl.jpg) • [Grade sheet](https://cdn.fbritoferreira.com/courses/WXSHLOPA.pdf) • [LinkedIn](https://www.linkedin.com/school/the-red-mccombs-school-of-business/)

### BTEC Level 3 Extended Diploma in IT
_[West Thames College](https://www.wlc.ac.uk) · 2013 – 2015_

**Field:** Information Technology

**Location:** London, United Kingdom


---

## Featured Projects

### [Cambridge Analytica / SCL Group](https://www.fbritoferreira.com/projects/cambridge-analytica/)

Sole web developer for 4 high-profile websites at Cambridge Analytica/SCL Group. Built the Pangea data platform (10M+ records/day), deployed AWS + K8s infrastructure with 99.9% uptime, and automated deployments (80% faster).

**Tech:** React, Redux, Node.js, Express, Drupal, D3.js, Scala, AWS, Kubernetes

### [NOW TV, Peacock TV and SkyShowtime](https://www.fbritoferreira.com/projects/nowtv/)

Front end for Sky's streaming apps NOW TV, Peacock TV and SkyShowtime: rebuilt the Apple TV and Roku apps in React Native, slashed CI/CD from 25 hours to 1.5 hours, consolidated 12 European territory apps into 2 (83% less code), and built a GraphQL BFF with 99.9% uptime.

**Tech:** React, React Native, Redux, Node.js, GraphQL, Apple TV, Roku

### [Open GTA 6 Map](https://www.fbritoferreira.com/projects/open-gta6-map/)

Open-source, GPU-rendered map of GTA 6's Leonida with thousands of collectibles and activities, offline support, fuzzy search, and an open JSON dataset other sites build on.

**Tech:** TypeScript, SolidJS, MapLibre GL, Vite, Playwright, GitHub Pages

### [Pangea Data Platform](https://www.fbritoferreira.com/projects/pangea-data-platform/)

Built a data matching platform processing 10M+ records daily with sub-second response times on Scala, Drill, and Hadoop. Worked with the UK ICO for 2+ years pre-GDPR to shape data classification standards.

**Tech:** Scala, React, Apache Drill, Hadoop, Mesos, AWS

### [Property Finder: Growth Engineering](https://www.fbritoferreira.com/projects/property-finder-seo/)

Front-end engineer on Property Finder's Growth team. Cut search page load time by 33%, improved CMS API from 500ms to 5ms, led UGC feature to production, and helped push the company to record share of voice in SEO: 52% for rentals and 58% for sales.

**Tech:** React, TypeScript, Node.js, Go, AWS

### [Roku AI Powered Support Chat](https://www.fbritoferreira.com/projects/roku-ai-chatbot/)

Technical lead for the front end and LLM routing on Roku's AI support chat, integrating Claude V2 and GPT-3/4 over the vendor's platform via AWS Connect. The vendor's published case study reports 48% AI containment, with chat rising from 30% to 43% of support contacts.

**Tech:** AWS, AI, LLM, RAG, React, AWS Connect, Node.js

### [RDS — Roku Design System](https://www.fbritoferreira.com/projects/roku-design-system/)

Led the engineering side of Roku's design system replatform: MUI as the foundation, a custom Roku theming layer on top, and component libraries spanning web, mobile, and TV for five business units.

**Tech:** React, TypeScript, MUI, Design Systems, Design Tokens, Theming, Monorepo

### [Sky Go](https://www.fbritoferreira.com/projects/sky-go/)

Built the Windows and Mac Sky Go streaming app with Electron and React. Single codebase serving 4 regions, automated code-signing CLI, satellite box local streaming that cut CDN costs, and 99.5% crash-free sessions.

**Tech:** Electron, React, Redux, Node.js, Akamai CDN

### [Ted Cruz Campaign 2015](https://www.fbritoferreira.com/projects/ted-cruz-campaign/)

Developer on SCL Group's data-driven campaign platform for Ted Cruz: OCEAN personality profiles for ~300 million people, automated phone calling tied to voter profiles, and nationwide ad targeting across social and traditional media. Helped deliver the Iowa caucus upset, where Cruz defeated Trump at 4-1 odds.

**Tech:** D3.js, React, Node.js, PHP, Facebook Ads, Google Ads

### [The Hunt: Trophy and Achievement Tracker](https://www.fbritoferreira.com/projects/the-hunt-trophies/)

Solo-built live tracker for PlayStation trophies and Xbox and Steam achievements, with stream overlays for OBS, a completion planner, leaderboards and Discord alerts, running on Cloudflare Workers and D1.

**Tech:** TypeScript, Cloudflare Workers, D1, Better Auth, Satori, Rust

### [Trump Campaign 2016](https://www.fbritoferreira.com/projects/trump-campaign/)

Technical lead for Syphon, a data visualization platform powering the 2016 Trump campaign's media strategy across social and traditional channels: achieving $0.20 spent for every $1 spent by the opposition.

**Tech:** D3.js, React, Node.js, Facebook Ads, Google Ads


---

## Research & Whitepapers

### [A Multi-Detector Decision-Support Architecture for Air Traffic Control](https://www.fbritoferreira.com/research/atc-decision-support/)
_whitepaper · Aug 2026_

Eleven deterministic doctrinal detectors behind a predictive orchestrator, exercised against nine documented incidents including the 2025 Potomac mid-air, with 24-hour live false-positive sampling at five US airports and a documented blind-spot case. Live deployment included.

[PDF](https://www.fbritoferreira.com/research/atc-decision-support.pdf) • [Page](https://www.fbritoferreira.com/research/atc-decision-support/)


---

## Writing & Publications

### [AI Is Squeezing Games From Both Ends](https://www.fbritoferreira.com/blog/ai-is-squeezing-games-from-both-ends)
_1 Mar 2027_

AI is pushing up the price of RAM, GPUs and consoles, and changing how games get made. What it means for players, and why memory won't get cheaper in 2027.

**Tags:** gaming-industry, ai, pc-hardware, memory-prices, gpu-prices

### [You Don't Own the Games You Buy Anymore](https://www.fbritoferreira.com/blog/you-dont-own-the-games-you-buy)
_8 Feb 2027_

Sony will stop making PlayStation game discs in 2028, console prices went up again in 2026, and shut-down games stay dead. What players can still do about it.

**Tags:** gaming-industry, digital-ownership, stop-killing-games, playstation, consumer-rights

### [Two Years Later: The Decline of Western Game Dev Got Worse](https://www.fbritoferreira.com/blog/decline-of-western-game-development-two-years-later)
_18 Jan 2027_

Two years on from my post on the decline of Western game development: 2026 layoffs beat 2025, Bluepoint and BioWare closed, and creative leads keep leaving.

**Tags:** gaming-industry, software-engineering, management, talent-retention, game-development

### [Advent of Code 2026 Day 9: Repairing a Circuit by Deduction in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-9)
_10 Dec 2026_

My Advent of Code 2026 Day 9 solution in TypeScript: constraint propagation over a grid of pipe-shaped traces, then a small backtracking search for the one loop that covers the board.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2026 Day 8: Tracing Letters Back to the Seed in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-8)
_9 Dec 2026_

My Advent of Code 2026 Day 8 solution in TypeScript: reading letters 100 trillion places into a self-copying string without building it, by tracing each one back to the seed.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2026 Day 7: Finding X with a Linear System in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-7)
_8 Dec 2026_

My Advent of Code 2026 Day 7 solution in TypeScript: turning location instructions into linear equations and solving them with sparse Gauss-Jordan elimination.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2026 Day 6: Untangling a Grid of Lights in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-6)
_7 Dec 2026_

My Advent of Code 2026 Day 6 solution in TypeScript: rebuilding a scrambled square grid from two breadth-first searches, then fitting a rotation from three pinned points.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2026 Day 5: Every Number a Fancy Microwave Can Show in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-5)
_6 Dec 2026_

My Advent of Code 2026 Day 5 solution in TypeScript: a breadth-first search over microwave screen values, with each button parsed into a function and a flat array for the four-digit screen.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2026 Day 4: Repairing Barcodes With Repeating Patterns in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-4)
_5 Dec 2026_

My Advent of Code 2026 Day 4 solution in TypeScript: the shortest repeating pattern that matches a barcode with unreadable colors, checked using only the colors that are known.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2026 Day 3: Counting Squares in a Forest in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-3)
_4 Dec 2026_

My Advent of Code 2026 Day 3 solution in TypeScript: row bitmasks for the grid-aligned squares, then every pair of trees as a side for the rotated ones.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2026 Day 2: A Robot on a Six-Color Loop in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-2)
_3 Dec 2026_

My Advent of Code 2026 Day 2 solution in TypeScript: modular arithmetic for a robot on a repeating track, a greedy rearrange with six counters, and why the robot never needs to know where it is.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2026 Day 1: Counting IDs in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-1)
_2 Dec 2026_

My Advent of Code 2026 Day 1 solution in TypeScript: count IDs with a Map, sort by frequency, and the trailing space that quietly broke part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [The 25-Hour Build Was a Queue](https://www.fbritoferreira.com/blog/the-25-hour-build-was-a-queue)
_11 Oct 2026_

NOW TV's release pipeline took 25 hours and only about 30% of end-to-end runs passed, because nobody ran them. The problem was a queue for physical devices, not slow builds. Six months of measuring the wait and buying capacity where it was longest took a run to 1.5 hours and the pass rate past 95%.

**Tags:** ci-cd, frontend-platform, streaming, testing, developer-experience, retrospective

### [axe 'Needs Review' Is a To-Do List, Not a Verdict](https://www.fbritoferreira.com/blog/axe-needs-review-is-a-to-do-list-not-a-verdict)
_27 Sept 2026_

axe reported 1 violation and 107 nodes it would not judge on my own site. The 107 were not noise and not failures; they were unmeasured. What it took to measure them, what the one real miss looked like, and the CI rule I run now.

**Tags:** accessibility, axe, frontend-platform, ci-cd, testing, web-performance

### [Owning the BFF: What a Frontend Team Learns Running a GraphQL Layer](https://www.fbritoferreira.com/blog/owning-the-bff-what-a-frontend-team-learns-running-a-graphql-layer)
_19 Sept 2026_

At Sky the frontend team built and ran its own GraphQL BFF: response times halved at 99.9% uptime, and the failure modes were ours to fix. What ownership actually cost and what it bought.

**Tags:** graphql, bff, node-js, architecture, streaming, frontend-platform, retrospective

### [Consolidating 12 Streaming Apps Into 2: Lessons From the Frontend Platform Trenches](https://www.fbritoferreira.com/blog/consolidating-12-streaming-apps-into-2)
_12 Sept 2026_

At Sky we merged twelve European territory apps into two platforms. Notes on what we unified, what we deliberately left alone, and the parts of the job that had nothing to do with code.

**Tags:** frontend-platform, architecture, streaming, react, ci-cd, retrospective

### [Cambridge Analytica: The Scandal Was Real. The Dataset Was Wrong.](https://www.fbritoferreira.com/blog/what-really-happened-at-cambridge-analytica)
_9 Aug 2026_

I was inside Cambridge Analytica in March 2018. The story everyone knows names the wrong dataset. The real engine is still legal and still running.

**Tags:** cambridge-analytica, data, privacy, politics, psychographics

### [npm Can't Fix This From the Outside](https://www.fbritoferreira.com/blog/npm-cant-fix-this-from-the-outside)
_14 Jun 2026_

Last week npm shipped 2FA-gated publishing. Eight months too late, two years behind PyPI. The pattern is structural: npm always patches last because the registry is closed source. The fix is three tiers, automated scanning, and opening the source.

**Tags:** npm, supply-chain, security, open-source, javascript

### [No Juniors Today, No Seniors in 2031](https://www.fbritoferreira.com/blog/no-juniors-today-no-seniors-in-2031)
_25 May 2026_

Junior hiring is down 40%. AI gave boards the rationale to keep cutting. The apprenticeship lag is 5–7 years. No juniors today means no seniors in 2031.

**Tags:** ai, software-engineering, hiring, engineering-management, career

### [We're Shipping More Code Than Ever. We Understand Less of It.](https://www.fbritoferreira.com/blog/were-shipping-more-code-than-ever-we-understand-less-of-it)
_3 May 2026_

AI tools made developers faster on paper and slower in practice. Output is up, learning is down, debugging takes longer, and bad habits compound while managers keep raising the quota. The tools aren't the problem. Treating them like a thinking replacement is.

**Tags:** ai, software-engineering, developer-experience, burnout, management

### [Stop Hardcoding Secrets in Your Shell: Use Bitwarden CLI](https://www.fbritoferreira.com/blog/managing-shell-secrets-with-bitwarden-cli)
_28 Mar 2026_

A simple way to manage shell secrets using Bitwarden CLI and macOS Keychain, no more plaintext exports, no more anxiety every time you open your `.zshrc`.

**Tags:** security, devtools, shell, open-source, software-engineering

### [Introducing @fbritoferreira/strapi: A Lightweight TypeScript Client for Strapi CMS v5](https://www.fbritoferreira.com/blog/lightweight-typescript-client-strapi-cms-v5-with-upsert)
_17 Nov 2025_

Open-source TypeScript client for Strapi CMS v5 with full type safety, CRUD + upsert operations, advanced filtering, i18n support, and minimal dependencies. Built to eliminate boilerplate in content-driven apps.

**Tags:** typescript, strapi, open-source, developer-tools, headless-cms

### [The Decline of Western Video Game Development](https://www.fbritoferreira.com/blog/game-industy-software-downfall)
_2 Jan 2025_

Why AAA failures like Justice League and Concord point to deeper problems: talent lost to management, broken mentorship and growth-at-all-costs culture.

**Tags:** software-engineering, gaming-industry, management, talent-retention, mentorship

### [From Coding Challenges to Real-World Skills: Rethinking the Modern Interview Process](https://www.fbritoferreira.com/blog/rethinking-tech-interviews)
_8 Sept 2024_

‘After 250+ interviews across a decade as both interviewer and candidate, here is why LeetCode-style challenges fail to assess real-world engineering ability, and what companies should do instead.’

**Tags:** tech-hiring, interviews, software-engineering, career, web-development

### [GraphQL as an Aggregation Layer: Architecture Patterns from Sky TV's Streaming Platform](https://www.fbritoferreira.com/blog/supper-club-graphql-as-an-aggregation-layer-with-filipe-ferreira-of-sky-tv)
_28 Oct 2022_

How we used GraphQL as a Backend for Frontends at Sky TV, consolidating 12 microservices into a single API. 99.9% uptime, 50% faster responses, and 83% less code across territories. Originally discussed on the Syntax.fm podcast.

**Tags:** graphql, architecture, streaming, node-js, typescript, backend


---

## Interests

Open Source Development • AI & Machine Learning • Cloud Architecture • Technical Writing • Mentoring
