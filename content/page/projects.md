+++
title = "Projects"
date = 2026-04-01
description = "Selected software engineering, AI, database, and open-source projects by Aazan Noor Khuwaja."
showDate = false
showAuthor = false
showReadingTime = false
showWordCount = false
showTableOfContents = false
+++

I learn best by building systems that have constraints, failure modes, and a real reason to exist. These are the projects that best represent how I currently think about software.

## Pharma-Khaato

**Offline pharmacy checkout for Windows and Ubuntu** · Python · PySide6 · SQLite

Pharma-Khaato replaces paper inventory and customer-credit records with a desktop checkout that runs without an internet connection. It handles sales and receipts, tracks medicine stock by batch and expiry date, and keeps running customer balances.

**Where it is now:** version 2.5.1 ships as a Windows installer and an Ubuntu `.deb` package. More than 300 automated tests run in CI on both Windows and Ubuntu, and the release pipeline builds both installers. The project also includes a practice-shop mode for training, backups with recovery, and upgrade guides. Validation in a working pharmacy is still pending.

**What makes it interesting:** checkout runs inside database transactions to protect data integrity, and batch handling supports FEFO (First-Expiry-First-Out) stock decisions.

**My role:** lead developer and primary contributor, including database schema design and application architecture.

[View Pharma-Khaato on GitHub](https://github.com/aazannoorkhuwaja/Pharma-Khaato) · [Release v2.5.1](https://github.com/aazannoorkhuwaja/Pharma-Khaato/releases/tag/v2.5.1) · [System flow diagram](/img/projects/pharma-khaato/pharma_khaato_system_flows.svg)

---

## Network Intrusion Detection System

**AI/ML classification project** · Python · scikit-learn · Pandas · Jupyter

A network-traffic classification project comparing rule-based and machine-learning approaches for identifying normal versus attack connections. The work explores a simple reflex-agent baseline, supervised models, clustering, and evolutionary feature selection.

**Measured result:** the strongest evaluated classifier, KNN with `k=1`, achieved **95.58% test accuracy** and an **F1 score of 0.9563** on the project dataset.

**My contribution:** exploratory data analysis, the simple-reflex-agent baseline, and supervised machine-learning experiments.

[View Network Intrusion Detection on GitHub](https://github.com/aazannoorkhuwaja/Network-Intrusion-Detection)

---

## FlashYT

**Cross-platform browser tooling** · Python · Native Messaging · yt-dlp · ffmpeg

FlashYT adds a download action directly to supported browser interfaces and connects that UI to a local Python host. Instead of sending video data through a third-party cloud service, the workflow runs on the user's own machine.

The project grew beyond a classroom-style prototype into a product-shaped open-source tool with browser integration, host communication, installation flows, release packaging, troubleshooting, and support across desktop platforms, with Android work included in the repository.

The most valuable part of this project was learning how much engineering sits between "the feature works on my machine" and "another person can actually install and use it."

[View FlashYT on GitHub](https://github.com/aazannoorkhuwaja/FlashYT)

---

## FYP Management System

**Software design & Java desktop application** · Java · Swing · MVC

A role-based Final Year Project management platform for students, supervisors, and administrators. It covers proposal submission, supervision workflows, peer review, inactivity monitoring, and role-specific dashboards.

The implementation uses an MVC structure, object-oriented inheritance, centralized data management, and SHA-256 password hashing. The project was developed collaboratively for the Software Design & Analysis course.

[View FYP Management System on GitHub](https://github.com/aazannoorkhuwaja/FYP-Management-System-SDA-Project)

---

## Software Load Balancer with Health Checks

**Team networking project** · Python asyncio · Docker · Nginx · HAProxy

A three-person Computer Networks project: a Python reverse proxy that spreads requests across three backends with round-robin, least-connections, or IP-hash scheduling. It health-checks each backend, takes a failed one out of rotation, and brings it back when it recovers. The network runs across Linux namespaces and two routers.

**My contribution:** the three Dockerized Nginx backends with configurable response delays, the HAProxy reference setup, and the benchmark and failure-testing tools that compared our proxy with HAProxy. I also added upstream timeouts and stricter HTTP response checks to the proxy.

**Measured result:** in 90 routed Docker trials with a backend stopped and restarted under continuous traffic, every run passed the routing and recovery checks. On a single machine, our proxy marked a failed backend down in 2.49 s on average, against 2.37 s for HAProxy.

[Read the story](/load-balancer-failover/) · [View the repository](https://github.com/RED-Mushaf-Ali-Mir/Software-Load-Balancer-With-Health-Checks)

---

## Lost Signal: Escape Pluto

**Game-jam Android adventure** · Godot 4 · GDScript · Android

Our team's entry for Coder's Cup '26 under the theme LOST. Three astronauts, one per level, search a tiny top-down Pluto for their ship's scattered parts, using a scanner and a mini-map while avoiding meteors, electrical hazards, and fractured ice. Everything on screen is drawn in code, and the sound effects are synthesized.

**My contribution:** the Godot project and Android release in our repository, including the three-flight campaign and a headless test that plays through every flight with A* pathfinding.

[Read the story](/lost-signal/) · [Download the Android APK](https://github.com/aazannoorkhuwaja/lost-signal-escape-pluto/releases/download/pluto-campaign/LostSignal.apk) · [View the repository](https://github.com/aazannoorkhuwaja/lost-signal-escape-pluto)

---

## Earlier & Learning Projects

### Stock Market Simulator

A C++ command-line simulator for buying and selling virtual stocks, tracking a portfolio, and simulating price movement. It represents an earlier stage of my OOP and application-logic learning.

[View repository](https://github.com/aazannoorkhuwaja/Stock-Market-Simulator)

### C++ Concept-Based Learning

A learning repository built around curated problems and personally solved exercises. The goal is not just collecting code, but documenting progression through core programming and problem-solving concepts.

[View repository](https://github.com/aazannoorkhuwaja/C-plus-plus-CBL-Project)

### Coursework Repositories

I also maintain repositories for **Data Structures**, **Operating Systems**, **Artificial Intelligence**, **Databases**, and other coursework. They are useful as a record of learning, but I intentionally keep the projects above as the primary portfolio work.

[Explore all repositories on GitHub](https://github.com/aazannoorkhuwaja?tab=repositories)

---

## What I want to build next

I’m especially interested in projects where software architecture, data, automation, or AI have to work together under real constraints. I want each new project to go further than the last one in reliability, usability, testing, and technical depth.
