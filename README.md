# doc-transform - Transform Developer Documentation for AI Agents

A high-performance web service that converts JavaScript-heavy documentation sites into clean, LLM-optimized Markdown. Built specifically to solve the problem of AI agents being unable to parse modern documentation sites that rely heavily on client-side rendering.

**Why doc-transform exists**: Modern AI agents like Claude Code struggle with JavaScript-heavy documentation sites, particularly Apple's developer docs. This tool bridges that gap by converting dynamic content into clean, parseable Markdown that AI agents can actually use.


## Technical Architecture

### Core Problem Solved
Modern documentation sites (especially Apple's) use heavy JavaScript rendering that makes content invisible to AI agents. llm.codes solves this by:
- Using Firecrawl's headless browser to execute JavaScript and capture fully-rendered content
- Converting dynamic HTML to clean, semantic Markdown
- Removing noise (navigation, footers, duplicate content) that wastes AI context tokens
- Providing parallel URL processing for efficient multi-page documentation crawling

### Key Features

- **Parallel Processing**: Fetches up to 20 URLs concurrently using batched promises
- **Smart Caching**: Redis-backed 30-day cache reduces API calls and improves response times
- **Content Filtering**: Multiple filtering strategies to remove:
  - Navigation elements and boilerplate
  - Platform availability strings (iOS 14.0+, etc.)
  - Duplicate content across pages
  - Empty sections and formatting artifacts
- **Recursive Crawling**: Configurable depth-first crawling with intelligent link extraction
- **Browser Notifications**: Web Notifications API integration for background processing alerts
- **URL State Management**: Query parameter-based URL sharing for easy documentation links

## Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/) with App Router
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/)
- **API**: [Firecrawl](https://firecrawl.dev/) for web scraping
- **Cache**: [Upstash Redis](https://upstash.com/) for distributed caching
- **Deployment**: [Vercel](https://vercel.com/)
- **Development**: Turbopack for fast refreshes

## Project Structure

```
doc-transform/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   └── scrape/
│   │   │       ├── route.ts           # API endpoint
│   │   │       └── __tests__/         # API tests
│   │   ├── globals.css                # Global styles & Tailwind
│   │   ├── layout.tsx                 # Root layout
│   │   ├── page.tsx                   # Main page component
│   │   └── icon.tsx                   # Dynamic favicon
│   ├── constants.ts                   # Configuration constants
│   ├── utils/                         # Utility functions
│   │   ├── content-processing.ts      # Content cleaning logic
│   │   ├── file-utils.ts              # File handling
│   │   ├── notifications.ts           # Browser notifications
│   │   ├── scraping.ts                # Scraping utilities
│   │   ├── url-utils.ts               # URL validation & handling
│   │   └── __tests__/                 # Utility tests
│   └── test/
│       └── setup.ts                   # Test configuration
├── public/
│   └── favicon.svg                    # Static favicon
├── next.config.js                     # Next.js configuration
├── postcss.config.js                  # PostCSS with Tailwind v4
├── tsconfig.json                      # TypeScript configuration
├── vitest.config.ts                   # Vitest test configuration
├── spec.md                            # Detailed specification
└── package.json                       # Dependencies
```

## Technical Implementation Details

### Content Processing Pipeline

1. **URL Extraction**: Custom regex patterns extract links from markdown and HTML
2. **Domain-Specific Filtering**: Each documentation site has custom rules for link following
3. **Parallel Batch Processing**: URLs processed in batches of 10 for optimal performance
4. **Content Deduplication**: Hash-based paragraph and section deduplication
5. **Multi-Stage Filtering**: Sequential filters for URLs, navigation, boilerplate, and platform strings

### Performance Optimizations

- **Batched API Calls**: Reduces Firecrawl API latency by processing multiple URLs per request
- **Progressive Loading**: UI updates with real-time progress during long crawls
- **Smart Link Extraction**: Only follows relevant documentation links based on URL patterns
- **Client-Side Caching**: Browser-based result caching for repeat operations

### Programming Languages

- Python, MDN Web Docs, TypeScript, Rust, Go, Java, Ruby, PHP, Swift, Kotlin

### Web Frameworks

- React, Vue.js, Angular, Next.js, Nuxt, Svelte, Django, Flask, Express.js, Laravel

### Cloud Platforms

- AWS, Google Cloud, Azure, DigitalOcean, Heroku, Vercel, Netlify, Salesforce

### Databases

- PostgreSQL, MongoDB, MySQL, Redis, Elasticsearch, Couchbase, Cassandra

### DevOps & Infrastructure

- Docker, Kubernetes, Terraform, Ansible, GitHub, GitLab

### AI/ML Libraries

- PyTorch, TensorFlow, Hugging Face, scikit-learn, LangChain, pandas, NumPy

### CSS Frameworks

- Tailwind CSS, Bootstrap, Material-UI, Chakra UI

### Build Tools & Package Managers

- npm, webpack, Vite, pip, Cargo, Maven

Built by [Rama Maddi]
