# System Patterns

## Architecture Overview

### Static Site Generation
The website is built as a **static site** using Hugo, meaning:
- All pages pre-generated at build time
- No server-side processing required
- Files served directly from CDN
- Extremely fast page loads
- High security (no dynamic vulnerabilities)

### Content-Driven Architecture
```
Content (Markdown) → Hugo Processing → Static HTML/CSS → CDN Delivery
```

### Key Architectural Decisions

#### Why Hugo?
1. **Speed**: Extremely fast build times (seconds vs minutes)
2. **Simplicity**: No runtime dependencies, pure static output
3. **Go Templates**: Powerful, flexible templating system
4. **Asset Pipeline**: Built-in CSS processing via Hugo Pipes
5. **Maturity**: Stable, well-documented, large community

#### Why Tailwind CSS?
1. **Utility-First**: Rapid development with utility classes
2. **Purging**: Removes unused CSS automatically
3. **Customization**: Easy to configure and extend
4. **Performance**: Minimal final CSS bundle
5. **No JavaScript**: Pure CSS solution

#### Why Netlify?
1. **Git Integration**: Deploy on push automatically
2. **CDN**: Global content delivery network
3. **Hugo Support**: First-class Hugo build support
4. **CMS Integration**: Built-in CMS solution
5. **Free Tier**: Sufficient for this use case

## System Components

### Build Pipeline
```
1. Git Push
   ↓
2. Netlify Webhook
   ↓
3. Install Dependencies (npm install)
   ↓
4. Hugo Build (hugo --gc --minify)
   ↓
5. PostCSS Processing (Tailwind → Purge → Minify)
   ↓
6. Deploy to CDN
   ↓
7. Cache Invalidation
```

### Content Processing Flow
```
content/projets/<slug>/index.md
   ↓ (Hugo reads front matter + content)
layouts/projets/single.html
   ↓ (Template applies structure)
themes/cca/assets/css/styles.css
   ↓ (Tailwind utilities compiled)
public/<slug>/index.html
   ↓ (Minified, optimized)
CDN Edge Server
   ↓
User's Browser
```

## Project Structure Patterns

### Directory Organization
```
cca-website/
├── content/              # All content (Markdown)
│   ├── projets/         # Project portfolio (main content)
│   ├── cabinet.md       # About page
│   └── contact/         # Contact page
│
├── themes/cca/          # Custom theme (presentation layer)
│   ├── assets/css/      # Source CSS (Tailwind)
│   ├── layouts/         # Go templates (structure)
│   └── static/          # Theme-specific assets
│
├── static/              # Global static assets
│   ├── admin/          # Netlify CMS config
│   └── media/          # User-uploaded media
│
├── public/             # Generated site (not edited manually)
└── resources/_gen/     # Auto-generated assets cache
```

### Separation of Concerns
1. **Content Layer** (`content/`): Pure content in Markdown
2. **Presentation Layer** (`themes/cca/layouts/`): HTML structure
3. **Style Layer** (`themes/cca/assets/css/`): Visual styling
4. **Static Assets** (`static/`): Unchanging files (images, PDFs)
5. **Generated Output** (`public/`): Final built site

## Design Patterns

### Content Pattern
```
content/projets/<project-slug>/
├── index.md                    # Metadata + description
├── <project-slug>-1.jpg       # Sequential images
├── <project-slug>-2.jpg
└── <project-slug>.pdf         # Technical documentation
```

**Key Principles:**
- Self-contained project directories
- Consistent naming convention
- Co-located content and media
- Front matter drives structure

### Template Hierarchy
```
layouts/
├── _default/
│   ├── baseof.html           # Base structure
│   ├── list.html             # Collection pages
│   └── single.html           # Individual pages
├── index.html                 # Homepage (special case)
├── partials/
│   ├── header.html           # Reusable header
│   ├── footer.html           # Reusable footer
│   └── project-card.html     # Project display component
└── projets/
    ├── list.html             # Projects grid (overrides _default)
    └── single.html           # Project detail (overrides _default)
```

**Pattern Benefits:**
- Template inheritance via `baseof.html`
- Override specific templates per content type
- Reusable partials for common elements
- Clear hierarchy and fallback chain

### CSS Architecture
```css
/* themes/cca/assets/css/styles.css */

@tailwind base;      /* Reset + base styles */
@tailwind components; /* Reusable components */
@tailwind utilities;  /* Utility classes */

/* Custom components in @layer */
@layer components {
  .project-card {
    @apply flex flex-col gap-4;
  }
}
```

**Pattern Rules:**
- Tailwind utilities are preferred
- Custom components only when necessary
- Use `@apply` within `@layer components`
- Never use inline styles

## Data Flow Patterns

### Project Display Flow
1. Hugo scans `content/projets/` directory
2. Each `index.md` becomes a Page object
3. Front matter accessible via `.Params`
4. Templates iterate through pages
5. Images referenced via `.Params.images`
6. Final HTML generated with all data

### Image Handling Pattern
```go
{{ range .Params.images }}
  <img src="{{ . | relURL }}" 
       alt="{{ $.Title }} - Image" 
       loading="lazy">
{{ end }}
```

**Key Points:**
- Images stored with project content
- Relative URLs via `relURL` filter
- Lazy loading for performance
- Context-aware alt text

### Front Matter Pattern
```yaml
---
title: "Project Name"       # Required
date: 2023-01-15           # Required (for sorting)
draft: false               # Required (visibility)
type_projet: "Architecture" # Category
weight: 10                 # Manual ordering
images:                    # Array of filenames
  - project-1.jpg
pdfs:                      # Array of filenames
  - project.pdf
---
```

