# Luhyxi's Portfolio

A (better) portfolio built with Eleventy (11ty) static site generator.

## Tech Stack

- **Static Site Generator**: [Eleventy (11ty)](https://www.11ty.dev/) v3.1.2

## Project Info

**Author**: Luana Ritter
**Email**: luhyxi@gmail.com
**Website**: https://ritterlabs.dev/

## Getting Started

### Prerequisites

- Node.js >=18
- npm (comes with Node.js)

### Installation

```bash
# Install dependencies
npm install
```

### Development

```bash
# Start development server with hot reload
npm start
```

The site will be available at `http://localhost:8080`

### Build

```bash
# Build for production
npm run build
```

The output will be in the `_site` directory.

### Other Commands

```bash

# Debug mode (verbose logging)
npm run debug

# Debug with dev server
npm run debugstart

# Benchmark build performance
npm run benchmark
```

## Project Structure

```
portfolio/
├── _config/          # Configuration files
├── _data/            # Global data files
├── _includes/        # Nunjucks templates/layouts
├── _site/            # Build output (generated)
├── content/          # Source content (markdown files)
├── css/              # Stylesheets
├── public/           # Static assets (copied to output)
└── eleventy.config.js # Eleventy configuration
```

## License

MIT
