# DeepSurfaceAuditor-Showcase
 Commercial showcase &amp; documentation for DeepSurfaceAuditor — 3-in-1 static &amp; attack surface auditor for Windows kernel drivers (.sys) and binaries in Ghidra.
# 🔍 DeepSurfaceAuditor — Commercial Edition

**3-in-1 Static & Attack Surface Auditor with Interactive Browser Graph for Ghidra**  
*Automated VTable resolution, IOCTL/IRP surface mapping, and race condition auditing for Windows kernel drivers (`.sys`) and native binaries (`.exe` / `.dll`).*

---

## 🎥 Live Demo



https://github.com/user-attachments/assets/8cd094b4-d383-475b-a0a4-9301688e8926



---

## 🚀 Key Capabilities

* **Phase 1 — VTable & Indirect Call Resolver:** Automatically scans `.rdata` / `.data` sections, reconstructs broken `XREF`s, and restores hidden indirect call edges (`call qword ptr [reg + offset]`).
* **Phase 2 — IOCTL & IRP Surface Mapper:** Decodes 32-bit `CTL_CODE` constants, identifies buffering methods (`BUFFERED`, `DIRECT`, `NEITHER`), and flags unvalidated `METHOD_NEITHER` handlers lacking `ProbeForRead` / `ProbeForWrite` as `CRITICAL`.
* **Phase 3 — Race Condition & Lock Auditor:** Tracks global memory access (`.data` / `.bss`) across threads and detects missing synchronization primitives (`KeAcquireSpinLock`, `ExAcquireFastMutex`, `AcquireSRWLockExclusive`, etc.).
* **Zero-Lag Interactive HTML5/SVG Graph:** Renders hundreds of nodes in your default browser with zero RAM overhead on Ghidra, featuring real-time risk filters, chain isolation, built-in C decompiler inspector, and 1-click export (`PNG` / `SVG` / `TXT`).

---

## 💼 Licensing & Inquiries

**DeepSurfaceAuditor** is a proprietary commercial tool developed by **Calibro Technology (Kernel Whisperer)**.  
Source code is closed. Binary/script licensing, custom enterprise builds, and audit inquiries are available upon direct request:

* **GitHub:** [@calibro-tech](https://github.com)
* **Contact:** https://vk.ru/club241357993
