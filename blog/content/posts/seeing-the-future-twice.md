---
title: "Seeing the Future Twice"
date: 2026-02-02
draft: false
tags: ["ai", "technology", "personal", "openclaw", "automation", "claude"]
description: "How I built 37 Docker containers, 6 websites, and a yacht monitoring system in 24 hours using AI"
---

<a href="/posts/seeing-the-future-twice-es/" style="display:inline-block;background:linear-gradient(90deg,#f39c12,#e74c3c);color:white;padding:8px 16px;border-radius:20px;text-decoration:none;font-weight:bold;margin-bottom:20px;">🇪🇸 Leer en Español</a>

## Christmas 1991: The First Time

Back in 1991, I came home from college for Christmas. My university was one of the first with internet access, and I'd caught the bug. I combined a [386](https://en.wikipedia.org/wiki/Intel_80386) running multitasking with a [Z80](https://en.wikipedia.org/wiki/Zilog_Z80) and a dumb terminal and was sending email across the living room over IP with my own mail server. I installed network games. The living room was full of computers.

My family laughed at me.

But I could see the future.

---

## Today: The Second Time

I'm doing it again—but this time with AI. Specifically, **[OpenClaw](https://openclaw.ai)** running **Claude Opus 4.5** from [Anthropic](https://anthropic.com).

I'm producing the work of 10 people at 5x speed. That's **50 person-days of output in a single day**. The AI knows more than humanity in many domains, but sometimes it's like a 9-year-old making decisions—brilliant but occasionally naive. Combined with my 30+ years of engineering experience and understanding of what needs to happen, we're accomplishing things I didn't think would be possible for another two years.

**What I thought was the future is already here.**

---

## 🔋 The Victron Project: Why I Built It

I live aboard a 14-meter aluminum yacht, **Snow Crystal**. The electrical system is critical—48V lithium batteries, a Victron Quattro 48/5000/70 inverter/charger, and a SmartShunt battery monitor. When we're at anchor or cruising, I need to know:

- How much power is left in the batteries?
- Is the charging system working correctly?
- Will we have enough juice to make it through the night?

The problem: **Victron's app only works via Bluetooth when you're standing next to the equipment.** I wanted remote monitoring, historical data, and alerts—without paying for Victron's expensive GX hardware or being locked into their ecosystem.

### The Solution We Built

In a single session, the AI and I:

