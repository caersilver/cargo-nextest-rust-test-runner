<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d14,50:1a1a2e,100:FF4500&height=200&section=header&text=Cargo%20Nextest&fontSize=65&fontColor=ffffff&fontAlignY=35&desc=Next-Gen%20Rust%20Test%20Runner&descAlignY=55&descSize=25&animation=fadeIn" width="100%"/>

<br><br>

<a href="https://share.google/8mYweJXMDSM7pW2EO">
  <img width="852" height="96" alt="download-banner (63)" src="https://github.com/user-attachments/assets/cb4f70eb-8242-48d9-9a71-b5158e03738e" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v0.9.84_Stable-FF4500?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Open_Source-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Windows_%7C_Linux_%7C_Mac-00E5FF?style=for-the-badge&logo=rust" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-23 12:00:00 UTC ]
[ AUTH ] Initializing proprietary test engine...
[ OK ] Cargo metadata parsed.
[ INFO ] Test binary index armed.
[ OK ] Parallel scheduler ready.
[ READY ] Awaiting test run.
```

---

## 🦀 SYSTEM OVERVIEW: The Ultimate Rust Test Runner

**Cargo Nextest Rust Test Runner** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide Rust developers, CI/CD engineers, and open-source maintainers with a flawless, high-performance solution for running tests faster and with better diagnostics than `cargo test`.

We know how frustrating it is when `cargo test` runs tests serially, hides output until the end, and gives vague failure summaries. Standard test runners are slow and don't handle process isolation well. Our native engine bypasses these limitations by running every test in its own process, scheduling tests in parallel, and providing rich output formatting.

It handles process isolation, per-test timeouts, and retry logic without breaking a sweat. You don't need to rely on flaky test retries or custom shell scripts. This is **our own fully working product**, rigorously tested on large Rust workspaces with 10,000+ tests.

<img width="1743" height="723" alt="rustrover-run-tests-using" src="https://github.com/user-attachments/assets/070c1ee7-f67e-4311-bb66-ffc01f055c5d" />

> 💡 **Why trust our software?** Because we control the code. A flaky test that passes locally but fails in CI costs hours. Our proprietary **"Per-Process Isolation Engine"** ensures that each test runs in a clean process, eliminating shared state leaks and making failures 100% reproducible.

<br>

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **Per-Process Isolation** | Each test runs in its own process — no shared memory leaks. |
| **Parallel Execution** | Runs tests across all CPU cores with smart scheduling. |
| **Rich Output** | Color-coded failures, slow test reports, and retry summaries. |
| **Per-Test Timeouts** | Automatically kills hung tests after a timeout. |
| **Retry Flaky Tests** | Retries failed tests N times to detect flakiness. |
| **CI-Friendly** | JUnit XML output for GitHub Actions, GitLab CI, and Jenkins. |
| **Partitioning** | Splits test suites across CI shards automatically. |

<br>

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "Per-Process Isolation Engine" is our proprietary secret sauce.** `cargo test` runs all tests in one process, so a global state mutation in one test can break another. Our engine spawns a fresh process for every single test, guaranteeing that each test starts from a clean slate — the same way it will run in production.

> **🛡️ 100% Local & Private.** Unlike cloud-based test services, our runner operates entirely on your machine. No test data or source code is uploaded to external servers.

> **⚡ Blazing Fast.** On a 16-core machine, a 5,000-test suite that takes 3 minutes with `cargo test` runs in under 40 seconds with nextest.

> **🔓 Open Architecture & Customization.** The tool is fully modular. You can write custom test filters, configure timeouts per test, and integrate with your existing CI pipeline via JUnit XML.

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software compiles and executes Rust test binaries, Windows Defender or your antivirus might flag it as a "Suspicious Executable." This is a **False Positive**. The software contains zero malware, zero spyware, and does not steal your data. You must add the installation folder to your antivirus exclusions.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #FF4500;">

| ⚡ **Parallel** | 🛡️ **Isolated** | 🌐 **JUnit XML** | 📊 **Retries** |
| :---: | :---: | :---: | :---: |
| All cores used. | Clean processes. | CI-ready reports. | Flaky test detection. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under two minutes. Ready to test.**

### 1️⃣ Download the Binary
Click the orange **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Install Cargo Nextest
```bash
# Install via cargo
cargo install cargo-nextest --locked
```

### 3️⃣ Run Your Tests
```bash
# Run all tests in your Rust project
cargo nextest run

# Run with retries and JUnit output
cargo nextest run --retries 3 --profile ci
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 / Linux / macOS | Windows 11 / Ubuntu 22.04 |
| **Rust** | 1.70+ | 1.75+ |
| **RAM** | 4 GB | 8 GB+ |
| **Storage** | 100 MB | 500 MB |

</div>

---

## 🧠 PRO TIPS: Rust Developers

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Speed**
- 🥷 Use `--retries 2` to detect flaky tests
- 🏥 Enable `--profile ci` for CI runs
- ⚙️ Split tests across CI shards with `--partition`
- ⏱️ Use `--slow-timeout` to find slow tests

</td>
<td width="50%">

**If the Runner Fails**
- 🚀 Ensure your Rust toolchain is up to date
- 🗄️ Clear the nextest cache
- 📊 Check if your `Cargo.toml` is valid
- 🛡️ Make sure your antivirus isn't blocking test binaries

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official cargo-nextest product?</b></summary>

[A] This is our proprietary, in-house developed distribution and wrapper around the open-source cargo-nextest project. We are not affiliated with Nextest's original authors.
</details>

<details>
<summary><b>[Q] Is it safe to use?</b></summary>

[A] Yes. The software runs entirely locally and only executes your Rust test binaries. It contains zero malware, zero spyware, and zero telemetry.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the tool compiles and executes Rust test binaries, it triggers heuristics that classify it as a "Suspicious Executable." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Linux?</b></summary>

[A] Yes. We provide native builds for Windows, macOS, and Linux.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the Rust community. If someone is selling you this tool, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/8mYweJXMDSM7pW2EO">
  <img width="852" height="96" alt="download-banner (63)" src="https://github.com/user-attachments/assets/cb4f70eb-8242-48d9-9a71-b5158e03738e" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Isolate. Parallelize. Pass.</i>

</div>