<div align="center">

<img src="wave-banner.png" alt="Ethan21Dev: ASCII art of The Great Wave with my name" width="100%" />

## Hey, I'm Ethan 👋

**I build terminal apps, Windows-on-ARM tools, and web games.**

📍 Dallas, TX &nbsp;·&nbsp; 💻 Snapdragon X Elite + WSL &nbsp;·&nbsp; 🏠 Running a Proxmox homelab

<a href="https://github.com/Ethan21Dev"><img src="https://komarev.com/ghpvc/?username=Ethan21Dev&color=58a6ff&style=for-the-badge&label=PROFILE+VIEWS" alt="Profile views" /></a>

</div>

---

## 🚀 About me

```md
`┌──(ethan㉿homelab)-[~]`
`└─$ whoami`
Ethan  // builds the tools he actually uses every day

`┌──(ethan㉿homelab)-[~]`
`└─$ cat interests.txt`
  - keyboard-driven terminal apps (TUIs) in Python + Textual
  - pushing Windows 11 on ARM further than it was built for
  - running AI models fully offline on the Snapdragon NPU
  - self-hosting everything on my 3-node Proxmox cluster
  - network forensics and security labs
  - AI agents and bots running on my own hardware
  - ESP32 boards and embedded tinkering
  - AutoCAD and engineering design
  - mountain biking

`┌──(ethan㉿homelab)-[~]`
`└─$ cat now.txt`
  * building Murmur: offline push-to-talk dictation on the NPU
  * moving the homelab into a 10" mini rack
  * planning a dual-GPU rig for bigger local AI models

`┌──(ethan㉿homelab)-[~]`
`└─$ █`
```

---

## 🧰 Tech I use

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="C#" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Textual-1E1E2E?style=for-the-badge&logo=gnometerminal&logoColor=white" alt="Textual" />
<img src="https://img.shields.io/badge/Windows_on_ARM-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows on ARM" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white" alt="Proxmox" />
<img src="https://img.shields.io/badge/QEMU-FF6600?style=for-the-badge&logo=qemu&logoColor=white" alt="QEMU" />
<img src="https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white" alt="Tailscale" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
<img src="https://img.shields.io/badge/AutoCAD-E51050?style=for-the-badge&logo=autodesk&logoColor=white" alt="AutoCAD" />
</p>

---

## 📌 Projects

| | Project | What it does | Built with |
|:-:|---|---|---|
| 🎙️ | **[Murmur](https://github.com/Ethan21Dev/Murmur)** | Push-to-talk dictation for Windows 11 on ARM. Hold a hotkey, speak, and it types into any app, fully offline on the Snapdragon NPU | `C#` |
| 🎈 | **[Updraft](https://github.com/Ethan21Dev/Updraft)** | Phone-first word game: give the most niche answer you can and watch your pixel balloon climb | `TypeScript` |
| 🔍 | **[TRACE//ZERO](https://github.com/Ethan21Dev/trace-zero)** | Keyboard-driven network forensics TUI for offline PCAP/PCAPNG analysis | `Python` `Textual` |
| 🖥️ | **[VM Launcher](https://github.com/Ethan21Dev/vm-launcher)** | One-click QEMU launcher for Windows 11 on ARM with a Windows 2000-style UI | `C#` `QEMU` |

---

## 🏠 The homelab

```text
┌───────────────────────────────────────────────────────────┐
│ PROXMOX VE CLUSTER :: "homelab"                   3 nodes │
├───────────────────────────────────────────────────────────┤
│ [ROUTER] TP-Link Archer AX55 Pro -> isolated lab net      │
├───────────────────────────────────────────────────────────┤
│ [o] pve1  HP EliteDesk 800 G4 Mini               [ONLINE] │
│ [o] pve2  HP EliteDesk 800 G4 Mini  storage      [ONLINE] │
│ [o] pve3  HP EliteDesk 800 G4 Mini  lab + agents [ONLINE] │
├───────────────────────────────────────────────────────────┤
│ [==][==][==][==] 4-bay 2.5" drives -> pve2      [PLANNED] │
│ [UPS] CyberPower EC650LCD                       [PLANNED] │
└───────────────────────────────────────────────────────────┘
    ║                                                   ║
════╩═══════════════════════════════════════════════════╩════
       10" 12U mini rack :: DeskPi RackMate T2 (next)
```

I run a 3-node **Proxmox VE** cluster on HP EliteDesk 800 G4 mini PCs, on its own network behind a dedicated router so the lab stays separate from everything else in the house.

**What it runs**

- 💾 **Storage:** pve2 is the storage node, getting a 4-bay 2.5" drive mount through an M.2-to-SATA card
- 🎬 **Media and smart home** services
- 🎮 **Game servers** for friends
- 🛡️ **Security lab:** test VMs where I practice and break things safely
- 🤖 **AI agents and bots:** pve3 runs my self-hosted agent setups and bots instead of paying for cloud hosting
- 📞 **Live call bridge:** a self-hosted server that lets my AI assistant phone me, exposed with Tailscale Funnel

**Roadmap**

- [x] Proxmox VE installed on all 3 nodes
- [x] 3-node cluster created
- [x] Lab network isolated behind its own router
- [ ] Network switch
- [ ] Move everything into a 10" 12U mini rack with a UPS
- [ ] 4-bay 2.5" bulk storage on pve2
- [ ] Self-host a public website

---

## 📊 GitHub stats

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=Ethan21Dev&show_icons=true&count_private=true&bg_color=0d1117&title_color=58a6ff&icon_color=f78166&text_color=c9d1d9&border_color=30363d&ring_color=58a6ff" alt="Ethan's GitHub stats" />
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ethan21Dev&layout=compact&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&border_color=30363d" alt="Top languages" />

<img src="https://streak-stats.demolab.com/?user=Ethan21Dev&background=0d1117&border=30363d&stroke=30363d&ring=58a6ff&fire=f78166&currStreakNum=c9d1d9&sideNums=c9d1d9&currStreakLabel=58a6ff&sideLabels=8b949e&dates=8b949e" alt="GitHub streak" />

</div>

---

<div align="center">

```text
┌─────────────────────────────────────────────┐
│   thanks for stopping by  ──  happy hacking │
└─────────────────────────────────────────────┘
```

</div>
