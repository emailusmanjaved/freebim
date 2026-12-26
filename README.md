<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/freebim-logo-on-dark.svg">
    <img src="docs/images/freebim-logo-on-light.svg" alt="FreeBIM" width="320">
  </picture>
</p>

FreeBIM is desktop BIM software for Windows and Linux with a free tier. Model a building, take its plans, sections and schedules from the model, and check its steel, concrete and masonry to Australian Standards. It is made by [TensorNode](https://tensornodehq.com/freebim/) in Perth, Western Australia.

**[Download](../../releases/latest)** · **[Plans and registration](https://tensornodehq.com/freebim/)** · **[Report a problem](../../issues/new/choose)**

![A steel frame in FreeBIM, coloured by how much of each member is used](docs/images/model-checks.png)

## What it does

- **Model:** walls, floors, roofs, doors, windows, stairs, rooms, beams, columns and footings on levels and grids.
- **Draw:** plans, sections, elevations, schedules and sheets, with automatic dimensions and tags, revisions and a drawing register.
- **Analyse:** 3D frames, first and second order, up to about 500 nodes.
- **Check:** steel to AS 4100, concrete beams, columns and pad footings to AS 3600, masonry to AS 3700. Timber follows the method of AS 1720.1 with strengths and factors you type.
- **Read a drawing:** trace a DXF or PDF floor plan into walls, openings and rooms.
- **Lay out:** arrays, beam systems, wall openings, reinforcing mesh sheets over a floor, area plans and colour schemes.
- **Exchange:** open IFC, DXF and DWG. Export IFC2x3, IFC4 and IFC4.3 with Pro or the student version.
- **Work with AI assistants:** a Model Context Protocol (MCP) server exposes the program's commands. An assistant cannot change the project open in the window until you allow it. **Chat with Agent** builds on a copy of your project from your words, a PDF or a picture, with your own key for an AI service or a model on your computer, and changes your project only when you press Apply.

![Chat with Agent: the plan it shows before it builds anything](docs/images/chat-plan.png)

## Free, Student and Pro

| | Free | Student | Pro |
|---|---|---|---|
| Modelling and checking tools on screen | All | All | All |
| Saving | Always | Always | Always |
| Model size | 100 building elements | Any | Any |
| Prints, PDFs and pictures | 10 a month, with a small FreeBIM line | No limit, marked not for construction | No limit, no line |
| Drawings read into the model | 10 a month | No limit | No limit |
| IFC, DXF and other exports | No | Yes | Yes |

A two-storey, four-bedroom house shell has about 85 building elements. Prices are on the [FreeBIM page](https://tensornodehq.com/freebim/).

## Install

**Windows 10 or 11 (64-bit)**

1. Download `FreeBIM-windows-x64.zip` from [Releases](../../releases/latest).
2. The programs are not code signed yet, so Windows may warn you. In PowerShell run `Get-FileHash FreeBIM-windows-x64.zip` and compare the result with the SHA-256 value in the release. If it differs, delete the file.
3. Right-click the zip, choose Properties, tick Unblock and choose OK. Then unzip it.
4. In the `FreeBIM` folder, right-click `install-freebim.ps1` and choose Run with PowerShell. It installs for your user only.
5. Start FreeBIM. If Windows says "Windows protected your PC", choose More info, then Run anyway.

**Linux (64-bit, glibc 2.39 or later: Ubuntu 24.04, Debian 13, Fedora 40)**

1. Download `FreeBIM-linux-x64.tar.gz` and compare `sha256sum FreeBIM-linux-x64.tar.gz` with the value in the release.
2. Unpack it with `tar -xzf FreeBIM-linux-x64.tar.gz` and start `FreeBIM/bin/freebim`.

Help: [tensornodehq.com/freebim/help](https://tensornodehq.com/freebim/help/). The same guides and a user manual are in the `docs` folder of the package.

## Know the limits

Results are indicative. **A qualified engineer must check every result and remains responsible for the design.**

- No plate, shell or dynamic analysis. Walls and slabs are not in the frame solver, and suspended slabs are not analysed.
- Load tables (AS/NZS 1170), timber span tables (AS 1684) and AS 4773 are not included.
- No timber connection checks.
- FreeBIM does not open `.rvt` files. Export to IFC first.
- Files for SAP2000, STAAD, SPACE GASS and OpenSees are written, but have not been opened in those programs yet.
- There is no macOS version.
- `LIMITS.md` in the package has the whole list. Read it before you rely on a result.

An item FreeBIM could not check is reported as "not checked", never as a pass.

## This repository

It holds the releases and the issue tracker. Issues are public: do not attach a client's drawings or models. FreeBIM's own source code is not published here at present.

## Credits

FreeBIM is built on [BIMCraft](https://github.com/IPedrax/BIMCraft) by IPedrax and the BIMCraft contributors, used under the [MIT](BIMCRAFT-LICENSE-MIT) and [Apache 2.0](BIMCRAFT-LICENSE-APACHE) licences. FreeBIM is a separate product and is not endorsed by them. Each package has the full third-party notices, and says where to get the source of the parts whose licences ask for it.

Autodesk and Revit are registered trademarks or trademarks of Autodesk, Inc. FreeBIM is not affiliated with or endorsed by Autodesk.
