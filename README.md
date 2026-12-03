


<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
      srcset="images/brand/01_full-logo_for-dark-products_transparent.png">
    <source media="(prefers-color-scheme: light)"
      srcset="images/brand/02_full-logo_for-light-products_transparent.png">
    <img alt="PointRange Systems"
      src="images/brand/02_full-logo_for-light-products_transparent.png"
      width="450">
  </picture>
</p>

<h3 align="center">Oregon Roots. Remote Reach.</h3>

<p align="center">
  Remote Monitoring | IoT Infrastructure | Data Engineering
</p>

<p align="center">
  <a href="https://pointrangesystems.com">
    <img src="https://img.shields.io/badge/Visit_Website-002038?style=for-the-badge&logo=googlechrome&logoColor=white">
  </a>
  <img src="https://img.shields.io/badge/Status-Field_Testing-2bb3c0?style=for-the-badge">
</p>

---

## Overview

PointRange Systems is an independent technology venture based in Southern Oregon, focused on making remote monitoring practical, accessible, and affordable.

Built from firsthand agricultural experience, PointRange combines long-range wireless sensors, automated data pipelines, and operational dashboards to help people understand what's happening at remote sites without having to physically check them.

Our mission is simple: turn real-world signals into meaningful, actionable information.

## Applications

| Application | Monitoring Capability |
|---|---|
| Agriculture | Soil moisture, temperature, and electrical conductivity |
| Water Infrastructure | Tank, well, cistern, and trough levels |
| Equipment | Pump status, runtime, and equipment activity |
| Environmental Monitoring | Field conditions and weather integration |
| Remote Infrastructure | Battery health, connectivity, and device uptime |
| Property Management | Irrigation conditions and remote site monitoring |

## System Architecture

The existing field-testing infrastructure uses LoRaWAN sensors and self-hosted data services to collect, process, store, and visualize telemetry.

```mermaid
flowchart TD
    A[Field Sensors] --> B[LoRaWAN Gateway]
    B --> C[ChirpStack]
    C --> D[MQTT / Mosquitto]
    D --> E[Node-RED]
    E --> F[InfluxDB]
    E --> G[PostgreSQL]
    F --> H[Grafana Dashboards]
    G --> I[Device and Site Management]
    H --> J[Operational Insights]
    H -. Planned Cloud Integration .-> K[AWS Infrastructure]
    K -.-> L[Web-Based Dashboards]
```

## Technology Stack

### Field Hardware and Connectivity

![LoRaWAN](https://img.shields.io/badge/LoRaWAN-002038?style=flat-square)
![LTE](https://img.shields.io/badge/LTE-002038?style=flat-square)
![Dragino](https://img.shields.io/badge/Dragino-002038?style=flat-square)
![RS485](https://img.shields.io/badge/RS485-002038?style=flat-square)

- Dragino LPS8-N and DLOS8N gateways
- Wireless environmental and industrial sensors
- Solar and LTE-enabled remote deployments

### Data Engineering and Infrastructure

![Docker](https://img.shields.io/badge/Docker-002038?style=flat-square&logo=docker&logoColor=2bb3c0)
![Proxmox](https://img.shields.io/badge/Proxmox-002038?style=flat-square&logo=proxmox&logoColor=2bb3c0)
![Node-RED](https://img.shields.io/badge/Node--RED-002038?style=flat-square&logo=nodered&logoColor=2bb3c0)
![MQTT](https://img.shields.io/badge/MQTT-002038?style=flat-square&logo=mqtt&logoColor=2bb3c0)
![Linux](https://img.shields.io/badge/Linux-002038?style=flat-square&logo=linux&logoColor=2bb3c0)

- ChirpStack LoRaWAN network server
- MQTT messaging and telemetry ingestion
- Automated data transformation and validation
- Containerized, self-hosted infrastructure

### Data Storage and Observability

![InfluxDB](https://img.shields.io/badge/InfluxDB-002038?style=flat-square&logo=influxdb&logoColor=2bb3c0)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-002038?style=flat-square&logo=postgresql&logoColor=2bb3c0)
![Grafana](https://img.shields.io/badge/Grafana-002038?style=flat-square&logo=grafana&logoColor=2bb3c0)

- Time-series data storage
- Historical trend analysis
- Operational dashboards
- Infrastructure and device health monitoring

### Web Development

![HTML5](https://img.shields.io/badge/HTML5-002038?style=flat-square&logo=html5&logoColor=2bb3c0)
![CSS3](https://img.shields.io/badge/CSS3-002038?style=flat-square&logo=css3&logoColor=2bb3c0)
![JavaScript](https://img.shields.io/badge/JavaScript-002038?style=flat-square&logo=javascript&logoColor=2bb3c0)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-002038?style=flat-square&logo=github&logoColor=2bb3c0)

## From the Field

PointRange Systems is being developed and tested on agricultural land in the Klamath Basin.

<p align="center">
  <img src="images/field/sensor-hardware-800.webp" width="30%" alt="LoRaWAN sensor hardware">
  <img src="images/field/soil-probe-root-depth-800.webp" width="30%" alt="Soil probe installation">
  <img src="images/field/garden-soil-node-800.webp" width="30%" alt="Deployed soil sensor">
</p>

Field testing provides an opportunity to evaluate sensor reliability, connectivity, data quality, environmental conditions, and infrastructure performance outside a controlled laboratory setting.

## Development Roadmap

### Phase 1 — Foundation

- [x] Establish LoRaWAN network infrastructure
- [x] Deploy agricultural field sensors
- [x] Implement automated telemetry pipelines
- [x] Configure time-series data storage
- [x] Develop Grafana dashboards
- [x] Publish public-facing website

### Phase 2 — Cloud Integration

- [ ] Develop AWS cloud infrastructure
- [ ] Implement secure cloud data ingestion
- [ ] Integrate live web-based dashboards
- [ ] Expand automated alerting capabilities
- [ ] Improve infrastructure resilience and recovery

### Phase 3 — Commercial Development

- [ ] Expand founding pilot deployments
- [ ] Develop customer-specific dashboards
- [ ] Implement multi-site monitoring
- [ ] Expand water and industrial monitoring capabilities
- [ ] Explore predictive analytics and anomaly detection

## About This Repository

This repository contains the public-facing PointRange Systems website, including its HTML, CSS, JavaScript, technical illustrations, and visual assets.

Backend services, infrastructure configurations, customer data, and deployment credentials are maintained separately.

The website is hosted through GitHub Pages.

## Founder

**Chris Vancura**

Healthcare technology professional, data engineering practitioner, and founder of PointRange Systems.

PointRange brings together experience in operational leadership, enterprise systems integration, data analytics, agriculture, and connected technology to solve practical problems.

[GitHub](https://github.com/GoldenVLabs) | [LinkedIn](https://www.linkedin.com/in/christopher-vancura/)

## Connect

- Website: https://pointrangesystems.com
- Email: info@pointrangesystems.com
- Location: Klamath Basin, Oregon

---

<p align="center">
  <strong>PointRange Systems</strong><br>
  Oregon Roots. Remote Reach.<br>
  <em>A venture of Sunset Basin Farms LLC.</em>
</p>