## Component Patterns

### Header Pattern
- Partial: `partials/header.html`
- Includes: Logo, navigation, contact info
- Responsive: Mobile menu toggle
- Reused: Every page via `baseof.html`

### Footer Pattern
- Partial: `partials/footer.html`
- Includes: Copyright, links, credits
- Consistent: Across all pages
- Minimal: Essential information only

### Project Card Pattern
- Partial: `partials/project-card.html`
- Displays: Thumbnail, title, category
- Clickable: Links to project detail
- Reusable: In grid layouts

## URL Patterns

### Generated URLs
```
Homepage:     /
Cabinet:      /cabinet/
Contact:      /contact/
Projects:     /projets/
Project:      /projets/<slug>/
```

### Image URLs
```
Project images:  /projets/<slug>/<image-name>.jpg
Static images:   /media/images/<image-name>.png
```

### Asset URLs
```
CSS:  /css/styles.<hash>.css  (cache-busted)
JS:   /js/main.<hash>.js      (if any)
```

## Naming Patterns

### File Naming
- **Projects**: `lowercase-with-hyphens`
- **Images**: `project-slug-number.jpg`
- **PDFs**: `project-slug.pdf`
- **Templates**: `descriptive-name.html`

### CSS Class Naming
- **Tailwind**: Use built-in utilities
- **Custom**: `lowercase-with-hyphens`
- **BEM avoided**: Utilities preferred

### Git Commit Naming
```
Add [feature]
Update [component]
Fix [issue]
Remove [deprecated]
Refactor [area]
```

## State Management Patterns

### Build-Time State
All state resolved at build time:
- No client-side state management
- No JavaScript frameworks
- Pure server-side rendering (at build)
- Stateless deployment

### Content State
- Source: Git repository
- Truth: `content/` directory
- Changes: Git commits
- Deployment: Automatic on push

## Error Handling Patterns

### Build-Time Validation
```bash
hugo --printPathWarnings  # Check for issues
hugo --verbose            # Detailed errors
```

### Missing Resources
```go
{{ with .Params.images }}
  <!-- Only render if images exist -->
{{ end }}
```

### Graceful Degradation
- Missing images: Skip silently
- Missing PDFs: Don't show link
- Invalid front matter: Hugo error (caught at build)

## Performance Patterns

### Asset Optimization
1. **CSS**: Purged by Tailwind (removes unused)
2. **HTML**: Minified in production build
3. **Images**: Manual optimization before upload
4. **CDN**: All assets served from CDN edge

### Caching Strategy
- **HTML**: Short cache (frequent updates)
- **CSS/JS**: Long cache (content-hashed filenames)
- **Images**: Long cache (immutable)
- **PDFs**: Long cache (immutable)

### Loading Strategy
- Critical CSS: Inlined in head
- Images: Lazy loading where appropriate
- Fonts: Self-hosted (no external requests)
- No JavaScript: No JS parsing overhead

## Security Patterns

### Static Site Security
- No server-side code execution
- No database vulnerabilities
- No user input processing
- XSS not possible (static HTML)

### Content Security
- Git-based CMS (version controlled)
- Netlify Identity (authentication)
- Deploy previews (test before live)
- Rollback available (Git history)

### Access Control
- CMS: Netlify Identity users only
- Repository: GitHub permissions
- Deployment: Netlify team access

## Maintenance Patterns

### Dependency Updates
```bash
npm outdated           # Check for updates
npm update            # Update packages
hugo --gc             # Clean cache
```

### Content Audits
- Check image file sizes
- Verify PDF accessibility
- Review project ordering
- Update outdated content

### Performance Monitoring
- Lighthouse scores
- Plausible Analytics
- Build time tracking
- CDN performance

## Integration Patterns

### Netlify CMS Integration
```yaml
# static/admin/config.yml
backend:
  name: git-gateway
collections:
  - name: projets
    folder: content/projets
    create: true
```

**Flow:**
1. User edits in CMS
2. CMS commits to Git
3. Netlify webhook triggered
4. Site rebuilds automatically

### Analytics Integration
```html
<!-- In baseof.html head -->
<script defer data-domain="cca-mc.com" 
        src="https://plausible.io/js/script.js">
</script>
```

**Privacy-First:**
- No cookies
- No personal data
- GDPR compliant
- Lightweight script

## Critical Implementation Paths

### Adding New Project
1. Create directory in `content/projets/`
2. Add `index.md` with front matter
3. Add images and PDFs
4. Commit and push
5. Automatic deployment

### Modifying Template
1. Edit file in `themes/cca/layouts/`
2. Test with `hugo server -D`
3. Verify visual changes
4. Commit and push
5. Deploy to production

### Updating Styles
1. Edit `themes/cca/assets/css/styles.css`
2. Hugo auto-recompiles
3. Test in browser
4. Commit and push
5. CSS purged and minified in production

## Relationship Patterns

### Content → Template
Content files specify template via:
- Content type (directory structure)
- Front matter `type` parameter
- Hugo's template lookup order

### Template → Assets
Templates reference assets via:
- Hugo Pipes: `{{ $css := resources.Get "css/styles.css" }}`
- Static files: `{{ "media/logo.png" | relURL }}`
- Partials: `{{ partial "header.html" . }}`

### Page → Data
Pages access data through:
- `.Params` (front matter)
- `.Site` (config.toml)
- `.Page` (page metadata)

---

*This document captures the architectural patterns and design decisions that make the system work. These patterns ensure consistency and maintainability.*
