<p align="center">
  <img src="docs/assets/fireblood-header.svg" alt="Octopus" width="100%">
</p>

<p align="center">
  <a href="/flake.nix"><img src="https://img.shields.io/badge/Pure%20Blood-v0.0.30-e51e3b?style=flat-square" alt="Pure Blood v0.0.30"></a>
  <!-- BLOOD-STATS:START -->
  <a href="/workspace.blood"><img src="https://img.shields.io/badge/Blood-93.4%25-e51e3b?style=flat-square" alt="Pure Blood 93.4%"></a>
  <a href="/workspace.blood"><img src="https://img.shields.io/badge/Blood%20LOC-735,794-b8142c?style=flat-square" alt="735,794 lines of Pure Blood"></a>
  <!-- BLOOD-STATS:END -->
  <a href="/LICENSE"><img src="https://img.shields.io/badge/License-MIT-3a7ca5?style=flat-square" alt="MIT License"></a>
  <a href="#build-from-source"><img src="https://img.shields.io/badge/Build-Zero%20Python%20%C2%B7%20Zero%20Shell-2f855a?style=flat-square" alt="Zero Python Zero Shell"></a>
  <a href="https://aur.archlinux.org/packages/fireblood-bin"><img src="https://img.shields.io/badge/AUR-fireblood--bin-1793d1?style=flat-square" alt="AUR fireblood-bin"></a>
  <a href="https://github.com/cinderflaer/octopus/releases"><img src="https://img.shields.io/badge/Platform-Linux%20x86__64%20%7C%20Windows%20x64-4a5568?style=flat-square" alt="Linux x86_64 and Windows x64"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#smart-cache--code-mode-mcp">Smart Cache &amp; MCP</a> ·
  <a href="#documentation--agent-skills">Docs &amp; Skills</a> ·
  <a href="https://github.com/cinderflaer/octopus/releases">Releases</a>
</p>

<br>

Octopus is a low-RAM browser runtime, drop-in `LD_PRELOAD` allocator, working-set reaper daemon, universal bounded preconnect/hover-preload/audio-skip cache engine, Pure-Blood HTML/CSS/JS/SVG/render stack, and **Code-Mode Browser-Use MCP server** for Gecko/Fission. The workspace (`workspace.blood`) builds with **Pure Blood `v0.0.30`** — live file/LOC percentages are updated automatically in the badges above.

> *Formerly Fireblood — internal CLI, package, extension ID, and profile paths remain `fireblood*` for backwards compatibility.*

