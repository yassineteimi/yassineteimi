[← Back to profile](../README.md)

# A bank's AI governance product, made installable on OpenShift in six weeks

| | |
| --- | --- |
| **Client** | One of the largest banking groups in France (name under NDA) |
| **When** | 2022, six weeks, with IBM |
| **My part** | Target architecture, Istio and OIDC design, install automation, handover to the product team |
| **Stack** | OpenShift 4.10, Red Hat OpenShift Service Mesh (Istio), Keycloak, MongoDB, Helm, Ansible |
| **Result** | Passed IBM's internal penetration and performance tests. Go-live on time, and the contract was signed. |
| **Public proof** | [Field guide](https://yassineteimi.github.io/istio-service-mesh/) and [manifests](https://github.com/yassineteimi/istio-service-mesh) |

## The problem

During Covid, the bank received more loan requests than its back office could handle. It moved AI models into production to take over the repetitive work. IBM AI Decision Coordination (AIDC) came out of that work. It decides when and how AI takes part in a business decision, and helps the bank justify its use of AI to regulators.

Before signing a large contract, the bank wanted a stable version of AIDC that installs on its own OpenShift. The product team had no platform or packaging skills in house, and the GA date left six weeks.

The bank's rules were not negotiable:

- mTLS for all traffic between services, HTTPS at the edge
- OIDC for authentication and authorization
- a highly available datastore
- an automated install for every component
- product usage reported to IBM License Manager

## Options I weighed

**1. How to encrypt traffic between services.** TLS in each service meant generating, signing and rotating certificates, and changing application code. Istio sidecars give mTLS with no code change, and the mesh's own CA issues and rotates the certificates. I chose Istio, installed through the Red Hat OpenShift Service Mesh operator, which is how Istio runs on OpenShift.

**2. How to authenticate at the edge.** I tried three approaches:

| Approach | Good | Bad |
| --- | --- | --- |
| Istio alone: `RequestAuthentication` and `AuthorizationPolicy` check a JWT | Simplest, two resources, fine-grained rules on JWT claims | No login flow. The caller has to fetch its own token. |
| oauth2-proxy injected into the ingress gateway | Full OIDC login with Keycloak, done once at the gateway | Logged in means allowed. Setup needs patches. |
| Both: oauth2-proxy logs the user in and passes the JWT, Istio checks its claims | Login flow and fine-grained rules | More moving parts |

I didn't pick one for everything. The Dispatch API is called by other applications, which can send a JWT, so it got the first approach. Studio is used by people in a browser, so it got the third.

**3. How to shape the edge.** One shared ingress gateway was the default. I gave each exposed service its own gateway instead, because OpenShift creates a route for each one automatically and the exposure stays easy to audit. All traffic was HTTPS, so I kept the OpenShift router in front of the gateways and accepted the extra hop.

## Decisions

The guide lists all twelve. The ones that shaped the design:

1. Istio for mTLS, through the Red Hat OpenShift Service Mesh operator.
2. One ingress gateway per exposed service, exposed with an OpenShift route.
3. JWT in the header for application calls to Dispatch, full OIDC flow for Studio users.
4. Rate limiting on the Dispatch API.
5. Keycloak as the identity provider.
6. Helm, with the Bitnami charts, for Keycloak and MongoDB. Ansible to install and configure everything, core application included.

## How a request flows

```mermaid
flowchart LR
  U["Studio user<br/>(browser)"] --> R1["OpenShift route"]
  A["Enterprise app<br/>(sends a JWT)"] --> R2["OpenShift route"]
  R1 --> G1["Studio gateway<br/>oauth2-proxy: OIDC login"]
  R2 --> G2["Dispatch gateway<br/>rate limit"]
  G1 -->|"JWT checked"| S["Studio"]
  G2 -->|"JWT checked"| D["Dispatch"]
  G1 -.->|"login"| K["Keycloak"]
  S -->|mTLS| D
  S -->|mTLS| M[("MongoDB")]
  D -->|mTLS| M
  D -.->|"usage"| L["IBM License<br/>Manager"]
```

The full architecture, from system context to the physical model (OpenShift 4.10 on the bank's VMware, behind an HA HAProxy pair), is in the [guide](https://yassineteimi.github.io/istio-service-mesh/architecture/).

![Architecture overview from the engagement](https://raw.githubusercontent.com/yassineteimi/istio-service-mesh/main/docs/draws/architecture_overview.png)

## How the six weeks went

- **Week 1:** success factors, scope, plan, who owns what.
- **Weeks 2 to 5:** target architecture, environment, Istio and Keycloak setup, install automation with Ansible and Helm, air-gapped scenarios included.
- **Week 6:** documentation, review of the success factors, IBM's security checks, handover.

I worked next to the product team the whole time, so they could own the install after I left.

## Results and how they were measured

| Result | How it was measured |
| --- | --- |
| Passed penetration and performance tests | IBM's internal security checks |
| Met the success factors set in week 1 | Reviewed with the team in week 6 |
| Go-live on time, contract signed | The bank's decision to sign |
| The install became the product's reference method for GA | Handed over to the product team |

## What stayed open

The pilot ran on OpenShift on IBM Cloud. The next step was validating it with the bank's infrastructure team on their own VMware platform. Routes used self-signed certificates, to be replaced with the bank's own. Plugging the bank's certificate authority into the mesh was listed as a follow-up.

[← Back to profile](../README.md)
