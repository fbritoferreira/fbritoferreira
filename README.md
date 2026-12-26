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

<details>
<summary><strong>Work Experience (4)</strong></summary>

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


</details>

---

<details>
<summary><strong>Professional Certificates (1)</strong></summary>

- **IBM AI Developer** _(June 2025)_ · Coursera via IBM (Credential: VAV59NDU8OFD) • [Verify](https://coursera.org/verify/professional-cert/VAV59NDU8OFD) • [PDF](https://cdn.fbritoferreira.com/courses/VAV59NDU8OFD.pdf)

</details>

---

<details>
<summary><strong>Education (2)</strong></summary>

### Post Graduate Program in AI & Machine Learning
_[University of Texas at Austin, McCombs School of Business](https://onlineexeced.mccombs.utexas.edu/online-ai-machine-learning-course) · 2025 – 2026_

**Field:** AI & Machine Learning: Business Applications

**GPA:** 4.09/4.33

**Location:** Austin, Texas, United States

**Relevant Coursework:** Python Foundations • Machine Learning • Advanced Machine Learning • Neural Networks • Natural Language Processing with Generative AI • Computer Vision • Model Deployment

[Verify](https://la.utexas.edu/texasexeced/digitalVerification.html?key=lprnhazl) • [Certificate](https://cdn.fbritoferreira.com/courses/lprnhazl.jpg) • [Grade sheet](https://cdn.fbritoferreira.com/courses/WXSHLOPA.pdf) • [LinkedIn](https://www.linkedin.com/school/the-red-mccombs-school-of-business/)

### BTEC Level 3 Extended Diploma in IT
_[West Thames College](https://www.wlc.ac.uk) · 2013 – 2015_

**Field:** Information Technology

**Location:** London, United Kingdom


</details>

---

<details>
<summary><strong>Open Source (4)</strong></summary>

### Creator, [Open GTA 6 Map](https://github.com/fbritoferreira/gta6)
_Nov 2026 – present_

Open-source, GPU-rendered map of GTA 6's Leonida with an open JSON dataset that gta.wiki syncs from on every deploy. 41 stars, 24 forks and merged pull requests from outside contributors in its first month.

### Creator, [@fbritoferreira/strapi and the Strapi Terraform provider](https://github.com/fbritoferreira/strapi)
_Nov 2025 – present_

Typed TypeScript client for Strapi CMS v5 with atomic upsert, downloaded 14,508 times from npm in its first year, plus a Terraform provider that manages Strapi content as code.

### Maintainer, [Sorry Cypress Helm chart](https://github.com/sorry-cypress/charts/issues/194)
_Jan 2023 – Nov 2023_

Maintained the Kubernetes Helm chart for Sorry Cypress at the invitation of the project's creator. Reviewed and merged all 37 pull requests accepted in that period, 17 of them from 12 other contributors, across 17 releases.

### Contributor, [Vitest, DefinitelyTyped, Oak and seven other projects](https://github.com/search?q=author%3Afbritoferreira+is%3Apr+is%3Amerged+-user%3Afbritoferreira+-org%3Aoxidarr+-org%3ASCLElections&type=pullrequests)
_2016 – 2026_

21 pull requests merged by the maintainers of 10 open-source projects.


</details>

---

<details>
<summary><strong>Featured Projects (11)</strong></summary>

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


</details>

---

<details>
<summary><strong>Research & Whitepapers (1)</strong></summary>

### [A Multi-Detector Decision-Support Architecture for Air Traffic Control](https://www.fbritoferreira.com/research/atc-decision-support/)
_whitepaper · Aug 2026_

Eleven deterministic doctrinal detectors behind a predictive orchestrator, exercised against nine documented incidents including the 2025 Potomac mid-air, with 24-hour live false-positive sampling at five US airports and a documented blind-spot case. Live deployment included.

[PDF](https://www.fbritoferreira.com/research/atc-decision-support.pdf) • [Page](https://www.fbritoferreira.com/research/atc-decision-support/)


</details>

---

<details>
<summary><strong>Writing & Publications (298)</strong></summary>

### [What Public Data Shows About Azerbaijan Airlines Flight 8243](https://www.fbritoferreira.com/blog/what-public-data-shows-about/azerbaijan-airlines-8243)
_25 Dec 2026_

On 25 December 2024 an Azerbaijan Airlines Embraer 190 flying from Baku to Grozny crashed near Aktau in Kazakhstan. Of the 67 people aboard, 38 died. The open ADS-B archive has no message from the aircraft on that day, and none from any aircraft near Aktau. This post shows where the archive did hear Azerbaijani aircraft, and what the investigators and a commercial tracker have published about the flight's position data.

**Tags:** aviation, ads-b, data-analysis, air-traffic-control, open-data

### [What Public Data Shows About Air India 171 and UPS 2976](https://www.fbritoferreira.com/blog/what-public-data-shows-about/air-india-171-and-ups-2976)
_24 Dec 2026_

Two widebody aircraft crashed seconds after takeoff in 2025: an Air India 787 at Ahmedabad in June and a UPS MD-11 at Louisville in November. Neither takeoff is in the open ADS-B archive I use for this series. One airport had no coverage at all. The other had coverage down to the runway that same morning and still recorded nothing of the accident flight. This post documents both absences and what each one means.

**Tags:** aviation, ads-b, data-analysis, air-traffic-control, open-data

### [What Public Data Shows About the Haneda Runway Collision](https://www.fbritoferreira.com/blog/what-public-data-shows-about/haneda-runway-collision)
_23 Dec 2026_

On 2 January 2024 a Japan Airlines A350 landing at Tokyo Haneda struck a Japan Coast Guard aircraft that was on the runway. Five of the six people on the coast guard aircraft died; all 379 on the airliner got out. The open ADS-B archive follows the airliner down to 1,175 ft and stops, 112 seconds before the collision. This post shows that the cut-off is the archive's coverage floor at Haneda, not anything the aircraft did.

**Tags:** aviation, ads-b, data-analysis, air-traffic-control, open-data

### [What Public Data Shows About Jeju Air Flight 2216](https://www.fbritoferreira.com/blog/what-public-data-shows-about/jeju-air-2216)
_22 Dec 2026_

On 29 December 2024 a Jeju Air Boeing 737-800 from Bangkok landed gear-up at Muan, South Korea, overran the runway and struck an embankment. 179 of the 181 people aboard died. The open ADS-B archive I use for this series has 70 minutes of the four and a half hour flight and nothing within 600 nautical miles of Muan. This post is about that absence.

**Tags:** aviation, ads-b, data-analysis, air-traffic-control, open-data

### [What Public Data Shows About the LaGuardia Runway Collision](https://www.fbritoferreira.com/blog/what-public-data-shows-about/laguardia-runway-collision)
_21 Dec 2026_

On the night of 22 March 2026 a CRJ-900 landing on runway 4 at LaGuardia struck an airport fire truck that was crossing the runway. Two people died. The NTSB's preliminary report gives a second-by-second timeline. This post checks the open ADS-B archive against it: the aircraft's approach matches at every point the two share, the archive stops five seconds before the collision, and the fire truck was never in it.

**Tags:** aviation, ads-b, data-analysis, air-traffic-control, open-data

### [What Public Data Shows About the Philadelphia Learjet 55 Accident](https://www.fbritoferreira.com/blog/what-public-data-shows-about/philadelphia-learjet-55)
_20 Dec 2026_

On 31 January 2025 a Learjet 55 on a medical flight crashed in Northeast Philadelphia about a minute after takeoff. Seven people died. The open ADS-B archive holds 30 messages from the flight, covering 35 seconds. This post sets them beside the NTSB preliminary report, and explains why the report's peak altitude and the altitude above sea level differ by about 200 ft.

**Tags:** aviation, ads-b, data-analysis, air-traffic-control, open-data

### [What Public Data Shows About Voepass Flight 2283](https://www.fbritoferreira.com/blog/what-public-data-shows-about/voepass-2283)
_19 Dec 2026_

On 9 August 2024 an ATR 72 flying from Cascavel to São Paulo descended out of cruise in icing conditions and crashed at Vinhedo, killing all 62 people aboard. The open ADS-B archive holds only the last four minutes of the flight: 43 positions. This post shows what those 43 messages contain, including an airspeed the aircraft itself broadcast that matches the speeds in the investigators' report.

**Tags:** aviation, ads-b, data-analysis, air-traffic-control, open-data

### [What Public Data Shows About the LaGuardia Rejected Takeoff](https://www.fbritoferreira.com/blog/what-public-data-shows-about/laguardia-rejected-takeoff)
_18 Dec 2026_

Just after midnight on 6 May 2025 a Republic Airways jet began its takeoff on runway 13 at LaGuardia while a United 737 was still taxiing on the same runway, and stopped. Nobody was reported seriously hurt. This post measures the event from the open ADS-B archive: where each aircraft was, how fast, how far apart, and where the record runs out.

**Tags:** aviation, ads-b, data-analysis, air-traffic-control, open-data

### [What Public Data Shows About the Potomac Midair Collision](https://www.fbritoferreira.com/blog/what-public-data-shows-about/potomac-midair-collision)
_17 Dec 2026_

On 29 January 2025 a regional jet and an Army helicopter collided over the Potomac River near Washington and 67 people died. The NTSB has published its final report. This post checks the open ADS-B archive against that report, shows that one of the two aircraft is missing from the archive, and replays the recorded traffic through my air traffic control prototype to show what a tool built on public broadcasts could and could not have seen.

**Tags:** aviation, ads-b, data-analysis, air-traffic-control, open-data

### [What Public Data Shows About the JFK Parallel Approach Incident](https://www.fbritoferreira.com/blog/what-public-data-shows-about/jfk-parallel-approach-incident)
_16 Dec 2026_

On 20 April 2026 two Embraer 175s on approach to JFK's parallel runways 31L and 31R came within about half a nautical mile, and both went around. Nobody was hurt. This post measures the event from open ADS-B data, then replays the recorded traffic through my air traffic control prototype's own rules to see what they raised, when, and what they got wrong.

**Tags:** aviation, ads-b, data-analysis, air-traffic-control, open-data

### [What Public Data Shows About the N722BD Learjet Accident](https://www.fbritoferreira.com/blog/what-public-data-shows-about/n722bd-learjet-accident)
_15 Dec 2026_

On 1 November 2026 a Learjet 60 descended from 35,000 ft into Palm Beach County, Florida, and nine people died. This post lines up the open ADS-B track, two weather radars, a satellite, a balloon sounding and the pilot reports. It states what each one shows, where they agree, and what none of them can say.

**Tags:** aviation, ads-b, data-analysis, weather-radar, open-data

### [Advent of Code 2026 Day 12: Shortest Path Through a Recursive Map in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-12)
_13 Dec 2026_

My Advent of Code 2026 Day 12 solution in TypeScript: a shortest path across a map 19^10 cells wide, found by reducing every recursive block to a 4x4 table of door-to-door distances and building the tables bottom-up with Dijkstra.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2026 Day 10: Herding Robots with A* in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-10)
_11 Dec 2026_

My Advent of Code 2026 Day 10 solution in TypeScript: A* over robot positions with a bucket queue, using a cheapest-matching estimate for part 1 and the farthest robot's distance for part 2's broadcast mode.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2026 Day 11: Running a One-Register Program Backwards in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2026/day-11)
_11 Dec 2026_

My Advent of Code 2026 Day 11 solution in TypeScript: run a guarded one-register program forwards, then count its preimages by tracking output ranges with a count instead of every input stretch.

**Tags:** advent-of-code, typescript, algorithms, javascript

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

### [Advent of Code 2025 Day 12: Packing Presents and Skipping the Search in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-12)
_13 Dec 2025_

My Advent of Code 2025 Day 12 solution in TypeScript: two counting checks that settle most regions without placing a single present, with a backtracking search for the rest.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2025 Day 11: Counting Paths Through a DAG in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-11)
_12 Dec 2025_

My Advent of Code 2025 Day 11 solution in TypeScript: memoized path counts over a directed acyclic graph, and for part 2, multiplying the counts of each leg instead of tracking which devices a path has seen.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2025 Day 10: Button Presses by Parity and Halving in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-10)
_11 Dec 2025_

My Advent of Code 2025 Day 10 solution in TypeScript: XOR bitmasks in Gray-code order for the light toggles, then a recursion that fixes each counter's parity and halves what's left for the joltage targets.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2025 Day 9: Rectangles Inside a Polygon with Coordinate Compression in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-9)
_10 Dec 2025_

