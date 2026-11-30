<div align="center">

<img src="./profile/brand/banner.svg" alt="ChiefGyk3D: cybersecurity, Linux, homelab, open source" width="100%"/>

# 👋 Hey, I'm Moshe aka **ChiefGyk3D**

**Cybersecurity Engineer (CISSP) · Linux Nerd · Ham Radio Operator · Open-Source Builder · Content Creator**

I break things, fix things, automate everything, and talk about it on YouTube.

[![Mastodon](https://img.shields.io/badge/-Mastodon-202020?style=for-the-badge&logo=mastodon&logoColor=FBB03B)](https://social.chiefgyk3d.com/@chiefgyk3d)
[![Bluesky](https://img.shields.io/badge/-Bluesky-202020?style=for-the-badge&logo=bluesky&logoColor=FBB03B)](https://bsky.app/profile/chiefgyk3d.com)
[![Matrix](https://img.shields.io/badge/-Matrix-202020?style=for-the-badge&logo=matrix&logoColor=FBB03B)](https://matrix.to/#/#renegade-penguin:chiefgyk3d.com)
[![Discord](https://img.shields.io/badge/-Discord-202020?style=for-the-badge&logo=discord&logoColor=FBB03B)](https://discord.chiefgyk3d.com)
[![YouTube](https://img.shields.io/badge/-YouTube-202020?style=for-the-badge&logo=youtube&logoColor=FBB03B)](https://youtube.com/@ChiefGyk3D)
[![Twitch](https://img.shields.io/badge/-Twitch-202020?style=for-the-badge&logo=twitch&logoColor=FBB03B)](https://twitch.tv/chiefgyk3d)
[![Kick](https://img.shields.io/badge/-Kick-202020?style=for-the-badge&logo=kick&logoColor=FBB03B)](https://kick.com/chiefgyk3d)
[![TikTok](https://img.shields.io/badge/-TikTok-202020?style=for-the-badge&logo=tiktok&logoColor=FBB03B)](https://tiktok.com/@chiefgyk3d)
[![Instagram](https://img.shields.io/badge/-Instagram-202020?style=for-the-badge&logo=instagram&logoColor=FBB03B)](https://www.instagram.com/chiefgyk3d/)
[![Pixelfed](https://img.shields.io/badge/-Pixelfed-202020?style=for-the-badge&logo=pixelfed&logoColor=FBB03B)](https://pics.chiefgyk3d.com/ChiefGyk3D)

[![StreamElements](https://img.shields.io/badge/StreamElements-Tip-FBB03B?style=for-the-badge&labelColor=202020)](https://streamelements.com/chiefgyk3d/tip)
[![Patreon](https://img.shields.io/badge/Patreon-Support-FBB03B?style=for-the-badge&logo=patreon&logoColor=FBB03B&labelColor=202020)](https://patreon.com/chiefgyk3d)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FBB03B?style=for-the-badge&logo=kofi&logoColor=FBB03B&labelColor=202020)](https://ko-fi.com/A0A4E59UP)
[![Support page](https://img.shields.io/badge/Crypto%20%26%20Merch-support.chiefgyk3d.com-FBB03B?style=for-the-badge&logo=bitcoin&logoColor=FBB03B&labelColor=202020)](https://support.chiefgyk3d.com)

**🔗 All my links:** [links.chiefgyk3d.com/socials](https://links.chiefgyk3d.com/socials) · [Blog and technical journal](https://chiefgyk3d.com) · [Consulting](https://renegadepenguinllc.com)

<sub>**Related profiles:** the [Renegade Penguin organization](https://github.com/Renegade-Penguin) holds the Hammunition family (Hammunition, Hill, Devices, Bunker, GPS tether) and the source for the LLC site. Everything else lives here.</sub>

**Jump to:** [🧭 At a glance](#-at-a-glance) · [🧪 Home lab](#-my-home-lab-stack) · [📊 Stats](#-github-stats) · [⭐ Clouds Against Humanity](#-clouds-against-humanity) · [🐧 Projects](#-open-source-projects) · [🎥 Content](#-content-creation)

</div>

## <a name="-at-a-glance"></a><img src="./profile/brand/bar.svg" height="22" alt=""> At a glance

**Day job**

Cybersecurity engineer working across IAM, EDR, SOAR, ZTNA, SASE, and cloud security. CISSP, primarily self-taught through homelabbing, curiosity, and hands-on experience rather than formal education.

**Consulting**

[Renegade Penguin LLC](https://renegadepenguinllc.com) is my public business entity for cybersecurity and IT consulting, education, community, and speaking. Work is shared between this profile and [the GitHub org](https://github.com/Renegade-Penguin).

**Desktop**

Pop!_OS, Parrot OS, and Debian as daily drivers on hand-built desktops and laptops from Tuxedo Computers, System76, and MNT. Ubuntu on production servers, RHEL-family systems (Rocky, AlmaLinux, CentOS) at work.

**Radio**

Licensed amateur radio operator working with SDR, Meshtastic, LoRa, antenna builds, and a growing toolchain for turning a Linux box into an RF workstation.

**Homelab**

pfSense + Suricata at the edge, an OpenSearch/Wazuh SIEM, UniFi networking, a dual-GPU inference box, SBCs everywhere, as much repurposed hardware as practical, and a ZTNA-only [cloud extension](https://github.com/ChiefGyk3D/Clouds-Against-Humanity) built as code. [Details below.](#-my-home-lab-stack)

**Self-hosted**

My own Mastodon instance, Matrix homeserver, Pixelfed, link aggregator, and more.

**Blog**

[chiefgyk3d.com](https://chiefgyk3d.com) is my blog and technical journal. Its public source is the [no-php-no-cry](https://github.com/ChiefGyk3D/no-php-no-cry) repo, a Hugo static site moved off WordPress and live on Cloudflare Pages since 2026-11-10.

**Content**

Tutorials, security breakdowns, and livestreams for people getting into tech and security or trying to get better at them.

**Cares about**

End-to-end encryption, zero trust, owning your infrastructure, right to repair, privacy rights, threat modeling, OSINT, and telecom security (SS7, IMSI catchers, Stingrays).


If you're here for cybersecurity automation, homelab engineering, decentralized social media, ham radio, or Linux on the desktop, most of the work below is probably relevant. **Everything I build is open source.**

## <a name="-my-home-lab-stack"></a><img src="./profile/brand/bar.svg" height="22" alt=""> My Home Lab Stack

This is where I build things, break them, test security tooling, practice incident response, and develop the automation I publish. I use SBCs and repurposed hardware wherever they make sense because power use and e-waste still count.

### <a name="-network--security"></a>Network & security

- **Firewall:** Supermicro E300-8D (Intel Xeon D-1518, 32 GB DDR4 ECC, 256 GB NVMe) running **pfSense** + **Suricata** IDS/IPS + **pfBlockerNG** on VLAN-segmented networks, with dual Intel I226 2.5 GbE NICs added for WAN future-proofing
- **Switching & Wi-Fi:** UniFi managed switches and access points. Telemetry collected by **[UniFi Poller](https://unpoller.com/)** into Grafana/InfluxDB, device logs piped to **Wazuh** for EDR alerting

### <a name="-siem--soc-server"></a>SIEM / SOC server

- **Hardware:** Supermicro SuperServer 5019A-FTN4 (Intel Atom C3758, 8 cores, 64 GB DDR4 ECC)
- **Storage:** 240 GB SATA SSD (OS) · 1 TB NVMe (hot data, 0 to 30 days) · 2 TB SATA SSD (warm data, 30 to 365 days)
- **Stack:** Dockerized OpenSearch (hot/warm cluster), Wazuh EDR, Grafana, Logstash, Prometheus, InfluxDB, Syslog-ng, UniFi Poller, Portainer
- **Repos:** [siem-docker-stack](https://github.com/ChiefGyk3D/siem-docker-stack) (server side) · [pfsense-siem-stack](https://github.com/ChiefGyk3D/pfsense-siem-stack) (pfSense side)

### <a name="-ai-inference"></a>AI inference

- **FrankenLLM server** running dual GPUs: NVIDIA RTX 5060 Ti 16 GB + NVIDIA RTX 3050 8 GB for simultaneous multi-model inference ([repo](https://github.com/ChiefGyk3D/FrankenLLM))

### <a name="-compute--storage"></a>Compute & storage

- **Single-board computers:** Raspberry Pi (4 & 5), Pine64, and various other devices for power-efficient computing
- **In progress:** a Proxmox cluster, with templates and a rehearsal node so far. The planned [proxmox-templates](https://github.com/ChiefGyk3D/proxmox-templates) repo will hold the VM and LXC builds.
- **Second-hand PCs** repurposed whenever possible to reduce e-waste
- **Synology NAS** with NUT (Network UPS Tools) monitoring and notifications, soon also hosting a [Hammunition Bunker](https://github.com/Renegade-Penguin/hammunition-bunker) mirror

### <a name="-radio-sdr--time"></a>Radio, SDR & time

- **Meshtastic nodes**, LoRa experiments, and custom antenna builds
- **SDR:** ADS-B aircraft tracking, UAT weather, and RF signal analysis
- **Station tooling:** [Hammunition](https://github.com/Renegade-Penguin/Hammunition) builds the workstation, [Hammunition Hill](https://github.com/Renegade-Penguin/hammunition-hill) watches propagation from it
- **In progress:** two GPS-disciplined stratum-1 NTP appliances built from [Mother Ticker](https://github.com/ChiefGyk3D/mother-ticker), one for the main LAN and one for the malware-analysis segment

### <a name="-cloud-extension"></a>Cloud extension

- **[Clouds Against Humanity](https://github.com/ChiefGyk3D/Clouds-Against-Humanity):** DigitalOcean droplets managed with OpenTofu through Spacelift, secrets in Doppler, reachable only over Twingate ZTNA with zero public inbound ports. Next stage ships its logs back to the SIEM above.

### <a name="-self-hosted-services"></a>Self-hosted services

- My own Mastodon instance, Matrix homeserver, Pixelfed, link aggregator, support page, and more.

## <a name="-github-stats"></a><img src="./profile/brand/bar.svg" height="22" alt=""> GitHub Stats

<div align="center">
  <img height="180em" alt="ChiefGyk3D's GitHub stats" src="./profile/stats.svg"/>
  <img height="180em" alt="Most used languages" src="./profile/top-langs.svg"/>
</div>

<div align="center">
  <img alt="Contribution streak" src="./profile/streak.svg"/>
</div>

<sub>Generated once a day by <a href="./.github/workflows/readme-cards.yml">a GitHub Action</a> and committed to this repo. Nothing is fetched when you load this page, and nothing can rate limit it.</sub>

## <a name="-clouds-against-humanity"></a><img src="./profile/brand/bar.svg" height="22" alt=""> Clouds Against Humanity

**My most-starred project, and the one I most want you to read.** A small, cheap, locked-down DigitalOcean environment that exists to teach cloud security, zero trust, DevSecOps, and infrastructure as code by building it in public. Every resource is OpenTofu, every apply goes through Spacelift with a human reading the plan first, every secret lives in Doppler, and the only way in is Twingate. **No droplet has a single public inbound port open**: no VPN, no bastion, no SSH on the internet.

<div align="center">
  <a href="https://github.com/ChiefGyk3D/Clouds-Against-Humanity"><img width="540" alt="Clouds Against Humanity growth: cumulative stars and forks since the repository was created, and weekly merged pull requests and closed issues" src="https://raw.githubusercontent.com/ChiefGyk3D/Clouds-Against-Humanity/metrics/repo-growth.png"/></a>
</div>

<sub>Stars measure attention, not use. The chart is regenerated in that repo and pulled from it, with the as-of date printed in the picture; the <a href="https://github.com/ChiefGyk3D/Clouds-Against-Humanity/wiki/Repository-Growth">Repository growth</a> page has the numbers as a table.</sub>

```mermaid
flowchart LR
    me["Me + Twingate client"]:::you --> tg["Twingate<br/>per-resource access"]:::ctrl
    conn["Connectors in a DO VPC<br/>outbound only"]:::cloud --> tg
    me == "end-to-end encrypted" ==> conn
    net["The internet"]:::ext -. "nothing listening" .-x conn
    pr["PR + CI"]:::ctrl --> sl["Spacelift<br/>plan, confirm, apply"]:::ctrl --> conn
    dp["Doppler"]:::secret --> sl

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef secret fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

**The wiki is the real point.** Lessons, flowcharts, exercises, the threat model, and the things that broke the first time. Reading and exercises are free and always will be.

- 🚀 **[Start here if you are new](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/wiki/Start-Here-If-You-Are-New)**: cloud, Terraform, and zero trust from zero
- 🛡️ **[Why ZTNA, not a VPN](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/wiki/Why-ZTNA-Not-a-VPN)**: a VPN puts you *on the network* after one login and needs a box listening on the internet to do it; both keep showing up in breach reports
- 💸 **Built under a $30/month ceiling**, with a CI cost gate that fails any PR pushing the bill past what was approved

[**Repository**](https://github.com/ChiefGyk3D/Clouds-Against-Humanity) · [**Wiki**](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/wiki) · [**Give feedback**](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/wiki/Give-Feedback-and-Open-an-Issue)

## <a name="-open-source-projects"></a><img src="./profile/brand/bar.svg" height="22" alt=""> Open-Source Projects

Grouped by what they're for. Every row is a repo you can clone today, including the ones that currently contain designs rather than working code.

### <a name="featured-projects"></a>Featured projects

<p align="center">
<a href="https://github.com/ChiefGyk3D/Clouds-Against-Humanity"><img src="./profile/brand/tiles/tile-clouds-against-humanity.svg" alt="Clouds Against Humanity: A small, cheap, locked-down DigitalOcean environment that exists to teach cloud security, zero trust, DevSecOps, and infrastructure as code by building it in public." width="276"/></a>
<a href="https://github.com/Renegade-Penguin/Hammunition"><img src="./profile/brand/tiles/tile-hammunition.svg" alt="Hammunition: Turns an existing Debian-family install into a full amateur radio, SDR, and RF experimentation workstation." width="276"/></a>
<a href="https://github.com/ChiefGyk3D/Reach-Around"><img src="./profile/brand/tiles/tile-reach-around.svg" alt="Reach Around: Open-source (Apache-2.0) single pane for creator analytics: link page, media kit, unified follower numbers, self-hosted with your own API keys. (Alpha V0.1.0)" width="276"/></a>
<a href="https://github.com/ChiefGyk3D/Stream-Daemon"><img src="./profile/brand/tiles/tile-stream-daemon.svg" alt="Stream Daemon: Monitors Twitch, YouTube, and Kick and announces to Mastodon, Bluesky, Discord, and Matrix when you go live or sign off" width="276"/></a>
<a href="https://github.com/ChiefGyk3D/git-your-ship-together"><img src="./profile/brand/tiles/tile-git-your-ship-together.svg" alt="git-your-ship-together: Reusable, hardened GitHub Actions workflows for Python, Bash, OpenTofu, and Arduino CI (Latest V1.36.0)" width="276"/></a>
<a href="https://github.com/ChiefGyk3D/mother-ticker"><img src="./profile/brand/tiles/tile-mother-ticker.svg" alt="Mother Ticker: GPS-disciplined stratum-1 NTP servers on Raspberry Pi 4, built as appliances (Alpha)" width="276"/></a>
<a href="https://github.com/ChiefGyk3D/solarstorm_scout"><img src="./profile/brand/tiles/tile-solarstorm-scout.svg" alt="SolarStorm Scout: Automated NOAA space-weather bot with real-time alerts for HF propagation, aurora forecasts, D-region absorption, and solar X-ray flux. (Live)" width="276"/></a>
<a href="https://github.com/ChiefGyk3D/typo-sniper"><img src="./profile/brand/tiles/tile-typo-sniper.svg" alt="Typo Sniper: Async typosquatting and domain threat intelligence scanner using dnstwist, WHOIS, URLScan, Doppler, and AWS Secrets Manager. (Work In Progress)" width="276"/></a>
<a href="https://github.com/ChiefGyk3D/department-of-internal-arguments"><img src="./profile/brand/tiles/tile-department-of-internal-arguments.svg" alt="Department of Internal Arguments: Shared AI agent personas and the domain knowledge they load, written once and generated for Claude Code, GitHub Copilot, ChatGPT, and local models." width="276"/></a>
</p>

<sub>The full list is in the tables below, grouped by what each project is for.</sub>

### <a name="-ham-radio-rf--time"></a>Ham radio, RF & time

The **Hammunition** family turns a stock Debian-family install into an amateur radio and SDR workstation, then keeps it fed, controlled, and on time. One engine with its own console, and several small clients that only ever talk to it.

The whole family lives under the [Renegade Penguin](https://github.com/Renegade-Penguin) organization now, because one shared project board and org-wide security settings beat several repos hanging off my personal account, and because a bus factor of one is a problem I'd rather fix before somebody shows up wanting to help maintain it.

```mermaid
flowchart LR
    subgraph engine["Hammunition"]
        direction TB
        console["hammunition console<br/>full-screen TUI"] --> cli["hammunition<br/>engine + YAML catalog"]
    end
    tray["Hammunition Devices<br/>Plasma / Qt tray applet"] --> engine
    bunker["Hammunition Bunker<br/>LAN mirror on your NAS"] --> engine
    engine --> tether["GPS tether<br/>gpsd to NMEA on loopback"]
    engine --> hill["Hammunition Hill<br/>operating-position dashboard"]
```

| Project | What it does |
|---|---|
| **[Hammunition](https://github.com/Renegade-Penguin/Hammunition)** | Turns an existing Debian-family install into a full amateur radio, SDR, and RF experimentation workstation. A declarative YAML catalog of software and hardware kept strictly separate from the Python engine that installs it: idempotent, `--dry-run` accurate, with a transaction log and honest per-distro capability reporting. Targets Parrot OS, Debian, Ubuntu, Kali, and Raspberry Pi OS. Ships its own full-screen terminal front end, `hammunition console`, which shows what is installed, what is wrong, and what to do next, and runs the engine's own commands for you with every action shown before it runs. |
| **[Hammunition Hill](https://github.com/Renegade-Penguin/hammunition-hill)** | Hammunition builds the shack computer; Hill is what you put on the monitor above it, the high ground you watch the bands from. Six dashboards and twenty-eight panels that run on your own machine, on your own network, and talk to nobody you did not name. A collector polls on a fixed schedule and writes atomic JSON; the web server only ever reads bytes off disk, so no inbound request can steer an outbound fetch. Propagation, space weather, alerts, satellites, and callsign lookup. |
| **[Hammunition Devices](https://github.com/Renegade-Penguin/hammunition-tray)** | Plasma 6 system-tray applet (with a Qt tray for Xfce, LXQt, LXDE, MATE, and Cinnamon) for parking and waking the radio devices Hammunition has catalogued, so a GNSS receiver stops drawing power all day without being unplugged. Also switches GPS services, the machine's radios, and GPS time mode. Never touches sysfs, never runs as root, one polkit prompt per action. |
| **[Hammunition Bunker](https://github.com/Renegade-Penguin/hammunition-bunker)** | Keeps a verified copy of Hammunition's offline data (map regions, elevation tiles, reference files) on a NAS, fresh on a schedule, and serves it on your LAN. A field laptop then installs from the machine in the next room instead of the internet, checking every byte exactly as it would from the publisher. <sub>Early: built and tested against a fake engine, not yet run on a real NAS.</sub> |
| **[Hammunition GPS tether](https://github.com/Renegade-Penguin/hammunition-gps-tether)** | Serves your GPS receiver's position from gpsd as NMEA on loopback only, for programs that can't talk to gpsd themselves: QMapShack, the offline browser map, and GeoClue so CoMaps knows where you are. Standard library only, runs as you, never as root. |
| **[Mother Ticker](https://github.com/ChiefGyk3D/mother-ticker)** | GPS-disciplined stratum-1 NTP servers on Raspberry Pi 4, built as appliances: chrony steered by kernel PPS from a u-blox receiver, an RTC for a plausible boot time, a status TUI on the unit's own screen and over SSH, metrics export, and a host hardened like something other machines trust for time. <sub>Alpha: tested in CI against recorded gpsd and chrony output, not yet on the target hardware.</sub> |
| **[SolarStorm Scout](https://github.com/ChiefGyk3D/solarstorm_scout)** | Automated NOAA space-weather bot with real-time alerts for HF propagation, aurora forecasts, D-region absorption, and solar X-ray flux. Live on [Bluesky](https://bsky.app/profile/solarstormscout.bsky.social) and [Mastodon](https://social.chiefgyk3d.com/@solarstormscout). |
| **[Penguin Overlord](https://github.com/ChiefGyk3D/penguin-overlord)** | Multi-feed Discord bot for tech enthusiasts, ham radio operators, aviation spotters, and cybersecurity professionals: NOAA propagation data, satellite tracking, ham radio contests, grid square calculations, weather alerts, and more. |

### <a name="-security-blue-team--soc"></a>Security, blue team & SOC

| Project | What it does |
|---|---|
| **[Typo Sniper](https://github.com/ChiefGyk3D/typo-sniper)** | Async typosquatting and domain threat intelligence scanner using dnstwist, WHOIS, URLScan, Doppler, and AWS Secrets Manager. v2.3.0, AGPL-3.0 with a commercial license option. Still a work in progress. |
| **[Knight Rider](https://github.com/ChiefGyk3D/Knight-Rider)** | Read-only, allowlist-only lookups of Tor onion services and I2P eepsites for defensive darknet OSINT, with three isolation tiers: Tor Browser, container, and Whonix VM. <sub>Design phase: no fetching code yet.</sub> |
| **[Skid Finder](https://github.com/ChiefGyk3D/Skid-Finder)** | Defensive BLE monitoring for conference floors. Detects scripted Bluetooth Low Energy spam and flood tooling, the kind the skids run at DEF CON and BSides, and lets you foxhunt the source. Tuned for the ClockworkPi uConsole, runs on other Linux devices too. |
| **[SIEM Docker Stack](https://github.com/ChiefGyk3D/siem-docker-stack)** | Production-ready, fully Dockerized SIEM/SOC stack with hot/warm tiering for home labs and SMBs: OpenSearch (2-node cluster), Wazuh EDR, Grafana, Logstash, Prometheus, InfluxDB, Syslog-ng, UniFi Poller, and automated setup scripts. The server side of my lab's SIEM. |
| **[pfSense SIEM Stack](https://github.com/ChiefGyk3D/pfsense-siem-stack)** | pfSense deployment, monitoring, and security knowledge base: from basic configuration to SIEM integration, IDS/IPS optimization, and network security automation. The firewall side of the same SIEM. |
| **[JumpCloud Wazuh Bridge](https://github.com/ChiefGyk3D/jumpcloud-wazuh-bridge)** | Forwards and normalizes JumpCloud events into Wazuh pipelines for centralized visibility, correlation, and alerting. |
| **[Patch Gremlin](https://github.com/ChiefGyk3D/Patch-Gremlin)** | Automated update notifications for Debian and RHEL-family systems. Hooks into unattended-upgrades and dnf-automatic, then delivers notifications to Discord, Microsoft Teams, Slack, Matrix, ntfy, and Gotify. |
| **[NetPulse](https://github.com/ChiefGyk3D/netpulse)** | Continuous internet connection monitoring (throughput, latency, jitter) with historical tracking, so when the line degrades you have the receipts to hand your ISP. |
| **[git-your-ship-together](https://github.com/ChiefGyk3D/git-your-ship-together)** | Reusable, hardened GitHub Actions workflows for Python, Bash, OpenTofu, and Arduino CI, plus artifact, Python package, and container releases and a verify-published check. Latest release: v1.36.0. Secrets live in Doppler and are fetched over OIDC: not one Actions secret across the fleet. Written to be read if you want to see a hardened CI setup end to end. |
| **[The Great Infocon Recovery](https://github.com/ChiefGyk3D/the-great-infocon-recovery)** | Rebuilds and maintains a local time capsule of the infocon.org archive and DEF CON's media library, preserving decades of hacker history against link rot and quiet deletion. |
| **[Offline Password Generator](https://github.com/ChiefGyk3D/offline_pass_generator)** | Tiny Python script that generates URL-safe random passwords with the `secrets` module. No network, no dependencies, no excuses. |

### <a name="-ai-agents--team-workflow"></a>AI agents & team workflow

How I run Claude, Codex, and Copilot as one team across a dozen repositories, written down with the measurements instead of the vibes. Both repos say plainly what is measured and what is only specified.

| Project | What it does |
|---|---|
| **[Department of Internal Arguments](https://github.com/ChiefGyk3D/department-of-internal-arguments)** | Shared AI agent personas and the domain knowledge they load, written once and generated for Claude Code, GitHub Copilot, ChatGPT, and local models. Four process roles (implementer, reviewer, adversarial reviewer, transcriber) plus six domain packs you name per dispatch, because twelve personas change too many variables at once to ever tell which one helped. The name is the design: the best thing a second agent can do for the first one is disagree with it. Includes a pilot with real numbers, including a same-tier reviewer that approved work an external adversarial review then broke. |
| **[Scrum Around and Find Out](https://github.com/ChiefGyk3D/scrum-around-and-find-out)** | A GitHub Project defined as code (`board.yaml`, applied and kept current by an Action and the `safo` CLI), agent routing from one maintainer's measurements that recommends an agent and dispatches nothing, and a playbook plus lessons wiki on why the team is run this way and what broke. Bring your own GitHub App, no PAT. |
| **[FAFO](https://github.com/ChiefGyk3D/FAFO)** | Framework Activity & Flow Observability. Your agents fuck around. You find out. |
| **[Strategic Herding of IT Tasks](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks)** | A portable, provider-neutral harness of roles, packs, and habits for people new to working with AI assistants. |
| **[Fit, Measure, Leak](https://github.com/ChiefGyk3D/fml-local-models)** | Code-scored fit, context, capability, and security tests for local LLMs on consumer GPUs. |

### <a name="-linux-desktop-hardware--infrastructure"></a>Linux desktop, hardware & infrastructure

Fixes and infrastructure for the systems I actually run, so the next person doesn't have to rediscover them.

| Project | What it does |
|---|---|
| **[Quectel USB Net](https://github.com/ChiefGyk3D/quectel-usbnet)** | Switches a Quectel modem between MBIM and QMI. Fixes the EM160R-GL that shows up in `lsusb`, binds `cdc_mbim`, and still gets `No modems were found` from `mmcli` because ModemManager 1.24 never finishes setting up the MBIM port. Prints the rollback command before it changes anything, and has a `--dry-run`. |
| **[FrankenLLM](https://github.com/ChiefGyk3D/FrankenLLM)** | Local AI inference platform combining multiple open-source LLMs behind a unified interface, designed for running several GPUs and models at once. Self-hosted and privacy-focused. Runs my dual-GPU inference box. |
| **[proxmox-templates](https://github.com/ChiefGyk3D/proxmox-templates)** | Proxmox VM and LXC templates built from pinned base images, with CI runners first. <sub>Planned.</sub> |
| **[speedtest-droplet](https://github.com/ChiefGyk3D/speedtest-droplet)** | Throwaway Ubuntu 24.04 DigitalOcean droplet running iperf3 servers to test a home link and firewall at 1 to 2.5 Gbit/s. |
| **[NVIDIA Display Layout](https://github.com/ChiefGyk3D/nvidia-display-layout)** | Deterministic, NVIDIA-native display layout management for X11. Stops multi-monitor arrangements from rearranging themselves every reboot. |
| **[Browser Cleanup Tools](https://github.com/ChiefGyk3D/browser_cleanup_tools)** | Bash scripts that clean cache, sessions, and cruft from Linux browsers and mail clients across native, Flatpak, and Snap installs. v2 adds Betterfox-derived privacy and performance profiles, Chromium policy hardening, GPU-tuned compositor settings, and a profile manager with GPG-encrypted backups. |
| **[NAS Mount Manager](https://github.com/ChiefGyk3D/NAS_Mount_Manager)** | On-demand mounting and unmounting of SMB/CIFS and NFS shares, ideal for laptops that roam. Guided setup wizard, share discovery, status with disk usage, and saved configs. |
| **[dell-battery-balance](https://github.com/ChiefGyk3D/dell-battery-balance)** | Wear tracking and charge-ceiling balancing for the two battery packs (primary + slice) in a Dell Latitude 5430 Rugged, driven by the stock kernel's Dell WMI interfaces. |
| **[Pangolin Keyboard Fix](https://github.com/ChiefGyk3D/system76-pangolin-keyboard-fix)** | Installs System76's drivers and tools on non-Pop!_OS Debian-based distros for the Pangolin laptop: keyboard backlight control, hotkeys, power profiles, and a fix for the keyboard dying after suspend. |
| **[Pipewire Sink](https://github.com/ChiefGyk3D/pipewire_sink)** | Lightweight PipeWire audio sink switcher. Manage and switch between output devices without digging through a settings panel. |
| **[Split Tunnel Switch](https://github.com/ChiefGyk3D/split_tunnel_switch)** | Routes specific applications through different network interfaces or VPN connections. |
| **[Kdenlive Tweaks](https://github.com/ChiefGyk3D/kdenlive-tweaks)** | Setup scripts and configuration for Kdenlive on Linux with GPU acceleration and speech-to-text, tuned for an actual video production workflow rather than a default install. |
| **[TUXEDO Pop!_OS Setup](https://github.com/ChiefGyk3D/tuxedo-popos-setup)** | Configurable, idempotent Pop!_OS workstation setup and hardware fixes for the TUXEDO Stellaris Slim 16 AMD. |
| **[Uplink Flip](https://github.com/ChiefGyk3D/uplink-flip)** | One command to make a cellular modem the primary route on Linux with NetworkManager, and flip back. |
| **[Homelab Backup Tools](https://github.com/ChiefGyk3D/homelab-backup-tools)** | Backup tools and scripts for a UniFi Pi, pfSense, NAS and S3 copies, freshness metrics, and restore notes. |

### <a name="-gaming-on-linux"></a>Gaming on Linux

| Project | What it does |
|---|---|
| **[Modded OpenMW Build](https://github.com/ChiefGyk3D/morrowind-cg3d)** | Reproducible setup for a modded OpenMW 0.50 Morrowind install on Linux, built on a Tamriel Rebuilt vanilla-plus baseline with a documented, layered mod install order rather than a folder of mystery files. |
| **[Modded Fallout 4 Build](https://github.com/ChiefGyk3D/fallout4-cg3d)** | The same philosophy applied to Fallout 4 on Steam + Proton: fix the bugs, modernize visuals and QoL for the hardware, add faithful content later, never change what the game is. Scripts deploy the whole load order. <sub>Testing: research complete, first real playthrough pending.</sub> |
| **[Update Proton-GE](https://github.com/ChiefGyk3D/update-proton-ge)** | One script to fetch the latest Proton-GE release, verify its SHA512, and install it into Flatpak or native Steam. Skips the download when you're already current. |

### <a name="-content-streaming--fediverse-automation"></a>Content, streaming & fediverse automation

| Project | What it does |
|---|---|
| **[Reach Around](https://github.com/ChiefGyk3D/Reach-Around)** | Open-source (Apache-2.0) single pane for creator analytics: link page, media kit, unified follower numbers, self-hosted with your own API keys. <sub>Alpha v0.1.0: the first release builds only the link page; the media kit is planned.</sub> |
| **[Hypeman](https://github.com/ChiefGyk3D/hypeman)** | The shared core behind the daemon family. A hype man's whole job is announcing you loudly to a crowd; this library does exactly that for Bluesky, Mastodon, Discord, and Matrix, so the daemons below don't each reinvent posting. |
| **[Stream Daemon](https://github.com/ChiefGyk3D/Stream-Daemon)** | Monitors Twitch, YouTube, and Kick and announces to Mastodon, Bluesky, Discord, and Matrix when you go live or sign off, with optional AI-written messages via Gemini or a local Ollama. |
| **[Boon Tube Daemon](https://github.com/ChiefGyk3D/Boon-Tube-Daemon)** | Watches YouTube channels for new uploads (videos and Shorts, not livestreams) and posts a per-platform announcement to Discord, Matrix, Bluesky, and Mastodon, with configurable tone. |
| **[LLMFAO](https://github.com/ChiefGyk3D/LLMFAO)** | AI-powered multi-platform interaction engine for livestreams and communities, with Twitch first and Ollama as the default. <sub>Design phase: nothing runs yet.</sub> |
| **[Star Daemon](https://github.com/ChiefGyk3D/Star-Daemon)** | Posts the repositories you star to Mastodon, Bluesky, Discord, Matrix, and Threads as rich cards, so your followers see what you're reading. |
| **[Mastodon Tweaks](https://github.com/ChiefGyk3D/Mastodon_Tweaks)** | Custom server stylesheets for Mastodon, rebased on Mastodon Bird UI v4.0.0. Posting and appearance variants maintained for my own instance. |
| **[no-php-no-cry](https://github.com/ChiefGyk3D/no-php-no-cry)** | The Hugo static site and work journal behind [chiefgyk3d.com](https://chiefgyk3d.com), moved off WordPress and published as a worked example. Live on Cloudflare Pages since 2026-11-10. |
| **[support-me](https://github.com/ChiefGyk3D/support-me)** | The responsive donation page behind [support.chiefgyk3d.com](https://support.chiefgyk3d.com): crypto tips with one-click copy, merch, Patreon, StreamElements, and every social link in one place. |
| **[Email Signature](https://github.com/ChiefGyk3D/email_signature)** | Responsive HTML email signature template with desktop and mobile versions and icons for eleven social platforms. |
| **[Renegade Penguin LLC](https://renegadepenguinllc.com)** | Site for the public LLC: cybersecurity and IT consulting, education, community, and speaking. Its source is in the [renegade-penguin-site repo](https://github.com/Renegade-Penguin/renegade-penguin-site) under [the GitHub org](https://github.com/Renegade-Penguin), where work is shared with this personal profile. |

### <a name="-education--study-guides"></a>Education & study guides

| Project | What it does |
|---|---|
| **[ProjectPlus Without The Bullshit](https://github.com/ChiefGyk3D/ProjectPlus-Without-The-Bullshit)** | CompTIA Project+ PK0-005 study guide covering every exam objective, the terms, and the traps, cross-checked against the All-in-One Exam Guide, with a site, an Anki deck, and a PDF. No filler. |

### <a name="-finance--planning"></a>Finance & planning

| Project | What it does |
|---|---|
| **[Budgeting Tools](https://github.com/ChiefGyk3D/budgeting_tools)** | `finplan`: one command covering budgets, expense tracking, pay calendars, savings goals, debt payoff, mortgages, refinancing, investments, retirement, and net worth, all sharing a single financial engine and the same input validation. |
| **[AInvestment Planner](https://github.com/ChiefGyk3D/AInvestment_planner)** | Fee-aware allocation planner for *small* stock and crypto accounts, where order minimums and spreads matter more than any optimizer. Produces target weights and the exact orders per venue, drops orders too small to be worth their fee, and tells you what the whole thing cost. Never touches your brokerage. Not financial advice. |
| **[Investment Tools](https://github.com/ChiefGyk3D/investment_tools)** | The original grab bag of Python calculators: auto loans, budget planning, compound interest, debt payoff, and more, with charts and Excel output. |
| **[Long Weekend Planner](https://github.com/ChiefGyk3D/Long_Weekend_Planner)** | Finds the long weekends hiding in your calendar and plans a year of PTO around them. Give it the holidays your employer actually observes and your PTO allowance, and it works out which ones are one day away from a four-day break. |

### <a name="-monero---just-for-fun"></a>Monero & just for fun

| Project | What it does |
|---|---|
| **[PiNodeXMR Grafana Dashboard](https://github.com/ChiefGyk3D/PiNodeXMR_Grafana_Dashboard)** | Monero node monitoring for Grafana with a custom monerod exporter: sync status, network hashrate, mempool, peers, and system health for PiNodeXMR devices via Prometheus. |
| **[Yo Mama as a Service](https://github.com/ChiefGyk3D/yomama-as-a-service)** | A humorous API delivering classic "Yo Mama" jokes on demand. Built for fun and for learning API development, and it still gets the full hardened CI treatment. |

## <a name="-content-creation"></a><img src="./profile/brand/bar.svg" height="22" alt=""> Content Creation

**📹 Videos:** [YouTube](https://youtube.com/@ChiefGyk3D) • [TikTok](https://tiktok.com/@chiefgyk3d)
**🔴 Livestreaming:** [YouTube](https://youtube.com/@ChiefGyk3D) • [Twitch](https://twitch.tv/chiefgyk3d) • [Kick](https://kick.com/chiefgyk3d) • [TikTok](https://tiktok.com/@chiefgyk3d)
**📝 Blog and technical journal:** [chiefgyk3d.com](https://chiefgyk3d.com)

I make practical videos and livestreams about:

- **Linux** as a daily driver and production environment
- **Cybersecurity investigations** and real-world threat and news breakdowns
- **Radio & Meshtastic** communications and mesh networking
- **Endpoint security** and enterprise tooling
- **Home labs & networking** architecture and implementation
- **Device reviews**, privacy tools, and open-source infrastructure

## <a name="-happy-hacking"></a><img src="./profile/brand/bar.svg" height="22" alt=""> Happy Hacking

Fork anything, send PRs, open issues, or say hi.

<div align="center">
<sub>🔐 Security | 🐧 Linux | 📡 Radio | 🏗️ Homelab | 🎥 Content</sub>
</div>
