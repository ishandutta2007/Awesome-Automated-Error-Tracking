# Awesome-Automated-Error-Tracking

# Awesome Application Topology Mapping [![Awesome](https://awesome.re)](https://awesome.re)

Top Application Topology Mapping (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source application topology mapping software, live runtime service dependency & eBPF network mappers (Dynatrace Smartscape / Datadog Service Map / Instana alternatives), software architecture & C4 modeling tools (Structurizr / IcePanel alternatives), Internal Developer Portals & service catalogs (Backstage alternatives), cloud infrastructure visualizers (Lucidscale alternatives), and commercial SaaS topology platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Runtime Service Maps, Distributed Tracing & eBPF Topology Discovery](#runtime-service-maps-distributed-tracing--ebpf-topology-discovery)
  - [Kubernetes & Container Cluster Topology Visualizers](#kubernetes--container-cluster-topology-visualizers)
  - [Software Architecture, C4 Modeling & Diagram-as-Code Tools (Structurizr / IcePanel Alternatives)](#software-architecture-c4-modeling--diagram-as-code-tools-structurizr--icepanel-alternatives)
  - [Internal Developer Portals (IDPs), Service Catalogs & Dependency Graphs](#internal-developer-portals-idps-service-catalogs--dependency-graphs)
  - [Cloud Infrastructure & Infrastructure-as-Code (IaC) Visualizers (Lucidscale Alternatives)](#cloud-infrastructure--infrastructure-as-code-iac-visualizers-lucidscale-alternatives)
  - [IT Asset, Network Topology & CMDB Discovery Suites (LeanIX Alternatives)](#it-asset-network-topology--cmdb-discovery-suites-leanix-alternatives)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Runtime Service Maps, Distributed Tracing & eBPF Topology Discovery

* [Coroot](https://coroot.com) - Open-source eBPF-powered APM and observability platform featuring automatic real-time service dependency maps, traffic flow matrices, and root-cause analysis. ([Source Code](https://github.com))
* [Apache SkyWalking](https://apache.org) - Mature open-source APM system that automatically discovers and visualizes microservice, database, and message-queue dependency topologies. ([Source Code](https://github.com))
* [SigNoz](https://signoz.io) - Open-source OpenTelemetry APM and observability platform featuring interactive service maps showing request rates, error rates, and latency across services. ([Source Code](https://github.com))
* [Jaeger](https://jaegertracing.io) - CNCF graduated open-source distributed tracing platform providing deep system architecture and service dependency DAG visualizations. ([Source Code](https://github.com))
* [Grafana (Node Graph & Tempo Service Map)](https://grafana.com) - Open-source observability console rendering interactive real-time service maps from OpenTelemetry, Tempo, and Prometheus metrics. ([Source Code](https://github.com))
* [Pixie (CNCF)](https://px.dev) - Open-source Kubernetes observability tool utilizing eBPF to automatically generate live cluster service maps without manual instrumentation. ([Source Code](https://github.com))

### Kubernetes & Container Cluster Topology Visualizers

* [Cilium Hubble](https://cilium.io) - eBPF-based networking and security observability layer for Kubernetes providing real-time L3/L4/L7 service dependency maps and network flow graphs. ([Source Code](https://github.com))
* [Kiali](https://kiali.io) - Comprehensive open-source observability console and topology visualizer for Istio service meshes showing live traffic routing, health, and edge metrics. ([Source Code](https://github.com))
* [Weave Scope](https://github.com) - Classic open-source troubleshooting and monitoring tool that automatically generates real-time interactive maps of Docker containers, processes, and Kubernetes pods.
* [Karpor (KusionStack)](https://kusionstack.io) - Open-source Kubernetes visualization and intelligence platform offering multi-cluster resource topology graphs and compliance insights. ([Source Code](https://github.com))
* [Headlamp](https://headlamp.dev) - Extensible open-source Kubernetes web UI featuring interactive cluster resource relationship maps and plugin support. ([Source Code](https://github.com))

### Software Architecture, C4 Modeling & Diagram-as-Code Tools (Structurizr / IcePanel Alternatives)

* [Structurizr Lite / DSL](https://structurizr.com) - Open-source tooling and text-based DSL for creating C4 software architecture models (System Context, Containers, Components, Code) from a single source of truth. ([Source Code](https://github.com))
* [LikeC4](https://likec4.dev) - Modern open-source Architecture-as-Code tool allowing teams to describe software architecture in a clean DSL and render live, interactive C4 diagrams in React. ([Source Code](https://github.com))
* [Diagrams (Mingrammer)](https://mingrammer.com) - Open-source Diagram-as-Code Python library for prototyping and rendering cloud system architecture topologies (AWS, GCP, Azure, Kubernetes) in code. ([Source Code](https://github.com))
* [D2 (Declarative Diagramming)](https://d2lang.com) - Modern open-source diagram scripting language turning text definitions into clean software architecture and network topology diagrams. ([Source Code](https://github.com))
* [Mermaid.js](https://js.org) - Industry-standard JavaScript diagramming library rendering Markdown-inspired text into architecture diagrams, flowcharts, and entity-relationship graphs. ([Source Code](https://github.com))

### Internal Developer Portals (IDPs), Service Catalogs & Dependency Graphs

* [Backstage (Spotify)](https://backstage.io) - CNCF open-source framework for building Internal Developer Portals featuring a centralized Software Catalog and visual entity-relationship dependency graphs. ([Source Code](https://github.com))
* [Port-style Open Catalogs / Kratix](https://kratix.io) - Open-source platform engineering framework for defining composable platform APIs, service dependencies, and developer self-service workflows. ([Source Code](https://github.com))
* [Dependency-Track (OWASP)](https://dependencytrack.org) - Open-source Component Analysis platform mapping software supply-chain dependency graphs across applications via CycloneDX SBOMs. ([Source Code](https://github.com))

### Cloud Infrastructure & Infrastructure-as-Code (IaC) Visualizers (Lucidscale Alternatives)

* [InfraMap](https://github.com) - Open-source CLI tool that reads Terraform (`tfstate` or HCL) files and generates clean, human-readable cloud infrastructure topology graphs.
* [Rover (Terraform Visualizer)](https://github.com) - Interactive open-source Terraform state and execution plan visualizer generating navigable resource dependency maps.
* [CloudMapper](https://github.com) - Open-source tool developed by Duo Security for analyzing and generating interactive network topology diagrams of AWS environments.
* [Pluralith / Terravision](https://github.com) - Open-source CLI utility that converts Terraform IaC definitions into professional cloud architecture diagrams automatically.

### IT Asset, Network Topology & CMDB Discovery Suites (LeanIX Alternatives)

* [NetBox](https://netboxlabs.com) - Premier open-source IP Address Management (IPAM) and Data Center Infrastructure Management (DCIM) source-of-truth with rack elevations and cable/interface topology maps. ([Source Code](https://github.com))
* [GLPI](https://glpi-project.org) - Comprehensive open-source IT Asset Management (ITAM) and CMDB suite featuring automated network discovery and dependency impact mapping. ([Source Code](https://github.com))
* [iTop (IT Operational Portal)](https://combodo.com) - Open-source ITIL-compliant CMDB and service management platform featuring graphical Configuration Item (CI) impact and dependency analysis. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Dynatrace Smartscape](https://dynatrace.com) - Real-time, continuously updated full-stack topology mapping engine that automatically discovers all dependencies across applications, microservices, processes, hosts, and cloud infrastructure.
* [Datadog Service Map](https://datadoghq.com) - Automatically generated visual map of application architecture derived from APM distributed traces, displaying service dependencies, latency, and error bottlenecks.
* [New Relic Maps & Service Architecture](https://newrelic.com) - Interactive topology visualization correlating upstream and downstream service dependencies, infrastructure health, and golden signals in real time.
* [Cisco AppDynamics Flow Maps](https://appdynamics.com) - Automated application topology mapping visualizing business transaction flows across distributed tiers, databases, and third-party APIs.
* [IBM Instana Application Perspectives](https://ibm.com) - Automated real-time dependency discovery and dynamic topology mapping updating every second as containers and microservices scale.
* [Spotify Backstage (Managed / Roadie / Cortex)](https://roadie.io) - Managed SaaS Internal Developer Portals built on Backstage offering automated microservice dependency catalogs, scorecards, and ownership mapping.
* [IcePanel](https://icepanel.io) - Collaborative C4 model diagramming and software architecture tool enabling engineering teams to map interactive, zoomable system topologies synced with code.
