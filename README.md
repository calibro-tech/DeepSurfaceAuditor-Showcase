# 🛡️ Calibro RE Toolkit — Commercial Suite (Ghidra 12.2+)

**12 Specialized Static Analysis, Attack Surface Auditing & Dynamic Bridge Modules for Reverse Engineers**  
*Proprietary toolset for Windows kernel driver (`.sys`) auditing, vulnerability hunting, and seamless integration between Ghidra, WinDbg, Process Monitor, and VS Code.*

---

## 🎥 Live Demo



https://github.com/user-attachments/assets/8cd094b4-d383-475b-a0a4-9301688e8926



---
## 📦 Complete 12-Module Arsenal

### 1. Attack Surface & Vulnerability Auditing
* **`DeepSurfaceAuditor`** — 3-in-1 Static & Attack Surface Auditor (`VTable` & indirect call resolver + `IOCTL`/`IRP` mapper + `Race Condition` & lock auditor) with a zero-lag interactive HTML5/SVG browser graph and built-in C inspector.
* **`SourceToSinkAudit`** — Global *Sink-to-Source* data-flow tracer across internal functions to pinpoint dangerous API calls and tainted input paths.
* **`AuditCurrentFunc`** — Fast, lightweight single-function security audit for dangerous calls, buffer operations, and missing checks without heavy memory overhead.

### 2. Dynamic Debugging & Telemetry Bridges
* **`SendToWinDbg`** — One-click address calculation and context transfer from Ghidra directly into WinDbg for live kernel/user-mode breakpoint setup.
* **`MountWinDbgDump`** — Automated mounting, symbol alignment, and memory mapping of WinDbg crash dumps (`.dmp`) inside Ghidra.
* **`JumpFromProcMon`** — Instant navigation from Process Monitor (`ProcMon`) stack traces and module offsets straight to the target instruction in Ghidra.
* **`SendToVSCode`** — Direct export of decompiled C code and function metadata into Visual Studio Code for external analysis.

### 3. Visualization, Diffing & Workflow Acceleration
* **`ExportGraphLink`** — Standalone interactive graph exporter combining `CFG`, `Call Chain`, decompiled C pseudocode, and `Stack A/B Diff`.
* **`ExecutionHeatmap`** — Visual execution path and branch coverage heatmap overlay on function graphs.
* **`DivergencePin`** — Execution flow divergence tracker for patch-diffing and comparative branch analysis.
* **`LiveSliceExport`** — Real-time extraction of active analysis slices, decompiled routines, and cross-reference context.
* **`PasteAndGo`** — Instant clipboard-driven navigation to raw addresses, RVAs, or offsets.


---

## 💼 Licensing & Inquiries

**Calibro RE Toolkit** is proprietary commercial software developed by **Calibro Technology (Kernel Whisperer)**.  
Source code is closed. Individual module licenses, full 12-module suite packages, and custom enterprise builds are available upon direct request:

* **GitHub:** [@calibro-tech](https://github.com)
* **Contact:** https://vk.ru/club241357993
