# Yassine Teimi

Solutions architect in Paris. I design AI platforms and AI agents, then build and test them hands-on.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yassine-teimi/)
[![Email](https://img.shields.io/badge/Email-EA4335?logo=gmail&logoColor=white)](mailto:yteimi@gmail.com)

Client work comes first. Most projects link to a case study with the problem, the decisions, the build and the result.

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

**Won. Signed in late 2025.** My second observability PoC win, after Homebox.

[Case study](case-studies/observability-pocs.md)

</td>
<td width="50%" valign="top">

### [Observability PoC won at Homebox](case-studies/homebox-observability.md)

<sub>HOMEBOX (ROUSSELET GROUP) · IBM · 2024</sub>

One view of a legacy .NET app with DB2 on IBM i and its microservices replacement on OpenShift, while both ran side by side.

**Won. Annual Instana SaaS subscription signed right after the PoC.**

[Case study](case-studies/homebox-observability.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [APIs for Orange's self-care app](case-studies/orange-self-care-apis.md)

<sub>ORANGE · DAVIDSON CONSULTING · 2020 TO 2021</sub>

API architect behind the in-app flow that helps customers fix their home internet, with fewer calls to support.

**Rollout planned for 2 million users.**

[Case study](case-studies/orange-self-care-apis.md)

</td>
<td width="50%" valign="top">

### [Search on Kubernetes](case-studies/schneider-search.md)

<sub>SCHNEIDER ELECTRIC · DAVIDSON CONSULTING · 2021</sub>

One search across Salesforce and internal systems, with security scans inside the delivery pipeline.

**Data retrieval latency down 45%.**

[Case study](case-studies/schneider-search.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Money transfer in 9 countries

<sub>WESTERN UNION · 2018 TO 2019</sub>

Web and mobile money transfer across the Middle East and Africa, with a real-time machine learning layer for fraud detection.

**Live in 9 countries, with more than 30 engineers.**

</td>
<td width="50%" valign="top"></td>
</tr>
</table>

## Hands-on AI labs

Proofs of concept I designed, built and ran myself: GPU clusters on rented NVIDIA hardware with measured fault detection and recovery, AI agent gateways on a Kubernetes lab, and security gates on live GitLab pipelines. The two newest are still in progress and say so.

| Project | What it shows | Proof |
| --- | --- | --- |
| [NCP partner onboarding](https://yassineteimi.github.io/ncp-partner-onboarding/)<br><sub>GPU platforms</sub> | A fictional EU GPU cloud from hardware handover to first workloads. Two sites, two providers, one Git repo. | 20% faster GPU fault recovery |
| [GPU fleet operations](https://yassineteimi.github.io/nvidia-gpu-fleet-poc/)<br><sub>GPU platforms</sub> | A GPU node that rebuilds itself from Git and pages on-call when the hardware fails. | Simulated GPU fault to on-call in 32 s |
| [Claude evals for an insurer](https://yassineteimi.github.io/claude-evals-mutuelle/)<br><sub>AI agents</sub> | Complaint triage for a fictional French insurer. Success criteria and a labelled eval set come before any prompt. | Phase 0 of 4, not yet run. [Findings](https://yassineteimi.github.io/claude-evals-mutuelle/findings/) |
| [Gemini agent go-live review](https://yassineteimi.github.io/gemini-agent-golive-review/)<br><sub>AI agents</sub> | Can an agent go live at a fictional French bank under EU residency rules? No current Gemini model runs in the Paris region. | Phase 0 of 4, not yet run. [Findings](https://yassineteimi.github.io/gemini-agent-golive-review/findings/) |
| [API, AI and MCP governance](https://yassineteimi.github.io/api-ai-mcp-governance/)<br><sub>AI agents</sub> | Three enforcement points for API, LLM and agent traffic. | [Benchmark method](https://yassineteimi.github.io/api-ai-mcp-governance/) |
| [MCP for e-commerce](https://yassineteimi.github.io/mcp-ecommerce-agent/)<br><sub>AI agents</sub> | Agents that read live orders, stock and returns through MCP servers. Agents propose actions and a human approves them. | [Write-up](https://yassineteimi.github.io/mcp-ecommerce-agent/) |
| [GitLab DevSecOps on the Free tier](https://yteimi1.gitlab.io/gitlab-devsecops-tier-poc/)<br><sub>DevSecOps</sub> | Every tier claim measured on a running pipeline, plus the gate that stops a deploy. | [Findings](https://yteimi1.gitlab.io/gitlab-devsecops-tier-poc/) |

## Certifications

<table>
<tr>
<td align="center" width="33%"><img src="https://images.credly.com/images/8b8ed108-e77d-4396-ac59-2504583b9d54/cka_from_cncfsite__281_29.png" width="110" alt="CKA badge"><br><b>Certified Kubernetes Administrator (CKA)</b><br><sub>The Linux Foundation</sub></td>
<td align="center" width="33%"><img src="https://images.credly.com/images/9945dfcb-1cca-4529-85e6-db1be3782210/kubernetes-security-specialist-logo2.png" width="110" alt="CKS badge"><br><b>Certified Kubernetes Security Specialist (CKS)</b><br><sub>The Linux Foundation</sub></td>
<td align="center" width="33%"><img src="https://images.credly.com/images/e7a34dc0-feb1-44a1-b8e7-3f825faf1c8e/blob" width="110" alt="Red Hat OpenShift Administrator badge"><br><b>Red Hat Certified OpenShift Administrator</b><br><sub>Red Hat</sub></td>
</tr>
<tr>
<td align="center" width="33%"><img src="https://images.credly.com/images/1dd8824f-d6b6-4967-906a-7bd3c0063fae/image.png" width="110" alt="Red Hat Containers and Kubernetes badge"><br><b>Red Hat Certified Specialist in Containers and Kubernetes</b><br><sub>Red Hat</sub></td>
<td align="center" width="33%"><img src="https://images.credly.com/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" width="110" alt="AWS Solutions Architect Associate badge"><br><b>AWS Certified Solutions Architect, Associate</b><br><sub>Amazon Web Services</sub></td>
<td align="center" width="33%"><img src="https://images.credly.com/images/0dc62494-dc94-469a-83af-e35309f27356/blob" width="110" alt="Terraform Associate badge"><br><b>HashiCorp Certified: Terraform Associate</b><br><sub>HashiCorp</sub></td>
</tr>
<tr>
<td align="center" width="33%"><img src="https://images.credly.com/images/d5bf51f3-18cd-4a7a-8031-e2e365ebb0ba/blob" width="110" alt="Vault Associate badge"><br><b>HashiCorp Certified: Vault Associate</b><br><sub>HashiCorp</sub></td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>
