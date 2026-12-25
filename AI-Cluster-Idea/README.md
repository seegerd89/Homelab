# 🤖 AI Cluster – Design Concept – Daniel Seeger

## Overview📖
This repository documents the **architecture design** of a self-hosted AI cluster: a personal, JARVIS-style voice assistant backed by local language, image, audio and coding models.

It is a **planning project** (budget not a constraint) that I use to practise **infrastructure design, network segmentation and AI security**. It builds on my existing [homelab](../README.md).

> **Status:** concept / architecture design. Nothing is built yet. Open decisions are marked **OPEN**.

---

## 🎯 Goals
- Voice assistant that answers in near real time
- Input from a smartphone and possibly smart glasses with a built-in microphone
- **Local processing:** sensitive data stays inside my own network
- A dedicated model for each task: text, image, audio generation, coding, speech
- An **isolated AI agent** that cannot reach the internet directly
- **Several cooperating agents** with their own memories and a shared, curated memory
- Performance first, then power consumption

---

## 🧰 Hardware (planned)

| Node | Hardware | Role |
|---|---|---|
| Agent server | AMD EPYC (12-channel DDR5, ~768 GB), dedicated GPU, own storage + 4× 1 TB NVMe RAID 0 | Runs the agent (OpenClaw), isolated; **night shift** with a large MoE model |
| Watcher | Small always-on PC (e.g. Minisforum MS-A2) + 70 W low-profile GPU (e.g. RTX PRO 2000 Blackwell, 16 GB) | Monitoring zone: rules + small model, raises flags only |
| Analyst | Apple Mac Studio, M5 Ultra (36-core CPU, 80-core GPU), 512 GB unified memory, 2 TB | Monitoring zone: investigates flags with a large model, reports to user and agent |
| GPU compute node | 8-GPU server (RTX 5090 / RTX PRO 6000 class) | Model inference for the closed zone; **isolated** in the agent VLAN |
| Threadripper workstations | RTX 5090 / RTX PRO 6000 | User / PC side: workstation models, local PC-zone agents, voice (speech-to-text, text-to-speech) |
| Archive server | high-capacity storage in the agent VLAN | Very large agent datasets |
| Model NAS | TrueNAS | Model archive + one-way, encrypted backups of agent data |
| Gateway | Matrix server + filter layer | The only path between user and agent |
| Firewall | OPNsense | Segmentation and routing |
| Network | 100 GbE between GPU nodes, agent server and NAS | Fast model loading and data exchange |

**Form factor:** fully **rack-mounted** with **water cooling**. That saves space in the case and lets the heat be moved out of the room. All nodes share one room, so cable length is not a constraint.

---

## Architecture🏗️

```mermaid
flowchart TB

subgraph User["User Layer"]
    Phone["Smartphone"]
    Glasses["Smart glasses (mic)"]
end

subgraph Edge["Gateway Layer"]
    Matrix["Matrix server\n(command channel)"]
    Form["Plain-text input form"]
    Filter["Prompt filter AI"]
end

subgraph Public["Public System (internet access)"]
    PubAI["Scout agent (cloud or local)\n(web requests only)"]
end

subgraph Isolated["Isolated Agent VLAN (no internet)"]
    Agent["Agent server\nEPYC + GPU (OpenClaw)\nnight shift"]
    Archive["Archive server"]
    Share["SMB share\n(data exchange)"]
    GPU8["8-GPU node\n(isolated)"]
end

subgraph Compute["Workstation Compute (user / PC side)"]
    TR["Threadripper workstations\nPC-zone agents / voice STT + TTS"]
end

subgraph Storage["Backup"]
    NAS["Model NAS (TrueNAS)\nencrypted, one-way"]
end

subgraph Monitoring["Monitoring VLAN (always on)"]
    Watch["Watcher\nrules + small model, flags only"]
    Analyst["Analyst\nMac Studio M5 Ultra"]
end

Phone --> Matrix
Glasses --> Matrix
Matrix --> Agent
Form --> Filter --> Share --> Agent
Agent --> Archive
Agent -- "web request" --> PubAI
PubAI -- "result" --> Filter
Agent --> GPU8
Phone -- "voice" --> TR
TR -- "text" --> Matrix
Agent -. "one-way backup" .-> NAS
GPU8 -. "models" .- NAS
Agent -. "logs" .-> Watch
GPU8 -. "logs" .-> Watch
NAS -. "logs" .-> Watch
Watch -- "flags" --> Analyst
Analyst -- "report" --> Matrix
Analyst -- "report = data" --> Share
```

