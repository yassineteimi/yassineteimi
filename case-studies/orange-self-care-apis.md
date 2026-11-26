[← Back to profile](../README.md)

# APIs behind Orange's self-care app for home internet

| | |
| --- | --- |
| **Client** | Orange France, customer care |
| **When** | 2020 to 2021, with Davidson Consulting |
| **My part** | API architect: target architecture, OpenAPI contracts, reliability, load tests, rollout plan |
| **Stack** | WSO2 API Manager, OpenAPI, Java and Node.js services, Android and iOS app, ELK, GitLab, Jenkins, Sonar, Orange private cloud |
| **Scale** | Rollout planned for 2 million users |

## The problem

When a customer's home internet broke, the usual path was a call to support, and sometimes a Livebox replacement that didn't fix anything. Orange wanted customers to diagnose and fix common problems themselves in the app, with fewer calls to agents, fewer wrong replacements and better satisfaction.

The app had to work with systems that were already in production.

## What I designed

1. **A target architecture that respects the legacy systems.** I designed it around the systems already in production and the load the app would add to them.
2. **API contracts in OpenAPI,** published and managed in WSO2 API Manager.
3. **Reliability in production.** Load balancing and circuit breakers in front of the backends.
4. **Load tests before rollout,** planned with the system administrators.

```mermaid
flowchart LR
  APP["Orange app<br/>self-care journey"] --> GW["WSO2 API Manager<br/>OpenAPI contracts"]
  WEB["Web app<br/>for agents"] --> GW
  GW --> LB["Load balancing<br/>+ circuit breakers"]
  LB --> S1["Backend services<br/>Java, Node.js"]
  LB --> S2["Existing Orange<br/>systems"]
```

## How we worked

I worked with Capgemini's developers and Orange's own teams in 3-week sprints, and kept everyone on one architecture. I worked with the designers on the self-care journey in the app, wrote the release notes for every team that consumed the APIs, and planned the production rollout against the business owner's roadmap.

## Goals and how they were measured

I tracked these KPIs with the business owner:

| Goal | How it was measured |
| --- | --- |
| Fewer support calls for home network problems | Rate of troubleshooting calls to the call center |
| Better assistance quality | Customer surveys |

[← Back to profile](../README.md)