My Advent of Code 2025 Day 9 solution in TypeScript: compress a huge grid down to the coordinates that matter, flood-fill the outside of the loop, and check each candidate rectangle with a 2D prefix sum.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2025 Day 8: Joining Circuits with Union-Find in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-8)
_9 Dec 2025_

My Advent of Code 2025 Day 8 solution in TypeScript: sort every pair of junction boxes by distance, join them with union-find, and keep going past part 1 until Kruskal's algorithm leaves one circuit.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2025 Day 7: Counting Beam Timelines Row by Row in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-7)
_8 Dec 2025_

My Advent of Code 2025 Day 7 solution in TypeScript: one pass down the grid that keeps a count of timelines per column, which answers both the split count and the timeline count.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2025 Day 6: Reading a Worksheet by Rows and by Columns in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-6)
_7 Dec 2025_

My Advent of Code 2025 Day 6 solution in TypeScript: split a wide text worksheet into blocks at all-space columns, then read each block's numbers across the rows for part 1 and down the columns for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2025 Day 5: Merging Overlapping Ranges in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-5)
_6 Dec 2025_

My Advent of Code 2025 Day 5 solution in TypeScript: sort and merge the fresh-ID ranges once, then binary search each ingredient for part 1 and add up the merged lengths for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2025 Day 4: Peeling Paper Rolls with a Worklist in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-4)
_5 Dec 2025_

My Advent of Code 2025 Day 4 solution in TypeScript: count each roll's neighbors once, then remove reachable rolls from a stack and only revisit the neighbors whose count just dropped.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2025 Day 3: Picking the Largest Digits Greedily in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-3)
_4 Dec 2025_

My Advent of Code 2025 Day 3 solution in TypeScript: build the largest k-digit number from a row of digits by greedily taking the biggest digit that still leaves room for the rest.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2025 Day 2: Summing Repeated-Digit IDs Without Scanning in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-2)
_3 Dec 2025_

My Advent of Code 2025 Day 2 solution in TypeScript: treat repeated-digit IDs as multiples of 1001-style numbers, sum them as arithmetic series, and use inclusion-exclusion over primes for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2025 Day 1: Counting Zeros on a Safe Dial in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2025/day-1)
_2 Dec 2025_

My Advent of Code 2025 Day 1 solution in TypeScript: count how often a 100-number dial passes zero with one floor division per rotation instead of stepping click by click.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Introducing @fbritoferreira/strapi: A Lightweight TypeScript Client for Strapi CMS v5](https://www.fbritoferreira.com/blog/lightweight-typescript-client-strapi-cms-v5-with-upsert)
_17 Nov 2025_

Open-source TypeScript client for Strapi CMS v5 with full type safety, CRUD + upsert operations, advanced filtering, i18n support, and minimal dependencies. Built to eliminate boilerplate in content-driven apps.

**Tags:** typescript, strapi, open-source, developer-tools, headless-cms

### [The Decline of Western Video Game Development](https://www.fbritoferreira.com/blog/game-industy-software-downfall)
_2 Jan 2025_

Why AAA failures like Justice League and Concord point to deeper problems: talent lost to management, broken mentorship and growth-at-all-costs culture.

**Tags:** software-engineering, gaming-industry, management, talent-retention, mentorship

### [Advent of Code 2024 Day 25: Fitting Keys to Locks With Bitmasks in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-25)
_26 Dec 2024_

My Advent of Code 2024 Day 25 solution in TypeScript: turn each lock and key schematic into a bitmask of its filled cells, and a pair fits when the masks share no bits.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 24: Finding Swapped Wires in a Ripple-Carry Adder in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-24)
_25 Dec 2024_

My Advent of Code 2024 Day 24 solution in TypeScript: simulate the gates with a memoised lookup, then find the swapped outputs by checking every gate against the fixed shape of a ripple-carry adder.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 23: Triangles and the Largest Clique at the LAN Party in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-23)
_24 Dec 2024_

My Advent of Code 2024 Day 23 solution in TypeScript: count each triangle once by only following names in sorted order, then find the largest clique with Bron-Kerbosch and a pivot.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 22: Monkey Market Secrets and Price-Change Windows in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-22)
_23 Dec 2024_

My Advent of Code 2024 Day 22 solution in TypeScript: the secret number generator as 32-bit bit operations, and every window of four price changes packed into one array index.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 21: Robots Typing on Keypads, Memoised by Depth in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-21)
_22 Dec 2024_

My Advent of Code 2024 Day 21 solution in TypeScript: every layer of keypads returns to A after each press, so the cost of one key-to-key move at one depth can be memoised and reused all the way up.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 20: Counting Race Track Cheats as Pairs of Path Cells in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-20)
_21 Dec 2024_

My Advent of Code 2024 Day 20 solution in TypeScript: the track is a single path, so a cheat is a jump between two of its cells, and both parts count pairs by Manhattan distance.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 19: Counting Towel Arrangements With Dynamic Programming in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-19)
_20 Dec 2024_

My Advent of Code 2024 Day 19 solution in TypeScript: count the ways to build each prefix of a design, looking up towels in a Set by the handful of lengths they come in.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 18: Binary Searching for the Byte That Blocks the Exit in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-18)
_19 Dec 2024_

My Advent of Code 2024 Day 18 solution in TypeScript: breadth-first search for the shortest path, and a binary search over how many bytes have fallen to find the first one that cuts the exit off.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 17: A 3-Bit Computer That Prints Itself in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-17)
_18 Dec 2024_

My Advent of Code 2024 Day 17 solution in TypeScript: a small interpreter for part 1, and for part 2 building register A three bits at a time from the end of the program.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 16: Reindeer Maze With Dijkstra Forwards and Backwards in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-16)
_17 Dec 2024_

My Advent of Code 2024 Day 16 solution in TypeScript: Dijkstra over (tile, facing) states for the lowest score, and a second Dijkstra from the end to find every tile on any best path.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 15: Pushing Boxes Around a Warehouse in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-15)
_16 Dec 2024_

My Advent of Code 2024 Day 15 solution in TypeScript: one push routine that gathers every cell a move would shift, follows the other half of wide boxes, and moves them farthest first.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 14: Finding a Christmas Tree in Robot Positions With Variance in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-14)
_15 Dec 2024_

My Advent of Code 2024 Day 14 solution in TypeScript: jump each robot straight to second 100 with modular arithmetic, then find the tree by minimising the spread of x and y separately and joining them with the Chinese remainder theorem.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 13: Solving Claw Machines With Cramer's Rule in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-13)
_14 Dec 2024_

My Advent of Code 2024 Day 13 solution in TypeScript: each claw machine is two linear equations in two unknowns, solved directly with Cramer's rule instead of searching button presses.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 12: Fencing Garden Regions by Counting Corners in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-12)
_13 Dec 2024_

My Advent of Code 2024 Day 12 solution in TypeScript: flood fill each region, count perimeter edges for part 1, and count corners instead of sides for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 11: Counting Plutonian Pebbles by Value Instead of by Stone in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-11)
_12 Dec 2024_

My Advent of Code 2024 Day 11 solution in TypeScript: stones with the same number behave the same, so each blink maps a count per value to the next one.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 10: Counting Hiking Trails on a Topographic Map in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-10)
_11 Dec 2024_

My Advent of Code 2024 Day 10 solution in TypeScript: a stamped search per trailhead for reachable peaks, and a per-cell trail count filled in from height 9 down.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 9: Compacting a Disk With Two Pointers and Min-Heaps in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-9)
_10 Dec 2024_

