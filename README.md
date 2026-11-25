# Yassine Teimi

Solutions architect at IBM in Paris. GPU platforms underneath, AI agents on top.

Since 2013 I’ve taken platforms from the first workshop to production, mostly for banks and regulated companies. Now it’s the same job, one layer down and one layer up. Every PoC below is public, with what I measured and what didn’t work.

## AI agents and evals

The two newest haven’t called a model yet, and they say so at the top. What they already show is the check a customer needs before buying: I held the plan against the vendor’s docs before writing any code, and wrote down every gap.

| Project | What it shows | Where it stands |
| --- | --- | --- |
| [Claude evals for a mutual insurer](https://yassineteimi.github.io/claude-evals-mutuelle/) | Can Claude triage complaints for a fictional French insurer and draft replies without missing a regulatory deadline? Success criteria and a labelled eval set come before any prompt. One finding: thinking is on by default and shares `max_tokens` with the answer, so a tight limit can cut the JSON off. | Work in progress, phase 0 of 4. Not yet run against the Claude API. [Findings](https://yassineteimi.github.io/claude-evals-mutuelle/findings/) |
| [Gemini agent go-live review](https://yassineteimi.github.io/gemini-agent-golive-review/) | Can an ADK agent on Gemini go live at a fictional French bank under EU residency rules? First finding: no current Gemini model or Agent Runtime runs in the Paris region (`europe-west9`), and the SDK accepts that region without a warning. | Work in progress, phase 0 of 4. Not yet run against Gemini. [Findings](https://yassineteimi.github.io/gemini-agent-golive-review/findings/) |
| [API, AI and MCP governance](https://yassineteimi.github.io/api-ai-mcp-governance/) | Three enforcement points for API, LLM and agent traffic, with a vendor-neutral benchmark method. | [benchmark](https://yassineteimi.github.io/api-ai-mcp-governance/) |
| [MCP for e-commerce](https://yassineteimi.github.io/mcp-ecommerce-agent/) | AI agents that read live orders, stock and returns through MCP servers. | [write-up](https://yassineteimi.github.io/mcp-ecommerce-agent/) |

## Platforms

| Project | What it shows | Proof |
| --- | --- | --- |
| [NCP partner onboarding](https://yassineteimi.github.io/ncp-partner-onboarding/) | A fictional EU GPU cloud, from hardware handover to first workloads. Two sites on two providers, one Git repo. | 20% faster GPU fault recovery |
| [GPU fleet operations](https://yassineteimi.github.io/nvidia-gpu-fleet-poc/) | A GPU node that rebuilds itself from Git and pages on-call when the hardware fails. | Under 1 min from a simulated GPU fault to on-call |
| [GitLab DevSecOps on the Free tier](https://yteimi1.gitlab.io/gitlab-devsecops-tier-poc/) | Every tier claim measured on a running pipeline, plus the gate that actually stops a deploy. | [findings](https://yteimi1.gitlab.io/gitlab-devsecops-tier-poc/) |
| [Istio on OpenShift, from a bank](https://yassineteimi.github.io/istio-service-mesh/) | The public guide from putting a bank’s AI governance product behind Istio. | [guide](https://yassineteimi.github.io/istio-service-mesh/) |

I built the NCP project with a team of Claude Code sessions on a hard deadline: a lead session planned while specialist sessions did the work in parallel.

## Client work

- IBM: Istio into production for a French bank’s AI governance product, GPU as a service designed and piloted on IBM Cloud for Crédit Agricole, and an observability PoC won at a French bank in late 2025.
- Davidson Consulting: API architect on Orange’s self-care app for a planned 2 million users, and a search engine on Kubernetes for Schneider Electric that cut data retrieval latency by 45%.
- Western Union: web and mobile money transfer live in 9 countries across the Middle East and Africa, with more than 30 engineers.

## Certifications

CKA, CKS, Red Hat Certified OpenShift Administrator, Red Hat Certified Specialist in Containers and Kubernetes, AWS Solutions Architect Associate, Terraform Associate, Vault Associate. In progress: NVIDIA NCA-AIIO, Claude Certified Architect.

## Contact

[Portfolio](https://yassineteimi.github.io/myresume/) · [LinkedIn](https://www.linkedin.com/in/yassine-teimi/) · yteimi@gmail.com