1. **Reverse-engineered the Victron Bluetooth protocol** using the [victron-ble](https://github.com/keshavdv/victron-ble) Python library
2. **Wrote a 290-line Python monitoring script** that reads from both devices every 60 seconds
3. **Built a server** at [snow.86hate.com](https://snow.86hate.com) with real-time charts (Chart.js)
4. **Set up SMS alerts** for undervoltage and low battery conditions
5. **Created a debug log streamer** so I can remotely diagnose the Pi

**Live data captured:**
- SmartShunt: 54.9V, 49A charging, 69% SoC
- Quattro: 4.9kW AC in, 1.7kW AC out, BULK charging mode, 2.8kW flowing to batteries

The Pi streams data every minute to my server. I can check battery status from anywhere in the world.

---

## 🖥️ Infrastructure: 37 Containers From Scratch

**37 Docker containers** running on a single bare-metal VPS:

### What's Running

| Service | Purpose |
|---------|---------|
| [Traefik](https://traefik.io/) | Reverse proxy, auto-SSL |
| [Mailcow](https://mailcow.email/) | Full mail server (14 containers!) |
| [Matrix Synapse](https://matrix.org/) | Encrypted chat |
| [PowerDNS](https://www.powerdns.com/) | Authoritative DNS |
| [Hugo](https://gohugo.io/) | This blog |
| [Etherpad](https://etherpad.org/) | Collaborative notes |
| Mission Control | Custom kanban board |
| Snow Crystal Dashboard | Yacht monitoring |
| Pi Log Streamer | Remote debugging |

The AI didn't just install these—it **configured firewalls, created Docker networks, debugged SSL certificate issues, set up DNS records, and connected everything together.** All through conversation.

---

## 💼 Business Automation

### Flawless Pro Clean

My girlfriend Ysolina runs a cleaning business. In one session, we:

- Built her website: **[flawlessproclean.com](https://flawlessproclean.com)**
- Set up a contact form that emails us
- Created a **Craigslist scraper** that finds cleaning job postings and sends leads to her inbox
- Built an **auto-translation system** that converts Spanish customer emails to English and replies back in Spanish
- Set up a Nextdoor account for local advertising

### Task Management

I needed to track all these projects, so we built **Mission Control**—a custom kanban board:

👉 **[publicboard.86hate.com](https://publicboard.86hate.com)** (public read-only view)

2,300+ lines of code. Drag-and-drop, priorities, categories, subtasks, progress logs, contacts management. Built from scratch in a few hours.

---

## 📊 By The Numbers

| Metric | Value |
|--------|-------|
| **AI Platform** | [OpenClaw](https://openclaw.ai) + Claude Opus 4.5 |
| **Tokens processed** | ~9 million+ |
| **Estimated cost** | ~$300 (worth every penny) |
| **Docker containers** | 37 |
| **Lines of code** | 3,000+ |
| **Websites launched** | 6 |
| **APIs integrated** | 7 |
| **Domains configured** | 6 |
| **SSL certificates** | 15+ |
| **Cron jobs** | 10+ |
| **Custom services** | 6 |
| **Time elapsed** | ~24 hours |

### Code Breakdown

- **Mission Control:** 2,300 lines (Node.js + vanilla JS)
- **Victron Monitor:** 290 lines (Python + asyncio)
- **Snow Dashboard:** 280 lines (Node.js + Chart.js)
- **Pi Log Streamer:** 140 lines (Node.js)
- **Craigslist Scraper:** 150 lines (Python)

---

## 🤖 About OpenClaw + Claude Opus 4.5

[OpenClaw](https://openclaw.ai) is an agentic AI framework that connects Claude to your computer. It can:

- Execute shell commands
- Read and write files
- Browse the web
- Send messages across platforms (Matrix, Signal, SMS)
- Run background tasks via cron
- Spawn sub-agents for parallel work

**Claude Opus 4.5** (Anthropic's latest model) is frighteningly capable. It:

- Writes production-quality code
- Debugs complex systems
- Understands networking, Docker, Linux, databases
- Catches my typos and errors in real-time
- **Thinks** through problems step by step

It's not perfect—sometimes it makes "9-year-old decisions" that need correction. But combined with human judgment and domain expertise, it's a force multiplier like nothing I've ever seen.

---

## The Reality

We've written more code in the last 24 hours than I have in my entire life.

My girlfriend has been patient, but she jokes that I have a new girlfriend.

This is completely amazing.

It's **agentic**. It *thinks*. It catches my errors in real-time—like when I mistyped a phone number and it looked it up.

**What I thought was two years away is here now.**

---

## Tools & Technologies

**AI:**
- [OpenClaw](https://openclaw.ai) (agentic framework)
- [Claude Opus 4.5](https://anthropic.com) (Anthropic)

**Infrastructure:**
- [Docker](https://www.docker.com/) & Docker Compose
- [Traefik](https://traefik.io/) (reverse proxy)
- [Let's Encrypt](https://letsencrypt.org/) (SSL)
- [Mailcow](https://mailcow.email/) (mail)
- [Matrix Synapse](https://matrix.org/) (chat)
- [PowerDNS](https://www.powerdns.com/) (DNS)
- [PostgreSQL](https://www.postgresql.org/) & [SQLite](https://www.sqlite.org/)

**Hardware:**
- Raspberry Pi 4
- Victron SmartShunt 500A/50mV
- Victron Quattro 48/5000/70-2x100

**APIs:**
- Google Places, Google Search
- Twilio (SMS)
- Brave Search
- OpenAI / Anthropic

**Languages:** Python, JavaScript/Node.js, Bash

---

Just like in 1991, I can see the future. And once again, I'm all in.

*— Adam Harriman, February 2026*  
*Aboard S/V Snow Crystal*  
*MMSI 368100060*