My Advent of Code 2024 Day 9 solution in TypeScript: two pointers to move single blocks, then one min-heap of gap positions per gap length to move whole files.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 8: Antinodes on a Grid of Antennas in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-8)
_9 Dec 2024_

My Advent of Code 2024 Day 8 solution in TypeScript: group antennas by frequency, reflect each pair for part 1, and walk the full line between them for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 7: Solving Bridge Equations Backwards in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-7)
_8 Dec 2024_

My Advent of Code 2024 Day 7 solution in TypeScript: work from the test value back to the first number, undoing +, * and || only when the arithmetic allows it.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 6: Trapping a Patrolling Guard in a Loop in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-6)
_7 Dec 2024_

My Advent of Code 2024 Day 6 solution in TypeScript: walk the guard once, then try an obstruction on each cell of her route, restarting from just before she first reaches it.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 5: Sorting Print Queue Updates With the Rules as a Comparator in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-5)
_6 Dec 2024_

My Advent of Code 2024 Day 5 solution in TypeScript: turn the page-ordering rules into a sort comparator, then compare each update with its sorted copy.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 4: A Word Search for XMAS in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-4)
_5 Dec 2024_

My Advent of Code 2024 Day 4 solution in TypeScript: anchor part 1 on every X and walk eight directions, anchor part 2 on every A and check both diagonals.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 3: Pulling mul Instructions Out of Corrupted Memory in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-3)
_4 Dec 2024_

My Advent of Code 2024 Day 3 solution in TypeScript: one regex with matchAll finds every mul, do and don't, and a single flag handles part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 2: Checking Reactor Reports by Skipping a Level in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-2)
_3 Dec 2024_

My Advent of Code 2024 Day 2 solution in TypeScript: one safety check that can skip an index, run once per level for the Problem Dampener.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2024 Day 1: Sorting Two Lists of Location IDs in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2024/day-1)
_2 Dec 2024_

My Advent of Code 2024 Day 1 solution in TypeScript: sort both columns to pair them up, then count the right column in a Map for the similarity score.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [From Coding Challenges to Real-World Skills: Rethinking the Modern Interview Process](https://www.fbritoferreira.com/blog/rethinking-tech-interviews)
_8 Sept 2024_

‘After 250+ interviews across a decade as both interviewer and candidate, here is why LeetCode-style challenges fail to assess real-world engineering ability, and what companies should do instead.’

**Tags:** tech-hiring, interviews, software-engineering, career, web-development

### [Advent of Code 2023 Day 25: Finding a Three-Wire Cut with Max Flow in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-25)
_26 Dec 2023_

My Advent of Code 2023 Day 25 solution in TypeScript: fix one component, run a unit-capacity max flow to each other component until one comes out at exactly 3, and read the group off the residual graph.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 24: Hailstones, Cross Products and BigInt Fractions in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-24)
_25 Dec 2023_

My Advent of Code 2023 Day 24 solution in TypeScript: 2D line intersections for part 1, and for part 2 a cross-product identity that turns the rock throw into six linear equations, solved exactly with BigInt fractions.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 23: Longest Path over a Compressed Junction Graph in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-23)
_24 Dec 2023_

My Advent of Code 2023 Day 23 solution in TypeScript: collapse the trail corridors into weighted edges between 36 junctions, then brute-force the longest path with one pruning rule at the exit.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 22: Settling Sand Bricks with a Height Map in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-22)
_23 Dec 2023_

My Advent of Code 2023 Day 22 solution in TypeScript: drop bricks lowest first onto a per-column height map that also records who supports whom, then count chain reactions in settled order.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 21: Parity and a Quadratic for an Infinite Garden in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-21)
_22 Dec 2023_

My Advent of Code 2023 Day 21 solution in TypeScript: count plots by shortest distance and parity, then fit a quadratic through three BFS counts on the tiled map to reach 26,501,365 steps.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 20: Simulating Pulses and Reading the Circuit in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-20)
_21 Dec 2023_

My Advent of Code 2023 Day 20 solution in TypeScript: a queue-based pulse simulation for part 1, and for part 2 a look at what feeds rx, timing each input of its conjunction and taking the LCM.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 19: Sending Boxes of Ranges Through Workflows in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-19)
_20 Dec 2023_

My Advent of Code 2023 Day 19 solution in TypeScript: run each part through the workflows for part 1, then send a four-dimensional box of ranges through them for part 2, splitting it at every rule.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 18: Lagoon Area with Shoelace and Pick Again in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-18)
_19 Dec 2023_

My Advent of Code 2023 Day 18 solution in TypeScript: the same shoelace and Pick's theorem pair as day 10, this time adding the boundary back in, so part 2's huge distances cost nothing extra.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 17: Dijkstra Where Each Move Is a Straight Run in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-17)
_18 Dec 2023_

My Advent of Code 2023 Day 17 solution in TypeScript: treat a whole straight run as one move, so the state is just (block, axis), and run Dijkstra with a small binary heap.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 16: Tracing Light Beams with Run Stamps in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-16)
_17 Dec 2023_

My Advent of Code 2023 Day 16 solution in TypeScript: a search over (tile, direction) states, with a run number stamped into reused arrays so the 440 part 2 runs never clear anything.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 15: A Hash Map Built on JavaScript's Map in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-15)
_16 Dec 2023_

My Advent of Code 2023 Day 15 solution in TypeScript: a four-line HASH function, and 256 Maps whose insertion order behaves exactly like lenses in a box.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 14: A Billion Spin Cycles and a Loop in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-14)
_15 Dec 2023_

My Advent of Code 2023 Day 14 solution in TypeScript: one tilt function plus a rotation covers all four directions, and remembering past grids skips most of a billion cycles.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 13: Mirrors with an Allowed Number of Differences in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-13)
_14 Dec 2023_

My Advent of Code 2023 Day 13 solution in TypeScript: find the line where mirrored cells differ in exactly k places, with k = 0 for part 1 and k = 1 for the smudge in part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 12: Counting Spring Arrangements with Dynamic Programming in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-12)
_13 Dec 2023_

My Advent of Code 2023 Day 12 solution in TypeScript: a bottom-up table over (position, groups placed) that counts arrangements without ever listing them.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 11: Expanding Galaxies One Axis at a Time in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-11)
_12 Dec 2023_

My Advent of Code 2023 Day 11 solution in TypeScript: split the Manhattan distance into rows and columns, expand each axis with a lookup, and sum all pairwise gaps in one pass over sorted coordinates.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 10: The Shoelace Formula and Pick's Theorem in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-10)
_11 Dec 2023_

My Advent of Code 2023 Day 10 solution in TypeScript: walk the pipe loop once, take half its length for part 1, and count enclosed tiles with the shoelace formula and Pick's theorem.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 9: Extrapolating with Difference Rows in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-9)
_10 Dec 2023_

My Advent of Code 2023 Day 9 solution in TypeScript: the next value is the sum of the last element of every difference row, and part 2 is part 1 on the reversed sequence.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 8: Ghost Paths and the Least Common Multiple in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-8)
_9 Dec 2023_

My Advent of Code 2023 Day 8 solution in TypeScript: walk each ghost to its first Z node, check that the loop repeats evenly, and combine the loop lengths with an LCM.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 7: Ranking Camel Cards with One Sort Key in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-7)
_8 Dec 2023_

My Advent of Code 2023 Day 7 solution in TypeScript: turn each hand into a single number, using the sum of squared group sizes for the hand type and base 13 for the cards.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 6: Boat Races as a Quadratic in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-6)
_7 Dec 2023_

My Advent of Code 2023 Day 6 solution in TypeScript: solve the quadratic for the winning hold times, then nudge the rounded roots so ties don't count.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 5: Pushing Whole Ranges Through the Almanac in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-5)
_6 Dec 2023_

My Advent of Code 2023 Day 5 solution in TypeScript: map ranges instead of seeds, splitting each range where it crosses a map entry's edges.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 4: Counting Scratchcard Copies in One Pass in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-4)
_5 Dec 2023_

My Advent of Code 2023 Day 4 solution in TypeScript: count matches with a Set, then push each card's copy count forward to the cards it wins.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 3: Looking Around Each Number in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-3)
_4 Dec 2023_

My Advent of Code 2023 Day 3 solution in TypeScript: find each number with a regex, scan the ring of cells around it once, and record which gears it touches.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 2: Keeping the Largest Cube Count in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-2)
_3 Dec 2023_

My Advent of Code 2023 Day 2 solution in TypeScript: reduce each game to its largest red, green and blue counts, and both parts fall out of that.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2023 Day 1: Overlapping Digit Words in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2023/day-1)
_2 Dec 2023_

My Advent of Code 2023 Day 1 solution in TypeScript: a lookahead regex that finds every digit and digit word, including the ones that share letters.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 25: Balanced Base 5 SNAFU Numbers in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-25)
_26 Dec 2022_

My Advent of Code 2022 Day 25 solution in TypeScript: decode SNAFU as ordinary base 5 with digits from -2 to 2, add the numbers up, and encode the sum back by shifting each remainder by 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 24: BFS Through Moving Blizzards in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-24)
_25 Dec 2022_

My Advent of Code 2022 Day 24 solution in TypeScript: work out whether a cell has a blizzard at minute t with four lookups into the starting map, and expand the set of reachable cells one minute at a time.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 23: Spreading Elves on an Unbounded Grid in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-23)
_24 Dec 2022_

My Advent of Code 2022 Day 23 solution in TypeScript: pack each elf's position into one integer, keep them in a Set, and run the two-phase propose-then-move rounds until nobody moves.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 22: Folding a Cube Net With 3D Vectors in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-22)
_23 Dec 2022_

My Advent of Code 2022 Day 22 solution in TypeScript: instead of hard-coding which cube edges join, give every face of the net a 3D orientation and let vector arithmetic work out where each step off an edge lands.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 21: Solving for an Unknown by Undoing Operations in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-21)
_22 Dec 2022_

