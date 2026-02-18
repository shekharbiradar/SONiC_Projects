# Getting Started with SONiC OS

## Introduction

SONiC (Software for Open Networking in the Cloud) is an open-source, Linux-based network operating system designed for modern data center switches. Originally developed by Microsoft and the Open Compute Project, SONiC is now governed by the Linux Foundation and widely adopted by cloud providers and enterprises.

SONiC emphasizes modularity, scalability, and hardware abstraction, enabling the same network OS to run across switches from multiple vendors.

Official repository:
https://github.com/sonic-net/SONiC

---

## Key Characteristics of SONiC

- Open-source and community-driven
- Based on Debian Linux
- Containerized architecture using Docker
- Vendor-neutral hardware support
- Standard routing and switching protocols
- Extensible via APIs and custom containers

---

## High-Level SONiC Architecture


flowchart LR
    CLI[CLI / Management Tools]
    CFG[Config DB]
    APPL[Application DB]
    STATE[State DB]

    CLI --> CFG
    CFG --> APPL
    APPL --> STATE

    subgraph Containers
        SWSS[SWSS]
        BGP[BGP]
        LLDP[LLDP]
        SNMP[SNMP]
    end

    APPL --> SWSS
    APPL --> BGP
    APPL --> LLDP
    APPL --> SNMP
   

---

## Step 1: Explore Official Documentation

Before installation, familiarize yourself with SONiC’s architecture, supported hardware, and workflows.

SONiC GitHub and documentation:
https://github.com/sonic-net/SONiC

SONiC Wiki:
https://github.com/sonic-net/SONiC/wiki

Quick Start Guide:
https://github.com/sonic-net/SONiC/wiki/Quick-Start

---

## Step 2: Obtain a SONiC Image

You can either:
- Download a pre-built SONiC image for supported hardware
- Build a custom image from source

Build repository:
https://github.com/sonic-net/sonic-buildimage

---

## Step 3: Installing SONiC Using ONIE

Most SONiC installations use ONIE (Open Network Install Environment).

mermaid:
flowchart TD
    Boot[Boot Device]
    ONIE[Enter ONIE Mode]
    Fetch[Fetch SONiC Image]
    Install[Install SONiC]
    Reboot[Reboot Device]
    SONiC[SONiC CLI Available]

    Boot --> ONIE
    ONIE --> Fetch
    Fetch --> Install
    Install --> Reboot
    Reboot --> SONiC

Typical installation command:
onie-nos-install http://<server>/sonic.bin

---

## Step 4: Accessing SONiC CLI

After installation, access the system via console or SSH.

Common commands:
show system status
show interfaces status
show ip route
show bgp summary

SONiC provides both operational commands and full Linux shell access.

---

## Step 5: Configuration Model in SONiC

SONiC uses a database-driven configuration model backed by Redis.

mermaid:
flowchart LR
    User[User / Automation]
    CLI[CLI]
    ConfigDB[Config DB]
    Orch[Orch Agents]
    ASIC[ASIC / Hardware]

    User --> CLI
    CLI --> ConfigDB
    ConfigDB --> Orch
    Orch --> ASIC

Key databases:
- Config DB – Persistent configuration
- Application DB – Intended state
- State DB – Observed state
- Counters DB – Telemetry

---

## Learning and Training Resources

SONiC GitHub:
https://github.com/sonic-net/SONiC

SONiC Wiki:
https://github.com/sonic-net/SONiC/wiki

NVIDIA SONiC Essentials Course:
https://academy.nvidia.com/course/sonic-essentials-by-nvidia/

SONiC Book (community-maintained):
https://github.com/r12f/sonic-book/

---

## Recommended Learning Path

mermaid:
flowchart LR
    Basics[Linux & Networking Basics]
    VM[Run SONiC in VM]
    CLI[Learn SONiC CLI]
    DB[Understand Config DB]
    Dev[Develop or Extend SONiC]
    Prod[Production Deployment]

    Basics --> VM
    VM --> CLI
    CLI --> DB
    DB --> Dev
    Dev --> Prod

---

## Tips for Beginners

- Start with a virtual SONiC environment before deploying on hardware
- Learn Redis and Docker fundamentals
- Understand the separation between configuration and operational state
- Use community mailing lists and GitHub issues for support

---

## Summary

SONiC provides a powerful, flexible foundation for open networking in modern data centers. By following a structured approach—understanding the architecture, installing via ONIE, learning the CLI and configuration model—you can quickly become productive with SONiC.
