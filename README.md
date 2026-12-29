<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/Hakim782/dusk-panel"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Hakim782/dusk-panel/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Hakim782/dusk-panel/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="Hakim782/dusk-panel star, fork and clone history" src="https://opensourceads.com/api/widget/Hakim782/dusk-panel/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/Hakim782/dusk-panel"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Hakim782/dusk-panel/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Hakim782/dusk-panel/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="Hakim782/dusk-panel sponsor" src="https://opensourceads.com/api/widget/Hakim782/dusk-panel/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Hakim782/dusk-panel/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Hakim782/dusk-panel/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/Hakim782/dusk-panel/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">dusk-panel</h1>

<p align="center">A Home Assistant dashboard theme and Bubble Card module set for a personal, Sections-based home panel.</p>

<p align="center"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Hakim782/dusk-panel?style=social"> <img alt="Last commit" src="https://img.shields.io/github/last-commit/Hakim782/dusk-panel"> <img alt="Open issues" src="https://img.shields.io/github/issues/Hakim782/dusk-panel"> <img alt="Top language" src="https://img.shields.io/github/languages/top/Hakim782/dusk-panel"></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/v3/hero-dark.webp">
  <img alt="dusk-panel shown on three phones: the home view, the music pop-up and the TV remote" src="images/v3/hero-light.webp">
</picture>

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

dusk-panel is a set of YAML files for a personal Home Assistant dashboard. It bundles a color theme, a font setup, reusable Bubble Card modules and ready-made cards and pop-ups for the home view, rooms, climate, lights, music, TV, vacuum and server.