My Advent of Code 2022 Day 21 solution in TypeScript: evaluate the expression tree recursively for part 1, then walk from root down to humn and invert one operation per step for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 20: Mixing a Circular List With Duplicates in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-20)
_21 Dec 2022_

My Advent of Code 2022 Day 20 solution in TypeScript: shuffle original indices instead of values so duplicates stay distinct, and wrap each move modulo n - 1.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 19: Pruning a Robot-Building Search in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-19)
_20 Dec 2022_

My Advent of Code 2022 Day 19 solution in TypeScript: a depth-first search over which robot to build next, skipping straight to the minute it's affordable, with robot caps and an optimistic geode bound to cut branches.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 18: Surface Area of a Lava Droplet With a Flood Fill in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-18)
_19 Dec 2022_

My Advent of Code 2022 Day 18 solution in TypeScript: count open cube faces for part 1, then flood the air from outside a padded box and count the faces the flood touches for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 17: Falling Rocks as Bitmasks and a Trillion-Rock Cycle in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-17)
_18 Dec 2022_

My Advent of Code 2022 Day 17 solution in TypeScript: rows of the chamber are 7-bit masks so collisions are a bitwise AND, and part 2 spots the repeating state and skips ahead by whole cycles.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 16: Valves, Bitmasks and an Elephant in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-16)
_17 Dec 2022_

My Advent of Code 2022 Day 16 solution in TypeScript: shrink the tunnels to the 15 valves that matter, record the best pressure for every set of opened valves, and pair two disjoint sets for the elephant.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 15: Merging Intervals and Intersecting Diamond Edges in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-15)
_16 Dec 2022_

My Advent of Code 2022 Day 15 solution in TypeScript: merge each sensor's span on one row for part 1, and for part 2 only test the points where the lines just outside two sensor diamonds cross.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 14: Falling Sand With a Path Stack in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-14)
_15 Dec 2022_

My Advent of Code 2022 Day 14 solution in TypeScript: simulate sand on a flat byte grid, and start each new grain where the last one left off instead of from the source.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 13: Comparing Nested Packets Without Sorting in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-13)
_14 Dec 2022_

My Advent of Code 2022 Day 13 solution in TypeScript: parse packets with JSON.parse, compare them with one recursive function, and find the divider positions by counting instead of sorting.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 12: One Backwards BFS for Both Parts in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-12)
_13 Dec 2022_

My Advent of Code 2022 Day 12 solution in TypeScript: run breadth-first search from the summit downhill instead of from the start uphill, and both answers become lookups in one distance array.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 11: Keeping Worry Levels Small With a Modulus in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-11)
_12 Dec 2022_

My Advent of Code 2022 Day 11 solution in TypeScript: simulate the monkeys directly, and for part 2 reduce every worry level modulo the product of the divisibility tests so it never leaves safe integer range.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 10: A Two-Instruction CPU and a CRT Screen in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-10)
_11 Dec 2022_

My Advent of Code 2022 Day 10 solution in TypeScript: expand the program into the register's value during every cycle, then both parts are array lookups, and the screen's letters are read with a glyph table.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 9: Simulating a Ten-Knot Rope in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-9)
_10 Dec 2022_

My Advent of Code 2022 Day 9 solution in TypeScript: each knot follows the one ahead by a step of sign(dx), sign(dy), and one ten-knot rope answers both parts in a single pass.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 8: Tree Visibility and Scenic Scores in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-8)
_9 Dec 2022_

My Advent of Code 2022 Day 8 solution in TypeScript: from every tree, walk outwards in all four directions once, and get both visibility and the scenic score out of the same walk.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 7: Directory Sizes From a Terminal Log in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-7)
_8 Dec 2022_

My Advent of Code 2022 Day 7 solution in TypeScript: skip building a tree, track the current path as a list and add each file's size to every directory on it.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 6: A Sliding Window of Distinct Characters in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-6)
_7 Dec 2022_

My Advent of Code 2022 Day 6 solution in TypeScript: one pass over the signal with a map of where each letter was last seen, so the window start jumps past any repeat.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 5: Parsing an ASCII Drawing of Crate Stacks in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-5)
_6 Dec 2022_

My Advent of Code 2022 Day 5 solution in TypeScript: read the crate stacks out of a text drawing by column position, then move crates with splice, reversing them for part 1 only.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 4: Range Containment and Overlap in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-4)
_5 Dec 2022_

My Advent of Code 2022 Day 4 solution in TypeScript: pull four numbers out of each line with a regex and answer both parts with two interval comparisons.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 3: Rucksacks as BigInt Bitsets in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-3)
_4 Dec 2022_

My Advent of Code 2022 Day 3 solution in TypeScript: turn each rucksack into a 52-bit set of item priorities, AND the sets together, and read the shared item off the highest bit.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 2: Rock Paper Scissors with Modular Arithmetic in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-2)
_3 Dec 2022_

My Advent of Code 2022 Day 2 solution in TypeScript: number the shapes 0 to 2 and both parts become one line of mod 3 arithmetic, no lookup table.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2022 Day 1: Summing Calorie Groups in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2022/day-1)
_2 Dec 2022_

My Advent of Code 2022 Day 1 solution in TypeScript: split the input on blank lines, sum each group, sort once and read both answers off the top.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [GraphQL as an Aggregation Layer: Architecture Patterns from Sky TV's Streaming Platform](https://www.fbritoferreira.com/blog/supper-club-graphql-as-an-aggregation-layer-with-filipe-ferreira-of-sky-tv)
_28 Oct 2022_

How we used GraphQL as a Backend for Frontends at Sky TV, consolidating 12 microservices into a single API. 99.9% uptime, 50% faster responses, and 83% less code across territories. Originally discussed on the Syntax.fm podcast.

**Tags:** graphql, architecture, streaming, node-js, typescript, backend

### [Advent of Code 2021 Day 25: Simulating Sea Cucumber Herds in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-25)
_26 Dec 2021_

My Advent of Code 2021 Day 25 solution in TypeScript: move each herd from a snapshot of the grid so every cucumber in it moves at once, and stop on the first step where nothing moves.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 24: Reverse-Engineering the MONAD Program in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-24)
_25 Dec 2021_

My Advent of Code 2021 Day 24 solution in TypeScript: read the MONAD program as a base-26 stack, pair up its push and pop blocks, pick each pair's digits directly, and confirm with a real ALU.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 23: Sorting Amphipods with Dijkstra over String States in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-23)
_24 Dec 2021_

My Advent of Code 2021 Day 23 solution in TypeScript: Dijkstra over burrow states encoded as strings, with move generation that follows the puzzle's rules and sends amphipods straight home when it can.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 22: Counting Reactor Cubes with Signed Cuboids in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-22)
_23 Dec 2021_

My Advent of Code 2021 Day 22 solution in TypeScript: keep a list of positive and negative cuboids so overlaps cancel out, and add up signed volumes instead of tracking individual cubes.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 21: Counting Dirac Dice Universes with Memoisation in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-21)
_22 Dec 2021_

My Advent of Code 2021 Day 21 solution in TypeScript: a direct simulation for the deterministic die, then a memoised recursion over game states that branches seven ways per turn instead of 27.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 20: Enhancing an Infinite Image with a Blinking Background in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-20)
_21 Dec 2021_

My Advent of Code 2021 Day 20 solution in TypeScript: grow the image by one pixel per side each step and track the infinite background as a single value, because the real input makes it flash on and off.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 19: Aligning Scanners with Rotations, Offset Votes and Distance Fingerprints in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-19)
_20 Dec 2021_

My Advent of Code 2021 Day 19 solution in TypeScript: place scanners one by one from scanner 0 by trying 24 rotations and voting on offsets, with pairwise distance fingerprints to skip pairs that can't overlap.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 18: Snailfish Numbers as a Flat List of Leaves in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-18)
_19 Dec 2021_

My Advent of Code 2021 Day 18 solution in TypeScript: store each snailfish number as a flat list of (value, depth) leaves, so explode and split become splices on an array instead of tree surgery.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 17: Brute-Forcing Probe Launches Within Tight Bounds in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-17)
_18 Dec 2021_

My Advent of Code 2021 Day 17 solution in TypeScript: simulate every launch velocity that could possibly hit the target, with the bounds worked out from how the probe falls back through zero.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 16: A Recursive Packet Decoder over a Bit String in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-16)
_17 Dec 2021_

My Advent of Code 2021 Day 16 solution in TypeScript: expand the hex into a string of bits, read it with one cursor and a recursive packet function, and evaluate with BigInt.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 15: Dijkstra with a Bucket Queue in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-15)
_16 Dec 2021_

My Advent of Code 2021 Day 15 solution in TypeScript: Dijkstra's shortest path where the priority queue is an array of buckets indexed by total risk, and the 5x tiled map is computed on the fly.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 14: Counting Polymer Pairs Instead of Building Strings in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-14)
_15 Dec 2021_

My Advent of Code 2021 Day 14 solution in TypeScript: track how many times each adjacent pair appears, split pairs on insertion, and count letters from the pairs' first characters.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 13: Folding Dots and Reading Letters in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-13)
_14 Dec 2021_

My Advent of Code 2021 Day 13 solution in TypeScript: fold each dot with k - |v - k|, merge duplicates with a Set, and read the final letters from a small glyph table.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 12: Counting Cave Paths with a Bitmask and Memo in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-12)
_13 Dec 2021_

My Advent of Code 2021 Day 12 solution in TypeScript: count paths by recursion over (cave, visited small caves as a bitmask, spare revisit left), memoised so shared tails are counted once.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 11: Chain Reactions of Flashing Octopuses in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-11)
_12 Dec 2021_

My Advent of Code 2021 Day 11 solution in TypeScript: a stack of octopuses that just reached 10, so every flash cascades once per step, and one loop that answers both parts.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 10: Matching Brackets with a Stack in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-10)
_11 Dec 2021_