> **Status:** CI runs workspace checks, lint, and tests inside disposable [`vsection`](https://github.com/cinderflaer/Vsection) rootless FHS sandboxes via [`/system.conf`](/system.conf), and [`/.github/workflows/release.yml`](/.github/workflows/release.yml) builds Linux tarballs plus Windows Inno Setup `.exe` installers.

<table width="100%">
  <tr>
    <td width="25%" valign="top">
      <strong>-62.5% Real-Tab PSS</strong><br>
      Drops 20 playing YouTube tabs from <code>3,113 MiB</code> to <code>1,168 MiB</code> PSS (<code>537 MiB</code> trough) while keeping active playback intact.
    </td>
    <td width="25%" valign="top">
      <strong>42.8 KiB Zero-libc Allocator</strong><br>
      <code>libbloodalloc.so</code> issues direct Linux syscalls with a <code>%fs:0x10</code> TCache (<code>7.6 ns/op</code>) and async-signal-safe <code>smart-pageout</code>.
    </td>
    <td width="25%" valign="top">
      <strong>Bounded Smart Cache</strong><br>
      Warms top-12 sites, hover-prefetches links in an 8-slot ring buffer, prebuffers YT Music/Spotify skips, and caps disk cache at <code>1 GiB</code>.
    </td>
    <td width="25%" valign="top">
      <strong>Code-Mode MCP Server</strong><br>
      <code>fireblood-mcp</code> speaks Marionette v3 over TCP with WAL cookie snapshotting, headless mode, <code>fb.*</code> scripts, and <code>@eN</code> snapshots.
    </td>
  </tr>
</table>

---

## Quick Start

### Install Prebuilt Releases

Download SHA-256-verified releases from [GitHub Releases](https://github.com/cinderflaer/octopus/releases):

<table>
  <thead>
    <tr>
      <th align="left">Platform</th>
      <th align="left">Artifact</th>
      <th align="left">Included</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Arch Linux (AUR)</strong></td>
      <td><a href="https://aur.archlinux.org/packages/fireblood-bin"><code>fireblood-bin</code></a></td>
      <td><code>yay -S fireblood-bin</code> or <code>paru -S fireblood-bin</code> (full browser runtime, <code>fireblood</code>, <code>fireblood-d</code>, <code>fireblood-mcp</code>, desktop entry, icon)</td>
    </tr>
    <tr>
      <td><strong>Linux <code>x86_64</code></strong></td>
      <td><code>fireblood-&lt;ver&gt;-linux-x86_64.tar.gz</code></td>
      <td>Single-binary <code>fireblood</code> (embedded <code>libbloodalloc.so</code>, theme, and <code>user.js</code>) + <code>fireblood-mcp</code></td>
    </tr>
    <tr>
      <td><strong>Windows <code>x64</code></strong></td>
      <td><code>Fireblood-&lt;ver&gt;-Setup-x64.exe</code></td>
      <td>Inno Setup installer with <code>fireblood.exe</code>, <code>fireblood-mcp.exe</code>, patched Gecko runtime, and icons</td>
    </tr>
    <tr>
      <td><strong>Windows Portable</strong></td>
      <td><code>Fireblood-&lt;ver&gt;-windows-x64-portable.zip</code></td>
      <td>Self-contained folder build with zero registry edits</td>
    </tr>
  </tbody>
</table>

```sh
# Launch Octopus (extracts embedded libbloodalloc.so, theme, and profile on first run)
./fireblood

# Show per-process PSS, RSS, and SwapPss telemetry across the browser tree
./fireblood status

# List and import existing Firefox or Waterfox profiles
./fireblood import --list

# List, install, inspect, or remove bundled plugins (Media Downloader + Music tweaks + Link Cleaner + Shield)
./fireblood plugins list
./fireblood plugins install
./fireblood plugins status

# Fetch & compile the 16 Octopus Shield lists into ~/.fireblood/shield/engine-rules.txt
./fireblood shield update
./fireblood shield status
```

<details>
<summary><strong>Build from Source &amp; Disposable <code>vsection</code> Verification</strong></summary>
<br>

Requires Blood `v0.0.30`, `clang`, `lld`, and `llvm` (`nix develop` or [`vsection`](https://github.com/cinderflaer/Vsection)):

```sh
git clone https://github.com/cinderflaer/octopus.git
cd octopus

# Build the Pure-Blood build, smoke, and benchmark runner
blood build fireblood_tools.main --release --opt 3 -o target/fireblood-tool

# Build libbloodalloc.so, embedded assets_blob.ll, fireblood, fireblood-mcp, and fireblood-torture
./target/fireblood-tool build all

# `build all` does not build the browser itself: point the launcher at a Gecko runtime
# (see docs/building-and-releasing.md#linux-browser-runtime)
FIREBLOOD_BROWSER_BIN=/path/to/firefox ./target/fireblood

# Run compiler, lint, unit tests, and Stage 3 LD_PRELOAD smoke checks
blood check && blood lint --json && blood test --release
./target/fireblood-tool smoke

# Run torture tests inside a disposable vsection 0.0.4 FHS sandbox
vsection run -c system.conf --copy ./target -- sh -c 'cd target && LD_PRELOAD=./libbloodalloc.so ./fireblood-torture --quick'
```

</details>

<details>
<summary><strong>Connect <code>fireblood-mcp</code> &amp; Install the Agent Skill</strong></summary>
<br>

Add `fireblood-mcp` to Antigravity (`~/.gemini/antigravity/mcp_config.json`), Claude Desktop, Cursor, or Windsurf:

```json
{
  "mcpServers": {
    "fireblood": {
      "command": "/run/current-system/sw/bin/fireblood-mcp",
      "args": []
    }
  }
}
```

Link the bundled Agent Skill from [`/skills/fireblood-mcp/`](/skills/fireblood-mcp/):

```sh
ln -sfn "$PWD/skills/fireblood-mcp" "$HOME/.gemini/config/skills/fireblood-mcp"
```

</details>

---

## Benchmarks

<p align="center">
  <img src="docs/assets/fireblood-benchmarks.svg" alt="Octopus verified memory benchmarks on Linux x86_64" width="100%">
</p>

All memory figures come from `/proc/<pid>/smaps_rollup` on Linux `x86_64`. `Total` reports `PSS + SwapPss` side by side with `PSS`. Gecko links `mozjemalloc` statically with `BIND_NOW`, so `libxul.so` stays on `mozjemalloc` (zero cross-allocator frees) while `libbloodalloc.so` tunes Gecko through the weak symbol `moz_set_max_dirty_page_modifier` and intercepts dynamic allocations in helper workloads.

<details>
<summary><strong>Full Measured Tables (Stages 1–4F)</strong></summary>
<br>

#### Stage 1–3: Unit, Throughput, Torture, and `smart-pageout`

| Check | Measured Output |
| :--- | :--- |
| Baseline Blood `v0.0.26` snapshot (pre-Gecko) | `blood check` OK · `blood lint --json` **`0` findings** · `blood test --release` **`137/137` passed** |
| Microbenchmarks (`%fs:0x10` TCache) | `fixed_64B` `132.07 Mops/s` (`7.6 ns/op`) · `small_mix` `115.28 Mops/s` (`8.7 ns/op`) |
| Multithread + fork torture (`fireblood-torture`) | 16 threads, 64,235 ops (`16 B .. 8 MiB`), 32 concurrent `fork()`s -> **`failures=0`**, RSS `4820 -> 107220 -> 4820 KiB` (**`100.0%` dropped**) |
| `100 MiB` spike (`fireblood-tool smoke`) | `2.72 -> 103.10 -> 3.18 MiB` (**`99.93 MiB` RSS / `99.99 MiB` PSS reclaimed**) |
| `64 MiB` `smart-pageout` (`clear_refs=4`, `kill -62`) | `integrity_ok=true`, `Pss: 71956 -> 19312 KiB`, `Rss: 78828 -> 26184 KiB`, `SwapPss: 0 -> 52564 KiB` |
| Disposable `vsection 0.0.3` sandbox | `fireblood-torture --quick` -> `PASS` (`failures=0`, `65536 KiB` = `100.0%` dropped, `0` leaked sessions) |

#### Stage 4A: 4-Worker Multi-Process Workload (`4 × 32 MiB` large + `16 MiB` small)

| Mode | Loaded PSS / RSS (MiB) | After-Free PSS / RSS (MiB) | vs glibc PSS |
| :--- | ---: | ---: | ---: |
| `stock_glibc` | `216.31 / 245.09` | `155.55 / 184.34` | baseline |
| `libbloodalloc` | `228.49 / 257.93` | `104.25 / 133.45` | **`-33.0%` (`-51.30 MiB`)** |
| `libbloodalloc + fireblood-d` | `228.71 / 257.99` | `104.22 / 133.51` | **`-33.0%` (`-51.33 MiB`)** |

#### Stage 4A: Isolated Gecko Browser (`10` tabs; tabs `5–9` close at `T+50s`, `14` procs)

| Mode | T+15s PSS / RSS (MiB) | T+45s PSS / RSS (MiB) | T+65s PSS / RSS (MiB) | vs Stock @T+65s |
| :--- | ---: | ---: | ---: | ---: |
| `stock` | `720.91 / 1799.95` | `908.92 / 1993.48` | `771.29 / 1859.11` | baseline |
| `preload` (`-4`) | `700.10 / 1783.98` | `729.02 / 1817.63` | `595.34 / 1687.27` | **`-22.8%` (`-175.95 MiB`)** |
| `preload + fireblood-d` (`-4`) | `702.12 / 1781.02` | `713.76 / 1797.45` | `556.00 / 1682.83` | **`-27.9%` (`-215.29 MiB`)** |

#### Stage 4F: Real GUI Browser (`20/20` `YT.Player` Muted YouTube Embeds, VA-API)

| Config | Procs | Ready / Playing (T+20s -> T+45s -> T+75s) | Playing Med / p95 | T+20s PSS / Total (MiB) | T+45s PSS / Total (MiB) | T+75s PSS / Total (MiB) | vs Stock @T+75s PSS (RSS) |
| :--- | ---: | :---: | ---: | ---: | ---: | ---: | ---: |
| `stock` | 15 | `18/1 -> 20/19 -> 20/20` | `33.4s / 45.9s` | `2413.32 / 2413.32` | `2459.66 / 2459.66` | `3113.02 / 3113.02` | baseline (`4427.94` RSS) |
| `preload` (`-6`) | 15 | `20/3 -> 20/20 -> 20/20` | `26.8s / 39.4s` | `2264.55 / 2264.55` | `3186.30 / 3186.30` | `3468.56 / 3468.56` | `+11.4%` (`4784.94` RSS) |
| **`fireblood`** (full) | 12 | **`20/4 -> 20/20 -> 20/20`** | **`30.8s / 43.0s`** | **`1424.96 / 1775.84`** | **`1197.42 / 2087.18`** | **`1167.90 / 2156.61`** | **`-62.5%` (`-1945.12 MiB` PSS / `-2183.50 MiB` RSS)** |

At `T+75s`, `PSS + SwapPss` sits at `2,156.61 MiB` (`-30.7%` / `-956.41 MiB` below stock `3,113.02 MiB`). Post-peak daemon reaping reached `537.0 MiB` PSS with `0` crashes and `0` player errors.

</details>

---

## Architecture

<p align="center">
  <img src="docs/assets/fireblood-architecture.svg" alt="Octopus Pure Blood architecture" width="100%">
</p>

| Package | Output | Responsibilities |
| :--- | :--- | :--- |
| [`alloc/`](/alloc) (`fireblood_alloc`) | `target/libbloodalloc.so` (`42.8 KiB`) | `x86-64-v3` `LD_PRELOAD` allocator with zero libc/pthread/`__blood_` imports, `%fs:0x10` TCache (`<= 64 KiB`), weak `moz_set_max_dirty_page_modifier` hook, and signal `62` `smart-pageout`. |
| [`daemon/`](/daemon) (`fireblood_daemon`) | `target/octopus` (`5.6 MiB`) | Single-binary launcher, profile importer, and `--target-mb` reaper (`clear_refs=4` -> `SIGRTMAX-2`). Skips real-time `rdd`/`utility`/`socket` processes and playing tabs (`busy_ticks=10`). |
| [`win/`](/win) (`fireblood_win`) | `fireblood.exe` | Win64 launcher, `K32EmptyWorkingSet` working-set trimmer, and Windows Firefox/Waterfox profile importer. |
| [`tools/`](/tools) (`fireblood_tools`) | `target/fireblood-tool` | Pure-Blood build orchestrator (`build`, `build-alloc`, `gen-assets`, `rewrite-alloc-ir`), embedded Pure-Blood profile prefs & red theme (`profile_assets.blood`), Windows Inno Setup generator (`gen-iss`), startup-ordered `ZIP_STORED` `omni.ja` patcher (`patch-runtime`, `patch-linux-runtime`), smoke suite (`smoke`), AUR `PKGBUILD` generator (`gen-aur`), README Blood stats updater (`repo-stats`), and loopback HTTP + `/proc` benchmarks (`bench-browser`, `bench-youtube20`). |
| [`mcp/`](/mcp) (`fireblood_mcp`) | `target/octopus-mcp` (`577 KiB`) | Zero-FFI JSON-RPC 2.0 stdio MCP server speaking Marionette v3 TCP (`browser_session`, `browser_run`, `browser_snapshot`, `browser_cookies`) with WAL cookie snapshotting and dead-PID session sweeping. |
| [`tests/torture/`](/tests/torture) (`fireblood_torture`) | `target/fireblood-torture` | 16-thread + 32-fork allocator torture binary with byte-pattern verification and `/proc/self/smaps_rollup` RSS drop assertions. |

---

## Smart Cache & Code-Mode MCP

<p align="center">
  <img src="docs/assets/fireblood-cache-mcp.svg" alt="Octopus bounded smart cache and Code-Mode MCP pipeline" width="100%">
</p>

Octopus pairs native zero-extension `FirebloodCache` modules with strict memory/disk limits (details in [`/docs/caching.md`](/docs/caching.md)) and ships a standalone Pure-Blood MCP server (`fireblood-mcp`, details in [`/docs/mcp-guide.md`](/docs/mcp-guide.md)) that automates authenticated sessions without Node, Python, or Playwright.

---

## Documentation & Agent Skills

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <strong>Technical Docs (<code>/docs</code>)</strong>
      <ul>
        <li><a href="/docs/README.md"><code>docs/README.md</code></a>: Documentation index</li>
        <li><a href="/docs/architecture.md"><code>docs/architecture.md</code></a>: Allocator, reaper, Win64, and <code>omni.ja</code> internals</li>
        <li><a href="/docs/caching.md"><code>docs/caching.md</code></a>: Preconnect, instant-skip buffering, and hard ceilings</li>
        <li><a href="/docs/mcp-guide.md"><code>docs/mcp-guide.md</code></a>: Marionette v3 MCP, cookies, and headless config</li>
        <li><a href="/docs/benchmarks.md"><code>docs/benchmarks.md</code></a>: Reproducible commands and <code>smaps_rollup</code> methodology</li>
        <li><a href="/docs/building-and-releasing.md"><code>docs/building-and-releasing.md</code></a>: Linux, Windows, NixOS, and <code>vsection</code> builds</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>Agent Skill Bundle (<code>/skills/fireblood-mcp</code>)</strong>
      <ul>
        <li><a href="/skills/README.md"><code>skills/README.md</code></a>: Skill install instructions</li>
        <li><a href="/skills/fireblood-mcp/SKILL.md"><code>SKILL.md</code></a>: Core Code-Mode browser automation workflow</li>
        <li><a href="/skills/fireblood-mcp/references/fb-sdk.md"><code>references/fb-sdk.md</code></a>: Full <code>fb.*</code> JavaScript SDK cookbook</li>
        <li><a href="/skills/fireblood-mcp/references/setup.md"><code>references/setup.md</code></a>: Client setup and troubleshooting</li>
        <li><a href="/skills/fireblood-mcp/examples/mcp_config.json"><code>examples/mcp_config.json</code></a>: Drop-in MCP config</li>
      </ul>
    </td>
  </tr>
</table>

---

<p align="center">
  <a href="/LICENSE">MIT License</a> · Copyright (c) 2026 Cinder
</p>