The content is a mirror of the upstream project [hazymorning/origami](https://github.com/hazymorning/origami), version 3.1. The upstream author describes that release as essentially complete, with no further updates planned. Treat the files as examples to adapt to your own home.

## What it does

The panel is built from parts that you copy into Home Assistant:

- A theme in `themes/origami.yaml` that sets colors, sizes and shadows for light and dark mode.
- Montserrat as the dashboard font, loaded either from Google Fonts or from your own Home Assistant `www` folder.
- Bubble Card modules in `bubble_card/modules/`, which provide the building blocks used by the cards.
- Dashboard cards and pop-ups in `dashboard/`, each with its own README.

Each part lists the modules, helpers or scripts it needs next to the card. Check the part's README before you install it.

## Features

- **Home view** with a greeting, a weather card, favorites, rooms, a climate table and a navigation bar.
- **Weather card** that changes its landscape with the weather, with separate light and dark artwork under `dashboard/weather/diorama/`, and a house illustration in `dashboard/weather/house/`.
- **Room pop-ups** for the living room, kitchen, bathroom and office, built from media, lights, climate and plug blocks.
- **Climate pop-up** with windows, heating and a per-room table.
- **Specialized pop-ups** for lights, music, TV, fan, vacuum, server and favorites.
- **Menu** that hides the Home Assistant header and can show a menu in its place. This requires the Origami Header card.
- **Module set** covering base, button, climate, fan, graph, header, media, pop-up, slider, table and tiles.
- **Sections-friendly layout** that stacks on phones and places sections side by side on wider screens.

<details>
<summary><b>Full list of dashboard parts</b></summary>

| Part | Location | Purpose |
| --- | --- | --- |
| Greeting | [`dashboard/greeting`](dashboard/greeting/README.md) | Time-of-day greeting, next event, alerts |
| Weather | [`dashboard/weather`](dashboard/weather/README.md) | Weather landscape and multi-day forecast |
| Favorites | [`dashboard/favorites`](dashboard/favorites/README.md) | Shortcuts and running timers or devices |
| Favorites list | [`dashboard/favorites-list`](dashboard/favorites-list/README.md) | Pop-up with the favorites list |
| Rooms | [`dashboard/rooms`](dashboard/rooms/README.md) | Room status and entry to room pop-ups |
| Room | [`dashboard/room`](dashboard/room/README.md) | Room pop-up built from blocks |
| Climate table | [`dashboard/climate-table`](dashboard/climate-table/README.md) | All rooms side by side |
| Climate | [`dashboard/climate`](dashboard/climate/README.md) | Home climate pop-up |
| Lights | [`dashboard/lights`](dashboard/lights/README.md) | Lights pop-up |
| Music | [`dashboard/music`](dashboard/music/README.md) | Music pop-up, playback and speaker groups |
| TV | [`dashboard/tv`](dashboard/tv/README.md) | TV pop-up and volume control |
| Fan | [`dashboard/fan`](dashboard/fan/README.md) | Fan pop-up and timer |
| Vacuum | [`dashboard/vacuum`](dashboard/vacuum/README.md) | Vacuum pop-up, bin and empty-bin controls |
| Server | [`dashboard/server`](dashboard/server/README.md) | Server pop-up |
| Navigation bar | [`dashboard/navigation-bar`](dashboard/navigation-bar/README.md) | Bottom bar with the most used pop-ups |
| Menu | [`dashboard/menu`](dashboard/menu/README.md) | Header replacement menu |

</details>

## Quick start / Installation

You need Home Assistant with Bubble Card 3.4 or later and Bubble Card Tools, which Bubble Card uses to add modules. Install both from the Marketplace, or update them if they are already installed. Bubble Card is by Clooos.

**1. Enable the themes folder.** If themes do not load yet, add this to `configuration.yaml` and restart Home Assistant. If `frontend:` already exists, add only the `themes` line under it.

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

**2. Install the theme.** Copy the contents of [`themes/origami.yaml`](themes/origami.yaml) into your Home Assistant `themes` folder, or add the repository from the Marketplace with **Add from link** using `Hakim782/dusk-panel`, then select **Install**.

**3. Select the theme.** In your user profile, choose **Origami** under **Theme**. The theme and the weather card follow the device's light or dark mode unless you pick **Light** or **Dark**.

**4. Add the font.** Either add a Stylesheet resource for Montserrat weights 500 and 700 from Google Fonts, or copy the [`www/fonts`](www/fonts) folder to `/config/www/fonts` and use `/local/fonts/montserrat.css` as the resource URL. The font files are licensed under the terms in [`www/fonts/OFL.txt`](www/fonts/OFL.txt).

**5. Add modules.** Copy the modules you need from [`bubble_card/modules`](bubble_card/modules), or copy the whole folder to `/config/bubble_card/modules` and reload the page. Start with `origami_base.yaml`, since every other module depends on it. The [module reference](bubble_card/README.md) lists every module's options.

## Usage

To add a card or pop-up, edit the dashboard, select **Add card**, choose **Manual**, paste the file's contents and save.

A pop-up stays hidden until a button opens it. Set the button's **Navigate** target to the pop-up's hash, for example `#popup_server`. The button and the pop-up must be in the same view.

The parts are designed for a **Sections** view. On a tablet or computer, sections sit side by side. On a phone they stack. Use the view's **Max sections side by side** setting to control how many fit next to each other.

<details>
<summary><b>Example layout approach</b></summary>

Keep the phone layout's cards together in the first section. Place cards meant for wider screens in the following sections. Pop-ups open in the middle of a wider screen.

</details>

## Configuration

The theme is configured through the `frontend` block in `configuration.yaml`, shown in [Quick start](#quick-start--installation). Colors, sizes and shadows are defined in [`themes/origami.yaml`](themes/origami.yaml).

Each dashboard part is configured by editing its YAML file. Entity names, room names and device names in the examples are placeholders and need to match your own entities. The per-part README files describe the helpers, scripts and modules each part requires.

## Project structure

```text
.
├── bubble_card/
│   ├── README.md          # Module reference
│   └── modules/           # Reusable Bubble Card modules (origami_*.yaml)
├── dashboard/             # Cards and pop-ups, one folder per part
├── images/                # Screenshots used in the documentation
├── themes/
│   └── origami.yaml       # Theme definition
├── www/
│   └── fonts/             # Montserrat files and stylesheet
├── .github/
│   ├── bench/             # Image generation and comparison tooling
│   ├── scripts/           # check_rules.py
│   └── workflows/         # rules.yml and design.yml
├── AGENTS.md
├── CHANGELOG.md
├── LICENSE
└── hacs.json
```

## Development

The repository has no build step for the YAML files. To work on the screenshots and the bench tooling, install the Node dependencies from the lock file:

```bash
cd .github/bench
npm ci
```

Available scripts are listed in [`.github/bench/package.json`](.github/bench/package.json). The bench code is in [`bench.mjs`](.github/bench/bench.mjs) and [`compare.mjs`](.github/bench/compare.mjs).

The rules check is a Python script:

```bash
python .github/scripts/check_rules.py
```

Workflows that run on push are defined in [`.github/workflows/rules.yml`](.
