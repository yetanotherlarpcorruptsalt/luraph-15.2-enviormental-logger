<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=180&color=gradient&text=Luraph%2015.2%20Deobfuscator&fontAlign=50&fontAlignY=35&fontSize=38&desc=Standalone%20CLI%20%E2%80%A2%20VM%20Lift%20%E2%80%A2%20Static%20Extractor%20%E2%80%A2%20Offline%20Runtime&descAlign=50&descAlignY=60" />

<a href="#">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2500&pause=900&center=true&vCenter=true&width=760&lines=Luraph+v15.2+Standalone+Deobfuscator;Combined+VM-Lift+%26+Static+Extractor;Simulated+Roblox+Runtime+%E2%80%A2+Offline+CLI" alt="Typing SVG" />
</a>

<br/>

<img src="https://img.shields.io/badge/PLATFORM-Windows%20x64-0F766E?style=for-the-badge&logo=windows&logoColor=white" alt="Windows x64" />
<img src="https://img.shields.io/badge/NODE.JS-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js 18+" />
<img src="https://img.shields.io/badge/PYTHON-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+" />
<img src="https://img.shields.io/badge/MODE-OFFLINE%20CLI-181717?style=for-the-badge" alt="Offline CLI" />

</div>

---

## Overview

**Luraph 15.2 Deobfuscator** is a standalone offline CLI tool for deobfuscating and analyzing scripts protected with Luraph v15.2.

* **Requirements:** Windows x64 with **Node.js 18+** and **Python 3.10+** added to your `PATH`.
* **Zero Setup:** Luau, AST parsers, and the single JS dependency are pre-bundled — `npm install` is not required.
* **Memory Protection:** Python process memory protection uses the built-in Windows .NET Framework compiler.

---

## Quick Start

Extract the entire ZIP archive, then run from **PowerShell** or **cmd**:

```powershell
node .\deob.js "C:\Scripts\input.lua" -o "C:\Scripts\result.luau"
.\deob.cmd "C:\Scripts\input.lua" -o "C:\Scripts\result.luau"
