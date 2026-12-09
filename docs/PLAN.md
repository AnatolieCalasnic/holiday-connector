# Holiday connector - plan and findings

Personal experiment, semester 6. Anatolii Calasnic.
Last updated: 9 December 2026.

## Why this exists

The group project built one connector into the Innolics / SaZ platform: the Challenge Tool
connector (`challengetooladapter` + `challengetoolprocessor`), following the convention written
down in ADR-001. That convention was written while building that one connector, from one data
source, by a team that also owned parts of the platform.

A convention that has only ever been applied once has not been tested, and a pipeline that has
only ever carried one connector has not been shown to carry two. This experiment applies the
convention a second time, alone, to a data source with nothing in common with the first one:
public holidays from [Nager.Date](https://date.nager.at) - and runs it as a second tenant of the
same platform rather than a stack of its own.

Concretely, alongside the Challenge Tool connector and not beside it in name only:

| | Challenge Tool connector | Holiday connector |
|---|---|---|
| Registration | `POST /adapter/register` on sazmanagement | the same endpoint |
| Push | sazdatastream `POST /data/push` | the same endpoint |
| Exchange | `saz-data-exchange` | the same exchange |
| Routing key | `raw.challengetool.903` | `raw.nagerdate.904` |
| Queue | `challengetool.processor` | `nagerdate.processor` (+ its own DLQ) |
| Provider / type | 103 / 903 | 104 / 904 |
| Database | its own PostgreSQL | its own PostgreSQL |

Nothing in the platform is modified for it. If the convention holds, a second connector should
need no platform change at all - and whether that is true is the experiment.

## Question

**Does the ADR-001 connector convention generalise to a second, unrelated data source, and does the
platform's GraphQL federation actually work once there is more than one subgraph to federate?**

Two parts, because the second only becomes answerable after the first:

1. Can a connector for an unrelated source be built to the same convention without changing the
   convention? Where does it not fit, and is that the convention's fault or the source's?
2. `challengetoolprocessor` registers itself in ZooKeeper as a Federation v2 subgraph (ADR-002),
   but it is the only subgraph on the cluster. A federated graph composed from one subgraph is
   indistinguishable from that subgraph. Does a second, independent subgraph compose into one graph
   at runtime, without redeploying the router - and can one query cross from a project to the
   holidays that fall inside its term, which is a join neither service can answer alone?

The question can come out "no", and parts of it already have (see Findings).

## Method

Build the connector, then push it through the same infrastructure the group project uses, in
milestones that each end in something that either works or does not. Record what breaks, not only
what ships. The reference implementation in `_reference/` is a worked example used as a baseline;
the experiment is what is built on top of it, and each milestone below states what is baseline and
what is my own work.

Deliberately not changed from the group project, so that differences mean something: ADR-001's
envelope and registration flow, RabbitMQ as the transport, PostgreSQL per processor, one row per
entity with change detection rather than blind inserts.

## Milestones

| # | Milestone | Status |
|---|---|---|
| 1 | Adapter pulls Nager.Date, maps to the domain, detects changes | Baseline (`_reference/holidayadapter`) |
| 2 | Processor consumes its own queue, validates, upserts into its own database | Baseline (`_reference/holidayprocessor`) |
| 3 | Both run against the local SaZ stack, registering with sazmanagement and sharing `saz-data-exchange` | Baseline, verified locally |
| 4 | Integration tests against real PostgreSQL **and** real RabbitMQ (Testcontainers) | Not started - my work |
| 5 | Deployed into `innolics-data-pipeline-dev`, beside the Challenge Tool connector, sharing the same datastream and exchange | Not started - my work |
| 6 | `holidayprocessor` registers as a second Federation v2 subgraph in ZooKeeper | Not started - my work |
| 7 | One query crossing both subgraphs through the router, with no router redeploy | Not started - my work, answers question 2 |
| 8 | End-to-end trace across the AMQP hop (OpenTelemetry) | Stretch |

Milestone 4 is the gap the reference states it does not cover. It also goes further than the group
project's own tests: `JdbcProjectStoreTest` in `challengetoolprocessor` runs against a real
PostgreSQL, but nothing anywhere runs against a real broker, so the dead-letter path has never been
tested against RabbitMQ itself.

Milestone 5 is what makes the experiment a test of the architecture rather than of my own code:
two connectors, from unrelated sources, in one namespace, through one datastream and one exchange,
each with its own queue and database.

Milestones 6 and 7 are the heart of it. Until a second subgraph exists, federation on this
platform is a design on paper. The strongest form of milestone 7 is not two graphs answering
separately but one entity reaching across them: `ChallengeToolProject` already carries
`termExecution`, so a federated query can ask for a project together with the public holidays
inside its term - an answer neither processor holds on its own, composed at runtime from two
databases that never talk to each other.

## Findings so far

Recorded while building and running the baseline. Each one is friction that the Challenge Tool
connector either hides or never met.

**Unroutable messages are discarded silently.** The processor declares and binds its own queue. An
adapter that pushes before the processor has ever started loses those messages with no error
anywhere - RabbitMQ drops a message that matches no binding. Start order is therefore part of the
deployment contract, not a local convenience. This matches what was seen in the group project when
the adapter was restarted ahead of the processor.

**Registration hands back a hostname that only resolves inside the container network.** Running the
adapter from an IDE against a stack in Docker needs `DATA_API_OVERRIDE`, because the `dataApi` URL
returned by registration names a container. ADR-001 does not say which network the returned address
is valid on. This is a gap in the convention, not in the implementation.

**Provider and type identifiers are claimed, not allocated.** `104` / `904` were chosen for this
connector and are not registered anywhere. Nothing in the platform prevents two connectors from
choosing the same pair, and the consequence would be messages routed to the wrong processor. The
Challenge Tool connector did not surface this because it was the only one.

**The source has no deletions.** Nager.Date returns the holidays that exist; it never says one was
removed - the same shape as the Challenge Tool API. The convention's answer (send a snapshot of all
ids, mark what is missing, never delete) carried over unchanged. This is the convention
generalising successfully, and it is worth recording as a positive result rather than only logging
failures.

**The second connector hits the same missing dependency as the first.** The adapter registers at
`POST {management-url}/adapter/register` on sazmanagement - which is not deployed on the cluster.
The `innolics-management` namespace was created on 3 December 2026 and is still empty, and the
Challenge Tool adapter runs there against a registration stub. A second connector therefore meets
the identical blocker, which turns a workaround for one service into evidence of something
structural: the platform's registration step has no implementation on the cluster at all.

## Conclusions

To be written as milestones 4 to 7 complete. Question 1 has a provisional answer: the convention
generalises, but it is silent about network boundaries and identifier allocation, which only shows
up on the second connector. Question 2 is unanswered.

## Repository layout

| Path | What it is |
|---|---|
| `_reference/` | Worked example used as the baseline: both services, `compose.yaml`, README |
| `holidayadapter/`, `holidayprocessor/` | My own build |
| `docs/PLAN.md` | This file |