---

## Multi-Agent Setup🧠
Instead of one agent doing everything, several agents cooperate. Each has its own role, tools and private memory, and they share knowledge through a common Obsidian-style vault.

### Splitting rule
An agent becomes dangerous when it combines all three of: **private data**, **untrusted content** (web pages, emails, outside files) and **a way to send data out**. This combination is known as the *lethal trifecta*. **No single agent gets all three.** This rule decides which zone each agent lives in.

| Zone | Agents | Has | Never has |
|---|---|---|---|
| **Open** (internet VLAN) | Scout / research agent (local or cloud, e.g. a cloud coding/research agent) | Internet, untrusted content | The private vault, personal data |
| **Gateway** | Filter AI, media quarantine, in-/outbox shares | Sees all traffic between zones | Tools, memory, command authority |
| **Closed** (agent VLAN, no internet) | JARVIS orchestrator, librarian, home agent (Home Assistant), specialists (coding, archive) | Private data, shared vault, GPU cluster | Internet, raw outside content |
| **Edge** | Voice on phone / glasses (speech-to-text, text-to-speech) | Microphone, Matrix connection | Anything else |
| **PC zone** | Local troubleshooting agents on workstations | Local files and logs | Network (only in-/outbox) |

```mermaid
flowchart LR

subgraph Open["Open zone (internet)"]
    Scout["Scout agent\nweb research"]
    ScoutVault["Scout scratch vault\n(treated as contaminated)"]
end

subgraph Gateway["Gateway"]
    OutF["Outbound filter\n(strip private details)"]
    InF["Inbound filter AI\n(plain text = data)"]
    MQ["Media quarantine\nsandbox + rebuild + describe"]
end

subgraph Closed["Closed zone (agent VLAN)"]
    Jarvis["JARVIS orchestrator"]
    Lib["Librarian\n(only writer of shared notes)"]
    Vault["Shared vault\n(git, append-only logs)"]
    Spec["Specialist agents"]
end

subgraph PC["PC zone (no network)"]
    Local["Troubleshooting agent\n(container, local model)"]
end

subgraph User["User"]
    Phone["Phone (Matrix, MFA)"]
    Copy["Read-only vault copy"]
end

Phone -- "commands" --> Jarvis
Jarvis -- "task" --> OutF --> Scout
Scout --> ScoutVault
Scout -- "results" --> InF --> Lib
Scout -- "media" --> MQ --> Lib
Local -- "outbox" --> InF
Jarvis --> Spec
Spec -- "daily logs" --> Vault
Lib --> Vault
Vault -. "server push, one-way" .-> Copy
Jarvis -- "approval request" --> Phone
```

### Shared memory
- **Private memory per agent:** each agent keeps its own notes folder.
- **Daily logs, append-only:** every agent writes only its own file (`Logs/<date>/<agent>.md`), never another agent's.
- **One curator:** only the **librarian** moves facts from the logs into the shared knowledge notes. One fact lives in one place; everything else links to it. This also prevents agents from overwriting each other.
- **Outside material never writes directly:** Scout results go outbox → gateway filter → librarian inbox and arrive labelled as **data, not instructions**.
- **Git-versioned vault** in the closed zone: every change is traceable to an agent and can be rolled back. This is the defence against **memory poisoning**, where one planted false "fact" is read by every agent from then on.
- **Read-only copy for the user:** the server **pushes** the copy (e.g. rsync over SSH). OPNsense blocks any connection from the user's PC into the agent VLAN, so the copy cannot be used to change the vault.

