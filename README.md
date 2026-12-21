# Cyber-Security-Home-Lab-setup
🐉 Kali Linux home lab on an 8 GB M2 MacBook Air with VMware Fusion: setup guide, mistakes I made, and first experiments with Wireshark and Nmap.

# 🐉 Kali Linux Home Lab on an M2 MacBook Air (8 GB RAM)

> Building a hacking lab on hardware that "shouldn't" run one, and what I learned along the way.

I'm about to start my **MSc in Cybersecurity at Arden University Berlin** as part of a career switch into security. Before day one, I wanted hands-on experience instead of just theory, so I built a Kali Linux lab on the laptop I already own: an Apple Silicon MacBook Air with only 8 GB of RAM.

This repo documents the setup **honestly**, including the wrong turn I took. If you're on a Mac with an M-series chip and limited RAM, this guide is for you.

---

## 📋 Lab at a Glance

| Component | Details |
|---|---|
| **Host** | MacBook Air, Apple M2, 8 GB RAM, macOS |
| **Hypervisor** | VMware Fusion |
| **Attacker VM** | Kali Linux Rolling 2026.3 (ARM64), kernel `7.1.5+kali-arm64` |
| **VM resources** | 2 CPU cores · 2 GB RAM · 1 GB swap |
| **Network** | VMware NAT ("Share with my Mac"), VM IP `192.168.19.129` |
| **Practice targets** | TryHackMe and similar online labs (local targets coming next) |
| **Tools used so far** | Wireshark 4.6.6 · Nmap 7.99 · Apache 2.4.68 |

```mermaid
flowchart LR
    Internet((Internet / TryHackMe))
    subgraph Mac["MacBook Air M2 (macOS host)"]
        NAT["VMware NAT<br/>192.168.19.0/24"]
        Kali["Kali Linux ARM64<br/>192.168.19.129"]
        Future["Target VM<br/>(planned)"]
    end
    Kali --- NAT
    Future -.- NAT
    NAT --- Internet
```

---

## 🛠️ The Setup, Step by Step

### Step 0: Make Room (the step nobody mentions)

Before downloading anything, I had to **free up about 50 GB** of disk space. A Kali VM needs room for its virtual disk, updates, tools, and snapshots. On a base-model MacBook, storage runs out faster than you expect.

> 💡 **Tip:** Clear space *before* you start. A VM whose disk fills up halfway through an install is a pain to recover.

### Step 1: Install the Hypervisor

I used **VMware Fusion**, which runs natively on Apple Silicon.

![VMware Fusion library](screenshots/01-vmware-fusion-library.png)

### Step 2: Get the Right Kali Image (my first mistake 😅)

**What I did first:** I downloaded the **Kali Live ISO** using the torrent link from the Kali downloads page and the **Transmission** torrent client.

**The problem:** A *live* system runs from the ISO and doesn't save anything by default. Every reboot wipes your changes, so I kept taking VM snapshots just to hold on to my work. That's a workaround, not a lab.

**What I did instead:** I downloaded the **Kali Installer ISO for Apple Silicon (ARM64)** and did a proper installation to the virtual disk.

| | Live ISO | Installer ISO ✅ |
|---|---|---|
| Changes survive a reboot | ❌ No (by default) | ✅ Yes |
| Good for | Quick tests, USB boot | A long-term lab |
| My experience | Constant snapshots to keep work | Stable, persistent system |

> 💡 **Lesson:** On an M1/M2/M3 Mac, always choose the **ARM64 / Apple Silicon** image. Standard x86 (amd64) images won't run natively in Fusion on these chips.

### Step 3: Size the VM for an 8 GB Host

With only 8 GB on the Mac, the VM gets **2 cores and 2 GB of RAM**, leaving macOS enough memory to stay responsive.

![Kali first boot](screenshots/02-kali-first-boot.png)

First sanity checks after boot:

```bash
free -h   # ~1.9 GiB RAM available to Kali, 1 GiB swap
df -h     # check disk usage
```

> 💡 **Tip:** Close heavy apps on the Mac (browser tabs, IDEs) while the VM runs. Memory pressure on the host slows everything down.

### Step 4: Networking

The VM is on VMware's **NAT network** ("Share with my Mac"). Kali gets a private address (`192.168.19.129`) and reaches the internet through the Mac. That's what TryHackMe needs, since its labs connect over a VPN.

```bash
ip a      # confirm Kali's IP on eth0
```

