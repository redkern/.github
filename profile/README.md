<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <img alt="redkern: Node-RED palettes for teams that run Node-RED under real load" src="./assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <img alt="Node.js 22 or later" src="https://img.shields.io/badge/Node.js-22%2B-339933?logo=nodedotjs&logoColor=white">
  <img alt="Node-RED 4.1 and 5.x" src="https://img.shields.io/badge/Node--RED-4.1%20%7C%205.x-8F0000?logo=nodered&logoColor=white">
  <img alt="License Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-0969da">
  <img alt="npm provenance" src="https://img.shields.io/badge/npm-provenance-CB3837?logo=npm&logoColor=white">
</p>

<p align="center"><b>Node-RED is great until the second pod.</b></p>

Then the `delay` node limits each pod on its own, an `inject` fires once per replica, a redeploy drops in-flight
messages and a retry lives in memory until the next restart. **redkern** builds palettes for reliable runtimes and
maintainable flows: shared state across pods, safer rollouts, and editor tools to navigate, review and coordinate work.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/flow-dark.svg">
    <img alt="A message flows from Kafka through flow-control, journey and gateway on three pods, with shared state in Redis" src="./assets/flow-light.svg" width="100%">
  </picture>
</p>

## Core Node-RED vs redkern, on three pods

| What happens | Core Node-RED | redkern |
| --- | --- | --- |
| `delay` set to 10 msg/s | 30 msg/s, and it changes with every HPA step | 10 msg/s for the whole cluster · **flow-control** |
| Kafka redelivers a message | processed twice | claim and commit drops the duplicate · **flow-control** |
| `inject` at 09:00 | fires three times | fires once, in the schedule's own timezone · **scheduler** |
| "Send a push in 2 hours" | lost on restart | kept in Redis, claimed by one pod · **jobs** |
| A rider moves through onboarding | step state in context, one per pod | one state per rider, atomic transitions · **journey** |
| Redeploy in the middle of a stream | in-flight messages dropped | drained and acknowledged · **redis**, **kafka** |
| Calls to a partner API | each pod has its own limit | one limit and one queue for all pods · **gateway** |

## Palettes

Each palette works on its own. Pick a job below, then install only what you need.

<p align="center">
  <a href="#move-data">Move data</a> ·
  <a href="#coordinate-work-across-pods">Coordinate work across pods</a> ·
  <a href="#organize-and-review-flows">Organize and review flows</a> ·
  <a href="#collaborate-in-the-editor">Collaborate in the editor</a> ·
  <a href="#observe-runtimes">Observe runtimes</a>
</p>

<details>
<summary><strong>Choose a starting point</strong></summary>

