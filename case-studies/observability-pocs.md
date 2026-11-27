[← Back to profile](../README.md)

# Observability PoCs in banking, healthcare, insurance and self-storage

| | |
| --- | --- |
| **Clients** | A French bank (2025). Before that, in 2024: Cypath (healthcare labs), IRCEM (health insurance), Homebox (Rousselet group). |
| **When** | 2024 to 2025, with IBM |
| **My part** | PoC scope and scenarios, install in the client's environment, demos, sizing for the commercial proposal, training the partner's team |
| **Stack** | IBM Instana, OpenTelemetry, OpenShift, .NET, IBM i, VMware, Windows Server |
| **Result** | Won at Homebox: an annual Instana SaaS subscription right after the PoC, in 2024. Won at the bank: it chose Instana after the PoC and signed in late 2025. |

## The problem

Each client had the same gap in a different shape.

- **Cypath:** the core application, used remotely by every lab, kept slowing down. The CTO had no tool to find the cause.
- **IRCEM:** incidents hit the customer portal, and the team could see the infrastructure but not the application.
- **Homebox:** a legacy monolith and a new microservices platform on OpenShift had to run side by side during the migration, and both needed to be visible. It has [its own case study](homebox-observability.md).
- **The bank:** legacy and newer systems that had to be watched in one place.

## How I ran the PoCs

1. **Workshops first.** With the client's team, we agreed the scope and the failure scenarios the PoC had to show.
2. **Install where the client runs.** Mostly on-premises, so I checked every software version against what the agents support before installing.
3. **Their scenarios, their systems.** Dashboards built with the client's team, then each scenario shown on the client's own systems.
4. **Size the real thing.** The PoC data went into the sizing the sales team used for the proposal.
5. **Leave the partner able to run it.** On the 2024 PoCs, I trained the integration partner's team on architecture and install.

```mermaid
flowchart LR
  W["Workshops<br/>scope + scenarios"] --> I["Install in the<br/>client's environment"]
  I --> S["Play the client's<br/>scenarios live"]
  S --> Z["Sizing for<br/>the proposal"]
  Z --> P["Partner trained<br/>to deliver"]
```

## Decisions that mattered

- **Let the client pick the scenarios.** At the bank, the scenarios came from the bank.
- **Cover old and new together.** At Homebox, a legacy monolith and a new platform on OpenShift. At the bank, legacy and newer systems, with OpenTelemetry.
- **Bring third parties in.** At Cypath I worked with the software vendor to understand the application. At IRCEM I worked with DBMarlin to add database visibility.

## Results and how they were measured

| Result | How it was measured |
| --- | --- |
| PoC won at Homebox | The team's internal survey scored it 9.5 out of 10, then Homebox signed an annual Instana SaaS subscription in 2024 |
| PoC won at the bank | Scenarios chosen by the bank, then the bank's decision to sign in late 2025 |
| Three PoCs delivered in 2024 | Scenarios agreed in the workshops, played on the client's systems |
| Proposals based on real data | Sizing from the PoC environments |
| Partner team trained (2024) | Training on design and install |

[← Back to profile](../README.md)
