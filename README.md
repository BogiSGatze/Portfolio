# BOGI.OS

An interactive portfolio built as a small retro operating system. It opens on a 3D CRT computer and leads into a draggable desktop filled with projects, a terminal, music, games, and a few personal details.

[View the live site](https://portfolio-eight-zeta-48.vercel.app)

![BOGI.OS desktop](desktop.png)

## Try the demo

1. Open the live site and enter the desktop from the CRT intro.
2. Open **Projects** to see the case studies, or open **Terminal** to explore the command-driven interface.
3. Drag a window on desktop, then try the same project in a narrow viewport to see how the layout changes.

## About

I wanted the site to feel more like something you can explore than a conventional portfolio page. The result mixes early-web nostalgia, vaporwave colours, and desktop UI patterns with a modern React stack.

Highlights:

- Interactive 3D CRT intro built with React Three Fiber
- Draggable, focus-aware desktop windows
- Project browser and downloadable CV
- Terminal with custom commands
- GitHub activity, music, gallery, map, and games widgets
- Responsive layout with custom CRT and scanline effects

## Screenshots

| Intro | Desktop |
| --- | --- |
| ![3D intro screen](intro.png) | ![Interactive desktop](desktop.png) |

## Built with

- Next.js 16 and React 19
- TypeScript
- Three.js and React Three Fiber
- Zustand
- SCSS modules and Tailwind CSS

## Run locally

Use Node.js 20 (the version used by CI) and npm.

```bash
git clone https://github.com/BogiSGatze/Portfolio.git
cd Portfolio
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

To verify changes locally:

```bash
npm run lint
npm run build
```

Run `npm start` after a successful build to preview production locally. [GitHub Actions](https://github.com/BogiSGatze/Portfolio/actions/workflows/ci.yml) runs the production build on pull requests and pushes to `main`.

## Project layout

```text
src/
├── app/              # App Router pages
├── components/3d/    # CRT model and Three.js scene
├── components/desktop/
├── hooks/            # Window, terminal, clock, and drag logic
├── store/            # Shared Zustand state
└── styles/           # Desktop and component styles
```

## Contact

Find me on [GitHub](https://github.com/BogiSGatze).

## Asset credits

Third-party artwork, trademarks, media, and UI acknowledgements are documented
in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Verify the CRT model's
original source and redistribution terms before making the repository public.