| If you want to... | Start with |
| --- | --- |
| Share rate limits, retries or idempotency across replicas | [Flow Control](https://github.com/redkern/node-red-flow-control) |
| Schedule work, run delayed jobs or manage long-lived journeys | [Scheduler](https://github.com/redkern/node-red-scheduler), [Jobs](https://github.com/redkern/node-red-jobs), [Journey](https://github.com/redkern/node-red-journey) |
| Connect instances or work with Redis, Kafka or Snowflake | [Gateway](https://github.com/redkern/node-red-gateway), [Redis](https://github.com/redkern/node-red-redis), [Kafka](https://github.com/redkern/node-red-kafka), [Snowflake](https://github.com/redkern/node-red-snowflake) |
| Normalize and decline Ukrainian personal names | [Declension](https://github.com/redkern/node-red-declension) |
| Navigate a large project, map dependencies or review changes | [Folders](https://github.com/redkern/node-red-flow-folders), [Flow Atlas](https://github.com/redkern/node-red-flow-atlas), [Review](https://github.com/redkern/node-red-review), [Flow Splitter](https://github.com/redkern/node-red-flow-splitter) |
| Debug across pods or see who's editing and where undeployed changes are | [Cluster Debug](https://github.com/redkern/node-red-cluster-debug), [Presence](https://github.com/redkern/node-red-presence) |
| Export metrics from redkern palettes | [Prometheus](https://github.com/redkern/node-red-prometheus) |

</details>

For example, to connect Node-RED instances:

```bash
npm install @redkern/node-red-gateway
```

#### Move data

| | Package | What it does | Status |
| :---: | --- | --- | --- |
| <img src="./assets/gateway.svg" width="36" alt=""> | [`@redkern/node-red-gateway`](https://github.com/redkern/node-red-gateway) | Gateway between Node-RED instances over WebSocket: distributed rate limiting (GCRA), Redis Streams queue, idempotency, deadlines and retries | [![npm](https://img.shields.io/npm/v/@redkern/node-red-gateway?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-gateway) |
| <img src="./assets/kafka.svg" width="36" alt=""> | [`@redkern/node-red-kafka`](https://github.com/redkern/node-red-kafka) | Kafka on librdkafka: consumer groups with manual ack, Protobuf and Avro via Schema Registry, SCRAM | [![npm](https://img.shields.io/npm/v/@redkern/node-red-kafka?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-kafka) |
| <img src="./assets/redis.svg" width="36" alt=""> | [`@redkern/node-red-redis`](https://github.com/redkern/node-red-redis) | Redis commands, Pub/Sub and Streams with consumer groups, PEL recovery, DLQ, backpressure and drain for rollouts | [![npm](https://img.shields.io/npm/v/@redkern/node-red-redis?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-redis) |
| <img src="./assets/snowflake.svg" width="36" alt=""> | [`@redkern/node-red-snowflake`](https://github.com/redkern/node-red-snowflake) | Snowflake queries with key-pair auth, a managed connection pool, timeouts, cancellation and row limits | [![npm](https://img.shields.io/npm/v/@redkern/node-red-snowflake?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-snowflake) |
| <img src="./assets/declension.svg" width="36" alt=""> | [`@redkern/node-red-declension`](https://github.com/redkern/node-red-declension) | Normalize and decline Ukrainian personal names with grammatical-gender detection and explicit fallback outputs | ![in development](https://img.shields.io/badge/in%20development-6e7681) |

#### Coordinate work across pods

| | Package | What it does | Status |
| :---: | --- | --- | --- |
| <img src="./assets/scheduler.svg" width="36" alt=""> | [`@redkern/node-red-scheduler`](https://github.com/redkern/node-red-scheduler) | Schedules built in the editor instead of cron: a timezone per schedule, a preview of the next runs, overlap protection and optional run-once across pods | [![npm](https://img.shields.io/npm/v/@redkern/node-red-scheduler?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-scheduler) |
| <img src="./assets/flow-control.svg" width="36" alt=""> | [`@redkern/node-red-flow-control`](https://github.com/redkern/node-red-flow-control) | Flow control shared by all pods through Redis: idempotency with claim and commit, rate limits and per-key frequency caps, semaphores, retries with backoff and DLQ, message rate meters | [![npm](https://img.shields.io/npm/v/@redkern/node-red-flow-control?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-flow-control) |
| <img src="./assets/jobs.svg" width="36" alt=""> | [`@redkern/node-red-jobs`](https://github.com/redkern/node-red-jobs) | Delayed jobs that survive restarts: schedule by job ID, cancel by tag, workers that claim jobs atomically across pods, ack and nack with retry and DLQ | [![npm](https://img.shields.io/npm/v/@redkern/node-red-jobs?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-jobs) |
| <img src="./assets/journey.svg" width="36" alt=""> | [`@redkern/node-red-journey`](https://github.com/redkern/node-red-journey) | Persistent state machines for multi-step journeys: definitions versioned in Git, per-entity state in Redis, timers, atomic transitions across pods | [![npm](https://img.shields.io/npm/v/@redkern/node-red-journey?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-journey) |

#### Organize and review flows

| | Package | What it does | Status |
| :---: | --- | --- | --- |
| — | [`@redkern/node-red-flow-folders`](https://github.com/redkern/node-red-flow-folders) | Group tabs into folders and switch between them with searchable navigation, without patching Node-RED's tab bar | [![npm](https://img.shields.io/npm/v/@redkern/node-red-flow-folders?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-flow-folders) |
| — | [`@redkern/node-red-flow-atlas`](https://github.com/redkern/node-red-flow-atlas) | Generate a deterministic dependency map from deployed flows, with a searchable editor sidebar and CLI checks | [![npm](https://img.shields.io/npm/v/@redkern/node-red-flow-atlas?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-flow-atlas) |
| — | [`@redkern/node-red-review`](https://github.com/redkern/node-red-review) | Compare editor flows with deployed state or project history; inspect node, wiring and code changes without exposing credentials | [![npm](https://img.shields.io/npm/v/@redkern/node-red-review?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-review) |
| <img src="./assets/flow-splitter.svg" width="36" alt=""> | [`@redkern/node-red-flow-splitter`](https://github.com/redkern/node-red-flow-splitter) | Split `flows.json` into per-tab files with stable names for Git review and audit trails | [![npm](https://img.shields.io/npm/v/@redkern/node-red-flow-splitter?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-flow-splitter) |

#### Collaborate in the editor

| | Package | What it does | Status |
| :---: | --- | --- | --- |
| — | [`@redkern/node-red-presence`](https://github.com/redkern/node-red-presence) | See active editors, tabs with undeployed changes and soft claims; claims coordinate work but never block deploys | [![npm](https://img.shields.io/npm/v/@redkern/node-red-presence?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-presence) |
| — | [`@redkern/node-red-cluster-debug`](https://github.com/redkern/node-red-cluster-debug) | Relay debug records, statuses and warnings from Node-RED workers to a master editor across a Redis-connected cluster | ![alpha](https://img.shields.io/badge/alpha-6e7681) |

#### Observe runtimes

| | Package | What it does | Status |
| :---: | --- | --- | --- |
| <img src="./assets/prometheus.svg" width="36" alt=""> | [`@redkern/node-red-prometheus`](https://github.com/redkern/node-red-prometheus) | Contract-based Prometheus metrics with cardinality limits; one `/metrics` for all redkern palettes | [![npm](https://img.shields.io/npm/v/@redkern/node-red-prometheus?label=npm&color=A9DCD6)](https://www.npmjs.com/package/@redkern/node-red-prometheus) |

#### Foundation

| | Package | What it does | Status |
| :---: | --- | --- | --- |
| <img src="./assets/kit.svg" width="36" alt=""> | [`@redkern/node-red-kit`](https://github.com/redkern/node-red-kit) | Zero-dependency runtime library shared by all redkern packages: config, secrets, auth, lifecycle, resilience, Redis client factory, metrics | [![npm](https://img.shields.io/npm/v/@redkern/node-red-kit?label=npm&color=D0D7DE)](https://www.npmjs.com/package/@redkern/node-red-kit) |

<sub>npm badges show the latest published version; see each repository for release notes and preview builds.</sub>

## Principles

<table>
<tr>
<td width="50%" valign="top">

**Honest delivery guarantees**<br>
No silent message loss on redeploy, pause or rollout. Where at-least-once means a message can arrive twice, the docs say so.

</td>
<td width="50%" valign="top">

**Multi-pod aware**<br>
Consumer identity, limits, locks, backpressure, drain and cleanup work with HPA and rolling deploys.

</td>
</tr>
<tr>
<td valign="top">

**Secure by default**<br>
Secrets live in credentials, admin APIs sit behind Node-RED permissions, and no listener accepts unauthenticated traffic beyond loopback.

</td>
<td valign="top">

**Independent palettes**<br>
Packages share only `@redkern/node-red-kit`, which has no runtime dependencies. No palette depends on another palette.

</td>
</tr>
<tr>
<td valign="top">

**Safe to migrate**<br>
Data names such as Redis keys, Kafka group IDs and metric names never change, so dashboards and offsets survive the switch.

</td>
<td valign="top">

**Editor-native tools**<br>
Runtime nodes surface state in the editor; navigation, presence and review use Node-RED's editor experience.

</td>
</tr>
</table>

## Releases

Stable versions from 1.0.0 are published to npm from GitHub Actions with provenance. Pre-releases are available as tarballs on GitHub Releases. Every package follows semver and keeps a changelog.

## Contact

- **Bugs and questions:** open an issue in the package repository
- **Security:** see our [security policy](https://github.com/redkern/.github/blob/main/SECURITY.md)
- **Everything else:** support@redkern.com

---

<p align="center"><sub>Apache-2.0 licensed · Made in Kyiv</sub></p>
