# Awesome-Infrastructure-Observability
# Awesome-Infrastructure-Observability

# Top Infrastructure Observability Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Host Metrics, Network Device Monitoring & Self-Hosted Observability Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Infrastructure Observability**. These tools monitor servers, virtual machines, containers, network devices, and cloud services—collecting CPU, memory, disk, network, and hardware health metrics—so operators can detect capacity issues, troubleshoot performance degradation, and maintain uptime across hybrid estates.

**Examples** include Dynatrace, Datadog, New Relic, Grafana Cloud, LogicMonitor, SolarWinds, Site24x7, Zabbix, Checkmk, Netdata, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the collection and platform layers**. **Zabbix** is the most complete all-in-one open-source monitoring platform—agents, SNMP, IPMI, discovery, built-in dashboards, and native OpenTelemetry support arriving in Zabbix 8.0 LTS . **Prometheus** is the cloud-native metrics standard—pull-based collection, PromQL, and Alertmanager, paired with Grafana for visualization . **Checkmk Community** offers automatic discovery on a Nagios-compatible engine for small infrastructures . The gap versus SaaS is **managed scale and AI-assisted operations**—Dynatrace's Davis AI, Datadog's Watchdog, and New Relic's SRE Agent provide automated root-cause analysis and incident response that open-source platforms approximate but do not fully replicate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace](https://www.dynatrace.com/)**  
  **Commitment-based platform pricing with host-level granularity**—**Infrastructure Monitoring at $0.04/hour for any size host** (includes process, disk, memory, and network analysis; 4.4M custom metric data points included) . **Foundation & Discovery at $0.01/hour** covers basic host health, topology detection, and filesystem/OS services monitoring . **Full-Stack Monitoring at $0.01 per memory-GiB-hour** adds APM, root-cause analysis, code-level profiling, and Kubernetes Platform Monitoring . **Containers**: **$0.002/hour per pod** (Kubernetes metrics and events included with Full-Stack) . **Best for**: enterprises wanting infrastructure observability integrated with full-stack APM under a single annual commitment.

