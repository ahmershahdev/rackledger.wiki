<div align="center">
  <img src="https://raw.githubusercontent.com/ahmershahdev/rackledger/main/rackledger/static/mark.svg" alt="RackLedger logo" width="88" height="88">
  <h1>RackLedger</h1>
  <p><strong>Auditable server deployment history</strong></p>
  <p>
    <a href="https://rackledger.ahmershah.dev/">Live demo</a> &nbsp;&middot;&nbsp;
    <a href="https://ahmershahdev.github.io/ahmershahdev/projects/rackledger/">Project page</a> &nbsp;&middot;&nbsp;
    <a href="https://github.com/ahmershahdev/rackledger">Source code</a> &nbsp;&middot;&nbsp;
    <a href="https://github.com/ahmershahdev/rackledger/releases/latest">Latest release</a>
  </p>
</div>

RackLedger records server deployment history, execution steps and recurring failures. SHA-256 hash links preserve verifiable evidence; a microversioned HTTP API, Python client and OpenStackClient extension expose the records.

## Source mirrors

GitHub is the canonical source and release repository. Source and release tags are also available at [GitLab](https://gitlab.com/ahmershahdev/rackledger), [Codeberg](https://codeberg.org/ahmershahdev/rackledger) and [Bitbucket](https://bitbucket.org/ahmershahdev/rackledger).

The [Artifact Hub container package](https://artifacthub.io/packages/container/rackledger/rackledger) has the Signed and Verified Publisher badges.

## Guide

- [Installation and configuration](Installation-and-configuration)
- [API and CLI](API-and-CLI)
- [Operations and security](Operations-and-security)
- [Release audit and coverage](https://github.com/ahmershahdev/rackledger/blob/main/docs/release-audit.md)
- [Contribution guide](https://github.com/ahmershahdev/rackledger/blob/main/CONTRIBUTING.md)

## Walkthrough and engineering notes

[Narrated walkthrough (1:47)](https://ahmershahdev.github.io/ahmershahdev/projects/rackledger/walkthrough-720.mp4) · [Case study (6 min)](https://ahmershahdev.github.io/ahmershahdev/projects/rackledger/case-study.html) · [Engineering article (7 min)](https://ahmershahdev.github.io/ahmershahdev/projects/rackledger/article.html) · [Artifact Hub container package](https://artifacthub.io/packages/container/rackledger/rackledger)

## Preview

<table>
  <tr>
    <th width="50%">Deployment overview</th>
    <th width="50%">Deployment detail</th>
  </tr>
  <tr>
    <td><a href="https://raw.githubusercontent.com/ahmershahdev/rackledger/main/docs/media/overview.png"><img src="https://raw.githubusercontent.com/ahmershahdev/rackledger/main/docs/media/overview.png" width="100%" alt="Deployment metrics, filter controls and run history"></a></td>
    <td><a href="https://raw.githubusercontent.com/ahmershahdev/rackledger/main/docs/media/deployment.png"><img src="https://raw.githubusercontent.com/ahmershahdev/rackledger/main/docs/media/deployment.png" width="100%" alt="Deployment metadata, verified event chain and execution steps"></a></td>
  </tr>
  <tr>
    <th>Mobile workspace</th>
    <th>Project and setup guide</th>
  </tr>
  <tr>
    <td align="center"><a href="https://raw.githubusercontent.com/ahmershahdev/rackledger/main/docs/media/mobile.png"><img src="https://raw.githubusercontent.com/ahmershahdev/rackledger/main/docs/media/mobile.png" width="225" alt="Mobile dashboard with responsive status filter"></a></td>
    <td><a href="https://raw.githubusercontent.com/ahmershahdev/rackledger/main/docs/media/about.png"><img src="https://raw.githubusercontent.com/ahmershahdev/rackledger/main/docs/media/about.png" width="100%" alt="About RackLedger and local installation instructions"></a></td>
  </tr>
</table>

[Watch the walkthrough](https://raw.githubusercontent.com/ahmershahdev/rackledger/main/docs/media/walkthrough.webm)

## Technology stack

| Layer | Technologies |
|---|---|
| Web and HTTP | Python 3.12+, Flask, Jinja, Waitress |
| Data | SQLAlchemy, PostgreSQL, SQLite, Alembic |
| OpenStack conventions | oslo.config, oslo.policy, API microversions, Keystone middleware |
| Operator tools | osc-lib, cliff, Python client, shell emitter, Ansible callback |
| Operations | Docker Compose, Prometheus metrics, signed webhook outbox |
| Quality | tox, stestr, coverage.py, Playwright, Ruff, Sphinx, GitHub Actions |

## Architecture

```mermaid
flowchart LR
    Browser["Dashboard"]
    Clients["CLI / Python client / OpenStackClient"]
    Producers["Shell / Ansible"]
    Edge["HTTPS / Cloudflare"]
    API["Flask HTTP API & dashboard"]
    Policy["Token / Keystone / oslo.policy"]
    Service["State machine / idempotent ingest / analytics"]
    DB[("PostgreSQL / SQLite")]
    Admin["Management CLI / Ironic importer"]
    Outbox["Signed webhook delivery"]
    Browser --> Edge --> API
    Clients --> API
    Producers --> API
    API --> Policy --> Service
    Service --> DB
    Admin --> Service
    Admin --> DB
    DB --> Outbox
```

### Entity relationships

```mermaid
erDiagram
    SERVER ||--o{ DEPLOYMENT : records
    DEPLOYMENT ||--o{ STEP : executes
    DEPLOYMENT ||--o{ EVENT : contains
    DEPLOYMENT ||--o{ ARCHIVED_EVENT : archives
    SERVER ||--o{ IRONIC_HISTORY : imports
    DEPLOYMENT ||--o| WEBHOOK_DELIVERY : queues
    SERVER {
        string id PK
        string project
        string name
        datetime created
    }
    DEPLOYMENT {
        string id PK
        string server_id FK
        string project
        string image
        string actor
        string source
        string state
        datetime started
        datetime finished
        int event_count
        string head_hash
        bool archived
    }
    STEP {
        string id PK
        string deployment_id FK
        int order
        string name
        string state
        int duration
        text error
    }
    EVENT {
        string id PK
        string project PK
        string deployment_id FK
        int sequence
        string kind
        json payload
        datetime recorded
        string previous_hash
        string digest
    }
    ARCHIVED_EVENT {
        string id PK
        string project PK
        string deployment_id FK
        int sequence
        string kind
        json payload
        datetime recorded
        string previous_hash
        string digest
    }
    IRONIC_HISTORY {
        string id PK
        string project PK
        string server_id FK
        string node
        string severity
        text message
        datetime created
    }
    WEBHOOK_DELIVERY {
        string id PK
        string deployment_id FK
        string project
        json payload
        int attempts
        datetime next_attempt
        datetime delivered
    }
    FAILURE_GROUP {
        string project PK
        string fingerprint PK
        text message
        int count
        datetime first_seen
        datetime last_seen
    }
    RATE_BUCKET {
        string key PK
        int window PK
        int count
    }
```

Failure groups aggregate normalized errors within a project. Rate buckets track bounded request counts. Both are independent tables; project isolation is enforced in the service and policy layers.

### Deployment lifecycle

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running
    queued --> cancelled
    running --> succeeded
    running --> failed
    running --> cancelled
    succeeded --> [*]
    failed --> [*]
    cancelled --> [*]
```

Every event points to the preceding SHA-256 digest; the deployment retains its event count and head hash. The verification command checks hot and archived chains.

## Maintainer

[ahmershah.dev](https://ahmershah.dev) | [support@ahmershah.dev](mailto:support@ahmershah.dev)
