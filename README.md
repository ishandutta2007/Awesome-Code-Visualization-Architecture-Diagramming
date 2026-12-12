# Awesome-Code-Visualization-Architecture-Diagramming

## Top Code Visualization & Architecture Diagramming Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Diagrams-as-Code, C4 Software Architecture Modeling, Cloud Infrastructure Visualization & AI Codebase Mapping*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Code Visualization & Architecture Diagramming**. These tools generate interactive system architecture diagrams, C4 models, sequence and ER diagrams, cloud topology maps, and AI-synthesized repository visualizations directly from source code, declarative DSLs, and infinite canvases.



**Examples** include Eraser.io, Lucidchart, IcePanel, Miro, Whimsical, Mermaid Chart, Structurizr Cloud, Cloudcraft, Draw.io, Excalidraw+, and GitDiagram (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for Diagrams-as-Code, interactive whiteboarding, automated GitHub repo-to-diagram generation, Terraform/cloud infrastructure mapping, and static codebase dependency graphs — ideal for software architects, platform engineers, and technical leads keeping documentation synchronized with code.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Paid Tier) | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudcraft (by Datadog)](https://cloudcraft.co)** | Isometric 3D cloud architecture diagramming tool that scans live AWS and Azure environments to visualize topology, security groups, and cost estimates. | **$0/mo** (included with any Datadog account; Datadog Infrastructure Pro starts at **$15/host/mo**) | Unlimited Cloudcraft maps & team members; tied to Datadog Free tier (**5 hosts**, **1-day** metric retention) | **~$63B–$67B** market cap; **~$4.52B** projected FY2026 revenue (Datadog, NASDAQ: DDOG) |
| **[Lucidchart (Lucidscale)](https://lucidchart.com)** | Enterprise intelligent diagramming and cloud architecture visualization suite with live AWS, Azure, and GCP infrastructure auto-layout. | **$9/mo** Individual (annual) or **$15/mo** (monthly); Team **$10/user/mo** (annual, min 3 users) | **3 editable documents**, **60–75 shapes** per document, ~100 basic templates | **~$3B** valuation; **~$140M–$150M+** est. ARR (Lucid Software) |
| **[Miro](https://miro.com)** | Collaborative visual workspace offering technical architecture templates, AWS/Azure icon libraries, sequence diagramming, and AI-assisted system mapping. | **$8/member/mo** Starter (annual) or **$10/member/mo** (monthly) | **3 active editable boards**, unlimited team members, no private boards, limited Miro AI credits | **~$1.79B** equity value (Bending Spoons acquisition; $17.5B peak in 2022); **~$600M** ARR |
| **[Whimsical](https://whimsical.com)** | Fast, clean visual collaboration suite combining flowcharts, sequence diagrams, wireframes, and AI-generated system diagrams. | **$10/editor/mo** Pro (annual) or **$12/editor/mo** (monthly) | **50 new board objects/mo**, **50 new doc blocks/mo**, **1 GB** storage, **7-day** version history, 2 workspaces | Private (~$30M funding); **~$7.4M** est. ARR |
| **[Eraser.io](https://eraser.io)** | Technical design and diagram-as-code platform for engineering teams combining AI architecture generation, markdown docs, and real-time canvas collaboration. | **~$45/member/mo** Business (annual) or **$60/member/mo** (monthly) | **3 files**, **3 AI credits** total, **7-day** version history, no Git/data source integrations | Private ($4M–$6.75M seed funding); **~$2.5M–$2.8M** est. ARR |
| **[Mermaid Chart](https://mermaidchart.com)** | Hosted collaborative workspace and AI diagramming editor built around the open-source Mermaid.js text-to-diagram syntax. | **$10/user/mo** Plus (annual); **$20/user/mo** Premium (annual) | **3–5 diagrams**, ~**5 AI prompts/day**, low-res/watermarked exports | Private ($7.5M seed funding); **~$2.6M** est. ARR |
| **[Excalidraw+](https://excalidraw.com)** | Commercial cloud collaboration tier for Excalidraw featuring shared team workspaces, unlimited cloud scene storage, and real-time multiplayer rooms. | **$6/user/mo** (annual) or **$7/user/mo** (monthly) | Core `excalidraw.com` free forever: unlimited local drawings, **browser-only storage** (no cloud sync), ~**10 AI requests/day** | Private / bootstrapped (Excalidraw s.r.o.); **~$940K+** est. ARR |
| **[IcePanel](https://icepanel.io)** | Collaborative C4 model architecture diagramming and modeling platform designed to align product and engineering teams around layered system views. | **$40/editor/mo** Growth (annual) | **1 editor**, unlimited viewers, **100 model objects**, unlimited diagrams, 2 tag groups, 1 flow/diagram | Private ($500K YC seed); **~$440K** est. ARR |
| **[diagrams.net / Draw.io](https://diagrams.net)** | Browser-based diagramming application deeply integrated with Google Drive, OneDrive, GitHub, and Atlassian Confluence for technical blueprints. | **$0** standalone web/desktop; Confluence/Jira app **$0** up to 10 users, then tiered per-user pricing (11+ users) | Standalone app has **no limits**; Confluence integration free for **up to 10 users** | Private / bootstrapped (JGraph Ltd.); undisclosed revenue (profitable, top Atlassian Marketplace vendor) |
| **[Structurizr Cloud](https://structurizr.com)** | Hosted tooling built around the C4 model enabling teams to create, share, and version multiple software architecture views from a single DSL workspace. | Cloud **EOL (Sept 30, 2026)**; self-hosted Server starts at **£300/mo** (1–20 users) | Cloud service discontinued; **Structurizr DSL/CLI/Lite** remain free & open-source for local use | Defunct (Cloud shut down Sept 30, 2026; transitioned to local/self-hosted tooling) |



## Open-Source GitHub Projects



- **[Mermaid](https://github.com)**  

  JavaScript-based diagramming and charting tool that renders Markdown-inspired text definitions into flowcharts, sequence, C4, ER, and architecture diagrams.



- **[Excalidraw](https://github.com)**  

  Virtual hand-drawn style whiteboard and architecture sketching canvas featuring end-to-end encryption, real-time collaboration, and custom component libraries.



- **[Draw.io (jgraph/drawio)](https://github.com)**  

  Industry-standard open-source diagramming application supporting UML, BPMN, network topologies, and cloud architecture stencils locally or via self-hosted Docker.



- **[D2 (Terrastruct)](https://github.com)**  

  Modern declarative diagram scripting language that turns readable text into clean, auto-laid-out software architecture diagrams with Tala, Dagre, and ELK engines.



- **[Diagrams (mingrammer/diagrams)](https://github.com)**  

  "Diagram as Code" Python library allowing engineers to prototype and version-control AWS, GCP, Azure, Kubernetes, and on-prem architectures in pure Python.



- **[PlantUML](https://github.com)**  

  Battle-tested open-source tool generating UML sequence, class, component, deployment, and C4 architecture diagrams from concise plain-text descriptions.



- **[TLDraw](https://github.com)**  

  Infinite canvas SDK and collaborative whiteboarding engine widely used for custom developer diagramming tools and AI visual code sketching.



- **[GitDiagram (ahmedkhaleel2004/gitdiagram)](https://github.com)**  

  Open-source AI tool that converts any public or private GitHub repository into an interactive, clickable system architecture diagram in seconds.



- **[Structurizr Lite & DSL](https://github.com)**  

  Open-source C4 model tooling and standalone Docker web app for defining software architecture models as text and rendering synchronized system context and container views.



- **[LikeC4](https://github.com)**  

  Architecture-as-code modeling tool and Vite/React viewer built on C4 principles that compiles `.c4` DSL files into interactive, live-reloading architecture diagrams.



- **[Kroki](https://github.com)**  

  Unified open-source API gateway converting plain-text diagram definitions across 20+ engines (Mermaid, PlantUML, D2, Graphviz, C4, Structurizr) into SVG/PNG.



- **[Graphviz](https://gitlab.com)**  

  Foundational open-source graph visualization software representing structural code dependencies and directed networks via the DOT language.



- **[Code2flow](https://github.com)**  

  Static call-graph generator converting Python, JavaScript, Ruby, and PHP codebases into clean, readable function dependency flowcharts.



- **[Dependency Cruiser](https://github.com)**  

  JavaScript, TypeScript, and CoffeeScript dependency validator and visualizer outputting interactive SVG/HTML module architecture graphs.



- **[Inframap](https://github.com)**  

  Open-source CLI reading Terraform `.tfstate` or HCL files to generate clean, human-readable cloud infrastructure architecture diagrams.



- **[Rover](https://github.com)**  

  Interactive Terraform visualizer that parses execution plans and state files into a navigable web UI of cloud resources and dependencies.



- **[C4-PlantUML](https://github.com)**  

  Open-source standard library extending PlantUML with expressive macros for Context, Container, Component, and Dynamic C4 architecture diagrams.



- **[FossFLOW / Isoflow](https://github.com)**  

  Open-source React library and self-hosted web app for creating crisp isometric 3D network and cloud infrastructure diagrams.



- **[GitNexus / Repomix + Mermaid Workflows](https://github.com)**  

  Repository packing and code-structure extraction tooling frequently paired with LLMs to synthesize accurate codebase architecture diagrams.



### Additional Strong Open-Source Options



- **[Bytebase / SchemaCrawler](https://github.com)** and **[tbls](https://github.com)** for automated database ER diagram generation from live schemas.

- **[Madge](https://github.com)** for generating visual dependency graphs and detecting circular dependencies in CommonJS, AMD, and ES modules.

- **[Pydeps](https://github.com)** for visualizing Python module dependency hierarchies with Graphviz.

- **[Sourcegraph / Tree-sitter](https://github.com)** for AST-level static code parsing powering custom codebase call-graph visualizers.

- Many community **GitHub Actions + Mermaid/D2** workflows for automatically regenerating architecture SVGs on every pull request.



**Frameworks for building custom systems**: Combine **LikeC4** or **D2**, **Kroki** (unified rendering), **Tree-sitter / Dependency Cruiser** (static code analysis), and **Excalidraw** for living, version-controlled software architecture documentation.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- AI-generated codebase diagrams should be reviewed by system architects to verify runtime boundaries, security zones, and asynchronous data flows.

- Self-hosted diagramming servers and repo-to-diagram tools processing private repositories require proper authentication, secret redaction, and access controls.



---



**Made for software architects, platform engineers, tech leads, and open-source maintainers.**  

Let's keep software architecture diagrams alive, version-controlled, and synchronized with code.
