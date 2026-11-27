[← Back to profile](../README.md)

# Homebox: one view of a legacy app and its OpenShift replacement, signed after the PoC

| | |
| --- | --- |
| **Client** | Homebox, self-storage across France, part of the Rousselet group. I worked with the group's internal IT company, which runs shared platforms for every subsidiary. |
| **When** | March to June 2024, with IBM Client Engineering |
| **My part** | Instana expert in a four-person IBM team: scope and success criteria with the client, agent install on OpenShift and Windows, remote monitoring of IBM i, dashboards and alerts, the final demo, sizing for the proposal, training the integration partner's team |
| **Client stack** | Legacy: IIS 10, .NET Framework 4.8, DB2 on IBM i, SQL Server. Target: OpenShift 4.12 on-premises, .NET Core, RabbitMQ, Azure SQL. Instana with a SaaS backend. |
| **Result** | Homebox signed an annual Instana SaaS subscription right after the PoC. |

## The problem

Homebox runs its business on BoxPro Web, a monolith that covers the customer relationship, contracts, billing and payments. The plan was to replace it with Ariane, a set of microservices on OpenShift, by late 2024. Both would run side by side for a while, so whatever watched them had to see the old and the new together.

They already had tools for infrastructure and logs. What those tools couldn't tell them was why an incident happened: a CPU spike showed up on a graph, and the cause stayed hidden. There was no tracing at all, and Ariane was about to split one application into many services talking through RabbitMQ.

## What the PoC had to prove

The client set its success criteria up front: baselines with alerts on unusual behaviour, custom dashboards, automatic alerting they could tune, auto discovery, easy deployment and easy analysis. Four things carried the most weight.

1. **The agents work on Ariane.** Ariane was the future, so this was the main criterion: Instana agents running on their own OpenShift cluster and discovering their own services.
2. **Every call traced.** Developers and the DevOps team wanted to follow one request through their stack and check that no component was missing from the trace.
3. **Correlation.** The trace, the logs, the stack trace and the probable root cause, on one screen.
4. **Alerts where the team already works.** Alerts went into their own ticketing system, not into one more inbox.

## Two stacks, both traced

Three applications were in scope, on twelve machines: BoxPro Web and the call center on the legacy side, and Ariane on OpenShift.

```mermaid
flowchart LR
  subgraph legacy["BoxPro Web and call center (legacy)"]
    IIS["IIS 10 on Windows Server"] --> NET[".NET Framework 4.8 API"]
    NET --> DB2[("DB2 on IBM i")]
    NET --> SQL[("SQL Server")]
  end
  subgraph target["Ariane (OpenShift 4.12, on-premises)"]
    API[".NET Core services"] --> MQ["RabbitMQ"]
    API --> AZ[("Azure SQL")]
  end
  legacy -.->|agents| I["Instana SaaS backend"]
  target -.->|agents| I
```

Agents ran in the OpenShift cluster and on the Windows servers. The IBM i got no agent of its own; an agent read DB2 remotely, which mattered for the next part.

## Shared platforms, Homebox data only

This was the point the IT company cared about most. Their DB2 servers on IBM i serve every company in the group, and their team, not Homebox, would own the agent there. Homebox wanted Homebox in Instana and nothing else. The other subsidiaries' data had no place in a Homebox tool, and some of it was confidential.

So I limited the agent's IBM i sensor to Homebox's own subsystem. The agent read the shared server and sent only Homebox's DB2 activity to the backend. The OpenShift clusters were shared as well, and there the same rule went through namespaces.

## How I ran it

I worked in their agile rhythm, close to their Scrum Master. Every piece of work was a Jira user story, so anyone could see what was waiting, what was in progress and what was done. I joined their Slack and talked to the head of IT and the Scrum Master directly. When the team hit a technical question, I got on a call right away and answered for their setup, not with a link to the docs.

At the final restitution the room was full of developers. I followed requests through their own applications, and they saw the stack trace, the logs and the root cause on one screen, already correlated. Correlation is what landed. Before Instana, finding a root cause took the team hours; with it, minutes. Nobody timed that, so read it as what the team and I saw, not a benchmark.

## Why it was won, as I see it

- The same product covered the app they ran that day and the one they were moving to.
- Agents were easy to install, then to manage and update from the UI, with several ways to roll out updates.
- Correlation turned a pile of data into an answer, and the alerts gave them a head start on incidents.
- The work was visible the whole time, and answers came fast.

Developers, sysadmins, the IT team and the head of IT all backed it. It was a technical win as much as a sales one.

## Results and how they were measured

| Result | How it was measured |
| --- | --- |
| Won: annual Instana SaaS subscription | Homebox signed right after the PoC |
| Agents running on Ariane's OpenShift cluster | The main success criterion, shown on their cluster |
| Requests traced end to end within each stack | Shown at the restitution, on their own applications |
| Only Homebox data left the shared DB2 and clusters | Agent sensor limited to Homebox's subsystem, namespaces on OpenShift |
| Alerts in their ticketing system | Alerts wired to their tool during the PoC |

## Limits

The PoC ran in pre-production. What happened in production after the signature isn't part of this page. No incident times were measured, so there's no MTTR figure here.

[← Back to profile](../README.md)