My Advent of Code 2021 Day 10 solution in TypeScript: one stack per line finds the first bad closer, and whatever is left on it scores the completion.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 9: Low Points and Flood-Filled Basins in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-9)
_10 Dec 2021_

My Advent of Code 2021 Day 9 solution in TypeScript: treat everything off the map as a 9, then flood fill each region walled in by 9s with an explicit stack.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 8: Decoding Scrambled Seven-Segment Digits in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-8)
_9 Dec 2021_

My Advent of Code 2021 Day 8 solution in TypeScript: identify each scrambled digit by its segment count and how many segments it shares with 1 and 4, with no wire-mapping search.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 7: Lining Up Crabs with the Median and Mean in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-7)
_8 Dec 2021_

My Advent of Code 2021 Day 7 solution in TypeScript: the median minimises linear fuel, and the triangular fuel cost is minimised next to the mean.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 6: Counting Lanternfish by Timer in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-6)
_7 Dec 2021_

My Advent of Code 2021 Day 6 solution in TypeScript: stop tracking individual fish and keep nine counters, one per timer value, rotated once a day.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 5: Overlapping Vent Lines on a Flat Grid in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-5)
_6 Dec 2021_

My Advent of Code 2021 Day 5 solution in TypeScript: walk every vent line with a sign-based step onto a typed-array grid and count cells as they hit two.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 4: Bingo Without Playing It in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-4)
_5 Dec 2021_

My Advent of Code 2021 Day 4 solution in TypeScript: work out when each bingo board wins from the draw order, then sort the boards by that.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 3: Counting Bits and Filtering Ratings in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-3)
_4 Dec 2021_

My Advent of Code 2021 Day 3 solution in TypeScript: count ones per bit position, get epsilon by flipping gamma, and filter both ratings with one function.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 2: Steering a Submarine in One Pass in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-2)
_3 Dec 2021_

My Advent of Code 2021 Day 2 solution in TypeScript: one loop over the commands, because part 1's depth turns out to be part 2's aim.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2021 Day 1: Counting Depth Increases in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2021/day-1)
_2 Dec 2021_

My Advent of Code 2021 Day 1 solution in TypeScript: count depth increases, and compare values three apart instead of summing sliding windows.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 25: Breaking a Diffie-Hellman Handshake in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-25)
_26 Dec 2020_

My Advent of Code 2020 Day 25 solution in TypeScript: find the card's loop size by multiplying by 7 until the public key appears, then one modular exponentiation for the encryption key.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 24: Hex Grid Tiles and Another Game of Life in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-24)
_25 Dec 2020_

My Advent of Code 2020 Day 24 solution in TypeScript: axial coordinates turn the hex grid into two numbers per tile, and part 2 reuses day 17's count-from-the-live-cells approach with six neighbours.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 23: Ten Million Cup Moves with a Linked List in an Array in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-23)
_24 Dec 2020_

My Advent of Code 2020 Day 23 solution in TypeScript: store the circle of cups as next[label] in an Int32Array, so each move is a few array writes and ten million moves over a million cups take a fraction of a second.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 22: Recursive Combat and a Sub-Game Shortcut in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-22)
_23 Dec 2020_

My Advent of Code 2020 Day 22 solution in TypeScript: simulate the card game with arrays as queues, detect repeated positions with a Set of string keys, and skip any sub-game that player 1 can't lose.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 21: Narrowing Down Allergens with Set Intersection in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-21)
_22 Dec 2020_

My Advent of Code 2020 Day 21 solution in TypeScript: intersect the ingredient lists of every food that names an allergen, then pin down allergens one at a time, the same elimination as day 16.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 20: Assembling a Jigsaw and Finding Sea Monsters in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-20)
_21 Dec 2020_

My Advent of Code 2020 Day 20 solution in TypeScript: index tile edges in a direction-free form to find the corners, assemble the image greedily from one corner, then scan all eight orientations for sea monsters.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 19: Matching Recursive Grammar Rules in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-19)
_20 Dec 2020_

My Advent of Code 2020 Day 19 solution in TypeScript: a matcher that returns every position a rule could end at, which handles the looping rules in part 2 with no changes to the matcher.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 18: Changing Operator Precedence with Shunting-Yard in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-18)
_19 Dec 2020_

My Advent of Code 2020 Day 18 solution in TypeScript: a two-stack shunting-yard evaluator where the only difference between the parts is a one-line precedence function.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 17: Game of Life in Three and Four Dimensions in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-17)
_18 Dec 2020_

My Advent of Code 2020 Day 17 solution in TypeScript: store only the active cubes in a Set of coordinate strings, count neighbours from the active side, and let one function handle any number of dimensions.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 16: Working Out Ticket Fields by Elimination in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-16)
_17 Dec 2020_

My Advent of Code 2020 Day 16 solution in TypeScript: throw out tickets with impossible values, list the fields each column could be, then repeatedly lock in the column with only one option left.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 15: Thirty Million Turns of the Memory Game in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-15)
_16 Dec 2020_

My Advent of Code 2020 Day 15 solution in TypeScript: simulate the memory game with an Int32Array of last-seen turns instead of a Map, which is what makes 30 million turns practical.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 14: 36-Bit Masks and Floating Addresses in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-14)
_15 Dec 2020_

My Advent of Code 2020 Day 14 solution in TypeScript: turn each mask into BigInt bit patterns, apply them to values in part 1 and to addresses in part 2, where every X doubles the number of writes.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 13: Lining Up Buses with the Chinese Remainder Theorem in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-13)
_14 Dec 2020_

My Advent of Code 2020 Day 13 solution in TypeScript: a modulo for the next bus, then a sieve that adds one bus at a time and steps by the product of the IDs so far, in BigInt.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 12: Steering a Ship with One Direction Vector in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-12)
_13 Dec 2020_

My Advent of Code 2020 Day 12 solution in TypeScript: treat the ship's heading and the waypoint as the same vector, so both parts run through one function that rotates by swapping coordinates.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 11: A Seating Cellular Automaton in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-11)
_12 Dec 2020_

My Advent of Code 2020 Day 11 solution in TypeScript: precompute which seats each seat can see, then run the fill-and-empty rules over a byte array until nothing changes.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 10: Counting Adapter Chains with Dynamic Programming in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-10)
_11 Dec 2020_

My Advent of Code 2020 Day 10 solution in TypeScript: sort the adapters, count the gaps for part 1, and count arrangements in one pass where each adapter's ways are the sum of the three values below it.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 9: Breaking XMAS with a Sliding Window in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-9)
_10 Dec 2020_

My Advent of Code 2020 Day 9 solution in TypeScript: day 1's two-sum check over a moving window of 25 numbers, then a two-pointer sliding window to find the run that adds up to the bad number.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 8: Fixing a Looping Boot Program in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-8)
_9 Dec 2020_

My Advent of Code 2020 Day 8 solution in TypeScript: a three-instruction interpreter that stops on the first repeated instruction, and a brute-force flip of every jmp and nop for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 7: Recursing Through Nested Bags in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-7)
_8 Dec 2020_

My Advent of Code 2020 Day 7 solution in TypeScript: parse the bag rules into a Map, then answer both parts with a small recursive function each, one memoised and one not.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 6: Union and Intersection of Customs Answers in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-6)
_7 Dec 2020_

My Advent of Code 2020 Day 6 solution in TypeScript: a Set of every letter in a group for part 1, then keep only the letters every person has for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 5: Boarding Passes Are Binary Numbers in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-5)
_6 Dec 2020_

My Advent of Code 2020 Day 5 solution in TypeScript: swap the letters for 0s and 1s, parse the seat ID as one 10-bit number, and find the gap in the sorted list.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 4: Validating Passports with a Table of Rules in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-4)
_5 Dec 2020_

My Advent of Code 2020 Day 4 solution in TypeScript: split on blank lines, load each passport into a Map, and check every field against a table of small validator functions.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 3: Counting Trees on a Wrapping Map in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-3)
_4 Dec 2020_

My Advent of Code 2020 Day 3 solution in TypeScript: walk the map one slope at a time and use the remainder operator instead of repeating the map to the right.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 2: Checking Password Policies in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-2)
_3 Dec 2020_

My Advent of Code 2020 Day 2 solution in TypeScript: one regex per line, a letter count for part 1 and a boolean XOR for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2020 Day 1: Finding Pairs and Triples That Sum to 2020 in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2020/day-1)
_2 Dec 2020_

My Advent of Code 2020 Day 1 solution in TypeScript: put the entries in a Set so the last number of each pair or triple is a lookup instead of another loop.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 25: Playing an Intcode Text Adventure Automatically in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-25)
_26 Dec 2019_

My Advent of Code 2019 Day 25 solution in TypeScript: explore the ship depth-first while picking up every safe item, then try item combinations at the checkpoint in Gray-code order, one take or drop per attempt.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 24: Recursive Game of Life Grids in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-24)
_25 Dec 2019_

My Advent of Code 2019 Day 24 solution in TypeScript: biodiversity doubles as a 25-bit key for spotting a repeat, and part 2 keeps bugs in a Set of level and cell, with one neighbour function that crosses levels.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 23: A Network of 50 Intcode Computers in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-23)
_24 Dec 2019_

My Advent of Code 2019 Day 23 solution in TypeScript: step 50 pausable Intcode machines in rounds, route their packets through plain arrays, and call the network idle when a full round moves nothing.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 22: Shuffling Cards with Modular Arithmetic in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-22)
_23 Dec 2019_

My Advent of Code 2019 Day 22 solution in TypeScript: every shuffle is a linear map mod the deck size, so the whole sequence collapses to one, repeats with fast exponentiation, and inverts with Fermat's little theorem in BigInt.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 21: Writing Springscript for a Jumping Droid in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-21)
_22 Dec 2019_

My Advent of Code 2019 Day 21 solution in TypeScript: a six-line springscript that jumps when a hole is coming and the landing is safe, plus four lines for part 2 so the droid never lands somewhere it can't leave.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 20: Portals and Recursive Levels in a Donut Maze in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-20)
_21 Dec 2019_

