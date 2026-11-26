<img src="assets/banner.jpg" alt="Yassine Teimi. Solutions architect at IBM in Paris. GPU platforms underneath, AI agents on top." width="100%">

I'm a solutions architect at IBM in Paris. Since 2013 I've taken platforms from the first workshop to production, mostly for banks and regulated companies.

Client work comes first. Most projects link to a case study with the problem, the decisions, the build and the result.

[LinkedIn](https://www.linkedin.com/in/yassine-teimi/) · yteimi@gmail.com

## Client work

<table>
<tr>
<td width="50%" valign="top">

### [AI governance platform behind Istio](case-studies/ai-platform-istio.md)

<sub>FRENCH BANK · IBM · 2022</sub>

Six weeks to make a bank's AI governance product install on OpenShift, with mTLS between every service and OIDC at the edge.

**Passed IBM's penetration and performance tests. Contract signed.**

[Case study](case-studies/ai-platform-istio.md) · [Field guide and manifests](https://github.com/yassineteimi/istio-service-mesh)

</td>
<td width="50%" valign="top">

### [GPU as a service](case-studies/gpu-as-a-service.md)

<sub>CRÉDIT AGRICOLE · IBM · 2022</sub>

One shared GPU pool for several data science teams, with fair scheduling and live usage per team, on OpenShift.

**Pilot on IBM Cloud met its technical goals.**

[Case study](case-studies/gpu-as-a-service.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Observability PoC won at a bank](case-studies/observability-pocs.md)

<sub>FRENCH BANK · IBM · 2025</sub>

The bank chose the failure scenarios. The PoC had to show each one across its legacy and newer systems.

**Won. Signed in late 2025.** One of four observability PoCs I ran.

[Case study](case-studies/observability-pocs.md)

</td>
<td width="50%" valign="top">

### [APIs for Orange's self-care app](case-studies/orange-self-care-apis.md)

<sub>ORANGE · DAVIDSON CONSULTING · 2020 TO 2021</sub>

API architect behind the in-app flow that helps customers fix their home internet, with fewer calls to support.

**Rollout planned for 2 million users.**

[Case study](case-studies/orange-self-care-apis.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Search on Kubernetes](case-studies/schneider-search.md)

<sub>SCHNEIDER ELECTRIC · DAVIDSON CONSULTING · 2021</sub>

One search across Salesforce and internal systems, with security scans inside the delivery pipeline.

**Data retrieval latency down 45%.**

[Case study](case-studies/schneider-search.md)

</td>
<td width="50%" valign="top">

### Money transfer in 9 countries

<sub>WESTERN UNION · 2018 TO 2019</sub>

Web and mobile money transfer across the Middle East and Africa, with a real-time machine learning layer for fraud detection.

**Live in 9 countries, with more than 30 engineers.**

</td>
</tr>
</table>

## Built in public

My own PoCs, with the decisions, the numbers and what didn't work.

| Project | What it shows | Proof |
| --- | --- | --- |
| [NCP partner onboarding](https://yassineteimi.github.io/ncp-partner-onboarding/)<br><sub>GPU platforms</sub> | A fictional EU GPU cloud from hardware handover to first workloads. Two sites, two providers, one Git repo. | 20% faster GPU fault recovery |
| [GPU fleet operations](https://yassineteimi.github.io/nvidia-gpu-fleet-poc/)<br><sub>GPU platforms</sub> | A GPU node that rebuilds itself from Git and pages on-call when the hardware fails. | Simulated GPU fault to on-call in 32 s |
| [Claude evals for an insurer](https://yassineteimi.github.io/claude-evals-mutuelle/)<br><sub>AI agents</sub> | Complaint triage for a fictional French insurer. Success criteria and a labelled eval set come before any prompt. | Phase 0 of 4, not yet run. [Findings](https://yassineteimi.github.io/claude-evals-mutuelle/findings/) |
| [Gemini agent go-live review](https://yassineteimi.github.io/gemini-agent-golive-review/)<br><sub>AI agents</sub> | Can an agent go live at a fictional French bank under EU residency rules? No current Gemini model runs in the Paris region. | Phase 0 of 4, not yet run. [Findings](https://yassineteimi.github.io/gemini-agent-golive-review/findings/) |
| [API, AI and MCP governance](https://yassineteimi.github.io/api-ai-mcp-governance/)<br><sub>AI agents</sub> | Three enforcement points for API, LLM and agent traffic. | [Benchmark method](https://yassineteimi.github.io/api-ai-mcp-governance/) |
| [MCP for e-commerce](https://yassineteimi.github.io/mcp-ecommerce-agent/)<br><sub>AI agents</sub> | Agents that read live orders, stock and returns through MCP servers. Agents propose actions and a human approves them. | [Write-up](https://yassineteimi.github.io/mcp-ecommerce-agent/) |
| [GitLab DevSecOps on the Free tier](https://yteimi1.gitlab.io/gitlab-devsecops-tier-poc/)<br><sub>DevSecOps</sub> | Every tier claim measured on a running pipeline, plus the gate that stops a deploy. | [Findings](https://yteimi1.gitlab.io/gitlab-devsecops-tier-poc/) |

I built the NCP project with a team of Claude Code sessions on a hard deadline: a lead session planned while specialist sessions worked in parallel.

## Certifications

CKA, CKS, Red Hat Certified OpenShift Administrator, Red Hat Certified Specialist in Containers and Kubernetes, AWS Solutions Architect Associate, Terraform Associate, Vault Associate.

In progress: NVIDIA NCA-AIIO, Claude Certified Architect.
