# Hermes ERP Portfolio

## Dependencies
None — documentation-only repository. GitHub Pages with Jekyll renders markdown automatically.

## Build
No build step required. Push to `main` branch — GitHub Pages auto-deploys.

## Local preview (optional)
```bash
# Install Jekyll (requires Ruby)
gem install jekyll jekyll-theme-cayman jemoji

# Serve locally
cd hermes-erp-portfolio
jekyll serve --livereload
# → http://localhost:4000
```

## Structure
```
hermes-erp-portfolio/
├── README.md              ← Main case study (rendered as index)
├── index.md               ← Custom index with architecture diagram
├── _config.yml            ← Jekyll config (theme: cayman)
├── Gemfile                ← Ruby dependencies (none needed)
├── docs/                  ← Detailed documentation
│   ├── architecture.md
│   ├── email-pipeline.md
│   ├── emu-workflow.md
│   ├── knowledge-base.md
│   ├── cron-orchestration.md
│   └── tech-stack.md
├── examples/              ← Workflow examples
│   ├── email-draft-flow.md
│   ├── emu-event-sync.md
│   └── kb-query.md
├── diagrams/
│   └── architecture.svg   ← Visual architecture diagram
└── LICENSE                ← MIT
```