My Advent of Code 2019 Day 20 solution in TypeScript: find portal labels next to open tiles, then breadth-first search over tile and level, where inner portals go down a level and outer ones go up.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 19: Fitting a Square in a Tractor Beam in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-19)
_20 Dec 2019_

My Advent of Code 2019 Day 19 solution in TypeScript: query the Intcode drone point by point, then follow the beam's left edge downwards and test one opposite corner per row.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 18: Keys, Doors and Dijkstra over Bitmasks in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-18)
_19 Dec 2019_

My Advent of Code 2019 Day 18 solution in TypeScript: precompute key-to-key distances with the doors on each path, then run Dijkstra over robot positions and a bitmask of keys held.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 17: Compressing a Robot's Route into Three Functions in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-17)
_18 Dec 2019_

My Advent of Code 2019 Day 17 solution in TypeScript: read the scaffold from Intcode's ASCII output, trace the robot's one obvious route, and backtrack to split it into three functions that fit in 20 characters.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 16: Prefix Sums and a Suffix-Sum Shortcut for FFT in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-16)
_17 Dec 2019_

My Advent of Code 2019 Day 16 solution in TypeScript: prefix sums turn each output digit into a few range sums, and in the back half of the signal every phase is a running suffix sum mod 10.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 15: Mapping a Maze Through an Intcode Droid in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-15)
_16 Dec 2019_

My Advent of Code 2019 Day 15 solution in TypeScript: explore the whole area with a backtracking depth-first search through the droid, then one breadth-first search from the oxygen system answers both parts.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 14: Reactions in Topological Order in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-14)
_15 Dec 2019_

My Advent of Code 2019 Day 14 solution in TypeScript: expand each chemical once, in topological order, so leftovers take care of themselves, then binary search the fuel for a trillion ore.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 13: Playing Intcode Breakout Without a Screen in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-13)
_14 Dec 2019_

My Advent of Code 2019 Day 13 solution in TypeScript: count block tiles from the first frame, then play the game by moving the paddle toward the ball's x until the program halts.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 12: Splitting Moon Orbits by Axis in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-12)
_13 Dec 2019_

My Advent of Code 2019 Day 12 solution in TypeScript: simulate each axis on its own, find when each one returns to its starting state, and combine the three periods with the lcm.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 11: An Intcode Painting Robot in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-11)
_12 Dec 2019_

My Advent of Code 2019 Day 11 solution in TypeScript: drive an Intcode robot over a Map of panels, turning with a two-line rotation, then render and read the registration letters.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 10: Lines of Sight and a Rotating Laser in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-10)
_11 Dec 2019_

My Advent of Code 2019 Day 10 solution in TypeScript: reduce each direction by its gcd to count lines of sight, then group asteroids by angle and sweep the laser round the groups.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 9: Relative Mode and Growing Memory for Intcode in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-9)
_10 Dec 2019_

My Advent of Code 2019 Day 9 solution in TypeScript: finish the Intcode computer with a relative base, memory that grows on demand, and a check that plain numbers are big enough.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 8: Decoding a Layered Image in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-8)
_9 Dec 2019_

My Advent of Code 2019 Day 8 solution in TypeScript: slice the digits into layers, find the first non-transparent pixel at each position, and read the letters with a small glyph table.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 7: Chaining Paused Intcode Machines in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-7)
_8 Dec 2019_

My Advent of Code 2019 Day 7 solution in TypeScript: try every phase permutation, with Intcode machines that pause when they need input so one loop handles both the chain and the feedback loop.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 6: Walking an Orbit Tree in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-6)
_7 Dec 2019_

My Advent of Code 2019 Day 6 solution in TypeScript: store each object's parent in a Map, sum every object's depth for part 1, and meet at the first common ancestor for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 5: Parameter Modes and Jumps for Intcode in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-5)
_6 Dec 2019_

My Advent of Code 2019 Day 5 solution in TypeScript: extend the Intcode computer with input, output, parameter modes, jumps and comparisons by resolving every parameter to an address first.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 4: Counting Passwords by Digit Counts in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-4)
_5 Dec 2019_

My Advent of Code 2019 Day 4 solution in TypeScript: because the digits never decrease, the adjacency rules turn into plain digit counts, checked for every number in the range.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 3: Crossing Wires on a Grid in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-3)
_4 Dec 2019_

My Advent of Code 2019 Day 3 solution in TypeScript: record every cell the first wire visits with its step count, then walk the second wire and check each cell against that map.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 2: The First Intcode Computer in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-2)
_3 Dec 2019_

My Advent of Code 2019 Day 2 solution in TypeScript: a small Intcode interpreter with add, multiply and halt, then a brute-force search over 10,000 noun and verb pairs.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2019 Day 1: Fuel That Needs Its Own Fuel in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2019/day-1)
_2 Dec 2019_

My Advent of Code 2019 Day 1 solution in TypeScript: one fuel formula, applied once for part 1 and in a loop until it hits zero for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 25: Counting 4D Constellations with Union-Find in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-25)
_26 Dec 2018_

My Advent of Code 2018 Day 25 solution in TypeScript: join every pair of 4D points within distance 3 with a union-find, then count the roots.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 24: Simulating an Immune System Battle in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-24)
_25 Dec 2018_

My Advent of Code 2018 Day 24 solution in TypeScript: a two-phase battle simulation with careful sort orders, a stalemate check, and a linear search for the smallest boost that saves the reindeer.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 23: Octree Search for the Best Nanobot Spot in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-23)
_24 Dec 2018_

My Advent of Code 2018 Day 23 solution in TypeScript: a best-first search over shrinking 3D boxes, where each box's bot count is an upper bound for every point inside it.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 22: Dijkstra Over Position and Tool in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-22)
_23 Dec 2018_

My Advent of Code 2018 Day 22 solution in TypeScript: build the cave's erosion levels row by row, then run Dijkstra with a binary heap over states that pair a position with the tool in hand.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 21: Rewriting a Device Hash Loop in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-21)
_22 Dec 2018_

My Advent of Code 2018 Day 21 solution in TypeScript: decompile the device program into a 24-bit hash loop, rerun it directly, and stop at the first value that repeats.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 20: Mapping Rooms from a Regex in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-20)
_21 Dec 2018_

My Advent of Code 2018 Day 20 solution in TypeScript: walk the route regex one character at a time with a stack of branch points, recording each room's door distance in a Map.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 19: Reverse Engineering a Divisor Sum in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-19)
_20 Dec 2018_

My Advent of Code 2018 Day 19 solution in TypeScript: run the device program with a bound instruction pointer, read what it computes, and replace its slow loop with a direct divisor sum.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 18: Finding the Cycle in a Lumber Automaton in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-18)
_19 Dec 2018_

My Advent of Code 2018 Day 18 solution in TypeScript: run a Game of Life style automaton, key every state in a Map, and skip ahead a billion minutes once one repeats.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 17: Simulating Falling and Settling Water in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-17)
_18 Dec 2018_

My Advent of Code 2018 Day 17 solution in TypeScript: water falls until it hits something, spreads both ways, settles if both sides are walled, and spills otherwise, driven by an explicit stack.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 16: Deducing Opcodes from Samples in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-16)
_17 Dec 2018_

My Advent of Code 2018 Day 16 solution in TypeScript: test every sample against all 16 opcodes, intersect the candidates per opcode number, and pin them down one at a time.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 15: Elves vs Goblins Combat with Two BFS Passes in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-15)
_16 Dec 2018_

My Advent of Code 2018 Day 15 solution in TypeScript: a turn-based combat simulation where row-major cell indexes give reading order for free, and two breadth-first searches pick each move.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 14: A Growing Recipe Scoreboard in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-14)
_15 Dec 2018_

My Advent of Code 2018 Day 14 solution in TypeScript: one preallocated Uint8Array as the scoreboard, and a suffix check after every digit so part 2 can't skip past its match.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 13: Simulating Mine Cart Crashes in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-13)
_14 Dec 2018_

My Advent of Code 2018 Day 13 solution in TypeScript: move carts one at a time in reading order, turn them with a direction vector, and check for crashes after every single move rather than every tick.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 12: Extrapolating a Plant Automaton in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-12)
_13 Dec 2018_

My Advent of Code 2018 Day 12 solution in TypeScript: simulate a one-dimensional cellular automaton as a trimmed string until the pattern only slides, then extrapolate to 50 billion generations.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 11: Best Square Sums with a Summed-Area Table in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-11)
_12 Dec 2018_

My Advent of Code 2018 Day 11 solution in TypeScript: a summed-area table turns any square's total into four lookups, so checking every size from 1 to 300 is cheap.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 10: Finding a Message in Moving Points in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-10)
_11 Dec 2018_

My Advent of Code 2018 Day 10 solution in TypeScript: step the points forward until their bounding box stops shrinking, then read the letters with a small glyph table.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 9: A Marble Circle as a Linked List in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-9)
_10 Dec 2018_

My Advent of Code 2018 Day 9 solution in TypeScript: a doubly linked circle stored in two Int32Arrays, so part 2's hundredfold-larger game takes milliseconds instead of minutes.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 8: Parsing a Flattened Tree with Recursion in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-8)
_9 Dec 2018_

My Advent of Code 2018 Day 8 solution in TypeScript: one recursive function reads the tree off a flat list of numbers, summing metadata for part 1 and returning each node's value for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 7: Ordering Steps and Scheduling Workers in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-7)
_8 Dec 2018_

My Advent of Code 2018 Day 7 solution in TypeScript: a topological sort that breaks ties alphabetically, then the same ready list driving a simulation of five workers.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 6: Manhattan Distance Areas in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-6)
_7 Dec 2018_

My Advent of Code 2018 Day 6 solution in TypeScript: one scan of the bounding box finds each coordinate's closest cells, rules out the infinite areas at the edge, and counts the safe region in the same loop.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 5: Reacting a Polymer with a Stack in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-5)
_6 Dec 2018_

