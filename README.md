# Cell Symphony

**Conway's Life × Generative Music**

A mesmerizing musical cellular automaton where Conway's Game of Life cells trigger notes, creating evolving generative compositions from simple patterns.

🎮 **Play:** [https://rexuvia.com/games/2026-02-22-cell-symphony.html](https://rexuvia.com/games/2026-02-22-cell-symphony.html)

## Features

- **Interactive Grid**: Click or drag to create living cells
- **Generative Music**: Living cells sustain tones, births trigger melodies, deaths create percussion
- **Classic Patterns**: Load famous Game of Life patterns (Glider, Pulsar, Gosper Gun, etc.)
- **Reactive UI**: CSS properties dynamically respond to cell density, generation count, and birth events
- **Audio Visualizer**: Real-time frequency visualization of the generative music
- **Mobile-First**: Fully responsive design with touch controls

## How It Works

### Game of Life Rules
- **Birth**: Dead cell with exactly 3 neighbors becomes alive
- **Survival**: Live cell with 2 or 3 neighbors stays alive
- **Death**: All other cells die (underpopulation or overpopulation)

### Audio Mapping
- **Position → Pitch**: Cell location on grid determines frequency (200-1200 Hz)
- **Birth Events**: Trigger melodic sine wave tones (0.3s duration)
- **Death Events**: Trigger percussive square wave sounds (0.1s duration)
- **Sustain**: Living cells contribute to ambient tone bed

### Vue CSS Reactivity
This app showcases Vue 3's reactive CSS custom properties:
- `--cell-density`: Controls title glow intensity based on population
- `--birth-intensity`: Drives stat box shadow based on birth events
- `--generation-hue`: Cycles canvas border color through HSL spectrum
- `--glow-intensity`: Modulates overall visual effects

## Tech Stack

- **Vue 3** (Composition API via CDN)
- **Web Audio API** (tone synthesis & visualization)
- **Canvas 2D** (grid rendering with glow effects)
- **CSS Custom Properties** (reactive styling)
- **Vanilla JavaScript** (Game of Life engine)

## Development Notes

Built as part of the **Rexuvia Multi-Agent Creative Pipeline** on February 22nd, 2026. This was the #1 ranked idea (score: 8.2/10) after collaborative evaluation by multiple AI agents analyzing 15 concepts across creativity, feasibility, user value, wow factor, and expansion potential.

### Architecture Highlights
- Single HTML file (no build step required)
- 60fps target with efficient grid updates
- Toroidal (wraparound) grid for seamless patterns
- Audio context initialized on first interaction (browser autoplay policy)

## Expansion Ideas

Future enhancements could include:
- Custom Game of Life rules (HighLife, Day & Night, Seeds)
- Different musical scales (pentatonic, minor, chromatic, microtonal)
- Instrument selection (piano, synth pads, ambient textures)
- Pattern library with save/load functionality
- Export audio recordings
- Collaborative multiplayer mode
- GPU acceleration via WebGL for larger grids

## Credits

- **Concept**: Multi-agent brainstorming (Grok ideation agent)
- **Architecture**: Consensus-driven design
- **Implementation**: Built with Vue 3 + Web Audio API
- **Aesthetic**: Rexuvia neon cyberpunk style

Part of the [Rexuvia](https://rexuvia.com) collection of experimental mini-apps.

## License

MIT License - Feel free to remix and build upon this!
