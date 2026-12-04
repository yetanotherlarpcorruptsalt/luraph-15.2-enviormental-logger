<div align="center">
SCANS:
  https://www.virustotal.com/gui/file/ae0e734bf42eff914968a66753b5db0f29fd9237be75e84b69d0f638d60c7c29
  https://www.virustotal.com/gui/file/c29762d74b9c71678617927e75eb1ac6cc91929c8890f466fd7258056014bdfa
  https://www.virustotal.com/gui/file/4b556818973664ba40d3f52f1559b442c8e7c115595c4823ed00f2358fb6e93a
  https://www.virustotal.com/gui/file/e845dc870edaaecbbb77705f9affd9db3a9f761132ae839d81f80bb1b6d0d52e
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=180&color=gradient&text=Luraph%2015.2%20Deobfuscator&fontAlign=50&fontAlignY=35&fontSize=38&desc=Standalone%20CLI%20%E2%80%A2%20VM%20Lift%20%E2%80%A2%20Static%20Extractor%20%E2%80%A2%20Offline%20Runtime&descAlign=50&descAlignY=60" />

<a href="#">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2500&pause=900&center=true&vCenter=true&width=760&lines=Luraph+v15.2+Standalone+Deobfuscator;Combined+VM-Lift+%26+Static+Extractor;Simulated+Roblox+Runtime+%E2%80%A2+Offline+CLI" alt="Typing SVG" />
</a>

<br/>

<img src="https://img.shields.io/badge/PLATFORM-Windows%20x64-0F766E?style=for-the-badge&logo=windows&logoColor=white" alt="Windows x64" />
<img src="https://img.shields.io/badge/NODE.JS-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js 18+" />
<img src="https://img.shields.io/badge/PYTHON-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+" />
<img src="https://img.shields.io/badge/MODE-OFFLINE%20CLI-181717?style=for-the-badge" alt="Offline CLI" />
<a href="./LICENSE">
  <img src="https://img.shields.io/badge/LICENSE-GNU%20GPLv3-BD0000?style=for-the-badge&logo=gnu&logoColor=white" alt="GNU License" />
</a>

</div>

---

## Overview

**Luraph 15.2 Deobfuscator** is a self-contained, offline command-line reverse-engineering suite for analyzing and deobfuscating scripts protected with **Luraph v15.2**. It combines a unified VM-lift, a conservative static extractor, single-snapshot offline variant selection, and an emulated Roblox runtime into a single portable package.

### Prerequisites & Environment

| Component | Requirement | Notes |
| :--- | :--- | :--- |
| **OS** | Windows x64 | Required for native runtime and process protection |
| **Node.js** | `18+` in `PATH` | Runs the CLI driver (`deob.js`) |
| **Python** | `3.10+` in `PATH` | Runs core analysis and lifting pipelines |
| **Dependencies** | Pre-bundled | Luau, AST parsers, and JS packages are included (`npm install` not needed) |
| **Memory Guard** | .NET Framework | Uses the built-in Windows .NET Framework compiler for Python process protection |

---

## Quick Start

1. Extract the entire ZIP archive to a local directory.
2. Open **PowerShell** or **Command Prompt (`cmd`)** in the extracted folder.
3. Run either the Node entrypoint or the Windows wrapper script:

```powershell
# Using Node.js directly
node .\deob.js "C:\Scripts\input.lua" -o "C:\Scripts\result.luau"

# Using the Windows batch wrapper
.\deob.cmd "C:\Scripts\input.lua" -o "C:\Scripts\result.luau"
```
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=120&section=footer" alt="Footer Wave" />
</p>