My Advent of Code 2018 Day 5 solution in TypeScript: a stack reacts the whole polymer in one pass, and part 2 reuses part 1's result instead of starting from the raw input.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 4: Sorting a Guard Sleep Log in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-4)
_5 Dec 2018_

My Advent of Code 2018 Day 4 solution in TypeScript: sort the log as plain strings, tally each guard's sleep into a 60-slot array, and pick guards by total and by peak.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 3: Overlapping Fabric Claims on a Grid in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-3)
_4 Dec 2018_

My Advent of Code 2018 Day 3 solution in TypeScript: paint every claim onto a 1000 by 1000 typed array, count the cells claimed twice, then find the claim that only ever touches cells of its own.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 2: Letter Counts and Near-Identical Box IDs in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-2)
_3 Dec 2018_

My Advent of Code 2018 Day 2 solution in TypeScript: a per-ID letter count for the checksum and a pairwise comparison to find the two IDs one letter apart.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2018 Day 1: Summing Frequency Changes in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2018/day-1)
_2 Dec 2018_

My Advent of Code 2018 Day 1 solution in TypeScript: a reduce for the final frequency and a Set that loops over the list until a frequency repeats.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 25: Parsing and Running a Turing Machine in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-25)
_26 Dec 2017_

My Advent of Code 2017 Day 25 solution in TypeScript: pull the Turing machine's rules out of the English blueprint with a few regexes, then run it on a tape stored as a Set of the positions holding a 1.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 24: Building the Strongest Bridge in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-24)
_25 Dec 2017_

My Advent of Code 2017 Day 24 solution in TypeScript: a depth-first search over unused components that tracks the strongest bridge and the strongest of the longest bridges in the same pass.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 23: Reading Assembly to Count Composites in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-23)
_24 Dec 2017_

My Advent of Code 2017 Day 23 solution in TypeScript: interpret the program for part 1, then work out by hand that it counts composite numbers, read its bounds by running only the setup, and count them directly.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 22: A Virus Carrier on an Infinite Grid in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-22)
_23 Dec 2017_

My Advent of Code 2017 Day 22 solution in TypeScript: four node states in a cycle so both parts share one loop, coordinates packed into a single number for the Map key, and ten million bursts for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 21: Fractal Art with Rotated Rules in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-21)
_22 Dec 2017_

My Advent of Code 2017 Day 21 solution in TypeScript: store every rotation and flip of each rule up front so matching is one Map lookup, then grow the grid block by block for 5 and 18 iterations.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 20: Particle Swarm Collisions in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-20)
_21 Dec 2017_

My Advent of Code 2017 Day 20 solution in TypeScript: rank particles by acceleration, then velocity, then position for the long-run closest, and simulate collisions until 100 ticks pass with none.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 19: Following a Routing Diagram in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-19)
_20 Dec 2017_

My Advent of Code 2017 Day 19 solution in TypeScript: walk the ASCII diagram one character at a time, turning only at + by checking which side has track, and collect letters and steps on the way.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 18: Two Programs Talking Through Queues in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-18)
_19 Dec 2017_

My Advent of Code 2017 Day 18 solution in TypeScript: a small assembly interpreter for part 1, and a Cpu class that runs until it blocks on an empty queue so two copies can take turns until both are stuck.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 17: A Spinlock Without the Buffer in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-17)
_18 Dec 2017_

My Advent of Code 2017 Day 17 solution in TypeScript: build the circular buffer with splice for 2,017 inserts, then notice 0 never moves and track only what lands next to it for 50 million.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 16: A Billion Dances by Finding the Cycle in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-16)
_17 Dec 2017_

My Advent of Code 2017 Day 16 solution in TypeScript: run the dance until the line of programs comes back to the start, then use the cycle length to jump straight to the billionth dance.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 15: Dueling Generators Without BigInt in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-15)
_16 Dec 2017_

My Advent of Code 2017 Day 15 solution in TypeScript: two multiplicative generators run tens of millions of times with plain numbers, since every product fits exactly in a double, and a mask compares the low 16 bits.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 14: Knot Hashes as a Disk Grid in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-14)
_15 Dec 2017_

My Advent of Code 2017 Day 14 solution in TypeScript: reuse the day 10 knot hash to build a 128 by 128 bit grid, then count regions by deleting each one from a Set of used squares.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 13: Firewall Scanners as a Modulo Check in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-13)
_14 Dec 2017_

My Advent of Code 2017 Day 13 solution in TypeScript: a scanner of range r is at the top every 2(r - 1) picoseconds, so no simulation is needed, and part 2 tries delays until none of the layers catches the packet.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 12: Counting Connected Groups in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-12)
_13 Dec 2017_

My Advent of Code 2017 Day 12 solution in TypeScript: an iterative flood fill from program 0, then the same fill from every unvisited program to count the groups.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 11: Hex Grid Distance with Axial Coordinates in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-11)
_12 Dec 2017_

My Advent of Code 2017 Day 11 solution in TypeScript: track the path in axial hex coordinates, where the distance to the origin is (|q| + |r| + |q + r|) / 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 10: Implementing the Knot Hash in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-10)
_11 Dec 2017_

My Advent of Code 2017 Day 10 solution in TypeScript: reverse spans of a circular list in place with modular index swaps, then build the full 64-round knot hash in a shared module.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 9: A One-Pass Stream Parser in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-9)
_10 Dec 2017_

My Advent of Code 2017 Day 9 solution in TypeScript: a single loop with a depth counter and one garbage flag scores nested groups and counts garbage characters at the same time.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 8: Conditional Register Instructions in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-8)
_9 Dec 2017_

My Advent of Code 2017 Day 8 solution in TypeScript: a lookup table of comparison functions, a Map of registers that default to zero, and a running maximum for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 7: Balancing a Tower of Programs in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-7)
_8 Dec 2017_

My Advent of Code 2017 Day 7 solution in TypeScript: the root is the one name nobody holds, and the wrong weight is found by stepping into the odd tower out until its children balance.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 6: Finding a Cycle in Memory Banks in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-6)
_7 Dec 2017_

My Advent of Code 2017 Day 6 solution in TypeScript: simulate the redistribution and record the step each state was first seen in a Map, so the loop length falls out of the same lookup.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 5: Self-Modifying Jumps in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-5)
_6 Dec 2017_

My Advent of Code 2017 Day 5 solution in TypeScript: simulate the jump list in an Int32Array, with one flag switching the offset rule for part 2's tens of millions of steps.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 4: Duplicate Words and Anagrams in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-4)
_5 Dec 2017_

My Advent of Code 2017 Day 4 solution in TypeScript: compare a Set's size with the word count, and sort each word's letters to turn the anagram check into the same duplicate check.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 3: Walking a Spiral with a Generator in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-3)
_4 Dec 2017_

My Advent of Code 2017 Day 3 solution in TypeScript: a generator that walks the square spiral coordinate by coordinate, used once for a Manhattan distance and once to fill in neighbor sums.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 2: Spreadsheet Checksums in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-2)
_3 Dec 2017_

My Advent of Code 2017 Day 2 solution in TypeScript: Math.max and Math.min per row for part 1, and a pairwise scan for the one exact division in part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2017 Day 1: A Circular Digit Captcha in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2017/day-1)
_2 Dec 2017_

My Advent of Code 2017 Day 1 solution in TypeScript: one function that compares each digit with the one a fixed offset ahead, wrapping around with modulo.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 25: Finding a Clock Signal in Assembunny in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-25)
_26 Dec 2016_

My Advent of Code 2016 Day 25 solution in TypeScript: add an out instruction with a callback that can stop the program, then try values of a until the first 100 outputs alternate 0 and 1.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 24: A Small Travelling Salesman Through Air Ducts in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-24)
_25 Dec 2016_

My Advent of Code 2016 Day 24 solution in TypeScript: one BFS from each numbered spot to get pairwise distances, then try every visiting order, with and without returning to the start.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 23: Self-Modifying Assembunny with tgl in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-23)
_24 Dec 2016_

My Advent of Code 2016 Day 23 solution in TypeScript: add a tgl instruction to the day 12 interpreter, copy the program per run because it rewrites itself, and lean on the addition shortcut for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 22: A Storage Grid That Is Really a Sliding Puzzle in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-22)
_23 Dec 2016_

My Advent of Code 2016 Day 22 solution in TypeScript: count viable pairs directly, then treat the grid as a sliding puzzle with one hole, a BFS to bring the hole to the goal data, and a fixed five moves per step after that.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 21: Unscrambling a Password by Brute Force in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-21)
_22 Dec 2016_

My Advent of Code 2016 Day 21 solution in TypeScript: implement the six scramble operations once, and for part 2 scramble every permutation of eight letters until one matches.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 20: Merging Blocked IP Ranges in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-20)
_21 Dec 2016_

My Advent of Code 2016 Day 20 solution in TypeScript: sort the blocked ranges by start and sweep once, tracking the first address not yet covered to find both the lowest gap and the total.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 19: The Josephus Problem in Closed Form in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-19)
_20 Dec 2016_

My Advent of Code 2016 Day 19 solution in TypeScript: closed-form answers for both elf circles, one based on powers of 2 and one on powers of 3, checked against a brute-force simulation.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 18: Trap Rows as a One-Dimensional Automaton in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-18)
_19 Dec 2016_

My Advent of Code 2016 Day 18 solution in TypeScript: reduce the four trap rules to left XOR right, then generate rows one at a time and count safe tiles as they go.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 17: Shortest and Longest Paths Through Hashed Doors in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-17)
_18 Dec 2016_

My Advent of Code 2016 Day 17 solution in TypeScript: a layer-by-layer search where the path is the state, so the first arrival is the shortest path and the last one is the longest.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 16: Dragon Curve Data and Checksums with Typed Arrays in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-16)
_17 Dec 2016_

My Advent of Code 2016 Day 16 solution in TypeScript: grow the dragon curve data in a Uint8Array instead of a string, then halve it pair by pair until the checksum has odd length.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 15: Lining Up Spinning Discs with a Sieve in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-15)
_16 Dec 2016_

