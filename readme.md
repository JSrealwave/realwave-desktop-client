# Realwave Desktop Client

High-performance native desktop client for **Realwave 2.0**, based on the Network Optix open-source Desktop Client.

This repository is a fork of the official [Network Optix `nx_open`](https://github.com/networkoptix/nx_open) project. We use it as the foundation for a branded, extended VMS client with Realwave-specific features (including analytics overlays, model comparison UI, and product branding).

## Origin & License

- **Upstream project:** [networkoptix/nx_open](https://github.com/networkoptix/nx_open) — Network Optix Meta Platform open-source components, primarily the VMS Desktop Client and related libraries.
- **License:** Source code in this repository is licensed under the [Mozilla Public License 2.0 (MPL 2.0)](https://www.mozilla.org/MPL/2.0/), unless a specific file or subdirectory states otherwise. License texts are available under [`licenses/`](licenses/).
- **Copyright:** Copyright in the original Network Optix code remains with Network Optix, Inc. and its contributors. Modifications and additions made in this fork are owned by their respective authors, subject to MPL 2.0.
- **MPL 2.0 obligations:** If you distribute binary builds that include modified MPL-covered files, you must make the corresponding source of those modified files available under MPL 2.0 (or a compatible license, as permitted by the MPL). Third-party components retain their own licenses; see upstream notices and the [`licenses/`](licenses/) directory.
- **Trademarks:** “Network Optix,” “Nx,” “Nx Witness,” “Nx Meta,” and related marks are trademarks of their respective owners. This project is not affiliated with or endorsed by Network Optix, Inc. “Realwave” branding applies only to this fork’s product identity.

For free and open-source software disclosures associated with the upstream project, see the [Network Optix open source software disclosure](https://meta.nxvms.com/content/libraries/).

## What this repository contains

| Area | Description |
|------|-------------|
| **Desktop Client** | Cross-platform native VMS client (Windows, Linux, macOS) |
| **Client core** | Shared media, layout, timeline, and system logic |
| **Media stack** | Decode/playback pipeline with hardware acceleration support |
| **Libraries** | Networking, VMS API types, branding, utilities, and more |
| **Plugin SDK samples** | Server-side analytics and related sample integrations |

The full proprietary VMS server is **not** part of this open-source tree. This fork focuses on the desktop client and its dependencies.

## Building

Build prerequisites and detailed instructions are documented in upstream-style docs:

- **[build.md](build.md)** — environment setup, Conan/CMake/Ninja workflow, customization packages, and platform notes
- Quick start (Linux/macOS): `./build.sh`
- Quick start (Windows): `build.bat`

Typical tools (versions pinned in `requirements.txt`):

- Python 3.8+
- CMake, Ninja, Conan 2 (install via `pip install -r requirements.txt`)
- Platform toolchain (Visual Studio 2022 / Xcode CLT / Linux build deps as described in `build.md`)

Optional branding for a Realwave (or other) customization package:

```bash
./build.sh -DcustomizationPackageFile=/path/to/customization.zip
```

## Roadmap (Realwave 2.0)

This fork will evolve the client for Realwave product needs, including:

- Realwave branding and packaging
- Agent / analytics overlay integration
- Model comparison and operator-facing UI extensions
- Performance and workflow improvements for native multi-view operation

## Contributing

This is a product fork. Changes should remain compatible with MPL 2.0 file-level obligations. Prefer clear commits that separate upstream merges from Realwave-specific work.

## Acknowledgments

Built on the excellent open-source work of [Network Optix](https://www.networkoptix.com/) and the contributors to [`nx_open`](https://github.com/networkoptix/nx_open).
