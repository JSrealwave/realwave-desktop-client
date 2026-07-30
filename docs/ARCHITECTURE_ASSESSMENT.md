# Architecture Assessment

**Repository:** Realwave Desktop Client (fork of Network Optix `nx_open`)  
**Scope:** High-level architecture for forking and extending the native VMS Desktop Client  
**Audience:** Technical stakeholders, engineering leads, and implementers  
**Date:** 2026-07-29

---

## 1. Executive Summary

This repository is a fork of [Network Optix `nx_open`](https://github.com/networkoptix/nx_open), the open-source tree that builds the **Nx Meta / Powered-by-Nx Desktop Client** and supporting libraries. It is a mature, production-grade, cross-platform C++/Qt codebase with a full multi-view video pipeline, hardware-accelerated decode, timeline navigation, analytics overlays, and first-class branding via customization packages.

**Primary conclusion:** The codebase is a **strong foundation** for Realwave 2.0’s high-performance native desktop client—especially for multi-camera live view, playback, agent/analytics overlays, and product branding. It is **not** a full open VMS stack: the proprietary media server is outside this tree. Success depends on accepting Qt/C++ complexity, Meta/Witness protocol coupling, and a deliberate extension strategy (branding packages, client integrations, overlays, QML panels) rather than rewriting the media core.

| Dimension | Assessment |
|-----------|------------|
| Fit for multi-view native VMS client | Excellent |
| Fit for Realwave branding | Excellent (customization packages) |
| Fit for agent/model overlays | Excellent (existing overlay stack) |
| Fit for model comparison UI | Good (extend layout + panels) |
| Effort to ramp a team | High (large, hybrid UI, Conan/CMake) |
| License (MPL 2.0) | Commercially workable with file-level obligations |

---

## 2. Repository Overview & Purpose

### What this tree provides

- **Desktop Client** — Windows, Linux, and macOS native VMS client  
- **Mobile Client** — QML-based Android/iOS client (secondary for Realwave desktop focus)  
- **Shared client core** — media binding, system context, timeline helpers, skinning  
- **VMS domain libraries** — API types, common resources, rules, WebRTC, media player  
- **Platform libraries** — networking, utilities, codec/RTP, branding  
- **Server Plugin SDK + samples** — analytics/device/storage plugin examples (server-side)  
- **Distribution tooling** — WiX, deb, dmg, packaging scripts  

### What it does not provide

- A complete open-source **VMS Server** media engine and recording stack  
- Full parity with every proprietary Network Optix integration  

### License posture

Most source is under **Mozilla Public License 2.0 (MPL 2.0)**. MPL is file-level copyleft: modified MPL-covered files must remain available under MPL when binaries are distributed; proprietary code can coexist in separate files. Third-party components keep their own licenses. See `licenses/` and the root README Origin & License section.

### Architectural layering (conceptual)

```
┌─────────────────────────────────────────────────────────────┐
│  Desktop UI (Widgets + QGraphicsView + QML chrome)          │
├─────────────────────────────────────────────────────────────┤
│  Workbench / layouts / timeline / resource widgets          │
├─────────────────────────────────────────────────────────────┤
│  nx_media (Player, decoders, HW accel) + client_core        │
├─────────────────────────────────────────────────────────────┤
│  nx_vms_common / nx_vms_api / appserver2 (protocol & model) │
├─────────────────────────────────────────────────────────────┤
│  nx_network / nx_rtp / nx_codec / nx_utils / nx_branding     │
└─────────────────────────────────────────────────────────────┘
         ▲
         │  connects to Nx-compatible Server / Cloud
```

---

## 3. Top-Level Directory Structure

| Path | Purpose |
|------|---------|
| **`vms/`** | Product surface: clients, VMS libraries, distribution, server SDK/samples |
| **`vms/client/`** | Desktop, mobile, WASM clients; launchers; shared client libraries |
| **`vms/client/desktop_client/`** | Thin `main()` entry for the desktop executable |
| **`vms/client/nx_vms_client_desktop/`** | Full desktop application (largest UI surface) |
| **`vms/client/nx_vms_client_core/`** | Shared client logic used by desktop and mobile |
| **`vms/client/mobile_client/`** | Mobile client (QML-first) |
| **`vms/libs/`** | VMS-domain libraries (`nx_media`, `nx_vms_common`, `nx_sdk`, rules, API, …) |
| **`vms/server/`** | OpenAPI specs, plugin SDK, sample plugins (not a full server binary) |
| **`vms/distribution/`** | Installers and package recipes (WiX, deb, dmg, mobile) |
| **`libs/`** | Cross-cutting libraries (network, utils, codec, RTP, branding, reflect, …) |
| **`artifacts/`** | Vendored third-party sources (e.g. `nx_kit`, quazip, qtkeychain, udt) |
| **`dependencies/`** | CMake wrappers that build selected artifacts |
| **`cloud/`** | Cloud DB, OAuth, and related client libraries |
| **`cmake/`** | Toolchains, Conan integration, Qt helpers, customization, distribution |
| **`conanfile.py`**, **`conan_profiles/`** | Conan 2 dependency graph and target profiles |
| **`build_utils/`** | Packaging, signing, Ninja tooling, customization pack scripts |
| **`build.sh` / `build.bat`** | Quick-start configure + build wrappers |
| **`build.md`** | Authoritative build environment documentation |
| **`licenses/`** | License text collection |

### Desktop client internals (high-traffic areas)

```
vms/client/nx_vms_client_desktop/
  src/ui/workbench/          # Multi-view layout orchestration
  src/ui/graphics/           # Scene, items, overlays, OpenGL helpers
  src/camera/                # Cam display / resource display
  src/nx/vms/client/desktop/ # Modern namespaced modules (analytics, jsapi, …)
  qml/Nx/                    # QML UI modules (Timeline, Layout, Analytics, …)
  shaders/                   # Video presentation shaders
```

---

## 4. Build System (CMake + Conan + Ninja)

### Stack

| Component | Role |
|-----------|------|
| **CMake ≥ 3.31** | Project definition, targets, toolchains |
| **Ninja** | Primary build backend |
| **Conan 2** | Binary/source dependencies (Qt, FFmpeg, Boost, OpenSSL, …) |
| **Python 3.8+** | Configure helpers, packaging, customization unpack |

Tool versions are pinned in `requirements.txt` (e.g. `conan==2.30.0`, `cmake==3.31.10`, `ninja==1.10.2`).

### Typical workflow

```bash
# From repository root (Linux/macOS)
./build.sh                                    # Developer Debug build
./build.sh -DdeveloperBuild=OFF               # Release + distribution artifacts
./build.sh -DcustomizationPackageFile=x.zip   # Branded build
./build.sh -DtargetDevice=macos_arm64         # Target selection
```

- **Out-of-source build directory:** sibling `*-build/` (e.g. `nx_open-build/`)  
- **Binaries:** `<build>/bin/`  
- **Packages:** `<build>/distrib/` (when enabled)  
- **Windows:** run generated `activate_run.bat` before launching so PATH includes Conan deps  
- **Cache tip:** set `NX_CONAN_DOWNLOAD_CACHE` to avoid re-downloading packages on clean builds  

### Key CMake options (open-source tree)

Defined under `cmake/open_source/vms_parts.cmake` and related modules:

- `withDesktopClient`, `withMobileClient`  
- `withDistributions`, `withTests`, `withSdk`  
- `developerBuild` (Debug defaults, lighter packaging)  
- `customizationPackageFile` (branding zip)  
- `targetDevice` (e.g. `linux_x64`, `macos_arm64`, `windows_x64`)  

### Practical implications for Realwave

- First configure is **heavy** (Conan + Qt 6.11 + FFmpeg + toolchains).  
- Incremental Ninja builds are workable after the initial generate.  
- CI and developer machines need reliable access to the configured Conan remote/artifactory (or a populated download cache).  
- Branding should be treated as a **build input** (customization package), not only as runtime theming.

---

## 5. Core Video Pipeline (decode, live view, multi-view, timeline)

The pipeline separates **transport/packets**, **decode/play**, and **scene presentation**.

### 5.1 Decode and playback

| Concern | Location |
|---------|----------|
| Media player facade | `vms/libs/nx_media/` — `nx::media::Player` |
| Seamless A/V decoders | `seamless_video_decoder.*`, `seamless_audio_decoder.*` |
| Decoder registration | `video_decoder_registry.*`, `decoder_registrar.*` |
| Software / FFmpeg decode | `ffmpeg_video_decoder.*`, `ffmpeg_audio_decoder.*` |
| Hardware decode bridge | `ffmpeg_hw_video_decoder.*` |
| Platform HW APIs | `vms/libs/nx_media/src/nx/media/ffmpeg/` — VideoToolbox (macOS), VAAPI (Linux), D3D11/12 (Windows), MediaCodec (Android), Vulkan helpers |
| HW accel type selection | `hardware_acceleration_type.*` (none / quickSync / nvidia / ffmpeg) |
| Packets & codec primitives | `libs/nx_media_core/`, `libs/nx_codec/`, `libs/nx_rtp/` |
| Domain media / RTSP / transcoding helpers | `vms/libs/nx_vms_common/` |

`nx::media::Player` is a QObject facade with position, speed, playback state, and `QVideoSink` integration—usable from C++ and QML.

### 5.2 Live view and multi-view layout

| Concern | Location |
|---------|----------|
| Camera / file media tile | `ui/graphics/items/resource/media_resource_widget.*` (`QnMediaResourceWidget`) |
| Base resource widget | `resource_widget.*` |
| Frame → GPU upload / render | `resource_widget_renderer.*`, `decodedpicturetoopengluploader.*` |
| Display orchestration | `camera/cam_display.*`, `camera/resource_display.*` |
| Layout model & grid | `ui/workbench/workbench_layout.*`, `workbench_grid_mapper.*` |
| Scene + view binding | `ui/workbench/workbench_display.*` |
| Layout chrome (QML) | `qml/Nx/Layout/`, `qml/Nx/MainScene/` |
| Shaders | `vms/client/nx_vms_client_desktop/shaders/` |

**Design pattern:** Desktop multi-view is centered on **Qt Graphics View**. Each camera is a graphics item/widget with a stack of overlays (status, analytics figures, ROI, HUD, etc.), arranged by the workbench layout system.

### 5.3 Timeline and navigation

| Concern | Location |
|---------|----------|
| Primary time slider (graphics) | `ui/graphics/items/controls/time_slider.*` |
| Workbench timeline panel | `nx/vms/client/desktop/workbench/timeline/`, `timeline_workbench_panel.*` |
| Multi-item time sync / navigation | `ui/workbench/workbench_navigator.*` |
| QML timeline UI | `qml/Nx/Items/Timeline.qml`, `qml/Nx/Timeline/` |
| Shared timeline data helpers | `nx_vms_client_core/.../timeline/` |

### 5.4 Analytics / figure overlays (relevant to agents)

- `AnalyticsOverlayWidget` — draws object figures/areas on video  
- `WidgetAnalyticsController` — ties analytics metadata to the media widget  
- Additional overlays on `QnMediaResourceWidget`: ROI, blur masks, watermarks, I/O module, hotspots, audio spectrum, status  

**Implication:** Agent bounding boxes and model outputs should plug into this overlay layer rather than inventing a parallel video surface.

---

## 6. UI Architecture (Qt Widgets, QGraphicsView, QML)

The desktop client is a **hybrid Qt 6** application (Qt **6.11.1** via Conan).

| Layer | Technology | Typical use |
|-------|------------|-------------|
| Shell, dialogs, settings, property pages | **Qt Widgets** (+ `.ui` forms) | Administration, configuration |
| Multi-view video scene | **QGraphicsView / QGraphicsWidget** | Live tiles, instruments, GPU-backed items |
| Chrome & modern panels | **QML** (`qml/Nx/…`) | Timeline chrome, right panel, welcome, rules, analytics filters, layout helpers |
| Mobile | **QML-first** | Full mobile UX |

### Scale indicators (desktop)

- Large C++ surface under `nx_vms_client_desktop/src` (on the order of thousands of headers/sources)  
- Hundreds of QML files under `qml/Nx/`  
- Significant Graphics View usage for the operational video workspace  

### Guidance for new UI

| Feature type | Preferred surface |
|--------------|-------------------|
| Per-frame / per-tile drawing (boxes, heatmaps) | Graphics overlays / `IOverlayPainter` |
| Operator dashboards, comparison panels, settings | QML panels or Widgets dialogs |
| Lightweight product tooling | WebEngine page + JS API (see §7) |
| Multi-camera arrangement | Workbench layout model |

Expect cross-boundary work: a “simple” multi-view feature often touches C++ scene code, not only QML.

---

## 7. Key Extension & Customization Points (Realwave fork)

Ordered by practical value for Realwave 2.0.

### 7.1 Branding and product identity (first-class)

- **Customization package** (zip): company name, product name, colors, logos, EULA, cloud host, install paths, skin selection  
- Build flag: `-DcustomizationPackageFile=<path>`  
- Runtime/API surface: `libs/nx_branding/` (`nx::branding::*`, QML proxy)  
- Assets: skins under client core/desktop resources  

**Important:** Customization **id** must remain compatible with the target Server configuration for successful connection.

### 7.2 Desktop integrations (best in-process extension seam)

`vms/client/nx_vms_client_desktop/src/nx/vms/client/desktop/integrations/`:

| Interface | Capability |
|-----------|------------|
| **`IOverlayPainter`** | Paint after video frame on `QnMediaResourceWidget` |
| **`IMenuActionFactory`** | Register context-menu actions |
| **`IServerApiProcessor`** | Hook when EC/server connection is established |

Existing integration areas (reference patterns): `c2p`, `nvr`, `profile_g`.

**Recommended for:** agent overlays, Realwave-specific commands, connection-time wiring.

### 7.3 Analytics overlay and event search stack

- Figure overlays: `AnalyticsOverlayWidget`, controllers under desktop `ui/graphics`  
- Search/list UX: `event_search/` models and widgets; QML under `qml/Nx/Analytics/`  
- Server-originated analytics metadata displayed by the client; client-side inference can feed the same visual path  

**Recommended for:** multi-model comparison boxes, track IDs, confidence labels on live tiles.

### 7.4 In-client JavaScript API (WebEngine widgets)

`jsapi/` exposes globals such as `vms.resources`, `vms.tabs`, `vms.tab`, `vms.auth`, logging, and signals. Initialization via `window.vmsApiInit`.

**Recommended for:** rapidly iterated dashboards, configuration UIs, or comparison boards hosted as web content inside the client—without a full C++ cycle for every UI tweak.

### 7.5 Server Plugin SDK (when controlling server-side agents)

- Headers and docs: `vms/libs/nx_sdk/`  
- Samples: `vms/server/plugins/analytics/` (`sample_analytics_plugin`, stubs, etc.)  
- Plugins load in the **Server** process; the client consumes metadata/events  

**Recommended for:** Realwave analytics engines deployed with the VMS server, not for pure desktop-only experiments.

### 7.6 Workbench, layout, and decoder extension

- Layout/item model and handlers under `ui/workbench/`  
- Optional alternate decoders via `VideoDecoderRegistry` if specialized decode paths are required  

### 7.7 Extension strategy summary for Realwave

| Goal | Prefer |
|------|--------|
| Realwave look & install identity | Customization package + `nx_branding` |
| Agent boxes on live video | `IOverlayPainter` and/or `AnalyticsOverlayWidget` |
| Model A vs B comparison UI | Dual (or multi) layout items + QML/Widgets panel |
| Fast internal tools | WebEngine + JS API |
| Server-side detection products | `nx_sdk` analytics plugins |

---

## 8. Notable Internal and Third-Party Libraries

### Internal libraries (high importance)

| Library | Role |
|---------|------|
| **`nx_utils`** | Foundational utilities (logging patterns, UUID, threading helpers, etc.) |
| **`nx_network`** | Large networking stack (HTTP, sockets, TLS-related usage) |
| **`nx_media`** | Client media player and decoder orchestration |
| **`nx_media_core` / `nx_codec` / `nx_rtp`** | Packets, codecs, RTP |
| **`nx_vms_common`** | Shared VMS domain model and media helpers |
| **`nx_vms_api`** | Protocol/API data structures |
| **`nx_vms_rules`** | Event rules (client-visible) |
| **`nx_sdk`** | Server plugin ABI |
| **`nx_branding`** | Branding facade generated from customization |
| **`nx_reflect` / `nx_fusion`** | Serialization / reflection support |
| **`appserver2`** | EC/transaction client protocol pieces |
| **`nx_webrtc`** | WebRTC support |
| **`nx_kit`** (`artifacts/nx_kit`) | Lightweight ini-config, debug utilities, json11 |

### Third-party (Conan and vendored; representative)

| Dependency | Role |
|------------|------|
| **Qt 6.11** | UI, QML, multimedia sink integration |
| **FFmpeg** | Decode/transcode foundation |
| **Boost** | Headers/utilities |
| **OpenSSL** | Crypto/TLS |
| **Crashpad** | Crash reporting handler |
| **protobuf / gRPC / abseil** | RPC and serialization tooling (as required by tree) |
| **OpenAL**, Speex, ogg/vorbis | Audio |
| Platform HW stacks | CUDA (where used), Intel Media SDK (Windows), libva, DirectX |
| Vendored | quazip, qtkeychain, qthttpserver, udt, bytetrack, googletest, coturn sources, etc. |

---

## 9. Strengths and Risks of Using This Codebase as a Foundation

### Strengths

1. **Production multi-view VMS client** — layouts, timeline, bookmarks, videowall-oriented widgets, and operational workflows already exist.  
2. **Hardware-accelerated decode** across major desktop platforms with software fallback.  
3. **Clear layering** between media (`nx_media`), presentation (resource widgets), and layout (workbench).  
4. **First-class branding** suitable for a commercial product identity (Realwave).  
5. **Real extension seams** — integrations, analytics overlays, JS API, server plugin SDK.  
6. **Cross-platform** desktop targets; mobile tree available if needed later.  
7. **MPL 2.0** is generally acceptable for commercial forks when compliance is managed.

### Risks and costs

1. **Size and complexity** — large C++/Qt surface; multi-week ramp for strong engineers.  
2. **Hybrid UI** — Widgets + Graphics View + QML increases design and debugging cost.  
3. **Build system weight** — Conan, artifactory/cache, and Qt/FFmpeg make onboarding and CI non-trivial.  
4. **Server not open** — client speaks Nx-compatible protocols; owning a fully independent closed stack requires a separate server strategy.  
5. **Customization coupling** — branding packages affect more than cosmetics (ids, cloud host, compatibility).  
6. **Upstream drift** — long-term health requires a merge strategy from `networkoptix/nx_open`.  
7. **Plugin ABI discipline** — server plugins must follow SDK dynamic-library rules carefully (documented in `nx_sdk`).

---

## 10. Suitability Assessment for Realwave 2.0

| Realwave objective | Suitability | Notes |
|--------------------|-------------|-------|
| High-performance native multi-camera client | **Excellent** | Core product strength of this tree |
| Realwave branding & packaging | **Excellent** | Customization packages + `nx_branding` |
| Agent / analytics overlays on live video | **Excellent** | Overlay widgets + `IOverlayPainter` |
| Model comparison UI (operator-facing) | **Good** | Build with layouts + panels; not a built-in A/B product feature |
| Timeline playback & investigation workflows | **Excellent** | Mature timeline/navigator stack |
| Fully independent VMS (own server + protocol) | **Incomplete alone** | Needs server/protocol strategy beyond this repo |
| Minimal single-stream player only | **Overkill** | Paying for full VMS client complexity |

### Verdict

For Realwave 2.0’s intended **native, multi-view, HW-accelerated desktop client** with branding and AI/agent visualization, this repository is a **recommended foundation**. The highest ROI path is **extend, don’t rewrite**: keep `nx_media` and the workbench, invest in branding, integrations, overlays, and targeted QML/Widget UX for Realwave workflows.

---

## 11. Recommended First Steps for Extending the Client

### Phase 0 — Engineering baseline

1. Establish reproducible builds on primary targets (e.g. macOS arm64, Windows x64, Linux x64).  
2. Configure `NX_CONAN_DOWNLOAD_CACHE` and document CI cache strategy.  
3. Produce a **Realwave customization package** and verify branded Debug/Release builds.  
4. Confirm connection compatibility with the target Server/cloud environment (customization id).  

### Phase 1 — Product identity

1. Wire company/product strings, colors, icons, and installer naming through the customization package.  
2. Audit `nx::branding` call sites for residual upstream naming in UI copy.  
3. Align install paths, URI schemes, and support links with Realwave operations.  

### Phase 2 — Agent visualization MVP

1. Implement a desktop **integration** registering `IOverlayPainter` (or feeding `AnalyticsOverlayWidget`).  
2. Define a stable in-process message format for detections (track id, label, confidence, normalized bbox).  
3. Validate performance with multi-view layouts (N concurrent tiles) before expanding UI.  

### Phase 3 — Model comparison UX

1. Use workbench multi-item layouts for side-by-side streams or dual inference views.  
2. Add a Realwave QML or Widgets panel for model selection, metrics, and legend.  
3. Optionally prototype the panel as a WebEngine widget via the JS API for faster iteration.  

### Phase 4 — Process and upstream hygiene

1. Keep `upstream` remote on `networkoptix/nx_open`; merge or cherry-pick on a schedule.  
2. Separate commits: upstream merges vs Realwave features.  
3. Track MPL obligations for any modified covered files in distributed binaries.  

### Areas to avoid early

- Rewriting the decode pipeline or replacing FFmpeg/HW paths without a measured need  
- Bypassing Graphics View with a parallel full-screen video stack for the main multi-view  
- Tight coupling of Realwave features to generated Conan build trees (keep sources and packaging clean)

---

## Appendix A — Quick path map for implementers

| Task | Start here |
|------|------------|
| Entry point | `vms/client/desktop_client/src/main.cpp` → `nx::vms::client::desktop::runApplication` |
| Media player | `vms/libs/nx_media/src/nx/media/media_player.*` |
| Live tile widget | `.../ui/graphics/items/resource/media_resource_widget.*` |
| Multi-view | `.../ui/workbench/workbench_*. *` |
| Timeline | `.../workbench/timeline/`, `time_slider.*`, `qml/Nx/Items/Timeline.qml` |
| Overlay extension | `integrations/interfaces.h` (`IOverlayPainter`) |
| Branding | `libs/nx_branding/`, customization package + `build.md` |
| Build docs | `build.md`, `readme.md` / root README |

## Appendix B — Related documents

| Document | Description |
|----------|-------------|
| Root **README** | Fork purpose, origin & license summary |
| **`build.md`** | Build environment and procedures |
| **`cpp_coding_style.md`** | Upstream C++ style expectations |
| **`vms/libs/nx_sdk/`** | Server plugin SDK docs and headers |
| **`jsapi/readme.md`** | In-client JavaScript API overview |

---

*This assessment is based on static review of the open-source tree structure and key modules. It should be updated as Realwave-specific modules are introduced and as upstream `nx_open` evolves.*
