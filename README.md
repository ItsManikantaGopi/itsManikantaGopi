# Manikanta Gopi

**Senior backend and platform engineer** · Hyderabad, India

Founding engineer at [Praja](https://github.com/praja) and creator of [Wagon](https://github.com/wagonse/wagon), an open-source search engine in Rust. I work on backend services, Kubernetes platforms, media pipelines and search.

[Website](https://manikantagopi.com) · [LinkedIn](https://www.linkedin.com/in/gopimanikanta/) · [Medium](https://medium.com/@gopimanikanta) · [Email](mailto:gopimanikanta50@gmail.com)

## Current work

### [Wagon](https://github.com/wagonse/wagon)

A search engine for ranked feeds, where likes and views change more often than the documents. It is built on Tantivy and has an Elasticsearch-compatible HTTP API.

- Updates counters in place, so the ranking changes without reindexing the document
- Runs ranking formulas as compiled expressions over text relevance, fields and live counters
- Includes a write-ahead log, sharding, replication, snapshots and a Kubernetes operator

[Benchmarks against OpenSearch](https://github.com/wagonse/wagon/blob/main/docs/comparison.md) · [Design decisions](https://github.com/wagonse/wagon/blob/main/docs/design-decisions.md) · [Clients for six languages](https://github.com/wagonse/wagon-clients)

### [Praja](https://github.com/praja)

A community app for the Telugu states. I have worked across its backend, infrastructure and media systems since 2021.

| Area | What I built or led |
| :--- | :--- |
| **Platform** | Led the production move from Azure to AWS. Own the Terraform and Kubernetes GitOps setup for 34 services. |
| **Messaging** | Founded the real-time messaging service: direct messages, private groups and channels on NestJS, Socket.IO, MongoDB and Redis. |
| **Media** | Built the video and poster rendering platform. Moving name plates from headless Chrome to Go cut rendering from 514 ms to 7 ms. |
| **Machine learning** | Built a self-hosted GPU service for background removal and face cropping. Median latency went from about 1.6 s to 0.38 s. |
| **Performance** | Led the main feed optimisation. Median latency went from 703 ms to about 398 ms, and queries per request from about 66 to 2. |

## Open source

| Project | What it does |
| :--- | :--- |
| [sidekiq-assured-jobs](https://github.com/praja/sidekiq-assured-jobs) | Recovers Sidekiq jobs that are lost when a worker crashes or is killed |
| [ai-agent-skills](https://github.com/ItsManikantaGopi/ai-agent-skills) | Teaches AI coding agents how I build, decide, research, experiment, write and review |
| [search-engines-book](https://github.com/wagonse/search-engines-book) | Explains how a search engine works by building one from first principles |

## Tools I use

| Area | Tools |
| :--- | :--- |
| **Languages** | Ruby, TypeScript, Go, Rust, Python |
| **Backend** | Rails, NestJS, Sidekiq, BullMQ, Socket.IO |
| **Data and search** | MySQL, MongoDB, Redis, OpenSearch, Tantivy |
| **Platform** | AWS, Kubernetes, Terraform, Helm, Argo CD, Karpenter, KEDA |
| **Media and ML** | FFmpeg, libvips, ONNX Runtime |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Loki |
