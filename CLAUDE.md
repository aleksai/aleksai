# CLAUDE.md - ALEKSAI Portfolio Website

## Project Overview

ALEKSAI (aleksai.dev) is a full-stack Node.js portfolio website showcasing digital engineering projects. Version 1.1.1.

## Tech Stack

- **Backend**: Node.js, Express.js, Nodemon
- **Frontend**: Vanilla JavaScript, p5.js (3D visualization)
- **Infrastructure**: Docker, Docker Compose
- **Integrations**: Telegram Bot API for chat

## Directory Structure

```
aleksai/
├── catalog/                 # Portfolio projects by year (2013-2024)
│   └── YYYY/NN NAME/       # Project folders with metadata
├── src/
│   ├── index.js            # Express server entry point
│   ├── config.js           # Environment config loader
│   ├── scanner.js          # Catalog processor script
│   ├── controllers/        # Route handlers
│   │   ├── portfolio.js    # Work page SSR
│   │   └── chat.js         # Telegram integration
│   └── public/             # Static assets
│       ├── index.html      # Home page
│       ├── portfolio/      # Portfolio pages
│       ├── developer/      # Developer bio page
│       ├── ru/             # Russian localization
│       ├── _js/            # Frontend scripts
│       ├── _css/           # Stylesheets
│       └── catalog*.json   # Generated catalog data
├── Dockerfile              # Production container
├── Dockerfile.dev          # Development container
└── docker-compose*.yml     # Compose configs
```

## Common Commands

```bash
# Development with Docker (hot-reload)
docker-compose -f docker-compose.dev.yml up

# Production
docker-compose up -d

# Process catalog (generates JSON, compresses images)
npm run scan

# Local development (requires config file)
NODE_ENV=dev npm start
```

## Catalog Project Structure

Each project in `/catalog/YYYY/NN NAME/` contains:
- `tags.txt` - Comma-separated tags (e.g., "Swift,iOS")
- `info.txt` - Key-value metadata (title, subtitle, description, urls)
- `info.ru.txt` - Russian localization (optional)
- `logo.png` - Project logo (color extracted automatically)
- `*.png/jpg/gif` - Project images (numbered 1.png, 2.png, etc.)

## URL Routing

- `/` - Home with p5.js 3D animation
- `/portfolio` - Project grid with filtering
- `/portfolio/YYYY-NN-NAME` - Individual project pages (SSR)
- `/developer` - Bio and chat form
- `/ru/*` - Russian versions

## Configuration

Config files are environment-specific and excluded from git:
- `src/config.dev.js`
- `src/config.production.js`

Required exports: `port`, `telegramToken`

## Key Patterns

- **Filtering**: Hash-based URL state (`#2023`, `#Swift`)
- **i18n**: Parallel `/ru/` HTML files and `catalog.ru.json`
- **SSR**: Work pages rendered server-side with SEO meta tags
- **Images**: Compressed during `npm run scan`, not on-demand

## Development Workflow

1. Add/update project folder in `/catalog/YYYY/NN NAME/`
2. Run `npm run scan` to process and generate JSON
3. Test with `docker-compose -f docker-compose.dev.yml up`
4. Deploy with `docker-compose up -d`

## Port

Default: 3010
