# awesome-go · Claude AI Guide

This document provides context and conventions for Claude (and other AI assistants) when working on this repository. It complements `AGENTS.md` and `CONTRIBUTING.md`.

## Project Overview

**awesome-go** is a community-curated list of high-quality Go frameworks, libraries, software, and resources. It consists of two parts:

1. **The List** — `README.md`, a 3700+ line Markdown document organized into 87+ categories with hundreds of Go project entries.
2. **The Static Site Generator** — Go code (`main.go`, `pkg/`) that converts `README.md` into a website deployed at [awesome-go.com](https://awesome-go.com) via Netlify.

## Repository Structure

```
awesome-go/
├── main.go                   # Static site generator entry point
├── main_test.go              # Tests for list structure and site generation
├── maturity_test.go          # Tests validating project maturity requirements
├── stale_repositories_test.go # Tests detecting stale/abandoned repositories
├── go.mod                    # Go 1.23 module definition
├── go.sum                    # Dependency checksums
├── README.md                 # The curated awesome list (primary content)
├── CONTRIBUTING.md           # Contribution guidelines and quality standards
├── AGENTS.md                 # LLM contribution guide (also symlinked from .cursorrules)
├── COVERAGE.md               # Coverage report documentation
├── CODE_OF_CONDUCT.CODE_OF_CONDUCT.md
├── MAINTAINERS               # List of project maintainers
├── netlify.toml              # Netlify build and deploy configuration
├── .codeclimate.yml          # CodeClimate quality gates (golint, gofmt, govet)
├── pkg/
│   ├── markdown/
│   │   ├── convert.go        # Markdown → HTML conversion using goldmark
│   │   └── convert_test.go
│   └── slug/
│       ├── generator.go      # URL slug generation for category pages
│       └── generator_test.go
├── tmpl/
│   ├── index.tmpl.html       # Main site index template
│   ├── category-index.tmpl.html # Per-category page template
│   ├── sitemap.tmpl.xml      # Sitemap template
│   ├── robots.txt
│   └── assets/               # CSS, fonts, favicons, logos
├── .github/
│   ├── workflows/
│   │   ├── tests.yaml        # Go tests on push/PR
│   │   ├── pr-quality-check.yaml # PR metadata and link validation
│   │   ├── run-check.yaml    # Scheduled stale repository audit
│   │   ├── site-deploy.yaml  # Netlify deployment on main push
│   │   ├── check-for-spammy-issues.yml
│   │   └── go-ossf-slsa3-publish.yml
│   ├── scripts/
│   │   └── check-quality.js  # Node.js PR quality validation script
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE/
└── out/                      # Generated site output (NOT committed)
```

## How the Site Generator Works

`main.go` runs `buildStaticSite()` which:

1. Drops and recreates the `out/` directory
2. Converts `README.md` to HTML using the goldmark Markdown parser
3. Parses the HTML with goquery to extract categories and project links
4. Creates individual HTML pages for each category at `out/{category-slug}/`
5. Generates `sitemap.xml`
6. Copies static assets (CSS, fonts, images, robots.txt)

Run it with: `go run .`

## Development Commands

```bash
# Run all tests
go test ./...

# Run only the main file tests (mirrors CI)
go test main_test.go main.go

# Run stale repository check (mirrors the scheduled CI workflow)
go test -run ^TestStaleRepository$

# Build the static site (output goes to ./out/, do NOT commit)
go run .

# Format Go code
gofmt -w .
```

## Key Dependencies

| Package | Purpose |
|---|---|
| `github.com/PuerkitoBio/goquery` | HTML parsing and DOM traversal |
| `github.com/avelino/slugify` | URL slug generation for category pages |
| `github.com/otiai10/copy` | File/directory copying |
| `github.com/yuin/goldmark` | Markdown to HTML conversion |
| `golang.org/x/oauth2` | GitHub API authentication for stale checks |

## CI/CD Pipelines

| Workflow | Trigger | Purpose |
|---|---|---|
| `tests.yaml` | push/PR | `go test main_test.go main.go` |
| `pr-quality-check.yaml` | PR | Validates PR body links (pkg.go.dev, Go Report Card, coverage) |
| `run-check.yaml` | Scheduled | Stale repository audit (`TestStaleRepository`) |
| `site-deploy.yaml` | push to main | Builds site and deploys to Netlify |

The PR quality check validates that each submission includes:
- A link to the project's forge (GitHub/GitLab/etc.)
- A link to pkg.go.dev documentation
- A Go Report Card link
- A code coverage report link

## Modifying the Awesome List (README.md)

### Format

Every entry must follow this exact format:
```
- [project-name](https://example.com) - Short, neutral description ending with a period.
```

### Rules (from CONTRIBUTING.md)

- **One item per PR** — add, remove, or change only one entry at a time
- **Alphabetical order** — entries within each category are sorted A–Z
- **Exact project name** — link text must match the exact package/project name
- **Neutral descriptions** — no marketing copy, no superlatives, no self-promotion
- **Period at end** — descriptions must end with a `.`
- **English only** — README, pkg.go.dev docs, and comments must be in English

### Minimum Quality Requirements for Listed Projects

- At least 5 months of commit history
- Open source license (from an approved list)
- `go.mod` file present
- At least one SemVer release (`vX.Y.Z`)
- Test coverage: ≥80% for libraries, ≥90% for data structure packages
- Actively maintained (regular commits, or issues addressed within 2 weeks)
- Categories must have at least 3 entries

### Removal Criteria

Remove a project if it:
- Has no official release in the last year and has open unresolved issues
- Is unresponsive to bug reports for 6+ months
- No longer meets quality standards (Go Report Card, coverage)
- Has been abandoned or delicensed
- Is incompatible with any Go version released in the past year

## Go Coding Guidelines

- Use `gofmt` for formatting — no exceptions
- Write idiomatic Go: small testable functions, proper error handling, documented exported APIs
- Coverage targets: ≥80% for non-data packages, ≥90% for data packages
- Do not commit anything under `out/` — it is generated content
- CodeClimate enforces: `golint`, `gofmt`, `govet`, and duplication checks

## JavaScript (GitHub Actions Script)

`.github/scripts/check-quality.js` runs in Node 20. When editing:
- Maintain strict mode
- Use async/await patterns consistent with existing code
- Keep descriptive error messages and early returns

## Important Conventions

- **`.cursorrules` is a symlink to `AGENTS.md`** — update `AGENTS.md` when conventions change; `.cursorrules` updates automatically
- **`out/` is gitignored** — never commit generated site files
- **Tests validate the list itself** — `main_test.go` checks for alphabetical order, duplicate links, correct separators, and structural integrity of `README.md`
- **American English** — use American English spelling in all code, comments, and documentation

## PR Workflow

1. One PR = one item (add/remove/update)
2. Target the `main` branch
3. Fill out the PR template fully — all quality links are required
4. PRs have a 15-day interaction window before closure
5. Maintainers have final decision; community members may review

## Common Tasks for AI Assistants

### Adding a new entry
1. Find the correct alphabetical position in the right category
2. Use format: `- [Name](URL) - Description.`
3. Verify the project meets all quality requirements
4. Do not change anything else in the PR

### Fixing a broken link
1. Find the entry in README.md
2. Update only the URL
3. Verify the new URL resolves correctly

### Updating site generator code
1. Run `go test ./...` before and after changes
2. Run `go run .` to verify site builds without errors
3. Do not commit the `out/` directory

### Checking for stale repositories
Run `go test -run ^TestStaleRepository$` — this requires a `GITHUB_TOKEN` environment variable with read access to public repositories.