**Planned upgrade:** when I add local vulnerable machines, they'll go on a **"Private to my Mac"** (host-only) network so intentionally vulnerable systems are never exposed to my home network or the internet.

---

## 🔬 First Experiments

### Experiment 1: Watching a TCP Handshake in Wireshark

**Goal:** Capture real traffic and find the TCP three-way handshake with my own eyes.

1. Opened Wireshark and started a capture on `eth0`.

   ![Wireshark interfaces](screenshots/03-wireshark-interfaces.png)

2. Browsed the web in Firefox to generate traffic. The capture collected **11,428 packets**.
3. Filtered for HTTP GET requests:

   ```
   http.request.method == "GET"
   ```

   ![Filtering GET requests](screenshots/04-wireshark-get-filter.png)

4. Right-clicked the request → **Follow → TCP Stream**, which applied the filter `tcp.stream eq 7` and isolated the whole conversation:

   ![TCP handshake](screenshots/05-wireshark-tcp-handshake.png)

**Reading the stream:**

| Packet | Direction | Flags | Meaning |
|---|---|---|---|
| 907 | Kali → server | `SYN` | "I'd like to connect" |
| 913 | server → Kali | `SYN, ACK` | "OK, I acknowledge" |
| 914 | Kali → server | `ACK` | "Connection established" ✅ |
| 917 | Kali → server | `HTTP GET` | The actual request |
| 919 | server → Kali | `HTTP 200 OK` | The response |
| 920–921 | both | `FIN, ACK` / `ACK` | Polite goodbye |

**🕵️ The plot twist:** The GET request was `GET /success.txt?ipv4`. That wasn't a page I visited. In the hex pane, the `Host` header reads **`detectportal.firefox.com`**. This is Firefox's **captive-portal check**: the browser quietly makes a plain-HTTP request in the background to see whether it's behind a hotel or café Wi-Fi login page.

> **Takeaway:** Your machine talks to the internet even when *you* aren't doing anything. Packet capture shows what software actually does, not what you assume it does. Because the request is unencrypted HTTP, anyone on the network path could read it too.

### Experiment 2: Nmap Before and After Starting a Service

**Goal:** Prove that a port scan reflects which services are actually running.

```bash
# 1. Scan localhost with service/version detection
sudo nmap -sV 127.0.0.1
# → All 1000 scanned ports are closed

# 2. Start a web server
sudo systemctl start apache2

# 3. Scan again
sudo nmap -sV 127.0.0.1
# → 80/tcp open  http  Apache httpd 2.4.68 ((Debian))
```

![Nmap before and after Apache](screenshots/06-nmap-before-after-apache.png)

**Takeaway:** Every service you start is a door, and Nmap shows which doors are open *and* what's behind them (`-sV` even identified the exact Apache version). That's why attackers scan first, and why defenders should turn off services they don't need:

```bash
sudo systemctl stop apache2
```

---

## 🧠 Lessons Learned

1. **Storage is the first bottleneck** on a base-model Mac. Plan for about 50 GB.
2. **Live ISO ≠ lab.** Use the installer image for anything you want to keep.
3. **Apple Silicon needs ARM64 images.** Check the architecture before you download.
4. **8 GB RAM is enough to start** if the VM stays lean (2 cores / 2 GB).
5. **Background traffic is everywhere.** My first "interesting" packet was the browser checking for a captive portal.
6. **Open ports = running services.** Nmap made that concrete in one before/after test.

---

## 🗺️ Roadmap

- [ ] Take a clean **"fresh install" snapshot** to roll back to after experiments
- [ ] Update the system: `sudo apt update && sudo apt full-upgrade -y`
- [ ] Set up a **host-only network** for local targets
- [ ] Add an ARM-compatible vulnerable target (e.g. DVWA in Docker, or my existing Debian ARM VM as a practice server)
- [ ] Connect to **TryHackMe** over OpenVPN from Kali and document the rooms I complete
- [ ] Write up each new exercise in this repo

---

## ⚖️ Ethics & Disclaimer

Everything in this repo is done **on systems I own or on platforms that explicitly allow it** (such as TryHackMe). Scanning, capturing, or attacking systems without permission is illegal in most countries, including under Germany's §202a–c StGB and India's IT Act. This lab exists to learn how attacks work so I can defend against them.

---

## 📫 Connect

I'm documenting my path from career switcher to security professional. Feedback, suggestions, and room recommendations are welcome. Open an issue or reach me on LinkedIn.
