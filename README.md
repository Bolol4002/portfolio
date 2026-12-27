# Portfolio — Sayooj S

Personal portfolio for **Sayooj S**, Electronics & VLSI / hardware engineer.
A single-page site with a detail page per project, in a monochrome, all-monospace
"technical datasheet" style.

**Live:** https://bolol4002.github.io/portfolio/

No framework and no build step — plain HTML, CSS and JavaScript, served by GitHub Pages.

## Repository layout

```
.
├── docs/                  # the published site (GitHub Pages source, branch main)
│   ├── index.html         # single page: hero, about, skills, experience, projects, education, contact
│   ├── style.css          # the whole design system (light + dark tokens, layout, responsive rules)
│   ├── theme.js           # sets light/dark theme before first paint (no flash)
│   ├── main.js            # nav toggle, theme switch, scrollspy, project filter
│   ├── resume.pdf         # downloadable resume
│   ├── me.jpg             # portrait
│   ├── favicon.ico
│   ├── img/               # project figures (cards and detail pages)
│   └── projects/          # one detail page per project
├── template/              # older Gatsby starter kept for reference, not published
└── README.md
```

## Pages

| Section | Anchor | Content |
| --- | --- | --- |
| Hero | `#hero` | Name, role, links, quick facts |
| About | `#about` | Short bio and fact sheet |
| Skills | `#skills` | Languages, tools, concepts, domains |
| Experience | `#experience` | NRSC (ISRO) internship |
| Projects | `#projects` | 21 project cards with category filters |
| Education | `#education` | Degree and schooling |
| Contact | `#contact` | Email, LinkedIn, GitHub, resume |

## Projects

| Project | Category | Page |
| --- | --- | --- |
| LiDAR Live · Dashboard & DSM | LiDAR & Perception | `projects/lidar-dashboard.html` |
| PointPillars · CPU Inference | LiDAR & Perception | `projects/pointpillars-inference.html` |
| Configurable AI Acceleration | Processor / CPU | `projects/configurable-ai-acceleration.html` |
| 4-bit Accumulator · RTL→GDS | Physical Design | `projects/accumulator.html` |
| s-core · RISC-V CPU | Processor / CPU | `projects/s-core.html` |
| Valid/Ready Pipeline Stage | Processor / CPU | `projects/valid-ready-pipeline.html` |
| MIPS32 ISA Study | Processor / CPU | `projects/mips32.html` |
| UVM Verification · Adaptive Unit | Verification | `projects/adaptive-rtl-uvm.html` |
| Adaptive RTL Control Unit | Power & Analog | `projects/adaptive-rtl.html` |
| AMBA APB Memory Model | Protocols & Memory | `projects/apb-memory-model.html` |
| UART Serial Core | Protocols & Memory | `projects/uart.html` |
| Synchronous FIFO | Protocols & Memory | `projects/fifo.html` |
| Wishbone Master / Slave | Protocols & Memory | `projects/wishbone.html` |
| Fault-Tolerant ADC | Power & Analog | `projects/fault-tolerant-adc.html` |
| Buck Converter · LM2596S-ADJ | Power & Analog | `projects/buck-converter.html` |
| STM32 MCU Board · PCB Design | Power & Analog | `projects/stm32-pcb.html` |
| vlsi-agent · LLM Verification | Verification | `projects/vlsi-agent.html` |
| CPU Performance Analyzer | Tooling & Lab | `projects/cpu-analyzer.html` |
| CPU Log Parsing Toolkit | Tooling & Lab | `projects/cpu-log-parsing.html` |
| VLSI PD & Automation Lab | Tooling & Lab | `projects/vlsi-python-lab.html` |
| HLS Image-Processing Accelerator | Tooling & Lab | `projects/hls-lab.html` |

## Preview locally

```shell
python3 -m http.server 3000 --directory docs
# open http://localhost:3000
```

## Add a project

1. Put the figure in `docs/img/projects/` (or a sub-folder under `docs/img/`).
2. Copy an existing card (`<article class="proj" data-cat="...">`) in `docs/index.html`
   and edit the title, tags, description, links and image path.
3. Copy an existing page in `docs/projects/` to `<slug>.html` and edit its content.
   Keep the nav and footer unchanged so the styling and links stay consistent.
4. If the project needs a new filter, add a `<button class="filter-btn" data-filter="x">`
   to the filter row and use `data-cat="x"` on its cards.

## Design notes

- **Palette** — paper `#f4f2ed`, card `#f8f6f2`, ink `#14130f`, greys between them.
  No hue anywhere. All colour tokens live in `:root` in `docs/style.css`.
- **Dark theme** — the `DARK` / `LIGHT` button in the top bar switches theme on every page.
  Dark tokens live in `html[data-theme="dark"]` in `docs/style.css`. The choice is saved in
  `localStorage` under the key `theme`; first visit follows the system setting.
  `docs/theme.js` applies it before first paint, so the page does not flash.
- **Type** — Space Mono for display headings, JetBrains Mono for body and labels.
- **Imagery** — figures are rendered grayscale with a CSS filter, so screenshots
  and diagrams do not need to be recoloured by hand.
- **Extra classes** — `.reg` draws the small corner registration mark, `.dsec` styles
  a detail-page section, `.stat-box` is the monospace output block.

## Deploy

GitHub Pages serves the `docs/` folder from the `main` branch.
Push to `main` and the site rebuilds automatically.

## Contact

- Email — Sayoojsumesh1112@gmail.com
- GitHub — https://github.com/Bolol4002
- LinkedIn — https://www.linkedin.com/in/sayooj-s-7a8580285/