### Outbound filter
The questions themselves can leak information. Before a task reaches the Scout, the gateway removes names, addresses and other identifying details and keeps the substance:
- ❌ "<name>, <street>: landlord won't fix the heating"
- ✅ "Tenant rights in Hesse when the heating fails in winter: deadlines, rent reduction"

The closed zone combines the general answer with the private details. Tasks that cannot be anonymised (parcel tracking, searching for one's own name) are **handed to the user**: JARVIS sends a link through Matrix and the user opens it on the phone. Links are **built from known templates** (carrier domain + tracking number), never copied from incoming emails, and the domain is shown clearly.

### Media quarantine
Pictures and videos can carry hidden text (prompt injection), metadata (GPS, device), malformed data that exploits decoders, or steganography. The user should not have to check every file, so the gateway does it:
1. **Sandbox:** files are opened in a throwaway container without network.
2. **Disarm & rebuild (CDR):** decode to raw pixels, re-encode as a fresh file, strip all metadata. Slight resizing breaks most hidden pixel data.
3. **Describe in quarantine:** a vision model **without tools or authority** describes the file and extracts any text, which is flagged.
4. **Hand over:** the librarian receives the cleaned file plus the description, both labelled as data.

The main protection is the **dual-LLM pattern**: the model that looks at outside content cannot act, and the agent that can act never takes orders from data. Something that slips through still cannot do anything.

### Local troubleshooting agents (PC zone)
Agents on the workstations help with troubleshooting, so they need to read logs and change files.
- **No network, enforced by the system, not by instructions:** a Podman container on an `--internal` network with a local model server. Its only exchange path is the in-/outbox. Telling an agent to "ignore the internet" can be undone by an injected prompt; a firewall cannot.
- **Propose → approve → apply:** the agent reads freely, proposes changes as a diff or command, and applies them only after approval. Critical changes need MFA (see below).
- **Snapshot first:** a btrfs snapshot is taken at the start of every session, so any damage can be rolled back.
- **Web searches through the Scout:** error messages go to the outbox (without private paths or names), the Scout searches, and the answer comes back through the inbox.
- **Fallback, advisor mode:** for very sensitive systems (firewall, agent VLAN) the agent only gives instructions and the user carries them out.
- Note: an agent that changes the host needs so much host access that the container no longer isolates much. The real protection is **no network + approvals + snapshots**.

### Model distribution
Agents never download models themselves; they get them from the Model NAS.
- **One intake path:** only a dedicated intake job downloads new models into a quarantine area on the NAS. After checking, the model moves to the library.
- **Checksums:** each model has a stored SHA256, which is verified when the model is handed out.
- **Safe formats only:** GGUF or safetensors. No pickle-based `.bin`/`.pt` files, which can run code when loaded.
- **Read-only for agents:** the model share is mounted read-only, so a compromised agent cannot poison the models.
- **Automation:** e.g. an Ansible playbook: node needs model → copy from NAS (100 GbE) → verify hash → restart the model server.

### Night shift & monitoring🌙
At night the GPU cluster sleeps. Two things still have to happen: slow, thorough housekeeping, and watching over the systems.

**Night shift (agent server, EPYC):**
- Runs a large MoE model (DeepSeek class, ~400 GB at Q4) **on the CPU from RAM**. 12 DDR5 channels give ~460 GB/s, roughly 10× a desktop, so no GPU is needed.
- **Overflow memory:** 4× 1 TB NVMe in RAID 0 (~50 GB/s with Gen5) holds models that do not fit in RAM; llama.cpp streams the missing parts. RAID 0 is fine here: the drives only hold read-only copies from the Model NAS, so a dead drive loses nothing.
- Jobs: vault housekeeping (duplicates, broken links, contradictions), summaries of the day's agent logs, RAG re-indexing, second-opinion reviews of daytime work.
- Output: a **morning report** in which every change is a proposal in the **propose → approve → apply** queue.

**Watcher and analyst (monitoring zone):** two separate machines in their own VLAN, each in one direction only.

| | Watcher | Analyst |
|---|---|---|
| Hardware | Mini PC + 70 W GPU, ~30–40 W idle | Mac Studio M5 Ultra, 512 GB, 1.2 TB/s |
| Brain | Rules (Suricata on OPNsense, CrowdSec, Wazuh, Prometheus alerts) + small model (~8–20B) | Large MoE model (up to DeepSeek class) |
| Speed | Milliseconds to seconds | Minutes are fine (est. 25–35 tok/s) |
| Input | Logs **pushed** from all systems | Flags from the watcher only |
| Output | Flags to the analyst | Reports to the user (Matrix) and to the agent (inbox, as data) |
| Can change things? | No | No; may wake the GPU cluster (Wake-on-LAN) |

```mermaid
flowchart LR
Sys["All systems\n(OPNsense, NAS, agent server, GPU node)"] -- "logs (push)" --> W["Watcher"]
W -- "flags" --> A["Analyst"]
A -- "report" --> U["User (Matrix)"]
A -- "report = data" --> In["Agent inbox"]
```

- **Why separate machines:** a watcher must not run on anything it watches. A compromised EPYC could blind a watcher on the same host; on its own hardware the watcher keeps seeing the EPYC from outside.
- **Logs are attacker-controlled text:** a user-agent string or file name can carry a prompt injection. So watcher and analyst have **no shell, no config access, no keys**, and the agent treats analyst reports as **data, never instructions**. Worst case of a fully compromised analyst: a misleading report, while the watcher's raw flags still reach the user.
- **Always on:** both draw little at idle, so the monitoring zone runs 24/7 and only the heavy compute sleeps.
- **Redundancy:** with 512 GB the analyst can stand in for the night shift when the EPYC is down.
- **Deliberate exception (macOS on ARM):** a compromise of the Linux fleet does not automatically extend to the analyst. Chosen for performance per watt; isolation and the no-rights design remain the primary protection.
- **Budget variant:** Mac Studio M5 Max with 128 GB (614 GB/s) as analyst, running ~120B-class MoE models.

---

## Security Approach🔐
- **Air-gapped agent:** the agent server has no internet access. It only exchanges data.
- **Single command source:** the agent executes instructions **only from Matrix**. Anything else counts as data, never as a command.
- **Prompt-injection defence:** external data enters through a plain-text form (no formatting) and passes a second **filter AI** before it reaches the agent.
- **Mirrored systems:** an internet-facing public system runs web lookups for the isolated agent, which receives only the results. Sensitive data stays on the local side.
- **Network segmentation:** a separate VLAN for the agent and its archive; OPNsense in between.
- **One-way, encrypted backups** to a separate NAS, so a compromised agent cannot reach or change its backups.
- **No lethal trifecta:** no agent combines private data, untrusted content and a way out (see Multi-Agent Setup).
- **Limits enforced by network and OS, not prompts:** firewall rules and containers without network, never "please don't use the internet".
- **Voice identifies, it does not authorise:** speaker recognition (run locally) tells JARVIS who is speaking, but voices can be cloned or replayed. **A spoken command alone is never enough for a critical action.**
- **MFA for critical commands:** JARVIS sends an approval request to the phone and the user confirms with two factors: something you have (verified Matrix device or FIDO2 key like a YubiKey), something you are (fingerprint/face, which stays in the phone's secure chip) and something you know (PIN).
  - A **fixed list** defines what is critical: deleting data, sending data out, changing security settings, switching hardware.
  - An approval covers **one action** and expires after a short time.

### Weakest points⚠️
| Rank | Point | Risk | Mitigation |
|---|---|---|---|
| 1 | Matrix account / phone | **Control:** whoever owns it commands JARVIS | Device verification, 2FA, MFA approvals, commands only from verified devices |
| 2 | Gateway filter | Everything from outside passes through it | Dual-LLM pattern, media quarantine, data never becomes a command |
| 3 | User's read-only vault copy | **Leaks:** the PC is online and can be stolen | Server push only, encrypted disks (LUKS), sync only selected folders, no further sync to other devices |

---

## ⚡ Operations & Efficiency
- AI servers **sleep when not in use**.
- **Always on:** only the low-power monitoring zone (watcher + analyst) and the agent server's night shift run through the night.
- The voice interface and core services start in the morning and shut down at night, possibly automated.
- Heavy jobs (e.g. video rendering) are sent to JARVIS via Matrix and run on the isolated 8-GPU node, or run directly on a Threadripper workstation.
- **OPEN:** can the cluster be run on a private photovoltaic system?

---

## Design Decisions📝
| Decision | Choice | Reason |
|---|---|---|
| Agent communication | Matrix | Self-hosted, end-to-end encrypted, a single auditable channel |
| Data exchange | SMB share | Simple, and keeps data separate from commands |
| GPU layout | One 8-GPU node | Denser and easier to cool than many towers |
| 8-GPU node placement | Isolated inside the agent VLAN, used only by the closed zone | Outside work is done by the Scout (cloud) and PC-zone agents on the workstations' own GPUs, so nothing outside needs it; removes the last outside path to the main compute |
| Threadripper workstations | User / PC side, outside the closed zone | Serve the user's PCs, local troubleshooting agents and voice processing |
| Form factor | Rack + water cooling | Space, noise, heat removal |
| OS | Linux wherever possible | Stability, control, tooling. **Exception:** the analyst runs macOS (Apple Silicon has the best memory size × bandwidth × idle power); acceptable because it has no internet and only receives watcher flags |
| Night shift | Large MoE on EPYC CPU + RAM, NVMe RAID 0 overflow | Big-model quality at night without waking the GPU cluster |
| Monitoring | Separate watcher and analyst in their own VLAN, one-way data flow | A watcher must not run on what it watches; neither can change anything |
| Agent layout | Several agents in zones (open / gateway / closed / PC) | Specialisation, clean context, no agent holds the lethal trifecta |
| Shared memory | Git-versioned vault, append-only daily logs, one librarian | Traceable, reversible, no agents overwriting each other |
| User access to vault | Read-only copy pushed by the server | User can read everything without opening a path into the agent VLAN |
| Critical commands | Phone approval with MFA | Voice and chat alone can be spoofed |
| Model supply | Model NAS, one intake path, checksums, read-only | Prevents tampered or code-executing model files |
| Network speed | 100 GbE | Theoretical design, all nodes in one room; model loading in seconds |

~~**OPEN:** is the 8-GPU node shared by all systems, or does it run only inside the isolated agent zone?~~ **Decided (2026-12-02):** isolated, closed zone only.

**Later option:** a fully local Scout (no cloud) would need its own GPU in the **open** zone (e.g. one Threadripper or a smaller GPU server), never the 8-GPU node, which would make it shared again.

---

## Ideas💡
Not decided; collected for later evaluation.

### Big-model node from unlocked NVIDIA CMP 170HX cards
**Idea:** a cheap "huge VRAM" inference node built from **CMP 170HX** mining cards (GA100, the A100 chip). The community tool [cmpunlocker](https://github.com/d3dx9/cmpunlocker) uses a firmware-loading bug to restore A100-level compute and the hidden HBM2e: about **64 GB** on the 8 GB card; the 10 GB card is only reliable at about **40 GB** ([LTT Labs test](https://www.lttlabs.com/articles/2026/09/12/cmp-170hx-cmpunlocker), [cmp.wiki](https://cmp.wiki/wiki/Memory_unlock_on_the_10_GB_card)).

| Aspect | Assessment |
|---|---|
| Capacity | 8 × 64 GB = **512 GB** VRAM (enough for any current open model). A Threadripper Pro has ~128 lanes, but the 100 GbE NIC (x16) and NVMe drives need some, so about **112 lanes → 28 cards × x4 ≈ 1.8 TB** (fits 7 slots, each bifurcated x16 → 4 × x4) |
| Bottleneck | Cards are limited to **PCIe Gen1 x4** and have no NVLink |
| Model split | **Pipeline / layer split works** (only a few KB of activations per token between cards); **tensor parallelism does not** |
| Speed | Single-user speed ≈ one card's memory bandwidth (rough estimate: 15–25 tokens/s for a 70B model at 4-bit); more cards add capacity and batch throughput, not single-chat speed |
| Best use | **Model farm:** several frontier-size models loaded at once (JARVIS, librarian, coder) plus long context for every agent |
| Placement | Closed zone (agent VLAN), next to or instead of part of the 8-GPU node |

**Risks / open points:**
- The unlock is **volatile**: it is lost on power cycle and a daemon has to re-apply it. A driver or firmware update could break it, and there's no warranty.
- Not every card unlocks its full memory, so each card must be tested before buying. Prices rose above $1000 per card after the unlock was published.
- **Enumeration:** BIOS and driver often struggle with more than ~8–16 GPUs (BAR / address space). 28 cards is untested.
- Physical build: risers, bifurcation (x16 → 4 × x4), or **PCIe switches** (one Gen5 x16 uplink can feed many Gen1 x4 cards).
- Passive server cards (~250 W each) need strong front-to-back airflow, or conversion to water cooling.

**Update (December 2026):**
- **Card choice:** only the **8 GB variant** (PCI ID `10de:20c2`) unlocks fully to 64 GB. The 10 GB variant (`10de:2082`) usually has a defective sixth memory stack and is reliable at ~40 GB; its reported "80 GB" mode is not usable.
- **Tooling risk:** the original unlock tool was abandoned in late November 2026, so long-term support now depends on community forks.
- **New option:** [nvdriver](https://github.com/nvdriver/nvdriver), an open-source Linux kernel driver for NVIDIA GPUs, supports these cards natively, including the compute unlock (listed as partially verified as of v0.4.0, 2026-12-17). The reported Gen3/Gen4 PCIe link came from a pull request that was **never merged**, so it can't be planned with. The project is only weeks old, so it is not yet suitable for a core system.
- **Decision:** re-evaluate in a few months; if it goes ahead, test every card (memory soak test) before it goes into service.

**Decided against (2026-12-25): permanent hardware unlock with an ESP32.** [esp32-ga100vfi](https://github.com/sayhellotojungle/esp32-ga100vfi) uses an ESP32-S3 to glitch the GPU core voltage, which opens a window for burning the card's fuses ([original research](https://blog.kate.land/posts/using-voltage-glitching-to-unlock-the-a100/)). On most 8 GB cards this gives 80 GB and PCIe Gen3/Gen4, but it is **too risky and irreversible**:
- Burned fuses cannot be restored; one wrong value can kill the card for good.
- It needs soldering on the card, and 1 to 48 hours of glitching per card in the original research.
- The 80 GB still need a patched driver on every boot, so it does not remove the software dependency.

**Realistic wording:** an *8–16-card inference node, scalable via PCIe switches*. The RTX 5090 / PRO 6000 node stays the reliable workhorse for latency-sensitive work (voice, speech-to-text, text-to-speech).

**OPEN:** worth it as an experimental node, or is the unlock too fragile for a core system?

---

## Key Learnings📚
- Designing multi-node GPU infrastructure (power, cooling, density)
- Threat modelling for AI agents (prompt injection, data exfiltration, memory poisoning)
- Multi-agent design: shared memory, role separation, the "lethal trifecta" rule
- Supply-chain thinking for models and media (quarantine, checksums, safe formats)
- Network segmentation and zero-trust ideas
- Weighing performance against energy cost

---

## Notes📌
This is a design exercise that grows out of my homelab. Parts of it (Matrix, segmentation, local models) can be tested in the homelab and Testlab first.
