# Portfolio

My personal portfolio website: who I am, the technologies I work with, my projects and how to contact me.

It is a single responsive page with four sections: Home, About, Projects and Contacts. I write the components in JSX, and [Minista](https://minista.dev) turns them into static HTML and CSS, so no React code is sent to the browser.

The project is in development. The mobile menu is laid out, but its button does not open it yet.

## Tech stack

- [Minista](https://minista.dev): static site generator based on Vite
- JSX: components and layout
- SCSS: styles, with class names following [BEM](https://en.bem.info/methodology/)
- ESLint: JavaScript linting

## Getting started

You need [Node.js](https://nodejs.org) 20.19+ or 22.12+.

```bash
git clone https://github.com/vanyadzygman/portfolio.git
cd portfolio
npm install
npm run dev
```

Then open the address shown in the terminal, usually http://localhost:5173.

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Builds the site into `dist/` |
| `npm run preview` | Serves the built site locally |
| `npx eslint .` | Checks the `.js` files |

## Project structure

```text
public/          Files copied as is (favicon)
src/
├── assets/      Fonts, icons and images
├── components/  One folder per component: Name.jsx + Name.scss
├── layouts/     Shared <html> and <head> for every page
├── pages/       Site pages: index.jsx is the home page
└── styles/      Global styles, variables, mixins and media queries
vite.config.js   Minista, the "@" alias for src/ and SCSS settings
```

The production build uses `/portfolio/` as its base path, to match the GitHub Pages address. If you publish it under another path, change `base` in `vite.config.js`.

## Author

**Ivan Dzygman**

- GitHub: [@vanyadzygman](https://github.com/vanyadzygman)
- Email: [vanyadzygman@gmail.com](mailto:vanyadzygman@gmail.com)
- Telegram: [@vanyadzygman](https://t.me/vanyadzygman)

## License

[MIT](LICENSE)
