<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Arbaz Khan — AI Systems Engineer & Open-Source Contributor" src="./assets/banner-dark.svg" width="100%">
</picture>

<br/>

I build agentic workflows, reliability tooling, and open-source fixes across Python and AI libraries. Studying BS Artificial Intelligence at **FAST NUCES**, focused on how models, runtimes, and distributed systems hold up in production.

<p>
  <a href="https://arbazk07.github.io"><img src="https://img.shields.io/badge/Research_%26_Notes-arbazk07.github.io-0e1422?style=flat-square&logo=readthedocs&logoColor=38bdf8" alt="Research & Notes" /></a>
  <a href="https://dev.to/arbazk07"><img src="https://img.shields.io/badge/DEV.to-%40arbazk07-0e1422?style=flat-square&logo=devdotto&logoColor=e2e8f0" alt="DEV.to" /></a>
  <a href="https://www.linkedin.com/in/muhammad-arbaz-khan-ai/"><img src="https://img.shields.io/badge/LinkedIn-Muhammad_Arbaz_Khan-0e1422?style=flat-square&logo=linkedin&logoColor=818cf8" alt="LinkedIn" /></a>
  <a href="mailto:marbazkhaan07@gmail.com"><img src="https://img.shields.io/badge/Email-marbazkhaan07%40gmail.com-0e1422?style=flat-square&logo=gmail&logoColor=2dd4bf" alt="Email" /></a>
  <a href="https://instagram.com/m.arbaz.khaan"><img src="https://img.shields.io/badge/Instagram-%40m.arbaz.khaan-0e1422?style=flat-square&logo=instagram&logoColor=f472b6" alt="Instagram" /></a>
</p>

---

### Open Source

Merged upstream contributions across computer vision, vector search, and agentic web infrastructure:

| Project | Contribution | PR |
| :--- | :--- | :---: |
| **[roboflow/supervision](https://github.com/roboflow/supervision)** | Fixed missing frame duration handling in `_video_timing` *(shipped in `v0.34.4`)* | [`#3458`](https://github.com/roboflow/supervision/pull/3458) |
| **[qdrant/qdrant-client](https://github.com/qdrant/qdrant-client)** | Propagated `is_local_mode` to parallel inference workers for local execution | [`#1863`](https://github.com/qdrant/qdrant-client/pull/1863) |
| **[cognizant-ai-labs/agentic-web](https://github.com/cognizant-ai-labs/agentic-web)** | Added ScopeShield &amp; PayRail Oracle under Open Agentic Web (MVP Profile 0.3) | [`#373`](https://github.com/cognizant-ai-labs/agentic-web/pull/373) |

---

### Selected Builds & Research

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/arbazk07/patchswarm-ai"><strong>patchswarm-ai</strong></a> &nbsp;<code>Multi-Agent Security</code>
      <br/><br/>
      Autonomous multi-agent code security auditor and patch verification studio structured around Recon, RedTeam, Patch, and Verifier stages.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/arbazk07/faultbench-lab"><strong>faultbench-lab</strong></a> &nbsp;<code>Chaos &amp; Resilience</code>
      <br/><br/>
      Interactive API &amp; AI resilience oscilloscope, chaos fault-injection workbench, and TypeScript/Python middleware synthesizer.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/arbazk07/llm-carbon-router-sim"><strong>llm-carbon-router-sim</strong></a> &nbsp;<code>Systems Simulation</code>
      <br/><br/>
      Trace-driven discrete-event simulator evaluating carbon-aware LLM request routing under bursty Azure arrivals and stale grid telemetry.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/arbazk07/aqi-capsnet-leakage-audit"><strong>aqi-capsnet-leakage-audit</strong></a> &nbsp;<code>Evaluation Audit</code>
      <br/><br/>
      Matched 2&times;2 factorial study isolating target-proxy leakage from pre-split KNN imputation in CapsuleNet and XGBoost air-quality models.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/arbazk07/scopeshield-agentic-web"><strong>scopeshield-agentic-web</strong></a> &nbsp;<code>Agentic Web</code>
      <br/><br/>
      Two-origin privacy-first freelance contract risk and cross-border payout desk (<a href="https://payrail-oracle.vercel.app">live deployment</a>).
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/arbazk07/leasegate-stellar"><strong>leasegate-stellar</strong></a> &nbsp;<code>Agent Mandates</code>
      <br/><br/>
      Escrowed spending-cap mandates and SHA-256 receipt proofs for autonomous AI agents on Stellar Soroban.
    </td>
  </tr>
</table>

---

### Engineering Notes & Papers

- **[Handling Missing Frame Durations in Supervision's `_video_timing`](https://arbazk07.github.io/posts/supervision-video-timing-missing-duration/)** — root-cause trace behind merged fix `#3458` (`v0.34.4`)
- **[Preventing False-Positive Agent Trace Detection in `datasets`](https://arbazk07.github.io/posts/datasets-agent-traces-false-positive/)** — lazy Arrow type-gated detection (`#9444`)
- **[Making `ColumnDataSource.patch` Atomic in Bokeh](https://arbazk07.github.io/posts/bokeh-cds-patch-rollback/)** — slice-copy rollback without full-column cloning (`#16145`)
- **[Preserving Loop & Conditional Redefinitions in Marimo](https://arbazk07.github.io/posts/marimo-notebook-converter-redefs/)** — carry-in bindings for reactive DAG conversion (`#12624`)
- **[Debugging Local BM25 Multiprocessing in `qdrant-client`](https://arbazk07.github.io/posts/qdrant-local-bm25-multiprocessing/)** — root-cause trace behind merged fix `#1863`
- **[Carbon-Aware LLM Routing Under Stale Grid Signals](https://arbazk07.github.io/posts/carbon-aware-llm-routing/)** — discrete-event findings &amp; [paper PDF](https://arbazk07.github.io/papers/carbon-aware-llm-routing.pdf)
- **[Separating Target-Proxy Leakage from Pre-Split KNN Imputation](https://arbazk07.github.io/posts/aqi-target-leakage-audit/)** — 2&times;2 factorial evaluation &amp; [paper PDF](https://arbazk07.github.io/papers/aqi-capsnet-leakage-audit.pdf)

---

### Stack

| Area | Tools |
| :--- | :--- |
| **Languages** | `Python` · `C++` · `C` · `TypeScript` · `JavaScript` · `x86 Assembly` |
| **AI &amp; Data** | `PyTorch` · `XGBoost` · `NumPy` · `pandas` · `Qdrant` · `Hugging Face` · `OpenCV` |
| **Systems &amp; Web** | `FastAPI` · `React` · `Playwright` · `POSIX IPC` · `Cloudflare Workers` · `Git / CI` |

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg">
  <img alt="" src="./assets/footer-dark.svg" width="100%">
</picture>