- **[Datadog](https://www.datadoghq.com/)**  
  **Host-based infrastructure monitoring with two billing plans**—**High Watermark Plan (HWMP)** bills on the 99th percentile of hourly host counts, excluding the top 1% to reduce spike impact; **Hybrid Monthly/Hourly Plan (MHP)** commits to a monthly minimum with hourly billing above . **What counts**: hosts (physical/virtual OS instances), containers (billed per fractional container-hour, sampled every 5 minutes), custom metrics (unique metric name + host ID + tags), devices (physical sensors), and AWS Fargate tasks . **Best for**: cloud-native teams wanting granular host/container billing with broad integration coverage.

- **[New Relic](https://newrelic.com/)**  
  **Unified telemetry with per-GB ingest pricing**—**100 GB/month free**, then **$0.40/GB original** or **$0.60/GB Data Plus** . **User pricing**: Full platform users **$99–$349/user** depending on edition; Pro and Enterprise can switch to **full consumption pricing with no user licenses** . **Infrastructure capabilities**: hosts, Kubernetes, containers, cloud services, eBPF-based network metrics (no-code eBPF for Kubernetes), and OpenTelemetry-first instrumentation . **Best for**: enterprises standardizing on OpenTelemetry wanting cross-cloud infrastructure visibility with predictable ingest costs.

- **[Grafana Cloud](https://grafana.com/)**  
  **Managed LGTM stack with per-host-hour and per-container-hour pricing**—**Kubernetes Monitoring at $0.01/host hour** (max $7.20/month if active entire month) and **$0.0007/container hour** (max $0.50/month) . **Platform fee $19/month** includes **2,232 host hours and 37,944 container hours** then pay-as-you-go . **Application Observability at $0.025/host hour** (max $18/host) with 50 GB ingest included . **Database Observability at $0.07/host hour** (~$51/host) . **Best for**: teams standardized on Prometheus/OpenTelemetry wanting managed Grafana with granular host/container billing.

- **[LogicMonitor](https://www.logicmonitor.com/)**  
  **Hybrid Unit (HU) licensing across three packages**—**LM Essentials** (foundational observability, 20 AI credits per HU), **LM Advanced** ($27/HU, 75 AI credits, Dynamic Service Insights, Automated Diagnostics and Remediation, LM Uptime), **LM Signature + Edwin AI** ($53/HU, 150 AI credits, full incident workflow automation) . **HU equivalents**: 1 on-prem resource = 1 HU; 1 cloud IaaS instance = 1 HU; **7 cloud PaaS resources = 1 HU**; **7 Kubernetes pods = 1 HU** (pods, not nodes) . **Best for**: organizations wanting flexible hybrid resource units across on-prem, cloud, and Kubernetes with tiered AI allowances.

- **[SolarWinds](https://www.solarwinds.com/)**  
  **AI-powered observability with Avior agentic AI**—standalone goal-oriented AI system that coordinates specialized agents, tracks progress toward measurable outcomes, and diagnoses issues across hybrid digital ecosystems . **AI Assistant** (formerly SW1) provides conversational, agentic AI for daily operations—summarizing outages, gathering diagnostics, identifying probable root causes, and suggesting remediation . **AI by Design framework**: transparent reasoning, controlled autonomy, granular audit trails, automated rollback, data masking, and least-privilege tool access . **Best for**: enterprises wanting agentic AI operations with deterministic execution frameworks and human-in-the-loop controls.

- **[Site24x7](https://www.site24x7.com/)**  
  **Comprehensive monitoring with website uptime, server monitoring, and application performance**—positioned for SMBs and MSPs needing infrastructure and application visibility in one platform.

## Open-Source GitHub Projects

- **[Zabbix](https://github.com/zabbix/zabbix)**  
  **All-in-one open-source monitoring platform**—**AGPLv3 since version 7.0**, no feature held back for a paid edition; the company sells support instead . **Zabbix 8.0 LTS** (November 5, 2026) adds **native OpenTelemetry support** . **Collection**: agents (push/pull), SNMP, JMX, IPMI, ODBC, agentless checks . **Architecture**: centralized server with SQL storage (MySQL/PostgreSQL, optional TimescaleDB); **native active-standby HA since 6.0**; **Proxy HA since 7.0** for load balancing . **Discovery**: Low-Level Discovery (LLD) for file systems, network interfaces, and new hosts . **Best for**: traditional IT fleets—servers, network devices, VMs—needing first-class SNMP, IPMI, and template-driven configuration in one platform.

- **[Prometheus](https://github.com/prometheus/prometheus)**  
  **Cloud-native metrics and alerting toolkit**—**Apache 2.0**, CNCF graduated . **Pull-based model**: server scrapes `/metrics` endpoints at fixed intervals; a failed scrape indicates target down . **Storage**: local TSDB, ~1–2 bytes per sample, 15-day default retention . **Query**: PromQL with labeled metrics for multi-dimensional slicing . **Alerting**: PromQL rules plus Alertmanager for grouping, silencing, inhibition, and routing . **OpenTelemetry**: **native OTLP ingest support in Prometheus 3.x** . **Best for**: Kubernetes and microservices environments where dynamic workloads change constantly—accepting that visualization requires Grafana and HA requires duplicate servers plus clustered Alertmanager.

- **[Checkmk Community](https://github.com/Checkmk/checkmk)**  
  **Nagios-compatible engine with automatic discovery**—formerly the Raw edition; vendor positions it for small infrastructures and personal projects up to about **100 hosts** . **Best for**: small teams wanting automatic service discovery without the overhead of full enterprise monitoring suites.

- **[Netdata](https://github.com/netdata/netdata)**  
  **Real-time infrastructure monitoring with per-second granularity**—auto-discovers services and generates dashboards without configuration. **Best for**: teams wanting immediate per-second visibility with minimal setup—accepting a different data model than Prometheus/Zabbix.

- **[Nagios Core](https://github.com/NagiosEnterprises/nagioscore)**  
  **Classic check-based monitoring engine**—thousands of community plugins; Nagios XI (commercial) adds a web interface and configuration wizards . **Best for**: legacy environments already invested in Nagios plugins—not for cloud-native dynamic environments.

### Additional Strong Open-Source Options

- **Prometheus node_exporter** — The agent equivalent for Prometheus—collects host metrics (CPU per process, memory, disk, logs) and exposes them at `/metrics` . **Best for**: Linux-first teams needing host-level metrics without a full platform.
- **Grafana** — Visualization layer for Prometheus and many other data sources—together they form a widely used open-source monitoring stack . **Best for**: teams wanting dashboards on top of collected metrics.
- **Checkmk Enterprise** — Commercial edition adding more features beyond Community; vendor sells support for the free tools . **Best for**: organizations wanting Checkmk with vendor-backed support.

**Frameworks for building custom systems**: For **all-in-one infrastructure monitoring with first-class SNMP/IPMI**, **Zabbix** provides agents, templates, discovery, HA, and native OpenTelemetry in 8.0 LTS . For **cloud-native Kubernetes and microservices**, **Prometheus** delivers pull-based metrics with PromQL and native OTLP ingest in 3.x—paired with **Grafana** for visualization . For **small infrastructures up to 100 hosts**, **Checkmk Community** offers automatic discovery on a Nagios-compatible engine . For **per-second real-time visibility with zero configuration**, **Netdata** auto-generates dashboards . For **legacy Nagios plugin investments**, **Nagios Core** remains the classic check-based engine . **No open-source project matches Dynatrace's Davis AI root-cause analysis** or **SolarWinds' Avior agentic AI**—those are commercial AI capabilities .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Zabbix vs. Prometheus serve different environments**: **Zabbix** is an all-in-one platform—agents, SNMP, IPMI, discovery, built-in dashboards, SQL storage, and native HA . **Prometheus** is a cloud-native metrics engine—pull-based, local TSDB, PromQL, with Grafana for visualization and Alertmanager for alerting . **Choose Prometheus for Kubernetes/microservices; choose Zabbix for mixed fleets, network gear, and hardware health** .
- **Prometheus requires assembling components**: Visualization requires Grafana; HA requires duplicate servers plus clustered Alertmanager . **Zabbix provides HA natively** (active-standby since 6.0, Proxy HA since 7.0) .
- **Zabbix 8.0 LTS adds native OpenTelemetry**: Zabbix 8.0 LTS, released November 5, 2026, adds native OpenTelemetry support . Prior versions (7.x) had OpenTelemetry only on the roadmap .
- **Dynatrace infrastructure pricing is per-host-hour, not per-host**: **$0.04/hour for any size host** (Infrastructure Monitoring) and **$0.01/hour** (Foundation & Discovery)—a host running all month costs **~$29.20/month** for Infrastructure Monitoring . Pods are **$0.002/hour** for Kubernetes Platform Monitoring .
- **Datadog's HWMP excludes the top 1% of usage**: The High Watermark Plan bills on the 99th percentile of hourly host counts—**excluding the top 1%** to reduce spike impact . **MHP** commits to a monthly minimum with hourly billing above .
- **Grafana Cloud's platform fee includes allowances**: **$19/month** includes **2,232 host hours and 37,944 container hours** for Kubernetes Monitoring—beyond that is pay-as-you-go . **Application Observability at $0.025/host hour** includes 50 GB ingest .
- **LogicMonitor Kubernetes counts pods, not nodes**: **7 Kubernetes pods = 1 HU**—pods, not nodes . **Cloud PaaS**: 7 resources = 1 HU . **AI credits scale by package**: 20/HU (Essentials), 75/HU (Advanced), 150/HU (Signature) .

---

**Made for infrastructure engineers, SREs, and IT operations teams evaluating infrastructure observability and monitoring infrastructure.**  
Let's make infrastructure monitoring choices more open, workload-aware, and honestly scoped.
