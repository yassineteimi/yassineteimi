[← Back to profile](../README.md)

# Search across Salesforce and internal systems for Schneider Electric

| | |
| --- | --- |
| **Client** | Schneider Electric |
| **When** | August to December 2021, with Davidson Consulting |
| **My part** | Kubernetes architecture, CI/CD and security in the pipeline, lead of the Scrum team |
| **Stack** | Kubernetes, Java, Angular, PostgreSQL, Salesforce, GitHub Actions, Artifactory, Aqua Security |
| **Result** | Data retrieval latency down 45% |

## The problem

Business users needed product specifications, compliance reports and customer records spread across Salesforce and internal systems.

## What I designed

1. **A search engine that runs on Kubernetes,** with an architecture built around how it talks to Salesforce: scaling, security and day-to-day operations.
2. **One pipeline from commit to cluster.** GitHub Actions for CI/CD, Artifactory for artifacts.
3. **Security inside the pipeline.** Aqua Security at every stage, so security checks run before production, not after.

```mermaid
flowchart LR
  U["Business users"] --> FE["Search UI<br/>Angular"]
  FE --> API["Search services<br/>Java on Kubernetes"]
  API --> SF["Salesforce"]
  API --> INT["Internal systems"]
  API --> DB[("PostgreSQL")]
  GH["GitHub Actions"] --> AR["Artifactory"] --> AQ["Aqua scan"] --> API
```

## How we worked

I led a Scrum team with development, security and operations in it, and worked with Schneider's Salesforce developers and the business owners on what the search had to return.

## Results

Data retrieval latency went down 45%.

[← Back to profile](../README.md)
