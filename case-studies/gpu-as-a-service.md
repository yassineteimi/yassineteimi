[← Back to profile](../README.md)

# GPU as a service for Crédit Agricole's data science teams

| | |
| --- | --- |
| **Client** | Crédit Agricole, group IT |
| **When** | March to June 2022, with IBM |
| **My part** | Workshops, platform sizing, architecture options, statement of work, pilot on IBM Cloud |
| **Stack** | Red Hat OpenShift, IBM Cloud Pak for Data, IBM Cloud |
| **Result** | The pilot met its technical goals: one shared GPU pool, fair scheduling between teams, live usage. |

## The problem

Several data science teams needed GPUs to train and serve models. The group's IT department wanted one pool that every team could book, a fair share for each team without losing performance or overspending, and a live view of who used what.

## What I did first

I ran design thinking workshops with IT and the data science teams. We wrote down the use cases, the scope of a first version and the success criteria.

## Decisions

1. **OpenShift with Cloud Pak for Data** as the platform.
2. **Architecture inside the group's OpenShift guidelines.** I wrote up the options and checked each one against the rules the group already applies to its clusters.
3. **A dry run on IBM Cloud before going on-premises.** I led it.

```mermaid
flowchart LR
  T1["Data science<br/>team A"] --> P["Cloud Pak for Data<br/>projects"]
  T2["Data science<br/>team B"] --> P
  T3["Data science<br/>team C"] --> P
  P --> O["OpenShift<br/>shared GPU pool<br/>fair scheduling"]
  O --> U["Live usage<br/>per team"]
  IT["Group IT"] --> U
```

## What I owned

- Sizing of OpenShift and Cloud Pak for Data for the bank's workloads.
- The statement of work, and updates to every stakeholder.
- Product demos, prepared with the account team.

## Results

The pilot ran on IBM Cloud and met its technical goals: one shared pool, fair scheduling between teams and live usage per team.

[← Back to profile](../README.md)