My Advent of Code 2016 Day 15 solution in TypeScript: satisfy one disc at a time and step by the product of the sizes so far, a sieve-style take on the Chinese remainder theorem.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 14: One-Time Pad Keys with Cached MD5 Hashes in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-14)
_15 Dec 2016_

My Advent of Code 2016 Day 14 solution in TypeScript: find triples, look ahead 1000 hashes for a matching run of five, and cache every hash so key stretching only costs once per index.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 13: BFS Through a Maze Made of Bit Counts in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-13)
_14 Dec 2016_

My Advent of Code 2016 Day 13 solution in TypeScript: compute walls on demand from a formula and its bit parity, and run one breadth-first search that answers both parts.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 12: An Assembunny Interpreter in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-12)
_13 Dec 2016_

My Advent of Code 2016 Day 12 solution in TypeScript: a four-register interpreter for the assembunny language, with one peephole rule that runs addition loops in a single step.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 11: BFS Over Interchangeable Generator Pairs in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-11)
_12 Dec 2016_

My Advent of Code 2016 Day 11 solution in TypeScript: a breadth-first search over elevator states, made small by treating every generator and chip pair as interchangeable.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 10: Simulating Chip-Passing Bots in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-10)
_11 Dec 2016_

My Advent of Code 2016 Day 10 solution in TypeScript: keep each bot's chips in a Map, sweep for bots holding two chips until nothing moves, and note which bot compares the two watched values.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 9: Counting a Decompressed Length Without Decompressing in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-9)
_10 Dec 2016_

My Advent of Code 2016 Day 9 solution in TypeScript: walk the compressed text, multiply each marker's span by its repeat count, and recurse into the span for part 2 instead of building the string.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 8: Rotating Pixels on a Tiny Screen in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-8)
_9 Dec 2016_

My Advent of Code 2016 Day 8 solution in TypeScript: simulate the 50 by 6 screen with boolean arrays, rotate rows and columns with a modulo, and read the letters back with a glyph table.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 7: ABBA Patterns with a Backreference Regex in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-7)
_8 Dec 2016_

My Advent of Code 2016 Day 7 solution in TypeScript: split each address into inside and outside parts, find ABBAs with a regex lookahead, and scan for ABAs by hand so overlapping ones aren't missed.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 6: Column-wise Letter Counts in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-6)
_7 Dec 2016_

My Advent of Code 2016 Day 6 solution in TypeScript: count the letters in each column, sort once, and read the most common letter for part 1 and the least common for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 5: Mining MD5 Hashes for a Door Password in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-5)
_6 Dec 2016_

My Advent of Code 2016 Day 5 solution in TypeScript: hash the door ID with an increasing index using Node's crypto module, and fill both passwords from the same pass.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 4: Room Checksums and a Caesar Cipher in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-4)
_5 Dec 2016_

My Advent of Code 2016 Day 4 solution in TypeScript: rebuild each room's checksum with a letter count and a two-key sort, then shift the real names back to find the North Pole storage.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 3: Valid Triangles by Row and Column in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-3)
_4 Dec 2016_

My Advent of Code 2016 Day 3 solution in TypeScript: sort each triple so one comparison checks the triangle inequality, then read the same numbers down columns for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 2: Keypads as Arrays of Strings in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-2)
_3 Dec 2016_

My Advent of Code 2016 Day 2 solution in TypeScript: draw each keypad as an array of strings, pad the gaps with spaces, and only move when the next key exists.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2016 Day 1: Walking a Taxicab Grid in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2016/day-1)
_2 Dec 2016_

My Advent of Code 2016 Day 1 solution in TypeScript: turn a direction vector left or right, walk one block at a time, and keep a Set of every corner visited.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 25: Jumping Ahead with Modular Exponentiation in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-25)
_26 Dec 2015_

My Advent of Code 2015 Day 25 solution in TypeScript: turn the row and column into a position along the diagonals, then reach that code directly with square-and-multiply instead of generating every code before it.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 24: Balancing Sleigh Packages in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-24)
_25 Dec 2015_

My Advent of Code 2015 Day 24 solution in TypeScript: search group sizes from smallest up, take the lowest product at the first size that reaches the target weight, and check the assumption about the rest separately.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 23: A Two-Register Virtual Machine in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-23)
_24 Dec 2015_

My Advent of Code 2015 Day 23 solution in TypeScript: a twenty-line interpreter for six instructions, where the only traps are relative jumps and what jio means.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 22: Dijkstra over Wizard Duel States in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-22)
_23 Dec 2015_

My Advent of Code 2015 Day 22 solution in TypeScript: treat every point in the fight as a state, order them by mana spent with a binary heap, and the first win popped is the cheapest.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 21: Shopping for an RPG Boss Fight in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-21)
_22 Dec 2015_

My Advent of Code 2015 Day 21 solution in TypeScript: try all 660 loadouts from the shop, and decide each fight by counting turns instead of simulating it.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 20: Summing Divisors with a Sieve in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-20)
_21 Dec 2015_

My Advent of Code 2015 Day 20 solution in TypeScript: instead of factoring each house number, let every elf walk its own multiples through one big typed array.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 19: Reducing a Molecule Backwards in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-19)
_20 Dec 2015_

My Advent of Code 2015 Day 19 solution in TypeScript: a Set of one-step results for part 1, and a randomised greedy search that undoes replacements back to e for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 18: Game of Life on a Grid of Lights in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-18)
_19 Dec 2015_

My Advent of Code 2015 Day 18 solution in TypeScript: Conway's Game of Life with map building each new grid from the old one, optional chaining for the edges, and the corners forced on for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 17: Container Combinations with Bitmasks in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-17)
_18 Dec 2015_

My Advent of Code 2015 Day 17 solution in TypeScript: every subset of 20 containers is a 20-bit number, so a loop to a million checks them all and groups the hits by container count.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 16: Finding Aunt Sue with Partial Matches in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-16)
_17 Dec 2015_

My Advent of Code 2015 Day 16 solution in TypeScript: check each Sue's known properties against the reading, treating missing ones as unknown and four of them as ranges in part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 15: Splitting 100 Teaspoons Every Way in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-15)
_16 Dec 2015_

My Advent of Code 2015 Day 15 solution in TypeScript: a recursive search over every way to split 100 teaspoons between the ingredients, scoring both parts in the same pass.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 14: Racing Reindeer with a Closed-Form Distance in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-14)
_15 Dec 2015_

My Advent of Code 2015 Day 14 solution in TypeScript: work out any reindeer's distance at any second with one formula, then score the leaders second by second.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 13: Seating a Round Table by Permutation in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-13)
_14 Dec 2015_

My Advent of Code 2015 Day 13 solution in TypeScript: fix one guest's seat, try every order for the rest, and add yourself as a guest with zero happiness for part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 12: Summing Numbers in a JSON Tree in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-12)
_13 Dec 2015_

My Advent of Code 2015 Day 12 solution in TypeScript: JSON.parse the document and walk it recursively, skipping any object with a red value in part 2.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 11: Incrementing Passwords in Base 26 in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-11)
_12 Dec 2015_

My Advent of Code 2015 Day 11 solution in TypeScript: count up through passwords like a base-26 odometer and test each one against three rules, one of them a regex with a negative lookahead.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 10: Look-and-Say with a Regex Replace in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-10)
_11 Dec 2015_

My Advent of Code 2015 Day 10 solution in TypeScript: one regex replace per round of look-and-say, run 50 times, reading off the length at 40 on the way.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 9: Shortest and Longest Routes by Brute Force in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-9)
_10 Dec 2015_

My Advent of Code 2015 Day 9 solution in TypeScript: a small travelling salesman problem, solved by trying all 40,320 orderings with a generator.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 8: Counting Escaped Characters in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-8)
_9 Dec 2015_

My Advent of Code 2015 Day 8 solution in TypeScript: one regex replace to decode each string literal, and a character count instead of actually encoding them.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 7: Evaluating a Wire Circuit with Memoised Recursion in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-7)
_8 Dec 2015_

My Advent of Code 2015 Day 7 solution in TypeScript: store each wire's gate, evaluate lazily from wire a with a cache, and mask every result to 16 bits.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 6: A Million Lights in Typed Arrays in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-6)
_7 Dec 2015_

My Advent of Code 2015 Day 6 solution in TypeScript: two flat typed arrays for a 1000 by 1000 grid, updated cell by cell for every instruction.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 5: Naughty or Nice Strings with Regex in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-5)
_6 Dec 2015_

My Advent of Code 2015 Day 5 solution in TypeScript: each rule is one regular expression, and backreferences handle the doubled letters and repeated pairs.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 4: Mining MD5 Hashes in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-4)
_5 Dec 2015_

My Advent of Code 2015 Day 4 solution in TypeScript: brute-force MD5 with Node's crypto module, and start part 2's search where part 1 stopped.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 3: Counting Visited Houses with a Set in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-3)
_4 Dec 2015_

My Advent of Code 2015 Day 3 solution in TypeScript: walk the grid, store each house as a string key in a Set, and hand the moves out round-robin for Robo-Santa.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 2: Wrapping Paper and Ribbon in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-2)
_3 Dec 2015_

My Advent of Code 2015 Day 2 solution in TypeScript: sort each box's dimensions once, and both the paper and the ribbon formulas fall out of the two smallest sides.

**Tags:** advent-of-code, typescript, algorithms, javascript

### [Advent of Code 2015 Day 1: Counting Parentheses in TypeScript](https://www.fbritoferreira.com/blog/advent-of-code/2015/day-1)
_2 Dec 2015_

My Advent of Code 2015 Day 1 solution in TypeScript: one pass over the parentheses, tracking the floor and the first step into the basement.

**Tags:** advent-of-code, typescript, algorithms, javascript


</details>

---

## Interests

Open Source Development • AI & Machine Learning • Cloud Architecture • Technical Writing • Mentoring
