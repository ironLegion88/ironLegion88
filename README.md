<!--
ARTWORK PALETTE
Edit ACTIVE_PALETTE near the top of generate_assets.py.
Run python generate_assets.py and commit the updated assets/ folder.
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/nameplate-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/nameplate-light.svg">
  <img src="./assets/nameplate-light.svg" alt="Sarthak Rathi" width="100%">
</picture>

**Building embedded systems, ML systems, and software tools.**

I’m a final-year Computer Science student at Ashoka University. I work on embedded and robotic systems, inference on edge devices, and software tools, from firmware and networking to backends and interfaces.

*B.Sc. Computer Science · Astronomy & Entrepreneurship concentrations · May 2027*

[Selected work](#selected-work) · [Other projects](#other-projects) · [Research and presentations](#research-and-presentations) · [Experience](#experience) · [Tools](#tools) · [Connect](#connect)

## Selected work

<table width="100%">
  <tbody>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/ironLegion88/fleetmesh">
          <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./assets/fleetmesh-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./assets/fleetmesh-light.svg">
            <img src="./assets/fleetmesh-light.svg" alt="A Raspberry Pi sends an inference request to a Jetson with its own workload." width="100%">
          </picture>
        </a>
        <h3>FleetMesh</h3>
        <p>A hardware study of when it pays to offload object detection from a Raspberry Pi 5 to a Jetson Orin Nano that’s running its own workload. On one wired device pair, offloading reduced median result latency from about 137 ms to 72 ms. Running locally still delivered the highest share of usable results before the deadline.</p>
        <p>Python · gRPC · ONNX Runtime · Raspberry Pi 5 · Jetson Orin Nano</p>
        <p><a href="https://github.com/ironLegion88/fleetmesh">Code</a> · <a href="https://github.com/ironLegion88/fleetmesh/blob/main/report/FleetMesh-Report.pdf">Final report</a></p>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/ironLegion88/proximesh/tree/develop">
          <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./assets/proximesh-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./assets/proximesh-light.svg">
            <img src="./assets/proximesh-light.svg" alt="Wireless mesh nodes around two vehicles at a shared zone." width="100%">
          </picture>
        </a>
        <h3>ProxiMesh</h3>
        <p>An embedded mesh that uses ultra-wideband ranging to locate a demo car and a tracked rover and coordinate their access to a shared zone. The demo build is in bench testing. For Sanchak Garg’s rover, I contributed the firmware mesh link, position forwarding, motion hold, and Jetson teleoperation relay.</p>
        <p>C · ESP32-S3 · ESP-IDF · ESP-NOW · UWB · ROS 2</p>
        <p><a href="https://github.com/ironLegion88/proximesh/tree/develop">Development build</a> · <a href="https://github.com/ironLegion88/UGV/tree/feat/proximesh-mesh-link-integration">UGV integration</a></p>
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/ironLegion88/mips-simulator">
          <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./assets/mips-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./assets/mips-light.svg">
            <img src="./assets/mips-light.svg" alt="An assembly instruction and the resulting register state." width="100%">
          </picture>
        </a>
        <h3>MIPS Studio</h3>
        <p>A browser workbench for writing and debugging MIPS32 programs. Step forward or backward through an instruction and see how it affects the datapath, five-stage pipeline, registers, and caches. Change forwarding or branch prediction settings to see how the same program behaves.</p>
        <p>Python · Flask · Next.js · TypeScript</p>
        <p><a href="https://github.com/ironLegion88/mips-simulator">Code and screenshots</a></p>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/ironLegion88/Graphloom">
          <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./assets/graphloom-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./assets/graphloom-light.svg">
            <img src="./assets/graphloom-light.svg" alt="A directed cycle and two rounds of updates after cycle repair." width="100%">
          </picture>
        </a>
        <h3>Graphloom</h3>
        <p>A Rust toolkit that finds cycles in directed dependency graphs, records the edges it removes to break them, and computes which affected nodes can refresh in parallel. I checked the results against an independent NetworkX implementation.</p>
        <p>Rust · Cargo · NetworkX verification</p>
        <p><a href="https://github.com/ironLegion88/Graphloom">Code</a> · <a href="https://github.com/ironLegion88/Graphloom/blob/main/report/Graphloom-Report.pdf">Technical report</a></p>
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/ironLegion88/fkg-graphql-layer">
          <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./assets/ifkg-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./assets/ifkg-light.svg">
            <img src="./assets/ifkg-light.svg" alt="RDF and GraphQL blocks." width="100%">
          </picture>
        </a>
        <h3>Food Knowledge Graph</h3>
        <p>A GraphQL API and browser explorer for RDF and OWL knowledge graphs. The prototype loads different ontologies into a read-only Oxigraph store and lets users search entities, inspect relationships, and explore graph neighborhoods.</p>
        <p>Python · FastAPI · Strawberry GraphQL · PyOxigraph · React</p>
        <p><a href="https://github.com/ironLegion88/fkg-graphql-layer">Code</a></p>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/ironLegion88/word-games">
          <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./assets/word-games-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./assets/word-games-light.svg">
            <img src="./assets/word-games-light.svg" alt="Five letter tiles spelling WORDS." width="100%">
          </picture>
        </a>
        <h3>Word Games</h3>
        <p>Playable terminal versions of Spelling Bee, Boggle, and Wordle. The Rust workspace includes a reusable arena-backed dictionary trie, independent reference implementations for checking solver and scoring behavior, and benchmarks with repeatable inputs.</p>
        <p>Rust · Cargo</p>
        <p><a href="https://github.com/ironLegion88/word-games">Code and quick start</a></p>
      </td>
    </tr>
  </tbody>
</table>

## Other projects

- **Software and data.** Koha search recovery and recommendations, Discord procurement automation, and district data ingestion and retrieval. [Library Recommender](https://github.com/ironLegion88/library_recommender) · [Discord Product Bot](https://github.com/Makerspace-Ashoka/DiscProdSheetify) · [IndiSight](https://github.com/ironLegion88/IndiSight-Nowcast/tree/feat/data-ingestion)
- **Applied ML and analysis.** Yelp review prediction with error analysis across vote ranges, disaster coverage comparisons, and captions for artwork conditioned on emotion. [Yelp Pipeline](https://github.com/ironLegion88/yelp-polyglot-ml-pipeline) · [Disaster Intelligence](https://github.com/ironLegion88/Disaster-Intelligence-Pipeline) · [ArtEmis Captioning](https://github.com/ironLegion88/artemis-captioning)
- **Robotics and simulation.** Design and simulation work for a research quadrotor, and a Micromouse maze solver that compares Q-learning with breadth-first search. [UAV & Digital Twin](https://github.com/ironLegion88/Autonomous-UAV) · [Micromouse](https://github.com/ironLegion88/micromouse-rl)

## Research and presentations

**ML Systems Presentations.** Two technical reports and slide decks on how vLLM manages the KV cache with PagedAttention and how Context Language Models manage long-running context. The repository includes the diagrams and Manim animation sources. [Reports, decks, and source](https://github.com/ironLegion88/MLSystems-Presentations)

## Experience

**SciCommons · Full-stack development intern**\
I’m working with Prof. Suresh Krishna at McGill on the SciCommons research feed. I’ve developed React changes for feed discovery, visibility settings, tag filters, and onboarding, and expanded browser tests for keyboard navigation and touch layouts. [Public research feed](https://feed.scicommons.org/scicommons/default)

**Indian Food Knowledge Graph · Research intern, CDSA at Ashoka University**\
Contributed to multilingual recipe search and knowledge exploration using Next.js, FastAPI, Typesense, retrieval, and voice input.

**Makerspace · Flagship project intern, Ashoka University**\
Built a procurement bot that turned product links posted in Discord into structured Google Sheets records and ran as a Linux service. [Bot repository](https://github.com/Makerspace-Ashoka/DiscProdSheetify)

**HDFC Library · Software engineering intern, Ashoka University**\
Built a FastAPI service that suggests typo corrections and related titles when a Koha search returns no results. It used over 165,000 catalogue and circulation records alongside Google Books metadata. [Service repository](https://github.com/ironLegion88/library_recommender)

**Teaching assistant · Ashoka University**\
Operating Systems, Computer Organization and Systems, and Internet of Things for the Lodha Genius Programme.

## Tools

- **Languages** · C, C++, Rust, Python, TypeScript, JavaScript, SQL
- **Embedded and robotics** · ESP32, ESP-IDF, PlatformIO, ROS 2, KiCad
- **ML and data** · PyTorch, ONNX Runtime, scikit-learn, XGBoost, Polars, PostgreSQL/PostGIS, GraphDB, Neo4j
- **Software** · Linux, Docker, GitHub Actions, React, Next.js, FastAPI, Flask, gRPC

## Connect

[LinkedIn](https://www.linkedin.com/in/sarthak--rathi)
