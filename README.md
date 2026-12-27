![Awesome Infrastructure Observability](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📊 Awesome-Infrastructure-Observability

## 🌐 Top Infrastructure Observability Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Host Metrics, Network Device Monitoring & Self-Hosted Observability Platforms*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Infrastructure Observability**. These tools monitor servers, virtual machines, containers, network devices, and cloud services—collecting CPU, memory, disk, network, and hardware health metrics—so operators can detect capacity issues, troubleshoot performance degradation, and maintain uptime across hybrid estates.



**Examples** include Dynatrace, Datadog, New Relic, Grafana Cloud, LogicMonitor, SolarWinds, Site24x7, Zabbix, Checkmk, Netdata, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **strong open-source presence at the collection and platform layers**. **Zabbix** is the most complete all-in-one open-source monitoring platform—agents, SNMP, IPMI, discovery, built-in dashboards, and native OpenTelemetry support arriving in Zabbix 8.0 LTS . **Prometheus** is the cloud-native metrics standard—pull-based collection, PromQL, and Alertmanager, paired with Grafana for visualization . **Checkmk Community** offers automatic discovery on a Nagios-compatible engine for small infrastructures . The gap versus SaaS is **managed scale and AI-assisted operations**—Dynatrace's Davis AI, Datadog's Watchdog, and New Relic's SRE Agent provide automated root-cause analysis and incident response that open-source platforms approximate but do not fully replicate.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📈 Sector Overview & Market Dynamics

The IT Infrastructure Monitoring (ITIM) market is estimated at **$6.98B–$9.31B in 2026** (within a broader **$10.47B–$11.71B** Observability Tools & Platforms market). The sector is **moderately fragmented**—driven by OpenTelemetry adoption, open-source stacks, and specialized point solutions—while **consolidating at the top** around unified enterprise platforms like Datadog, Dynatrace, and New Relic.

## ☁️ SaaS/Hosted Platforms

| Platform | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog](https://www.datadoghq.com/)** | Pro: **$15/host/month** (annual) or $18/host/month (on-demand); Enterprise: **$23/host/month** (annual); APM add-on from $31/host/month | **Free Forever**: up to **5 hosts** with **1-day metric retention**, core dashboards & unlimited users; **14-day free trial** for paid tiers | **~$4.28B TTM revenue** (~$4.52B 2026E) | Cloud-native teams wanting granular host/container billing with broad integration coverage |
| **[Dynatrace](https://www.dynatrace.com/)** | Foundation & Discovery: **$0.01/host-hour** (~$7/mo); Infrastructure Monitoring: **$0.04/host-hour** (~$29/mo); Full-Stack: **$0.01/memory-GiB-hour** (~$58/mo per 8 GiB host); Containers: $0.002/pod-hour | **15-day free trial** (no credit card required; full-featured dedicated SaaS tenant; data retained up to 30 days post-trial) | **~$2.18B TTM revenue** (~$10B–$11B EV) | Enterprises wanting infrastructure observability integrated with full-stack APM under an annual commitment |
| **[Site24x7](https://www.site24x7.com/)** | Starter/Web Uptime: **$9–$10/month** (annual); All-in-one infrastructure/APM plans from **$42+/month** | **Free Forever**: up to **50 resources** (websites/servers) with instant downtime email alerts | **~$1.5B+ annual revenue** (Zoho Corp; ~$12B+ est. valuation) | SMBs and MSPs needing website uptime, server monitoring, and APM in one platform |
| **[SolarWinds](https://www.solarwinds.com/)** | Observability SaaS: Network & Infrastructure from **$15.75/node/month**; APM from **$27.50/service/month**; Databases from $70/instance/month; Logs from $5/GB/month | **30-day free trial** (full-featured unified SaaS environment for metrics, traces, logs, and UX monitoring) | **~$797M annual revenue** ($4.4B acquisition valuation) | Enterprises wanting agentic AI operations (Avior AI) with deterministic execution and human-in-the-loop controls |
| **[Grafana Cloud](https://grafana.com/)** | Pro: **$19/month** platform fee (includes 2,232 host-hours & 37,944 container-hours), then **$0.01/host-hour** & $0.0007/container-hour; Enterprise from **$25,000+/yr** | **Free Forever**: **10,000 active metric series**, **50 GB each** for logs/traces/profiles/mo, **14-day retention**, **3 active users**, 1 stack | **~$600M+ ARR** (~$9B valuation, Grafana Labs) | Teams standardized on Prometheus/OpenTelemetry wanting managed Grafana with granular host/container billing |
| **[LogicMonitor](https://www.logicmonitor.com/)** | Hybrid Unit (HU): LM Essentials **$16–$19/HU/month**; LM Advanced **$27–$37/HU/month**; LM Signature + Edwin AI **$50–$53/HU/month** | **15-day free trial** (non-production evaluation of platform features and integrations) | **~$500M+ ARR** (~$2.4B valuation) | Organizations wanting flexible Hybrid Units across on-prem, cloud, and Kubernetes with tiered AI allowances |
| **[New Relic](https://newrelic.com/)** | **$0.40/GB** (Original) or **$0.60/GB** (Data Plus) beyond free tier; Full platform users **$99–$349/user/month** (Pro/Enterprise can switch to no-seat consumption) | **Free Forever**: **100 GB/month** data ingest (metrics, events, logs, traces), **1 full platform user**, unlimited basic users, 500 synthetic checks | **$6.5B valuation** (take-private by Francisco Partners & TPG) | Enterprises standardizing on OpenTelemetry wanting cross-cloud visibility with predictable ingest costs |



## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** [![GitHub Repo stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  **Self-hosted monitoring tool**—clean, reactive UI supporting HTTP(s), TCP, Ping, DNS, Docker containers, and push notifications across 90+ services. **Best for**: lightweight uptime and endpoint availability monitoring.

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub Repo stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  **Per-second real-time infrastructure monitoring**—zero-configuration auto-detection with hundreds of built-in collectors and instant interactive dashboards. **Best for**: deep, high-resolution host and container troubleshooting.

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  **Open-source analytics and visualization platform**—query, visualize, alert on, and understand metrics, logs, and traces across Prometheus, VictoriaMetrics, SQL, and cloud data sources. **Best for**: unified dashboards on top of collected telemetry.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub Repo stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  **Cloud-native metrics standard**—pull-based time-series collection, PromQL query language, Alertmanager integration, and native OTLP ingest in 3.x. **Best for**: Kubernetes, containers, and dynamic microservices.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub Repo stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  **Fast, cost-effective time-series database and monitoring solution**—drop-in Prometheus-compatible long-term storage with high compression and PromQL/MetricsQL support. **Best for**: scaling Prometheus metrics with lower RAM/disk footprint.

- **[Telegraf](https://github.com/influxdata/telegraf)** [![GitHub Repo stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers)  
  **Plugin-driven server agent**—lightweight Go binary with 300+ input/output plugins for collecting system, database, IoT, and network metrics. **Best for**: flexible metric collection pipelines into any TSDB or message bus.

- **[Prometheus node_exporter](https://github.com/prometheus/node_exporter)** [![GitHub Repo stars](https://img.shields.io/github/stars/prometheus/node_exporter?style=social&color=white)](https://github.com/prometheus/node_exporter/stargazers)  
  **Hardware and OS metrics exporter for Prometheus**—exposes CPU, memory, disk, network, and kernel metrics at `/metrics`. **Best for**: Linux/Unix host-level metrics in Prometheus stacks.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  **Vendor-agnostic telemetry pipeline**—receives, processes, and exports metrics, logs, and traces in OTLP and dozens of third-party formats. **Best for**: standardizing observability pipelines without vendor lock-in.

- **[Zabbix](https://github.com/zabbix/zabbix)** [![GitHub Repo stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers)  
  **All-in-one open-source monitoring platform**—AGPLv3, agents (push/pull), SNMP, IPMI, Low-Level Discovery, native HA, and native OpenTelemetry support in 8.0 LTS. **Best for**: traditional IT fleets, servers, network gear, and VMs.

- **[Checkmk](https://github.com/Checkmk/checkmk)** [![GitHub Repo stars](https://img.shields.io/github/stars/Checkmk/checkmk?style=social&color=white)](https://github.com/Checkmk/checkmk/stargazers)  
  **Enterprise-grade infrastructure & application monitoring**—automatic discovery on a Nagios-compatible engine with thousands of check plugins. **Best for**: small-to-large infrastructures wanting fast, template-driven setup.

- **[Icinga 2](https://github.com/Icinga/icinga2)** [![GitHub Repo stars](https://img.shields.io/github/stars/Icinga/icinga2?style=social&color=white)](https://github.com/Icinga/icinga2/stargazers)  
  **Scalable open-source monitoring system**—checks host/network availability, notifies on outages, and supports distributed master-satellite-agent topologies. **Best for**: teams wanting a modern, extensible Nagios-compatible monitoring engine.

- **[Nagios Core](https://github.com/NagiosEnterprises/nagioscore)** [![GitHub Repo stars](https://img.shields.io/github/stars/NagiosEnterprises/nagioscore?style=social&color=white)](https://github.com/NagiosEnterprises/nagioscore/stargazers)  
  **Classic check-based monitoring engine**—thousands of community plugins; Nagios XI (commercial) adds a web interface and configuration wizards. **Best for**: legacy environments already invested in Nagios plugins.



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



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Zabbix vs. Prometheus serve different environments**: **Zabbix** is an all-in-one platform—agents, SNMP, IPMI, discovery, built-in dashboards, SQL storage, and native HA . **Prometheus** is a cloud-native metrics engine—pull-based, local TSDB, PromQL, with Grafana for visualization and Alertmanager for alerting . **Choose Prometheus for Kubernetes/microservices; choose Zabbix for mixed fleets, network gear, and hardware health** .

- **Prometheus requires assembling components**: Visualization requires Grafana; HA requires duplicate servers plus clustered Alertmanager . **Zabbix provides HA natively** (active-standby since 6.0, Proxy HA since 7.0) .

- **Zabbix 8.0 LTS adds native OpenTelemetry**: Zabbix 8.0 LTS, released November 5, 2026, adds native OpenTelemetry support . Prior versions (7.x) had OpenTelemetry only on the roadmap .

- **Dynatrace infrastructure pricing is per-host-hour, not per-host**: **$0.04/hour for any size host** (Infrastructure Monitoring) and **$0.01/hour** (Foundation & Discovery)—a host running all month costs **~$29.20/month** for Infrastructure Monitoring . Pods are **$0.002/hour** for Kubernetes Platform Monitoring .

- **Datadog's HWMP excludes the top 1% of usage**: The High Watermark Plan bills on the 99th percentile of hourly host counts—**excluding the top 1%** to reduce spike impact . **MHP** commits to a monthly minimum with hourly billing above .

- **Grafana Cloud's platform fee includes allowances**: **$19/month** includes **2,232 host hours and 37,944 container hours** for Kubernetes Monitoring—beyond that is pay-as-you-go . **Application Observability at $0.025/host hour** includes 50 GB ingest .

- **LogicMonitor Kubernetes counts pods, not nodes**: **7 Kubernetes pods = 1 HU**—pods, not nodes . **Cloud PaaS**: 7 resources = 1 HU . **AI credits scale by package**: 20/HU (Essentials), 75/HU (Advanced), 150/HU (Signature) .



## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Infrastructure-Observability&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Infrastructure-Observability&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Infrastructure-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Infrastructure-Observability&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Infrastructure-Observability**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your SRE, DevOps, and infrastructure teams

☕ You can also support my work by buying me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**.

---

**Made for infrastructure engineers, SREs, and IT operations teams evaluating infrastructure observability and monitoring infrastructure.**  

Let's make infrastructure monitoring choices more open, workload-aware, and honestly scoped.
