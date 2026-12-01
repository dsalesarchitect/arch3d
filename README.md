# Arch3D

<div align="center">

**A cleanroom, modern BIM authoring application powered by a high-performance pure Rust engine.**

[![Rust 1.81+](https://img.shields.io/badge/Rust-1.81%2B-black?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org)
[![License: GPL-3.0-or-later](https://img.shields.io/badge/License-GPL--3.0--or--later-2563eb?style=flat-square)](LICENSE)
[![Schema: IFC4](https://img.shields.io/badge/Schema-IFC4_ISO_10303--21-0ea5e9?style=flat-square)](https://technical.buildingsmart.org/standards/ifc/)
[![buildingSMART Validation](https://img.shields.io/badge/buildingSMART_Validation-IFC4_RV1.2_Passed-16a34a?style=flat-square)](https://validate.buildingsmart.org/)
[![Web Studio](https://img.shields.io/badge/Web_Studio-Live_Preview-10b981?style=flat-square&logo=webassembly&logoColor=white)](https://dsalesarchitect.github.io/arch3d/)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?style=flat-square&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/dsalesarchitect)
[![PayPal](https://img.shields.io/badge/Donate-PayPal-00457c?style=flat-square&logo=paypal&logoColor=white)](https://www.paypal.com/ncp/payment/PXBTVNQLUWF66)
[![YouTube](https://img.shields.io/badge/YouTube-%40OpenSourceArchitecture-ff0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@OpenSourceArchitecture)

<br>

<a href="docs/reports/buildingsmart-ifc4-validation-report.pdf">
  <img src="docs/images/buildingsmart-ifc4-validated-badge.svg" alt="buildingSMART IFC4 ReferenceView V1.2 Validated — 0 Errors, 0 Warnings" width="540">
</a>

<br><br>

<img src="docs/images/arch3d-multi-view-light.png" alt="Arch3D Multi-Viewport Studio UI" width="100%">

<br><br>

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/arch3d-multi-view-dark.png" alt="Sheet Layout Desk" width="100%"><br>
      <sub><b>Sheet Layout Desk &amp; Titleblock</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/arch3d-roof-framing.png" alt="Parametric Roofs, PBR Materials & 3D Blocks" width="100%"><br>
      <sub><b>Parametric Roofs, PBR Materials &amp; 3D Blocks</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/arch3d-facade-detail.png" alt="Free Modeling Fillet & Push/Pull" width="100%"><br>
      <sub><b>Free Modeling Fillet, Push/Pull &amp; Libraries</b></sub>
    </td>
  </tr>
</table>

</div>

> [!WARNING]
> **Project Status: Active Development**
> Arch3D is currently in active alpha development and is **not yet ready for production construction drawings or contract documentation**. Features, analytical tools, viewport workflows, and data schemas are evolving rapidly. We welcome testing, feedback, bug reports, and openBIM modeling experimentation!

---

## Download (v0.2.0)

| Platform | Installer / Link | Notes |
| --- | --- | --- |
| **Windows 11 / 10 (64-bit)** | [Arch3D-0.2.0-x64.msi](https://github.com/dsalesarchitect/arch3d/releases/download/v0.2.0/Arch3D-0.2.0-x64.msi) · [Portable .zip](https://github.com/dsalesarchitect/arch3d/releases/download/v0.2.0/Arch3D-0.2.0-x64.zip) | Standard Windows 11/10 installer |
| **Linux (x64)** | [Arch3D-0.2.0-linux-x64.deb](https://github.com/dsalesarchitect/arch3d/releases/download/v0.2.0/Arch3D-0.2.0-linux-x64.deb) · [.tar.gz](https://github.com/dsalesarchitect/arch3d/releases/download/v0.2.0/Arch3D-0.2.0-linux-x64.tar.gz) | Ubuntu / Debian & generic Linux |
| **macOS (Universal)** | [Arch3D-0.2.0-macos-universal.dmg](https://github.com/dsalesarchitect/arch3d/releases/download/v0.2.0/Arch3D-0.2.0-macos-universal.dmg) | Apple Silicon (`arm64`) + Intel (`x86_64`) |
| **Web Studio (No Install)** | [Launch in Browser](https://dsalesarchitect.github.io/arch3d/app.html) | Runs directly in Chrome / Edge / Firefox |

---

## Highlights

Arch3D offers a streamlined, developer-friendly architectural and structural modeler that delivers the core power of modern BIM authoring with the speed, memory safety, and simplicity of Rust.

- **Rust Engine**: Modular, dependency-light analytical geometry kernel and spatial document model.
- **Modern Ribbon Interface**: Intuitive top ribbon organized into **Architecture**, **Structure**, **Site**, **Free Modeling**, **Annotation**, **Modify**, **Manage**, and **Insert** panels.
- **Single Source of Truth**: All views—**Floor Plans**, **Reflected Ceiling Plans (RCP)**, **Building Elevations (N, S, E, W)**, **Building Sections**, **3D Axonometric/Perspective**, and **Detail Callouts**—are dynamically projected in real-time from a single central 3D building model.
- **Standard 1:1 Scale**: Every element is modeled at real-world scale in millimetres (`mm`), with customizable view scale representation (1:1 up to 1:1000).
- **ISO 10303-21 IFC4 Standard File Format**: Full export and import support for buildingSMART IFC4 (`ReferenceView_V1.2`) schema (`IfcProject`, `IfcSite`, `IfcBuilding`, `IfcBuildingStorey`, `IfcWall`, `IfcColumn`, `IfcBeam`, `IfcSlab`, `IfcCovering`, `IfcDoor`, `IfcWindow`, `IfcCurtainWall`, `IfcRoof`, `IfcStair`, `IfcRamp`, `IfcRailing`, `IfcFooting`, `IfcPipeSegment`, `IfcExtrudedAreaSolid`, `IfcFacetedBrep`, `IfcProjectedCRS`, `IfcMapConversion`, `IfcRelAggregates`, and `IfcRelContainedInSpatialStructure`).
- **buildingSMART Validation Service Verified**: Exported IFC4 models pass all 4 active checks on [`validate.buildingsmart.org`](https://validate.buildingsmart.org/) (**STEP Syntax**, **IFC Schema**, **Normative IFC Rules**, and **Industry Practices**) with **0 errors and 0 warnings**—including pure-ASCII STEP encoding, manifold planar B-Reps, standard `Pset_*Common` property sets, and `IfcProjectedCRS` georeferencing.
- **CAD & Mesh Ingestion**: Reads `.dwg`/`.dxf` via `acadrust` and SketchUp `.skp` via `openskp` without proprietary SDKs.
- **Hardware GPU Viewport**: Direct OpenGL hardware depth-buffered rendering (`glow`) with 24-bit Z-buffer and 4x MSAA.
- **Live Sync & Interoperability**: glTF 2.0 Binary (`.glb`) export, WebGPU path tracing studio (`@meimu/mutracer`), and Blender Live Sync bidirectional socket bridge.
- **Zero-Install Web Studio**: Full WebAssembly client compiled with `wasm-bindgen` and deployable directly to GitHub Pages.

---

## Ribbon Tools & Modeling Suite

### 1. Architecture
- **Wall**: Architectural partition and exterior walls with real-time thickness and length feedback.
- **Door**: Hosted single-flush door with 90° swing arc, opening cutouts, and flip options.
- **Window**: Hosted fixed/casement window with sill lines, jambs, and glazing centerlines.
- **Column**: Architectural column with rectangular or circular profile.
- **Floor**: Floor slabs with polygonal boundary editing and layer thickness.
- **Ceiling**: Suspended acoustic tile and gypsum ceiling systems with customizable tile grids.

### 2. Structure
- **Structural Column**: Load-bearing concrete and steel column framing.
- **Beam**: Structural framing beams with start/end elevations and depth profiles.
- **Structural Wall**: Reinforced shear and foundation walls.
- **Structural Slab**: Ground foundation and suspended structural floor slabs.

### 3. Draw & Annotate
- **Detail Line**: 2D drafting lines (Thin, Medium, Wide, Hidden).
- **Dimension**: Aligned linear dimensions with witness lines, slash ticks, and measured text.
- **Grid**: Datum grid lines with circular bubble tags (1, 2, 3... / A, B, C...).

### 4. Modify
- **Select**: Pick elements to inspect or edit.
- **Move**: Two-point base and destination translation.
- **Rotate**: Interactive center and angle rotation.
- **Mirror**: Axis reflection across any two points.
- **Delete**: Instant deletion of selected elements with full Undo/Redo support.

### 5. Manage
- **Project Information**: Project name, project number, client, and address.
- **Levels Manager**: Add, adjust, and inspect building storeys and elevations.
- **Materials**: Concrete, Masonry Brick, Structural Steel, Glass, Drywall, and Timber.

### 6. Insert
- **Export IFC4**: Generates standard ISO 10303-21 `.ifc` physical files compatible with Revit, Solibri, BlenderBIM, and BIMcollab.
- **Import IFC4**: Reads standard IFC4 building storeys, walls, columns, and slabs.
- **Sample Model**: One-click generation of a complete 2-storey office building.

---

## Quick Start

### Download Desktop App
Download the latest Windows installer (`.msi`) or portable archive (`.zip`) from the [GitHub Releases](https://github.com/dsalesarchitect/arch3d/releases/latest) page.

### Windows Installer & Microsoft Defender SmartScreen Notice

> [!NOTE]
> **Windows Defender SmartScreen Notice**:
> Arch3D Windows installer and executable binaries are not yet digitally signed with a commercial Microsoft code-signing certificate.
>
> When installing or launching for the first time, Windows Defender SmartScreen may display:
> *"Windows protected your PC — Microsoft Defender SmartScreen prevented an unrecognized app from starting"*.
> - **To install/run:** Click **"More info"**, then click **"Run anyway"**.

### Web Studio (GitHub Pages)
Test live in your browser without installation: [https://dsalesarchitect.github.io/arch3d/](https://dsalesarchitect.github.io/arch3d/)

---

## BIM Level of Development (LOD) Specification

Arch3D aligns with the international **AIA G202 / BIMForum Level of Development (LOD)** industry specification:

| Level | Definition | Arch3D Implementation & Capabilities | Status |
| :--- | :--- | :--- | :--- |
| **LOD 100** | Conceptual Massing | Site boundary lot polygons, building pads, toposolids, massing volumes, gross floor area. | `Core Engine` |
| **LOD 200** | Schematic Assemblies | Parametric elements with live dimensions, datum grids, storeys, generic walls/slabs/doors/windows. | `Core Engine` |
| **LOD 300** | Specific Assemblies & Quantities | True 1:1 mm watertight 6-sided solid B-Reps, compound assemblies with thermal U-values, ISO 10303-21 IFC4 Psets. | `Active Baseline` |
| **LOD 350** | System Coordination & Interfaces | Mitered wall corners, beam-to-column analytical ray trimming, bay slab inner-face beam attachments, hosted curtain wall cutouts. | `Active Baseline` |
| **LOD 400** | Fabrication & Detailing | Automated 3D rebar cages, bar bending schedules, structural steel connection plates, bolts, CNC fabrication exports. | `Planned (Plugin)` |
| **LOD 500** | As-Built & Facility Management | Scan-to-BIM point cloud comparison, COBie facility management tabular data, IoT telemetry digital twin. | `Future Lifecycle` |

### Feature Readiness Matrix (v0.1.0)

#### 1. Validated Core Capabilities (Production-Ready)
- **3D Solid Geometry**: 18 core architectural/structural primitives with 1:1 mm analytical B-Rep solids and compound multi-layer assemblies.
- **Dynamic Multi-View Projections**: Single Source of Truth Floor Plans (1200mm cut plane), RCP, 4 Elevations, arbitrary Section cuts, and 3D Axonometric views.
- **GPU Hardware Viewport**: 24-bit depth testing with 4x MSAA, directional sunlight shading, and translucent glazing passes.
- **Open Industry Exchange**: buildingSMART IFC4 STEP export/import, AutoCAD DWG/DXF ingestion (`acadrust`), SketchUp SKP mesh ingestion (`openskp`), and glTF 2.0 Binary (`.glb`) export.
- **Interoperability & Sheets**: Bidirectional Blender Live Sync socket bridge, WebGPU Path Tracing Studio (`@meimu/mutracer`), multi-sheet layouts, and vector PDF export.
- **Snapping & Automation**: Full CAD snapping (Endpoint, Midpoint, Perpendicular, Center, Nearest, Ortho, Polar 15°/30°/45°), multi-storey replication, and automatic bay framing.

#### 2. In Active Development (Near-Term Pipeline)
- Automated cross-compilation pipeline for native macOS (Apple Silicon/Intel) and Linux desktop binaries (Windows x64 and WebAssembly are fully active).
- External dynamic `.wasm` runtime plugin sandboxing.
- Automated tabular Bill of Quantities (BOQ) CSV/Excel schedule export.

#### 3. Planned Lifecycle Milestones (LOD 400+ Roadmap)
- 3D structural rebar reinforcement cages (planned via structural plugin).
- Steel connection plates, cleats, and bolt assemblies.
- MEP (Mechanical, Electrical, Plumbing) duct and pipe routing.
- Multi-user real-time cloud worksharing / central file checkout.

---

## Community & Sponsorship

Arch3D is developed as open-source software for the global AEC community. Voluntary contributions, sponsorships, and channel memberships directly support independent CAD/BIM engine development, IFC4 certification testing, and native cross-platform builds.

| Channel | Direct Link | Purpose |
| :--- | :--- | :--- |
| **GitHub Sponsors** | [![GitHub Sponsors](https://img.shields.io/badge/Sponsor_on_GitHub-EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/dsalesarchitect) | Monthly sponsorships funding ongoing development & CI testing infrastructure |
| **PayPal Donation** | [![PayPal](https://img.shields.io/badge/Donate_with_PayPal-00457C?style=flat-square&logo=paypal&logoColor=white)](https://www.paypal.com/ncp/payment/PXBTVNQLUWF66) | Direct voluntary contribution for engine engineering & open standards |
| **YouTube Channel** | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@OpenSourceArchitecture) | Architectural BIM tutorials, dev logs, and feature walk-throughs |
| **YouTube Membership** | [![Join Member](https://img.shields.io/badge/Membership-Join-333333?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@OpenSourceArchitecture/join) | Community member perks and direct ongoing channel support |

---

## License

Arch3D is open-source software licensed under the **GNU General Public License v3.0 or later (GPL-3.0-or-later)** with the **Arch3D Commercial Plugin Exception** (see [LICENSE](LICENSE)).

- The core Arch3D application, its source code, and derivative works are protected under the GNU General Public License v3.0 or later.
- Under the **Arch3D Commercial Plugin Exception** (GNU GPLv3 Section 7), third-party and author plugins, modules, scripts, and add-ons communicating via the plugin API, WebAssembly interface, or socket/IPC bridges may be developed, distributed, and monetized under proprietary, commercial, or alternative terms without requiring the plugin itself to be open-sourced.

All issue reports and feature proposals must strictly adhere to our [Cleanroom & Intellectual Property Policy](CONTRIBUTING.md#cleanroom-architecture--intellectual-property-policy) (proprietary software screenshots and decompiled references are strictly prohibited). Note: Arch3D is not accepting external code contributions or Pull Requests at this time; please see [CONTRIBUTING.md](CONTRIBUTING.md).
